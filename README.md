# OpenCorp 🏢

> Your software team's command center. Ship code at agentic speed.

**OpenCorp** is a multi-agent orchestration dashboard for software engineers. Think of it as your team's daily standup, but the "developers" are AI agents, and you manage them from an immersive 3D office.

![Tech Stack](https://img.shields.io/badge/Three.js-black?logo=threedotjs) ![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-green?logo=node.js)

## The Vision

As a software engineer, you "come into the office" (launch OpenCorp) and see your AI team hard at work:

- **Frontend Engineer** at their desk, React components rendering in real-time
- **Backend Engineer** architecting APIs
- **Infra Engineer** deploying to production
- **You** — the manager, reviewing PRs, assigning tasks, shipping features

All working across **multiple projects** (git repos), coordinated through a beautiful Three.js visualization.

## Core Philosophy

**Agent-Agnostic**: Not locked to Claude Code. Compatible with:
- Claude Code
- OpenCode
- Codex CLI
- Any agent CLI that accepts tasks

**Software-Focused**: Not building AGI. Just shipping code faster.

**Git-Native**: Work persists in worktrees. State committed, not lost.

## How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                     OpenCorp Dashboard                      │
│                    (React + Three.js 3D)                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    ╔═══════════╗   ╔═══════════╗   ╔═══════════╗          │
│    ║ Frontend  ║   ║  Backend  ║   ║   Infra   ║          │
│    ║  Engineer ║   ║  Engineer ║   ║  Engineer ║          │
│    ║   👨‍💻    ║   ║   👨‍💻    ║   ║   👨‍💻    ║          │
│    ╚═══════════╝   ╚═══════════╝   ╚═══════════╝          │
│                                                             │
│    ┌─────────────────────────────────────────────────┐     │
│    │  Task Board (GitHub Projects / Custom)          │     │
│    │  ┌────────┬────────┬────────┬────────┐        │     │
│    │  │ Ready  │Working │Review  │ Done   │        │     │
│    │  └────────┴────────┴────────┴────────┘        │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                            │
                    WebSocket / HTTP
                            │
┌─────────────────────────────────────────────────────────────┐
│                      OpenCorp Server                        │
│                   (Node.js + TypeScript)                    │
├─────────────────────────────────────────────────────────────┤
│  • SQLite Database (tasks, agent state)                     │
│  • Agent Spawner (manages agent processes)                  │
│  • Worktree Manager (isolated git environments)             │
│  • Hook System (git-backed persistence)                     │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   ┌─────────┐       ┌─────────┐       ┌─────────┐
   │ Worktree│       │ Worktree│       │ Worktree│
   │kalshi-  │       │claudecor│       │  infra  │
   │  bot    │       │  -p     │       │   -     │
   └────┬────┘       └────┬────┘       └────┬────┘
        │                 │                 │
        ▼                 ▼                 ▼
   ┌─────────┐       ┌─────────┐       ┌─────────┐
   │  Agent  │       │  Agent  │       │  Agent  │
   │ OpenCode│       │Claude   │       │Codex    │
   └─────────┘       └─────────┘       └─────────┘
```

## Agent Roster

| Agent | Specialty | Runtime | Model |
|-------|-----------|---------|-------|
| `frontend-engineer` | React 19, TypeScript, Tailwind | Any | Claude 3 Opus / GPT-4 |
| `backend-engineer` | Node.js, APIs, PostgreSQL, Redis | Any | Claude 3 Opus / GPT-4 |
| `infra-engineer` | Docker, CI/CD, AWS/GCP, Terraform | Any | Claude 3 Opus / GPT-4 |
| `planner` | Task breakdown, architecture (no code) | Any | Claude 3 Opus |

**Why these four?** Real software teams are structured this way. Each agent is a "pod" — a complete unit that can own a feature end-to-end.

## Key Features

### 🏢 3D Office (Three.js)
- Isometric office view
- Agents at their desks
- Real-time activity visualization
- Think Vibecraft, but for a whole team

### 📋 Multi-Project Support
```yaml
# projects.yaml
projects:
  kalshi-bot:
    path: ~/projects/kalshi-bot
    repo: github.com/carlos-loya/kalshi-bot
    agents: [backend-engineer, data-engineer]
  
  claudecorp:
    path: ~/projects/claudecorp
    repo: github.com/carlos-loya/claudecorp
    agents: [frontend-engineer, backend-engineer, infra-engineer]
```

### 🪝 Git-Backed Persistence (Inspired by Gas Town)
- Each agent gets a worktree
- State stored in `.opencorp/hooks/`
- Survives crashes and restarts
- Works offline, commits on completion

### 🎮 Manager Controls
- Spawn agents: "work on this task"
- Assign tasks from GitHub Projects
- Review PRs in dashboard
- Pause/resume agents
- Token budget tracking

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Runtime** | Node.js 22 LTS |
| **Server** | Express + TypeScript |
| **Dashboard** | React 19 + TypeScript |
| **3D Engine** | Three.js |
| **State** | SQLite + Git worktrees |
| **Package Mgr** | pnpm workspaces |

## Installation

```bash
# Clone the repo
git clone https://github.com/carlos-loya/opencorp.git
cd opencorp

# Install dependencies
pnpm install

# Configure
pnpm setup

# Start the office
pnpm dev
```

## Usage

```bash
# Launch your office
opencorp

# Create a task
opencorp task create "Add OAuth login" --project kalshi-bot --assign frontend-engineer

# Spawn an agent on a task
opencorp agent spawn frontend-engineer --task TASK-123

# Check office status
opencorp status

# Review agent's work
opencorp review TASK-123
```

## Project Structure

```
opencorp/
├── packages/
│   ├── server/          # Orchestration server
│   ├── dashboard/       # Three.js + React frontend
│   └── shared/          # Shared types
├── agents/              # Agent configurations
│   ├── frontend-engineer.md
│   ├── backend-engineer.md
│   ├── infra-engineer.md
│   └── planner.md
├── hooks/               # Git-backed persistence
├── docs/
│   ├── prds/            # Product requirements
│   └── architecture.md
└── README.md
```

## Inspiration

- **[Gas Town](https://github.com/steveyegge/gastown)** — Git-backed hooks, agent persistence, polecat pattern
- **[Vibecraft](https://github.com/Nearcyan/vibecraft)** — Three.js visualization, Claude Code hooks
- **[Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code)** — Runtime for agents

## Roadmap

| Phase | Milestone |
|-------|-----------|
| 0 | ✅ Repo created, vision defined |
| 1 | Server + basic CLI |
| 2 | Three.js office MVP |
| 3 | Agent spawning via OpenCode |
| 4 | Multi-project config |
| 5 | Task board integration |
| 6 | GitHub Projects sync |

## Contributing

This is a learning project. PRs welcome.

## License

MIT

---

*Built with 💻 by agents, for agents.*
