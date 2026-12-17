---
title: "私有仓库踩坑记录：彻底解决 GitHub Free 500 MB 存储超限 403"
excerpt: "GitHub Free 私有仓库的 Actions Artifacts 与 GitHub Packages 共享 500 MB 免费存储，默认 90 天保留期加上多平台原生包发版很容易悄悄打满触发 403。本文整理了一套从排查、Workflow 改造到自动清理的防超限闭环方案。"
author: "凉菜"
date: "2026-12-17"
readTime: "8 min read"
tags: ["GitHub Actions", "GitHub Packages", "CI/CD", "Rust", "DevOps", "踩坑记录"]
category: "tools-infra"
image: ""
issueNumber: 13
---

最近在几个 GitHub Free 组织下维护私有 npm 包时，突然遇到全组织拉包报错：

```text
403 permission_denied: Account has reached its billing limit.
Contact support or your organization admin to increase the quota.
```

明明代码库不大，也没开什么付费服务，为什么会直接触发账单上限阻断？顺着排查了一圈，把背后的计费规则和真正吃存储的元凶摸清楚了，并落地了一套**一劳永逸的防超限闭环**。记录在这里，供同样在用 GitHub Free 私有仓库 + Actions + Packages 的朋友参考。

## 为什么会触发 403？

先理清 GitHub Free 组织下两套容易混淆的存储配额：

1. **共享存储（500 MB / 月）**：全组织所有**私有仓库**的 **Actions Artifacts** 与 **GitHub Packages** 共享 **500 MB** 免费额度（按月均 `GB-hr` 折算，即 `占用体积 × 存活时长 / 当月总小时数`）。默认 Budget 为 `$0.00` 且开启阻断，一旦超限，全组织私有包下载直接 403。
2. **Actions Cache（10 GB / 仓库）**：独立计算，不占上面的 500 MB，但单个仓库超过 10 GB 后会频繁淘汰缓存，拖慢构建。

> 公开仓库（Public）的 Artifacts 与 Packages 不计入这 500 MB，所以这个问题**只会在私有仓库里悄悄爆发**。

## 排查：存储到底被谁吃掉了？

用 `gh` 扫了一遍组织下的几个私有仓库，结果非常直观：

- **元凶一：Actions Artifacts 默认保留 90 天且发版不清理**。多平台原生模块（macOS / Linux / Windows）每次构建都会把 `.node` 产物上传为 Artifact 供后续测试和合包使用。由于 `actions/upload-artifact` 未设 `retention-days`，一个活跃的 Rust/N-API 仓库不知不觉攒了 **300+ 个 Artifacts（1.5 GB+）**，另一个仓库也堆积了 **270+ MB**。
- **元凶二：多平台原生包的历史版本堆积**。把 4～8 个平台的 `.node` 二进制合进一个 npm 包后，单个版本体积可达 **25～50 MB**。哪怕 Artifacts 归零，13 个历史版本就能直接吃掉 **350+ MB**，再发两三个版本照样撞 500 MB 墙。
- **元凶三：Rust Cache 按分支/PR 碎片化膨胀**。多处 `Swatinem/rust-cache@v2` 在每个 PR 上都会写入独立缓存，很快就能攒到 **100+ 个缓存（~9 GB）**，逼近单仓库 10 GB 上限。

排查时常用的几条命令：

```bash
# 查看仓库当前 Artifacts 数量
gh api /repos/<owner>/<repo>/actions/artifacts --jq '.total_count'

# 查看仓库当前 Actions Cache 占用
gh api /repos/<owner>/<repo>/actions/cache/usage   --jq '{count: .active_caches_count, mb: (.active_caches_size_in_bytes / 1048576 | round)}'

# 查看私有 npm 包的版本列表（需要 read:packages 权限）
gh api --paginate /orgs/<org>/packages/npm/<pkg>/versions   --jq '.[] | {id, name, created_at}'
```

## 五步防超限闭环方案

把问题拆开之后，治理思路非常明确：**中间产物即用即删、缓存只在主干写、Packages 按版本数自动裁剪、仓库设置做全局兜底**。

```text
日常 PR / push main ──► 单机验证（零 Artifact，Cache 只读不写）
推送 v* 标签发版   ──► 多平台构建（upload-artifact 设 retention-days: 1）
                  ──► 合包发布到 GitHub Packages
                  ──► 成功后自动裁剪 Packages 旧版本（大包留 3 版，小包留 10 版）
                  ──► if: always() 立即删除本次 run 的全部 Artifacts
仓库 Settings 兜底 ──► 默认 Artifact 保留期从 90 天改为 3 天
```

### 1. 所有 `upload-artifact` 显式加上 `retention-days: 1`

首先把不需要发版的日常 PR / `push main` 与发版构建拆开：日常 CI 尽量只做单机编译和测试，**不上传任何 Artifact**；只有在发版流程必须跨 job 传递构建产物时才上传，并统一显式指定 `retention-days: 1`：

```yaml
- name: Upload native artifacts
  uses: actions/upload-artifact@v4
  with:
    name: bindings-${{ matrix.target }}
    path: node/*.node
    if-no-files-found: error
    retention-days: 1
```

仅这一行，即便后续清理步骤意外跳过，最坏情况下的时间体积积也比默认 90 天缩小了 **90 倍（-98.9%）**。

### 2. 发版 job 末尾自动清理本次 run 的全部 Artifacts

在负责合包发布的 job 中增加 `actions: write` 权限，并在发布 step 之后追加一个 `if: always()` 的清理步骤——无论发布成功还是失败，都不留大体积中间产物：

```yaml
permissions:
  contents: read
  packages: write
  actions: write

steps:
  # ... 下载产物并 npm publish ...

  - name: Clean up workflow artifacts
    if: always()
    env:
      GH_TOKEN: ${{ github.token }}
    run: |
      for id in $(gh api --paginate "/repos/${{ github.repository }}/actions/runs/${{ github.run_id }}/artifacts" --jq '.artifacts[].id'); do
        gh api -X DELETE "/repos/${{ github.repository }}/actions/artifacts/$id" || true
      done
```

正常发版时，Artifact 只在构建到发布之间的几分钟内存活，按月均 `GB-hr` 折算几乎为 **0 MB**。

### 3. 限制 Rust Cache 仅在 `main` 分支写入

给工作流中每一处 `Swatinem/rust-cache@v2` 加上 `save-if`，让 PR 仅只读复用主干缓存，不再产生碎片化的独立缓存：

```yaml
- name: Cache cargo
  uses: Swatinem/rust-cache@v2
  with:
    save-if: ${{ github.ref == 'refs/heads/main' }}
```

这样既保留了 PR 的增量编译加速，又能把仓库缓存长期稳定在 1～2 GB 以内，远离 10 GB 上限。

### 4. 发版成功后自动裁剪 GitHub Packages 旧版本

Artifacts 归零之后，500 MB 免费额度几乎全部留给了 GitHub Packages。对于原生二进制大包（单版 25～50 MB）和纯 JS 小包（单版 < 1 MB），可以按体积分层设置保留策略：

- **原生多平台大包**：只保留最近 **3 个版本**（总占用控制在 ~100–140 MB）
- **纯 JS/TS 小包**：保留最近 **10 个版本**（总占用 < 6 MB）

在 `npm publish` 之后紧跟一步裁剪脚本（注意条件用 `if: success()`，确保发布失败时不会误删旧版本；同时加上 `continue-on-error: true`，避免权限问题阻断发版）：

```yaml
- name: Prune old package versions (keep latest 3)
  if: success()
  continue-on-error: true
  env:
    GH_TOKEN: ${{ github.token }}
  run: |
    gh api --paginate --slurp "/orgs/${{ github.repository_owner }}/packages/npm/<pkg-name>/versions" \
      --jq 'add | sort_by(.created_at) | reverse | .[3:] | .[] | "\(.id) \(.name)"' |
    while read -r id name; do
      [ -n "$id" ] || continue
      echo "Deleting old version $name (id=$id)"
      gh api -X DELETE "/orgs/${{ github.repository_owner }}/packages/npm/<pkg-name>/versions/$id" || true
    done
```

> **一个容易踩的权限坑**：用 `GITHUB_TOKEN` 删除 GitHub Packages 版本，光在 workflow 里写 `packages: write` 是不够的，还必须在对应包的 **Package settings → Manage Actions access** 里把该仓库的 Role 设为 **Admin**（仅 Write 会返回 403）。

### 5. 仓库全局兜底 + 一次性清理存量

1. **调低仓库默认保留期**：在每个私有仓库的 `Settings → Actions → General → Artifact and log retention` 中，把默认的 **90 days** 改成 **3 days**（GitHub REST API 未开放此项，需网页端手动改）。即使以后新增 workflow 忘了写 `retention-days`，最坏也比原来少占 30 倍存储。
2. **清空历史存量**：用 `gh` 一次性把已堆积的旧 Artifacts 和旧 Caches 清掉：

```bash
# 批量删除仓库现有 Artifacts
for id in $(gh api --paginate /repos/<owner>/<repo>/actions/artifacts --jq '.artifacts[].id'); do
  gh api -X DELETE "/repos/<owner>/<repo>/actions/artifacts/$id"
done

# 批量删除仓库现有 Caches
for id in $(gh api --paginate /repos/<owner>/<repo>/actions/caches --jq '.actions_caches[].id'); do
  gh api -X DELETE "/repos/<owner>/<repo>/actions/caches/$id"
done
```

## 改造效果与两个提醒

落地这套闭环后的前后对比：

| 存储项 | 改造前 | 改造后 | 变化 |
| --- | --- | --- | --- |
| Actions Artifacts（月均） | 1.8 GB+（350+ 个） | 趋近 **0 MB**（发版完即删，兜底 1–3 天） | **-99%+** |
| Actions Cache（单仓库） | ~9.2 GB（110+ 个） | 0 → 稳定在 1–2 GB | 远离 10 GB 墙 |
| GitHub Packages（某组织合计） | 374 MB / 500 MB（占 75%） | **~68 MB / 500 MB**（仅占 14%） | 长期可控 |

最后补两个实操中容易忽略的细节：

1. **仓库的 3 天保留期只对 Actions Artifacts / Logs 生效，不会清理 GitHub Packages**——所以第 4 步的 Packages 自动裁剪非常必要，尤其是含多平台 `.node` 二进制的包（顺手把 Rust release profile 的 `strip = true` 打开，单版体积还能再压一截）。
2. **如果组织已经触发 403，清理完不会秒解**：因为 GitHub 免费存储是按月度累计 `GB-hr` 结算的，超限后需要等后台同步或下个账期重置；如果急需立刻恢复拉包，可以在组织的 `Billing → Budgets and alerts` 中把 `$0` 预算临时调高到 `$1`，清理到位后实际几乎不会产生费用，但 403 会马上解除。
