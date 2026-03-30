# Claude Workflows

### Production-ready Claude Code setups you can clone and ship with.

Each workflow is a complete, validated, drop-in configuration for Claude Code — optimized for a specific development use case. Clone the repo, customize `CLAUDE.md`, and start building.

---

## Available Workflows

| Workflow | Repo | Use Case | Commands | Agents | Skills | Status |
|----------|------|----------|----------|--------|--------|--------|
| **AI-Native SaaS** | [claude-workflow-ai-saas](https://github.com/daniyalmalikoo7/claude-workflow-ai-saas) | Build AI-powered SaaS products from zero to launch | 14 | 5 | 5 | ✅ v2.0.0 |
| Infrastructure & DevOps | claude-workflow-devops | IaC, CI/CD, cloud infrastructure automation | — | — | — | 📋 Planned |
| Agentic Systems | claude-workflow-agentic | Multi-agent orchestration, agent teams | — | — | — | 📋 Planned |
| RAG Pipelines | claude-workflow-rag | RAG systems, vector DBs, retrieval chains | — | — | — | 📋 Planned |
| API Backend | claude-workflow-api | API-first backend development | — | — | — | 📋 Planned |
| Mobile Apps | claude-workflow-mobile | React Native / Flutter development | — | — | — | 📋 Planned |
| Data Engineering | claude-workflow-data | Data pipelines, ETL, analytics | — | — | — | 📋 Planned |
| Open Source Libraries | claude-workflow-oss | Open source package development | — | — | — | 📋 Planned |

---

## How to Choose

**Building an AI-powered product?** → [claude-workflow-ai-saas](https://github.com/daniyalmalikoo7/claude-workflow-ai-saas)
Start here if your product has AI at its core — includes prompt versioning, hallucination guards, fallback chains, eval pipelines, and cost tracking that no other setup provides.

**Setting up infrastructure?** → claude-workflow-devops *(coming soon)*
Terraform, Docker, Kubernetes, CI/CD pipelines, monitoring stacks.

**Building multi-agent systems?** → claude-workflow-agentic *(coming soon)*
Agent orchestration, Claude Code SDK, sub-agent patterns, agent teams.

**Building RAG/search?** → claude-workflow-rag *(coming soon)*
Vector databases, embedding pipelines, retrieval chains, evaluation.

---

## Quick Start (Any Workflow)

```bash
# 1. Clone the workflow you need
git clone https://github.com/daniyalmalikoo7/claude-workflow-ai-saas.git my-project

# 2. Customize CLAUDE.md with your project details
cd my-project
# Edit CLAUDE.md — replace [PROJECT_NAME], [Stack], [Deployment]

# 3. Start Claude Code and begin
claude
/explore I want to build [describe your product]
```

---

## What's Inside Every Workflow

Each workflow ships with the same validated structure:

```
.claude/
├── commands/    # Slash commands — your engineering team
├── agents/      # Subagents — background specialists  
├── skills/      # Reusable knowledge — patterns + code
├── hooks/       # Automated guardrails — security, formatting
└── settings.json
.github/workflows/  # CI/CD pipeline
.mcp.json           # MCP server integrations
.env.example        # Environment variables
CLAUDE.md           # Project brain
docs/               # Architecture, prompts, runbooks
```

---

## Design Philosophy

1. **One workflow, one repo** — clone exactly what you need, nothing more
2. **Self-contained** — every repo works independently out of the box
3. **Validated** — every cross-reference checked, every count accurate
4. **Production-grade** — security hooks, CI/CD, monitoring, error handling
5. **Opinionated** — real decisions, not options. Customize after you understand why.

---

## Inspired By

These workflows synthesize patterns from the best Claude Code setups:

- [anthropics/claude-code](https://github.com/anthropics/claude-code) — Official reference
- [obra/superpowers](https://github.com/obra/superpowers) — Development methodology (93K+ stars)
- [garrytan/gstack](https://github.com/garrytan/gstack) — Role-based engineering team (47K+ stars)
- [trailofbits/claude-code-config](https://github.com/trailofbits/claude-code-config) — Security-first defaults
- [Anthropic best practices](https://code.claude.com/docs/en/best-practices) — Official guidance

---

## License

MIT — Use these to build something great.
