# Paseo plugins

Published plugins for [Paseo](https://paseo.sh). Each plugin lives in its own repository, runs independently, and owns its requirements, setup details, and issue tracker.

## Plugins

| Plugin | ID | What it does | Surface |
|---|---|---|---|
| [paseo-awf](https://github.com/hypnotox/paseo-awf) | `hypnotox-awf` | Shows a project's [Agentic Workflows](https://github.com/hypnotox/agentic-workflows) version, available update, active efforts, worktrees, topics, and pending decisions above the composer | App + daemon |
| [paseo-better-projects](https://github.com/hypnotox/paseo-better-projects) | `hypnotox-better-projects` | Shows active sessions above a draggable project tree in an optional sidebar. Organizes projects across hosts with search, folders, project keys, agent defaults, optional AWF badges and filtering, and Git status | App + daemon |
| [paseo-composer-sync](https://github.com/hypnotox/paseo-composer-sync) | `hypnotox-composer-sync` | Syncs a running session's composer text between the desktop and phone apps | App + daemon |
| [paseo-continuity](https://github.com/hypnotox/paseo-continuity) | `hypnotox-continuity` | Context pressure notices, session stats and context-history UI, and `compact_session` / `handoff_session` tools; sensing also runs outside Paseo | App + daemon + tools + harness hooks |
| [paseo-kde-agent-scopes](https://github.com/hypnotox/paseo-kde-agent-scopes) | `hypnotox-kde-agent-scopes` | Groups each local agent and its children in KDE System Monitor to show CPU and memory usage per agent on Linux | Daemon |
| [paseo-multi-account](https://github.com/hypnotox/paseo-multi-account) | `hypnotox-multi-account` | Runs Claude, Antigravity, or Codex sessions on separate logins, moves running Claude or Antigravity sessions, and adds unified Accounts & Usage | App + daemon |
| [paseo-peers](https://github.com/hypnotox/paseo-peers) | `hypnotox-peers` | Tells each agent which other Paseo agents are active in its git checkout (`checkout_peers`, `set_checkout`) | Daemon + tools + harness hooks |
| [paseo-taskbook](https://github.com/hypnotox/paseo-taskbook) | `hypnotox-taskbook` | Organizes tasks, epics and notes on project and meta boards, resumes board updates after daemon restarts, and gives agents `task_*` tools | App + daemon + tools |
| [paseo-workspace-titles](https://github.com/hypnotox/paseo-workspace-titles) | `hypnotox-workspace-titles` | Mirrors active workspace agent titles to `<prefix> - <workspace>` and gives agents `set_titles` | Daemon + tools |

## Quick install

Enable plugins on the Paseo daemon:

```bash
paseo daemon config set pluginsEnabled true
```

Git installs run `npm ci --omit=dev --ignore-scripts` on the daemon host to install runtime dependencies, including the pinned version of [paseo-plugin-core](https://github.com/hypnotox/paseo-plugin-core). The daemon host needs `npm` and access to GitHub and the npm registry.

If you install a plugin that exposes agent tools (`paseo-continuity`, `paseo-peers`, `paseo-taskbook`, or `paseo-workspace-titles`), also enable daemon tools:

```bash
paseo daemon config set daemon.tools.enabled true
```

Install any plugins you want:

```bash
paseo plugin install git:hypnotox/paseo-awf
paseo plugin install git:hypnotox/paseo-better-projects
paseo plugin install git:hypnotox/paseo-composer-sync
paseo plugin install git:hypnotox/paseo-continuity
paseo plugin install git:hypnotox/paseo-kde-agent-scopes
paseo plugin install git:hypnotox/paseo-multi-account
paseo plugin install git:hypnotox/paseo-peers
paseo plugin install git:hypnotox/paseo-taskbook
paseo plugin install git:hypnotox/paseo-workspace-titles
```

Check status and update later using the `hypnotox-<name>` ID from the table above:

```bash
paseo plugin ls
paseo plugin update <id>
```

- Plugins with an **App** surface prompt once per device (desktop and phone separately) to allow them.
- For Codex and Antigravity in KDE System Monitor, complete the [one-time provider setup](https://github.com/hypnotox/paseo-kde-agent-scopes#codex-and-antigravity) on the daemon host.
- Install and update the **harness hooks** for [paseo-continuity](https://github.com/hypnotox/paseo-continuity) and [paseo-peers](https://github.com/hypnotox/paseo-peers) separately from their Paseo plugins. Follow each repository's README. If you used `opencode plugin add`, run `opencode plugin update` to update all outdated OpenCode package plugins.
- **Requirements and host setup:** Minimum Paseo versions, host tools and runtime requirements (such as `paseo`, `git`, `python3`, or `node:sqlite`), and OS notes live in each plugin's README.

## How they work together

Every plugin works on its own. Installing several together enables these integrations.

- Several plugins can host the [shared runtime](#shared-library) while keeping their own operations and data out of shared hooks and runtime checkpoints.
  - [Composer Sync](https://github.com/hypnotox/paseo-composer-sync#how-it-works) handles draft writes and subscriptions locally.
  - [Continuity](https://github.com/hypnotox/paseo-continuity#how-it-works) handles compaction, handoff and recovery locally, including resume notes and session history.
  - [KDE Agent Scopes](https://github.com/hypnotox/paseo-kde-agent-scopes#how-it-works) assigns systemd user scopes locally when an interactive agent launches.
  - [Multi Account](https://github.com/hypnotox/paseo-multi-account#how-accounts-are-kept-apart) selects logins and handles launch settings and usage reports locally.
  - [Peers](https://github.com/hypnotox/paseo-peers#how-it-works) keeps checkout paths and agent snapshots local. Its tools and harness hooks use the same rules to identify peers.
  - [Taskbook](https://github.com/hypnotox/paseo-taskbook#installation) handles board changes, agent tools and access decisions locally.
- [KDE Agent Scopes](https://github.com/hypnotox/paseo-kde-agent-scopes) and [Multi Account 0.4.0 or newer](https://github.com/hypnotox/paseo-multi-account#shared-provider-commands) share one command per provider on Linux. Codex and Antigravity can run on separate logins while KDE groups processes by agent. Antigravity subagent tracking stays available.
- With [Better Projects 0.4.1 or later](https://github.com/hypnotox/paseo-better-projects#agent-defaults) and [Multi Account 0.5.0 or later](https://github.com/hypnotox/paseo-multi-account#project-defaults-and-handoffs) on the same host, choose a Claude, Codex or Antigravity account in **Agent defaults** for a project, folder or profile. An explicit pick for the final provider takes priority, followed by the handoff account, the project choice and the provider default. Only enabled accounts qualify.
  - With Better Projects 0.5.0 and Multi Account 0.6.0 or later, **New workspace** previews the automatic account as you switch projects. For example, **Automatic · Work** follows the project, while selecting **Work** pins that account.
- [Workspace Titles](https://github.com/hypnotox/paseo-workspace-titles#how-it-works) preserves the active project key when an agent changes the topic with `set_titles`. When both plugins join the [shared runtime](#shared-library), [Better Projects](https://github.com/hypnotox/paseo-better-projects#organize-projects) rejects a topic that would be empty after removing the key. For example, with key `PP`, `PP - Design` is valid and `PP -` is rejected.
  - With or without Workspace Titles, [Better Projects 0.3.1 or later](https://github.com/hypnotox/paseo-better-projects#organize-projects) waits for Paseo to replace the initial prompt excerpt before adding the project key. If the excerpt is still there one minute after creation, Better Projects prefixes it. Untitled workspaces stay untitled.
- [Taskbook](https://github.com/hypnotox/paseo-taskbook#with-better-projects) suggests the [Better Projects](https://github.com/hypnotox/paseo-better-projects) key for a new board or highlights an existing match. On a parent board, turn on **Include descendants** to see tasks and notes from linked projects beneath it. Choose agent permissions separately under **Default access**. Moving projects leaves those permissions unchanged.
- [Continuity](https://github.com/hypnotox/paseo-continuity) records the predecessor agent ID on each handoff successor. Other plugins can read that ID even after a restart.
  - [paseo-multi-account](https://github.com/hypnotox/paseo-multi-account) keeps the predecessor's harness account on the successor.
  - [paseo-peers](https://github.com/hypnotox/paseo-peers) omits the predecessor from the successor's active peer list.
  - [paseo-taskbook](https://github.com/hypnotox/paseo-taskbook) inherits board access and transfers held items to the successor.
  - [paseo-workspace-titles](https://github.com/hypnotox/paseo-workspace-titles) carries the predecessor's custom prefix and active ordinal onto the successor.
- [AWF](https://github.com/hypnotox/paseo-awf) supplies version badges and the **AWF adopters** filter in [Better Projects](https://github.com/hypnotox/paseo-better-projects). Use version 0.3.0 or later of both plugins. Allow Better Projects where you open **Projects**, and install and allow AWF on each host whose versions you want to see. Hosts without AWF still show their projects.
- The project list uses AWF's local version records. For the in-session AWF pill, plugins in the [shared runtime](#shared-library) can transform or veto the version, counts and update comparison. Those hooks receive no project IDs, paths or document contents.

## Shared library

[paseo-plugin-core](https://github.com/hypnotox/paseo-plugin-core) provides [cross-plugin contracts](https://github.com/hypnotox/paseo-plugin-core#cross-plugin-contracts), utilities and CI defaults. Each plugin installs its own copy automatically. Core defines the shared names and data formats. Plugins register the handlers and implement the features.

Plugin authors can opt into the [shared server runtime](https://github.com/hypnotox/paseo-plugin-core/blob/main/runtime.md) to run modules and intercept operations across plugins. The newest active copy of core among participating plugins hosts the worker. SQLite preserves checkpoints when another copy takes over. No separate core installation is needed.

## Issues and license

Issues are disabled on this index repository; open bug reports and feature requests in the relevant plugin repository.

This catalog is licensed under the [MIT License](LICENSE). Check each linked repository for its own license terms.
