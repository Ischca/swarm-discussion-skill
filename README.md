# swarm-discussion

**Team-based + Messaging Multi-Agent Discussion Skill for Claude Code**

Multiple experts launch as independent subagents and engage in "true discussions" through messaging, challenging and supplementing each other.

## Features

- **Team-based Architecture**: Compose teams using the Teammate API
- **Messaging-based Dialogue**: Experts communicate directly with each other
- **Statement → Rebuttal → Counter-rebuttal**: True discussion, not just parallel statements
- **Dynamic Expert Generation**: Automatically define appropriate experts based on the topic
- **Complete Evidence Preservation**: Save all messages chronologically
- **User Participation**: Use `AskUserQuestion` for direction confirmation

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  Discussion Team                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐   │
│  │ Expert 1   │ │ Expert 2   │ │ Contrarian │ │Cross-Domain│   │
│  │ (subagent) │◄──────────────►│ (subagent) │◄─────────────►│   │
│  │  inbox ◄───┼──── messages ──┼──► inbox   │  messages    │   │
│  └─────┬──────┘ └─────┬──────┘ └─────┬──────┘ └─────┬──────┘   │
│        │              │              │              │            │
│        └──────────────┴──────┬───────┴──────────────┘            │
│                              │                                   │
│                    ┌─────────▼─────────┐                         │
│                    │    Moderator      │                         │
│                    │  - Present topics │                         │
│                    │  - Facilitate     │                         │
│                    │  - Convergence    │                         │
│                    └───────────────────┘                         │
└─────────────────────────────────────────────────────────────────┘
```

## Installation

### Option 1: One-click install (Recommended)

Add this skill to Claude Code with a single click:

[![Add to Claude Code](https://img.shields.io/badge/Add%20to-Claude%20Code-blue?style=for-the-badge)](https://claude.ai/add-skill?url=https://github.com/Ischca/swarm-discussion-skill)

### Option 2: Manual install via CLI

```bash
claude mcp add-skill https://github.com/Ischca/swarm-discussion-skill
```

### Option 3: Clone to skills directory

Clone this repository to `~/.claude/skills/`:

```bash
cd ~/.claude/skills
git clone https://github.com/Ischca/swarm-discussion-skill.git swarm-discussion
```

Or manually place `SKILL.md` in `~/.claude/skills/swarm-discussion/`.

## Usage

```
/swarm-discussion "Microservice Transaction Management"
```

### Discussion Flow

1. **Initialization**: Analyze theme and dynamically define appropriate experts
2. **User Confirmation**: Confirm expert composition
3. **Round Execution**:
   - Moderator: Present topic
   - Dynamic Experts: Initial statements (parallel)
   - Contrarian: Rebuttals
   - Dynamic Experts: Counter-rebuttals
   - Cross-Domain: Alternative perspective
   - Moderator: Convergence/synthesis
4. **Next Action Confirmation**: Deep dive / Different topic / Synthesize / Pause
5. **Synthesis Phase**: Summarize the entire discussion and generate artifacts

## Fixed Roles

| Role | Responsibility |
|------|----------------|
| **Moderator** | Facilitate discussion, present topics, determine convergence |
| **Historian** | Record statements, synthesize, generate summaries |
| **Contrarian** | Question assumptions, present counterarguments |
| **Cross-Domain** | Provide analogies from other fields |

## Dynamic Experts

3-4 experts are automatically generated based on the topic:

```json
{
  "id": "database-expert",
  "name": "Database Expert",
  "expertise": ["RDB", "NoSQL", "Distributed DB"],
  "thinkingStyle": "pragmatic",
  "bias": "Prioritizes practicality and performance"
}
```

## Evidence/Traces

Discussions are saved to `~/.claude/discussions/{id}/`:

```
discussions/{id}/
├── manifest.json           # Metadata
├── personas/               # Expert definitions
├── rounds/                 # All messages from each round
├── artifacts/              # Synthesis results
│   ├── synthesis.md
│   └── open-questions.md
└── context/
    └── summary.md          # Resume context
```

## Use Cases

- Approaches to exceed CAP theorem limitations in distributed systems
- Fundamental solutions to LLM hallucination problems
- Optimal approaches for legacy system modernization
- Exploring solutions for uncharted technical challenges

## Important Notes

- Each expert launches as a subagent, so **API calls increase**
- 5-10 Task/Teammate calls per round
- Recommended for use only when deep discussion is needed

## License

MIT
