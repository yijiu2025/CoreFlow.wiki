# ADR-0003 版本源是 git tag，package.json 单向跟随

- 状态：accepted（补录）
- 日期：规则早于发版脚本存在；补录于 2026-10-16
- 影响面：CoreFlow 及全部子前端 / 独立仓

## 背景（Context）

版本号有过三个候选源：git tag、`package.json` 的 `version`、Release 页面。多源并存必然漂移——`package.json` 的 version 是开发时手改的，容易忘记；以它为源会导致"代码没变、版本变了"，changelog 与产物对不上。

## 决策（Decision）

1. **git tag 是唯一版本源**：格式 `v{major}.{minor}.{patch}`，必须 annotated，只从 `main` 打；
2. `package.json` **单向跟随**：每次发版后显式提交对齐（脚本检测漂移只警告，**不自动改**——版本号变更必须是显式提交，进 changelog 审查）；
3. 发版基线 = **最近的 tag**（`git describe --tags --abbrev=0`），复盘 / 补发用 `--from <ref>` 显式指定；
4. 推送判定一律 `git ls-remote` 核对远端 SHA 与 tag，**不信退出码**（本机有"零输出假成功"前科）；
5. 判据：破坏性 → major；含 `feat` → minor；仅 `fix`/`perf` → patch；其余不发。

## 后果（Consequences）

- **好处**：版本号与"发了什么"严格对应；Release 说明由提交分类生成，可复现
- **代价**：基线语义是"最近"而非"最高"——**游离 tag 会劫持基线**。2026-10-16 事故：误建于旧提交的 `v1.0.0`（无对应 Release）距 HEAD 比真基线 `v2.27.2` 更近，预览被带偏成 `v1.0.1`；发版前须 `git ls-remote --tags` 核对
- **放弃**：以 package.json 为源（漂移前科）；发版后自动改 package.json（绕过审查）

## 备选方案（Alternatives）

- **取最高版本 tag 为基线**：语义更直观，但面对补发 / 回滚场景（旧版本线重新活跃）会算错区间；"最近 tag"配 `--from` 覆盖更稳
- **单一 changelog 文件手工维护**：与自动化发版判据重复，且容易漏

相关：[[Release-Process|发版流程]] · [[ADR-0002-theme-orthogonality|上一篇]]
