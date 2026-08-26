
![插件到多智能体协作架构图](<images/插件到多智能体协作架构图.png>)


> **Plugin 是你装业务能力的容器；Tool、Workflow、Multi-Agent 是三种不同的组织/调用方式。**

可以这样看：

```text
Plugin
│
├── 注册 Tool
│     └── 原子能力
│
├── 注册 Workflow
│     └── 固定流程，内部可以调用多个 Tool
│
└── 定义 Agent / Subagent
      └── 让多个 Agent 分工，每个 Agent 又可以调用 Tool / Workflow
```

例如你的安全插件里可以同时有：

```text
security-plugin
│
├── Tool
│   ├── query_asset
│   ├── query_vulnerability
│   └── query_event
│
├── Workflow
│   └── asset_risk_check
│       ├── query_asset
│       ├── query_vulnerability
│       └── query_event
│
└── Multi-Agent
    ├── asset-agent
    ├── vuln-agent
    └── incident-agent
```

关键区别是“谁决定下一步”。

```text
Tool
用户/Agent
  ↓
直接调用一个能力


Workflow
用户/Agent
  ↓
调用固定流程
  ↓
A → B → C


Multi-Agent
主 Agent
  ↓
自己判断怎么拆任务
  ↓
Agent A    Agent B    Agent C
  ↓          ↓          ↓
Tool       Tool       Workflow
```

所以你可以把它理解成三层：

> **Tool = 能力**
> 
> **Workflow = 能力的固定组合**
> 
> **Multi-Agent = 多个 AI 角色对这些能力进行动态分工**

而 **Plugin 只是把这些东西注册进 Harness**。

你写 Plugin 时，不是声明：

```text
mode = tool
或者
mode = workflow
或者
mode = multi-agent
```

而是你根据业务需要，在 Plugin 里提供不同能力。

你现在已经写的那些 `ctx.tools.register(...)`，就是最底层：

```text
Plugin
  ↓
注册 Tool
```

以后如果要做复杂业务，可以在上面继续叠：

```text
已有 Tool
   ↓
固定执行逻辑
   ↓
Workflow
```

再复杂：

```text
已有 Tool + Workflow
        ↓
多个 Agent 各自负责一块
        ↓
Multi-Agent
```

一句话记：

> **Plugin 是代码载体，Tool 是原子能力，Workflow 是固定编排，Multi-Agent 是多个 Agent 动态协作。**

不是四个互斥的东西，而是**一层一层往上搭**。
