# Mermaid - 图表即代码

Mermaid 是一个基于文本的图表生成工具，允许您使用简单的语法创建各种图表，非常适合文档化和版本控制。

## 核心优势

### 1. 版本控制友好
- 纯文本格式，Git 友好
- 清晰的变更历史
- 易于 Code Review

### 2. 集成性强
- GitHub/GitLab 原生支持
- Markdown 无缝集成
- VS Code 插件丰富

### 3. 学习成本低
- 语法简洁直观
- 快速上手
- 丰富的示例

## 图表类型

### 1. 流程图（Flowchart）

```mermaid
flowchart TD
    A[开始] --> B{是否登录?}
    B -->|是| C[显示主页]
    B -->|否| D[跳转登录页]
    D --> E[输入凭据]
    E --> F{验证成功?}
    F -->|是| C
    F -->|否| G[显示错误]
    G --> E
    C --> H[结束]
```

**使用场景**: 业务流程、算法逻辑、决策树

### 2. 时序图（Sequence Diagram）

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant A as API
    participant D as 数据库
    
    U->>F: 提交订单
    F->>A: POST /orders
    A->>D: 保存订单
    D-->>A: 订单ID
    A->>A: 发送确认邮件
    A-->>F: 200 OK
    F-->>U: 显示成功页面
```

**使用场景**: API 交互、服务调用、用户流程

### 3. 类图（Class Diagram）

```mermaid
classDiagram
    class Order {
        +String orderId
        +Date createdAt
        +OrderStatus status
        +List~OrderItem~ items
        +calculateTotal() Money
        +addItem(OrderItem item)
        +removeItem(String itemId)
    }
    
    class OrderItem {
        +String itemId
        +Product product
        +int quantity
        +Money unitPrice
        +getSubtotal() Money
    }
    
    class Product {
        +String productId
        +String name
        +Money price
        +String description
    }
    
    Order "1" *-- "many" OrderItem : contains
    OrderItem "many" --> "1" Product : references
```

**使用场景**: 系统设计、数据建模、代码结构

### 4. 状态图（State Diagram）

```mermaid
stateDiagram-v2
    [*] --> Draft : 创建订单
    Draft --> Pending : 提交
    Draft --> Cancelled : 取消
    
    Pending --> Confirmed : 支付成功
    Pending --> Failed : 支付失败
    Pending --> Cancelled : 超时取消
    
    Confirmed --> Shipped : 发货
    Confirmed --> Cancelled : 申请退款
    
    Shipped --> Delivered : 确认收货
    Shipped --> Returned : 申请退货
    
    Failed --> Pending : 重新支付
    Failed --> Cancelled : 放弃支付
    
    Delivered --> [*]
    Cancelled --> [*]
    Returned --> [*]
```

**使用场景**: 业务状态管理、工作流设计

### 5. 实体关系图（ER Diagram）

```mermaid
erDiagram
    USER {
        string user_id PK
        string email UK
        string name
        datetime created_at
    }
    
    ORDER {
        string order_id PK
        string user_id FK
        datetime created_at
        string status
        decimal total_amount
    }
    
    PRODUCT {
        string product_id PK
        string name
        decimal price
        text description
    }
    
    ORDER_ITEM {
        string order_id FK
        string product_id FK
        int quantity
        decimal unit_price
    }
    
    USER ||--o{ ORDER : places
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "included in"
```

**使用场景**: 数据库设计、数据建模

### 6. Git 图表

```mermaid
gitgraph
    commit id: "Initial"
    branch feature
    checkout feature
    commit id: "Feature A"
    commit id: "Feature B"
    checkout main
    commit id: "Hotfix"
    merge feature
    commit id: "Release"
```

**使用场景**: 分支策略、版本发布

## C4 模型实现

### Context 图

```mermaid
graph TB
    subgraph "System Context"
        User[用户] --> System[在线商店系统]
        System --> Email[邮件系统]
        System --> Payment[支付系统]
        System --> Inventory[库存系统]
    end
```

### Container 图

```mermaid
graph TB
    User[用户] --> Web[Web应用<br/>React]
    User --> Mobile[移动应用<br/>React Native]
    
    Web --> API[API应用<br/>Node.js + Express]
    Mobile --> API
    
    API --> DB[(数据库<br/>PostgreSQL)]
    API --> Cache[(缓存<br/>Redis)]
    API --> Queue[消息队列<br/>RabbitMQ]
    
    Worker[后台服务<br/>Node.js] --> Queue
    Worker --> DB
```

### Component 图

```mermaid
graph TB
    subgraph "API Application"
        Controller[订单控制器] --> Service[订单服务]
        Service --> Repository[订单仓储]
        Service --> PaymentService[支付服务]
        Service --> InventoryService[库存服务]
        Service --> EmailService[邮件服务]
    end
    
    Repository --> DB[(数据库)]
    PaymentService --> PaymentAPI[支付API]
    InventoryService --> InventoryAPI[库存API]
```

## 最佳实践

### 1. 命名规范
```mermaid
flowchart TD
    %% 使用清晰的中文名称
    用户输入 --> 数据验证
    数据验证 --> 业务处理
    业务处理 --> 结果返回
```

### 2. 样式定制
```mermaid
flowchart TD
    A[开始] --> B[处理]
    B --> C[结束]
    
    %% 定义样式
    classDef startEnd fill:#e1f5fe
    classDef process fill:#f3e5f5
    
    class A,C startEnd
    class B process
```

### 3. 模块化组织
```
/docs
  /diagrams
    /architecture
      - context.md
      - containers.md
      - components.md
    /business
      - user-journey.md
      - order-process.md
    /technical
      - api-flow.md
      - deployment.md
```

### 4. 文档集成
```markdown
# 订单处理流程

以下是完整的订单处理流程：

```mermaid
flowchart TD
    Start --> ValidateInput
    ValidateInput --> ProcessPayment
    ProcessPayment --> UpdateInventory
    UpdateInventory --> SendConfirmation
    SendConfirmation --> End
\```

该流程确保了数据一致性和用户体验。
```

## 工具链集成

### VS Code 插件
- **Mermaid Preview** - 实时预览
- **Mermaid Markdown Syntax** - 语法高亮
- **Mermaid Editor** - 可视化编辑

### 文档平台
- **GitBook** - 原生支持
- **Notion** - 插件支持  
- **Confluence** - 宏支持
- **MkDocs** - 插件集成

### CI/CD 集成
```yaml
# GitHub Actions 示例
name: Generate Diagrams
on: [push]
jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Generate diagrams
        run: |
          npm install -g @mermaid-js/mermaid-cli
          find . -name "*.md" -exec mmdc -i {} -o {}.png \;
```

## 进阶技巧

### 1. 主题定制
```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD
    A --> B --> C
```

### 2. 配置调整
```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart TD
    A --> B --> C
```

### 3. 大型图表分解
```mermaid
%% 使用子图组织复杂内容
flowchart TD
    subgraph "用户层"
        Web[Web界面]
        Mobile[移动端]
    end
    
    subgraph "服务层"
        API[API服务]
        Auth[认证服务]
    end
    
    subgraph "数据层"
        DB[(主数据库)]
        Cache[(缓存)]
    end
    
    Web --> API
    Mobile --> API
    API --> Auth
    API --> DB
    API --> Cache
```

## 常见问题

### Q: Mermaid 图表在 GitHub 中不显示？
A: 确保使用 `mermaid` 代码块标识，GitHub 会自动渲染。

### Q: 如何导出高质量图片？
A: 使用 `mermaid-cli` 工具:
```bash
npm install -g @mermaid-js/mermaid-cli
mmdc -i input.md -o output.svg
```

### Q: 大型图表性能问题？
A: 使用子图分解，避免单个图表过于复杂。

## 实战案例

参考 [模板库](./templates/) 中的实际案例：
- [C4 模型模板](./templates/c4-templates.md)
- [业务流程模板](./templates/business-flow.md)
- [技术架构模板](./templates/tech-architecture.md)

---

📍 **下一步**: 学习 [PlantUML](../plantuml/README.md) 来处理更复杂的 UML 图表