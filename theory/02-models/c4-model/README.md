# C4 模型 - 软件架构可视化

C4 模型提供了一种简单且有效的方式来可视化软件架构，通过四个不同的抽象层次来描述系统。

## 四个层次

### 1. 上下文图（Context Diagram）
**目标受众**: 技术和非技术人员  
**抽象级别**: 最高  

显示软件系统与其用户、其他系统的关系。

```mermaid
graph TB
    User[用户] --> System[目标系统]
    System --> DB[(数据库)]
    System --> Email[邮件系统]
    System --> Payment[支付系统]
```

**关键要素**:
- 目标软件系统（中心）
- 用户（个人、角色、部门等）
- 外部系统（其他软件系统）

### 2. 容器图（Container Diagram）
**目标受众**: 技术人员（架构师、开发者、运维）  
**抽象级别**: 高  

展示软件系统的高层技术构建块。

```mermaid
graph TB
    User[用户] --> WebApp[Web应用<br/>React]
    User --> Mobile[移动应用<br/>React Native]
    
    WebApp --> API[API应用<br/>Node.js]
    Mobile --> API
    
    API --> DB[(数据库<br/>PostgreSQL)]
    API --> Cache[(缓存<br/>Redis)]
```

**关键要素**:
- 容器（应用程序、数据存储、微服务等）
- 技术选择
- 容器间的关系

### 3. 组件图（Component Diagram）
**目标受众**: 架构师、开发者  
**抽象级别**: 中等  

分解个别容器，显示其内部组件。

```mermaid
graph TB
    Controller[控制器] --> Service[业务服务]
    Service --> Repository[数据访问层]
    Service --> EmailService[邮件服务]
    Repository --> DB[(数据库)]
```

**关键要素**:
- 组件（模块、服务类等）
- 职责和接口
- 组件间的依赖关系

### 4. 代码图（Code Diagram）
**目标受众**: 开发者  
**抽象级别**: 最低  

显示组件的内部实现细节（通常是UML类图）。

```mermaid
classDiagram
    class UserController {
        +getUser(id)
        +createUser(data)
        +updateUser(id, data)
        +deleteUser(id)
    }
    
    class UserService {
        +findById(id)
        +create(userData)
        +update(id, userData)
        +delete(id)
    }
    
    class UserRepository {
        +findById(id)
        +save(user)
        +delete(id)
    }
    
    UserController --> UserService
    UserService --> UserRepository
```

## 使用指南

### 何时使用哪个图？

| 场景 | 推荐图表 |
|------|----------|
| 项目启动会议 | 上下文图 |
| 架构概览 | 容器图 |
| 开发计划 | 组件图 |
| 代码审查 | 代码图 |

### 绘制最佳实践

#### 1. 渐进式细化
- 从上下文图开始
- 逐步细化到需要的详细程度
- 不要跳跃层次

#### 2. 受众导向
- 考虑图表的使用者
- 调整术语和详细程度
- 提供必要的图例

#### 3. 保持简洁
- 每个图表关注一个方面
- 避免过度复杂
- 使用清晰的命名

#### 4. 持续更新
- 架构变化时更新图表
- 定期审查和验证
- 版本控制图表定义

## 与其他模型的比较

| 特性 | C4 模型 | UML | ArchiMate |
|------|---------|-----|-----------|
| 学习曲线 | 简单 | 复杂 | 中等 |
| 工具支持 | 良好 | 优秀 | 良好 |
| 标准化 | 半正式 | 正式 | 正式 |
| 灵活性 | 高 | 中等 | 低 |

## 工具推荐

### 在线工具
- [Structurizr](https://structurizr.com/) - C4模型专用
- [Draw.io](https://draw.io/) - 通用图表工具
- [Lucidchart](https://lucidchart.com/) - 协作图表工具

### 代码化工具
- [PlantUML](https://plantuml.com/) - 文本到图表
- [Mermaid](https://mermaid-js.github.io/) - Markdown集成
- [Structurizr DSL](https://github.com/structurizr/dsl) - 架构即代码

## 实践案例

参考 [实践示例](./examples/) 目录中的具体案例：
- [电商系统](./examples/ecommerce.md)
- [微服务架构](./examples/microservices.md)
- [移动应用后端](./examples/mobile-backend.md)

## 下一步学习

1. **实践绘制**: 使用 [Mermaid 模板](../../../modeling-workflow/mermaid/c4-templates.md)
2. **深入理解**: 学习 [Kruchten 4+1 视图模型](../kruchten-4+1/README.md)
3. **工具掌握**: 探索 [Structurizr DSL](../../../modeling-workflow/structurizr/README.md)

---

💡 **提示**: C4模型的核心是"抽象层次"，每个层次都有其特定的受众和用途。