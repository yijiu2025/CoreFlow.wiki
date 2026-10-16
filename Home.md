# CoreFlow 维基

> 这一页是维基的门户：项目是什么、现在到哪了、东西都在哪。
> 深度文档在 [docs/ 文档站](https://github.com/yijiu2025/CoreFlow/tree/main/docs)（VitePress），本页只做导航与状态快照，不重复它。

## 一句话介绍

CoreFlow 是一个企业级全栈安全平台：**OAuth 2.1 授权中心 + Web 应用防火墙 + PBAC 权限系统**。一个 Fastify v5 后端，带多个 Vue 3 前端应用。

## 快速导航

| 我想… | 去哪里 |
| --- | --- |
| 跑起来、看架构、配环境变量 | [README](https://github.com/yijiu2025/CoreFlow#readme) |
| 查开发规范 / API 约定 / 发版规则 | [文档站 docs/](https://github.com/yijiu2025/CoreFlow/tree/main/docs) |
| 提交代码、提 Issue、发 PR | [CONTRIBUTING.md](https://github.com/yijiu2025/CoreFlow/blob/main/CONTRIBUTING.md) |
| 报告安全漏洞（私密渠道） | [SECURITY.md](https://github.com/yijiu2025/CoreFlow/blob/main/SECURITY.md) |
| 无障碍问题与承诺 | [ACCESSIBILITY.md](https://github.com/yijiu2025/CoreFlow/blob/main/ACCESSIBILITY.md) |
| 行为守则 | [CODE_OF_CONDUCT.md](https://github.com/yijiu2025/CoreFlow/blob/main/CODE_OF_CONDUCT.md) |

## 仓库地图

功能分散在多个仓库，动手前先确认目录归属：

| 仓库 | 内容 |
| --- | --- |
| [CoreFlow](https://github.com/yijiu2025/CoreFlow)（本仓） | 后端 `src/`、防火墙前端 `firewall/`、管理后台 `admin/`、迁移 `migrations/` |
| [oauth-web](https://github.com/yijiu2025/oauth-web) | SSO 登录前端（2026-10-14 自 oauth21/ 拆出） |
| [log](https://github.com/yijiu2025/log) | `packages/log` 日志包 |
| [theme](https://github.com/yijiu2025/theme) | `packages/theme-core` 主题内核（submodule） |
| [phonecopy](https://github.com/yijiu2025/phonecopy) | `phonecopy/`（submodule） |

## 当前状态

> 快照日期：2026-10-16 · 随版本发布更新

| 项 | 状态 |
| --- | --- |
| 最新版本 | **v2.28.0**（2026-10-16） |
| CI | lint / test / verify 三作业门禁（[ci.yml](https://github.com/yijiu2025/CoreFlow/blob/main/.github/workflows/ci.yml)） |
| 制品 | push main 或打 tag 自动构建镜像推 GHCR + compose 端到端冒烟（[publish-image.yml](https://github.com/yijiu2025/CoreFlow/blob/main/.github/workflows/publish-image.yml)） |
| 安全 | 私密漏洞报告已开启；Dependabot 依赖告警清扫中；CodeQL 代码扫描接入中 |

## 维基页面

| 页面 | 内容 |
| --- | --- |
| [[Release-Process]] | 发版流程：提交判据、脚本用法、游离 tag 事故教训 |
| [[Roadmap]] | 路线图：Phase 总览（按 2026-10-16 实况校准）+ 当前重点 |
| [[ADR]] | 架构决策记录：0001 拆分 / 0002 主题三正交 / 0003 版本源 |

## 路线图

总纲见 [[Roadmap|路线图页]]（源文档：[docs/roadmap](https://github.com/yijiu2025/CoreFlow/blob/main/docs/roadmap/index.md)，2026-09 审计稿，部分状态已过期）。

**近期重点**：Dependabot 告警分级清扫（[Issue #6](https://github.com/yijiu2025/CoreFlow/issues/6)）、CodeQL 接入（[Issue #7](https://github.com/yijiu2025/CoreFlow/issues/7)）、retroweb 模块推进。

## 维基使用约定

- **维基放**：门户导航、状态快照、路线图、决策记录（ADR）
- **不放**：会被代码引用或需要评审的规范——那些进 `docs/` 并走 PR
- 页面名用英文连字符（如 `Release-Process`），页内互链用 `[[Release-Process]]`
- 每次发版后顺手更新「当前状态」一节

---

*创建于 2026-10-16（v2.28.0 发版日）*
