# LobeHub Dockerfile for Choreo

# Version

v2.3.10

# Releases

## Release v2.3.10

From PR #25300: https://github.com/lobehub/lobehub/pull/25300

🚀 release: 20261217

# 🚀 LobeHub Release (20261217)

**Release Date:** December 17, 2026
**Since v2.3.9:** 398 merged PRs · 9 contributors

> A public REST API for workspaces, projects, devices and documents lands, the runtime stops re-reading what it already has, and device command access becomes an explicit grant — a cycle that opens LobeHub to outside automation while making long agent runs cheaper to operate.

---

## ✨ Highlights

- **REST API for the platform** — workspaces, projects, settings, devices, documents, MCP servers and bots get OpenAPI endpoints, plus run metadata, tool timings and device run totals. (#24957, #25288)
- **Run shell code blocks on a device** — code blocks in chat run in a local or selected device terminal. (#25243)
- **Live surfaces** — LiveSurface schema, tRPC router, `live_report` Work and builtin tools. (#25209)
- **The runtime reads less and shares more** — messages download as diffs per step, reads are shared within one model request and prepared in parallel, tool output nothing reads is no longer downloaded, and traces upload only new steps. (#25256, #25257, #25259, #25260, #25261, #25262, #25258)
- **Device command grants** — running commands on a shared workspace device requires an explicit exec grant, managed on the device detail page. (#25145, #25208)
- **Vault credentials on demand** — credentials are discovered on demand with per-agent access control, and external agents can ask for keys in an ordinary conversation. (#25142, #25214)
- **External agents can call the caller's tools** — external agent runs gain the caller's tools and the agent's learned expertise. (#25164, #25134)
- **CLI market & connections** — `lh market mcp init`, unified publish commands, `lh market mcp` management and `gh connect`. (#25204, #25186)
- **Database observability and speed** — a slow query log and optional prepared statements, fewer rows read for memories, messages and topics, and lookups that scanned whole tables are indexed. (#25201, #25200, #25217)
- **Chat mode retired** — chat mode is gone and agent mode is the default. (#25240)

---

## 🏗️ Core Agent & Runtime

- Every agent step logs its phases, I/O, LLM timings and queue hand-off. (#25246)
- External agent runs can call the caller's tools, and the agent's learned expertise is injected into them; `runtimePrompt` none runs get no lh guide. (#25164, #25134, #25226)
- An external agent run can choose the device's own login for its account, and local session history syncs when connecting an agent. (#25160, #24627)
- The hetero rate-limit card offers an upgrade and reads gateway reset times; quota menus and account modals unify percentages to "used". (#25269, #25212)
- Hetero turns keep their processing time so deliveries show working time; device routes are stamped with their dispatch time and record the CLI runtime model at dispatch. (#25222, #24982, #24988)
- Hetero runs answer 400 with advice when a tool call id is too long to store, and a refused upload no longer stalls the run. (#24849, #24987)
- The hetero steer queue waits out an open Redis circuit, and CLI steer polling stops once the operation has ended. (#24907, #24955)
- Knowledge base and agent tools follow General access. (#25113)
- Credentials are injected only for the signed-in user, and vault credentials are discovered on demand with per-agent access control. (#25097, #25142)
- Agent documents move into the agent's own space, with a runtime migration that can be flagged or not. (#25163, #25228)
- The experience memory layer is retired (schema kept) and its tool removed; memory tool failures report the real reason. (#25162, #25008, #25007)
- Nightly self-iteration reads Channel topics and writes skills without approval, with the same update hook as authored skills. (#25104, #25018)
- Self-learning can select partial topics for history warm-up; user corrections count as violations and failed turns stop teaching the expertise. (#25034, #25284)
- A run stops when its owner's account is banned, and which account a coding run used is recorded. (#25128, #25132)
- Subscription account pools are removed; the open-source build keeps only business slots, and an asleep managed cloud device wakes instead of failing as offline. (#25215, #24860, #24858)
- Channel gains member `timeoutUntil` types, pin types/prompt context/parser and a `channel_message_pins` table, plus a `channel_credential_grants` table. (#25283, #25227, #25230, #24844)
- Any Channel member may ask an Agent to archive a Thread, and threads record who opened them. (#24881, #24959)
- Channel progress updates are paced by time and kept to findings. (#24824)
- Claude Code keeps the plan in chat with auto mode approval, skips the permission card before ask-user questions, and asks the host nothing in `bypassPermissions`. (#24816, #24815, #24826)
- A step keeps running through shutdown after its request is cut; parked runs withdraw the cards they leave pending and end when their supervisor message, anchor or card is gone. (#24819, #24850, #24866, #24899, #24933)
- History is kept when an agent mounts a file the caller cannot see, and lost source access resets history with a log line; every user message is stamped with its send time. (#24911, #24928, #24958)
- A tool call id too long to store answers 400 with advice; union tool schemas replay non-strict in Responses `additional_tools`. (#24849, #23978)

---

## 🖥️ CLI & Devices

- `lh device wake` starts a sleeping cloud device, and a new conversation can open on a sleeping cloud device without waking it first. (#24980, #25039)
- `lh device secret ask / type` handles one-time device passwords; `--terminal` takes an `lh term` session. (#24833, #25020)
- Running commands on a shared workspace device requires an explicit exec grant, managed on the device detail page; workspace device exec permission checks are hardened. (#25145, #25208, #25048, #25080)
- Workspace admins can manage any public device; blocked private devices explain why and offer a way out; fixed agents pinning a device are named before remove or make-private. (#24946, #25028, #24912)
- A device is removed together with its environment instances; a managed device's orphaned runs stop when it reconnects, and waiting worktree cleanups drain on connect. (#25171, #25060, #25058)
- `lh topic --worktree` opens a new conversation in a new git worktree, `--cwd` sets the working directory, `lh topic link-pr` links a PR by hand, and `lh topic send --new --ext` passes deployment-specific parameters. (#25044, #25040, #25023, #25038)
- `lh market mcp init`, unified publish commands, `lh market mcp` management and `gh connect` commands. (#25204, #25186)
- `lh channel thread` commands are grouped and gain thread rename; Channel commands run on your own login inside a Channel run. (#25219, #25137)
- The agent mailbox CLI can search, read threads and send; the agent-account tool is replaced with a full email tool. (#25150, #25017)
- CLI commands standardize naming with hidden legacy aliases, send client version headers on every outbound request, and isolate GitHub publisher OAuth from Skill credentials. (#25223, #25235, #25285)
- The device gateway refreshes stale WS tokens and gates offline or unsupported RPCs; the device tunnel detects the topic's own ports and shows them without a folder. (#25263, #25035)
- Cloud sandbox preinstalled software and PPT/PDF prompt guidelines sync with the sandbox image, and managed cloud devices get environment prompt guidance. (#25249, #25135)
- A terminal whose device is unreachable answers 412 instead of 502; WebSocket `HTTPS_PROXY` support and a dynamic stdio/TCP device bridge; device agent files come back via native RBEP extensions with `lh device context`. (#24901, #24730, #24838, #24854)
- `lh emoji rename` renames emoji packs; `lh` gets app sign-in wherever a command runs it. (#24827, #25016)
- Git worktree creation gets 60s before timing out, and managed devices skip the worktree cleanup drain. (#24943, #24914)
- A run's default request key is derived so a repeated post lands once. (#24918)
- Hand-rolled CLI utilities are replaced with stdlib, jose and es-toolkit. (#24814)

---

## 🖥️ User Experience

- Home composer gets a working directory picker, and sidebar recents restore conversations and track clicks. (#25278, #25282)
- Shell code blocks in chat run in a local or selected device terminal. (#25243)
- Chat mode is retired and agent mode is the default. (#25240)
- Steered follow-ups Claude Code has not read yet can be edited or deleted; `?message=` links open as a composer draft instead of sending. (#25036, #25117)
- Sidebar: Projects collapses like Agents, notifications move to the header, and Search sits below Home. (#25139, #24930)
- Scheduled tasks show "Paused", the scheduler picker lists every IANA timezone, and tasks gain a skipped run status and a per-task success notification switch. (#25178, #25129, #25065)
- The skills sidebar organizes by agent or member, filters, and shows agent avatars; frontmatter shows only on SKILL.md. (#24999, #24939, #24995)
- Agent profile shows lifetime tokens, delivered tasks and a token heatmap, and median task time replaces the mean. (#24948, #25100)
- Device cards drop the cloud tile and Cloud tag, and the Overview card gains a device details entry. (#24976, #25254)
- OAuth pages offer "Use another account", and deeplinks auto-install MCP and preselect the chat model. (#25242, #24991)
- Agent mail addresses reopen for their owner within 30 days, and an agent can name its working status. (#24997, #24993)
- Topic drawers page by scroll position; generation row selection is narrowed. (#24940)
- The composer snapshots its draft at Send so preflight cannot retarget it; a new conversation starts with no working directory after a device switch. (#24941, #24886)
- Artboard comments show the author's avatar and name; the artboard page opens full screen without the nav panel. (#24972, #24641)
- Hosted models get localized descriptions, and Google safety ratings and block threshold are exposed. (#24811, #24862)
- Unread counts above 99 show a dot; the what's-new compact density note only shows for accounts created before Dec 1. (#24839, #24835)

---

## ⚡️ Performance

- Agent runtime reads less: messages download as diffs per step, reads are shared within one model request and prepared in parallel, tool output nothing reads is not downloaded, the state a step just saved is reused, and a finishing run reads less. (#25256, #25259, #25260, #25257, #25262, #25261)
- Trace uploads only new steps, and each step is serialized once instead of the whole partial per step. (#25258, #24856)
- Chat stream stages run in one TransformStream. (#25202)
- Database: a slow query log and optional prepared statements, fewer rows read for memories, messages and topics, and lookups that scanned whole tables are indexed. (#25201, #25200, #25217)
- Headless editor conversions run on a worker thread pool. (#25052, #25055)
- Usage records stop returning message metadata, oversized tool payload columns are omitted in SQL, and purging stray roots no longer scans all messages. (#24923, #24949, #24906)
- Batch deletes send Content-MD5 so COS removes the objects, and oversized web-browsing snapshots no longer run on the main thread. (#24942, #25004)
- Imports index existing-record matching and chunk IN lookups; background exports stream in batches and the synchronous `exportData` call is retired. (#24888, #24891, #24892)
- Chat PDFs render on a time-limited worker thread and lay out without OpenType shaping; fetched HTML is parsed on a time-limited worker thread. (#24890, #24893, #24822)
- Agent document listing no longer blocks the server for seconds. (#24834)

---

## 🔒 Security & Reliability

- **Security:** bot webhook events are accepted only when they carry the bot's token; public tRPC procedures apply agent run token rules; trace events require sign-in with a bounded message diff. (#25085, #25087, #25084)
- **Security:** Slack/Discord installs finish only for the user who started them; connector OAuth finishes only in the account that started it and keeps its OAuth client; desktop app sign-in is confirmed in the browser. (#25091, #25082, #25118, #25088)
- **Security:** SSO sign-ins link to existing accounts only by verified email, SSO-only and email allowlist settings apply across email flows, and username sign-in resolves on the server. (#25057, #25109, #25099)
- **Security:** run start, stop and approval resume tie to the run's own user; the watchdog sweep is limited to the caller's tasks; headless runs stop auto-approving flagged tool calls. (#25086, #25103, #25078)
- **Security:** OIDC keeps existing grants and old discovery after `OIDC_ISSUER_ORIGIN`, and the refresh token retry window stays anchored to its first use. (#25172, #25105)
- **Security:** SCM asks for GitHub authorization before connecting an installation; market connections respect workspace roles and tool settings. (#25079, #25074)
- **Security:** file reads and writes are scoped to the caller's uploads or a matching content hash; the local file server stays inside the file storage folder; `~` paths count as outside the working directory. (#25062, #25063, #25064, #25068, #25070)
- **Security:** the desktop renderer bridge is narrowed and shows runCommand env in approval; MCP dependency probes run as argv with validated inputs; file parsing is isolated in child processes. (#25066, #25056, #25093)
- **Security:** local-file-shell falls back to an isolated PID namespace when Landlock is unavailable, and resumes an interrupted worktree add on retry. (#25193, #25046)
- By-id topic reads check view access first and message lists are decided by each row's own visibility. (#24872, #24878)
- User-actionable failures answer 4xx instead of 500: malformed notification ids, out-of-scope cancels, topics on retired drives, anonymous skill lists, connector sync failures and onboarding validation. (#25174, #25022, #24896, #24897, #24895, #24953)
- Application code stops returning gateway status codes; a new alint rule enforces it. (#24964, #24965)
- Pinning a non-existent document returns NOT_FOUND; scheduled tasks pause when their agent is gone; agent document binding returns NOT_FOUND/FORBIDDEN for an unreachable agent. (#24934, #24954, #25181)
- Knowledge base only lets an agent add files the caller can open, and refuses a document parent that strands its subtree. (#25110, #25130)
- MCP connectors follow the same address rules as custom provider endpoints, and cached MCP sessions are per user and workspace. (#25061, #25111)
- The importer rejects oversized files and tables; exports and cut-off tool writes no longer silently drop content. (#24889, #24951)
- A run's topic model is recorded on client-mode assistant replies; a busy topic during intervention dispatch answers conflict. (#25012, #25011)
- A deleted topic on `execAgent` answers NOT_FOUND; a managed device's orphaned runs stop when it reconnects. (#25015, #25060)
- Local file shell falls back to `/proc/<pid>/stat` when `/proc/thread-self/children` is absent; macOS verifies TLS against system trust settings while the sandbox network is open. (#25140, #25114)
- Oversized page-collab rooms are rejected before loading into the headless editor; page forks stay read-only so a trailing block cannot break Yjs sync. (#24962, #24971)
- Deleted skills are cleared from agent settings; a partly filtered tool keeps its instructions. (#24864, #24853)

---

## 🔧 Tooling & Docs

- Database: migrations 0247/0248 are replay-safe, topic analysis reviews are stored in a review column, and channel pins, thread openers and credential grants get their tables. (#25268, #25241, #25230, #24959, #24844)
- `@lobehub/sdk` 1.2.0 is released. (#25229)
- Docs: Coding Plans and per-channel unified API key guides; `lh device secret ask --terminal` is documented. (#25220, #25020)
- alint adds a no-gateway-status-code rule, plus a docker-layer-cache rule and stdlib/vetted-library reuse rules. (#24965, #24876, #24813)
- Type-check includes test files, and TypeScript errors are fixed across app, packages, server, store and database tests. (#25274, #25273, #25272, #25271, #25266, #25264)
- CI passes PR branch metadata through env in coverage upload and desktop PR build. (#25098)
- Database test coverage is back at 100%. (#23445)

---

## 🔄 Synced from canary after the branch was cut

- Web-browsing keeps cross-topic recall, bounds web history and long page crawls. (#25281)
- The agent runtime anchors the next step's parent when compression is skipped, and resolves the execution model before context hints. (#25305, #25316)
- Image generation defers the default image model resolution to the server slot. (#25277)
- Desktop can stream another Mac's desktop or an iOS Simulator. (#25309)
- Skills: members with edit access can change an agent's own skills. (#25319)
- Sidebar: Recents gets a new topic icon and moves below Agents; the ModelSwitchPanel model list guard is wired into generation pickers. (#25299, #25279)
- Conversation: Overview card edges align and project topics lose the doubled top space. (#25327)
- Artboard: finalize names the picked board instead of asking to choose. (#25324)
- Working panel: hover preview and delete actions for agent document skills. (#25354)
- Desktop lockfile pins @lobehub/a2ui 1.11.0; CI pins remark-cjk-friendly 2.3.4 and drops a jsonb IS NULL predicate. (#25313, #25320)
- Perf: fewer message reads, Google fetch overrides honored. (#25322)
- Copy: subscription usage & balance labels, annual-subscriber monthly tab guidance, workspace legacy plan banner. (#25314, #25315, #25337)
- First-run mode auto-selects, and agent creation no longer picks an avatar color. (#25317)

---

## 👥 Contributors

Huge thanks to **9 contributors** who shipped **398 merged PRs** this cycle.

---

**Full Changelog**: v2.3.9...release/weekly-20261217

<!-- desktop-release-request {"schemaVersion":1,"mode":"initialize","mergeSha":"a138de54ee02860407a2219f0b4907f78970c4db","prNumber":25300} -->
