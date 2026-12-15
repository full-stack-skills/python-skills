<div align="center">

# python-skills

**Python development, frameworks, architecture, testing and operations**

[![GitHub](https://img.shields.io/badge/github-full--stack--skills%2Fpython-skills-green.svg)](https://github.com/full-stack-skills/python-skills)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-purple.svg)](https://agentskills.io)

English | [简体中文](./README.zh-CN.md)

[Introduction](#-introduction) ·
[Install](#-install) ·
[Skills](#-skills) ·
[Supported Agents](#-supported-agents) ·
[Ecosystem](#-ecosystem)

</div>

---

## 📖 Introduction

**Python Skills** is a curated collection of Agent Skills for AI coding agents, part of the [Full Stack Skills](https://github.com/partme-ai/full-stack-skills) ecosystem maintained by [PartMe.AI](https://github.com/partme-ai).

This package includes **19 skills**. Each skill is a self-contained `SKILL.md` file that AI agents load on-demand.

## 📦 Install

```bash
npx skills add full-stack-skills/python-skills
```

Or install specific skills:

```bash
npx skills add full-stack-skills/python-skills --skill <skill-name>
```

## 🎯 Skills (19)

| Skill | Description |
|-------|-------------|
| `python-django` | Provides comprehensive guidance for Django framework including models, views, templates, forms, admin, REST framework... |
| `python-fastapi` | Provides comprehensive guidance for FastAPI framework including routing, request validation, dependency injection, as... |
| `python-flask` | Provides comprehensive guidance for Flask framework including routing, templates, forms, database integration, extens... |
| `python-anti-patterns` | Identify and fix common Python pitfalls. |
| `python-architecture-patterns` | Plan service boundaries and layered, hexagonal or domain-driven architectures. |
| `python-background-jobs` | Design background jobs, workers and asynchronous task processing. |
| `python-coding-conventions` | Apply Python formatting, naming and documentation conventions. |
| `python-configuration` | Manage application settings and environment-specific configuration. |
| `python-design-patterns` | Choose design patterns and simplify Python abstractions. |
| `python-error-handling` | Validate inputs, model exceptions and handle partial failures. |
| `python-fastapi-templates` | Start a FastAPI project with reusable application and test templates. |
| `python-observability` | Instrument Python services with logs, metrics and traces. |
| `python-packaging` | Structure, build and distribute Python packages. |
| `python-performance-optimization` | Profile Python workloads and address bottlenecks. |
| `python-project-structure` | Organize modules, packages and public interfaces. |
| `python-resilience` | Bound timeouts and retries for transient failures. |
| `python-resource-management` | Use context managers and clean up resources. |
| `python-testing-patterns` | Write tests with pytest fixtures, mocks and parametrization. |
| `python-type-safety` | Use type hints, generics and static checking. |

## 🤖 Supported Agents

Works with [Claude Code](https://code.claude.com), [Codex](https://developers.openai.com/codex), [Cursor](https://cursor.com), [OpenCode](https://opencode.ai), [Gemini CLI](https://geminicli.com), [GitHub Copilot](https://github.com/features/copilot), [Windsurf](https://codeium.com/windsurf), and [70+ others](https://agentskills.io/clients).

### Claude Code Installation

**Option 1: npx skills CLI (Recommended)**

```bash
npx skills add full-stack-skills/python-skills
```

**Option 2: Manual Installation**

```bash
git clone https://github.com/full-stack-skills/python-skills.git
cp -r python-skills/skills/* .claude/skills/
```

For more details, see the [Claude Code Skills Guide](https://code.claude.com/docs/en/skills) and [Agent Skills Spec](https://agentskills.io/).

## 🌐 Ecosystem

| Resource | Link |
|----------|------|
| **Full Stack Skills** | [github.com/partme-ai/full-stack-skills](https://github.com/partme-ai/full-stack-skills) |
| **All Skill Groups** | [github.com/full-stack-skills](https://github.com/full-stack-skills) |
| **Agent Skills Spec** | [agentskills.io](https://agentskills.io) |
| **Skills CLI** | [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) |

## 📄 License

Apache 2.0 — see [LICENSE](LICENSE).

Third-party attribution notices: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
