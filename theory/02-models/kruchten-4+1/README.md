# Kruchten 4+1 视图模型

Philippe Kruchten 提出的 4+1 视图模型是软件架构描述的经典框架，通过五个不同的视图来全面描述软件系统的架构。

## 五个视图概览

```mermaid
graph TB
    Scenarios[用例视图<br/>Scenarios]
    
    Logical[逻辑视图<br/>Logical View] --> Scenarios
    Development[开发视图<br/>Development View] --> Scenarios  
    Process[进程视图<br/>Process View] --> Scenarios
    Physical[物理视图<br/>Physical View] --> Scenarios
    
    Logical -.->|实现| Development
    Logical -.->|执行| Process
    Development -.->|部署| Physical
    Process -.->|映射| Physical
```

## 1. 逻辑视图（Logical View）

**关注点**: 系统的功能需求  
**受众**: 最终用户、分析师  
**主要图表**: 类图、对象图、状态图

### 目的
- 描述系统提供的功能
- 展示主要的抽象概念
- 表达系统的对象模型

### 示例：电商系统逻辑视图

```mermaid
classDiagram
    class Customer {
        +customerId: String
        +name: String
        +email: String
        +register()
        +login()
        +placeOrder()
    }
    
    class Order {
        +orderId: String
        +orderDate: Date
        +status: OrderStatus
        +calculateTotal()
        +addItem()
        +removeItem()
    }
    
    class Product {
        +productId: String
        +name: String
        +price: Money
        +description: String
        +checkAvailability()
    }
    
    class OrderItem {
        +quantity: Integer
        +unitPrice: Money
        +getSubtotal()
    }
    
    Customer ||--o{ Order : places
    Order ||--o{ OrderItem : contains
    OrderItem }o--|| Product : references
```

## 2. 开发视图（Development View）

**关注点**: 软件的静态组织  
**受众**: 程序员、软件管理者  
**主要图表**: 包图、组件图

### 目的
- 描述系统的模块分解
- 展示开发环境的组织
- 支持项目管理和复用

### 示例：分层架构开发视图

```mermaid
graph TB
    subgraph "Presentation Layer"
        WebUI[Web UI]
        MobileUI[Mobile UI]
        API[REST API]
    end
    
    subgraph "Business Layer"
        UserService[User Service]
        OrderService[Order Service]  
        ProductService[Product Service]
        PaymentService[Payment Service]
    end
    
    subgraph "Data Access Layer"
        UserRepository[User Repository]
        OrderRepository[Order Repository]
        ProductRepository[Product Repository]
    end
    
    subgraph "Infrastructure Layer"
        Database[(Database)]
        Cache[(Cache)]
        MessageQueue[Message Queue]
    end
    
    WebUI --> API
    MobileUI --> API
    API --> UserService
    API --> OrderService
    API --> ProductService
    
    OrderService --> PaymentService
    UserService --> UserRepository
    OrderService --> OrderRepository
    ProductService --> ProductRepository
    
    UserRepository --> Database
    OrderRepository --> Database
    ProductRepository --> Database
```

## 3. 进程视图（Process View）

**关注点**: 系统的动态方面  
**受众**: 系统工程师  
**主要图表**: 活动图、时序图

### 目的
- 描述系统的并发和同步机制
- 展示进程间通信
- 处理性能、可用性等非功能需求

### 示例：订单处理进程视图

```mermaid
sequenceDiagram
    participant Client
    participant WebServer
    participant OrderService
    participant PaymentService
    participant InventoryService
    participant NotificationService
    
    Client->>WebServer: 提交订单
    WebServer->>OrderService: 创建订单
    OrderService->>PaymentService: 处理支付
    
    par 并行处理
        PaymentService->>PaymentService: 验证支付信息
    and
        OrderService->>InventoryService: 检查库存
    end
    
    PaymentService-->>OrderService: 支付结果
    InventoryService-->>OrderService: 库存状态
    
    alt 支付成功且有库存
        OrderService->>InventoryService: 扣减库存
        OrderService->>NotificationService: 发送确认邮件
        OrderService-->>WebServer: 订单成功
    else 支付失败或无库存
        OrderService-->>WebServer: 订单失败
    end
    
    WebServer-->>Client: 返回结果
```

## 4. 物理视图（Physical View）

**关注点**: 系统的物理部署  
**受众**: 系统工程师、运维人员  
**主要图表**: 部署图、网络图

### 目的
- 描述系统在硬件上的映射
- 展示网络配置和通信
- 处理可用性、可靠性、性能和可伸缩性

### 示例：微服务部署物理视图

```mermaid
graph TB
    subgraph "CDN"
        CDN[Content Delivery Network]
    end
    
    subgraph "Load Balancer"
        LB[Nginx Load Balancer]
    end
    
    subgraph "Application Tier"
        subgraph "Kubernetes Cluster"
            WebPod1[Web App Pod 1]
            WebPod2[Web App Pod 2]
            APIPod1[API Pod 1]
            APIPod2[API Pod 2]
            WorkerPod[Worker Pod]
        end
    end
    
    subgraph "Data Tier"
        subgraph "Database Cluster"
            PrimaryDB[(Primary DB)]
            SecondaryDB[(Secondary DB)]
        end
        
        subgraph "Cache Cluster"
            Redis1[(Redis Master)]
            Redis2[(Redis Slave)]
        end
        
        MessageQueue[RabbitMQ Cluster]
    end
    
    CDN --> LB
    LB --> WebPod1
    LB --> WebPod2
    WebPod1 --> APIPod1
    WebPod2 --> APIPod2
    APIPod1 --> PrimaryDB
    APIPod2 --> PrimaryDB
    APIPod1 --> Redis1
    APIPod2 --> Redis1
    APIPod1 --> MessageQueue
    APIPod2 --> MessageQueue
    WorkerPod --> MessageQueue
    WorkerPod --> PrimaryDB
    PrimaryDB --> SecondaryDB
    Redis1 --> Redis2
```

## 5. 用例视图（Scenarios）

**关注点**: 系统的主要用例  
**受众**: 所有利益相关者  
**主要图表**: 用例图、活动图

### 目的
- 描述系统的主要功能场景
- 验证其他四个视图的一致性
- 作为架构原型的起点

### 示例：电商系统主要用例

```mermaid
graph LR
    subgraph "用户用例"
        User[用户] --> UC1[注册登录]
        User --> UC2[浏览商品]
        User --> UC3[搜索商品]
        User --> UC4[查看详情]
        User --> UC5[添加到购物车]
        User --> UC6[下单支付]
        User --> UC7[查看订单]
        User --> UC8[申请退货]
    end
    
    subgraph "管理员用例"
        Admin[管理员] --> UC9[管理商品]
        Admin --> UC10[处理订单]
        Admin --> UC11[客户服务]
        Admin --> UC12[数据分析]
    end
    
    subgraph "系统用例"
        System[系统] --> UC13[库存同步]
        System --> UC14[支付处理]
        System --> UC15[发送通知]
        System --> UC16[数据备份]
    end
```

## 视图间关系

### 一致性检查表

| 检查项 | 逻辑视图 | 开发视图 | 进程视图 | 物理视图 |
|--------|----------|----------|----------|----------|
| 类是否有对应的实现？ | ✓ | ✓ | | |
| 进程间通信是否正确？ | | | ✓ | ✓ |
| 性能需求是否满足？ | | | ✓ | ✓ |
| 模块依赖是否合理？ | ✓ | ✓ | | |

### 追踪矩阵

```mermaid
graph LR
    subgraph "用例"
        UC[下单支付]
    end
    
    subgraph "逻辑视图"
        Order[Order类]
        Payment[Payment类]
    end
    
    subgraph "开发视图"
        OrderService[OrderService模块]
        PaymentModule[Payment模块]
    end
    
    subgraph "进程视图"
        OrderProcess[订单处理进程]
        PaymentProcess[支付处理进程]
    end
    
    subgraph "物理视图"
        AppServer[应用服务器]
        PaymentGateway[支付网关]
    end
    
    UC --> Order
    UC --> Payment
    Order --> OrderService
    Payment --> PaymentModule
    OrderService --> OrderProcess
    PaymentModule --> PaymentProcess
    OrderProcess --> AppServer
    PaymentProcess --> PaymentGateway
```

## 应用指导

### 何时使用每个视图？

| 项目阶段 | 重点视图 | 原因 |
|----------|----------|------|
| 需求分析 | 用例视图 | 理解功能需求 |
| 系统设计 | 逻辑视图 | 定义系统结构 |
| 详细设计 | 开发视图 | 指导实现 |
| 性能调优 | 进程视图 | 优化并发性能 |
| 部署运维 | 物理视图 | 规划基础设施 |

### 文档组织建议

```
/architecture
  /logical
    - domain-model.md
    - class-diagrams.md
  /development
    - module-structure.md
    - layer-architecture.md
  /process
    - concurrency-model.md
    - communication-patterns.md
  /physical
    - deployment-architecture.md
    - infrastructure-design.md
  /scenarios
    - use-cases.md
    - user-journeys.md
```

## 与其他模型的比较

| 特性 | 4+1 视图 | C4 模型 | TOGAF |
|------|----------|---------|-------|
| 学习曲线 | 中等 | 简单 | 复杂 |
| 适用范围 | 软件系统 | 软件系统 | 企业架构 |
| 标准化程度 | 高 | 中等 | 高 |
| 工具支持 | 良好 | 优秀 | 良好 |

## 实践建议

### 1. 渐进式应用
- 先选择1-2个关键视图
- 随项目复杂度增加视图
- 保持视图间的一致性

### 2. 工具选择
- **Enterprise Architect** - 完整支持
- **Visual Paradigm** - 良好集成
- **Draw.io** - 简单易用
- **PlantUML** - 代码化文档

### 3. 团队协作
- 不同角色负责不同视图
- 定期同步和检查
- 建立评审机制

---

📍 **下一步**: 学习 [IEEE 42010 标准](../../../theory/03-description/ieee-42010/README.md) 来规范架构描述