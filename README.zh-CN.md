<div align="center">

# python-skills

**Python development, frameworks, architecture, testing and operations**

[![GitHub](https://img.shields.io/badge/github-full--stack--skills%2Fpython-skills-green.svg)](https://github.com/full-stack-skills/python-skills)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-兼容-purple.svg)](https://agentskills.io)

[English](./README.md) | 简体中文

[简介](#-简介) ·
[安装](#-安装) ·
[技能列表](#-技能列表) ·
[支持的智能体](#-支持的智能体) ·
[生态](#-生态)

</div>

---

## 📖 简介

**Python 技能** 是一组 AI 编码智能体技能，属于 [Full Stack Skills](https://github.com/partme-ai/full-stack-skills) 生态，由 [PartMe.AI](https://github.com/partme-ai) 维护。

本包包含 **19 个技能**。每个技能是一个独立的 `SKILL.md` 文件，AI 智能体按需加载。

## 📦 安装

```bash
npx skills add full-stack-skills/python-skills
```

或按需安装特定技能：

```bash
npx skills add full-stack-skills/python-skills --skill <skill-name>
```

## 🎯 技能列表 (19)

| 技能 | 描述 |
|------|------|
| `python-django` | Provides comprehensive guidance for Django framework including models, views, templates, forms, admin, REST framework... |
| `python-fastapi` | Provides comprehensive guidance for FastAPI framework including routing, request validation, dependency injection, as... |
| `python-flask` | Provides comprehensive guidance for Flask framework including routing, templates, forms, database integration, extens... |
| `python-anti-patterns` | 识别并修正 Python 常见反模式。 |
| `python-architecture-patterns` | 划分服务边界，选择分层、六边形架构或领域驱动设计。 |
| `python-background-jobs` | 设计后台作业、工作进程与异步任务处理。 |
| `python-coding-conventions` | 统一 Python 格式、命名和文档约定。 |
| `python-configuration` | 管理应用设置与环境配置。 |
| `python-design-patterns` | 选择适合业务的设计模式并简化 Python 抽象。 |
| `python-error-handling` | 校验输入，设计异常层次与部分失败的处理方式。 |
| `python-fastapi-templates` | 使用可复用的应用和测试模板创建 FastAPI 项目。 |
| `python-observability` | 为 Python 服务接入日志、指标和调用链追踪。 |
| `python-packaging` | 组织、构建和分发 Python 包。 |
| `python-performance-optimization` | 分析 Python 工作负载并优化性能瓶颈。 |
| `python-project-structure` | 组织模块、包和公开接口。 |
| `python-resilience` | 为瞬时故障设置超时、退避和重试上限。 |
| `python-resource-management` | 使用上下文管理器，确保资源正确释放。 |
| `python-testing-patterns` | 用 pytest 夹具、模拟对象和参数化测试验证行为。 |
| `python-type-safety` | 使用类型注解、泛型和静态检查。 |

## 🤖 支持的智能体

适用于 [Claude Code](https://code.claude.com)、[Codex](https://developers.openai.com/codex)、[Cursor](https://cursor.com)、[OpenCode](https://opencode.ai)、[Gemini CLI](https://geminicli.com)、[GitHub Copilot](https://github.com/features/copilot)、[Windsurf](https://codeium.com/windsurf) 及 [70+ 其他平台](https://agentskills.io/clients)。

### Claude Code 安装

**方式一：npx skills CLI（推荐）**

```bash
npx skills add full-stack-skills/python-skills
```

**方式二：手动安装**

```bash
git clone https://github.com/full-stack-skills/python-skills.git
cp -r python-skills/skills/* .claude/skills/
```

更多详情请参阅 [Claude Code 技能指南](https://code.claude.com/docs/en/skills) 和 [Agent Skills 规范](https://agentskills.io/)。

## 🌐 生态

| 资源 | 链接 |
|------|------|
| **Full Stack Skills** | [github.com/partme-ai/full-stack-skills](https://github.com/partme-ai/full-stack-skills) |
| **全部技能组** | [github.com/full-stack-skills](https://github.com/full-stack-skills) |
| **Agent Skills 规范** | [agentskills.io](https://agentskills.io) |
| **Skills CLI** | [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) |

## 📄 许可证

Apache 2.0 — 详见 [LICENSE](LICENSE)。

第三方组件归属声明：详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
