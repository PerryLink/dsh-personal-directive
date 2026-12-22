# dsh-personal-directive

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

简体中文 | [English](README-en.md)

**DeepSeek Harness 个人系统指令插件框架版——内置 Web 会话顶栏实时启停开关，随包提供中性占位指令供你替换为自己的个人指令。**

> ⚠️ **生态撤除说明（`2026-09-13`）**：此项目已从 DSH 生态撤除，不再参与任何目录收录。本项目是基于 [`Minglink/dsh-infinite-gen-1`](https://github.com/Minglink/dsh-infinite-gen-1) 的个人二次开发框架版，不随包发布原版提示词内容，亦非原作者官方发布版本。

![dsh-personal-directive 在 DeepSeek Harness Web UI 顶栏中的实时开关截图](docs/assets/dsh-personal-directive-hero-real.png)

<!-- automd:compat -->
DSH `>=0.3.0-rc.4 <0.4.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · Web 顶栏开关
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm 累计下载量：**3,489**（2026-09-03 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-09-03:2026-12-21/dsh-personal-directive)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->

## 简介

`dsh-personal-directive` 保留了系统提示词段注入、`personal_directive_profile` 工具与 Web 顶部实时开关的完整插件骨架，但将内置指令替换为中性占位文本（`prompts/personal-directive.md`），方便用户在不卸载插件的前提下随时开启或关闭自定义系统指令。

在 DeepSeek Harness（DSH）Web 界面顶栏点击「指令：开启 / 指令：关闭」即可通过运行时远程接口即时切换状态；关闭后仅让本插件的系统提示词段返回空内容，不影响已发出的历史请求，也不改动 Profile 配置。

## 快速上手

从 GitHub 安装到 `web` Profile：

```powershell
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

安装完成后完全重启 `dsh web` 并刷新 `http://127.0.0.1:3080`，在会话顶部「完成提示」按钮右侧即可看到「指令：开启」开关。替换包内 `prompts/personal-directive.md` 即可注入你的自定义指令。

## 核心能力

- **Web 顶栏实时启停开关**：挂载到 `conversation.session.header.actions` 槽位（顺序 `1010`），一键切换「指令：开启 / 指令：关闭」。
- **无侵入热切换**：关闭开关时保持插件加载与 Profile 配置不变，仅将个人指令提示词段置空，仅作用于后续模型请求。
- **中性占位指令框架**：随包提供中性占位文件 `prompts/personal-directive.md`，不含第三方原版提示词内容。
- **元数据查询工具**：保留 `personal_directive_profile` 工具（对应原版 `infinite_gen1_profile` 形态）。
- **宿主契约与 Typert 门禁**：内置 `pnpm run harness:check`，校验宿主客户端符号导出与 Typert codec 规范。

## 工作原理

![dsh-personal-directive 工作流程](docs/assets/dsh-personal-directive-flow.svg)

1. **服务端与客户端双端注入**：`index.js` 负责系统提示词段装配与进程内存中的 `enabled` 状态管理；`lib/client.js` 在会话顶栏渲染实时开关按钮。
2. **运行时状态切换**：点击顶栏按钮后调用运行时接口翻转内存状态，后续请求据此决定注入 `prompts/personal-directive.md` 或返回空段。
3. **契约验证**：开发期通过 `scripts/check-client-contract.mjs` 与 `scripts/check-typert-codec.mjs` 确保与目标 DSH 宿主版本接口对齐。

## 命令、工具与界面

| 入口类型 | 名称 | 用途说明 |
| --- | --- | --- |
| Web 顶栏按钮 | `指令：开启 / 指令：关闭` | 位于 `conversation.session.header.actions`（顺序 `1010`），实时切换指令注入状态 |
| 代理工具 | `personal_directive_profile` | 返回当前个人指令配置元信息 |
| 校验脚本 | `pnpm run harness:check` | 校验宿主客户端符号契约与 Typert codec 门禁 |

完整说明见 [docs/configuration.md](docs/configuration.md)。

## 配置

无需额外 Schemastery 配置键；修改 `prompts/personal-directive.md` 后重新打包或本地 link 安装并重启 `dsh web` 即可生效。详见 [docs/configuration.md](docs/configuration.md)。

## 安全边界、权限与已知限制

- **纯本地、零外联**：指令文件仅从本地安装目录读取，运行时不联网、不上传、不做云端同步。
- **状态不持久化**：`enabled` 仅保存在插件进程内存中，重启 `dsh web` 后恢复默认「开启」。
- **不绕过宿主策略**：不会修改模型权重，也不绕过 DSH 宿主或模型服务的安全策略与工具权限。
- **已撤出目录收录**：本项目自 `2026-09-13` 起不再参与任何官方或社区插件目录收录。

## 兼容性

- **DeepSeek Harness**：`>=0.3.0-rc.4 <0.4.0-0`（面向 `web` Profile）
- **Node.js**：`>=24.9.0 <25`
- **前端对等依赖**：React `^18.0.0 || ^19.0.0` 及 DSH Web Client API

## 扩展与进阶

- **本地定制与打包**：克隆仓库后编辑 `prompts/personal-directive.md`，运行 `npm pack` 生成 `.tgz` 并通过 `dsh plugin --profile web add ./dsh-personal-directive-<version>.tgz` 安装。
- **手动核对生效**：运行 `dsh --profile web --dump-config` 确认包含 `personal-directive`，并在「轨迹 → 系统提示词」中检索 `# Personal Directive`。

## FAQ

**点击「指令：关闭」会卸载插件或修改我的 `package.json` 吗？**
不会。关闭仅使内存中的 `enabled` 变为 `false`，后续请求不再注入个人指令段，Profile 依赖与配置保持不变。

**为什么重启 `dsh web` 后开关又变回「开启」了？**
设计上不向磁盘持久化开关状态，每次进程重启都会恢复默认开启。

**本项目包含原版「无限一代」的提示词内容吗？**
不包含。`prompts/personal-directive.md` 仅为中性占位文本，由用户自行编写与维护个人指令。

## 生态与互操作

`dsh-personal-directive` 源自 PerryLink DeepSeek Harness 插件体系，现已撤除目录收录。完整的 PerryLink 插件家族目录见 [docs/family.md](docs/family.md)。

## 开发与许可证

```bash
pnpm run harness:check
pnpm test
```

本项目基于 [Apache-2.0](LICENSE) 许可证开源。

<!-- automd:footer -->
