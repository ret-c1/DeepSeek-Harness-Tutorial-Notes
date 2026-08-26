### 是什么?使用场景?


|概念|是什么|作用|使用场景|
|---|---|---|---|
|**Trajectory**|Agent 一次任务的完整执行轨迹|看清 AI **实际怎么做的**，方便排错、审计、复盘|答案错误、Tool 调错、调用过多、异常重试、用了旧 Memory|
|**Observability**|对 Agent 运行过程进行持续监控和分析的能力|判断 Agent **整体运行得好不好**，发现稳定性、性能、成本问题|看成功率、错误率、耗时、Token、Tool 失败率、异常告警|

两者关系：

```text
一次任务
Prompt → LLM → Tool → LLM → Tool → Result
                    ↓
               Trajectory
             记录这次怎么走


很多次 Trajectory
        ↓
统计 / 指标 / 日志 / 告警
        ↓
   Observability
看整个 Agent 系统运行怎么样
```

放到 DeepSeek Harness 里：

> **Trajectory：主要用自带能力查看单次 Agent 执行过程。**  
> **Observability：Harness 提供日志、Event、Telemetry 等基础能力；企业上线后再按需接监控、Dashboard 和告警。**

最简单的记忆：

> **Trajectory = 查一次为什么错。**  
> **Observability = 看长期运行好不好。**


![Pasted image 20260825154924](<images/Pasted image 20260825154924.png>)


### 对接日志平台


但更准确一点：

> **Harness 把日志/Telemetry 吐到日志或可观测平台，运维在平台里查询、做 Dashboard、设告警。**

链路可以理解成：

```text
DeepSeek Harness
   ↓
Trajectory / Event / Telemetry
   ↓
OpenTelemetry / 日志采集
   ↓
Grafana + Loki
或 ELK / Splunk / SIEM
   ↓
运维查询、统计、告警
```

不过要纠正一个小点：

> **Grafana 本身主要是展示和查询界面，不是单独的日志存储。**

常见组合是：

```text
Grafana
   +
Loki
```

Loki 存日志，Grafana 查和展示。

运维之后可以自己看：

```text
某个 Tool 失败了多少次
某个 Session 为什么失败
最近 1 小时 Agent 错误率
平均耗时
哪些 Tool 最慢
是否出现连续重试
```

所以职责边界很清晰：

> **开发/Harness：把该记录的内容规范地吐出来。**  
> **运维：在日志平台里检索、统计、做 Dashboard 和告警。**

再压缩成一句话：

> **Trajectory/Observability 不要求运维进 Harness 看，最好统一进入企业现有日志平台。**
