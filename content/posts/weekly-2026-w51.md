---
title: "开发周报 2026 第 51 周：Zhin 控制台聊天大改版，插件全量打包瘦身"
excerpt: "12 月 10 日至 17 日：Zhin 主仓库 400 多次提交，控制台聊天界面改成 QQ 风格并支持消息回应与撤回，54 个官方插件全量打包压缩；icqq 系列私有仓库持续推进。"
author: "凉菜"
date: "2026-12-17"
readTime: "4 min read"
tags: ["周报", "Zhin", "icqq", "开源"]
category: "weekly"
image: ""
---

这一周（2026-12-10 至 2026-12-17）的开发进度汇总，数据来自 [zhinjs](https://github.com/zhinjs) 和 [icqqjs](https://github.com/icqqjs) 两个组织的提交记录。

## 本周概览

| 项目 | 提交数 | 重点 |
| --- | --- | --- |
| [zhinjs/zhin](https://github.com/zhinjs/zhin) | 410 | 消息回应、适配器工作台统一、打包瘦身、AI 模块升级 |
| [zhinjs/console](https://github.com/zhinjs/console) | 100 | QQ 风格聊天界面、导航与设置重做 |
| icqqjs 私有仓库（3 个） | 62 | 持续维护（私有，仅统计） |

## Zhin：机器人框架

### 消息回应与撤回打通

适配器层新增了统一的消息回应（reaction）能力，milky、napcat 等 QQ 协议适配器共用一套 QQ 表情，控制台可以记录和推送回应。配套新增了 `endpoint.recall_message` 和 `endpoint.react_message` 两个 RPC，每种平台的撤回时限和可用表情都会在端点摘要里声明。

### 适配器工作台统一

几乎所有适配器（Discord、Telegram、企业微信、钉钉、飞书、KOOK、LINE、OneBot 11/12、Satori、哔哩哔哩直播、抖音直播等）的管理页都迁到了统一的 `AdapterWorkbenchShell` 和 Workbench Kit 上，ICQQ、GitHub、QQ 作为旗舰样板重新设计。适配器表单里的密钥字段统一换成可切换显示的 `SecretInput`。

### 打包与内存优化

- 54 个官方插件全部改为打包并完整压缩，剩下 7 个核心包也纳入打包。
- `zhin build` 默认开启压缩并生成外部 source map，成语、谜语等词典改为按需加载。
- 内存中的缓存和按群限流表加上了上限，AI 每轮只加载上下文尾部的内容。

### AI 与 Agent

- 服务账号池支持优先级和分级模型回退。
- 新增基于基准测试的 `harnessProfile` 选择（已完成第二阶段）。
- LLM 驱动改为可插拔的 4 种协议，加上统一解码器和缓存优先的提示词编译。
- 新增 `zhin ai migrate-config`，旧版 AI 配置可以无损迁移。

### 其他

- ICQQ 适配器保留引用来源信息，并实现了 NT 媒体 rkey 刷新。
- 新增防 SSRF 的 `endpoint.proxy_media`，控制台可以安全代理远程媒体。
- 定时任务支持公历、农历、工作日和休息日日历。
- 新增一个浏览器扩展，用于检查各平台登录状态并自动填写文章编辑器。

## Console：管理控制台

控制台本周的主线是聊天体验：

- 聊天界面改成 QQ 风格，有头像、右键菜单，会话设置收进「更多」。
- 消息支持右键回应与撤回，回应显示在气泡下方，QQ 频道的官方表情也能正确绘制。
- 会话右键菜单支持置顶、已读、移除、删除好友；已退出的群改为只读。
- 支持 @提及、引用跳转、富卡片、音视频与语音录制、图片粘贴预览和合并转发查看。

界面其他部分也做了一轮整理：系统设置改成可搜索的目录树，侧边栏渠道和应用改为可折叠的二级菜单，AI 中心收成一屏两个标签页，新手引导精简为 2 分钟 3 步，机器人账号卡片重新设计。

## icqqjs

icqqjs 下的 icqq、qqsign、icqq-py 等仓库是私有的，这里只做概括：本周 3 个仓库共 62 次提交。

---

下周见。
