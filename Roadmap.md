# 路线图（Roadmap）

> 总纲（2026-09 全面代码审计稿）：[docs/roadmap/index.md](https://github.com/yijiu2025/CoreFlow/blob/main/docs/roadmap/index.md)。
> ⚠️ 该文档是审计期规划快照，部分状态标注已过期；本页按 **2026-10-16 仓库实况**校准，随版本发布更新。

## Phase 总览（截至 2026-10-16）

| Phase | 内容 | 状态 |
| --- | --- | --- |
| 0 | 安全修复（密码哈希 / env 校验 / CORS 白名单 / Firewall 鉴权） | ✅ 已完成 |
| 1.1–1.3 | 优雅关闭 / 健康检查端点 / Redis 重连 | ✅ 已完成 |
| 1.4 | Docker 化 | ✅ **已完成**（Dockerfile + compose + GHCR CD + 端到端冒烟；审计稿 2026-09 曾误标"未实现"） |
| 1.5 | Pre-commit hooks（husky + lint-staged） | ✅ 已完成 |
| 1.6 | 清理 | ✅ 随工程化各期完成 |
| 2 | TypeScript 渐进迁移（后端 `src/`） | ⬜ **未开始**（`src/` 现为 407 个 `.js` / 0 个 `.ts`；各前端仓已全 TS） |
| 3 | 前端架构（Pinia / Router / App.vue 瘦身） | ✅ 已完成（firewall / admin / poseadmin / posecraft 均已接入 Pinia） |
| 4 | 后端测试体系（覆盖率阈值治理） | 🔄 进行中（Jest 已入 CI 门禁；阈值与覆盖面持续完善） |
| 5.1 | CI/CD | ✅ 已完成（`ci.yml` + `publish-image.yml`） |
| 5.2 | Swagger / OpenAPI 文档 | ⬜ 未开始 |
| 6 | 高级特性（错误类体系 / 迁移规范化 / 缓存层 / WS 鉴权…） | 🔄 按需迭代 |

## 当前重点（2026-10 周期）

| 事项 | 跟踪 |
| --- | --- |
| Dependabot 告警分级清扫（262 项：2 critical / 140 high） | [Issue #6](https://github.com/yijiu2025/CoreFlow/issues/6) · 看板「待办」 |
| 接入 CodeQL 代码扫描 | [Issue #7](https://github.com/yijiu2025/CoreFlow/issues/7) |
| retroweb 逆合成工作台推进 | retroweb 独立仓（当前 v1.1.0） |

## 成功指标（源自审计稿）

| 指标 | 目标 | 现状 |
| --- | --- | --- |
| 安全漏洞 (Critical) | 0 | 🔄 2 项（均为 tar，Dependabot 跟踪中） |
| 测试覆盖率 | > 60% | 🔄 门禁已在，阈值治理中 |
| TypeScript 覆盖（后端） | > 80% | ⬜ 迁移未启动 |
| API 自动文档 | Swagger UI | ⬜ 未开始 |
| 容器化 | Docker + Compose | ✅ 已完成 |

相关：[[Release-Process|发版流程]] · [[ADR|决策记录]]
