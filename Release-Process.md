# 发版流程（Release-Process）

> 权威规范：[docs/standards/git-release-rules.md](https://github.com/yijiu2025/CoreFlow/blob/main/docs/standards/git-release-rules.md)（提交 / 版本号 / 分支三合一总规则）。
> 本页是维基侧的操作摘要与实战教训；规则细节以文档站为准。

## 一分钟版本

**版本源是 git tag，不是 package.json。** 提交前缀决定发版档位：

| 提交类型 | 发版档位 |
| --- | --- |
| `feat` | minor |
| `fix` / `perf` | patch |
| 破坏性（footer `BREAKING CHANGE:` 行首+冒号，或 `!:` 简写） | major |
| 其余（docs / chore / ci / test / refactor / style / build / revert） | 不发版 |

## 标准流程

```bash
# 1. 预览（dry-run，不做任何写操作）——每次发版先跑这个
node scripts/release.mjs

# 2. 执行：打 annotated tag + 推 main/tag + 建 GitHub Release
node scripts/release.mjs --apply

# 3. 独立核实（不信脚本自述、不信 push 退出码）
git ls-remote origin main
git ls-remote --tags origin | grep -E "v2\.(27|28)"

# 4. package.json 版本对齐到新 tag，提交推送
```

- 工作区有并行任务遗留改动时用 `--allow-dirty`（语义：**要发的内容已提交**，剩余脏文件属于别的任务）
- 复盘 / 补发：`--from <ref>` 显式指定起算基线
- 各嵌套仓（oauth-web / retroweb / …）**各自独立发版**：`cd` 进它的目录跑 `scripts/release-web.mjs`

## 🔴 实战教训：基线是"最近的 tag"，不是"最高版本"

脚本基线 = `git describe --tags --abbrev=0`（**离 HEAD 最近的 tag**）。

**2026-10-16 事故**：远端有一个游离 tag `v1.0.0`（误建于旧提交、无对应 Release），距 HEAD 仅 16 个提交、比真正的基线 `v2.27.2` 更近 → 发版预览被带偏成 `v1.0.0 → v1.0.1`。处理：本地 + 远端删除该 tag 后按 `v2.27.2 → v2.28.0` 正常发版。

**发版前先核对**：

```bash
git ls-remote --tags origin        # 确认没有游离 tag（无 Release、指向旧提交的）
```

确认是误建后删除（本地 + 远端）：

```bash
git tag -d v1.0.0
git push origin :refs/tags/v1.0.0
```

## 发版后收尾

1. `package.json` 的 `version` 对齐新 tag（提交 `chore: 对齐版本号`；脚本只警告漂移，**不自动改**）
2. Release 页检查说明——命中敏感词表的提交标题（`漏洞` / `token` / `密钥` / `绕过`…）会被脚本单独列出要求人工确认，**说明对公网可见**；安全问题标题写"加固"，细节放 body
3. push 提示远端不一致时重试并用 `git ls-remote` 复核——**超时不等于失败**

## 分支模型速查

| 分支 | 规则 |
| --- | --- |
| `main` | 唯一长期分支；发版唯一入口；禁强推（分支保护已配） |
| `feature/*` | 一个需求一条，`--no-ff` 合回 main 即删 |
| `hotfix/*` | 从出问题的 tag 切出，回 main 补 patch |
| 嵌套仓 | 提交 / 推送**必须在它自己的目录里做**，根仓 `git commit` 对它无效 |

## 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 提交了 `feat` 却不发版 | 标题前缀不在判据表内（如 `feature:`、`新增:`） | 改前缀；已推送的 `--amend` 或等下次 |
| minor 被误升 major | 正文写了 `BREAKING CHANGE:` 但不在行首 / 没带冒号 | 只认行首+冒号形式 |
| `git status` 长期显示 ahead | 本机不写松散 ref | 跑 `fix-packed-refs.mjs` |
| tag 推了但没 Release | 网络中断 / token 超时 | 重跑同一脚本，会自动补建 |

相关：[[ADR-0003-tag-as-version-source|ADR-0003 版本源决策]] · [[Roadmap|路线图]] · [git-release-rules.md 全文](https://github.com/yijiu2025/CoreFlow/blob/main/docs/standards/git-release-rules.md)
