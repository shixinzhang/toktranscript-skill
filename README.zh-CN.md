# TokTranscript Skill

在 AI 对话里提取视频文稿、翻译字幕、下载视频，使用你的 TokTranscript 账号。

## 安装

复制下面这句话发给 AI：

```text
Install this skill for me: https://github.com/shixinzhang/toktranscript-skill
```

适用于支持安装 Skill、连接远程 MCP 的 Codex、Claude Code、Antigravity 等 Agent。
AI 负责安装 Skill 和配置连接；按客户端提示登录 TokTranscript、确认授权。
有现成连接时直接复用，不重复安装。安装验证只查询额度，不启动付费任务。

也可以使用 Skills CLI：

```sh
npx skills add shixinzhang/toktranscript-skill
```

ChatGPT 等没有文件安装能力的网页客户端，使用平台的 MCP 插件/连接器流程：
[打开接入说明](https://toktranscript.com/zh/mcp?utm_source=github&utm_medium=skill&utm_campaign=toktranscript-skill)。

## 可以这样说

- 提取这个 TikTok 视频的完整文稿：链接。
- 提取这个 YouTube Shorts 的字幕，保留时间轴：链接。
- 把这份已保存的字幕翻译成西班牙语。
- 下载这条已保存的 Instagram 视频，选择 720p。
- 找一下我最近保存的 Facebook Reels 文稿。
- 查一下我还有多少积分。
- 我已经付费，请继续刚才的任务。

文稿结果包含全文或可复制的卡片、完整文稿链接，以及同账号浏览器登录提示。
当前 MCP 支持公开单条 TikTok 视频、Instagram 视频帖子/Reels、YouTube 视频/Shorts、
Facebook Reels；具体以服务和源视频可访问情况为准。私有视频、DRM、播放列表、批量任务和
本地上传文件不在这套 MCP 工具的处理范围内。

## 下载、积分与付费

- 提取、翻译和下载复用网站的账号、权限、积分与结果复用逻辑；读取额度、历史和已保存文稿免费。
- 下载先获取实际可选画质，再生成对应链接。下载链接需要 Pro/Max，且持有链接的人都能访问视频。
- 现有 MCP 下载需要账号内保存的视频记录。只有链接、没有记录时，AI 会说明创建记录可能消耗提取额度；
  不会为了只下载视频而悄悄多执行一次付费提取。没有可用字幕时，可转到[网站工具](https://toktranscript.com/zh/tools)。
- 积分或套餐不足时展示服务返回的真实套餐/充值入口；由用户选择并支付，之后可以继续原任务，无需重新连接。
- 不自动付费，不悄悄重试收费操作，不用本地 yt-dlp 或抓取绕过 TokTranscript 流程。
- 免费套餐提取结果可能按网站规则进入 Plaza；付费内容遵循网站原有隐私规则。
- 订阅主播邮件更新、剪辑、脚本改编通过网站入口继续，打开页面不会自动订阅或执行任务。

## 给安装 AI 的说明

先读本仓库 [SKILL.md](./SKILL.md)，检查当前客户端与已有安装，保留其他配置。
用原生安装器，或把整个仓库复制/链接到客户端的 `video-transcripts` 技能目录。
具体目录和安装步骤见 [英文 README](./README.md#instructions-for-the-installing-ai)。

Skill 是调用指引，不能替代 OAuth 授权或客户端权限；不能把下载了文件、写好了服务器网址
说成已经连接成功。必须通过实际的 `get_transcription_options` 调用验证。
遇到连接、权限、余额或服务错误，要说明实际原因和下一步操作。

安装目录沿用 `video-transcripts`，以兼容已有 TokTranscript 插件；仓库名为 `toktranscript-skill`。
本仓库是 Skill 的维护源，服务端与插件分发同一份说明的副本，不包含网站后端源码或任何凭据。

[TokTranscript](https://toktranscript.com/zh?utm_source=github&utm_medium=skill&utm_campaign=toktranscript-skill) ·
[联系支持](https://toktranscript.com/contact) · [隐私](https://toktranscript.com/privacy) ·
[条款](https://toktranscript.com/terms)
