# SkillSwitch

[English](README.en.md) | **中文**

一个 Windows 桌面工具，用来管理多个 AI 编程工具里的 **skill / 插件 / MCP / 子代理 / 斜杠命令**：
在一个界面里看见它们、开关它们、从 GitHub 装新的、不要了就删掉——**每一步都先备份，随时能回滚**。

![界面](docs/assets/ui-preview.png)

## 为什么做这个

同时用 DSH、Claude Code、Codex、Antigravity 桌面端这些工具的人，都会遇到同一类麻烦：

- 装了几十个 skill，全是英文文件夹名，**不知道哪个是哪个**
- 想删掉一个不用的，但**怕删错**——不知道还有没有别的东西在引用它
- MCP 和插件要改 `config.toml` / `cordis.patch.yml` / `mcp_config.json`，**改坏一次整个工具就起不来**
- 想装一个 GitHub 上的 MCP，得自己翻 README 找启动命令，再手写配置段

SkillSwitch 把这些收进一个界面，并且**把「改配置」这件事做得可撤销**。

## 现在能做什么

### 技能（skill）

- 扫描多个智能体 × 多个技能目录（支持自定义添加目录，例如 Antigravity 桌面端的 `~/.gemini/config/skills` 与 `~/.agents/skills`），列出全部技能
- 一键启用 / 禁用（改 `SKILL.md` 的文件名，不删内容）
- 删除进回收站，删错了能还原
- 支持 `<名字>/SKILL.md` 和平铺的 `<名字>.md` 两种结构

### MCP（目前支持 Codex）

- **看见**：从 `~/.codex/config.toml` 读出已装的 MCP，显示它是什么、启动命令、配置文件位置
- **安装**：粘贴一个 GitHub 仓库地址 → 从 README 里识别 `npx` / `uvx` / `docker` 启动命令 → **你核对后**再写入
- **开关**：改 `enabled` 一行，不用删了重装
- **移除**：精确删掉 `[mcp_servers.名字]` 整段（含 `.env` 子段），其余内容一个字节不动

### 插件（目前支持 Codex）

- 看见已声明的插件和市场，带中文说明
- 开关 / 移除声明
- 声明新插件时，**市场必须已存在**，否则拒绝并列出可用市场

### 安全设计

| 机制 | 说明 |
|---|---|
| 改前必备份 | 每次写配置前存到 `%APPDATA%\SkillSwitch\backups\`（按 `<工具>__<文件名>` 命名），保留最近 20 份 |
| 一键回滚 | 按工具映射还原备份；**回滚前还会再备一次**，回滚本身也能反悔 |
| 只追加 / 原子写盘 | 不动你没碰过的内容；写前自动做 TOML 合法性校验并通过临时文件原子替换 |
| 认不出就拒绝 | 插件市场不存在、名字非法、重名、将产生重复键——一律拒绝，不猜着写 |
| 仅限本机回环 + 令牌 | 强制只允许绑定回环地址（非回环 `host` 会自动改回 `127.0.0.1`），HTTP 接口校验令牌（`%APPDATA%\SkillSwitch\token.txt`）与 Host 防 DNS rebinding |

## 安装

从 [Releases](https://github.com/bromack241-ctrl/skillswitch/releases) 下载 `SkillSwitch.exe` 双击运行即可，无安装、无依赖。

> 目前没有代码签名，Windows 可能提示「未知发布者」。源码全部在这个仓库里，可以自行审计或构建。

## 从源码构建

需要 Node.js 22+：

```bash
pnpm install          # 或 npm install
node build/build.mjs  # 产物在 dist/SkillSwitch.exe
```

构建流程：把 `src/server.js` 与内嵌的界面打成 SEA blob → `postject` 注入到 node 可执行文件 → `resedit` 写入图标与版本资源 → 把 PE 子系统从 CUI 改成 GUI（双击不弹黑框）。

开发时直接跑：

```bash
node src/server.js
```

## 支持哪些工具

| 工具 | 技能 | MCP | 插件 |
|---|---|---|---|
| Codex | ✅（`~/.codex/skills`、`~/.agents/skills`） | ✅ 增删改查 | ✅ 开关 / 移除 / 声明 |
| DSH | ✅（`~/.dsh/skills`、`~/.agents/skills`） | 暂不支持 | 只读展示 |
| Claude Code | ✅（`~/.claude/skills`） | 只读展示 | — |
| WorkBuddy | ✅（`~/.workbuddy/skills`、`~/.codebuddy/skills`） | — | — |
| Antigravity 桌面端 | 可在设置中添加 `~/.gemini/config/skills` 纳入管理（`~/.agents/skills` 已自动覆盖） | 路线图规划中（见下方说明） | 建议直接用桌面端原生插件热开关 |

> **关于 Antigravity 桌面端（Antigravity 2.0）**：Antigravity 的 `~/.gemini/config/config.json` 由客户端原子维护，且插件目录 `~/.gemini/config/plugins/<name>/` 支持在桌面端 **Skills & Customizations** 里一键热开关（同时启停 MCP、Skill 与规则，避免 50+ 工具常驻开销）。建议通过桌面端原生插件开关控制插件状态，不要手动编辑 `config.json`。

## 路线图

- [ ] Antigravity 桌面端原生适配（支持 `~/.gemini/config/mcp_config.json` 只读/安全编辑与 `~/.gemini/config/plugins/` 插件包状态展示）
- [ ] DSH 的 MCP / 插件安装（要跑包管理器，只生成命令不代跑）
- [x] 多工具配置回滚（备份已按工具类型命名并通过映射还原，扩展新工具只需添加映射）
- [ ] 删除前的「影响面预览」：删这个技能会连累谁
- [ ] 安装前的高亮 diff
- [ ] 代码签名

## 许可证

[Apache-2.0](LICENSE)

---

版本历史见 [docs/CHANGELOG.md](docs/CHANGELOG.md)。