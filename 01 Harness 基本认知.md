
### 业务架构图

![Pasted image 20260820141455](<images/Pasted image 20260820141455.png>)
### 技术架构图


![Harness 多层智能架构图](<images/Harness 多层智能架构图.png>)


> **Harness 自己负责“Agent 怎么运行”，开发者主要负责“Agent 能做什么业务”。**

也就是：

```text
Harness
提供运行底座、编排机制、上下文、会话、调度、日志等通用能力
        ↓
开发者
把企业自己的 API、知识、流程、权限、UI 等能力接进来
```

### 哪些通常是 Harness 自带

|能力|说明|
|---|---|
|**Agent Loop**|模型判断 → 调 Tool → 看结果 → 再判断的循环机制|
|**Workflow Engine**|Workflow 的运行/编排机制|
|**Context Management**|上下文组织、裁剪、注入|
|**Scheduling**|定时任务、触发执行机制|
|**Session**|会话生命周期、会话状态|
|**Storage 基础能力**|提供持久化接口/机制|
|**Observability / Trajectory**|事件、调用过程、运行轨迹|
|**Plugin Governance**|Plugin 注册、加载、生命周期管理|
|**Web UI / CLI / API 基础入口**|Harness 自己的交互入口|
|**LLM 调用框架**|连接和调用模型的基础机制|

这些一般理解为：

> **不用为了实现 Agent Loop 再自己写一个 Agent Loop 插件。Harness 已经在运行。**

---

### 哪些主要由开发者自己开发

|能力|你要开发什么|
|---|---|
|**Tools / MCP**|企业业务能力，例如查资产、查漏洞、创建工单|
|**业务 Workflow**|例如“重点资产风险评估”“专项检查流程”|
|**RAG / Knowledge 内容与接入**|接企业知识库、法规、文档、向量库|
|**Memory 业务逻辑**|要记什么、怎么提取、怎么召回、怎么更新|
|**UI Extension**|自定义业务 UI、卡片、表格、操作界面|
|**外部系统连接**|CMDB、漏洞平台、SOC、工单系统等 API|
|**业务权限规则**|谁能查什么、谁能执行什么操作|
|**业务数据存储**|Plugin 自己需要保存的业务数据|

这部分才是你现在写 Plugin 的重点。

---

### 还有一类是「Harness 提供机制，你负责配置/实现」

最容易混淆的是这些：

```text
Memory
Sandbox
RAG
Auth
Storage
Observability
```

不是简单的“全自带”或者“全自己写”。

更准确的是：

```text
Harness 提供底座 / 接口 / 生命周期
        +
开发者提供具体实现 / 配置 / 企业系统
```

例如 **Sandbox**：

```text
Harness：支持隔离执行机制

开发者：
写 Tool 时声明
“这个危险操作应该进 Sandbox”
```

而不是：

```text
开发者专门再写一个 Sandbox Plugin
```

Memory 也是类似：

```text
Harness
提供 Session / Storage / Plugin / Context 等机制

        ↓

你开发 Memory Plugin
定义：
提取什么
存什么
什么时候召回
怎么注入 Context
```

---

所以你现在学习 Harness，可以直接记成三层：

```text
① Harness 自带
运行 Agent
编排
Context
Session
调度
日志
Plugin 机制

        ↓

② 开发者扩展
Tool / MCP
Workflow
Memory
RAG
UI
企业认证与业务规则

        ↓

③ 企业资源
业务系统
数据库
知识库
API
LLM
```

最核心的一句话仍然是：

> **Harness 管“怎么运行”，Plugin 管“有什么能力”，企业系统负责“真正执行”。**
