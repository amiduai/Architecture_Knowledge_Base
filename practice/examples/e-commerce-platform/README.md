# 电商平台 - 企业级架构示例

## 项目概述

这是一个企业级电商平台的完整架构设计示例，展示了从单体应用到微服务架构演进的完整过程，以及如何使用 LLM 辅助进行复杂系统的架构设计。

### 业务背景
- **项目类型**: B2C电商平台
- **业务规模**: 支持千万级用户，日订单量10万+
- **核心业务**: 商品销售、订单处理、支付结算、物流配送
- **技术挑战**: 高并发、分布式事务、数据一致性、系统可靠性

## LLM 辅助架构演进过程

### 阶段一：单体应用分析

**向 LLM 提问**：
```
我有一个传统的单体电商应用，包含以下模块：
- 用户管理（注册、登录、个人信息）
- 商品管理（分类、详情、库存）
- 订单管理（购物车、下单、支付）
- 物流管理（配送、跟踪）
- 营销管理（优惠券、活动）

现在面临性能瓶颈和团队协作问题，请帮我设计微服务拆分方案。
要求考虑：数据一致性、服务边界、团队组织结构。
```

### 阶段二：微服务架构设计

**LLM 分析结果**：

#### 服务拆分策略
1. **按业务域拆分**: 遵循DDD原则，识别有界上下文
2. **数据隔离**: 每个服务独立数据库
3. **团队对齐**: 服务边界与团队边界一致
4. **渐进式拆分**: 优先拆分变化频繁的模块

## 最终架构设计

### 1. 系统上下文图

```mermaid
graph TB
    %% 用户群体
    CUSTOMER[消费者用户]
    MERCHANT[商户用户]
    ADMIN[平台管理员]
    
    %% 核心系统
    ECOMMERCE[电商平台系统]
    
    %% 外部系统
    PAYMENT[支付网关<br/>支付宝/微信/银联]
    LOGISTICS[物流系统<br/>顺丰/圆通/韵达]
    BANK[银行系统<br/>资金清算]
    SMS[短信服务<br/>验证码/通知]
    EMAIL[邮件服务<br/>订单通知]
    OSS[对象存储<br/>商品图片/视频]
    CDN[CDN服务<br/>静态资源加速]
    ERP[商户ERP<br/>库存同步]
    CRM[客服系统<br/>售后服务]
    BI[数据平台<br/>业务分析]
    RISK[风控系统<br/>反欺诈]
    PUSH[推送服务<br/>App消息推送]
    
    %% 连接关系
    CUSTOMER --> ECOMMERCE
    MERCHANT --> ECOMMERCE
    ADMIN --> ECOMMERCE
    
    ECOMMERCE --> PAYMENT
    ECOMMERCE --> LOGISTICS
    ECOMMERCE --> BANK
    ECOMMERCE --> SMS
    ECOMMERCE --> EMAIL
    ECOMMERCE --> OSS
    ECOMMERCE --> CDN
    ECOMMERCE --> ERP
    ECOMMERCE --> CRM
    ECOMMERCE --> BI
    ECOMMERCE --> RISK
    ECOMMERCE --> PUSH
    
    %% 样式定义
    style ECOMMERCE fill:#1168bd,color:#ffffff
    style CUSTOMER fill:#08427b,color:#ffffff
    style MERCHANT fill:#08427b,color:#ffffff
    style ADMIN fill:#08427b,color:#ffffff
```

### 2. 微服务架构图

```mermaid
graph TB
    subgraph "前端应用层"
        CUSTOMER_APP[用户App<br/>React Native]
        CUSTOMER_WEB[用户Web<br/>Next.js]
        MERCHANT_WEB[商户后台<br/>Vue.js]
        ADMIN_WEB[管理后台<br/>React]
        H5[H5页面<br/>营销活动]
    end
    
    subgraph "网关层"
        API_GATEWAY[API网关<br/>Kong/Zuul]
        WEB_GATEWAY[Web网关<br/>Nginx]
        CDN_GATEWAY[CDN网关<br/>CloudFlare]
    end
    
    subgraph "基础服务层"
        AUTH_SVC[认证授权服务<br/>OAuth2/JWT]
        CONFIG_SVC[配置中心<br/>Apollo/Nacos]
        REGISTRY_SVC[服务注册<br/>Eureka/Consul]
        GATEWAY_SVC[网关服务<br/>Spring Cloud Gateway]
    end
    
    subgraph "核心业务服务"
        subgraph "用户域"
            USER_SVC[用户服务<br/>Java Spring Boot]
            PROFILE_SVC[档案服务<br/>Java Spring Boot]
            AUTH_CORE[认证核心<br/>Java Spring Boot]
        end
        
        subgraph "商品域"
            PRODUCT_SVC[商品服务<br/>Go Gin]
            CATALOG_SVC[分类服务<br/>Go Gin]
            INVENTORY_SVC[库存服务<br/>Java Spring Boot]
            SEARCH_SVC[搜索服务<br/>Go Gin]
        end
        
        subgraph "交易域"
            CART_SVC[购物车服务<br/>Node.js Express]
            ORDER_SVC[订单服务<br/>Java Spring Boot]
            PAYMENT_SVC[支付服务<br/>Java Spring Boot]
            PROMOTION_SVC[营销服务<br/>Java Spring Boot]
        end
        
        subgraph "履约域"
            LOGISTICS_SVC[物流服务<br/>Python FastAPI]
            WAREHOUSE_SVC[仓储服务<br/>Java Spring Boot]
            DELIVERY_SVC[配送服务<br/>Python FastAPI]
        end
    end
    
    subgraph "支撑服务层"
        NOTIFICATION_SVC[通知服务<br/>Python FastAPI]
        MESSAGE_SVC[消息服务<br/>Go Gin]
        FILE_SVC[文件服务<br/>Go Gin]
        RISK_SVC[风控服务<br/>Python FastAPI]
        ANALYTICS_SVC[数据分析<br/>Python Spark]
        RECOMMENDATION_SVC[推荐服务<br/>Python ML]
    end
    
    subgraph "数据存储层"
        subgraph "关系型数据库"
            USER_DB[(用户数据库<br/>PostgreSQL)]
            ORDER_DB[(订单数据库<br/>MySQL)]
            PRODUCT_DB[(商品数据库<br/>MySQL)]
            PAYMENT_DB[(支付数据库<br/>MySQL)]
        end
        
        subgraph "NoSQL数据库"
            CART_REDIS[(购物车<br/>Redis)]
            SESSION_REDIS[(会话<br/>Redis)]
            SEARCH_ES[(搜索引擎<br/>Elasticsearch)]
            LOG_ES[(日志存储<br/>Elasticsearch)]
            PRODUCT_MONGO[(商品详情<br/>MongoDB)]
        end
        
        subgraph "消息队列"
            ORDER_MQ[订单消息队列<br/>RocketMQ]
            PAYMENT_MQ[支付消息队列<br/>RocketMQ]
            LOGISTICS_MQ[物流消息队列<br/>RocketMQ]
            NOTIFICATION_MQ[通知消息队列<br/>Apache Kafka]
        end
        
        subgraph "分布式存储"
            OBJECT_STORAGE[对象存储<br/>MinIO/S3]
            FILE_STORAGE[文件系统<br/>HDFS/GlusterFS]
        end
    end
    
    %% 连接关系
    CUSTOMER_APP --> API_GATEWAY
    CUSTOMER_WEB --> WEB_GATEWAY
    MERCHANT_WEB --> API_GATEWAY
    ADMIN_WEB --> API_GATEWAY
    H5 --> CDN_GATEWAY
    
    API_GATEWAY --> AUTH_SVC
    API_GATEWAY --> USER_SVC
    API_GATEWAY --> PRODUCT_SVC
    API_GATEWAY --> ORDER_SVC
    API_GATEWAY --> CART_SVC
    
    %% 服务间调用
    ORDER_SVC --> USER_SVC
    ORDER_SVC --> PRODUCT_SVC
    ORDER_SVC --> INVENTORY_SVC
    ORDER_SVC --> PAYMENT_SVC
    ORDER_SVC --> PROMOTION_SVC
    
    PAYMENT_SVC --> RISK_SVC
    ORDER_SVC --> LOGISTICS_SVC
    LOGISTICS_SVC --> WAREHOUSE_SVC
    LOGISTICS_SVC --> DELIVERY_SVC
    
    %% 数据库连接
    USER_SVC --> USER_DB
    ORDER_SVC --> ORDER_DB
    PRODUCT_SVC --> PRODUCT_DB
    PAYMENT_SVC --> PAYMENT_DB
    
    CART_SVC --> CART_REDIS
    AUTH_SVC --> SESSION_REDIS
    SEARCH_SVC --> SEARCH_ES
    PRODUCT_SVC --> PRODUCT_MONGO
    
    %% 消息队列连接
    ORDER_SVC --> ORDER_MQ
    PAYMENT_SVC --> PAYMENT_MQ
    LOGISTICS_SVC --> LOGISTICS_MQ
    NOTIFICATION_SVC --> NOTIFICATION_MQ
    
    %% 文件存储连接
    FILE_SVC --> OBJECT_STORAGE
    PRODUCT_SVC --> OBJECT_STORAGE
```

### 3. 核心业务流程 - 下单支付流程

```mermaid
sequenceDiagram
    participant C as 客户
    participant APP as 客户端App
    participant GW as API网关
    participant AUTH as 认证服务
    participant CART as 购物车服务
    participant ORDER as 订单服务
    participant PRODUCT as 商品服务
    participant INVENTORY as 库存服务
    participant PROMOTION as 营销服务
    participant PAYMENT as 支付服务
    participant RISK as 风控服务
    participant LOGISTICS as 物流服务
    participant MQ as 消息队列
    participant NOTIFY as 通知服务
    
    %% 1. 加入购物车
    Note over C,NOTIFY: 购物车操作阶段
    C->>APP: 1. 浏览商品页面
    C->>APP: 2. 点击加入购物车
    APP->>GW: 3. POST /cart/items
    GW->>AUTH: 4. 验证用户身份
    AUTH-->>GW: 5. 身份验证通过
    GW->>CART: 6. 添加商品到购物车
    CART->>PRODUCT: 7. 验证商品信息
    PRODUCT-->>CART: 8. 返回商品详情
    CART->>INVENTORY: 9. 检查库存状态
    INVENTORY-->>CART: 10. 库存充足
    CART-->>APP: 11. 添加成功
    APP-->>C: 12. 显示购物车更新
    
    %% 2. 结算下单
    Note over C,NOTIFY: 订单创建阶段
    C->>APP: 13. 进入购物车页面
    C->>APP: 14. 点击结算
    APP->>GW: 15. POST /orders/checkout
    GW->>ORDER: 16. 开始下单流程
    
    %% 库存锁定
    ORDER->>INVENTORY: 17. 锁定商品库存
    INVENTORY-->>ORDER: 18. 库存锁定成功
    
    %% 优惠计算
    ORDER->>PROMOTION: 19. 计算优惠金额
    PROMOTION-->>ORDER: 20. 返回优惠详情
    
    %% 风控检查
    ORDER->>RISK: 21. 风险评估
    RISK-->>ORDER: 22. 风险检查通过
    
    %% 创建订单
    ORDER->>ORDER: 23. 生成订单记录
    ORDER-->>APP: 24. 返回订单信息
    APP-->>C: 25. 显示订单确认页
    
    %% 3. 支付处理
    Note over C,NOTIFY: 支付处理阶段
    C->>APP: 26. 选择支付方式
    C->>APP: 27. 确认支付
    APP->>GW: 28. POST /payments
    GW->>PAYMENT: 29. 发起支付请求
    
    %% 支付风控
    PAYMENT->>RISK: 30. 支付风控检查
    RISK-->>PAYMENT: 31. 风控检查通过
    
    %% 调用第三方支付
    PAYMENT->>PAYMENT: 32. 调用支付网关
    Note over PAYMENT: 与第三方支付系统交互
    PAYMENT-->>APP: 33. 返回支付结果
    APP-->>C: 34. 显示支付页面
    
    %% 支付成功回调
    Note over C,NOTIFY: 支付回调处理
    PAYMENT->>MQ: 35. 发布支付成功事件
    
    par 并行处理支付后续操作
        MQ->>ORDER: 36a. 更新订单状态
        ORDER->>ORDER: 37a. 订单状态改为已支付
        and
        MQ->>INVENTORY: 36b. 扣减库存
        INVENTORY->>INVENTORY: 37b. 正式扣减库存
        and
        MQ->>LOGISTICS: 36c. 创建物流订单
        LOGISTICS->>LOGISTICS: 37c. 生成配送任务
        and
        MQ->>NOTIFY: 36d. 发送支付通知
        NOTIFY->>NOTIFY: 37d. 发送短信/邮件
    end
    
    %% 4. 异常处理
    Note over C,NOTIFY: 异常情况处理
    alt 库存不足
        INVENTORY-->>ORDER: 库存不足
        ORDER-->>APP: 返回库存不足错误
        APP-->>C: 提示库存不足
    else 支付失败
        PAYMENT-->>APP: 支付失败
        APP-->>C: 显示支付失败
        PAYMENT->>MQ: 发布支付失败事件
        MQ->>INVENTORY: 释放锁定库存
        MQ->>ORDER: 更新订单状态为支付失败
    else 风控拦截
        RISK-->>ORDER: 风险等级过高
        ORDER-->>APP: 订单被风控拦截
        APP-->>C: 提示需要人工审核
    end
    
    %% 5. 最终确认
    Note over C,NOTIFY: 订单完成确认
    NOTIFY-->>C: 48. 发送订单确认短信
    APP->>APP: 49. 跳转到订单详情页
    APP-->>C: 50. 显示下单成功
```

### 4. 数据架构设计

```mermaid
erDiagram
    %% 用户域
    USER {
        bigint user_id PK "用户ID"
        varchar mobile UK "手机号"
        varchar email UK "邮箱"
        varchar password_hash "密码哈希"
        varchar nickname "昵称"
        varchar avatar_url "头像"
        tinyint status "状态"
        tinyint user_type "用户类型"
        datetime created_at "创建时间"
        datetime updated_at "更新时间"
    }
    
    USER_ADDRESS {
        bigint address_id PK "地址ID"
        bigint user_id FK "用户ID"
        varchar receiver_name "收货人"
        varchar receiver_phone "收货电话"
        varchar province "省份"
        varchar city "城市"
        varchar district "区县"
        varchar detail_address "详细地址"
        varchar postal_code "邮编"
        tinyint is_default "是否默认"
        datetime created_at "创建时间"
    }
    
    %% 商品域
    CATEGORY {
        int category_id PK "分类ID"
        varchar name "分类名称"
        varchar code "分类编码"
        int parent_id "父分类ID"
        varchar icon_url "图标"
        int sort_order "排序"
        tinyint status "状态"
        datetime created_at "创建时间"
    }
    
    BRAND {
        int brand_id PK "品牌ID"
        varchar name "品牌名称"
        varchar logo_url "品牌Logo"
        varchar description "品牌描述"
        tinyint status "状态"
        datetime created_at "创建时间"
    }
    
    PRODUCT {
        bigint product_id PK "商品ID"
        varchar name "商品名称"
        varchar subtitle "副标题"
        int category_id FK "分类ID"
        int brand_id FK "品牌ID"
        varchar main_image "主图"
        json detail_images "详情图"
        text description "商品描述"
        json attributes "商品属性"
        decimal market_price "市场价"
        decimal sale_price "销售价"
        int stock "库存数量"
        int sales "销量"
        decimal weight "重量"
        varchar status "状态"
        datetime created_at "创建时间"
        datetime updated_at "更新时间"
    }
    
    PRODUCT_SKU {
        bigint sku_id PK "SKU ID"
        bigint product_id FK "商品ID"
        varchar sku_code UK "SKU编码"
        varchar name "SKU名称"
        json spec_values "规格值"
        decimal price "价格"
        int stock "库存"
        varchar status "状态"
        datetime created_at "创建时间"
    }
    
    %% 交易域
    SHOPPING_CART {
        bigint cart_id PK "购物车ID"
        bigint user_id FK "用户ID"
        bigint sku_id FK "SKU ID"
        int quantity "数量"
        datetime added_time "添加时间"
        datetime updated_time "更新时间"
    }
    
    ORDER_MAIN {
        bigint order_id PK "订单ID"
        varchar order_no UK "订单号"
        bigint user_id FK "用户ID"
        decimal total_amount "总金额"
        decimal discount_amount "优惠金额"
        decimal freight_amount "运费"
        decimal payment_amount "实付金额"
        varchar payment_method "支付方式"
        tinyint order_status "订单状态"
        tinyint payment_status "支付状态"
        tinyint delivery_status "配送状态"
        json receiver_info "收货信息"
        text remark "备注"
        datetime order_time "下单时间"
        datetime payment_time "支付时间"
        datetime delivery_time "发货时间"
        datetime finish_time "完成时间"
        datetime created_at "创建时间"
        datetime updated_at "更新时间"
    }
    
    ORDER_ITEM {
        bigint item_id PK "订单项ID"
        bigint order_id FK "订单ID"
        bigint product_id FK "商品ID"
        bigint sku_id FK "SKU ID"
        varchar product_name "商品名称"
        varchar sku_name "SKU名称"
        varchar product_image "商品图片"
        decimal unit_price "单价"
        int quantity "数量"
        decimal total_price "小计"
        json product_snapshot "商品快照"
        datetime created_at "创建时间"
    }
    
    %% 支付域
    PAYMENT_ORDER {
        bigint payment_id PK "支付ID"
        varchar payment_no UK "支付单号"
        bigint order_id FK "订单ID"
        bigint user_id FK "用户ID"
        decimal amount "支付金额"
        varchar payment_method "支付方式"
        varchar payment_channel "支付渠道"
        varchar third_party_no "第三方单号"
        tinyint status "支付状态"
        datetime payment_time "支付时间"
        datetime created_at "创建时间"
        datetime updated_at "更新时间"
    }
    
    REFUND_ORDER {
        bigint refund_id PK "退款ID"
        varchar refund_no UK "退款单号"
        bigint payment_id FK "支付ID"
        bigint order_id FK "订单ID"
        decimal refund_amount "退款金额"
        varchar refund_reason "退款原因"
        tinyint status "退款状态"
        datetime apply_time "申请时间"
        datetime refund_time "退款时间"
        datetime created_at "创建时间"
    }
    
    %% 营销域
    COUPON {
        bigint coupon_id PK "优惠券ID"
        varchar name "优惠券名称"
        varchar code "优惠券代码"
        tinyint type "类型"
        decimal threshold "使用门槛"
        decimal discount "优惠金额"
        datetime start_time "开始时间"
        datetime end_time "结束时间"
        int total_count "总发放量"
        int used_count "已使用量"
        tinyint status "状态"
        datetime created_at "创建时间"
    }
    
    USER_COUPON {
        bigint user_coupon_id PK "用户优惠券ID"
        bigint user_id FK "用户ID"
        bigint coupon_id FK "优惠券ID"
        bigint order_id FK "使用订单ID"
        tinyint status "状态"
        datetime received_time "领取时间"
        datetime used_time "使用时间"
        datetime created_at "创建时间"
    }
    
    %% 物流域
    LOGISTICS_ORDER {
        bigint logistics_id PK "物流ID"
        varchar logistics_no UK "物流单号"
        bigint order_id FK "订单ID"
        varchar logistics_company "物流公司"
        varchar tracking_no "运单号"
        json sender_info "发件人信息"
        json receiver_info "收件人信息"
        decimal freight "运费"
        tinyint status "物流状态"
        datetime shipped_time "发货时间"
        datetime delivered_time "签收时间"
        datetime created_at "创建时间"
        datetime updated_at "更新时间"
    }
    
    LOGISTICS_TRACK {
        bigint track_id PK "轨迹ID"
        bigint logistics_id FK "物流ID"
        varchar location "所在地"
        varchar description "描述"
        datetime track_time "轨迹时间"
        datetime created_at "创建时间"
    }
    
    %% 关系定义
    USER ||--o{ USER_ADDRESS : "拥有地址"
    USER ||--o{ SHOPPING_CART : "购物车"
    USER ||--o{ ORDER_MAIN : "下单"
    USER ||--o{ USER_COUPON : "持有优惠券"
    
    CATEGORY ||--o{ CATEGORY : "父子分类"
    CATEGORY ||--o{ PRODUCT : "商品分类"
    BRAND ||--o{ PRODUCT : "品牌商品"
    PRODUCT ||--o{ PRODUCT_SKU : "商品SKU"
    PRODUCT_SKU ||--o{ SHOPPING_CART : "购物车商品"
    PRODUCT_SKU ||--o{ ORDER_ITEM : "订单商品"
    
    ORDER_MAIN ||--o{ ORDER_ITEM : "订单项"
    ORDER_MAIN ||--o{ PAYMENT_ORDER : "支付"
    ORDER_MAIN ||--o{ LOGISTICS_ORDER : "物流"
    ORDER_MAIN ||--o| USER_COUPON : "使用优惠券"
    
    PAYMENT_ORDER ||--o{ REFUND_ORDER : "退款"
    
    COUPON ||--o{ USER_COUPON : "用户领取"
    
    LOGISTICS_ORDER ||--o{ LOGISTICS_TRACK : "物流轨迹"
```

### 5. 部署架构设计

```mermaid
graph TB
    subgraph "Internet"
        INTERNET[互联网用户]
    end
    
    subgraph "CDN层"
        CDN_GLOBAL[全球CDN节点<br/>静态资源分发]
    end
    
    subgraph "负载均衡层"
        LB_L4[L4负载均衡<br/>LVS/F5]
        LB_L7[L7负载均衡<br/>Nginx/HAProxy]
    end
    
    subgraph "网关层"
        API_GW_CLUSTER[API网关集群<br/>Kong/Zuul]
        WEB_GW_CLUSTER[Web网关集群<br/>Nginx]
    end
    
    subgraph "Kubernetes生产集群"
        subgraph "用户服务集群"
            USER_CLUSTER[用户服务Pod集群<br/>3个实例]
            AUTH_CLUSTER[认证服务Pod集群<br/>3个实例]
        end
        
        subgraph "商品服务集群"
            PRODUCT_CLUSTER[商品服务Pod集群<br/>5个实例]
            SEARCH_CLUSTER[搜索服务Pod集群<br/>3个实例]
            INVENTORY_CLUSTER[库存服务Pod集群<br/>5个实例]
        end
        
        subgraph "交易服务集群"
            ORDER_CLUSTER[订单服务Pod集群<br/>8个实例]
            PAYMENT_CLUSTER[支付服务Pod集群<br/>5个实例]
            CART_CLUSTER[购物车服务Pod集群<br/>3个实例]
        end
        
        subgraph "履约服务集群"
            LOGISTICS_CLUSTER[物流服务Pod集群<br/>3个实例]
            WAREHOUSE_CLUSTER[仓储服务Pod集群<br/>2个实例]
        end
    end
    
    subgraph "数据库集群"
        subgraph "用户数据库集群"
            USER_DB_MASTER[用户数据库主库<br/>PostgreSQL]
            USER_DB_SLAVE1[用户数据库从库1<br/>PostgreSQL]
            USER_DB_SLAVE2[用户数据库从库2<br/>PostgreSQL]
        end
        
        subgraph "商品数据库集群"
            PRODUCT_DB_MASTER[商品数据库主库<br/>MySQL]
            PRODUCT_DB_SLAVE1[商品数据库从库1<br/>MySQL]
            PRODUCT_DB_SLAVE2[商品数据库从库2<br/>MySQL]
        end
        
        subgraph "订单数据库集群"
            ORDER_DB_SHARD1[订单分片1<br/>MySQL]
            ORDER_DB_SHARD2[订单分片2<br/>MySQL]
            ORDER_DB_SHARD3[订单分片3<br/>MySQL]
            ORDER_DB_SHARD4[订单分片4<br/>MySQL]
        end
        
        subgraph "支付数据库集群"
            PAYMENT_DB_MASTER[支付数据库主库<br/>MySQL]
            PAYMENT_DB_SLAVE[支付数据库从库<br/>MySQL]
        end
    end
    
    subgraph "缓存集群"
        REDIS_CLUSTER[Redis集群<br/>6主6从]
        MEMCACHED_CLUSTER[Memcached集群<br/>商品缓存]
    end
    
    subgraph "搜索引擎集群"
        ES_CLUSTER[Elasticsearch集群<br/>3主3从]
    end
    
    subgraph "消息队列集群"
        ROCKETMQ_CLUSTER[RocketMQ集群<br/>3个Broker]
        KAFKA_CLUSTER[Kafka集群<br/>3个Broker]
    end
    
    subgraph "对象存储集群"
        OBJECT_STORAGE_CLUSTER[MinIO集群<br/>分布式存储]
    end
    
    subgraph "监控运维系统"
        PROMETHEUS[Prometheus<br/>监控数据采集]
        GRAFANA[Grafana<br/>监控数据展示]
        JAEGER[Jaeger<br/>分布式链路追踪]
        ELK_CLUSTER[ELK集群<br/>日志分析]
        ALERTMANAGER[AlertManager<br/>告警管理]
    end
    
    subgraph "外部服务"
        PAYMENT_THIRD[第三方支付<br/>支付宝/微信]
        LOGISTICS_THIRD[第三方物流<br/>顺丰/圆通]
        SMS_THIRD[短信服务<br/>阿里云SMS]
        EMAIL_THIRD[邮件服务<br/>SendGrid]
        OSS_THIRD[云存储<br/>阿里云OSS]
    end
    
    %% 网络流量路径
    INTERNET --> CDN_GLOBAL
    CDN_GLOBAL --> LB_L4
    LB_L4 --> LB_L7
    LB_L7 --> API_GW_CLUSTER
    LB_L7 --> WEB_GW_CLUSTER
    
    API_GW_CLUSTER --> USER_CLUSTER
    API_GW_CLUSTER --> PRODUCT_CLUSTER
    API_GW_CLUSTER --> ORDER_CLUSTER
    API_GW_CLUSTER --> PAYMENT_CLUSTER
    
    %% 服务间调用
    ORDER_CLUSTER --> USER_CLUSTER
    ORDER_CLUSTER --> PRODUCT_CLUSTER
    ORDER_CLUSTER --> INVENTORY_CLUSTER
    ORDER_CLUSTER --> PAYMENT_CLUSTER
    ORDER_CLUSTER --> LOGISTICS_CLUSTER
    
    %% 数据库连接
    USER_CLUSTER --> USER_DB_MASTER
    USER_CLUSTER --> USER_DB_SLAVE1
    
    PRODUCT_CLUSTER --> PRODUCT_DB_MASTER
    SEARCH_CLUSTER --> PRODUCT_DB_SLAVE1
    
    ORDER_CLUSTER --> ORDER_DB_SHARD1
    ORDER_CLUSTER --> ORDER_DB_SHARD2
    ORDER_CLUSTER --> ORDER_DB_SHARD3
    ORDER_CLUSTER --> ORDER_DB_SHARD4
    
    PAYMENT_CLUSTER --> PAYMENT_DB_MASTER
    
    %% 缓存连接
    USER_CLUSTER --> REDIS_CLUSTER
    PRODUCT_CLUSTER --> REDIS_CLUSTER
    PRODUCT_CLUSTER --> MEMCACHED_CLUSTER
    ORDER_CLUSTER --> REDIS_CLUSTER
    CART_CLUSTER --> REDIS_CLUSTER
    
    %% 搜索引擎连接
    SEARCH_CLUSTER --> ES_CLUSTER
    
    %% 消息队列连接
    ORDER_CLUSTER --> ROCKETMQ_CLUSTER
    PAYMENT_CLUSTER --> ROCKETMQ_CLUSTER
    LOGISTICS_CLUSTER --> ROCKETMQ_CLUSTER
    
    %% 对象存储连接
    PRODUCT_CLUSTER --> OBJECT_STORAGE_CLUSTER
    
    %% 外部服务连接
    PAYMENT_CLUSTER --> PAYMENT_THIRD
    LOGISTICS_CLUSTER --> LOGISTICS_THIRD
    USER_CLUSTER --> SMS_THIRD
    ORDER_CLUSTER --> EMAIL_THIRD
    PRODUCT_CLUSTER --> OSS_THIRD
    
    %% 监控连接
    USER_CLUSTER -.-> PROMETHEUS
    PRODUCT_CLUSTER -.-> PROMETHEUS
    ORDER_CLUSTER -.-> PROMETHEUS
    PAYMENT_CLUSTER -.-> PROMETHEUS
    
    PROMETHEUS --> GRAFANA
    PROMETHEUS --> ALERTMANAGER
    
    USER_CLUSTER -.-> JAEGER
    ORDER_CLUSTER -.-> JAEGER
    PAYMENT_CLUSTER -.-> JAEGER
    
    USER_CLUSTER -.-> ELK_CLUSTER
    ORDER_CLUSTER -.-> ELK_CLUSTER
    PAYMENT_CLUSTER -.-> ELK_CLUSTER
```

## 关键技术决策

### 1. 分布式事务处理

**问题**: 订单创建涉及多个服务（库存、支付、物流），如何保证数据一致性？

**LLM 建议的解决方案**:

#### Saga 模式实现
```mermaid
flowchart TD
    START[开始下单] --> LOCK_INVENTORY[锁定库存]
    LOCK_INVENTORY --> CREATE_ORDER[创建订单]
    CREATE_ORDER --> PROCESS_PAYMENT[处理支付]
    PROCESS_PAYMENT --> CREATE_LOGISTICS[创建物流订单]
    CREATE_LOGISTICS --> SUCCESS[订单成功]
    
    LOCK_INVENTORY -->|失败| CANCEL_ORDER[取消订单]
    CREATE_ORDER -->|失败| UNLOCK_INVENTORY[释放库存]
    PROCESS_PAYMENT -->|失败| CANCEL_ORDER_PAYMENT[取消订单并释放库存]
    CREATE_LOGISTICS -->|失败| REFUND_PAYMENT[退款并释放库存]
    
    CANCEL_ORDER --> END[结束]
    UNLOCK_INVENTORY --> END
    CANCEL_ORDER_PAYMENT --> END
    REFUND_PAYMENT --> END
    SUCCESS --> END
```

### 2. 分库分表策略

**订单表分片策略**:
- **分库**: 按 user_id 哈希分 16 个库
- **分表**: 按 order_time 月份分表
- **路由算法**: hash(user_id) % 16

**商品表分片策略**:
- **分库**: 按 category_id 分库（热门类目独立）
- **分表**: 按 product_id 哈希分表
- **读写分离**: 1主2从，读库承载查询压力

### 3. 缓存架构设计

**多级缓存策略**:

```mermaid
graph TD
    USER[用户请求] --> L1[L1: CDN缓存<br/>静态资源]
    L1 --> L2[L2: Nginx缓存<br/>页面片段]
    L2 --> L3[L3: Redis缓存<br/>热点数据]
    L3 --> L4[L4: 应用缓存<br/>本地缓存]
    L4 --> DB[数据库]
    
    style L1 fill:#e3f2fd
    style L2 fill:#e8f5e8
    style L3 fill:#fff3e0
    style L4 fill:#fce4ec
```

**缓存更新策略**:
- **商品信息**: Cache-Aside 模式，TTL=1小时
- **库存数据**: Write-Behind 模式，异步批量更新
- **用户会话**: Write-Through 模式，实时更新
- **购物车**: TTL=7天，活跃用户永不过期

### 4. 性能优化策略

**数据库优化**:
- **连接池**: HikariCP，最大连接数=50
- **读写分离**: 写主库，读从库（2:8比例）
- **慢查询**: 超过100ms记录，定期优化
- **索引策略**: 复合索引，覆盖常用查询

**服务优化**:
- **异步处理**: 非核心业务异步化
- **熔断降级**: Hystrix 实现服务保护
- **限流**: Redis + Lua 实现分布式限流
- **预热**: 应用启动时预加载热点数据

## 运维监控体系

### 关键性能指标（KPI）

**业务指标**:
- 订单成功率 > 99.5%
- 支付成功率 > 99.9%
- 用户响应时间 < 200ms
- 系统可用性 > 99.99%

**技术指标**:
- API P95响应时间 < 100ms
- 数据库连接池使用率 < 80%
- 缓存命中率 > 95%
- 消息队列积压 < 1000条

### 告警规则

```yaml
# Prometheus 告警规则示例
groups:
  - name: business_alerts
    rules:
      - alert: OrderSuccessRateLow
        expr: rate(order_success_total[5m]) / rate(order_total[5m]) < 0.995
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "订单成功率过低"
          
      - alert: PaymentFailureHigh
        expr: rate(payment_failure_total[5m]) > 10
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "支付失败率异常"
          
  - name: infrastructure_alerts
    rules:
      - alert: DatabaseConnectionHigh
        expr: db_connections_active / db_connections_max > 0.8
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "数据库连接数过高"
```

## 项目总结

### 成功经验

1. **LLM 辅助设计**: 大幅提升架构设计效率，特别是在复杂业务场景分析方面
2. **领域驱动设计**: 按业务域拆分服务，边界清晰，团队协作效率高
3. **渐进式演进**: 从单体到微服务的平滑迁移，降低了技术风险
4. **数据驱动决策**: 通过监控数据持续优化架构和性能

### 挑战与应对

1. **分布式复杂性**: 
   - 挑战: 服务间调用复杂，故障定位困难
   - 应对: 引入链路追踪，建立完善的监控体系

2. **数据一致性**: 
   - 挑战: 分布式事务处理复杂
   - 应对: 采用 Saga 模式，最终一致性设计

3. **团队协作**: 
   - 挑战: 微服务增加了团队协作复杂度
   - 应对: 建立服务治理规范，API 契约测试

### 可复用架构模式

1. **CQRS + 事件溯源**: 在订单域实现，提升查询性能
2. **API 网关模式**: 统一入口，横切关注点处理
3. **断路器模式**: 服务间调用保护，提升系统稳定性
4. **多级缓存**: 显著提升系统响应性能

---

**相关资源**：
- [LLM 辅助建模流程](../../workflows/llm-assisted-modeling.md)
- [需求到架构转换](../../workflows/requirement-to-arch.md)
- [团队协作指南](../../workflows/collaboration-guide.md)
