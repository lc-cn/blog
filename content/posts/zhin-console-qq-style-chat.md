---
title: "Zhin 的聊天框，终于像 QQ 了"
excerpt: "这一周给 Zhin 控制台的聊天界面动了大手术：头像、右键菜单、表情回应、撤回都有了。顺手还把 54 个官方插件全量打包瘦了身。"
author: "凉菜"
date: "2026-12-17"
readTime: "3 min read"
tags: ["Zhin", "机器人", "控制台", "开发手记"]
category: "bot-im"
image: "https://raw.githubusercontent.com/lc-cn/blog/main/content/images/zhin-console-qq-style-chat/cover.jpg"
---

一直有人吐槽 [Zhin](https://github.com/zhinjs/zhin) 控制台里的聊天页“能用，但不像聊天软件”。说实话我自己也嫌弃：消息一条条往下排，想回个表情、撤回一条消息，都得去别的地方点。

所以这周干脆推倒重来，目标就一个：**打开就像在用 QQ**。

## 改了什么

- **头像回来了。** 群成员、会话列表、聊天头部都用平台下发的真实头像，不再是一排灰色圆圈。
- **右键菜单。** 消息上右键可以回应、撤回；会话上右键可以置顶、标已读、删好友。已经退出的群自动变成只读。
- **表情回应。** 回应显示在气泡下面，QQ 那套表情原样画出来，QQ 频道的官方表情也认得。
- **该有的都补上了。** @ 提及、点引用跳回原消息、图片粘贴预览、语音录制、合并转发也能点开看。

为了让这些在每个平台都能用，框架那边加了一套统一的“回应 / 撤回”接口。适配器只要声明自己支持哪些表情、多久内能撤回，控制台就会自动适配。milky、napcat 这些 QQ 系适配器已经先接上了。

## 顺手做的瘦身

改界面的时候发现包实在太胖了，于是一起收拾了一下：

- 54 个官方插件、7 个核心包全部打包压缩；
- 成语、谜语这类大词典改成用到才加载；
- `zhin build` 默认就压缩，source map 单独放。

机器人跑久了内存会慢慢涨的问题，也顺带给各种缓存加了上限。

## 这一周有多忙

![这一周每天的提交数](https://raw.githubusercontent.com/lc-cn/blog/main/content/images/zhin-console-qq-style-chat/chart.jpg)

一周 567 次提交，周一最疯，一天 123 次。大部分在 Zhin 和控制台上，icqq 那边也没闲着，只是仓库还没开源，这里就不细说了。

## 想试试？

```bash
npm create zhin-app my-bot
```

起一个机器人，打开控制台点进任意会话就能看到新界面。用着不顺手的地方，欢迎到 [zhinjs/zhin](https://github.com/zhinjs/zhin/issues) 提 issue，或者直接在下面留言。
