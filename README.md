# 🏗️ Architecture Knowledge Base

一个系统化学习软件架构理论与现代建模技术的知识库，涵盖从经典理论到现代实践的完整学习路径。

## 📚 知识体系

### 🎯 路线 A：架构理论体系 (`theory/`)

深入学习软件架构的理论基础和经典方法论：

#### 01. 架构基础 (`01-foundations/`)
- [软件架构定义与核心概念](theory/01-foundations/software-architecture-definition.md)
- 质量属性与架构权衡
- 架构师职责与技能要求

#### 02. 架构模型 (`02-models/`)
- **[C4 模型](theory/02-models/c4-model/README.md)** - 现代架构可视化方法
- **[UML 统一建模语言](theory/02-models/uml/README.md)** - 经典建模标准
- **[Kruchten 4+1 视图](theory/02-models/kruchten-4+1/README.md)** - 多视角架构描述
- [Rozanski & Woods 视图模型](theory/02-models/rozanski-woods/)
- [Views and Beyond 方法](theory/02-models/views-and-beyond/)

#### 03. 架构描述 (`03-description/`)
- [IEEE 42010 标准](theory/03-description/ieee-42010/) - 架构描述国际标准

#### 04. 架构评估 (`04-evaluation/`)
- [ATAM & SAAM 方法](theory/04-evaluation/atam-saam/) - 架构评估技术

#### 05. 决策记录 (`05-decision-records/`)
- [ADR 架构决策记录](theory/05-decision-records/adr/) - 决策文档化

#### 06. 企业架构 (`06-enterprise/`)
- [TOGAF 企业架构框架](theory/06-enterprise/togaf/)
- [ArchiMate 建模语言](theory/06-enterprise/archimate/)

#### 07. 领域驱动 (`07-domain/`)
- [DDD 领域驱动设计](theory/07-domain/ddd/) - 复杂业务建模

### 🛠️ 路线 B：现代建模工作流 (`modeling-workflow/`)

掌握 diagrams-as-code + AI 辅助的现代架构建模流程：

#### 建模工具
- **[Mermaid](modeling-workflow/mermaid/README.md)** - Markdown 集成的图表语法
- [PlantUML](modeling-workflow/plantuml/) - 强大的 UML 代码化工具
- [Structurizr](modeling-workflow/structurizr/) - C4 模型专用工具

#### AI 辅助建模
- **[Prompts 模板库](modeling-workflow/prompts/README.md)** - AI 辅助架构设计
- [ADR 示例](modeling-workflow/adr-examples/) - 决策记录最佳实践
- [自动化工具](modeling-workflow/tools/) - 提效工具集

## 🚀 快速开始

### 理论学习路径
```mermaid
flowchart TD
    A[架构基础定义] --> B[C4 模型学习]
    B --> C[UML 图表掌握]
    C --> D[4+1 视图理解]
    D --> E[架构评估方法]
    E --> F[企业架构框架]
    F --> G[DDD 领域建模]
```

### 实践工作流
```mermaid
flowchart TD
    A[需求分析] --> B[架构设计]
    B --> C[Mermaid 建模]
    C --> D[AI 辅助优化]
    D --> E[团队评审]
    E --> F[文档生成]
    F --> G[版本管理]
```

## 🎯 推荐学习起点

### 新手入门
1. [软件架构定义](theory/01-foundations/software-architecture-definition.md) - 建立基础认知
2. [C4 模型](theory/02-models/c4-model/README.md) - 学习现代可视化方法
3. [Mermaid 快速上手](modeling-workflow/mermaid/README.md) - 掌握实用工具

### 进阶提升
1. [Kruchten 4+1 视图](theory/02-models/kruchten-4+1/README.md) - 深入多视角建模
2. [AI 辅助设计](modeling-workflow/prompts/README.md) - 提升设计效率
3. [架构评估方法](theory/04-evaluation/atam-saam/) - 验证架构质量

### 企业实践
1. [TOGAF 框架](theory/06-enterprise/togaf/) - 企业级架构治理
2. [ADR 决策记录](theory/05-decision-records/adr/) - 规范决策过程
3. [DDD 领域建模](theory/07-domain/ddd/) - 处理复杂业务

## 📖 学习方式

### 📝 理论 + 实践结合
- 每个理论概念都配有实际案例
- 提供 Mermaid/PlantUML 代码示例
- 包含工具使用指南

### 🤖 AI 辅助学习
- 使用 AI 生成架构图表
- 利用 Prompts 快速设计
- 自动化文档生成

### 👥 协作式学习
- Git 版本控制最佳实践
- 团队评审流程设计
- 知识分享和传承

## 🗂️ 项目结构

```
architecture-knowledge/
├── README.md                          # 项目概览
├── references.md                      # 参考文献和资源
├── docs/                             # 综合文档
│   └── architecture-whitepaper.md    # 架构白皮书
├── theory/                           # 理论体系
│   ├── 01-foundations/              # 架构基础
│   ├── 02-models/                   # 建模方法
│   ├── 03-description/              # 描述标准
│   ├── 04-evaluation/               # 评估方法
│   ├── 05-decision-records/         # 决策记录
│   ├── 06-enterprise/               # 企业架构
│   └── 07-domain/                   # 领域建模
└── modeling-workflow/               # 现代工作流
    ├── mermaid/                     # Mermaid 建模
    ├── plantuml/                    # PlantUML 工具
    ├── structurizr/                 # Structurizr 平台
    ├── prompts/                     # AI 辅助 Prompts
    ├── adr-examples/                # ADR 示例
    └── tools/                       # 自动化工具
```

## ✅ 学习进度追踪

- [x] 创建知识库基础结构
- [x] 完成 C4 模型理论文档
- [x] 完成 Mermaid 工具指南
- [x] 完成 AI Prompts 模板
- [ ] 完善 UML 实践案例
- [ ] 添加 PlantUML 教程
- [ ] 创建 ADR 示例库
- [ ] 完成 DDD 建模指南
- [ ] 添加 TOGAF 企业架构内容
- [ ] 创建综合案例研究

## 🤝 贡献指南

欢迎贡献内容和改进建议：
1. Fork 本仓库
2. 创建特性分支
3. 提交您的改进
4. 发起 Pull Request

## 📄 License

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE) 文件。

---

💡 **提示**: 建议先从 [C4 模型](theory/02-models/c4-model/README.md) 和 [Mermaid 工具](modeling-workflow/mermaid/README.md) 开始学习，这是现代架构设计的实用起点。
