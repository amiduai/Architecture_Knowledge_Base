# UML - 统一建模语言

UML (Unified Modeling Language) 是一种标准化的建模语言，用于软件系统的可视化、规约、构造和文档化。

## UML 图表分类

### 结构图（Structure Diagrams）

#### 1. 类图（Class Diagram）
显示系统中的类、属性、方法以及它们之间的关系。

```mermaid
classDiagram
    class User {
        -id: String
        -name: String
        -email: String
        +login()
        +logout()
        +updateProfile()
    }
    
    class Order {
        -orderId: String
        -date: Date
        -status: OrderStatus
        +calculateTotal()
        +addItem()
        +removeItem()
    }
    
    class Product {
        -productId: String
        -name: String
        -price: Number
        +getPrice()
        +updatePrice()
    }
    
    class OrderItem {
        -quantity: Integer
        -unitPrice: Number
        +getSubtotal()
    }
    
    User ||--o{ Order : places
    Order ||--o{ OrderItem : contains
    Product ||--o{ OrderItem : references
```

**关键要素**:
- 类名、属性、方法
- 可见性（+public, -private, #protected）
- 关系（继承、组合、聚合、关联）

#### 2. 组件图（Component Diagram）
展示系统的物理组件和它们之间的依赖关系。

```mermaid
graph TB
    Web[Web 组件] --> API[API 组件]
    Mobile[移动端组件] --> API
    API --> DB[数据库组件]
    API --> Cache[缓存组件]
    API --> Email[邮件组件]
```

#### 3. 部署图（Deployment Diagram）
显示系统硬件配置和软件组件的分布。

```mermaid
graph TB
    subgraph "Web 服务器"
        WebApp[Web 应用]
    end
    
    subgraph "应用服务器"
        APIServer[API 服务]
        BackgroundJobs[后台任务]
    end
    
    subgraph "数据库服务器"
        Database[(数据库)]
        Redis[(Redis)]
    end
    
    WebApp --> APIServer
    APIServer --> Database
    APIServer --> Redis
    BackgroundJobs --> Database
```

### 行为图（Behavior Diagrams）

#### 4. 用例图（Use Case Diagram）
描述系统功能和用户交互。

```mermaid
graph LR
    User[用户] --> UC1(登录)
    User --> UC2(浏览商品)
    User --> UC3(下单)
    User --> UC4(支付)
    
    Admin[管理员] --> UC5(管理商品)
    Admin --> UC6(查看订单)
    
    UC3 --> UC1 : extends
    UC4 --> UC3 : includes
```

#### 5. 时序图（Sequence Diagram）
展示对象间的交互序列。

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Database
    
    User->>Frontend: 点击登录
    Frontend->>API: POST /login
    API->>Database: 验证用户
    Database-->>API: 用户信息
    API-->>Frontend: JWT Token
    Frontend-->>User: 登录成功
```

#### 6. 活动图（Activity Diagram）
描述业务流程或算法的工作流。

```mermaid
flowchart TD
    Start([开始]) --> Input[输入用户名密码]
    Input --> Validate{验证信息}
    Validate -->|有效| CheckDB[检查数据库]
    Validate -->|无效| Error[显示错误]
    CheckDB --> UserExists{用户存在?}
    UserExists -->|是| Login[登录成功]
    UserExists -->|否| Error
    Error --> Input
    Login --> End([结束])
```

#### 7. 状态图（State Diagram）
显示对象的状态变化。

```mermaid
stateDiagram-v2
    [*] --> Pending : 创建订单
    Pending --> Confirmed : 确认
    Pending --> Cancelled : 取消
    Confirmed --> Shipped : 发货
    Confirmed --> Cancelled : 取消
    Shipped --> Delivered : 送达
    Shipped --> Returned : 退货
    Delivered --> [*]
    Cancelled --> [*]
    Returned --> [*]
```

## UML 关系类型

### 1. 依赖（Dependency）
一个类使用另一个类。
```
ClassA -.-> ClassB : uses
```

### 2. 关联（Association）
类之间的结构化关系。
```
ClassA --> ClassB : knows
```

### 3. 聚合（Aggregation）
"有一个"关系，部分可以独立存在。
```
ClassA o--> ClassB : has
```

### 4. 组合（Composition）
"包含"关系，部分不能独立存在。
```
ClassA *--> ClassB : contains
```

### 5. 继承（Inheritance）
"是一个"关系。
```
ClassB --|> ClassA : extends
```

### 6. 实现（Realization）
类实现接口。
```
ClassA ..|> Interface : implements
```

## UML 使用场景

| 阶段 | 推荐图表 | 目的 |
|------|----------|------|
| 需求分析 | 用例图 | 理解功能需求 |
| 设计阶段 | 类图、时序图 | 设计系统结构 |
| 实现阶段 | 活动图、状态图 | 指导编码 |
| 部署阶段 | 部署图、组件图 | 规划部署 |

## 最佳实践

### 1. 选择合适的图表
- 不要为了画图而画图
- 根据目标受众选择
- 关注最重要的信息

### 2. 保持简洁
- 避免过度复杂的图表
- 使用包和分层来组织
- 省略不重要的细节

### 3. 命名规范
- 使用清晰的名称
- 遵循项目命名约定
- 避免技术术语（面向业务用户时）

### 4. 版本控制
- 将图表纳入版本控制
- 定期更新和审查
- 记录重要的设计决策

## 工具推荐

### 专业UML工具
- **Enterprise Architect** - 功能最全面
- **Visual Paradigm** - 易用性好
- **StarUML** - 开源选择
- **PlantUML** - 文本驱动

### 通用绘图工具
- **Draw.io** - 免费在线工具
- **Lucidchart** - 协作友好
- **Visio** - Microsoft 生态

### 集成开发环境
- **IntelliJ IDEA** - UML 插件
- **Eclipse** - Papyrus 插件
- **Visual Studio** - 类图生成

## 与敏捷开发的结合

### 轻量级UML
- 只画必要的图
- 快速迭代更新
- 重视代码胜过文档

### 持续建模
- 在需要时画图
- 及时更新变化
- 删除过时图表

## 学习路径

1. **基础语法** → 学习各种图表的符号和规则
2. **场景应用** → 理解何时使用哪种图表
3. **工具掌握** → 熟练使用建模工具
4. **实践项目** → 在真实项目中应用
5. **高级技巧** → 学习设计模式和架构模式

## 扩展阅读

- [《UML Distilled》](https://martinfowler.com/books/uml.html) - Martin Fowler
- [《Learning UML 2.0》](https://www.oreilly.com/library/view/learning-uml-20/0596009828/) - Kim Hamilton
- [《UML 2.0 in Action》](https://www.manning.com/books/uml-2-0-in-action) - Patrick Laplante

---

📍 **下一步**: 学习 [PlantUML 实践](../../../modeling-workflow/plantuml/README.md) 来快速创建UML图表