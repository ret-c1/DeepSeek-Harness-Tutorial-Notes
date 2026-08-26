
Sandbox 可以理解为 **Tool 执行危险动作时的一层安全保险**。开发 Tool 时，如果涉及 Shell、脚本、文件修改、进程启动等真实环境操作，就应通过 Sandbox 受控执行。

它不是一个单独的业务插件，而是通过 **权限、范围、隔离和审批** 限制 Agent 的执行边界。简单说就是：**Tool 决定能做什么，Sandbox 决定最多允许做到哪里。**

### 一张图看懂

![沙箱治理与代理架构信息图](<images/沙箱治理与代理架构信息图.png>)

### 示例

![Pasted image 20260825171535](<images/Pasted image 20260825171535.png>)


### web ui

![Pasted image 20260825171617](<images/Pasted image 20260825171617.png>)



### 进一步解释

> **Sandbox 是你写 Tool 时给“危险执行动作”加的一层保险，不是专门再写一个 Sandbox 插件来替你运行所有东西。**

比如一个 Tool：

```text
查询资产
→ 调 API
→ 不需要 Sandbox

执行扫描脚本
→ python scan.py
→ 放进 Sandbox

修改配置文件
→ 写文件
→ 放进 Sandbox
```

所以结构通常是：

```text
Plugin
  ↓
注册 Tool
  ↓
Tool 内部有危险动作
  ↓
通过 Sandbox-aware Executor 执行
  ↓
限制目录 / 权限 / 进程范围
```

而你刚才 Codex 写的 `sandbox-test` 插件，只是一个**测试 Sandbox 是否生效的实验插件**，不是生产中必须存在的“Sandbox 插件”。它内部也是通过 `sandboxPolicy` + `ctx.shell` 来验证不同模式。

一句话记住：

> **Tool 是功能，Sandbox 是 Tool 执行危险动作时的安全保险。**
