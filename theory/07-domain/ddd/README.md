# DDD - 领域驱动设计

DDD（Domain-Driven Design）是一种软件开发方法论，强调在复杂软件系统中将业务领域作为设计的核心驱动力，通过深入理解业务领域来构建高质量的软件模型。

## 核心理念

### DDD 的价值主张

```mermaid
mindmap
  root(DDD 价值)
    业务对齐
      深入理解业务
      统一语言
      减少沟通成本
      提高业务价值
    设计质量
      高内聚低耦合
      清晰的边界
      可维护性
      可扩展性
    团队协作
      业务专家参与
      开发团队理解
      知识共享
      持续学习
    系统演进
      适应业务变化
      渐进式改进
      风险可控
      投资保护
```

### 解决的问题

#### 1. 业务复杂性
- **问题**: 复杂业务逻辑散落在代码各处
- **解决**: 通过领域模型集中管理业务逻辑

#### 2. 沟通障碍
- **问题**: 业务人员和技术人员语言不通
- **解决**: 建立统一的通用语言

#### 3. 代码腐化
- **问题**: 随着需求变化，代码变得混乱
- **解决**: 清晰的架构边界和设计原则

#### 4. 系统演进困难
- **问题**: 修改一处影响多处，难以演进
- **解决**: 限界上下文隔离变化影响

## 核心概念

### 战略设计

#### 1. 领域（Domain）
系统要解决的业务问题空间。

```mermaid
graph TB
    subgraph "电商领域"
        Core[核心子域<br/>订单管理]
        Support1[支撑子域<br/>用户管理]
        Support2[支撑子域<br/>商品管理]
        Generic[通用子域<br/>支付服务]
    end
    
    Core --> Support1
    Core --> Support2
    Core --> Generic
```

#### 2. 子域（Subdomain）
将大领域分解成更小的业务领域。

**核心子域（Core Domain）**:
- 业务成功的关键
- 提供竞争优势
- 投入最多资源

**支撑子域（Supporting Subdomain）**:
- 支持核心业务
- 可能外包或购买
- 相对简单

**通用子域（Generic Subdomain）**:
- 通用功能
- 可使用现成方案
- 不产生竞争优势

#### 3. 限界上下文（Bounded Context）
明确的概念边界，在其中模型具有特定含义。

```mermaid
graph TB
    subgraph "销售上下文"
        Customer1[客户<br/>购买主体]
        Product1[商品<br/>销售对象]
        Order1[订单<br/>销售记录]
    end
    
    subgraph "库存上下文"
        Product2[商品<br/>库存项目]
        Warehouse[仓库<br/>存储位置]
        Stock[库存<br/>数量记录]
    end
    
    subgraph "财务上下文"
        Customer2[客户<br/>账务主体]
        Invoice[发票<br/>计费单据]
        Payment[付款<br/>资金流水]
    end
    
    Order1 -.->|商品ID| Product2
    Order1 -.->|客户ID| Customer2
```

#### 4. 通用语言（Ubiquitous Language）
业务专家和开发团队共同使用的统一术语。

### 战术设计

#### 1. 实体（Entity）
有唯一标识的领域对象。

```java
public class Order {
    private OrderId id;           // 唯一标识
    private CustomerId customerId;
    private OrderStatus status;
    private List<OrderItem> items;
    private Money totalAmount;
    
    // 业务行为
    public void addItem(ProductId productId, Quantity quantity) {
        // 业务逻辑
    }
    
    public void cancel() {
        if (status.canBeCancelled()) {
            this.status = OrderStatus.CANCELLED;
            // 发布领域事件
        }
    }
}
```

#### 2. 值对象（Value Object）
没有标识，由属性定义的不可变对象。

```java
public class Money {
    private final BigDecimal amount;
    private final Currency currency;
    
    public Money(BigDecimal amount, Currency currency) {
        if (amount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
        this.amount = amount;
        this.currency = currency;
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Cannot add different currencies");
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
    
    // equals, hashCode, 不可变
}
```

#### 3. 聚合（Aggregate）
相关对象的集群，维护业务不变性。

```mermaid
graph TB
    subgraph "订单聚合"
        Order[Order<br/>聚合根]
        OrderItem1[OrderItem]
        OrderItem2[OrderItem]
        OrderItem3[OrderItem]
    end
    
    Order --> OrderItem1
    Order --> OrderItem2
    Order --> OrderItem3
    
    subgraph "商品聚合"
        Product[Product<br/>聚合根]
        Category[Category]
        Price[Price]
    end
    
    Product --> Category
    Product --> Price
    
    Order -.->|ProductId| Product
```

**聚合设计原则**:
- 聚合根是唯一的外部访问点
- 聚合内部保证业务不变性
- 聚合之间通过ID引用
- 事务边界与聚合边界对齐

#### 4. 领域服务（Domain Service）
不属于任何特定实体或值对象的业务逻辑。

```java
public class PricingService {
    public Money calculateDiscount(Customer customer, List<OrderItem> items) {
        // 复杂的定价逻辑
        Money total = items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(Money.ZERO, Money::add);
            
        if (customer.isVip()) {
            return total.multiply(0.9); // VIP 9折
        }
        
        return total;
    }
}
```

#### 5. 仓储（Repository）
提供集合式的聚合访问接口。

```java
public interface OrderRepository {
    void save(Order order);
    Order findById(OrderId id);
    List<Order> findByCustomerId(CustomerId customerId);
    List<Order> findByStatus(OrderStatus status);
    void remove(Order order);
}
```

#### 6. 工厂（Factory）
创建复杂对象的工厂模式。

```java
public class OrderFactory {
    public static Order createOrder(CustomerId customerId, 
                                  List<OrderItemData> itemsData) {
        Order order = new Order(OrderId.generate(), customerId);
        
        for (OrderItemData itemData : itemsData) {
            OrderItem item = new OrderItem(
                itemData.getProductId(),
                itemData.getQuantity(),
                itemData.getUnitPrice()
            );
            order.addItem(item);
        }
        
        return order;
    }
}
```

#### 7. 领域事件（Domain Event）
表示业务中发生的重要事件。

```java
public class OrderCancelledEvent implements DomainEvent {
    private final OrderId orderId;
    private final CustomerId customerId;
    private final LocalDateTime occurredOn;
    
    public OrderCancelledEvent(OrderId orderId, CustomerId customerId) {
        this.orderId = orderId;
        this.customerId = customerId;
        this.occurredOn = LocalDateTime.now();
    }
    
    // getters...
}

// 在聚合中发布事件
public class Order {
    public void cancel() {
        if (status.canBeCancelled()) {
            this.status = OrderStatus.CANCELLED;
            
            // 发布领域事件
            DomainEventPublisher.publish(
                new OrderCancelledEvent(this.id, this.customerId)
            );
        }
    }
}
```

## 架构模式

### 分层架构

```mermaid
graph TB
    subgraph "表示层"
        UI[用户界面]
        API[REST API]
        Controller[控制器]
    end
    
    subgraph "应用层"
        AppService[应用服务]
        DTO[数据传输对象]
        Assembler[装配器]
    end
    
    subgraph "领域层"
        Entity[实体]
        ValueObject[值对象]
        DomainService[领域服务]
        Repository[仓储接口]
    end
    
    subgraph "基础设施层"
        RepoImpl[仓储实现]
        Database[(数据库)]
        MessageQueue[消息队列]
        ExternalAPI[外部API]
    end
    
    UI --> Controller
    API --> Controller
    Controller --> AppService
    AppService --> Entity
    AppService --> DomainService
    DomainService --> Repository
    Repository --> RepoImpl
    RepoImpl --> Database
    AppService --> MessageQueue
```

### 六边形架构（端口适配器）

```mermaid
graph TB
    subgraph "应用核心"
        Domain[领域模型]
        AppService[应用服务]
        Port1[端口]
        Port2[端口]
    end
    
    subgraph "左侧（驱动）"
        WebUI[Web界面]
        RestAPI[REST API]
        CLI[命令行]
        Adapter1[适配器]
    end
    
    subgraph "右侧（被驱动）"
        Database[(数据库)]
        EmailService[邮件服务]
        PaymentGateway[支付网关]
        Adapter2[适配器]
    end
    
    WebUI --> Adapter1
    RestAPI --> Adapter1
    CLI --> Adapter1
    Adapter1 --> Port1
    Port1 --> AppService
    AppService --> Domain
    
    AppService --> Port2
    Port2 --> Adapter2
    Adapter2 --> Database
    Adapter2 --> EmailService
    Adapter2 --> PaymentGateway
```

### CQRS + 事件溯源

```mermaid
graph LR
    subgraph "命令端"
        Command[命令]
        CommandHandler[命令处理器]
        Aggregate[聚合]
        EventStore[(事件存储)]
    end
    
    subgraph "查询端"
        Query[查询]
        QueryHandler[查询处理器]
        ReadModel[读模型]
        Database[(查询数据库)]
    end
    
    Command --> CommandHandler
    CommandHandler --> Aggregate
    Aggregate --> EventStore
    
    EventStore -.->|事件流| ReadModel
    ReadModel --> Database
    
    Query --> QueryHandler
    QueryHandler --> Database
```

## 建模过程

### 事件风暴（Event Storming）

事件风暴是一种快速理解业务流程的协作建模技术。

#### 参与者
- **领域专家**: 业务流程专家
- **开发人员**: 技术实现者
- **产品经理**: 需求定义者
- **促进者**: 会议主持人

#### 建模步骤

```mermaid
flowchart TD
    A[识别领域事件] --> B[发现命令]
    B --> C[识别聚合]
    C --> D[定义限界上下文]
    D --> E[设计角色和策略]
    E --> F[识别外部系统]
    F --> G[完善模型]
```

#### 建模工件

**1. 领域事件（橙色便签）**
```
订单已创建
商品已添加到购物车
付款已完成
库存已扣减
订单已发货
```

**2. 命令（蓝色便签）**
```
创建订单
添加商品到购物车
处理付款
扣减库存
发货订单
```

**3. 聚合（黄色便签）**
```
订单聚合
购物车聚合
商品聚合
库存聚合
```

**4. 角色（绿色便签）**
```
顾客
销售代表
仓库管理员
财务人员
```

**5. 策略（紫色便签）**
```
定价策略
库存分配策略
退货策略
```

**6. 外部系统（粉色便签）**
```
支付网关
物流系统
ERP系统
```

### 上下文映射

定义限界上下文之间的关系模式。

```mermaid
graph TB
    subgraph "销售上下文"
        Sales[销售模型]
    end
    
    subgraph "库存上下文"
        Inventory[库存模型]
    end
    
    subgraph "物流上下文"
        Shipping[物流模型]
    end
    
    subgraph "支付上下文"
        Payment[支付模型]
    end
    
    Sales -->|客户供应商| Inventory
    Sales -->|共享内核| Payment
    Inventory -->|防腐层| Shipping
    
    note1[客户供应商:<br/>下游依赖上游]
    note2[共享内核:<br/>共享模型]
    note3[防腐层:<br/>隔离外部影响]
```

#### 集成模式

**1. 共享内核（Shared Kernel）**
- 两个上下文共享模型的一部分
- 需要密切协调
- 适用于紧密相关的团队

**2. 客户供应商（Customer-Supplier）**
- 上游团队为下游团队提供服务
- 上游需要满足下游需求
- 明确的服务级别协议

**3. 防腐层（Anti-Corruption Layer）**
- 隔离外部系统的影响
- 转换外部模型到内部模型
- 保护领域模型纯净

**4. 开放主机服务（Open Host Service）**
- 定义协议供多个客户使用
- 标准化的服务接口
- 适用于公共服务

**5. 发布语言（Published Language）**
- 定义良好文档化的共享语言
- 通常与开放主机服务结合
- XML Schema、JSON Schema等

## 实施策略

### 遗留系统改造

#### 1. 绞杀者模式（Strangler Fig）

```mermaid
graph TB
    subgraph "第一阶段"
        Legacy1[遗留系统]
        Router1[路由器]
        New1[新系统<br/>功能A]
    end
    
    subgraph "第二阶段"
        Legacy2[遗留系统]
        Router2[路由器]
        New2A[新系统<br/>功能A]
        New2B[新系统<br/>功能B]
    end
    
    subgraph "第三阶段"
        Router3[路由器]
        New3A[新系统<br/>功能A]
        New3B[新系统<br/>功能B]
        New3C[新系统<br/>功能C]
    end
    
    Router1 --> Legacy1
    Router1 --> New1
    
    Router2 --> Legacy2
    Router2 --> New2A
    Router2 --> New2B
    
    Router3 --> New3A
    Router3 --> New3B
    Router3 --> New3C
```

#### 2. 分支分离（Branch by Abstraction）

```mermaid
graph LR
    A[客户端] --> B[抽象层]
    B --> C[遗留实现]
    B --> D[新实现]
    
    style C fill:#ffcccc
    style D fill:#ccffcc
```

#### 3. 数据库分离策略

```mermaid
sequenceDiagram
    participant App as 应用
    participant Sync as 同步服务
    participant Legacy as 遗留数据库
    participant New as 新数据库
    
    Note over App,New: 阶段1：双写
    App->>Legacy: 写入数据
    App->>New: 写入数据
    App->>Legacy: 读取数据
    
    Note over App,New: 阶段2：数据迁移
    Sync->>Legacy: 历史数据迁移
    Sync->>New: 写入历史数据
    
    Note over App,New: 阶段3：切换读取
    App->>Legacy: 写入数据
    App->>New: 写入数据
    App->>New: 读取数据
    
    Note over App,New: 阶段4：完全切换
    App->>New: 写入数据
    App->>New: 读取数据
```

### 团队组织

#### 康威定律的应用
系统架构反映组织沟通结构，DDD 支持反向康威定律。

```mermaid
graph TB
    subgraph "组织结构"
        TeamA[订单团队]
        TeamB[商品团队]
        TeamC[用户团队]
        TeamD[支付团队]
    end
    
    subgraph "系统架构"
        ContextA[订单上下文]
        ContextB[商品上下文]
        ContextC[用户上下文]
        ContextD[支付上下文]
    end
    
    TeamA -.-> ContextA
    TeamB -.-> ContextB
    TeamC -.-> ContextC
    TeamD -.-> ContextD
    
    ContextA --> ContextB
    ContextA --> ContextC
    ContextA --> ContextD
```

#### 团队结构建议
- **特性团队**: 垂直切分，端到端负责
- **平台团队**: 提供共享基础设施
- **使能团队**: 帮助其他团队提升能力
- **复杂子系统团队**: 负责特定专业领域

## 工具和技术

### 建模工具

#### 1. 事件风暴工具
- **Miro/Mural**: 在线协作白板
- **EventStorming.org**: 专用事件风暴工具
- **Draw.io**: 免费流程图工具

#### 2. 上下文映射工具
- **Context Mapper**: DSL 驱动的建模工具
- **Structurizr**: C4 模型 + DDD 支持

### 代码实现

#### 1. 实体基类
```java
public abstract class Entity<ID> {
    protected ID id;
    private List<DomainEvent> events = new ArrayList<>();
    
    protected void addEvent(DomainEvent event) {
        events.add(event);
    }
    
    public List<DomainEvent> getUncommittedEvents() {
        return new ArrayList<>(events);
    }
    
    public void markEventsAsCommitted() {
        events.clear();
    }
    
    @Override
    public boolean equals(Object other) {
        if (this == other) return true;
        if (!(other instanceof Entity)) return false;
        Entity<?> entity = (Entity<?>) other;
        return id != null && id.equals(entity.id);
    }
    
    @Override
    public int hashCode() {
        return id != null ? id.hashCode() : 0;
    }
}
```

#### 2. 聚合根基类
```java
public abstract class AggregateRoot<ID> extends Entity<ID> {
    
    public void apply(DomainEvent event) {
        addEvent(event);
        handle(event);
    }
    
    protected abstract void handle(DomainEvent event);
}
```

#### 3. 仓储模式实现
```java
@Repository
public class JpaOrderRepository implements OrderRepository {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Override
    public void save(Order order) {
        if (order.getId() == null) {
            entityManager.persist(order);
        } else {
            entityManager.merge(order);
        }
        
        // 发布领域事件
        publishEvents(order);
    }
    
    @Override
    public Order findById(OrderId id) {
        return entityManager.find(Order.class, id);
    }
    
    private void publishEvents(Order order) {
        order.getUncommittedEvents().forEach(
            event -> applicationEventPublisher.publishEvent(event)
        );
        order.markEventsAsCommitted();
    }
}
```

#### 4. 应用服务实现
```java
@Service
@Transactional
public class OrderApplicationService {
    
    private final OrderRepository orderRepository;
    private final ProductRepository productRepository;
    private final PricingService pricingService;
    
    public OrderId createOrder(CreateOrderCommand command) {
        // 验证命令
        validateCommand(command);
        
        // 加载聚合
        Customer customer = customerRepository.findById(command.getCustomerId());
        
        // 执行业务逻辑
        Order order = Order.create(customer.getId());
        
        for (OrderItemData item : command.getItems()) {
            Product product = productRepository.findById(item.getProductId());
            order.addItem(product.getId(), item.getQuantity(), product.getPrice());
        }
        
        // 应用领域服务
        Money finalPrice = pricingService.calculateFinalPrice(customer, order);
        order.updateTotalAmount(finalPrice);
        
        // 保存聚合
        orderRepository.save(order);
        
        return order.getId();
    }
}
```

## 常见反模式

### 1. 贫血模型
```java
// ❌ 贫血模型
public class Order {
    private String id;
    private String customerId;
    private String status;
    private BigDecimal amount;
    
    // 只有 getter/setter，没有业务逻辑
}

public class OrderService {
    public void processOrder(Order order) {
        // 所有业务逻辑都在服务中
        if ("PENDING".equals(order.getStatus())) {
            order.setStatus("PROCESSING");
            // 更多业务逻辑...
        }
    }
}

// ✅ 充血模型
public class Order {
    private OrderId id;
    private CustomerId customerId;
    private OrderStatus status;
    private Money amount;
    
    public void process() {
        if (status.canBeProcessed()) {
            this.status = OrderStatus.PROCESSING;
            addEvent(new OrderProcessedEvent(this.id));
        }
    }
}
```

### 2. 大聚合
```java
// ❌ 大聚合
public class Customer {
    private CustomerId id;
    private List<Order> orders;        // 包含所有历史订单
    private List<Address> addresses;   // 包含所有地址
    private List<PaymentMethod> paymentMethods; // 包含所有支付方式
    
    // 聚合过大，性能和一致性问题
}

// ✅ 合理大小的聚合
public class Customer {
    private CustomerId id;
    private PersonalInfo personalInfo;
    private ContactInfo contactInfo;
    
    // 订单通过 ID 引用，不直接包含
}
```

### 3. 上帝对象
```java
// ❌ 上帝对象
public class OrderManager {
    public void createOrder() { /* 创建订单 */ }
    public void updateInventory() { /* 更新库存 */ }
    public void processPayment() { /* 处理支付 */ }
    public void sendNotification() { /* 发送通知 */ }
    public void generateInvoice() { /* 生成发票 */ }
    // 承担太多职责
}

// ✅ 职责分离
public class OrderService { /* 订单相关 */ }
public class InventoryService { /* 库存相关 */ }
public class PaymentService { /* 支付相关 */ }
public class NotificationService { /* 通知相关 */ }
```

## 最佳实践

### 1. 开始简单
- 从单体架构开始
- 理解业务再拆分
- 避免过早优化

### 2. 持续建模
- 定期举行建模会议
- 及时更新模型
- 保持代码与模型同步

### 3. 团队协作
- 包含业务专家
- 建立共同语言
- 知识分享

### 4. 渐进式演进
- 小步快跑
- 持续重构
- 保持简单

---

📍 **下一步**: 学习 [Structurizr 工具](../../../modeling-workflow/structurizr/README.md) 来实现架构即代码