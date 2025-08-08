# Structurizr - 架构即代码

Structurizr 是专门为 C4 模型设计的架构建模工具，支持"架构即代码"的理念，让架构文档与代码同步演进，是现代架构建模的优秀实践。

## 核心特色

### 1. 架构即代码
- 使用 DSL 或编程语言定义架构
- 版本控制友好的文本格式
- 自动生成可视化图表
- 支持持续集成/部署

### 2. C4 模型原生支持
- 完整实现 C4 模型四个层次
- 自动生成不同层级视图
- 一致的视觉风格
- 智能布局算法

### 3. 多种交互方式
- **Structurizr DSL**: 文本描述语言
- **客户端库**: Java、.NET、Python 等
- **Web 界面**: 在线编辑和查看
- **CLI 工具**: 命令行操作

## Structurizr DSL

### 基础语法

#### 工作空间定义
```structurizr
workspace "电商平台" "在线购物和订单管理系统" {
    model {
        # 定义模型元素
    }
    
    views {
        # 定义视图
    }
    
    configuration {
        # 配置选项
    }
}
```

#### 人员和软件系统
```structurizr
workspace "电商系统" {
    model {
        # 人员
        customer = person "顾客" "使用电商平台购物的用户"
        admin = person "管理员" "管理商品和订单的后台用户"
        
        # 软件系统
        ecommerce = softwareSystem "电商平台" "在线购物和订单管理系统" {
            # 容器定义
        }
        
        # 外部系统
        paymentGateway = softwareSystem "支付网关" "第三方支付服务"
        emailService = softwareSystem "邮件服务" "邮件通知服务"
        
        # 关系定义
        customer -> ecommerce "浏览商品，下单购买"
        admin -> ecommerce "管理商品和订单"
        ecommerce -> paymentGateway "处理支付"
        ecommerce -> emailService "发送通知邮件"
    }
}
```

#### 容器和组件
```structurizr
ecommerce = softwareSystem "电商平台" {
    # 容器层
    webApp = container "Web应用" "React单页应用" "React" {
        # 组件层
        productCatalog = component "商品目录" "展示商品列表和详情"
        shoppingCart = component "购物车" "管理购物车商品"
        orderProcess = component "订单流程" "处理订单创建和支付"
    }
    
    mobileApp = container "移动应用" "移动端应用" "React Native"
    
    apiGateway = container "API网关" "统一入口" "Kong" {
        gateway = component "网关组件" "路由和认证"
        rateLimit = component "限流组件" "API访问控制"
    }
    
    userService = container "用户服务" "用户管理微服务" "Node.js" {
        userController = component "用户控制器" "处理用户相关请求"
        userRepository = component "用户仓储" "用户数据访问"
    }
    
    orderService = container "订单服务" "订单管理微服务" "Java Spring Boot" {
        orderController = component "订单控制器" "处理订单请求"
        orderDomain = component "订单领域模型" "订单业务逻辑"
        orderRepository = component "订单仓储" "订单数据访问"
    }
    
    database = container "数据库" "业务数据存储" "PostgreSQL"
    cache = container "缓存" "缓存热点数据" "Redis"
}
```

#### 关系和交互
```structurizr
# 容器间关系
webApp -> apiGateway "调用API" "HTTPS"
mobileApp -> apiGateway "调用API" "HTTPS"
apiGateway -> userService "用户相关请求" "HTTP"
apiGateway -> orderService "订单相关请求" "HTTP"
userService -> database "读写用户数据" "TCP"
orderService -> database "读写订单数据" "TCP"
orderService -> cache "缓存订单数据" "TCP"

# 组件间关系
webApp.productCatalog -> apiGateway.gateway "获取商品信息"
webApp.shoppingCart -> apiGateway.gateway "管理购物车"
webApp.orderProcess -> apiGateway.gateway "创建订单"

apiGateway.gateway -> userService.userController "用户请求"
apiGateway.gateway -> orderService.orderController "订单请求"

userService.userController -> userService.userRepository "数据访问"
orderService.orderController -> orderService.orderDomain "业务逻辑"
orderService.orderDomain -> orderService.orderRepository "数据访问"
```

### 视图定义

#### 系统上下文视图
```structurizr
views {
    systemContext ecommerce "SystemContext" {
        include *
        autoLayout
        title "电商平台 - 系统上下文图"
        description "显示电商平台与用户和外部系统的关系"
    }
}
```

#### 容器视图
```structurizr
views {
    container ecommerce "Containers" {
        include *
        autoLayout
        title "电商平台 - 容器图"
        description "显示电商平台的高层技术架构"
    }
}
```

#### 组件视图
```structurizr
views {
    component apiGateway "APIGatewayComponents" {
        include *
        autoLayout lr
        title "API网关 - 组件图"
        description "显示API网关的内部组件结构"
    }
    
    component userService "UserServiceComponents" {
        include *
        autoLayout tb
        title "用户服务 - 组件图"
    }
    
    component orderService "OrderServiceComponents" {
        include *
        autoLayout tb
        title "订单服务 - 组件图"
    }
}
```

#### 动态视图
```structurizr
views {
    dynamic ecommerce "OrderCreation" "订单创建流程" {
        customer -> ecommerce.webApp "1. 提交订单"
        ecommerce.webApp -> ecommerce.apiGateway "2. 调用订单API"
        ecommerce.apiGateway -> ecommerce.orderService "3. 创建订单请求"
        ecommerce.orderService -> ecommerce.database "4. 保存订单数据"
        ecommerce.orderService -> paymentGateway "5. 处理支付"
        paymentGateway -> ecommerce.orderService "6. 支付结果"
        ecommerce.orderService -> emailService "7. 发送确认邮件"
        autoLayout
    }
}
```

#### 部署视图
```structurizr
views {
    deployment ecommerce "Production" "生产环境" {
        deploymentNode "CDN" {
            deploymentNode "CloudFlare" {
                containerInstance ecommerce.webApp
            }
        }
        
        deploymentNode "Kubernetes集群" {
            deploymentNode "Web层" {
                deploymentNode "Pod" "" "Docker" {
                    containerInstance ecommerce.apiGateway
                }
            }
            
            deploymentNode "服务层" {
                deploymentNode "用户服务Pod" "" "Docker" {
                    containerInstance ecommerce.userService
                }
                deploymentNode "订单服务Pod" "" "Docker" {
                    containerInstance ecommerce.orderService
                }
            }
        }
        
        deploymentNode "数据层" {
            deploymentNode "PostgreSQL集群" {
                containerInstance ecommerce.database
            }
            deploymentNode "Redis集群" {
                containerInstance ecommerce.cache
            }
        }
        
        autoLayout
    }
}
```

### 样式和主题

#### 自定义样式
```structurizr
views {
    styles {
        element "Person" {
            color #ffffff
            background #08427b
            fontSize 22
            shape Person
        }
        
        element "Software System" {
            background #1168bd
            color #ffffff
        }
        
        element "Container" {
            background #438dd5
            color #ffffff
        }
        
        element "Component" {
            background #85bbf0
            color #000000
        }
        
        element "Database" {
            shape Cylinder
            background #438dd5
            color #ffffff
        }
        
        element "Cache" {
            shape Cylinder
            background #ff6b35
            color #ffffff
        }
        
        relationship "Relationship" {
            routing Orthogonal
        }
    }
}
```

#### 使用预定义主题
```structurizr
views {
    theme default
    # 或者使用其他主题
    # theme https://static.structurizr.com/themes/amazon-web-services-2020.04.30/theme.json
}
```

## Java 客户端

### 项目设置

#### Maven 依赖
```xml
<dependency>
    <groupId>com.structurizr</groupId>
    <artifactId>structurizr-core</artifactId>
    <version>1.21.0</version>
</dependency>
<dependency>
    <groupId>com.structurizr</groupId>
    <artifactId>structurizr-client</artifactId>
    <version>1.21.0</version>
</dependency>
```

### 基础代码示例

#### 创建模型
```java
public class ECommerceArchitecture {
    
    public static void main(String[] args) throws Exception {
        // 创建工作空间
        Workspace workspace = new Workspace("电商平台", "在线购物和订单管理系统");
        Model model = workspace.getModel();
        
        // 定义人员
        Person customer = model.addPerson("顾客", "使用电商平台购物的用户");
        Person admin = model.addPerson("管理员", "管理商品和订单的后台用户");
        
        // 定义软件系统
        SoftwareSystem ecommerce = model.addSoftwareSystem("电商平台", "在线购物和订单管理系统");
        SoftwareSystem paymentGateway = model.addSoftwareSystem("支付网关", "第三方支付服务");
        SoftwareSystem emailService = model.addSoftwareSystem("邮件服务", "邮件通知服务");
        
        // 定义关系
        customer.uses(ecommerce, "浏览商品，下单购买");
        admin.uses(ecommerce, "管理商品和订单");
        ecommerce.uses(paymentGateway, "处理支付");
        ecommerce.uses(emailService, "发送通知邮件");
        
        // 定义容器
        Container webApp = ecommerce.addContainer("Web应用", "React单页应用", "React");
        Container mobileApp = ecommerce.addContainer("移动应用", "移动端应用", "React Native");
        Container apiGateway = ecommerce.addContainer("API网关", "统一入口", "Kong");
        Container userService = ecommerce.addContainer("用户服务", "用户管理微服务", "Node.js");
        Container orderService = ecommerce.addContainer("订单服务", "订单管理微服务", "Java Spring Boot");
        Container database = ecommerce.addContainer("数据库", "业务数据存储", "PostgreSQL");
        Container cache = ecommerce.addContainer("缓存", "缓存热点数据", "Redis");
        
        // 标记数据库
        database.addTags("Database");
        cache.addTags("Cache");
        
        // 定义容器关系
        customer.uses(webApp, "使用", "HTTPS");
        customer.uses(mobileApp, "使用", "HTTPS");
        admin.uses(webApp, "管理", "HTTPS");
        
        webApp.uses(apiGateway, "调用API", "HTTPS");
        mobileApp.uses(apiGateway, "调用API", "HTTPS");
        apiGateway.uses(userService, "用户相关请求", "HTTP");
        apiGateway.uses(orderService, "订单相关请求", "HTTP");
        userService.uses(database, "读写用户数据", "TCP");
        orderService.uses(database, "读写订单数据", "TCP");
        orderService.uses(cache, "缓存订单数据", "TCP");
        orderService.uses(paymentGateway, "处理支付", "HTTPS");
        orderService.uses(emailService, "发送通知", "SMTP");
        
        // 定义组件
        defineUserServiceComponents(userService, database);
        defineOrderServiceComponents(orderService, database, cache, paymentGateway, emailService);
        
        // 创建视图
        createViews(workspace, model, ecommerce, userService, orderService);
        
        // 上传到 Structurizr
        uploadToStructurizr(workspace);
    }
    
    private static void defineUserServiceComponents(Container userService, Container database) {
        Component userController = userService.addComponent("用户控制器", 
            "处理用户相关HTTP请求", "Spring MVC Controller");
        Component userDomain = userService.addComponent("用户领域模型", 
            "用户业务逻辑", "Domain Model");
        Component userRepository = userService.addComponent("用户仓储", 
            "用户数据访问", "Spring Data JPA");
        
        userController.uses(userDomain, "使用");
        userDomain.uses(userRepository, "使用");
        userRepository.uses(database, "读写数据", "TCP");
    }
    
    private static void defineOrderServiceComponents(Container orderService, 
            Container database, Container cache, 
            SoftwareSystem paymentGateway, SoftwareSystem emailService) {
        
        Component orderController = orderService.addComponent("订单控制器", 
            "处理订单相关HTTP请求", "Spring MVC Controller");
        Component orderDomain = orderService.addComponent("订单领域模型", 
            "订单业务逻辑", "Domain Model");
        Component orderRepository = orderService.addComponent("订单仓储", 
            "订单数据访问", "Spring Data JPA");
        Component paymentService = orderService.addComponent("支付服务", 
            "处理支付逻辑", "Spring Service");
        Component notificationService = orderService.addComponent("通知服务", 
            "发送通知", "Spring Service");
        
        orderController.uses(orderDomain, "使用");
        orderDomain.uses(orderRepository, "使用");
        orderDomain.uses(paymentService, "使用");
        orderDomain.uses(notificationService, "使用");
        orderRepository.uses(database, "读写数据", "TCP");
        orderRepository.uses(cache, "缓存数据", "TCP");
        paymentService.uses(paymentGateway, "调用支付接口", "HTTPS");
        notificationService.uses(emailService, "发送邮件", "SMTP");
    }
    
    private static void createViews(Workspace workspace, Model model, 
            SoftwareSystem ecommerce, Container userService, Container orderService) {
        
        ViewSet views = workspace.getViews();
        
        // 系统上下文视图
        SystemContextView contextView = views.createSystemContextView(ecommerce, 
            "SystemContext", "电商平台系统上下文图");
        contextView.addAllSoftwareSystems();
        contextView.addAllPeople();
        contextView.setAutomaticLayout(true);
        
        // 容器视图
        ContainerView containerView = views.createContainerView(ecommerce, 
            "Containers", "电商平台容器图");
        containerView.addAllSoftwareSystems();
        containerView.addAllPeople();
        containerView.addAllContainers();
        containerView.setAutomaticLayout(true);
        
        // 组件视图
        ComponentView userComponentView = views.createComponentView(userService, 
            "UserServiceComponents", "用户服务组件图");
        userComponentView.addAllContainers();
        userComponentView.addAllComponents();
        userComponentView.setAutomaticLayout(true);
        
        ComponentView orderComponentView = views.createComponentView(orderService, 
            "OrderServiceComponents", "订单服务组件图");
        orderComponentView.addAllContainers();
        orderComponentView.addAllComponents();
        orderComponentView.setAutomaticLayout(true);
        
        // 动态视图
        DynamicView dynamicView = views.createDynamicView(ecommerce, 
            "OrderCreation", "订单创建流程");
        dynamicView.add(model.getPersonWithName("顾客"), 
            ecommerce.getContainerWithName("Web应用"), "提交订单");
        dynamicView.add(ecommerce.getContainerWithName("Web应用"), 
            ecommerce.getContainerWithName("API网关"), "调用订单API");
        dynamicView.add(ecommerce.getContainerWithName("API网关"), 
            ecommerce.getContainerWithName("订单服务"), "创建订单");
        dynamicView.setAutomaticLayout(true);
        
        // 样式
        Styles styles = views.getConfiguration().getStyles();
        
        styles.addElementStyle(Tags.PERSON).width(550).height(550)
            .color("#ffffff").backgroundColor("#08427b").shape(Shape.Person).fontSize(22);
        styles.addElementStyle(Tags.SOFTWARE_SYSTEM)
            .backgroundColor("#1168bd").color("#ffffff");
        styles.addElementStyle(Tags.CONTAINER)
            .backgroundColor("#438dd5").color("#ffffff");
        styles.addElementStyle(Tags.COMPONENT)
            .backgroundColor("#85bbf0").color("#000000");
        styles.addElementStyle("Database")
            .shape(Shape.Cylinder).backgroundColor("#438dd5").color("#ffffff");
        styles.addElementStyle("Cache")
            .shape(Shape.Cylinder).backgroundColor("#ff6b35").color("#ffffff");
    }
    
    private static void uploadToStructurizr(Workspace workspace) throws Exception {
        StructurizrClient structurizrClient = new StructurizrClient("key", "secret");
        structurizrClient.putWorkspace(12345, workspace);
    }
}
```

## CLI 工具

### 安装和配置

#### 下载 CLI
```bash
# 下载最新版本
curl -L -o structurizr-cli.zip https://github.com/structurizr/cli/releases/latest/download/structurizr-cli.zip

# 解压
unzip structurizr-cli.zip

# 添加到PATH
export PATH=$PATH:/path/to/structurizr-cli
```

#### 基本命令
```bash
# 验证DSL语法
structurizr-cli validate -workspace workspace.dsl

# 导出为JSON
structurizr-cli export -workspace workspace.dsl -format json

# 生成图片
structurizr-cli export -workspace workspace.dsl -format plantuml
structurizr-cli export -workspace workspace.dsl -format mermaid

# 推送到Structurizr
structurizr-cli push -workspace workspace.dsl -id 12345 -key xxx -secret xxx

# 从Structurizr拉取
structurizr-cli pull -id 12345 -key xxx -secret xxx
```

### 与 CI/CD 集成

#### GitHub Actions 示例
```yaml
name: Architecture Documentation
on:
  push:
    paths:
      - 'docs/architecture/**'

jobs:
  generate-diagrams:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Structurizr CLI
        run: |
          curl -L -o structurizr-cli.zip https://github.com/structurizr/cli/releases/latest/download/structurizr-cli.zip
          unzip structurizr-cli.zip
          chmod +x structurizr-cli.sh
          
      - name: Validate DSL
        run: |
          ./structurizr-cli.sh validate -workspace docs/architecture/workspace.dsl
          
      - name: Export diagrams
        run: |
          ./structurizr-cli.sh export -workspace docs/architecture/workspace.dsl -format plantuml -output docs/diagrams/
          
      - name: Push to Structurizr
        if: github.ref == 'refs/heads/main'
        run: |
          ./structurizr-cli.sh push -workspace docs/architecture/workspace.dsl -id ${{ secrets.STRUCTURIZR_WORKSPACE_ID }} -key ${{ secrets.STRUCTURIZR_API_KEY }} -secret ${{ secrets.STRUCTURIZR_API_SECRET }}
```

#### GitLab CI 示例
```yaml
stages:
  - validate
  - export
  - deploy

variables:
  STRUCTURIZR_CLI_VERSION: "1.30.0"

before_script:
  - curl -L -o structurizr-cli.zip https://github.com/structurizr/cli/releases/download/v${STRUCTURIZR_CLI_VERSION}/structurizr-cli.zip
  - unzip structurizr-cli.zip
  - chmod +x structurizr-cli.sh

validate-architecture:
  stage: validate
  script:
    - ./structurizr-cli.sh validate -workspace docs/architecture/workspace.dsl

export-diagrams:
  stage: export
  script:
    - ./structurizr-cli.sh export -workspace docs/architecture/workspace.dsl -format plantuml -output docs/diagrams/
  artifacts:
    paths:
      - docs/diagrams/
    expire_in: 1 week

deploy-to-structurizr:
  stage: deploy
  script:
    - ./structurizr-cli.sh push -workspace docs/architecture/workspace.dsl -id $STRUCTURIZR_WORKSPACE_ID -key $STRUCTURIZR_API_KEY -secret $STRUCTURIZR_API_SECRET
  only:
    - main
```

## 最佳实践

### 1. 项目组织

#### 目录结构
```
/docs/architecture/
├── workspace.dsl                 # 主工作空间文件
├── model/                        # 模型定义
│   ├── people.dsl               # 人员定义
│   ├── systems.dsl              # 系统定义
│   └── containers/              # 容器定义
│       ├── web-app.dsl
│       ├── api-gateway.dsl
│       └── services.dsl
├── views/                       # 视图定义
│   ├── context.dsl
│   ├── containers.dsl
│   ├── components.dsl
│   └── deployment.dsl
├── styles/                      # 样式定义
│   └── theme.dsl
└── generated/                   # 生成的图片
    ├── plantuml/
    └── images/
```

#### 模块化DSL
```structurizr
# workspace.dsl
workspace "电商平台" {
    model {
        !include model/people.dsl
        !include model/systems.dsl
        !include model/containers/web-app.dsl
        !include model/containers/api-gateway.dsl
        !include model/containers/services.dsl
    }
    
    views {
        !include views/context.dsl
        !include views/containers.dsl
        !include views/components.dsl
        !include views/deployment.dsl
        
        !include styles/theme.dsl
    }
}

# model/people.dsl
customer = person "顾客" "使用电商平台购物的用户"
admin = person "管理员" "管理商品和订单的后台用户"

# model/systems.dsl
ecommerce = softwareSystem "电商平台" "在线购物和订单管理系统"
paymentGateway = softwareSystem "支付网关" "第三方支付服务"
emailService = softwareSystem "邮件服务" "邮件通知服务"
```

### 2. 命名约定

#### 清晰的标识符
```structurizr
# ✅ 好的命名
userManagementService = container "用户管理服务"
orderProcessingService = container "订单处理服务"
customerSupportPortal = container "客服支持门户"

# ❌ 不好的命名
service1 = container "Service 1"
app = container "App"
db = container "DB"
```

#### 标签使用
```structurizr
# 按技术栈分类
webApp = container "Web应用" {
    tags "Frontend,React"
}
apiService = container "API服务" {
    tags "Backend,Java,SpringBoot"
}
database = container "数据库" {
    tags "Database,PostgreSQL"
}

# 按业务域分类
userService = container "用户服务" {
    tags "UserDomain,Microservice"
}
orderService = container "订单服务" {
    tags "OrderDomain,Microservice"
}
```

### 3. 文档一致性

#### 自动化检查
```bash
#!/bin/bash
# validate-architecture.sh

echo "验证架构文档..."

# 检查DSL语法
structurizr-cli validate -workspace docs/architecture/workspace.dsl
if [ $? -ne 0 ]; then
    echo "DSL语法错误"
    exit 1
fi

# 检查必需的视图
required_views=("SystemContext" "Containers" "Components")
for view in "${required_views[@]}"; do
    if ! grep -q "$view" docs/architecture/workspace.dsl; then
        echo "缺少必需的视图: $view"
        exit 1
    fi
done

# 检查标签一致性
if ! grep -q "Database" docs/architecture/workspace.dsl; then
    echo "数据库组件未正确标记"
    exit 1
fi

echo "架构文档验证通过"
```

#### 版本控制集成
```bash
# Git pre-commit hook
#!/bin/bash
if [ -f docs/architecture/workspace.dsl ]; then
    ./scripts/validate-architecture.sh
    if [ $? -ne 0 ]; then
        echo "架构文档验证失败，提交中止"
        exit 1
    fi
fi
```

### 4. 团队协作

#### 协作工作流
```mermaid
flowchart TD
    A[架构师创建主工作空间] --> B[团队成员fork仓库]
    B --> C[在分支中修改DSL]
    C --> D[本地验证DSL]
    D --> E[提交Pull Request]
    E --> F[代码评审]
    F --> G{评审通过?}
    G -->|是| H[合并到主分支]
    G -->|否| C
    H --> I[自动部署到Structurizr]
    I --> J[通知团队更新]
```

#### 评审清单
- [ ] DSL 语法正确
- [ ] 模型完整性
- [ ] 视图覆盖度
- [ ] 命名一致性
- [ ] 文档同步

## 与其他工具集成

### PlantUML 集成
```bash
# 导出为PlantUML
structurizr-cli export -workspace workspace.dsl -format plantuml

# 生成PNG图片
plantuml *.puml
```

### Confluence 集成
```bash
# 导出为图片
structurizr-cli export -workspace workspace.dsl -format png

# 自动上传到Confluence
confluence-cli upload-page --space ARCH --title "系统架构" --file architecture.html
```

### 文档生成器集成
```yaml
# MkDocs 配置
site_name: 架构文档
nav:
  - 首页: index.md
  - 架构图: 
    - 系统上下文: diagrams/SystemContext.md
    - 容器图: diagrams/Containers.md
    - 组件图: diagrams/Components.md

plugins:
  - structurizr:
      workspace: docs/architecture/workspace.dsl
      output: docs/diagrams/
```

## 故障排除

### 常见问题

#### Q: DSL 语法错误如何调试？
**A**: 使用 CLI 验证功能：
```bash
structurizr-cli validate -workspace workspace.dsl -verbose
```

#### Q: 图表布局不理想？
**A**: 尝试不同的布局选项：
```structurizr
views {
    container ecommerce {
        autoLayout lr  # 左右布局
        # 或 autoLayout tb  # 上下布局
        # 或手动指定位置
    }
}
```

#### Q: 如何调试上传问题？
**A**: 检查API密钥和网络连接：
```bash
structurizr-cli push -workspace workspace.dsl -id 12345 -key xxx -secret xxx -verbose
```

#### Q: 大型模型性能问题？
**A**: 
- 使用模块化DSL分割文件
- 减少不必要的关系
- 使用适当的视图过滤

---

📍 **下一步**: 学习 [TOGAF 企业架构框架](../../theory/06-enterprise/togaf/README.md) 来处理企业级架构治理