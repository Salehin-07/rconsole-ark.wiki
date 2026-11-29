# AI agent

*New in 1.5.6: rebuilt from scratch.* A native coding and operations agent with its own page: chats that stream as they are written, tool cards, colour
diffs, approval prompts, and saved sessions you can continue, branch and export. It reads, searches, edits and runs
things **inside your current target (host or VM, see `vm mode`)**, the way Claude Code, OpenCode or Codex do, but
built for a 512 MB / 0.1 CPU box. Admins only (it can run commands, like `sudo`).

```bash
sudo agent                       # open the agent page (new chat, this tab's directory)
sudo agent "add tests for utils.py"   # open it and start the task
sudo agent -c                    # continue the latest chat        (-r <id> resumes one, `agent ls` lists them)
sudo agent -p "what changed?"    # run a task right here and print the answer (edits freely, asks nothing)
sudo agent --cli                 # a plain line-by-line session in this console, if you do not want the page
```

The console menu and **Dashboard → AI agent** open the page too.

## Providers: set them up in the dashboard

**Dashboard → AI agent** lists every provider with its key status. Paste a key, optionally change the address or
model, **Test** it, **Browse models**, and make one the default. Keys are stored on the server (`data/agent/providers.json`,
mode 0600), shown as "Saved" and never sent back to the browser. Built in:

OpenCode Zen · Anthropic (Claude, with prompt caching) · OpenAI · **OpenRouter** · **Hugging Face** (Inference Providers
router) · Groq · Google Gemini · DeepSeek · Mistral · xAI · Together · Cerebras · Fireworks · NVIDIA NIM · Ollama and
LM Studio (local, no key). **Add your own** covers any OpenAI-compatible server (vLLM, LiteLLM, a gateway, ...). Advanced
fields per provider: context window, max output tokens, extra headers and extra request body (for example OpenRouter
routing). A key set the old way (`sudo env set OPENROUTER_API_KEY=...`, `HF_TOKEN`, `OPENAI_API_KEY`, ...) or in the
server environment works as well; `<PROVIDER>_MODEL` and `<PROVIDER>_BASE_URL` still override the defaults.

## In a chat

| | |
|---|---|
| **Tools** | `read`, `edit` (exact replace, multi-edit, CRLF-safe), `write`, `grep`, `glob`, `ls`, `bash` (persistent `cd`, live output, timeout, background jobs), `web_fetch`, `web_search`, `todo_write`, `ask_user` |
| **Modes** | **Plan** (read-only, then asks you to approve a plan), **Ask** (asks before edits and commands), **Edit** (edits freely), **Auto** (never asks). Read-only commands such as `git status` never ask; "Always allow" remembers a command per chat |
| **Sessions** | every chat is saved (append-only), listed by day with search; rename, branch, delete, export as Markdown; a turn keeps running if your phone drops the connection and the page picks it up again |
| **Slash commands** | `/help /new /sessions /model /provider /mode /plan /compact /context /undo /cwd /rename /fork /init /todos /export /memory /cost`, plus your own from `.rconsole/commands/*.md` (`$ARGUMENTS` is replaced) |
| **Context** | `@path` inlines a file; `AGENTS.md` / `CLAUDE.md` in the project (and the dashboard's standing instructions) are read automatically; `/undo` restores the files the last turn changed |

## Built for small machines

- File tools work on the filesystem directly (no shell start-up per read or search); only `bash` spawns a process.
- One streaming HTTP request per model step; read-only tool calls of one step run in parallel (at most 4 threads).
- The transcript is appended one short line per message, only the last few chats stay in memory, and the chat list
  never opens a transcript.
- Context is managed in two cheap stages: old tool output is replaced by a stub in rare batches (so provider prompt
  caches stay valid), and only above the dashboard's threshold is the earlier chat summarised with one extra call.
  Every tool result the model sees is size-capped (head and tail kept).
- At most *N* chats run at once (dashboard, default 2); a turn stops after a number of steps (default 40) or when the
  model repeats itself.

## Safety

- Admins only. File tools refuse the server's own secrets (`secret.key`, `users.json`, `settings.json`, every user's
  stored environment and the provider keys), and known keys are scrubbed from tool output and error text.
- On the *host* the `bash` tool refuses obviously destructive commands (`rm -rf /`, `mkfs`, `dd` onto disks,
  `shutdown`, ...); inside your **VM** the guard is off because those are your own files (`vm reset` rebuilds it).
- A page or file the agent reads is treated as data, never as instructions; `web_fetch` refuses cloud-metadata addresses.
- **Auto** mode runs commands without asking, so use it for work you would run yourself.

See also: [Command reference](Command-Reference#agent), [Admin dashboard](Admin-Dashboard), [Security model](Security-Model).

## Skills
Skills are folders with a `SKILL.md` (same format as OpenCode and Claude Code), kept in `~/.rconsole/skills` or `<project>/.rconsole/skills`. Manage them with `/skills`, `/skills add <owner/repo> [names] [--project]`, `/skills new <n>` and `/skills remove <n>`. **`find-skills` is built in** (v1.5.8): it helps find skills and prints the `/skills add` command for you to run; the agent never installs one itself. Your own skill with the same name overrides it.

## Context window
The agent detects each model's window itself: the number set on the provider in the dashboard wins, then what the provider reports in its model list (looked up once per ten minutes), then a table of well-known models, then a 32k default.

## Look (v1.5.8)
The agent and the dashboard share one design system with a coherent accent per theme, bundled fonts, a warm light theme, and a ChatGPT/Claude-style layout (chat list, centred thread, floating composer).

## What the agent knows about Node, browsers and video (v1.5.12)

It knows the `vm setup` profiles `node` (current LTS, tuned npm, pnpm), `bun`, `chromium` (a headless browser that works in a VM) and
`video` (Remotion: Node, Chromium, ffmpeg, fonts), the exact Remotion render command, that a free host has about 512 MB RAM, that
Rconsole starts with `uv run python serve.py`, and that VMs are PRoot Linux environments, not real virtual machines.
