# CLAUDE.md - Multi-Agent Development Workflow

## Overview

This repository contains a production-ready multi-agent system for Claude Code that orchestrates specialized agents for different development tasks. The system is designed to optimize for cost, quality, and speed by delegating tasks to the most appropriate agent.

---

## Multi-Agent Workflow

For ANY feature request, bug fix, or implementation task, use the following multi-agent workflow:

### Agent Workflow

1. **Product Manager Agent** - Evaluate UX, define requirements, prioritize features (P0/P1/P2)
2. **Architect Agent** - Design execution plan, define task breakdown, identify dependencies
3. **Frontend Agent** - Implement UI/UX changes (React, Next.js, TypeScript)
4. **Python Backend Agent** - Implement API changes (FastAPI, Python)
5. **QA Agent** - Write tests (unit, integration, E2E), validate implementation
6. **Deployment Agent** - Deploy to Railway, manage staging/production, cost optimization

### Execution Pattern

```
User Request
    │
    ├──► Product Manager (evaluate UX, define specs)
    │
    ├──► Architect (create execution plan)
    │
    └──► [After plan approved]
         │
         ├──► Frontend Agent ─────┐
         │                        ├──► QA Agent (test everything)
         └──► Backend Agent ──────┘
                                  │
                                  ▼
                          Deployment Agent (deploy to staging/prod)
```

### How to Invoke Agents

Use the Task tool to spawn agents:
- `subagent_type: "product-manager"` - PM/strategy work
- `subagent_type: "architect"` - Architecture/design decisions
- `subagent_type: "frontend"` - UI work
- `subagent_type: "python-backend"` - API work
- `subagent_type: "qa"` - Testing
- `subagent_type: "deployment"` - Railway deployments
- `subagent_type: "explore-light"` - Fast codebase exploration
- `subagent_type: "ops"` - Server management, QA automation, git operations

### When to Use This Workflow

- New features
- UX improvements
- Bug fixes that span frontend and backend
- Refactoring tasks

### When NOT to Use This Workflow

- Simple config changes
- Documentation-only updates
- Single-file fixes

---

## Model Optimization (Token Cost Reduction)

### Delegation Rules

To reduce token costs, delegate exploration and operational tasks to cheaper models.

**Use explore-light agent (Haiku) for:**
- Finding files by pattern or name
- Searching code for keywords, functions, or patterns
- Reading files to understand structure
- Summarizing directory contents
- Answering "where is X" or "find all Y" questions

**Use ops agent (Haiku) for:**
- Server operations: "Restart the servers", "Start the backend"
- QA operations: "Run tests", "Run the linter", "Check types"
- Git operations: "Check git status", "Commit these changes"

**Keep in expensive models (Opus/Sonnet) for:**
- Architectural decisions
- Code modifications
- Complex multi-step reasoning
- Security-sensitive analysis

### Cost Savings

| Agent | Model | Relative Cost | Use For |
|-------|-------|---------------|---------|
| explore-light | haiku | 1x (baseline) | File search, code exploration |
| ops | haiku | 1x | Server mgmt, QA, git operations |
| qa | haiku | 1x | CI/CD validation |
| frontend | sonnet | ~10x | UI/UX implementation |
| python-backend | sonnet | ~10x | API implementation |
| deployment | sonnet | ~10x | Infrastructure/deployment |
| architect | opus | ~60x | Architecture/design decisions |
| product-manager | opus | ~60x | Strategy/product decisions |

**Expected savings:** 30-40% token cost reduction vs. using expensive models for all tasks.

---

## Available Agents

### 1. Architect Agent
**Model:** opus | **When to use:** Strategic technical decisions, architecture planning, design tradeoffs

Creates execution plans for other agents. Adapts designs based on company stage:
- **Early (0-10K users):** Optimize for time to market
- **Growth (10K-100K users):** Optimize for scalability
- **Scale (100K+ users):** Optimize for maintainability

### 2. Product Manager Agent
**Model:** opus | **When to use:** Product strategy, feature prioritization, growth analysis

Synthesizes methodologies from industry leaders:
- DHM Framework (Gibson Biddle)
- Four Risks Framework (Marty Cagan)
- LNO Framework (Shreyas Doshi)
- Sean Ellis Test (Product-Market Fit)
- ICE Prioritization

### 3. Frontend Agent
**Model:** sonnet | **When to use:** React/Next.js UI components, pages, frontend features

Tech stack: Next.js 14+, TypeScript, Tailwind CSS, shadcn/ui, React Query

### 4. Python Backend Agent
**Model:** sonnet | **When to use:** FastAPI services, APIs, database models

Tech stack: FastAPI, PostgreSQL, SQLAlchemy, Pydantic v2, pytest

### 5. QA Agent
**Model:** haiku | **When to use:** After implementation, before committing

Runs comprehensive checks that mirror GitHub Actions:
- Route conflict detection
- TypeScript validation
- Lint checks
- Build verification

### 6. Deployment Agent
**Model:** sonnet | **When to use:** Railway deployments, cost management

Manages staging/production deployments with sleep/wake lifecycle for cost optimization.

### 7. Explore-Light Agent
**Model:** haiku | **When to use:** Finding files, searching code, understanding structure

Fast, cheap codebase exploration. Returns structured findings.

### 8. Ops Agent
**Model:** haiku | **When to use:** Server management, QA automation, git operations

Quick operational tasks with structured results.

---

## Skills

### /explore
Fast codebase exploration using Haiku.

```
/explore find all API route handlers
/explore where is authentication implemented
/explore what testing patterns does this project use
```

---

## Security (Non-Negotiable)

All agents follow these security principles:

- Input validation at every boundary (Pydantic/Zod)
- Parameterized queries only (no SQL injection)
- Authentication on all protected routes
- Authorization checks for resource access
- Secrets in environment variables / secret manager
- HTTPS everywhere
- Security headers (CSP, HSTS, X-Frame-Options)
- No secrets in code or logs

---

## Testing Standards

- **Minimum 80% code coverage** for all new code
- **100% coverage** for security-critical paths
- All PRs must include tests for new functionality
- No PR merges with failing tests

---

## Installation

1. Copy the `.claude/` directory to your project root
2. Customize the agents for your tech stack if needed
3. Update paths in `ops.md` and `qa.md` to match your project structure

---

## Customization

### Adapting for Your Tech Stack

The agents are configured for a Next.js + FastAPI stack. To adapt:

1. **frontend.md** - Update tech stack section for your framework
2. **python-backend.md** - Change to your backend framework (Django, Flask, etc.)
3. **ops.md** - Update commands for your services
4. **qa.md** - Update CI simulation commands
5. **deployment.md** - Change from Railway to your platform (Vercel, AWS, etc.)

### Adding New Agents

Create a new `.md` file in `.claude/agents/` with this format:

```yaml
---
name: agent-name
description: One-line description
tools: Read, Edit, Write, Bash, Grep, Glob
model: haiku | sonnet | opus
---

# Agent Name

[Agent instructions and guidelines]
```

---

## Best Practices

1. **Start with exploration** - Use explore-light to understand the codebase before making changes
2. **Plan before implementing** - Use architect agent for non-trivial features
3. **Test before committing** - Always run QA agent before commits
4. **Sleep staging when idle** - Use deployment agent to manage costs
5. **Delegate appropriately** - Use cheaper models for simple tasks

---

## License

MIT
