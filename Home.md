# Rconsole

<p align="center"><img src="https://raw.githubusercontent.com/Salehin-07/rconsole-ark/main/docs/img/hero.png" alt="Rconsole on a phone: terminal, file manager and code editor" width="900"></p>

<p><img src="https://raw.githubusercontent.com/Salehin-07/rconsole-ark/main/static/logo.png" alt="Rconsole logo" width="120"></p>

**Rconsole is a Linux console in your browser that you can host for free.** You put it on one small web service
(Render's free tier is the reference setup) and get a terminal, your own Linux systems, a process supervisor and a way
to publish what you run, all usable from a phone.

| Start here | |
|---|---|
| [Quick start](Quick-Start) | Running locally in five minutes, or on a server |
| [Free hosting on Render](Free-Hosting-on-Render) | Bots, sites and workers with no budget |
| [Deploy anywhere](Deploy-Anywhere) | Railway, Fly.io, a VPS, Kubernetes, a Raspberry Pi |
| [Command reference](Command-Reference) | Every command, option and example |
| [Configuration](Configuration) | Every environment variable |
| [Admin dashboard](Admin-Dashboard) | Live graphs, every process, user management (admins only) |
| [AI agent](AI-Agent) | Chats that read, edit and run things; OpenRouter, Hugging Face, OpenAI, Anthropic and more |
| [Security model](Security-Model) | What is isolated and what is not |


## What you get

* **A real terminal** (line-mode commands plus full-screen programs such as `nano`, `vim` and `top`), a file manager
  (it shows photos and plays videos and music) and a code editor, all in the browser and laid out for small screens.
* **Your own Linux environments** (Debian, Ubuntu, Kali, Arch, Alpine): per-user, root inside, no host privileges needed.
  They are PRoot-based environments, not virtual machines (see [the security model](Security-Model)).
* **`service`**: named commands that Rconsole starts when it starts and restarts when they crash, with logs.
* **`expose`**: publish a web server you run (static or dynamic) at `https://<your-domain>/<name>/`.
* **Free-tier helpers**: a keep-alive ping, encrypted backups to a private git repository, automatic restore on a
  blank instance, and `sudo reboot` to restart in place.
* **`rconsole update`**: checksum-verified self-update with automatic rollback.
* **Admin dashboard**: live CPU / memory / disk / network graphs, every process, service and terminal, user
  management (create, promote, demote, delete) and an audit trail, for admins only (see [Admin dashboard](Admin-Dashboard)).

## What it is not

Be clear about these before you rely on it:

| It is not... | What is true instead |
|---|---|
| A guarantee of uptime | The keep-alive ping only prevents *inactivity-based* suspension. The provider can still restart, suspend or stop your instance (maintenance, quota or hours used up, policy changes). Expect a few minutes of downtime after a restart. |
| Free on every host | Free means free **on a platform that has a free tier**. Only Render's free plan is a tested reference. Other hosts in the [deploy guide](Deploy-Anywhere) may charge for compute, storage or both, and their free offers change. |
| More memory/CPU than one free instance | Join several instances (more Render accounts, a VPS) into a [Cluster](Cluster): same accounts, files and services everywhere, combined resources, failover, no added latency. |
| Let Claude Code, Codex or OpenCode work in my Rconsole | Switch on the [MCP server](MCP), make a token (least privilege, approvals from the dashboard, full audit) and point the agent at `/mcp`. |
| Persistent storage on a free tier | Free instances lose their disk on every restart. Rconsole restores from an encrypted backup, so you can lose everything changed since the last backup (up to 15 minutes by default). See [Backups](Backups), or keep your files in the repo itself: [Repo storage](Repo-Storage). |
| Uninterrupted services across a redeploy | Processes are stopped when the instance stops. Service *definitions* and their files are restored, and the supervisor starts the services again once their Linux environment is rebuilt. |
| A hard security boundary | Each Linux environment has its own root filesystem, home and, where the host allows it, its own PID namespace. All of them still run under the server's one user id. Give accounts only to people you trust. |
| A public multi-user hosting platform | It is built for one person or a small trusted team (10 accounts by default). |

## Where to read next

1. [Quick start](Quick-Start) to get something running.
2. [Free hosting](Free-Hosting-on-Render) if you have no budget, or [Deploy anywhere](Deploy-Anywhere) if you do.
3. [Backups](Backups) and [Updating](Upgrading) before you depend on it.
4. [Configuration](Configuration), the [command reference](Command-Reference) and the [security model](Security-Model).

Source code and issues: [github.com/Salehin-07/rconsole-ark](https://github.com/Salehin-07/rconsole-ark) ·
MIT licensed.

- [[Storage-Services]]: S3, WebDAV, Google Drive and more
