# ADR-0001 oauth21 拆分为独立仓 oauth-web

- 状态：accepted
- 日期：2026-10-14
- 影响面：oauth-web（独立仓，GPL-3.0）、CoreFlow 根仓

## 背景（Context）

oauth21/ 是授权中心的 Web 前端，长期嵌套在根仓内开发。随着它形成自己的发版节奏（独立 tag 线、独立 CI）并需要对外开源，根仓跟踪它带来三个问题：根仓 `status` 恒脏、版本线纠缠、外部协作者为看一个前端要克隆整个后端仓。

## 决策（Decision）

1. oauth21/ 整体拆为独立仓 **oauth-web**（`yijiu2025/oauth-web`，GPL-3.0），本地仍位于 `oauth21/` 目录；
2. 根仓 `.gitignore` 加 `/oauth21/`——🔴 **必须带前导斜杠**，否则会误伤 `src/oauth21/` 等后端同名目录且无任何报错；
3. 独立仓删除 `file:..` nodeservers 依赖并清理 lockfile 的 `..` 树——外部可独立 `npm install`；
4. 别名双形态：`config/aliases.ts` 对 skinsuite / stable-deviceid **条件注册**——上级 `packages/` 在→源码直供，不在→删键回落 node_modules npm 版（独立仓 / CI 环境）；
5. 独立仓自带 CI（类型检查 → 规范 → 单测 → 构建 → dist 校验 → 静态关卡 8 项），发版走 `scripts/release-web.mjs`，与根仓判据同源。

## 后果（Consequences）

- **好处**：前端可独立发版 / 开源 / 被第三方集成；根仓版本线解耦；克隆根仓不再被迫携带前端历史
- **代价**：跨仓改动要双仓提交；alias 双形态增加一种"本地绿 CI 红"的可能（TS paths 未命中会回落、vite alias 精确匹配不回落）
- **放弃**：继续留在根仓（status 恒脏、版本纠缠）

## 备选方案（Alternatives）

- **git submodule**：phonecopy / theme-core 即此形态，但它们的协作模式是"内核少动"；oauth-web 需要高频外部迭代，submodule 的提交流转太笨，且私有 submodule 在 CI 有拉取权限问题
- **monorepo workspace 成员**：与根仓共享 lock 与 CI，发版节奏无法分离，违背拆分初衷

相关：[[ADR-0002-theme-orthogonality|下一篇：主题三正交]] · [[Roadmap|路线图]]
