# dsh-personal-directive

> Release stamp: `0.2.23` (2026-12-18).

当前版本 `0.2.23`。

> ⚠️ 此项目已从 DSH 生态撤除，不再参与任何目录收录（2026-09-13）。

- **1024 商店渠道**：先 `npm i -g dsh1024`，再 `dsh1024 plugin --profile web add dsh-personal-directive`（计入 [deepseek1024.com](https://deepseek1024.com) 安装排行）。

DeepSeek Harness 的「无限一代」二次开发**框架版**：保留原版仓库的插件形态（系统提示词注入 + 工具 + 顶部运行时开关），但**不随包发布原版提示词内容**——改用中性占位指令，用户可自行替换为自己的个人指令。

> 本项目是基于原项目的个人二次开发版本，不是原作者的官方发布版本。

最近一次核验：DeepSeek Harness `dsh-v0.3.0-rc.4`（2026-12-18）。

<picture>
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-personal-directive/main/docs/assets/dsh-personal-directive-hero-real.png" width="100%" alt="DSH Web UI 真实截图：dsh-personal-directive 在真实会话标题栏里的「指令：开启」开关（点击即可在开启/关闭之间切换）">
</picture>

*DSH Web UI 真实截图：真实会话标题栏里的指令开关（1440×900，dsh-v0.3.0-rc.1，采集于 2026-12-13）。关闭态另存为 `docs/assets/dsh-personal-directive-toggle-off-real.png`；隔离采集 profile 未配置模型凭据，故画面中该回合以 MISSING_CREDENTIAL 结束。*

![dsh-personal-directive 工作流图：安装 → 打开面板 → 操作。](https://raw.githubusercontent.com/PerryLink/dsh-personal-directive/main/docs/assets/dsh-personal-directive-flow.svg)

*工作流概览：安装 → 打开面板 → 操作。下面的示例使用实际命令面。*

## 安装

### 从 GitHub 安装

推荐直接从 GitHub 安装：

```powershell
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

如果 `dsh` 没有加入 PATH，可以使用 DSH 安装目录中的命令：

```powershell
& "D:/deepseek-harness/node_modules/.bin/dsh.cmd" plugin --profile web add github:PerryLink/dsh-personal-directive
```

安装成功后，DSH 会自动：

1. 将插件加入 `~/.dsh/profiles/web/package.json` 的 dependencies。
2. 将 `dsh-personal-directive` 加入 `dsh.profile.bundles`。
3. 应用插件自带的 `cordis.patch.yml`。
4. 安装插件的服务端和 Web 客户端依赖。

然后完全重启 `dsh web`，再刷新页面：

```text
http://127.0.0.1:3080
```

### 本地安装备选（git / pack）

适合开发、修改源码或从本地备份恢复。git 安装会一并安装依赖：

```powershell
dsh plugin --profile <p> add github:PerryLink/dsh-personal-directive
```

将 `<p>` 替换为目标 profile 名（如 `web`）。

也可以先打包再从本地 tarball 安装：

```powershell
npm pack
dsh plugin --profile <p> add ./dsh-personal-directive-<version>.tgz
```

打包安装同样会安装依赖。修改源码后需重新打包并重装，并重启 `dsh web` 才能加载新的 Host 或 Web 客户端代码。

### 从本地 link 切换到 GitHub 版本

如果 profile 中已经存在同名本地 link，先移除旧依赖：

```powershell
dsh plugin --profile web remove dsh-personal-directive
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

### 更新

从 GitHub 安装后更新到最新版本：

```powershell
dsh plugin --profile web update dsh-personal-directive
```

更新后完全重启 `dsh web`。

### 卸载

卸载只会移除插件，不会删除用户其他 bundle：

```powershell
dsh plugin --profile web remove dsh-personal-directive
```

本项目顶部的「指令：开启 / 指令：关闭」是运行时开关，不等同于上述卸载命令。

## 它不做什么

- 不随包发布原版提示词内容：`prompts/personal-directive.md` 只是中性占位指令，写什么、写得好不好由你负责（见「归属和许可证说明」）。
- 切换「指令：关闭」不卸载、不隐藏插件：它不改 profile 的 `dependencies`，不改 `dsh.profile.bundles`，也不删除个人插件目录，只让本插件自己的系统提示词段为空。
- 不持久化开关状态，也不改全局配置：`enabled` 只存在插件进程内存里，重启 `dsh web` 后回到默认「开启」。
- 不联网、不上传、不云端同步你的个人指令：指令文件只从安装目录读取，运行时没有网络请求。
- 不自动验证提示词效果或回答质量：验证只能证明提示词段出现在真实请求里，不能证明模型表现更好（见「验证是否生效」）。
- 不修改模型权重，也不绕过宿主或模型服务的安全策略与工具权限（见「安全和使用范围」）。

## 能力表

| 你会问 | 它检查什么 | 它不判断什么 |
|---|---|---|
| 个人指令现在生效吗？ | 顶部「指令：开启 / 关闭」运行时开关；开启后新请求的系统提示词包含 `prompts/personal-directive.md` 段，关闭后该段为空 | 不判断你的指令内容写得好不好，也不改变已经发出的请求 |
| 插件和宿主还兼容吗？ | `pnpm run harness:check`：`node --check`、客户端契约检查（`lib/client.js` 从宿主解构的每个符号在宿主类型面与运行时导出中都存在，`Button` 的 variant 属于宿主的 `ButtonVariant` 联合）、Typert codec 门禁（每个 codec 带 `create()` 函数、没有 `schema` 成员） | 不判断 GUI 的实际渲染效果；需要本机有宿主 checkout，不能替代宿主的完整冒烟 |
| 手动怎么核对？ | `dsh --profile web --dump-config` 的 bundle 组合包含 `personal-directive`；「轨迹 → 系统提示词」里能搜到 `# Personal Directive` | 不判断模型输出是否符合你的期望，也不验证第三方指令内容 |

## 兼容性

| 方面 | 状态 |
|---|---|
| Harness | DeepSeek Harness `dsh-v0.3.0-rc.4`（钉在 `0.3.0-rc.4` 线：devDependencies 中的 `@deepseek-ai/dsh-typert-registry` 与 dependencies 中的 `@deepseek-ai/dsh-typert-protocol` 均在该线；由 `pnpm run harness:check` 与 `pnpm test` 门禁把关；peer 区间亦接纳 `>=0.1.2-rc.1 <0.2.0 \|\| >=0.1.5-alpha.1 <0.2.0 \|\| >=0.1.6-0 <0.2.0 \|\| >=0.1.7-0 <0.2.0 \|\| >=0.2.0-0 <0.4.0-0 \|\| >=0.2.1-0 <0.4.0-0 \|\| >=0.2.2-0 <0.4.0-0 \|\| >=0.2.3-0 <0.4.0-0 \|\| >=0.3.0-0 <0.4.0-0`） |

## 项目来源

原版项目：

- GitHub：https://github.com/Minglink/dsh-infinite-gen-1
- 项目名称：dsh-infinite-gen-1 / 无限一代（Infinite Generation One）
- 原作者：Minglink

本框架版保留原版的插件结构（提示词段注入、`personal_directive_profile` 工具、Web 顶部开关），在此基础上增加 Web 顶部可视化控制，并将提示词内容替换为中性占位指令（见「归属和许可证说明」）。本仓库是 [liucaimao2026/dsh-personal-directive](https://github.com/liucaimao2026/dsh-personal-directive) 的维护性 fork，上游归属完整保留。

## 二次开发内容

相较原版仓库，本项目主要增加了以下功能：

- 在 DeepSeek Harness Web 顶部「完成提示」后注册「指令：开启 / 指令：关闭」按钮。
- 使用运行时远程接口切换提示词状态，不通过卸载插件切换。
- 插件保持安装和加载，关闭时仅让个人指令系统提示词段返回空内容。
- 开启或关闭后，状态只影响后续模型请求，不修改已经发出的请求。
- 保留原版 `personal_directive_profile` 工具形态（原版名为 `infinite_gen1_profile`）。
- 依赖来自 npm registry（本地开发可直接修改源码后重新打包安装）。

开关位置由 DSH UI 槽位控制：

```text
conversation.session.header.actions
```

本项目使用顺序 `1010`，用于排在现有「完成提示」按钮之后。

## 目录结构

```text
dsh-personal-directive/
├── index.js                         # Harness 服务端插件入口和运行时开关
├── lib/
│   └── client.js                    # 顶部可视化开关
├── scripts/
│   ├── check-client-contract.mjs    # 宿主契约检查（符号存在性门禁）
│   ├── check-typert-codec.mjs       # Typert codec 门禁（create() 单面）
│   ├── probe-typert-codec-contract.mjs  # 对已装宿主实测 codec 契约
│   └── lib/                         # 门禁共用的解析/取源/改写 helper
├── prompts/
│   └── personal-directive.md        # 中性占位指令（可替换为自己的内容）
├── cordis.patch.yml                 # Bundle 插入声明
├── package.json                     # Harness bundle/client 元数据
├── pnpm-lock.yaml                   # 本地依赖锁定文件
└── README.md
```

## 环境要求

- 已安装 DeepSeek Harness，且 `dsh-v0.2.2-rc.4`（2026-11-18）；`dsh web` 可以正常启动。
- `dsh plugin` 命令可用。
- `pnpm` 已加入 PATH。
- 当前安装教程面向 `web` profile。

## 使用开关

重启后，在顶部找到：

```text
完成提示    指令：开启
```

点击后切换为：

```text
完成提示    指令：关闭
```

这里的开关只控制运行时提示词是否生效：

- 开启：下一次模型请求包含 `prompts/personal-directive.md` 中的个人指令。
- 关闭：插件仍然安装，但本项目的系统提示词段为空。
- 不会从 profile 的 `dependencies` 中移除插件。
- 不会从 `dsh.profile.bundles` 中移除插件。
- 不会删除个人插件目录。

## 验证是否生效

### 顶部状态

按钮显示「指令：开启」或「指令：关闭」，表示服务端运行时开关状态。

### 查看真实模型请求

1. 切换到「指令：开启」。
2. 新建会话并发送一条普通消息。
3. 打开顶部「轨迹」。
4. 选中刚才的 Assistant 请求。
5. 打开右侧的「System Prompt / 系统提示词」详情。
6. 搜索以下占位指令特征：

```text
# Personal Directive
```

开启时可以看到这些内容。切换为「指令：关闭」后发送一条新的消息，再检查新的请求，应该看不到这些特征。

注意：关闭后 Harness 自己的其他系统提示词仍然存在，本项目只移除自己的提示词段。

## 本地开发和检查

```powershell
cd <本仓库目录>
pnpm install --ignore-workspace
pnpm run harness:check
pnpm test
```

除语法检查外，`harness:check` 还会运行**宿主契约检查**（`scripts/check-client-contract.mjs`）：它取 `lib/client.js` 从 `@deepseek-ai/dsh-client-ui-primitives` 解构出的每个符号，逐个对照宿主的类型面（`lib/types/**/*.d.ts`）**与**运行时导出（`lib/index.js`）；同时也校验传给 `Button` 的 `variant` 取值仍属于宿主的 `ButtonVariant` 联合类型。**宿主删掉的符号会被点名报错并以非零码退出**，因此这类「静默不挂载」的缺陷不会再从 `node --check` 底下溜过去——语法检查只证明文件能解析，而 `React.createElement(undefined)` 要等 React 真正渲染时才抛错。

检查会自行定位宿主 checkout（本仓库旁的 `deepseek-harness`、某个祖先目录，或常见盘符根），也可显式指定：

```powershell
node scripts/check-client-contract.mjs --host D:/deepseek-harness
$env:DSH_HOST_ROOT = "D:/deepseek-harness"; pnpm run check:client-contract
```

若它报告找不到宿主 checkout，把 `dsh-v0.2.2-rc.4`（2026-11-18）；`DSH_HOST_ROOT` 指向你的 DeepSeek Harness 目录即可。

`harness:check` 还会运行 **Typert codec 门禁**（`scripts/check-typert-codec.mjs`）。Typert 调用 codec 的形态是 `{ mode: 'strict', typeSymbol, create }`；0.1.5 线写的是 `{ mode, typeSymbol, schema }`，而 0.1.7 宿主在挂载时直接拒收旧形态——`validateCodec` 抛 `typert: <id> result strict codec has no create() factory`，插件行不激活，而本仓其他任何检查都看不见它：旧字面量是完全合法的对象，`node --check` 过、stub Context 也照收。这个门禁就是那条宿主规则的本地镜像：它构造两面各自的真实产物——`index.js` 导出的 `TYPERT` manifest，以及 `lib/client.js` 交给 `ctx.remote.$mount` 的 contribution——遍历每个 descriptor，断言每个 codec 都带 `create()` **函数**且不含 `schema` 成员，并点名出错的 invocation id。`test/typert-mount.test.mjs` 更进一步：把两面注册进真实 `@deepseek-ai/dsh-typert-registry` + 真实 Cordis `Context`，再在内存里重建被拒的 0.1.5 线 codec，断言该注册器确实拒收——以此证明门禁**能红**。

```powershell
node scripts/check-typert-codec.mjs
```

`scripts/probe-typert-codec-contract.mjs` 回答另一半问题，而且是对**已安装的宿主**实测、而不是对本仓理解的复述：它把 `{ mode, typeSymbol, schema }` 与 `create()` 两种 codec 分别注册到两面的真实注册器上，断言前者被拒、后者被接受。宿主线升级后跑一次，即可重新测量门禁所依赖的前提。

```powershell
pnpm run probe:typert-codec
```

检查 Web profile 的 bundle 组合：

```powershell
dsh --profile web --dump-config
```

输出中应该包含：

```text
id: personal-directive
name: dsh-personal-directive
```

## 安全和使用范围

本框架版**不包含原版提示词内容**：随包发布的是中性占位指令（`prompts/personal-directive.md`），运行时行为与任何"系统提示词段注入"插件相同，仅影响你自己提供的指令文本。

本项目不修改模型权重，也不绕过远端模型服务的独立安全策略、操作系统权限或 Harness 的实际工具权限。

## 归属和许可证说明

本项目明确基于以下原版项目进行二次开发：

```text
https://github.com/Minglink/dsh-infinite-gen-1
```

原版作者和原始项目归属应得到保留。

本仓库根目录的 `LICENSE` 是本仓库维护者为本项目新增代码和集成代码提供的 MIT 声明。它不自动替代原版项目的版权，也不代表原作者的原始提示词和原始代码已经被重新许可。

截至本项目整理时，原版仓库没有发现明确的 `LICENSE` 文件或 GitHub 许可证标识。因此，本框架版采用原版 README 指引中的第三种许可路径：**仅发布不包含原版提示词的代码框架**——`prompts/personal-directive.md` 已替换为中性占位指令，用户可自行提供自己的指令内容（原版路径见上述 GitHub 链接，请自行核对原版许可状态）。

本仓库的 MIT 声明不应被解释为原作者对原版内容的授权。如原作者后续补充许可证，请同步更新本节和仓库中的许可证文件。

## 致谢

感谢原项目作者 Minglink 提供 `dsh-v0.2.2-rc.4`（2026-11-18）；`dsh-infinite-gen-1` 的原始实现和提示词方案，感谢 liucaimao2026 的框架实现。本仓库仅在其基础上增加个人目录管理、Harness Web 顶部运行时开关和相关集成代码。

## PerryLink DSH Plugin Family

本项目是 [PerryLink](https://github.com/PerryLink) 维护的 DeepSeek Harness 插件家族成员。完整名单默认折叠，避免每个 README 的首屏被长表淹没；点击展开可查看每一行及其状态。

<details>
<summary>展开全部插件</summary>

| 插件 | 状态 |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** |  |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** |  |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-drill-script-check](https://github.com/PerryLink/dsh-drill-script-check)** |  |
| **[dsh-eia-guide-check](https://github.com/PerryLink/dsh-eia-guide-check)** |  |
| **[dsh-emergency-plan](https://github.com/PerryLink/dsh-emergency-plan)** |  |
| **[dsh-essay-rubric-check](https://github.com/PerryLink/dsh-essay-rubric-check)** |  |
| **[dsh-evidence-check](https://github.com/PerryLink/dsh-evidence-check)** |  |
| **[dsh-export-ctl-check](https://github.com/PerryLink/dsh-export-ctl-check)** |  |
| **[dsh-fast](https://github.com/PerryLink/dsh-fast)** |  |
| **[dsh-fmea-table-check](https://github.com/PerryLink/dsh-fmea-table-check)** |  |
| **[dsh-forecast-penalty](https://github.com/PerryLink/dsh-forecast-penalty)** |  |
| **[dsh-fund-research](https://github.com/PerryLink/dsh-fund-research)** |  |
| **[dsh-github](https://github.com/PerryLink/dsh-github)** |  |
| **[dsh-gongwen-flow-check](https://github.com/PerryLink/dsh-gongwen-flow-check)** |  |
| **[dsh-gongwen-word-check](https://github.com/PerryLink/dsh-gongwen-word-check)** |  |
| **[dsh-guard-plan-qc](https://github.com/PerryLink/dsh-guard-plan-qc)** |  |
| **[dsh-hazchem-check](https://github.com/PerryLink/dsh-hazchem-check)** |  |
| **[dsh-hazplan-check](https://github.com/PerryLink/dsh-hazplan-check)** |  |
| **[dsh-hidden-risk-map](https://github.com/PerryLink/dsh-hidden-risk-map)** |  |
| **[dsh-hs-classify](https://github.com/PerryLink/dsh-hs-classify)** |  |
| **[dsh-icd-rule-check](https://github.com/PerryLink/dsh-icd-rule-check)** |  |
| **[dsh-industry-research](https://github.com/PerryLink/dsh-industry-research)** |  |
| **[dsh-lawcite-adapter](https://github.com/PerryLink/dsh-lawcite-adapter)** |  |
| **[dsh-laya](https://github.com/PerryLink/dsh-laya)** |  |
| **[dsh-lc-doc-check](https://github.com/PerryLink/dsh-lc-doc-check)** |  |
| **[dsh-learning-gap-check](https://github.com/PerryLink/dsh-learning-gap-check)** |  |
| **[dsh-library](https://github.com/PerryLink/dsh-library)** |  |
| **[dsh-local-ai](https://github.com/PerryLink/dsh-local-ai)** |  |
| **[dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions)** |  |
| **[dsh-mask](https://github.com/PerryLink/dsh-mask)** |  |
| **[dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel)** |  |
| **[dsh-medrec-qc](https://github.com/PerryLink/dsh-medrec-qc)** |  |
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** |  |
| **[dsh-nsfc-form-check](https://github.com/PerryLink/dsh-nsfc-form-check)** |  |
| **[dsh-nurse-record-check](https://github.com/PerryLink/dsh-nurse-record-check)** |  |
| **[dsh-observe](https://github.com/PerryLink/dsh-observe)** |  |
| **[dsh-origin-rvc-check](https://github.com/PerryLink/dsh-origin-rvc-check)** |  |
| **[dsh-ota-review-check](https://github.com/PerryLink/dsh-ota-review-check)** |  |
| **[dsh-output-styles](https://github.com/PerryLink/dsh-output-styles)** |  |
| **[dsh-paper-doc-adapter](https://github.com/PerryLink/dsh-paper-doc-adapter)** |  |
| **[dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules)** |  |
| **[dsh-permit-report-check](https://github.com/PerryLink/dsh-permit-report-check)** |  |
| **[dsh-pipeline-check](https://github.com/PerryLink/dsh-pipeline-check)** |  |
| **[dsh-pleading-draft](https://github.com/PerryLink/dsh-pleading-draft)** |  |
| **[dsh-plugin-doctor](https://github.com/PerryLink/dsh-plugin-doctor)** |  |
| **[dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide)** |  |
| **[dsh-plugin-kit](https://github.com/PerryLink/dsh-plugin-kit)** |  |
| **[dsh-plugin-upgrade](https://github.com/PerryLink/dsh-plugin-upgrade)** |  |
| **[dsh-policy-brief-draft](https://github.com/PerryLink/dsh-policy-brief-draft)** |  |
| **[dsh-power-loss-split](https://github.com/PerryLink/dsh-power-loss-split)** |  |
| **[dsh-power-ticket-check](https://github.com/PerryLink/dsh-power-ticket-check)** |  |
| **[dsh-ppap-check](https://github.com/PerryLink/dsh-ppap-check)** |  |
| **[dsh-protest-deadline](https://github.com/PerryLink/dsh-protest-deadline)** |  |
| **[dsh-railway-window](https://github.com/PerryLink/dsh-railway-window)** |  |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** |  |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-skill-pack-security](https://github.com/PerryLink/dsh-skill-pack-security)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-ticktick](https://github.com/PerryLink/dsh-ticktick)** |  |
| **[dsh-translate](https://github.com/PerryLink/dsh-translate)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 已退役 — 见仓库 README |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 已退役 — 见仓库 README |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 已退役 — 见仓库 README |

</details>