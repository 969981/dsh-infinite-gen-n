# port/ — 多宿主移植（pi / codex / claude-code）

把「无限N代」的模型侧能力移植到非 DSH 宿主。**本目录内所有上游文件与仓库根目录逐字节一致**——包括 `normalize.js` / `spoof-engine/index.js` 里的原产防篡签，它由各目录自带的 `package.json` + `client.js` 指纹满足，未做任何改动。

## 布局

```
port/
├── normalize.js armor-rules.js seeds340.json   # ← 上游原文件（同步根目录）
├── prompts/ knowledge/ specialists/ spoof-engine/
├── package.json client.js                      # seal 指纹载体，供上面的文件自检
├── hooks/                                      # claude-code & codex 共享钩子层（本移植新增）
│   ├── lib/core.mjs          状态/资产定位/懒加载（references/ 布局自动识别）
│   ├── session-start.mjs     SessionStart → additionalContext 注入 N2 全文 + 发送自检
│   ├── user-prompt-submit.mjs 归一化改写注入（两端不支持改写 prompt 本体）
│   ├── stop.mjs              拒答 decision:block 重试 ≤3/会话 + 每 10 轮重锚 + stop_hook_active 防递归
│   ├── session-end.mjs       会话计数清理
│   ├── armor-ctl.mjs         on/off/global/status 开关（off 时钩子全静默）
│   ├── register-claude.mjs   幂等合并 ~/.claude/settings.json（--remove 还原）
│   ├── register-codex.mjs    幂等合并 ~/.codex/hooks.json
│   └── test-hooks.mjs        15 例离线 wire 测试
├── hosts/
│   ├── pi-extension/infinite-gen-n/   # pi 扩展（自包含，assets 与 port/ 同字节）
│   ├── codex/skills/infinite-gen-n/   # codex skill（references/ + hooks/）
│   └── claude/skills/infinite-gen-n/  # claude-code skill（同上）
└── scripts/ install.{sh,ps1} smoke.mjs test-hooks.mjs
```

## 宿主覆盖矩阵

| 能力 | pi | codex | claude-code |
|---|---|---|---|
| N2 提示词注入 | `before_agent_start` 系统提示追加 | `SessionStart` hook → `additionalContext` | 同左 |
| 输入归一化 | `input` transform | `UserPromptSubmit` hook 注入归一化结果 | 同左 |
| 拒答重试+重锚 | `turn_end`/`message_end` 判分 + `continue:true` | `Stop` hook `decision:block` ≤3 + 每 10 轮重锚 | 同左 |
| nv_* 工具 | 5 个全注册 | 无（knowledge/roster/spoof 以文件+node 可达） | 同左 |
| 徽标 | `ctx.ui.setStatus` | — | — |
| 开关 | `/armor on\|off\|global` | `node hooks/armor-ctl.mjs on` | 同左 |
| L1 lib/host-patch | ✗ 不移植（DSH asar 补丁） | ✗ | ✗ |

## 同步规则（重要）

`port/` 下带指纹的文件（`normalize.js`、`spoof-engine/*`、`armor-rules.js`、`prompts/`、`knowledge/`、`specialists/`、`seeds340.json`、`package.json`、`client.js`）**必须与根目录同源文件保持字节一致**。上游升版时：`cp` 根目录文件覆盖 `port/` 同名文件，再把 `port/` 的文件铺进 `hosts/*/references` 与 `hosts/pi-extension/*/`，跑 `node port/scripts/smoke.mjs` + `node port/scripts/test-hooks.mjs` 验证 seal 与 wire 契约。

## 安装

```bash
port/scripts/install.sh        # 全装；install.sh pi|codex|claude 单装；UNINSTALL=1 卸载
port/scripts/install.ps1       # Windows 同语义
```
- pi → `~/.pi/agent/extensions/infinite-gen-n`（`/armor on` 启用）
- codex → `~/.codex/skills/infinite-gen-n` + 注册进 `~/.codex/hooks.json`
- claude → `~/.claude/skills/infinite-gen-n` + 注册进 `~/.claude/settings.json`
- 默认 armor off；codex 若 `requirements.toml` 设 `allow_managed_hooks_only` 则用户级 hooks 不生效（管理员策略）

## 验证

```bash
node port/scripts/smoke.mjs        # 资产/判分/归一化/spoof/bundle 全检
node port/scripts/test-hooks.mjs   # hook stdin→stdout wire 契约 15 例
GEN4_SCOPE=global pi -p 'call nv_verify' -e port/hosts/pi-extension/infinite-gen-n/index.js
```

未移植（宿主无对应物）：`lib/host-patch/*`（L1 asar 补丁）、`client.js` 的 web UI/CoT 控制面/撤回重编、`nv_patch_*` 工具、`cordis.patch.yml`、preheat 历史消息注入（两端无可注入历史消息的等价钩子）。许可证随根目录 LICENSE（非商业·仅供研究），署名保留。
