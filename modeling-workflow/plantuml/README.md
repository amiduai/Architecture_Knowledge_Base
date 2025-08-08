# PlantUML - 强大的 UML 代码化工具

PlantUML 是一个开源工具，允许您使用简单直观的文本语法快速编写各种 UML 图表。它支持最完整的 UML 图表类型，是架构设计和文档化的强大工具。

## 核心优势

### 1. 完整的 UML 支持
- 支持所有 UML 2.0 图表类型
- 语法简洁，学习成本相对较低
- 持续更新，紧跟 UML 标准

### 2. 强大的集成能力
- 支持多种输出格式（PNG、SVG、PDF、LaTeX）
- 广泛的 IDE 和编辑器支持
- 可与文档工具集成

### 3. 丰富的扩展功能
- 支持主题和样式定制
- 包含图标库（AWS、Azure 等）
- 支持数学公式和复杂布局

## 基础语法

### 类图（Class Diagram）

```plantuml
@startuml
!theme amiga

class User {
    -id: Long
    -username: String
    -email: String
    -password: String
    +login(): boolean
    +logout(): void
    +updateProfile(): void
}

class Order {
    -orderId: String
    -orderDate: Date
    -status: OrderStatus
    -totalAmount: BigDecimal
    +calculateTotal(): BigDecimal
    +addItem(item: OrderItem): void
    +removeItem(itemId: String): void
    +updateStatus(status: OrderStatus): void
}

class Product {
    -productId: String
    -name: String
    -description: String
    -price: BigDecimal
    -category: Category
    +getPrice(): BigDecimal
    +updatePrice(newPrice: BigDecimal): void
    +isAvailable(): boolean
}

class OrderItem {
    -quantity: Integer
    -unitPrice: BigDecimal
    +getSubtotal(): BigDecimal
    +updateQuantity(newQuantity: Integer): void
}

enum OrderStatus {
    PENDING
    CONFIRMED
    SHIPPED
    DELIVERED
    CANCELLED
}

User ||--o{ Order : places
Order ||--o{ OrderItem : contains
Product ||--o{ OrderItem : "ordered as"
Order ||-- OrderStatus : has
@enduml
```

### 时序图（Sequence Diagram）

```plantuml
@startuml
!theme blueprint

title 电商系统下单流程

actor Customer as C
participant "Web Frontend" as W
participant "API Gateway" as G
participant "Order Service" as O
participant "Payment Service" as P
participant "Inventory Service" as I
database "Database" as DB
queue "Message Queue" as MQ

C -> W: 提交订单
activate W

W -> G: POST /api/orders
activate G

G -> O: 创建订单请求
activate O

O -> I: 检查库存
activate I
I -> DB: 查询库存
DB --> I: 库存信息
I --> O: 库存确认
deactivate I

alt 库存充足
    O -> DB: 保存订单
    O -> P: 处理支付
    activate P
    
    P -> P: 验证支付信息
    
    alt 支付成功
        P -> DB: 记录支付
        P --> O: 支付成功
        O -> I: 扣减库存
        O -> MQ: 发送订单确认事件
        O --> G: 订单创建成功
    else 支付失败
        P --> O: 支付失败
        O --> G: 订单创建失败
    end
    deactivate P
else 库存不足
    O --> G: 库存不足错误
end

G --> W: 返回结果
deactivate O
deactivate G

W --> C: 显示结果页面
deactivate W

@enduml
```

### 用例图（Use Case Diagram）

```plantuml
@startuml
!theme plain

left to right direction

:顾客: as Customer
:管理员: as Admin
:供应商: as Supplier

package "电商系统" {
    usecase "浏览商品" as UC1
    usecase "搜索商品" as UC2
    usecase "查看商品详情" as UC3
    usecase "添加到购物车" as UC4
    usecase "下单" as UC5
    usecase "支付" as UC6
    usecase "查看订单状态" as UC7
    usecase "申请退货" as UC8
    
    usecase "管理商品" as UC9
    usecase "处理订单" as UC10
    usecase "查看销售报表" as UC11
    usecase "客户服务" as UC12
    
    usecase "更新库存" as UC13
    usecase "查看销售数据" as UC14
}

Customer --> UC1
Customer --> UC2
Customer --> UC3
Customer --> UC4
Customer --> UC5
Customer --> UC6
Customer --> UC7
Customer --> UC8

Admin --> UC9
Admin --> UC10
Admin --> UC11
Admin --> UC12

Supplier --> UC13
Supplier --> UC14

UC5 .> UC4 : <<include>>
UC6 .> UC5 : <<include>>
UC8 .> UC7 : <<extend>>

@enduml
```

### 活动图（Activity Diagram）

```plantuml
@startuml
!theme vibrant

title 订单处理业务流程

start

:接收订单请求;

:验证订单信息;

if (订单信息是否有效?) then (无效)
    :返回错误信息;
    stop
else (有效)
    :检查商品库存;
    
    if (库存是否充足?) then (不足)
        :返回库存不足错误;
        stop
    else (充足)
        :计算订单金额;
        :调用支付服务;
        
        if (支付是否成功?) then (失败)
            :记录支付失败;
            :返回支付失败信息;
            stop
        else (成功)
            fork
                :扣减商品库存;
            fork again
                :创建订单记录;
            fork again
                :发送订单确认邮件;
            end fork
            
            :生成订单号;
            :返回订单成功信息;
        endif
    endif
endif

stop

@enduml
```

### 状态图（State Diagram）

```plantuml
@startuml
!theme mars

title 订单状态转换图

[*] --> 待支付 : 创建订单

待支付 --> 已取消 : 超时/用户取消
待支付 --> 待发货 : 支付成功

待发货 --> 已取消 : 用户取消
待发货 --> 已发货 : 商家发货

已发货 --> 已签收 : 用户确认收货
已发货 --> 退货中 : 用户申请退货

已签收 --> 退货中 : 用户申请退货
已签收 --> [*] : 订单完成

退货中 --> 已退货 : 退货处理完成
已退货 --> [*]

已取消 --> [*]

note right of 待支付 : 支付超时时间: 30分钟
note right of 已发货 : 自动确认收货: 7天
note right of 已签收 : 退货期限: 7天

@enduml
```

### 组件图（Component Diagram）

```plantuml
@startuml
!theme aws-orange

package "前端层" {
    component [Web 应用] as WebApp
    component [移动应用] as MobileApp
    component [管理后台] as AdminApp
}

package "网关层" {
    component [API 网关] as Gateway
    component [负载均衡器] as LoadBalancer
}

package "服务层" {
    component [用户服务] as UserService
    component [商品服务] as ProductService
    component [订单服务] as OrderService
    component [支付服务] as PaymentService
    component [库存服务] as InventoryService
}

package "数据层" {
    database [用户数据库] as UserDB
    database [商品数据库] as ProductDB
    database [订单数据库] as OrderDB
    database [支付数据库] as PaymentDB
}

package "基础设施" {
    component [消息队列] as MessageQueue
    component [缓存服务] as Cache
    component [文件存储] as FileStorage
}

WebApp --> LoadBalancer
MobileApp --> LoadBalancer
AdminApp --> LoadBalancer

LoadBalancer --> Gateway

Gateway --> UserService
Gateway --> ProductService
Gateway --> OrderService
Gateway --> PaymentService

UserService --> UserDB
ProductService --> ProductDB
OrderService --> OrderDB
PaymentService --> PaymentDB

OrderService --> InventoryService
OrderService --> PaymentService
OrderService --> MessageQueue

UserService --> Cache
ProductService --> Cache
ProductService --> FileStorage

@enduml
```

### 部署图（Deployment Diagram）

```plantuml
@startuml
!theme cyborg

node "CDN" {
    artifact "静态资源"
}

node "负载均衡器" {
    component [Nginx] as LB
}

node "Web服务器集群" {
    node "Web Server 1" {
        component [Nginx] as Web1
        component [Node.js App] as App1
    }
    
    node "Web Server 2" {
        component [Nginx] as Web2
        component [Node.js App] as App2
    }
}

node "应用服务器集群" {
    node "App Server 1" {
        component [微服务A] as MS1
        component [微服务B] as MS2
    }
    
    node "App Server 2" {
        component [微服务C] as MS3
        component [微服务D] as MS4
    }
}

node "数据库集群" {
    node "主数据库" {
        database [PostgreSQL Master] as DBMaster
    }
    
    node "从数据库" {
        database [PostgreSQL Slave 1] as DBSlave1
        database [PostgreSQL Slave 2] as DBSlave2
    }
}

node "缓存集群" {
    database [Redis Master] as RedisMaster
    database [Redis Slave] as RedisSlave
}

node "消息队列集群" {
    component [RabbitMQ] as MQ
}

CDN --> LB : HTTPS
LB --> Web1 : HTTP
LB --> Web2 : HTTP

Web1 --> App1
Web2 --> App2

App1 --> MS1
App1 --> MS2
App2 --> MS3
App2 --> MS4

MS1 --> DBMaster
MS2 --> DBMaster
MS3 --> DBSlave1
MS4 --> DBSlave2

MS1 --> RedisMaster
MS2 --> RedisMaster

MS1 --> MQ
MS2 --> MQ

DBMaster --> DBSlave1 : 复制
DBMaster --> DBSlave2 : 复制
RedisMaster --> RedisSlave : 复制

@enduml
```

## 高级功能

### 主题和样式

```plantuml
@startuml
!theme superhero-outline

' 自定义样式
skinparam class {
    BackgroundColor LightBlue
    BorderColor DarkBlue
    ArrowColor DarkRed
}

skinparam stereotype {
    CBackgroundColor YellowGreen
    CBorderColor Green
}

class User <<Entity>> {
    -id: Long
    -name: String
}

class UserService <<Service>> {
    +findUser(id: Long): User
}

User <-- UserService
@enduml
```

### 包含图标库

```plantuml
@startuml
!include <aws/common>
!include <aws/ApplicationServices/AmazonAPIGateway/AmazonAPIGateway>
!include <aws/Compute/AmazonEC2/AmazonEC2>
!include <aws/Database/AmazonRDS/AmazonRDS>
!include <aws/Storage/AmazonS3/AmazonS3>

title AWS 架构图

AmazonAPIGateway(gateway, "API Gateway", "")
AmazonEC2(web, "Web Servers", "")
AmazonEC2(app, "App Servers", "")
AmazonRDS(db, "Database", "PostgreSQL")
AmazonS3(storage, "File Storage", "")

gateway --> web
web --> app
app --> db
app --> storage
@enduml
```

### C4 模型支持

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()

title 电商系统容器图

Person(customer, "顾客", "使用电商平台购物")
Person(admin, "管理员", "管理商品和订单")

System_Boundary(c1, "电商平台") {
    Container(web, "Web 应用", "React", "提供用户界面")
    Container(mobile, "移动应用", "React Native", "移动端应用")
    Container(api, "API 应用", "Node.js", "处理业务逻辑")
    ContainerDb(db, "数据库", "PostgreSQL", "存储业务数据")
    Container(cache, "缓存", "Redis", "缓存热点数据")
}

System_Ext(payment, "支付系统", "第三方支付服务")
System_Ext(email, "邮件系统", "邮件通知服务")

Rel(customer, web, "使用", "HTTPS")
Rel(customer, mobile, "使用", "HTTPS")
Rel(admin, web, "管理", "HTTPS")

Rel(web, api, "调用", "JSON/HTTP")
Rel(mobile, api, "调用", "JSON/HTTP")

Rel(api, db, "读写", "TCP")
Rel(api, cache, "读写", "TCP")
Rel(api, payment, "调用", "JSON/HTTPS")
Rel(api, email, "发送", "SMTP")
@enduml
```

## 工具集成

### VS Code 集成

#### 安装插件
1. **PlantUML** - 语法高亮和预览
2. **PlantUML Previewer** - 实时预览
3. **PlantUML Server** - 本地服务器

#### 配置示例
```json
{
    "plantuml.server": "https://www.plantuml.com/plantuml",
    "plantuml.render": "PlantUMLServer",
    "plantuml.exportFormat": "svg",
    "plantuml.previewAutoUpdate": true
}
```

### IntelliJ IDEA 集成

#### 插件安装
- **PlantUML Integration** - 官方插件
- 支持语法高亮、自动完成、错误检查

#### 快速操作
- `Ctrl+Shift+P` - 生成预览
- `Alt+D` - 更新图表
- `Ctrl+S` - 导出图表

### 命令行工具

#### 安装
```bash
# 使用 Homebrew (macOS)
brew install plantuml

# 使用 npm
npm install -g node-plantuml

# 使用 pip
pip install plantuml
```

#### 基本用法
```bash
# 生成 PNG 图片
plantuml diagram.puml

# 生成 SVG 图片
plantuml -tsvg diagram.puml

# 批量处理
plantuml "**/*.puml"

# 指定输出目录
plantuml -o output/ diagram.puml
```

### 与文档工具集成

#### GitBook 集成
```markdown
{% plantuml %}
@startuml
class User {
    +name: String
    +login(): void
}
@enduml
{% endplantuml %}
```

#### Confluence 集成
使用 PlantUML 宏：
```
{plantuml}
@startuml
actor User
User -> System : request
@enduml
{plantuml}
```

#### Sphinx 集成
```rst
.. uml::
   
   @startuml
   class User {
       +name: String
   }
   @enduml
```

## 最佳实践

### 1. 代码组织

#### 使用包含文件
```plantuml
' common.puml
@startuml
!define ENTITY class
!define SERVICE rectangle
@enduml

' main.puml
@startuml
!include common.puml

ENTITY User {
    +name: String
}

SERVICE UserService {
    +findUser(): User
}
@enduml
```

#### 分离样式和内容
```plantuml
' styles.puml
@startuml
skinparam class {
    BackgroundColor LightBlue
    BorderColor Navy
}
@enduml

' diagram.puml
@startuml
!include styles.puml

class User
class Order
User --> Order
@enduml
```

### 2. 命名规范

#### 清晰的图表标题
```plantuml
@startuml
title 用户管理系统 - 类图
'或者
!title 订单处理流程 - 时序图
@enduml
```

#### 有意义的元素名称
```plantuml
@startuml
' 好的命名
class UserAccount
class OrderManagementService
interface PaymentProcessor

' 避免的命名
class A
class Helper
interface I1
@enduml
```

### 3. 图表复杂度控制

#### 使用包分组
```plantuml
@startuml
package "Domain Layer" {
    class User
    class Order
}

package "Service Layer" {
    class UserService
    class OrderService
}

package "Repository Layer" {
    interface UserRepository
    interface OrderRepository
}
@enduml
```

#### 分层展示
```plantuml
@startuml
!define LAYER(name) package name <<Layer>>

LAYER("Presentation") {
    class Controller
}

LAYER("Business") {
    class Service
}

LAYER("Data") {
    class Repository
}
@enduml
```

### 4. 版本控制

#### Git 忽略配置
```gitignore
# PlantUML 生成的图片
*.png
*.svg
*.pdf

# 但保留源文件
!*.puml
```

#### 文件组织
```
/docs
  /architecture
    /diagrams
      /source          # .puml 源文件
      /generated       # 生成的图片
    /plantuml
      common.puml      # 公共定义
      styles.puml      # 样式定义
```

## 高级技巧

### 1. 动态包含
```plantuml
@startuml
!if %getenv("ENVIRONMENT")=="production"
    !include production.puml
!else
    !include development.puml
!endif
@enduml
```

### 2. 条件渲染
```plantuml
@startuml
!$SHOW_DETAILS = %true()

class User {
    +name: String
    !if $SHOW_DETAILS
    +email: String
    +phone: String
    !endif
}
@enduml
```

### 3. 函数定义
```plantuml
@startuml
!function ENTITY($name)
class $name <<Entity>> {
}
!endfunction

!function SERVICE($name)
class $name <<Service>> {
}
!endfunction

ENTITY(User)
SERVICE(UserService)
@enduml
```

## 常见问题解决

### Q: 图片生成失败？
A: 检查语法错误，确保 Java 环境正确安装。

### Q: 中文显示乱码？
A: 使用 UTF-8 编码保存文件，设置字体：
```plantuml
@startuml
skinparam defaultFontName "Microsoft YaHei"
@enduml
```

### Q: 图表布局不理想？
A: 使用布局指令：
```plantuml
@startuml
!define DIRECTION top to bottom direction
' 或者
left to right direction
@enduml
```

### Q: 性能问题？
A: 避免过于复杂的图表，分解为多个小图。

---

📍 **下一步**: 学习 [Structurizr DSL](../structurizr/README.md) 来处理更大规模的架构建模