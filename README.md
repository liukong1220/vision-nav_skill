<div align="center">

# ROBOT VISION & NAVIGATION AGENT SKILL

**面向 Codex 的通用机器人视觉与导航系统研发 Agent Skill**

<p>
  <img alt="Codex Skill" src="https://img.shields.io/badge/Codex-Skill-412991.svg?style=for-the-badge&logo=openai&logoColor=white">
  <img alt="Python 3.8+" src="https://img.shields.io/badge/Python-3.8%2B-3776AB.svg?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Portable" src="https://img.shields.io/badge/Deploy-Portable-455A64.svg?style=for-the-badge">
</p>

<p>
  <img alt="Vision First Class" src="https://img.shields.io/badge/Vision-First--Class-00897B.svg?style=for-the-badge">
  <img alt="Navigation First Class" src="https://img.shields.io/badge/Navigation-First--Class-1565C0.svg?style=for-the-badge">
  <img alt="Evidence First" src="https://img.shields.io/badge/Reasoning-Evidence--First-2E7D32.svg?style=for-the-badge">
</p>

<p>
  <img alt="ROS Agnostic" src="https://img.shields.io/badge/ROS-Agnostic-22314E.svg?style=for-the-badge&logo=ros&logoColor=white">
  <img alt="Framework Agnostic" src="https://img.shields.io/badge/Framework-Agnostic-6A1B9A.svg?style=for-the-badge">
  <img alt="Real Robot Validation" src="https://img.shields.io/badge/Validation-Real--Robot-B00020.svg?style=for-the-badge">
</p>

<p>
  <img alt="GitHub stars" src="https://img.shields.io/github/stars/liukong1220/vision-nav_skill?style=for-the-badge">
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/liukong1220/vision-nav_skill?style=for-the-badge">
  <img alt="Repository size" src="https://img.shields.io/github/repo-size/liukong1220/vision-nav_skill?style=for-the-badge">
</p>

</div>

---

<div align="center">

视觉与导航是两个同等级的一等研发域。<br>
从证据出发，贯通感知、估计、定位、规划、优化、控制与实车验证。

</div>

---

# 项目简介

`develop-robot-vision-navigation` 是一个可移植的 Codex Skill，用于分析、设计、实现、
优化和验证通用机器人视觉与导航系统。

它不会根据仓库名称、目录结构或中间件预设系统架构，也不会默认视觉是导航的附属模块，
或导航只是视觉结果的下游消费者。视觉、导航以及二者之间的系统集成分别拥有独立的研发
模型、证据要求和验证路径。

本 Skill 适用于 RoboMaster，也适用于其他需要视觉识别、目标跟踪、自主导航、SLAM、
轨迹优化、MPC、并发推理、状态估计或跨域闭环控制的机器人项目。

`ATS_2026_snetry_test`、`vision` 和 `sp_vision25` 可作为真实工程样本进行分析，但不会被
写入 Skill 的默认仓库假设。迁移到陌生 ROS、非 ROS、单仓库或多仓库工程时，Skill 会先
发现实际运行入口和接口，再建立结论。

---

# 目录

- [核心设计](#核心设计)
- [能力矩阵](#能力矩阵)
- [技术标签](#技术标签)
- [工作架构](#工作架构)
- [仓库结构](#仓库结构)
- [部署要求](#部署要求)
- [本地主机部署](#本地主机部署)
- [快速部署](#快速部署)
- [更新与卸载](#更新与卸载)
- [使用方法](#使用方法)
- [内置工具](#内置工具)
- [研发工作流](#研发工作流)
- [验证](#验证)
- [适用边界](#适用边界)

---

# 核心设计

| 原则 | 具体含义 |
| :--- | :--- |
| 视觉与导航平级 | 两个领域独立建模、独立诊断、独立优化，不预设从属关系 |
| 仓库无关 | 不硬编码仓库名、路径、ROS 版本、传感器、机器人类型或计算平台 |
| 证据优先 | 区分确认事实、推断、假设和未知；重要主张尽量交叉验证 |
| 闭环分析 | 沿传感器、感知、估计、决策、规划、控制、执行和反馈追踪最短有效链路 |
| 契约驱动 | 在跨模块边界检查类型、字段、单位、坐标系、时间、有效性、QoS 和所有权 |
| 实验可证伪 | 优化前建立基线，以可复现实验、对照和消融验证实际收益 |
| 风险分级 | 按静态检查、单元测试、回放、仿真、HIL、低风险实车逐级放行 |

---

# 能力矩阵

| 一等研发域 | 覆盖能力 | 对应参考资料 |
| :--- | :--- | :--- |
| 视觉感知 | 检测、识别、关键点、姿态解算、数据关联、遮挡恢复、目标切换与跟踪 | [`vision-perception-tracking.md`](references/vision-perception-tracking.md) |
| 视觉估计 | 相机模型、标定、手眼标定、滤波、观测模型、目标与整车状态估计 | [`vision-estimation-calibration.md`](references/vision-estimation-calibration.md) |
| 实时推理 | 多相机、异步推理、有界队列、背压、丢帧策略、延迟预算与安全退出 | [`concurrency-realtime-inference.md`](references/concurrency-realtime-inference.md) |
| 导航估计 | VIO、LIO、SLAM、定位、重定位、坐标系、退化分析与地图质量 | [`slam-localization-mapping.md`](references/slam-localization-mapping.md) |
| 规划控制 | 行为规划、全局/局部规划、轨迹生成、轨迹优化、MPPI、MPC 与执行器约束 | [`planning-trajectory-control.md`](references/planning-trajectory-control.md) |
| 视觉导航融合 | 跨仓库消息契约、时间同步、坐标变换、目标跟随、命令权与降级策略 | [`vision-navigation-integration.md`](references/vision-navigation-integration.md) |
| 研究优化 | 假设、基线、指标、数据集、对照实验、消融、统计分析与创新性判断 | [`research-experimentation.md`](references/research-experimentation.md) |
| 实车验证 | 安全包线、停止条件、回滚、HIL、低能量实车与代表性工况验证 | [`validation-real-robot-safety.md`](references/validation-real-robot-safety.md) |

---

# 技术标签

<div align="center">

<p>
  <img alt="Detection" src="https://img.shields.io/badge/Vision-Detection-009688.svg?style=flat-square">
  <img alt="Tracking" src="https://img.shields.io/badge/Vision-Tracking-00796B.svg?style=flat-square">
  <img alt="Pose Estimation" src="https://img.shields.io/badge/Vision-Pose%20Estimation-00695C.svg?style=flat-square">
  <img alt="Calibration" src="https://img.shields.io/badge/Vision-Calibration-004D40.svg?style=flat-square">
</p>

<p>
  <img alt="SLAM" src="https://img.shields.io/badge/Navigation-SLAM-1976D2.svg?style=flat-square">
  <img alt="Localization" src="https://img.shields.io/badge/Navigation-Localization-1565C0.svg?style=flat-square">
  <img alt="Mapping" src="https://img.shields.io/badge/Navigation-Mapping-0D47A1.svg?style=flat-square">
  <img alt="Planning" src="https://img.shields.io/badge/Navigation-Planning-283593.svg?style=flat-square">
</p>

<p>
  <img alt="Trajectory Optimization" src="https://img.shields.io/badge/Control-Trajectory%20Optimization-E65100.svg?style=flat-square">
  <img alt="MPPI" src="https://img.shields.io/badge/Control-MPPI-F57C00.svg?style=flat-square">
  <img alt="MPC" src="https://img.shields.io/badge/Control-MPC-D32F2F.svg?style=flat-square">
  <img alt="Sensor Fusion" src="https://img.shields.io/badge/Estimation-Sensor%20Fusion-7B1FA2.svg?style=flat-square">
</p>

<p>
  <img alt="Concurrency" src="https://img.shields.io/badge/System-Concurrency-5D4037.svg?style=flat-square">
  <img alt="Realtime" src="https://img.shields.io/badge/System-Real--Time-455A64.svg?style=flat-square">
  <img alt="RoboMaster" src="https://img.shields.io/badge/Domain-RoboMaster-C62828.svg?style=flat-square">
  <img alt="Research" src="https://img.shields.io/badge/Workflow-Research-2E7D32.svg?style=flat-square">
</p>

</div>

---

# 工作架构

```mermaid
flowchart LR
    Request["用户研发任务"] --> Discover["工作区与运行入口发现"]
    Discover --> Evidence["证据分级与相关性地图"]

    Evidence --> Vision["视觉一等研发域<br/>感知 / 跟踪 / 标定 / 估计 / 推理"]
    Evidence --> Navigation["导航一等研发域<br/>SLAM / 定位 / 建图 / 规划 / 控制"]

    Vision <--> Contract["跨域接口契约<br/>帧 / 时间 / 单位 / 有效性 / QoS"]
    Navigation <--> Contract

    Vision --> Integration["闭环集成与系统优化"]
    Navigation --> Integration
    Contract --> Integration

    Integration --> Experiment["基线 / 指标 / 对照 / 消融"]
    Experiment --> Validation["静态 -> 回放 -> 仿真 -> HIL -> 实车"]
    Validation --> Report["证据化结论与可复现结果"]

    classDef neutral fill:#ECEFF1,stroke:#455A64,color:#263238;
    classDef evidence fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20;
    classDef vision fill:#E0F2F1,stroke:#00897B,color:#004D40;
    classDef navigation fill:#E3F2FD,stroke:#1565C0,color:#0D47A1;
    classDef integration fill:#F3E5F5,stroke:#7B1FA2,color:#4A148C;
    classDef validation fill:#FFF3E0,stroke:#EF6C00,color:#E65100;

    class Request,Discover,Report neutral;
    class Evidence evidence;
    class Vision vision;
    class Navigation navigation;
    class Contract,Integration integration;
    class Experiment,Validation validation;
```

Skill 只追踪与当前问题相关的最短闭环，不会为了“全面”而无差别读取整个工程。

---

# 仓库结构

```text
develop-robot-vision-navigation/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── evidence-first-analysis.md
│   ├── vision-perception-tracking.md
│   ├── vision-estimation-calibration.md
│   ├── concurrency-realtime-inference.md
│   ├── slam-localization-mapping.md
│   ├── planning-trajectory-control.md
│   ├── vision-navigation-integration.md
│   ├── research-experimentation.md
│   └── validation-real-robot-safety.md
└── scripts/
    ├── discover_robot_workspace.py
    ├── check_robot_interface_contracts.py
    ├── analyze_timing_metrics.py
    ├── compare_experiments.py
    └── test_tools.py
```

仓库根目录就是 Skill 根目录，因此可以直接克隆到 Codex 的 `skills` 目录，无需二次复制或
修改目录层级。

---

# 部署要求

| 项目 | 要求 |
| :--- | :--- |
| Codex | 支持从 `$CODEX_HOME/skills` 或 `~/.codex/skills` 发现 Skill |
| Git | 用于克隆和后续更新仓库 |
| Python | 建议 Python 3.8 或更高版本；内置脚本只使用标准库 |
| 网络 | SSH 部署需要 GitHub SSH Key；也可以使用 HTTPS |
| 操作系统 | Linux/macOS 可直接使用以下命令；Windows 建议在 WSL 中部署 |

Skill 本体不依赖 ROS、OpenCV、CUDA、PyTorch 或特定机器人框架。实际研发项目需要的依赖
由目标项目自身决定。

---

# 本地主机部署

## 先确认目录含义

`~/.codex`、`./codex` 和 `./.codex` 是三个不同的位置：

| 写法 | 实际含义 | Codex 是否默认发现 |
| :--- | :--- | :--- |
| `~/.codex` | 当前用户主目录下的隐藏目录；本机展开为 `/home/kong/.codex` | 未设置 `CODEX_HOME` 时是 |
| `./codex` | 当前工作目录下名为 `codex` 的普通目录 | 否，必须设置 `CODEX_HOME` |
| `./.codex` | 当前工作目录下名为 `.codex` 的隐藏目录 | 否，必须设置 `CODEX_HOME` |

在没有特殊目录隔离需求时，推荐安装到 `~/.codex/skills`。这样启动 Codex 时不需要额外设置
环境变量，也不会因为当前工作目录改变而找不到 Skill。

## 拉取到本机默认 Codex 目录

本机用户目录是 `/home/kong`，因此以下通用命令最终会把仓库部署到：

```text
/home/kong/.codex/skills/develop-robot-vision-navigation
```

执行：

```bash
mkdir -p "$HOME/.codex/skills"

git clone git@github.com:liukong1220/vision-nav_skill.git \
  "$HOME/.codex/skills/develop-robot-vision-navigation"
```

没有配置 GitHub SSH Key 时，改用 HTTPS：

```bash
mkdir -p "$HOME/.codex/skills"

git clone https://github.com/liukong1220/vision-nav_skill.git \
  "$HOME/.codex/skills/develop-robot-vision-navigation"
```

如果目标目录已经存在，不要再次执行 `git clone`。使用下面的更新命令：

```bash
git -C "$HOME/.codex/skills/develop-robot-vision-navigation" pull --ff-only
```

## 验证本机安装

确认核心文件、运行自测并查看当前版本：

```bash
test -f "$HOME/.codex/skills/develop-robot-vision-navigation/SKILL.md"

python3 \
  "$HOME/.codex/skills/develop-robot-vision-navigation/scripts/test_tools.py"

git -C "$HOME/.codex/skills/develop-robot-vision-navigation" \
  rev-parse --short HEAD
```

工具自测的预期输出为：

```text
portable helper script tests passed
```

安装或更新完成后，重新启动 Codex 或新建会话，使 Skill 目录重新加载。随后可以显式调用：

```text
使用 $develop-robot-vision-navigation 分析当前机器人项目的视觉链和导航链。
```

## 部署到当前目录的 `./codex`

如果确实需要把 Skill 隔离到当前工作目录下的 `./codex`，必须在启动 Codex 的同一个终端
中设置 `CODEX_HOME`：

```bash
export CODEX_HOME="$PWD/codex"

mkdir -p "$CODEX_HOME/skills"

git clone git@github.com:liukong1220/vision-nav_skill.git \
  "$CODEX_HOME/skills/develop-robot-vision-navigation"

python3 \
  "$CODEX_HOME/skills/develop-robot-vision-navigation/scripts/test_tools.py"

codex
```

这里的 `CODEX_HOME` 使用了绝对路径值，例如在 `/home/kong/robot_project` 中执行时，实际
目录是 `/home/kong/robot_project/codex`。关闭终端后该环境变量会失效；需要长期使用时，
应把对应的绝对 `CODEX_HOME` 配置写入所用 Shell 的启动配置，再启动 Codex。

如果目标是当前目录下的隐藏目录 `./.codex`，只需要改为：

```bash
export CODEX_HOME="$PWD/.codex"
```

其余克隆、验证和启动命令保持不变。

---

# 快速部署

## 方式一：SSH 部署

适合已在 GitHub 配置 SSH Key 的主机：

```bash
export CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"

git clone git@github.com:liukong1220/vision-nav_skill.git \
  "$CODEX_HOME/skills/develop-robot-vision-navigation"
```

## 方式二：HTTPS 部署

不要求配置 SSH Key：

```bash
export CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"

git clone https://github.com/liukong1220/vision-nav_skill.git \
  "$CODEX_HOME/skills/develop-robot-vision-navigation"
```

## 部署后自检

```bash
python3 \
  "${CODEX_HOME:-$HOME/.codex}/skills/develop-robot-vision-navigation/scripts/test_tools.py"
```

预期输出：

```text
portable helper script tests passed
```

也可以使用 Codex 自带的 Skill 验证器检查目录结构：

```bash
python3 \
  "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" \
  "${CODEX_HOME:-$HOME/.codex}/skills/develop-robot-vision-navigation"
```

预期输出：

```text
Skill is valid!
```

部署完成后重新启动 Codex 或新建会话，使 Skill 列表重新加载。

---

# 更新与卸载

## 更新到远端最新版本

```bash
export CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"

git -C "$CODEX_HOME/skills/develop-robot-vision-navigation" pull --ff-only
python3 "$CODEX_HOME/skills/develop-robot-vision-navigation/scripts/test_tools.py"
```

`--ff-only` 会在本地存在分叉提交时停止，避免自动覆盖本地修改。

## 卸载

确认目录内没有需要保留的本地修改后，删除：

```text
${CODEX_HOME:-$HOME/.codex}/skills/develop-robot-vision-navigation
```

为避免误删用户修改，README 不提供自动递归删除命令。

---

# 使用方法

## 显式调用

在 Codex 请求中使用 Skill 名称：

```text
使用 $develop-robot-vision-navigation 分析这个机器人项目，
分别重建视觉链和导航链，再检查目标跟随接口的字段、坐标系、时间和失效策略。
```

## 视觉任务示例

```text
使用 $develop-robot-vision-navigation 审查多相机目标跟踪流水线。
重点检查数据新鲜度、异步推理队列、目标切换、遮挡恢复和安全退出，
根据代码与测试证据实现修复并验证延迟尾部。
```

## 导航任务示例

```text
使用 $develop-robot-vision-navigation 分析 SLAM 到 MPC 的实际运行链路。
确认有效参数、坐标系、轨迹契约、动力学约束、命令仲裁和旧速度保护，
定位第一个被破坏的不变量并实现最小修复。
```

## 视觉导航融合示例

```text
使用 $develop-robot-vision-navigation 实现对视觉目标的导航跟随。
将视觉和导航作为平等系统，明确目标状态、置信度、时间戳、坐标变换、
目标丢失、重规划、控制降级和恢复条件，并按回放、仿真、HIL、实车分级验证。
```

## 算法研究示例

```text
使用 $develop-robot-vision-navigation 评估新的轨迹优化与目标预测联合方案。
先建立可证伪假设、基线、数据集、指标和消融实验，不要在缺少测量时声称性能提升。
```

---

# 内置工具

## 发现机器人工作区

```bash
python3 <skill-dir>/scripts/discover_robot_workspace.py \
  --root <workspace> \
  --format markdown
```

用于发现嵌套仓库、构建系统、ROS 包、接口、运行入口、测试和潜在生成目录。

## 收集接口契约证据

```bash
python3 <skill-dir>/scripts/check_robot_interface_contracts.py \
  --root <workspace> \
  --format markdown
```

该工具提供静态启发式证据清单，包括消息 schema、发布订阅端点、字段引用、坐标系与时钟
使用位置。扫描结果不是运行时连通性证明，仍需结合启动配置、日志、回放或运行探针验证。

## 分析实时指标

```bash
python3 <skill-dir>/scripts/analyze_timing_metrics.py timing.csv \
  --column latency_ms \
  --deadline 20 \
  --format markdown
```

用于计算样本数量、均值、分位数、无效值和截止时间违约情况。

## 比较实验结果

```bash
python3 <skill-dir>/scripts/compare_experiments.py \
  baseline.json \
  candidate.json \
  --fail-on-regression
```

用于比较基线与候选实验的数值字段，并对明确方向的指标标记改善、退化或不变。

---

# 研发工作流

```mermaid
flowchart LR
    A["分类请求与技术域"] --> B["发现实际工作区"]
    B --> C["建立证据与相关性地图"]
    C --> D["追踪最短闭环和接口契约"]
    D --> E["定义模型、指标和基线"]
    E --> F["实现最小且归属正确的变更"]
    F --> G["按风险逐级验证"]
    G --> H["报告事实、限制和复现方法"]

    classDef read fill:#E3F2FD,stroke:#1565C0,color:#0D47A1;
    classDef reason fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20;
    classDef change fill:#F3E5F5,stroke:#7B1FA2,color:#4A148C;
    classDef verify fill:#FFF3E0,stroke:#EF6C00,color:#E65100;

    class A,B read;
    class C,D,E reason;
    class F change;
    class G,H verify;
```

验证风险从低到高依次为：静态与数学检查、单元测试、录制数据回放、闭环仿真、HIL、
低能量实车和代表性工况。只有前一阶段达到明确验收条件后，才应提升物理风险。

---

# 验证

仓库提供不依赖第三方 Python 包的自测试件：

```bash
python3 scripts/test_tools.py
python3 -m py_compile scripts/*.py
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" .
git diff --check
```

当前工具测试覆盖：

| 测试对象 | 验证内容 |
| :--- | :--- |
| 工作区发现 | CMake、ROS package、接口、入口、测试以及构建目录排除 |
| 契约扫描 | schema、发布订阅端点、字段引用、坐标系和 steady clock |
| 指标分析 | 无效样本、延迟统计、分位数和 deadline miss |
| 实验比较 | 改善、退化分类与回归退出码 |

---

# 适用边界

- Skill 是研发工作流、领域参考资料和确定性辅助工具的集合，不替代目标项目的编译器、
  中间件、仿真器、数据集、模型权重或硬件驱动。
- 静态扫描只能发现候选接口和证据位置，不能单独证明运行时话题连通、时序正确或实车安全。
- 实车测试必须由现场人员定义安全区域、能量限制、急停、停止条件和回滚方案。
- 算法优化必须保留基线、输入数据、配置、软件版本、硬件环境和原始结果，避免仅凭单次
  演示判断提升。

---

<div align="center">

**从可复核的证据开始，以可复现的机器人闭环结果结束。**

</div>
