# Gelato: A Broad-to-Local Agent for Jurisdiction-Aware Longitudinal Oncology Decision Support

<a href="./docs/paper.md"><img alt="AAAI-27 主技术轨道录用论文与回顾性评估" src="https://img.shields.io/badge/AAAI--27-Main%20Technical%20Track-1f4e9c?style=flat" height="25" /></a>
<a href="./docs/README.md"><img alt="项目文档" src="https://img.shields.io/badge/Docs-Documentation-0b7285?style=flat" height="25" /></a>
<a href="./CITATION.cff"><img alt="当前版本 v0.1.0-research-preview.1" src="https://img.shields.io/badge/Release-v0.1.0--research--preview.1-6741d9?style=flat" height="25" /></a>
<a href="./LICENSE"><img alt="MIT 开源许可" src="https://img.shields.io/badge/License-MIT-39785D?style=flat" height="25" /></a>

[English](README.md) | **简体中文**

**Siyu Tao, Yuanxian Li, Ruoyin Zhang, Peng Chen, Jie Zheng** · 上海科技大学（ShanghaiTech University）  
论文已被第 41 届 AAAI 人工智能会议（**AAAI-27**）主技术轨道录用（2027 年 2 月，加拿大蒙特利尔）。[论文与回顾性评估](docs/paper.md)

> [!CAUTION]
> **仅供研究与临床人员审核，不用于诊断、治疗或自动下医嘱。** Gelato 不是诊断或治疗系统，
> 不会下达医嘱，也不代表已满足生产、隐私合规、医疗器械或真实医院部署要求。
>
> **Research software only.** Gelato is not a diagnostic or treatment system,
> does not place orders, and has not been validated for clinical deployment.
> Every terminal package is for clinician review only.

**Gelato** 是一个面向纵向肿瘤决策支持研究的先广域探索、后本地适配（broad-to-local）TypeScript 智能体框架。在每个临床决策点，Gelato 依据新到达的临床事件增量更新患者纵向状态，综合多个司法辖区的多视角证据生成候选方案，再结合患者个体安全约束与目标地区指南进行审查与修订，最终输出供临床人员审核的可追溯审核包。

**主要贡献**

- **先广域探索、后本地适配（Broad-to-Local）**：先基于跨司法辖区证据充分探索用药与检查候选方案，再结合患者个体风险与目标地区指南做本地过滤与修订，避免过早遗漏临床可行选项。
- **事件驱动的增量患者状态追踪**：随新事件到达更新受证据绑定且不可变锁定的纵向状态快照，严格限定仅使用决策点及之前可获得的临床信息。
- **多视角受控证据检索**：融合原始文档、Wiki 主题层级、知识图谱与受控文献检索，并强制区分 model-facing、audit-only 与 report-only 可见性边界。
- **Fail-Closed 与可追溯审核输出**：规划阶段仅产出候选项，经确定性安全审查、地区指南可行性检查及摘要核验后，构建可供临床人员审核的终端包。

## 📊 框架概览

![Gelato 框架展示多视角证据检索、增量患者状态追踪、候选行动探索，以及依据安全性和目标地区指南修订候选方案的循环](./figs/overview.png)

**图 1. Gelato 框架总览。** 给定患者截至决策点 *t* 的纵向时间线，Gelato 将广域临床探索与本地适配解耦：**（a）** 多视角证据库（整合药品说明书、临床指南与文献，通过 Wiki 主题文档、知识图谱与受控在线检索）返回受控证据报告；**（b）** 状态建模智能体根据新观察到的临床事件增量更新患者纵向状态表示 𝓡<sub>i,t</sub>；**（c）** 规划智能体与子智能体结合跨辖区证据生成候选行动集合 𝓐<sub>i,t</sub>；**（d）** 独立审查智能体从患者个体安全与目标司法辖区适用性两方面评估候选项，并将反馈回流修订，最终经核验输出。

| 图示模块 | 在 Gelato 中的职责 | 对应仓库包 |
| --- | --- | --- |
| **（a）多视角证据库** | 受控多视角检索与来源溯源 | `@gelato/pi-knowledge-warehouse`、`@gelato/pi-evidence` |
| **（b）患者状态追踪** | 证据绑定的不可变纵向状态快照 | `@gelato/pi-evidence`、`@gelato/pi-semantic`、`@gelato/pi-patient-state` |
| **（c）候选行动探索** | 仅生成候选项的干预规划 | `@gelato/pi-intervention-planner` |
| **（d）安全与辖区审议** | 确定性安全审查与地区指南代理，驱动候选修订 | `@gelato/pi-clinical-safety-review` → `@gelato/pi-intervention-planner` |
| **审核输出** | 血缘/摘要核验与临床人员审核包构建 | `@gelato/pi-final-verifier`、`@gelato/agent-core` |

缺少可信引用、证据绑定、策略版本或 host capability 时，各阶段均会 fail closed。详见 [架构](docs/architecture.md) 与 [安全边界](docs/safety.md)。

## 🚀 快速开始

当前版本：`v0.1.0-research-preview.1`（源码优先，暂不向 npm 发布）。  
环境要求：**Node.js `>=22.19.0`** 与 **npm**。

### 运行合成演示

```bash
git clone https://github.com/davidwushi1145/Gelato.git
cd Gelato
npm ci
npm run build
npm run demo:synthetic
```

依赖安装完成后，合成演示在禁网环境下离线运行，仅包含两个完全虚构的病例，不需要 API Key、数据库、外部模型或真实临床数据。

### 验证公开版本

运行完整的公开发布门禁（全工作区构建、单元/契约/端到端测试、兼容性校验、合成演示及发布包审计）：

```bash
npm run verify:public
```

## 🔬 回顾性评估

### 论文报告结果（AAAI-27，回顾性评测）

> [!NOTE]
> 下表汇总 AAAI-27 论文在受控访问的回顾性肿瘤 EHR 队列上的离线评测结果。ECQ 与 BCQ 为三位盲评 LLM 裁判给出的 0–100 质量指标（越高越好）；Gelato 在三个主队列上的 TVR 均为 100.00%。

| 队列（辖区） | Gelato ECQ / BCQ | 最强 LLM 基线 ECQ / BCQ | 结论 |
| --- | ---: | ---: | --- |
| `MIMIC-IV-CANCER`（美国） | **39.10 / 56.19** | 19.32 / 41.68（`Protocolos-Clinicos-BR`） | 显著优于最强基线（Holm 校正配对自助法，p < 0.01） |
| `PIC-CANCER`（中国，儿科） | **21.55 / 46.02** | 20.67 / 44.39（`Protocolos-Clinicos-BR`） | 数值最高；与最强基线差异不显著 |
| `BRATECA`（巴西，10 中心） | **48.19** / 64.44 | 47.29 / **68.76**（`DeepSeek-R1`） | ECQ 最高、BCQ 第二；差异不显著（用药代理队列） |
| `eICU-CANCER`（美国，跨队列鲁棒性） | **41.40 / 58.56** | 16.45 / 37.66（`Protocolos-Clinicos-BR`） | ECQ 95% CI [38.55, 44.24] |

**核心发现**

- **消融与同跑配对审议**：移除增量状态追踪、外部证据库或安全与辖区审议均会导致三个主队列的 ECQ/BCQ 下降；在 200 例/350 任务的同跑配对分析中，审议与修订带来 `+3.646` ECQ 提升（95% CI `[3.088, 4.212]`）。
- **对比 Agentic 与纵向基线**：在三个主队列上，Gelato 较 `CliCARE` 平均提升 `+13.81` ECQ / `+9.13` BCQ，同时全面领先 `Codex`。
- **肿瘤科医生一致性**：在 10.02% 盲评分层样本（223 条有效推荐）上，LLM 裁判均分与三位肿瘤科医生聚合评分呈强排序相关（Spearman ρ = 0.78，95% CI `[0.70, 0.84]`）。
- **结构化证据可追溯性**：200/200 份审计报告均包含证据回执，99.16% 的最终行动保留至少一条知识引用。

完整指标定义、消融表、Broad-to-Local vs. Early-Local 配对实验与审计细节见 [AAAI-27 论文与回顾性评估](docs/paper.md)。

### 本仓库可验证内容

`npm run demo:synthetic` 在禁网状态下运行两例合成病例，验证确定性加载、字段可见性边界与强制安全声明；`npm run verify:public` 执行完整构建、契约测试与公开发布审计。

## 📦 工作区

| 包名 | 职责 |
| --- | --- |
| `@gelato/schemas` | 共享封闭 Schema、规范化与工具注册表 |
| `@gelato/pi-evidence` | 受控病例与知识证据封装 |
| `@gelato/pi-semantic` | 外部语义 sidecar 轻量适配器 |
| `@gelato/pi-patient-state` | 证据绑定的患者状态快照与锁定 |
| `@gelato/pi-knowledge-warehouse` | 知识源治理与受控检索 |
| `@gelato/pi-intervention-planner` | 仅生成候选项的干预规划 |
| `@gelato/pi-clinical-safety-review` | 临床安全审查与地区指南可行性代理 |
| `@gelato/pi-final-verifier` | 最终血缘核验与审核包构建 |
| `@gelato/agent-core` | 宿主编排与持久化 PostgreSQL 运行时 |

内置的 `@earendil-works/pi-ai` 与 `@earendil-works/pi-agent-core` 保留上游包名与 MIT 归属，并在后者中提供 `./gelato` 与 `./gelato/testing` 子路径。

## 📚 文档

英文文档是对外规范的权威版本：

- [文档入口](docs/README.md)
- [AAAI-27 论文与回顾性评估](docs/paper.md)
- [快速开始](docs/getting-started.md)
- [架构](docs/architecture.md)
- [包与公开 API](docs/packages.md)
- [安全边界](docs/safety.md)
- [数据治理与隐私](docs/data-governance.md)
- [研究方法](docs/research-methodology.md)
- [ONCOLOOP 到 Gelato 迁移](docs/migration.md)
- [WeKnora 集成](docs/integrations/weknora.md)

## 📑 引用

如果本研究或代码对你有帮助，请引用我们的 AAAI-27 论文并注明所用软件版本（亦可直接通过 GitHub 的 *Cite this repository* 读取 [CITATION.cff](CITATION.cff)）：

```bibtex
@inproceedings{tao2027gelato,
  author    = {Tao, Siyu and Li, Yuanxian and Zhang, Ruoyin and Chen, Peng and Zheng, Jie},
  title     = {{Gelato}: A Broad-to-Local Agent for Jurisdiction-Aware Longitudinal Oncology Decision Support},
  booktitle = {Proceedings of the Forty-First AAAI Conference on Artificial Intelligence},
  year      = {2027},
  note      = {Accepted to the AAAI-27 Main Technical Track, forthcoming}
}
```

## 🔒 安全、支持与许可

- 安全漏洞请通过 GitHub 私有漏洞报告渠道反馈，详见 [安全报告](SECURITY.md)
- 工程问题与讨论请使用 [GitHub Issues](https://github.com/davidwushi1145/Gelato/issues)（不提供临床建议），另见 [支持说明](SUPPORT.md)、[贡献指南](CONTRIBUTING.md) 与 [行为准则](CODE_OF_CONDUCT.md)
- Gelato 自有代码采用 [MIT License](LICENSE)；上游 fork 与第三方归属见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
