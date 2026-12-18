---
title: Awesome Claude Code Subagents
summary: A curated collection of 161+ specialized Claude Code subagents, organized across 10 categories.
date_published: 2026-12-18T10:30:05+01:00
keywords:ai,claude,agents
external_url: https://github.com/VoltAgent/awesome-claude-code-subagents
---

# [%title]

[%summary]

[Awesome Claude Code Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) is an open source (MIT) catalog maintained by VoltAgent. Each subagent is a Markdown file with a name, a description of when Claude Code should call it, the tools it may use, and a system prompt. A subagent runs in its own context window, so a code review or a database task stays out of the main conversation.

The agents are grouped into ten categories. Each category is also a Claude Code plugin:

- Core Development (`voltagent-core-dev`). API design, authentication, backend, frontend, fullstack, mobile, GraphQL, and microservices.
- Language Specialists (`voltagent-lang`). TypeScript, Java, Kotlin, Spring Boot, Python, Go, Rust, PHP, and other language experts.
- Infrastructure (`voltagent-infra`). Docker, Kubernetes, Terraform, CI/CD, SRE, and cloud architecture.
- Quality and Security (`voltagent-qa-sec`). Code review, testing, debugging, accessibility, and security audits.
- Data and AI (`voltagent-data-ai`). Data engineering, machine learning, LLMs, PostgreSQL, and prompts.
- Developer Experience (`voltagent-dev-exp`). Build systems, CLIs, documentation, Git workflows, and MCP.
- Specialized Domains (`voltagent-domains`). Payments, IoT, embedded systems, email, and other domain work.
- Business and Product (`voltagent-biz`). Product management, technical writing, and backlog grooming.
- Meta and Orchestration (`voltagent-meta`). Multi-agent coordination. It works best with the other categories installed.
- Research and Analysis (`voltagent-research`). Search, market research, experiments, and competitive analysis.

## Install as a Claude Code plugin

```bash
claude plugin marketplace add VoltAgent/awesome-claude-code-subagents
claude plugin install voltagent-lang
```

Swap `voltagent-lang` for any plugin name above. `voltagent-lang` includes `java-architect`, `kotlin-specialist`, and `spring-boot-engineer`.

## Interactive installer

Clone the repository and run `install-agents.sh`. The script lets you browse categories and install or uninstall agents.

```bash
git clone https://github.com/VoltAgent/awesome-claude-code-subagents.git
cd awesome-claude-code-subagents
./install-agents.sh
```

The same script can download the agents without a clone. It needs `curl`.

```bash
curl -sO https://raw.githubusercontent.com/VoltAgent/awesome-claude-code-subagents/main/install-agents.sh
chmod +x install-agents.sh
./install-agents.sh
```

## Copy the files yourself

Copy the agent Markdown files to:

- `~/.claude/agents/` to use them in every project
- `.claude/agents/` to use them in the current project

A project agent with the same name overrides the global one.

Once an agent is installed, Claude Code can call it when the task fits, or you can ask for it:

```
Have the code-reviewer subagent analyze my latest commits
```

Read an agent file before you rely on it.
