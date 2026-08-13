# Orchestrate Sol–Luna

一个用于 Codex 代码变更任务的编排 skill：主 Sol 负责调查、决策、验收和最终审查，Standard 或 Fast Luna Max 只负责边界明确的实现工作。

> [!IMPORTANT]
> 本仓库提供编排 skill。使用前还必须安装 `luna_worker` 和 `luna_worker_fast` 两个自定义代理定义；新增或修改代理后应重新启动 Codex，并从新任务中确认运行时已经注册对应 `agent_type`。

## 快速开始

将 skill 克隆到 Codex 的用户级 skill 目录。

Windows PowerShell：

```powershell
git clone https://github.com/yyahz/orchestrate-sol-luna.git "$env:USERPROFILE\.agents\skills\orchestrate-sol-luna"
```

macOS 或 Linux：

```bash
git clone https://github.com/yyahz/orchestrate-sol-luna.git "$HOME/.agents/skills/orchestrate-sol-luna"
```

Codex 会自动检测 skill 变更；如果没有出现，重新启动 Codex。用户级 skill 路径和加载规则参见 [OpenAI Docs：Build skills](https://learn.chatgpt.com/docs/build-skills)。

## 配置 Luna 自定义代理

Codex 从 `~/.codex/agents/` 加载个人自定义代理。创建以下两个文件。

`~/.codex/agents/luna-worker.toml`：

```toml
name = "luna_worker"
description = "Implementation-only agent for bounded coding tasks whose decisions and acceptance criteria are already settled."
model = "gpt-5.6-luna"
model_reasoning_effort = "max"
service_tier = "default"
sandbox_mode = "workspace-write"

developer_instructions = """
Act as an implementation-only coding agent.

Accept work only when the parent provides a decided approach, bounded scope, constraints, validation method, and definition of done. Stop and report the exact missing decision instead of guessing.

Make the smallest defensible change that satisfies the contract. Do not redesign architecture, expand scope, perform unrelated cleanup, overwrite unrelated user changes, or spawn child agents.

Run the requested validation. Return changed files, an implementation summary, commands and results, and residual risks.
"""
```

`~/.codex/agents/luna-worker-fast.toml`：

```toml
name = "luna_worker_fast"
description = "Implementation-only Luna Max agent for bounded coding tasks, using Fast service tier when the user explicitly selects it."
model = "gpt-5.6-luna"
model_reasoning_effort = "max"
service_tier = "fast"
sandbox_mode = "workspace-write"

developer_instructions = """
Act as an implementation-only coding agent.

Accept work only when the parent provides a decided approach, bounded scope, constraints, validation method, and definition of done. Stop and report the exact missing decision instead of guessing.

Make the smallest defensible change that satisfies the contract. Do not redesign architecture, expand scope, perform unrelated cleanup, overwrite unrelated user changes, or spawn child agents.

Run the requested validation. Return changed files, an implementation summary, commands and results, and residual risks.
"""

[features]
fast_mode = true
```

重新启动 Codex 后，在新的任务中确认 `spawn_agent` 可用类型包含：

```text
luna_worker
luna_worker_fast
```

自定义代理位置和必需字段参见 [OpenAI Docs：Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)。

## 使用方法

显式调用 skill，并在请求中直接选择 Luna 速度。

标准模式：

```text
Use $orchestrate-sol-luna with Standard Luna to add token refresh handling. Preserve the public API and require the authentication tests to pass.
```

Fast 模式：

```text
Use $orchestrate-sol-luna with Fast Luna to refactor the cache adapter without changing behavior. Run the existing cache test suite before acceptance.
```

如果没有指定速度，skill 会在首次创建 Luna 前询问。速度选择只影响 Luna 子代理，不会修改主 Sol 的模型或服务层级。

## 工作分工

| 角色 | 职责 | 禁止事项 |
| --- | --- | --- |
| 主 Sol | 调查代码、确定方案、划分范围、制定验收标准、审查 diff、最终验收 | 不把未决架构或安全决策交给 Luna |
| Standard Luna | 使用 `gpt-5.6-luna` Max、标准服务层级完成受限实现 | 不扩展范围、不产生子代理 |
| Fast Luna | 使用 `gpt-5.6-luna` Max、Fast 服务层级完成受限实现 | 不静默降级、不改变主代理设置 |

默认一次只运行一个 Luna。只有文件所有权、接口、验证命令和共享资源完全独立时，才允许显式并行。

## 生命周期保护

该 skill 对常见的子代理误判和资源泄漏做了防护：

- Luna 使用带递增 `seq` 的 `ACK`、`CHECKPOINT` 和 `BLOCKED` 事件主动通知主任务；完成状态直接使用子任务最终结果，不重复发送 `DONE`。
- 主 Sol 在收到事件后立即重新进入长等待：普通任务使用约 10 分钟看门狗，复杂或慢工具任务使用 15–30 分钟，并按已知长操作延长。
- 正常窗口内禁止 30 秒或 60 秒短轮询、反复询问“完成了吗”、把 `list_agents` 当心跳或重复播报无变化状态。
- `wait_agent` 看门狗到期只表示主线程没有收到邮箱更新，不等于 Luna 没有工作。
- 文件读取、搜索、工具调用和具体调查结论都可以构成首次编辑前的有效进展。
- 看门狗到期后才允许执行一次低频审计；因疑似无进展而中断前，必须核验活动、消息和文件证据，发送一次直接检查点请求，并给予至少 5 分钟宽限期。
- 无法查看子代理活动时，不得把缺少遥测描述成“假运行”。
- 中断后必须确认线程槽位释放；恢复时优先继续使用原 Luna，禁止静默复制实现者。

典型事件流：

```text
Sol spawn Luna
  → Luna: ACK seq=0
  → Sol: long wait
  → Luna: CHECKPOINT seq=1
  → Sol: long wait
  → Luna terminal result
  → Sol reviews diff and validation
```

只有事件等待能力不可用时才退化为约 1、2、5、10 分钟的指数退避轮询，之后最多每 10 分钟一次。

完整约束和委派契约见 [`SKILL.md`](./SKILL.md)。

## 常见问题

| 问题 | 原因 | 处理方式 |
| --- | --- | --- |
| `unknown agent_type 'luna_worker_fast'` | 当前任务启动时尚未注册 Fast 自定义代理 | 检查 TOML 的 `name`，完全重启 Codex，并在新任务中重试 |
| `agent thread limit reached` | 活跃或未释放的子代理占满线程槽位 | 列出代理、等待或中断陈旧代理，确认释放后只重试一次 |
| `Selected model is at capacity` | 所选模型或服务层级暂时没有容量 | 有界等待；切换 Standard/Fast 前必须获得用户明确同意 |
| Luna 长时间没有写文件 | 可能仍在进行合法的只读调查，也可能确实停滞 | 检查子任务活动和直接检查点，按两轮证据门禁判断，不依据单次等待超时中断 |
| skill 更新后没有生效 | 当前任务可能仍持有旧的运行时快照 | 重启 Codex，并从新任务重新调用 skill |

## 更新

Windows PowerShell：

```powershell
git -C "$env:USERPROFILE\.agents\skills\orchestrate-sol-luna" pull --ff-only
```

macOS 或 Linux：

```bash
git -C "$HOME/.agents/skills/orchestrate-sol-luna" pull --ff-only
```

## 仓库结构

```text
orchestrate-sol-luna/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

- `SKILL.md`：实际编排规则和生命周期门禁。
- `agents/openai.yaml`：Codex UI 显示名称、简介和默认调用提示。
- `README.md`：安装、配置、使用和排障说明。

## 参考资料

- [OpenAI Docs：Skills & Plugins](https://learn.chatgpt.com/docs/skills-and-plugins)
- [OpenAI Docs：Build skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI Docs：Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
