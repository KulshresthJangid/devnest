# HANDOFF: DevNest (self-hosted workspace manager)

You are picking this up from another agent. Read this whole file, then `JOURNAL.md`, then start.
You have two jobs: **(1) build it**, **(2) keep `JOURNAL.md` current** so the build can be turned into reels.

## Goal
A small web UI on the home-lab server. The owner clicks "Create workspace", gets a Docker container running
code-server (VS Code in the browser) with a toolchain template, and codes inside it. Everything happens in the
container, so a mistake in a workspace cannot touch prod.

## Decisions already made (do not re-litigate)
- One container per workspace (Coder/Codespaces model). Build our own thin UI, not Coder OSS.
- Single user (the owner). No user system. Access control = Cloudflare Access in front of the UI. If the owner
  later says "multi-user", stop and redesign auth first.
- UI stack: FastAPI + Docker SDK + Mongo for metadata. Same pattern as the transcriptor repo (see References).
- Workspaces run code-server with `--auth none`. The UI is the only door: it reverse-proxies
  `/code/<name>/` to the container (WebSocket required) after the Cloudflare Access check.
- Code lives on a host volume `/home/workspaces/<name>`, so deleting a container never deletes code.

## Features (v1)
1. Create: name, template (node / java-maven / python / blank), CPU + RAM limits.
2. Start / Stop / Delete (delete asks for confirmation, keeps the volume unless "delete data" is ticked).
3. Open: link to `/code/<name>/`.
4. List with status, CPU/RAM caps, last active time.
5. Auto-stop after 30 min idle.
6. Global cap: max 2 running workspaces at once (server has 15 GiB RAM shared with prod).

## Security rules (non-negotiable)
- The UI holds the Docker socket = root on the host. It is the crown jewel. It must only be reachable behind
  Cloudflare Access. Never mount the socket into a workspace.
- Workspaces: not privileged, `cap_drop: ALL` (add back only what code-server needs), `no-new-privileges`,
  CPU and memory limits, their own Docker network.
- Workspaces must NOT reach the host datastores (Mongo 27017, MariaDB 3306, Postgres 5432, Redis 6379,
  RabbitMQ 5672/15672 are published on 0.0.0.0). Block this with a dedicated network + firewall/iptables rule
  and verify it from inside a workspace (try to connect; it must fail). Put the result in the journal.
- Never print or commit secrets. `.env` is gitignored; ship `.env.example` only.

## Server facts (verified Sept 2026; re-check before relying on them)
- CentOS Stream 9, SELinux enforcing (use `:z` on bind mounts), firewalld, runs as root.
- i5-9300H 4c/8t, 15 GiB RAM (~7.8 GiB used by prod), GTX 1050 (Ollama). `/home` 160 GB, nearly empty. `/` 70 GB.
- Traffic: Internet -> Cloudflare (Flexible SSL, origin sees HTTP) -> host nginx :80 only ->
  `/etc/nginx/conf.d/services.conf`. Always set `X-Forwarded-Proto https` in new proxy blocks.
- Existing prod load: the transcriptor worker can use up to 6 GB RAM / 4 CPUs while working. Do not starve it.
- Docker containers already running: mariadb, redis, rabbitmq, postgres, mongo, elasticsearch. Do not touch them.
- Run `free -h && nproc && df -h /home` first and size caps against live numbers.

## How we work (owner's preferences)
- **The owner runs every server deploy.** You write code, push to GitHub, then hand over exact copy-paste
  commands and say what to watch. Do not SSH in to deploy or restart. Read-only monitoring over SSH only when asked.
- Never ask the owner to run commands with placeholders. Give final, runnable text.
- Local dev: you may run local restarts yourself.
- Commits: **no `Co-Authored-By` trailer** on any commit.
- Replies: lead with the answer or command first, numbered steps, max 5 items per list, say "step N of M",
  end with one next action doable in under 2 minutes. No preamble, no recaps.
- Owner dislikes back-and-forth. Batch questions into one. Decide sensible defaults and state them.

## Suggested build order (each step ends with something that visibly works)
1. Repo + skeleton FastAPI + Dockerfile + compose. "Health page works."
2. Workspace images: a base code-server image + Node/Java/Python variants. "Container opens in browser locally."
3. Create/start/stop/delete API using the Docker SDK + resource limits + Mongo metadata.
4. Reverse proxy `/code/<name>/` with WebSocket support (test the editor loads, terminal works).
5. UI page (single static HTML page is fine, like the transcriptor's `static/index.html`).
6. Isolation: dedicated network, block host datastores, verify from inside. Idle auto-stop. Global cap.
7. nginx block + `deploy` script + README. Push. Hand the owner the deploy commands.
8. After owner deploys: verify live, then Cloudflare Access setup steps for the owner (dashboard clicks).

## References
- Pattern to copy: `/Users/kulshresthjangid/Projects/productivity-free-transcriptor`
  (`docker-compose.yml` x-common anchors, `app.py`, `static/index.html`, `.env.example`, `README.md`).
- nginx patching approach (idempotent, awk, backup before edit):
  `/Users/kulshresthjangid/Projects/buildwithkulshresth/tic-tac-toe/deploy/nginx-productivity.sh`.
- Known gotchas from the transcriptor build: macOS BSD `sed -i` needs `-i.bak`; test nginx right after reload
  may hit old workers, retest; Cloudflare free plan caps request bodies at 100 MB.
- Project dir: `/Users/kulshresthjangid/Projects/devnest/` (this folder). Initialise git
  and a GitHub repo `KulshresthJangid/devnest` when the owner confirms the name.

## JOURNAL.md rules (the second job)
`JOURNAL.md` is the story of the build, written so the owner can film reels from it. Update it **at the end of
every step above, and whenever something breaks or surprises you**. Do not batch updates for later.

Each entry uses this template:

```
### <date> | Step N: <short title> | status: done / blocked / in progress
- What we did: 1-2 lines, plain English.
- What went wrong (if anything): the actual error, plain English.
- How we fixed it: 1-2 lines.
- What now works: something you can show on screen.
- Reel hook (1 line): the opening sentence of a 30-second reel about this moment.
- Reel angle: what to show on screen (terminal, UI, diagram) in 1 line.
```

Also keep the **Progress board** at the top of the file current (a checkbox list of steps) and a short
**Numbers** section (build time so far, RAM per workspace, boot time of a workspace, anything measurable) because
reels land better with real numbers. Be honest: failures and dead ends are the best reel material, so record them.
Never put secrets, passwords, tokens, IPs or personal details in the journal. It will be public-facing.

## First message to the owner
Confirm in 3 lines: you read the handoff, the first step you are starting, and the one decision you need from
them (repo name). Then start. Do not re-ask anything decided above.
