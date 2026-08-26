

![ChatGPT Image 2026年8月25日 14_02_22](<images/ChatGPT Image 2026年8月25日 14_02_22.png>)

![Context管理系统边界图](<images/Context管理系统边界图.png>)



对，你现在这个感觉基本是对的。

**Context Management 在 DeepSeek Harness 里首先是 Harness Runtime 自己负责的基础能力，不是你必须额外写一个 `context-management plugin`。**

你把 Workflow 挂载取消以后，如果现在还能出现这种过程：

```text
用户：判断 server-01 风险

LLM
↓
调用 get_asset

Tool 返回资产信息
↓
Harness 自动放回当前 Context

LLM 再判断
↓
调用 get_vulnerabilities

Tool 返回漏洞
↓
Harness 再加入 Context

LLM 再判断
↓
调用 get_events

最后综合回答
```

这里其实已经同时验证了两件事：

```text
Agent Loop
负责：
执行 → 观察 → 再判断 → 再执行

Context Management
负责：
把用户消息
+ 历史消息
+ Tool Call
+ Tool Result
持续组织给下一轮 LLM
```

所以你**不需要自己手工把 Tool Result 再塞回 Prompt**。如果这些都要开发者自己处理，那 Harness 的价值就小很多了。

你现在可以把整个关系重新理解为：

```text
DeepSeek Harness
│
├── Agent Loop           ← Harness 自己处理
│
├── 基础 Context 管理     ← Harness 自己处理
│   ├── 对话历史
│   ├── Tool Call
│   ├── Tool Result
│   └── 当前执行状态
│
├── Tool                 ← 你开发
│
├── Workflow             ← 你按需要开发
│
├── Memory Plugin        ← 你按需要扩展
│
└── RAG / 业务 Context   ← 你按需要接入
```

不过这里有个重要区别：

> **Harness 帮你“管理 Context”，不代表所有 Context 都会自动产生。**

比如：

**自动就有的：**

```text
当前用户输入
历史对话
Tool 调用
Tool 返回值
Agent 中间执行状态
```

这些一般属于 Harness Runtime 的职责。

但下面这些通常还是需要你提供能力：

```text
长期用户记忆
      ↓
Memory Plugin

企业知识
      ↓
RAG

当前用户身份 / 权限
      ↓
Auth / SSO

业务规则
      ↓
Prompt / Tool / Workflow / Knowledge

外部系统实时数据
      ↓
Tool / MCP
```

然后 Harness 再负责把它们变成模型当前能用的 Context。

所以你现在真正应该测试的，已经不是：

> “Context Management 能不能工作？”

这个你实际上已经验证了。

下一阶段应该测它的**边界**。

例如连续问：

```text
1. 查一下 server-01

2. 它有哪些高危漏洞？

3. 负责人是谁？

4. 那这些漏洞有没有对应安全事件？

5. 综合前面的信息，你觉得它风险高吗？
```

如果整个过程中，你没有 Workflow，也没有手工传递：

```text
asset_id
hostname
漏洞结果
事件结果
```

模型仍然能够正确关联并调用原子 Tool，那么你就可以比较明确地下结论：

> **DeepSeek Harness 已经内置了 Session + Tool Result + Agent Loop 层面的基础 Context Management。**

而你以后真正需要开发的，其实是：

> **“哪些额外业务信息值得进入 Context。”**

这比“怎么把 Context 传给 LLM”更重要。

因此你之前那套架构可以再精简成一句：

> **Tool 提供能力，Memory/RAG 提供额外上下文，Harness 负责 Context Management 和 Agent Loop。**

这个理解已经比较接近 Harness 的核心了。
