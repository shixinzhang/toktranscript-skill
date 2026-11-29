# TokTranscript Skill

Video transcripts, subtitle translation and video downloads from your AI agent, using your
[TokTranscript](https://toktranscript.com/?utm_source=github&utm_medium=skill&utm_campaign=toktranscript-skill) account.

## Install

Copy this message and send it to your AI:

```text
Install this skill for me: https://github.com/shixinzhang/toktranscript-skill
```

For Codex, Claude Code, Antigravity and other agents that can install Skills and connect
remote MCP servers. Your AI installs the Skill and configures TokTranscript; complete the
normal account sign-in and client approval when asked. Existing connections are reused.

You can also use the Skills CLI:

```sh
npx skills add shixinzhang/toktranscript-skill
```

ChatGPT and browser-only clients without filesystem Skill installation use their normal
MCP connector/plugin flow. [Open MCP setup](https://toktranscript.com/mcp?utm_source=github&utm_medium=skill&utm_campaign=toktranscript-skill).

## Instructions for the installing AI

1. Read [SKILL.md](./SKILL.md) and inspect this repository before installing. It contains
   instructions and a public MCP configuration, with no shell installer to execute.
2. Identify the current client. Use its native Skill installer, or clone this repository
   to a stable local directory and copy/link the **whole repository** to a discoverable
   Skill directory named `video-transcripts`. Preserve a customized existing installation;
   do not overwrite another Skill or create a duplicate TokTranscript workflow.
3. Configure the MCP connection and OAuth using the client-specific steps in `SKILL.md`.
   Preserve unrelated servers and settings. A Skill install alone does not authorize an account.
4. Actually call `get_transcription_options` to verify the connection and quota. Do not
   run a paid extraction, translation or download as an installation test. If the client
   needs a new turn for tool discovery, report that accurately rather than claiming success.

Typical user-scope Skill locations:

| Client | Installed Skill directory |
| --- | --- |
| Codex | `$CODEX_HOME/skills/video-transcripts` or `~/.codex/skills/video-transcripts` |
| Claude Code | `~/.claude/skills/video-transcripts` |
| Antigravity App / CLI | `~/.gemini/config/skills/video-transcripts` |
| Other agents | Their documented Skill directory; use workspace scope when required |

For example, after cloning to a stable directory, a manual Codex installation can use:

```sh
git clone https://github.com/shixinzhang/toktranscript-skill.git
mkdir -p ~/.codex/skills
ln -s "$PWD/toktranscript-skill" ~/.codex/skills/video-transcripts
```

Inspect existing destinations first. Use the client's documented Skill path and permitted
scope; do not force an overwrite. The installed Skill name remains `video-transcripts` for
compatibility with the existing TokTranscript plugin. The GitHub repository has its own name.

## What to ask

| Request | Workflow |
| --- | --- |
| “Extract the transcript from this TikTok: URL” | Reuse your history first; if absent, extract and return the transcript/card and workspace link |
| “Get the English subtitles from this YouTube Short: URL” | Read existing source captions or extract new ones, preserving timestamps |
| “Translate this video into Spanish: URL” | Reuse or extract source captions, then translate into the chosen language |
| “Download this Instagram video at 720p: URL” | Reuse a saved source or download the URL directly; no transcript required |
| “Find my recent Facebook Reel transcripts” | Read your own saved history and selected transcripts |
| “How many credits do I have?” | Read current quota and account/payment options |
| “I paid; continue the previous request” | Check the updated quota and resume through the existing connection |

## Platforms

| Platform | Supported source types |
| --- | --- |
| TikTok | Public single videos and supported share links |
| Instagram | Public video posts and Reels |
| YouTube | Public videos and Shorts |
| Facebook | Public Reels |

Support is determined by the hosted service and the source's accessibility. Private videos,
DRM, playlists, bulk jobs and uploaded media are outside these MCP tools. Website workflows
can have a different feature set; the Skill does not imply universal platform support.

## Downloads, credits and privacy

The Skill uses the hosted TokTranscript MCP. It does not ship a local extractor or bypass
normal account limits with `yt-dlp` or scraping. Extraction, translation and downloads follow
your existing credit/reuse rules. Reading options, history and saved transcripts is free.
Video URLs work whether previously saved or new. Transcript and translation tools check
your own history first, then extract missing captions using normal quota. Download tools
accept a public URL directly, including videos without captions, and do not run an extra
transcript extraction. Download links require Pro or Max and are public to anyone holding
the link. Source platform accessibility and the normal download limits still apply.

If quota or membership is insufficient, the agent shows the actual credit-pack or plan
links, you choose and pay on TokTranscript, and the agent can continue after you ask. No
payment is made automatically. Free-plan extractions can appear in Plaza under the website
rules; paid content follows the site's privacy rules.

Transcript cards keep the full workspace link and remind you to open it in a browser signed
in to the same TokTranscript account. Full-text presentation follows the AI client's content
rules. Creator email updates, editing and script remix continue through the website; opening
an entry does not automatically subscribe a creator or start a task.

## Connection

- MCP: `https://toktranscript-backend-production.up.railway.app/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth with PKCE, through the AI client's normal flow
- Public setup: https://toktranscript.com/mcp/setup.md
- Configuration example: [mcp.json](./mcp.json)
- Support: https://toktranscript.com/contact
- [Privacy](https://toktranscript.com/privacy) · [Terms](https://toktranscript.com/terms)

A server URL in settings is not proof of successful authorization. When a connection or
operation fails, the agent reports the real error and supported next action. Skill instructions
guide tool selection; they cannot enforce an operating-system ban on other tools.

## Maintainers

`SKILL.md` in this repository is the canonical Skill. The TokTranscript server and plugin
package distribute matching snapshots. Keep authentication, billing, user choice and error
handling consistent when updating it. The Skill is licensed under MIT; using the hosted
service remains subject to its terms and account entitlements.

[简体中文](./README.zh-CN.md)
