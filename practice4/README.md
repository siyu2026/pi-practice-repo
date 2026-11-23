# 实践课4：Pi Agent 模型调用与运行流程

姓名：谌思雨

学号：202430224066

- 个人作业地址：https://github.com/siyu2026/pi-practice-repo/blob/main/practice4/README.md
- 小组组织仓库：https://github.com/SAD-OpenLab/pi-hunnu-2026
- 源码提交编号：c3cc91632d0a1950fb122605b190233f2aa0006e
- Node.js 版本：24.18.0
- npm 版本：11.16.0

---

## 一、源码修改：给 Agent 循环加两行日志

修改文件：`packages/agent/src/agent-loop.ts`

### 1. 模型调用前打印日志

在 `const response = await streamFunction(...)` **上方**插入：

```ts
console.error("[P4] Agent 即将请求模型");
```

**截图 S1：** 编辑器中显示文件名、行号、新增的 `[P4] Agent 即将请求模型` 日志，以及下面紧跟着的 `await streamFunction(...)`。

![S1 模型调用前日志](images/s1-before-stream.png)

### 2. 工具结果加入上下文后打印日志

在 `currentContext.messages.push(result);` **下方**插入：

```ts
console.error("[P4] 工具结果已加入上下文");
```

完整代码片段：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

**截图 S2：** 显示 for 循环、`push(result)` 行和紧接着新增的 `[P4] 工具结果已加入上下文` 日志。

![S2 工具结果日志](images/s2-after-push.png)

---

## 二、重新编译并启动

### 1. 重新编译

在源码仓库根目录执行：

```powershell
npm run build
```

**截图 S3：** 需包含 build 结束 + `$LASTEXITCODE` 输出 `0`。

![S3 build 完成](images/s3-build-ok.png)

![S3 $LASTEXITCODE 输出](images/s3-lastexitcode.png)

### 2. 启动编译产物

```powershell
node .\packages\coding-agent\dist\cli.js
```

**截图 S4：** 显示启动命令和成功打开的 Pi 交互界面。

![S4 启动编译产物](images/s4-start-cli.png)

---

## 三、对比两次运行

### 实验准备

在源码仓库根目录创建 `practice4.txt`，写入一行实验代号（ `P4-TEST-2026`）。

### 会话 A：直接问答（不读文件、不调用工具）

**输入给 Pi 的指令：**
```
请直接用一句话解释什么是 Git 分支。
```

**记录：**

| 观察项 | 实际记录 |
|---|---|
| 是否调用工具 | **否**，直接让模型回答，全程没有调用任何工具 |
| 出现了几条 `[P4] Agent 即将请求模型` | **1 条** |
| 出现了几条 `[P4] 工具结果已加入上下文` | **0 条**（因为没有工具被调用） |
| 进入了几轮模型调用 | **1 轮** |
| Pi 最终回复 | "Git 分支是指向某次提交的可移动指针，让你在不影响主线的情况下并行开发、测试或合并主线。" |

**实际日志（只有一行）：**

```text
[P4] Agent 即将请求模型
```

**截图 S5：** 会话 A 的输入指令、最终回复、终端中出现的 `[P4]` 日志。

![S5 会话 A 直接问答](images/s5-session-a.png)

### 会话 B：读取文件（调用 read 工具）

**输入给 Pi 的指令：**
```
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

**记录：**

| 观察项 | 实际记录 |
|---|---|
| 是否调用工具 | **是**，调用了 `read D:/git-repos/pi-hunnu-2026/practice4.txt` |
| 出现了几条 `[P4] Agent 即将请求模型` | **2 条** |
| 出现了几条 `[P4] 工具结果已加入上下文` | **1 条** |
| 进入了几轮模型调用 | **2 轮**（第 1 轮决定调工具，第 2 轮拿到工具结果后生成最终回复） |
| Pi 返回的实验代号 | **P4-TEST-2026** |

**按出现顺序抄录实际日志：**

```text
[P4] Agent 即将请求模型        ← 第 1 轮：模型收到用户指令，决定调用 read 工具
[P4] 工具结果已加入上下文       ← read 执行完毕，结果写入 messages
[P4] Agent 即将请求模型        ← 第 2 轮：带着工具结果的新 context 再次请求模型
```

**截图 S6：** 会话 B 的输入、read 工具记录、返回的代号、终端里的两类 `[P4]` 日志。

![S6a 会话 B 上半](images/s6-session-b1.png)

![S6b 会话 B 下半](images/s6-session-b2.png)

---

## 四、运行流程分析

### 谁读了文件？下一轮模型请求多带了什么？

**执行链路：**

1. 用户在 Pi 里输入指令 → `coding-agent` 接收
2. `coding-agent` 转给 `agent` 模块，进入 agent 循环
3. **第 1 轮模型请求**（`[P4] Agent 即将请求模型`）：模型判断需要调用 `read` 工具，返回工具调用指令
4. **Agent 执行 `read` 工具**：本地文件系统读取 `practice4.txt`，拿到内容 `P4-TEST-2026`
5. **工具结果写入 messages**（`[P4] 工具结果已加入上下文`）：`currentContext.messages.push(result)` 把工具返回值追加到对话历史
6. **第 2 轮模型请求**（`[P4] Agent 即将请求模型`）：这次发给模型的 context **多了一条 tool result message**，包含文件内容

**结论：** 执行 `read` 的不是模型（模型只发指令），是 **agent 循环在本地执行** 工具。工具执行完后结果被追加到 messages，下一轮模型请求的 context 就带上了这个新 message，模型读到了文件内容，于是返回 "P4-TEST-2026"。

### 两次会话的模型调用轮次对比

| | 会话 A（直接问答） | 会话 B（读取文件） |
|---|---|---|
| 是否调用工具 | 否 | 是（read practice4.txt） |
| 模型调用轮次 | **1 轮** | **2 轮** |
| 日志顺序 | `[P4] Agent 即将请求模型` | `[P4] Agent 即将请求模型` → `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型` |
| 为什么轮数不同 | 模型直接就能回答，不需要工具 | 第 1 轮模型决定调工具 → 工具执行 → 第 2 轮拿到结果再回答 |

### 简化流程图

```text
用户输入 "请用 read 工具读取 practice4.txt"
       │
       ▼
┌──────────────┐    ① 接收指令    ┌──────────┐    ② 组装 context    ┌────┐    ③ 请求远程模型    ┌──────────┐
│ coding-agent │─────────────────▶│  agent   │─────────────────────▶│ ai │────────────────────▶│ 远程模型  │
└──────────────┘                  └────┬─────┘                       └────┘                     └──────────┘
                                        │                                   │
                                        │ ④ 模型返回：调用 read 工具         │
                                        │                                   │
                                        ▼                                   │
                               ┌──────────────┐                             │
                               │ agent 循环执行 │                             │
                               │ read 工具      │                             │
                               └──────┬───────┘                             │
                                      │                                     │
                                      ▼                                     │
                          ⑤ [P4] 工具结果已加入上下文                         │
                          messages.push(result)                              │
                                      │                                     │
                                      ▼                                     │
                          ⑥ 再次组装 context（多了一条 tool result）           │
                          [P4] Agent 即将请求模型 ──────────────────────────▶│
                                                                             │
                                                                             ▼
                                                                      ⑦ 模型返回最终回复
```

**关键观察：**
- `[P4] 工具结果已加入上下文` 出现在两次 `[P4] Agent 即将请求模型` 之间
- Agent 循环就是这样：请求模型 → 拿到回复 → 如果有工具调用就执行 → 把结果 push 进 messages → 再次请求模型，直到模型返回的是最终回答而不是工具调用

---
