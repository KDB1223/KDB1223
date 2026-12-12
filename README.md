# 朱玉玺

湖北工程学院新技术学院，数据科学与大数据技术专业。

在找 **Python / Agent 评测** 方向的实习，每周可实习 5 天，可连续实习 3 个月以上。主要做本地优先的 Coding Agent、评测集和可观测工具。

📧 [Kevin17zyx@outlook.com](mailto:Kevin17zyx@outlook.com)

## 技术栈

Python · SQL · 数据处理 · 了解 FastAPI

## 项目

五个项目按一条线排：运行时 → 编码代理 → 代理评测 → 领域评测 → 审核工作流。

### [python-pi](https://github.com/KDB1223/python-pi)

轻量级 Python Agent 运行时。把消息、模型提供方、工具调用和会话记录拆开，方便看清一个 Agent 循环怎么转起来。

- 架构：消息类型、`EchoProvider` / `OpenAIProvider`、工具注册表、Agent 循环、JSON 会话。
- 区别：只读文件工具，会话存成一个 JSON。它是最小运行时，不是编码代理。

### [dm-code-agent](https://github.com/KDB1223/dm-code-agent)

本地优先、可审计的 Python 编码代理。用 ReAct 循环修改工作区，每一步写入可回放的会话日志。

- 架构：ReAct 循环，文件读写与编辑、搜索、shell，追加式 JSONL 日志，以及日志查看和回放命令。
- 区别：能改代码、能跑命令，并留下审计记录。它是被评测的代理。

### [agent-eval-obs](https://github.com/KDB1223/agent-eval-obs)

Agent 评测与可观测：轨迹回放、分级任务套件、回归跟踪。

- 架构：题目套件 → 运行器 → 评分器 → 运行目录，再做回放、统计和多次运行对比。
- 区别：不负责写代码，负责给代理的执行过程打分。

### [fin-qa-eval](https://github.com/KDB1223/fin-qa-eval)

金融财报问答信息抽取与离线评测集，关注数值准确、证据一致、拒答合理。

- 架构：样本与口径说明、单位换算、样本质检、三维打分、错误归因。
- 区别：不跑代理循环，只对金融问答的预测结果离线打分。

### [marketing-content-workflow](https://github.com/KDB1223/marketing-content-workflow)

营销内容生成与审核 Workflow：Brief → 生成 → 风险检查 → 人工确认，并用离线量表打分。

- 架构：提取、生成、规则审核、人工确认，产物按次存档，可对照版本。
- 区别：五个项目里只有它是多阶段工作流，并且有明确的人工确认。离线分数不是投放转化率。
