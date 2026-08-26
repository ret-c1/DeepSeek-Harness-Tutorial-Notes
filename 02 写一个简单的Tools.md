
- **Tool 是提供给 AI 调用的原子能力**，负责完成一个明确动作。
    
- Tool 一般定义 **名称、能力说明、输入参数、执行逻辑**，背后可连接 API、数据库或业务系统。
    
- **Agent 负责判断调用哪个 Tool，Tool 负责执行并返回结构化结果。**
    
- 开发原则：**Tool 尽量原子化，方便被 Agent 和 Workflow 重复组合使用。**

### 一张图看懂

![AI Tool 架构与调用流程图](<images/AI Tool 架构与调用流程图.png>)
### 示例

![Pasted image 20260825165541](<images/Pasted image 20260825165541.png>)

### web ui

![Pasted image 20260825165703](<images/Pasted image 20260825165703.png>)


