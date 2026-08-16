# 磐石 Panshi · 面向半导体研发的本地私有 AI Agent

> **GOAI 世界人工智能开源大赛 · 无界应用 Boundless Agents · 赛道二（工业制造 · 半导体研发细分场景）参赛作品**

磐石（Panshi）是一个**完全运行在本地 AMD GPU 上的私有 AI Agent 系统**，面向半导体 / 硬件研发场景：本地知识库问答、多步任务规划与工具调用、Verilog / Testbench 本地生成、芯片手册解析，以及高危操作的人工审批与审计日志。整套链路（推理、向量检索、工具执行）**不调用任何外部云端 API**，数据不出本机。

---

## 为什么做

半导体研发工程师在日常工作中面临大量"重复但不简单"的任务：

| 真实痛点 | 磐石的做法 |
|---------|-----------|
| 芯片手册 / 参考文档动辄上千页，查找引脚、参数、时序繁琐 | 本地 RAG 知识库，PDF 表格 / 引脚自动抽取并向量化检索 |
| 写 Verilog 模块、Testbench 起手慢、易出错 | `generate_verilog` / `generate_testbench` 工具按需求本地生成可运行草稿 |
| 多步任务（查手册 → 写代码 → 跑验证 → 改）需要反复切换工具 | 手写 Planner→Executor→Reflector 闭环自动编排 |
| 研发资料涉密，不能上公有云大模型 | **全链路本地推理**，敏感数据不出机 |

---

## 核心能力

- **本地私有推理**：Qwen2.5（14B / 7B FP16）通过 vLLM + ROCm 跑在 AMD Radeon（实测 W7900），推理全程无外部 API 调用。
- **手写 Agent 闭环**：Planner 分解任务 → Executor 逐步执行 → Reflector 评估结果 → 必要时重试，非外部框架编排。
- **14 个内置工具**：覆盖文件 / Shell / 代码 / 系统 / 硬件五类，注册中心自动注册。
- **本地 RAG 知识库**：FAISS（IndexFlatL2）+ all-MiniLM-L6-v2，支持 PDF / DOCX / MD / TXT，PDF 表格与引脚表可抽取建库。
- **人工审批（HITL）+ 审计**：删除 / 写文件 / 执行命令 / 执行代码等高危操作默认需显式批准；所有动作写入 JSON-Lines 审计日志（聊天内容仅记长度摘要）。
- **硬件研发特化层**：硬件领域 system prompt + 硬件生成工具 + 硬件知识库标签，让 Agent 以研发视角作答并引用手册来源。
- **双界面**：Streamlit Web UI + CLI。

---

## 一个完整的任务闭环

以"为某 SPI 控制器生成 Verilog 模块并写入文件"为例：

1. **用户提交任务**：自然语言描述需求（"生成一个 8 位 SPI 主设备控制器"）。
2. **Planner 规划**：拆解为「查硬件知识库 → 生成 Verilog → 写入 `generated/` → 自检语法」等子步骤。
3. **知识增强**：Reflector / Executor 先检索本地芯片手册 RAG，提取相关寄存器 / 时序约束作为上下文。
4. **工具执行**：`generate_verilog` 产出代码草稿，`write_file` 落盘到 `generated/`。
5. **人工审批**：落盘与任何写操作前弹出 HITL 确认，用户批准后才执行。
6. **Reflector 评估**：检查产出是否满足需求、是否引用了正确手册来源；不满足则回到 Planner 重规划。
7. **审计归档**：本次任务的所有步骤、批准记录、结果写入 `logs/audit.log`。

> 闭环中每一步都在本地完成，无任何数据离开本机。

---

## 架构（分层）

1. **用户层** — Streamlit Web UI / CLI 入口
2. **Agent 层** — Planner（任务分解）→ Executor（步骤执行）→ Reflector（结果评估）
3. **安全层** — 人工审批网关 + 审计日志
4. **工具层** — 14 个注册工具（文件 / Shell / 代码 / 系统 / 硬件）
5. **记忆层** — 短期对话缓冲 + FAISS 长期向量库 + 文档解析（含 PDF 表格抽取）
6. **推理层** — vLLM（ROCm 后端）+ Qwen2.5
7. **硬件层** — AMD Radeon GPU（实测 Radeon Pro W7900）

架构图见 `docs/architecture.png`，规格说明见 `docs/project_spec.pdf`。

---

## 技术栈

| 模块 | 实现 |
|------|------|
| 推理 | Qwen2.5（14B-Instruct FP16 默认；7B 亦测）via vLLM + ROCm |
| RAG | FAISS (IndexFlatL2) + all-MiniLM-L6-v2；PDF/DOCX/MD/TXT |
| 工具 | 14 个内置工具，注册中心自动注册 |
| 规划 | Planner 分解 → Executor 执行 → Reflector 评估 → 重试 |
| 安全 | 高危操作 HITL 审批 + JSON-Lines 审计日志 |
| 界面 | Streamlit Web UI + CLI |
| 硬件 | AMD Radeon Pro W7900（Radeon Cloud，单卡 48GB） |

实测吞吐（Radeon Pro W7900，ROCm 7.14，vLLM）：Qwen2.5-14B FP16 ≈ 27.5 tok/s；7B FP16 ≈ 46 tok/s。

---

## 快速开始

> 需 Linux + AMD GPU（ROCm 环境）。Windows 桌面无法跑 ROCm 推理。

```bash
git clone https://github.com/RainmeoX/Panshi-Agent.git
cd Panshi-Agent

# 1) 安装 ROCm 版深度学习栈（仅用 AMD 源，切勿 pip 装 CUDA 版）
bash install_rocm.sh

# 2) 下载模型（HuggingFace / hf-mirror / ModelScope 自动回退）
python scripts/download_model.py --model qwen2.5-14b

# 3) 可选：初始化本地知识库
mkdir -p data/documents
# cp your.pdf your.docx your.md data/documents/
python scripts/init_rag.py

# 4) 启动（先加载 ROCm 环境）
source setenv-rocm.sh
python app.py --mode web --port 7860   # Web UI
# 或 python app.py --mode cli          # 命令行
```

硬件研发知识库：`python scripts/init_hardware_rag.py`（放入 datasheet / 参考手册 / errata 后运行）。

---

## 诚实的边界与合规说明（赛道合规要求）

为贴合赛道"数据授权、隐私保护、风险提示、行业边界"要求，明确以下边界：

- **Verilog / Testbench 为 LLM 轻量生成**，已通过 `simulate_verilog` 工具接入本地 **iverilog / vvp** 做编译—仿真闭环验证（需本机安装 iverilog）；生成代码是工程师的起草辅助，最终仍需工程师 review 与仿真确认，**不替代人工验证**。
- **硬件能力是"通用本地 Agent + 硬件场景特化层"**，并非从零自研的 EDA 引擎；不在强监管医疗 / 金融决策等场景使用。
- **全部推理在本地完成**，RAG 知识库内容由使用者自行提供并确保授权合规；系统不主动联网抓取。
- 模型选型 14B 有本地吞吐 / 延迟 benchmark（`docs/benchmark_qwen2.5-14b.md`）支撑，后续将补充 7B / 14B / 32B 系统对比。

---

## 可验证材料

- **Demo 视频**：https://t.bilibili.com/1233490160518168609 （本地推理 + HITL 审批 + 审计 + 硬件任务生成）
- **架构图 / 规格书**：`docs/architecture.png`、`docs/project_spec.pdf`
- **功能测试报告**：`docs/TEST_REPORT.md`（含 Agent 闭环、RAG、工具调用、HITL、Web UI）

---

## 迭代计划

1. 扩展 `simulate_verilog` 对复杂 DUT 的覆盖，并补充 7B / 14B 模型能力小基准，进一步夯实"生成—验证"闭环。
2. 补充 7B / 14B / 32B 横向 benchmark 作为模型选型硬依据。
3. 沉淀半导体研发任务模板，形成可复用的开源 Agent 组件。
4. 探索多模态（手册图表 / 版图截图理解）增强硬件 RAG。

---

## 作者

RainmeoX（个人开发）。许可证：MIT。
