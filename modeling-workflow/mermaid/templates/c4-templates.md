# C4 模型 Mermaid 模板库

这个文档提供了使用 Mermaid 绘制 C4 模型各层级图表的实用模板，可以直接复制使用或根据需要修改。

## Context 图模板

### 基础模板

```mermaid
graph TB
    subgraph "系统边界"
        System[目标系统<br/>系统描述]
    end
    
    User1[用户角色1] --> System
    User2[用户角色2] --> System
    System --> External1[外部系统1]
    System --> External2[外部系统2]
    
    classDef systemStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef userStyle fill:#08427b,stroke:#052e56,color:#ffffff
    classDef externalStyle fill:#999999,stroke:#6b6b6b,color:#ffffff
    
    class System systemStyle
    class User1,User2 userStyle
    class External1,External2 externalStyle
```

### 电商系统示例

```mermaid
graph TB
    subgraph "电商平台边界"
        ECommerce[电商平台<br/>在线购物和订单管理系统]
    end
    
    Customer[顾客<br/>浏览商品，下单购买] --> ECommerce
    Admin[管理员<br/>管理商品和订单] --> ECommerce
    Supplier[供应商<br/>管理库存信息] --> ECommerce
    
    ECommerce --> PaymentGateway[支付网关<br/>处理在线支付]
    ECommerce --> EmailService[邮件服务<br/>发送通知邮件]
    ECommerce --> InventorySystem[库存系统<br/>库存管理]
    ECommerce --> LogisticsSystem[物流系统<br/>订单配送]
    
    classDef systemStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef userStyle fill:#08427b,stroke:#052e56,color:#ffffff
    classDef externalStyle fill:#999999,stroke:#6b6b6b,color:#ffffff
    
    class ECommerce systemStyle
    class Customer,Admin,Supplier userStyle
    class PaymentGateway,EmailService,InventorySystem,LogisticsSystem externalStyle
```

## Container 图模板

### 基础模板

```mermaid
graph TB
    User[用户] --> WebApp[Web应用<br/>前端界面<br/>React]
    User --> MobileApp[移动应用<br/>移动端界面<br/>React Native]
    
    WebApp --> API[API网关<br/>业务逻辑<br/>Node.js]
    MobileApp --> API
    
    API --> AuthService[认证服务<br/>用户认证<br/>OAuth 2.0]
    API --> BusinessService[业务服务<br/>核心业务逻辑<br/>Java Spring]
    API --> NotificationService[通知服务<br/>消息推送<br/>Python]
    
    BusinessService --> Database[(主数据库<br/>业务数据<br/>PostgreSQL)]
    API --> Cache[(缓存<br/>会话和临时数据<br/>Redis)]
    NotificationService --> MessageQueue[消息队列<br/>异步处理<br/>RabbitMQ]
    
    classDef webStyle fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef serviceStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef dataStyle fill:#438dd5,stroke:#2e6295,color:#ffffff
    
    class WebApp,MobileApp webStyle
    class API,AuthService,BusinessService,NotificationService serviceStyle
    class Database,Cache,MessageQueue dataStyle
```

### 微服务架构示例

```mermaid
graph TB
    User[用户] --> WebUI[Web界面<br/>React SPA<br/>Nginx]
    User --> MobileApp[移动应用<br/>React Native]
    
    WebUI --> APIGateway[API网关<br/>路由和认证<br/>Kong]
    MobileApp --> APIGateway
    
    APIGateway --> UserService[用户服务<br/>用户管理<br/>Node.js]
    APIGateway --> ProductService[商品服务<br/>商品管理<br/>Java]
    APIGateway --> OrderService[订单服务<br/>订单处理<br/>Python]
    APIGateway --> PaymentService[支付服务<br/>支付处理<br/>Go]
    
    UserService --> UserDB[(用户数据库<br/>PostgreSQL)]
    ProductService --> ProductDB[(商品数据库<br/>MongoDB)]
    OrderService --> OrderDB[(订单数据库<br/>MySQL)]
    PaymentService --> PaymentDB[(支付数据库<br/>PostgreSQL)]
    
    OrderService --> MessageBus[消息总线<br/>事件通信<br/>Apache Kafka]
    PaymentService --> MessageBus
    UserService --> MessageBus
    
    OrderService --> SharedCache[(共享缓存<br/>Redis Cluster)]
    ProductService --> SharedCache
    
    classDef frontendStyle fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef gatewayStyle fill:#ff6b35,stroke:#cc4929,color:#ffffff
    classDef serviceStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef dataStyle fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef infraStyle fill:#f39019,stroke:#c7731a,color:#ffffff
    
    class WebUI,MobileApp frontendStyle
    class APIGateway gatewayStyle
    class UserService,ProductService,OrderService,PaymentService serviceStyle
    class UserDB,ProductDB,OrderDB,PaymentDB,SharedCache dataStyle
    class MessageBus infraStyle
```

## Component 图模板

### 分层架构组件

```mermaid
graph TB
    subgraph "表示层"
        Controller[用户控制器<br/>处理HTTP请求]
        AuthController[认证控制器<br/>处理登录注册]
        OrderController[订单控制器<br/>处理订单操作]
    end
    
    subgraph "业务层"
        UserService[用户服务<br/>用户业务逻辑]
        OrderService[订单服务<br/>订单业务逻辑]
        PaymentService[支付服务<br/>支付业务逻辑]
        NotificationService[通知服务<br/>消息推送逻辑]
    end
    
    subgraph "数据访问层"
        UserRepository[用户仓储<br/>用户数据访问]
        OrderRepository[订单仓储<br/>订单数据访问]
        PaymentRepository[支付仓储<br/>支付数据访问]
    end
    
    subgraph "基础设施层"
        Database[(数据库)]
        Cache[(缓存)]
        MessageQueue[消息队列]
        EmailGateway[邮件网关]
    end
    
    Controller --> UserService
    AuthController --> UserService
    OrderController --> OrderService
    
    UserService --> UserRepository
    OrderService --> OrderRepository
    OrderService --> PaymentService
    PaymentService --> PaymentRepository
    OrderService --> NotificationService
    
    UserRepository --> Database
    OrderRepository --> Database
    PaymentRepository --> Database
    
    UserService --> Cache
    NotificationService --> MessageQueue
    NotificationService --> EmailGateway
    
    classDef controllerStyle fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef serviceStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef repoStyle fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef infraStyle fill:#f39019,stroke:#c7731a,color:#ffffff
    
    class Controller,AuthController,OrderController controllerStyle
    class UserService,OrderService,PaymentService,NotificationService serviceStyle
    class UserRepository,OrderRepository,PaymentRepository repoStyle
    class Database,Cache,MessageQueue,EmailGateway infraStyle
```

### 六边形架构组件

```mermaid
graph TB
    subgraph "应用核心"
        Domain[领域模型<br/>核心业务规则]
        AppService[应用服务<br/>用例编排]
        DomainService[领域服务<br/>业务逻辑]
    end
    
    subgraph "输入适配器"
        WebAPI[REST API<br/>HTTP 接口]
        GraphQL[GraphQL API<br/>查询接口]
        MessageListener[消息监听器<br/>异步处理]
    end
    
    subgraph "输出适配器"
        DatabaseAdapter[数据库适配器<br/>数据持久化]
        EmailAdapter[邮件适配器<br/>邮件发送]
        PaymentAdapter[支付适配器<br/>第三方支付]
        CacheAdapter[缓存适配器<br/>缓存操作]
    end
    
    subgraph "输出端口"
        UserPort[用户端口<br/>用户数据接口]
        PaymentPort[支付端口<br/>支付处理接口]
        NotificationPort[通知端口<br/>通知发送接口]
    end
    
    WebAPI --> AppService
    GraphQL --> AppService
    MessageListener --> AppService
    
    AppService --> Domain
    AppService --> DomainService
    DomainService --> Domain
    
    AppService --> UserPort
    AppService --> PaymentPort
    AppService --> NotificationPort
    
    UserPort --> DatabaseAdapter
    PaymentPort --> PaymentAdapter
    NotificationPort --> EmailAdapter
    
    DatabaseAdapter --> Database[(数据库)]
    EmailAdapter --> EmailService[邮件服务]
    PaymentAdapter --> PaymentGateway[支付网关]
    CacheAdapter --> Cache[(缓存)]
    
    classDef coreStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef inputStyle fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef outputStyle fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef portStyle fill:#f39019,stroke:#c7731a,color:#ffffff
    classDef externalStyle fill:#999999,stroke:#6b6b6b,color:#ffffff
    
    class Domain,AppService,DomainService coreStyle
    class WebAPI,GraphQL,MessageListener inputStyle
    class DatabaseAdapter,EmailAdapter,PaymentAdapter,CacheAdapter outputStyle
    class UserPort,PaymentPort,NotificationPort portStyle
    class Database,EmailService,PaymentGateway,Cache externalStyle
```

## 高级技巧

### 使用子图组织复杂架构

```mermaid
graph TB
    subgraph "用户界面层"
        direction TB
        Web[Web应用]
        Mobile[移动应用]
        Admin[管理后台]
    end
    
    subgraph "API网关层"
        direction LR
        Gateway[API网关]
        Auth[认证服务]
        RateLimit[限流服务]
    end
    
    subgraph "微服务层"
        direction TB
        subgraph "用户域"
            UserService[用户服务]
            ProfileService[档案服务]
        end
        
        subgraph "商品域"
            ProductService[商品服务]
            CategoryService[分类服务]
        end
        
        subgraph "订单域"
            OrderService[订单服务]
            CartService[购物车服务]
        end
    end
    
    subgraph "数据层"
        direction LR
        UserDB[(用户数据库)]
        ProductDB[(商品数据库)]
        OrderDB[(订单数据库)]
        Cache[(缓存)]
    end
    
    Web --> Gateway
    Mobile --> Gateway
    Admin --> Gateway
    
    Gateway --> Auth
    Gateway --> RateLimit
    Gateway --> UserService
    Gateway --> ProductService
    Gateway --> OrderService
    
    UserService --> UserDB
    ProductService --> ProductDB
    OrderService --> OrderDB
    
    UserService --> Cache
    ProductService --> Cache
```

### 添加图例和说明

```mermaid
graph TB
    %% 主要架构
    User[用户] --> System[系统]
    System --> Database[(数据库)]
    
    %% 图例
    subgraph "图例"
        Actor[参与者]
        Container[容器/服务]
        DataStore[(数据存储)]
    end
    
    classDef actorStyle fill:#08427b,stroke:#052e56,color:#ffffff
    classDef containerStyle fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef dataStyle fill:#438dd5,stroke:#2e6295,color:#ffffff
    
    class User,Actor actorStyle
    class System,Container containerStyle
    class Database,DataStore dataStyle
```

## 最佳实践提示

### 1. 命名规范
- 使用清晰描述性的名称
- 包含技术栈信息
- 说明主要职责

### 2. 样式一致性
- 使用统一的颜色方案
- 相同类型组件使用相同样式
- 保持字体和布局一致

### 3. 层次清晰
- 从高层到底层逐步细化
- 每个图表聚焦一个抽象层次
- 避免跨层次混合

### 4. 文档化
- 为每个图表添加说明
- 记录关键的架构决策
- 提供上下文信息

---

📍 **提示**: 这些模板可以作为起点，根据具体项目需求进行调整和扩展。