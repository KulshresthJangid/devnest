# DevNest: build journal

Story + progress of building a self-hosted "create a workspace, code in the browser" tool on a home-lab server.
Written to be filmed as reels. Newest entries go at the bottom. No secrets or personal details in this file.

## Progress board
- [x] Idea and design decisions
- [ ] Step 1: repo + FastAPI skeleton
- [ ] Step 2: workspace images (code-server + Node / Java / Python)
- [ ] Step 3: create / start / stop / delete API with limits
- [ ] Step 4: reverse proxy `/code/<name>/` with WebSocket
- [ ] Step 5: UI page
- [ ] Step 6: isolation (network, blocked datastores) + idle auto-stop + global cap
- [ ] Step 7: nginx + deploy script + README
- [ ] Step 8: live on the server behind Cloudflare Access

## Numbers
- Server: 4 cores / 8 threads, 15 GiB RAM shared with production apps.
- Time spent so far: just the design chat.
- (add: RAM per workspace, workspace boot time, image sizes)

## Story so far

### 2026-11-27 | Step 0: The idea | status: done
- What we did: Started with "should I install code-server on my home server?" and talked through the risks.
  code-server is a full shell in a browser. On a box that also runs production apps, one leaked login would be
  a disaster. So the idea became: don't install it on the host. Build a small UI that spins up one Docker
  container per workspace, and do all the coding inside those.
- What went wrong: Nothing yet, but two risks were spotted early. (1) The UI needs the Docker socket, which is
  effectively root on the host, so it is the thing that must be locked down hardest. (2) The server's databases
  listen on all interfaces, so a workspace container could reach them unless we block it.
- How we fixed it: Decisions made up front: UI behind Cloudflare Access, workspaces on their own network with the
  databases blocked, hard CPU/RAM caps, max 2 running at once, auto-stop when idle.
- What now works: A written plan and a handoff for the agent that builds it.
- Reel hook: "I wanted VS Code in my browser, but putting it on my production server was a terrible idea, so I'm
  building my own Codespaces instead."
- Reel angle: Screen recording of the architecture sketch: browser -> Cloudflare -> UI -> one container per workspace,
  with the production databases fenced off.
