# My AI Toolbox

Private, curated reference for selecting external tooling across coding, research, design and automation projects.

**36 cataloged GitHub repositories** (as of 2026-11-15). Cataloged does **not** mean installed, connected, reviewed for security or available to every agent.

## Files

- [tools-registry.md](tools-registry.md) — all 36 repositories, classifications, potential applications, limitations, and suggested combinations.
- [AGENTS.md](AGENTS.md) — Codex / coding-agent guidance when this repository is in scope.
- [integrations.md](integrations.md) — activation, compatibility, permissions and security guidance.
- [.agents/skills/toolbox-router/SKILL.md](.agents/skills/toolbox-router/SKILL.md) — first-party Codex skill for selecting relevant entries from the registry.

## Make this toolbox available in Codex on Windows

### Step 1: Clone the private registry locally

Open PowerShell in your own Windows session. Requires Git and GitHub authentication to the private repository.

```powershell
git clone https://github.com/nimamaliev/my-ai-toolbox.git "$HOME\Documents\my-ai-toolbox"
```

If already cloned, run `git -C "$HOME\Documents\my-ai-toolbox" pull --ff-only` instead. Verify that GitHub authentication works before troubleshooting Codex.

### Step 2: Add global Codex instructions

Codex reads `%USERPROFILE%\.codex\AGENTS.md` on Windows (unless `CODEX_HOME` is customized). Add these instructions **without overwriting any existing instructions**:

```markdown
## My AI toolbox
For projects that could benefit from external libraries, agent skills, MCP tools or open-source apps,
consult the local registry at ~/Documents/my-ai-toolbox/tools-registry.md and its integrations.md.
Match the task to relevant entries and prefer already-available built-in capabilities.
Do not assume cataloged tools are installed or available.
Never install third-party code, connect external accounts, submit applications,
publish/deploy, or spend money without my explicit approval.
If the registry is missing or outdated, say so and ask before making changes.
```

PowerShell to inspect the file before editing:

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex" | Out-Null
notepad "$HOME\.codex\AGENTS.md"
```

### Step 3 (optional): Make the registry router a global Codex skill

Codex scans `$HOME/.agents/skills` for user-wide skills. After you have reviewed the instructions in this repository, copy the **first-party instruction-only** router skill:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills\toolbox-router" | Out-Null
Copy-Item "$HOME\Documents\my-ai-toolbox\.agents\skills\toolbox-router\SKILL.md" "$HOME\.agents\skills\toolbox-router\SKILL.md"
```

This installs only a local instruction file authored for your own toolbox, **not** any of the 36 third-party projects. Its instructions still need access to the registry on disk. Open a fresh Codex session to pick up changes if necessary.

### Step 4: Test in your Codex app

Open a new task and ask:

> Read my global AGENTS.md and the local my-ai-toolbox registry. Which registered tools would help build a job-search dashboard? Do not install anything.

Codex should name relevant entries, report access honestly, and suggest a safe plan.

## Important limitations

- Connecting ChatGPT to GitHub does **not** automatically mount that private repo in the local Codex app; clone it on the machine where Codex runs.
- A repo-level `AGENTS.md` applies to that repository (and its nested working directories), not all other repositories.
- Global `~/.codex/AGENTS.md` can point Codex to the cloned registry for other projects.
- A GitHub registry entry is not an executable Codex skill or connected MCP server.
- Codex works with specific installed tools and granted permissions only. Get explicit approval before third-party installation or execution.
- Run `git pull` periodically to synchronize new registry additions with the local clone.

## Adding new repositories

Inspect upstream docs, determine whether each entry is an agent skill, MCP server, framework, API, app, library or dataset, and record compatibility, privacy, cost and status. Avoid duplicates. The user has excluded `codecrafters-io/build-your-own-x` (software engineering education).
