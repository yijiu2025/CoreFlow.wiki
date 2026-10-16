# ADR-0002 主题体系三正交：token 基线 → 皮肤 → 版式

- 状态：accepted（补录）
- 日期：决策形成于主题体系建设期；补录于 2026-10-16
- 影响面：oauth-web / firewall / admin / poseadmin / posecraft 等全部前端；`packages/theme-core`

## 背景（Context）

多主题需求横跨三档：换几个色值（L1）、在内置配色间切换（L2）、换一整套设计（L3）。早期方案容易把三者耦合成单一"主题包"概念，导致"只换一个主色也要发一整套设计"，或换设计时版式差异无处安放。

## 决策（Decision）

1. 三层正交：**token 基线 → 皮肤（配色）→ 版式（view）**，各自独立解析、独立回落，互不替代；
2. **目录名即 id**（坏目录静默跳过）；**`view ≡ pkg`**：版式 id 必须与主题包同名；
3. 版式优先级四入口：`?view=` URL 显式 > 包声明 > `VITE_<PAGE>_VIEW` > 包名；**URL 显式非法值不回退**；
4. 配色注册表键四段（包 / 设备 / 页面 / 配色），每版式各一份；跨设备回落先按同系别；
5. 业务只在容器，版式只读 `ctx` / `ctx.actions`；
6. 设备平级：`mobile | standard | mini | tablet`（mini 独立）；加设备 = 改 `devices.ts` + 写容器；
7. 热更分层：L1/L2 已由后端端点实现（零部署），L3（CDN 主题包）按 P0–P3 分期设计，见 oauth-web `docs/theme-hot-update.md`。

## 后果（Consequences）

- **好处**：换色永远走最便宜的 L1，不波及版式；目录即契约，坏主题在构建 / 静态关卡期暴露而非运行时；新增设备是增量改动
- **代价**：目录结构强约束（拼错静默跳过）；包与版式同步命名（改名是双处改动）；URL 非法值报错对终端用户不友好（换取可诊断性）
- **放弃**：单一"主题包"概念（耦合三档诉求）；版式内直接访问 store（破坏容器隔离）

## 备选方案（Alternatives）

- **版式独立命名空间**：灵活，但失去"目录名即 id"的静态可验性
- **非法值静默回落**：出现过"明明配了却不生效"的排查噩梦，宁可报错

相关：[[ADR-0001-oauth-web-split|上一篇]] · [[ADR-0003-tag-as-version-source|下一篇]] · 规范：[theme-replacement.md](https://github.com/yijiu2025/CoreFlow/blob/main/docs/standards/theme-replacement.md)
