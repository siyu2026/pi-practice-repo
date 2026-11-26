# 实践课5：Pi Agent 工具调用与会话恢复

姓名：谌思雨

学号：202430224066

- 个人作业地址：https://github.com/siyu2026/pi-practice-repo/blob/main/practice5/practice-05.md
- 小组组织仓库：https://github.com/SAD-OpenLab/pi-hunnu-2026
- 源码提交编号：c3cc91632d0a1950fb122605b190233f2aa0006e
- Node.js 版本：24.18.0
- npm 版本：11.16.0

---

## A. 单轮交互与工具调用

### 实验准备

在源码仓库根目录创建 `handoff.txt`，写入两行：

```powershell
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile my‑group‑05
```

### 启动 Pi 并让它读文件

```powershell
node .\packages\coding-agent\dist\cli.js
```

在 Pi 新会话中输入：
```
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

**观察项：**

| 记录项 | 实际结果 |
|---|---|
| 是否调用 read 工具 | **是** |
| read 调用次数 | **1 次** |
| Pi 是否正确返回文件内容 | **是**，返回"待办：补充 README 的启动说明"和"启动命令：npm run demo -- --profile my-group-05" |
| 模型调用轮次 | **2 轮**（第 1 轮决定调 read → read 执行 → 第 2 轮拿到结果后生成回复） |
| 实际日志顺序 | `[P4] Agent 即将请求模型` → `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型` |

**截图 S1a：** 用户输入 read 指令。

![S1a 用户输入 read 指令](images/s1-read-handoff1.png)

**截图 S1b：** Pi 执行 read 工具 → 返回 handoff.txt 完整内容 → 两类 `[P4]` 日志依次出现。

![S1b 执行 read 并返回结果](images/s1-read-handoff2.png)

### 图 1：单轮工具调用的代码级时序图

![图 1 时序图](images/fig1-sequence.jpg)

**时序图箭头对应的真实函数 / 语句：**

| 阶段 | 源码文件 | 关键函数 / 行号 | 说明 |
|---|---|---|---|
| 交互层入口 | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` | L3325 `onSubmit` 回调 | 编辑器回车触发，把用户输入交给 Agent |
| Agent 循环入口 | `packages/agent/src/agent.ts` | L382 `async prompt()` | 接收用户消息，进入 agent 循环 |
| 模型请求层 | `packages/ai/src/` | AI 包适配器 | 统一封装不同模型提供方的 API 调用，请求远端模型服务 |
| read 工具执行 | `packages/coding-agent/src/core/tools/read.ts` | L3 `fsAccess` / `fsOpen` / `fsReadFile` | 底层用 Node.js `fs/promises` 做文件系统调用 |
| 返回界面 | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` | L3649 `message_update` / L3685 `message_end` | 订阅会话事件，增量渲染回复（update），完成时关闭光标（end） |

---

## B. 恢复上次会话 vs 新建会话

### B1. 恢复原会话，继续提问

先退出当前 Pi（`/quit`），然后用 `-c` 参数重新启动：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

观察终端是否显示 A 阶段的聊天记录（历史消息恢复了）。然后输入：

```
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

**记录：**

| 观察项 | 实际结果 |
|---|---|
| 是否显示 A 阶段历史记录 | **是**，恢复后直接显示 A 阶段 read handoff.txt 的完整记录和返回结果 |
| 是否调用工具 | **否**（用户要求不要调用工具，且模型已经从历史里读到了命令） |
| 回答中是否包含 handoff.txt 里的启动命令 | **是**，完整返回 `npm run demo -- --profile my-group-05` |
| 模型调用轮次 | **1 轮**（日志只有 1 条 `[P4] Agent 即将请求模型`） |

**截图 S2a：** `node cli.js -c` 启动。

![S2a -c 启动信任对话框](images/s2-start-c.png)

**截图 S2b：** 恢复成功后，会话历史完整保留了 A 阶段的 read handoff.txt 记录和返回结果。

![S2b 恢复出 A 阶段历史](images/s2-resume-session.png)

**截图 S2c：** 输入新提问后，Pi 没有调用任何工具，直接从恢复的历史中拿到启动命令，返回了完整的 README 启动说明。日志只有 1 条 `[P4] Agent 即将请求模型`，说明只进入了 1 轮模型调用。

![S2c 恢复会话的回复](images/s2-new-question-reply.png)

### B2. 新建会话，同样提问

在同一个 Pi 里输入 `/new` 开始新会话，然后输入完全相同的提问：

```
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

**记录：**

| 观察项 | 实际结果 |
|---|---|
| 是否调用工具 | **否** |
| 回答中是否包含 handoff.txt 里的启动命令 | **否**，模型回复"这次会话里没有交接单或任何启动命令的内容...我无法起草启动说明" |
| 模型调用轮次 | **1 轮**（日志只有 1 条 `[P4] Agent 即将请求模型`） |

**截图 S3a：** 输入 `/new` 后，界面显示 "New session started"，聊天历史已清空。

![S3a /new 新会话](images/s3-new-session.png)

**截图 S3b：** 输入完全相同的提问后，Pi 开始 Working，只有 1 条 `[P4] Agent 即将请求模型`。

![S3b 新会话提问 Working](images/s3-call-tool.png)

**截图 S3c：** Pi 得到最终回复，模型自己发现缺少信息，因为新会话的历史里没有 A 阶段读到的 handoff.txt 内容。

![S3c 新会话的回复](images/s3-question-reply.png)

### 两次会话对比

| | B1 恢复旧会话 | B2 新建会话 |
|---|---|---|
| 聊天历史 | 包含 A 阶段完整记录（read 指令 + 工具执行 + 返回结果） | 空，只有本次提问 |
| 是否调用工具 | 否（用户要求 + 历史里已有数据） | 否 |
| 是否返回启动命令 | **是**，完整返回 `npm run demo -- --profile my-group-05` | **否**，回复"没有启动命令的内容，无法起草" |
| 模型调用轮次 | 1 轮 | 1 轮 |
| 模型请求带上的消息 | 历史消息（A 阶段 2 条用户消息 + 工具结果 + 回复）+ 本次提问 | 只有本次提问这 1 条 |

### 图 2：恢复旧会话 vs 新建会话 的对照流程图

![图 2 对照流程图](images/fig2-compare.jpg)

---
