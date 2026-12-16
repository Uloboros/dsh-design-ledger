# 更新日志 / Changelog

本文件记录对外可见的变更。格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.2.0] - 2026-12-16

适配 DSH `0.3.0-rc.2`。**功能行为不变**，改的是兼容声明与鉴权接线。

### 变更 Changed

- **兼容基线升级到 DSH 0.3**：`package.json` 新增 `engines.dsh: "^0.3.0-rc.2"`，并把唯一被
  import 的 harness peer `@deepseek-ai/dsh-tools` 更新为 `>=0.3.0-rc.2 <0.4.0`（仍保持
  optional）。原先的 `>=0.2.0-rc.1 <0.3.0-0` 会被 DSH 0.3 判为 `incompatible-version`
  并跳过整个 bundle。`peerDependencies` 仍保留该包，因为 link 安装时 launcher 只路由声明过的
  harness import。
- **面板路由显式要求登录态**：三条 `/design-ledger/*.json` 路由显式声明 `auth: 'required'`
  （DSH 0.2.2-rc.2 起 WebServer 路由默认需要鉴权），客户端 `fetch` 显式带
  `credentials: 'same-origin'`；同源已登录页面可正常读写，匿名请求由宿主拒绝。
- **探针解析钩子更新**：只承认带真实 `package.json` 的 `@deepseek-ai/dsh-tools` 安装
  （只剩类型存根的目录不再被误判为可用共享层）；并支持从 `DSH_INSTALL_DIR` 推导运行中
  安装的依赖目录（配合 Electron 运行时可读 `app.asar`）。
- 文档、技能里的实测基线更新为 DSH `0.3.0-rc.2`，诊断版本标记更新为
  `v5-2026-12-16-dsh-0.3`。

### 验证 Verified

- 在 DSH `0.3.0-rc.2`（`desktop` profile）实测通过：bundle 兼容检查通过、6 个 `design_*`
  工具注册、3 条路由注册、`systemPrompt` 注入段落、`agent/created` / `agent/pre-step`
  监听、客户端槽位与语言席位注册。
- 单元测试 13/13 通过；`probe/contract-test.mjs` 在 0.3.0-rc.2 的真实
  `@deepseek-ai/dsh-tools` 上全部通过；`npm run check` / `check:readme` / `check:client`
  通过。

## [0.1.2] - 2026-10-26

诊断通道修复。**没有功能变更**——工具、面板、注入的行为都不变，改的只是"出问题时能不能看见原因"。

### 修正 Fixed

- **诊断日志静默丢弃**：`apply()` 阶段还没有 session，`sandboxPolicy.resolve()` 只能给出 profile
  目录（被 `isDeploymentRoot` 拒绝），首选路径于是退化成 `process.cwd()`（应用安装目录），
  `mkdirSync` / `writeFileSync` 失败后被 `catch {}` 全部吞掉。表现为"插件明明是 active、
  `diag.log` 却一行都不长"，极易被误读成"代码没跑到"。现在按
  `<工作区>/.design-ledger` → `<系统临时目录>/dsh-design-ledger` 的顺序尝试，
  两条都写不进去时用 `console.warn` 报**一次**。
- **诊断目录不跟随实际工作区**：学到会话工作区后把诊断目录切回 `<工作区>/.design-ledger`，
  不再停留在临时目录（排查时不会找错地方）。
- **自检探针形同虚设**：`diagVerifyChannel()` 原先在诊断目录配置**之前**被调用，永远写不出标记，
  等于白跑；现改为目录配置完成后再自检一次。

### 验证 Verified

- `node --check` 全过；单元测试 10/10；`probe/contract-test.mjs` 全通过；`probe/host-smoke.mjs`
  用真实设计文档端到端（建台账 → 状态 → 更新 → 注入文本 → 读 bug → 按需读文档）通过。
- 与 DSH `0.2.1-rc.3` 实测通过：6 个工具注册、3 条路由、侧栏与主面板槽位、`agent/created`
  事件、`systemPrompt` 注入段落（846 字符）均正常。

## [0.1.1] - 2026-10-07

文档整理与元数据修正。**没有功能变更**，但有一处会实际影响安装的声明修正。

### 修正 Fixed

- **发布流程在 CI 上误报后无法定位**：`release.yml` 原先用一段 bash `grep -q` 黑名单自检，
  失败时只回报"哪条黑名单命中"，**不回报命中了哪条路径**；而开发机上 `.design-ledger/`
  恰好不存在，于是本地永远复现不出来。现改为 [`probe/pack-audit.mjs`](probe/pack-audit.mjs)：
  **白名单判据**（只允许 `package.json` 的 `files` 列出的内容 + npm 固定项），
  按**路径分量**精确匹配（不再用子串包含，避免"文档里提到该字样"这类误报），
  并在失败时**打印 tarball 完整清单**，让日志自带证据。新增 `npm run check:pack`。
- **`peerDependencies` 只保留真正被 import 的 harness 包**：原先还声明了
  `@deepseek-ai/cordis`（`^4.0.4`）与 `@deepseek-ai/dsh-system-prompt`，但代码里
  **只 import 了 `@deepseek-ai/dsh-tools`**。这两个包由 DSH 运行时提供、不经 npm 解析，
  而 DSH 的兼容性判定会逐个检查 `@deepseek-ai/*` peer —— 多声明只增加误判风险。
  尤其 `cordis` 在 npm 上**没有任何 4.x 正式版**（4.x 全是 `4.0.0-rc.x`），
  `^4.0.4` 是一条永远无法被满足的约束。现已移除，声明与实际依赖一致。
- 三处文档与 `package.json` 不一致的描述（`SKILL.md` 曾写成声明了 `schemastery`）。

### 变更 Changed

- **README 不再包含维护者发版清单**：移到 [RELEASING.md](RELEASING.md)，
  两版 README 改为指向它；偏贡献者的探针/校验小节标注为"使用者可跳过"。
- 新增 `.github/workflows/release.yml`：手动触发的发版流程（跑零依赖校验 → 校验版本一致 →
  补建 tag → `npm pack` → 断言 tarball 无运行痕迹 → 从 CHANGELOG 抽正文 → 发布 Release 附件）。
- 新增 `npm run check:release`（发版前自检）与 `npm run audit`（发布审计）。

## [0.1.0] - 2026-10-06

首个可用版本。**这一版的重点不是功能堆积，而是把三个会静默毁掉功能的契约钉死** ——
它们都是在本机真机运行中暴露出来的，且症状与根因相距很远（详见 README 的「崩溃 N」各节）。

### 新增 Added

- **6 个工具**：`design_ledger_status` / `design_ledger_init` / `design_ledger_read` /
  `design_ledger_update` / `design_doc_read` / `design_doc_list`。
- **分层注入**：经 `system-prompt/assemble` 注入「任务开启提示词 + 索引 + 当前聚焦子树」，
  其余内容按需读取，避免把整份设计文档塞进上下文。
- **设计文档解析**：目录结构推断层级（`S0N_` → 系统，`SNN_` → 子系统 …）；
  `design.md` 取一级标题作节点名；`analysis.md` 只记 `designRef` 与 `analysisTokens`。
- **功能表行 → 功能节点**（方案 A）：识别"首列即 ID 列且每行形如 `PREFIX_001`"的表格，
  每行生成一个 `feature` 节点，并把表格的「当前状态」列带入节点备注。
  策略可配：`expandTableRows: 'all' | 'multi-row' | false`。
- **图形面板**：侧栏「设计文档包含」入口 + 设计文档选择器（面包屑浏览、`.md` 计数、一键绑定）。
- **AGENTS.md 联动**：幂等托管块，重复写入逐字节一致，绝不覆盖块外用户内容。
- **台账存储**：`DEVPLAN/index.json` + 每系统一个分片 + `state.json`（易变进度），
  全部原子写入（先写临时文件再 rename）。
- **回归护栏**：`probe/contract-test.mjs`（28 项断言）、`probe/panel-list-test.mjs`、
  `probe/table-tree.mjs`、`probe/readme-check.mjs`，以及 13 个单元测试。
- **双语文档**：`README.md`（中文）与 `README.en.md`（英文）逐节对照。

### 修复 Fixed

- **`text.indexOf is not a function` 导致对话整体不可用**：`PromptSection.text` 必须**同步**
  返回字符串；改为"后台预计算 + 内存缓存 + 出口 `typeof` 兜底"，注入渲染失败最多丢失注入内容。
- **面板 `Failed to execute 'json' on 'Response': Unexpected end of JSON input`**：
  路由改走 `ctx.inject(['webServer'], …)` 注入作用域注册，并保留"只认可用实例"的重试兜底。
- **6 个工具全部静默失效**：`defineTool` 的 `parameters` 要的是**隐式属性映射**，
  不是手工预编译的根 schema；同时把构造期被吞掉的错误改为落盘诊断 + 告警。
- **面板把部署默认根当成工作区**（弹窗空白、且「工作区根」切不回去）：
  引入会话工作区旁路记录 + `agents.list()` 主动发现 + 部署根一律拒绝 + 面板显式回传工作区。
- **进度统计歧义**：`doing` 曾把"系统节点的向上汇总"也计入，标记 1 个功能会显示成 2；
  改为按叶子（功能）统计，并单独显示"进行中"数量。
- **台账文件噪声**：取消聚焦不再写入 `"marked": false`，改为删除字段（旧残留会在任意一次
  更新时一并清理）。
- **体量口径不一致**：`analysis.md` 不再混进节点 `docTokens`，单独记入 `analysisTokens`。

### 说明 Notes

- 与 DSH `0.2.0-rc.2` 实测通过；`peerDependencies` 全部 optional，不引入 schemastery。
- **改完插件代码必须整应用重启**：宿主会缓存 ESM 模块，HMR 只更新一部分，不能据此判断结果。
- 台账记录的是**实际开发**的功能，不是设计文档的清单：要动手做的功能才建节点。

[0.1.2]: https://github.com/Uloboros/dsh-design-ledger/releases/tag/v0.1.2
[0.1.1]: https://github.com/Uloboros/dsh-design-ledger/releases/tag/v0.1.1
[0.1.0]: https://github.com/Uloboros/dsh-design-ledger/releases/tag/v0.1.0
