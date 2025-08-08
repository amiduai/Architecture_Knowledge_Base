# 物联网系统 - 边缘计算架构示例

## 项目概述

这是一个智能制造场景下的物联网系统架构设计示例，展示了边缘计算、实时数据处理、设备管理等关键技术的现代化建模方法。

### 业务背景
- **应用场景**: 智能工厂设备监控与管理
- **设备规模**: 10000+ 传感器设备，100+ 生产线
- **数据特点**: 海量实时数据，毫秒级响应要求
- **核心价值**: 提升生产效率，预防设备故障，优化能耗

## LLM 辅助设计过程

### 第一阶段：场景分析

**向 LLM 提问**：
```
我需要设计一个智能工厂的物联网系统，包含以下需求：

设备层面：
- 10000+ 温度、压力、振动传感器
- 100+ 工业摄像头
- 50+ 机器人控制器
- 20+ 生产线控制系统

业务需求：
- 实时监控设备状态
- 异常告警（3秒内响应）
- 设备维护预测
- 生产数据分析
- 远程设备控制

技术约束：
- 网络带宽有限
- 对延迟敏感
- 需要离线工作能力
- 数据安全要求高

请帮我设计一个边缘-云协同的架构方案。
```

**LLM 分析结果**：
- **架构模式**: 边缘计算 + 云端协同
- **数据处理**: 边缘实时 + 云端批量
- **核心挑战**: 海量数据、实时性、可靠性、安全性

## 架构设计方案

### 1. 系统上下文图

```mermaid
graph TB
    %% 用户群体
    OPERATOR[生产操作员]
    MANAGER[生产经理]
    ENGINEER[设备工程师]
    ADMIN[系统管理员]
    
    %% 核心系统
    IOT_SYSTEM[智能制造IoT平台]
    
    %% 外部系统
    ERP[企业ERP系统<br/>生产计划管理]
    MES[制造执行系统<br/>生产过程控制]
    SCADA[SCADA系统<br/>工业监控]
    CMMS[设备维护系统<br/>维护管理]
    QMS[质量管理系统<br/>质量控制]
    CLOUD[公有云服务<br/>AI/大数据分析]
    MOBILE[移动端应用<br/>移动监控]
    THIRD_PARTY[第三方服务<br/>设备厂商API]
    NOTIFICATION[通知服务<br/>邮件/短信/钉钉]
    
    %% 设备层
    subgraph "工厂设备层"
        SENSORS[传感器设备<br/>温度/压力/振动]
        CAMERAS[工业摄像头<br/>视觉检测]
        ROBOTS[机器人控制器<br/>自动化设备]
        PLC[PLC控制器<br/>生产线控制]
        GATEWAYS[边缘网关<br/>数据采集]
    end
    
    %% 连接关系
    OPERATOR --> IOT_SYSTEM
    MANAGER --> IOT_SYSTEM
    ENGINEER --> IOT_SYSTEM
    ADMIN --> IOT_SYSTEM
    
    IOT_SYSTEM --> ERP
    IOT_SYSTEM --> MES
    IOT_SYSTEM --> SCADA
    IOT_SYSTEM --> CMMS
    IOT_SYSTEM --> QMS
    IOT_SYSTEM --> CLOUD
    IOT_SYSTEM --> MOBILE
    IOT_SYSTEM --> THIRD_PARTY
    IOT_SYSTEM --> NOTIFICATION
    
    SENSORS --> GATEWAYS
    CAMERAS --> GATEWAYS
    ROBOTS --> GATEWAYS
    PLC --> GATEWAYS
    GATEWAYS --> IOT_SYSTEM
    
    %% 样式定义
    style IOT_SYSTEM fill:#1168bd,color:#ffffff
    style OPERATOR fill:#08427b,color:#ffffff
    style MANAGER fill:#08427b,color:#ffffff
    style ENGINEER fill:#08427b,color:#ffffff
    style ADMIN fill:#08427b,color:#ffffff
```

### 2. 边缘-云协同架构

```mermaid
graph TB
    subgraph "设备层 (Device Layer)"
        subgraph "传感器设备"
            TEMP_SENSOR[温度传感器<br/>Modbus TCP]
            PRESSURE_SENSOR[压力传感器<br/>Modbus RTU]
            VIBRATION_SENSOR[振动传感器<br/>4-20mA]
            FLOW_SENSOR[流量传感器<br/>HART]
        end
        
        subgraph "视觉设备"
            CAMERA1[工业摄像头1<br/>RTSP Stream]
            CAMERA2[工业摄像头2<br/>RTSP Stream]
            LASER_SCANNER[激光扫描仪<br/>Ethernet/IP]
        end
        
        subgraph "控制设备"
            PLC1[PLC控制器1<br/>Ethernet/IP]
            PLC2[PLC控制器2<br/>Profinet]
            ROBOT_CTRL[机器人控制器<br/>OPC UA]
            SERVO_DRIVE[伺服驱动器<br/>EtherCAT]
        end
    end
    
    subgraph "边缘层 (Edge Layer)"
        subgraph "边缘网关集群"
            EDGE_GATEWAY1[边缘网关1<br/>Intel NUC/ARM<br/>协议转换+数据采集]
            EDGE_GATEWAY2[边缘网关2<br/>Intel NUC/ARM<br/>协议转换+数据采集]
            EDGE_GATEWAY3[边缘网关3<br/>Intel NUC/ARM<br/>协议转换+数据采集]
        end
        
        subgraph "边缘计算节点"
            EDGE_COMPUTE1[边缘计算节点1<br/>NVIDIA Jetson<br/>AI推理+实时分析]
            EDGE_COMPUTE2[边缘计算节点2<br/>NVIDIA Jetson<br/>AI推理+实时分析]
            EDGE_STORAGE[边缘存储<br/>InfluxDB + MinIO<br/>时序数据+文件存储]
        end
        
        subgraph "边缘服务"
            EDGE_BROKER[边缘消息代理<br/>Eclipse Mosquitto<br/>MQTT Broker]
            EDGE_RULES[边缘规则引擎<br/>Node-RED<br/>实时告警规则]
            EDGE_AI[边缘AI服务<br/>TensorFlow Lite<br/>异常检测模型]
        end
    end
    
    subgraph "云端层 (Cloud Layer)"
        subgraph "接入服务"
            IOT_HUB[IoT Hub<br/>Azure IoT Hub<br/>设备连接管理]
            API_GATEWAY[API网关<br/>Kong/Zuul<br/>统一接入]
            PROTOCOL_ADAPTER[协议适配器<br/>MQTT/CoAP/HTTP<br/>多协议支持]
        end
        
        subgraph "核心服务"
            DEVICE_MGT[设备管理服务<br/>Spring Boot<br/>设备生命周期]
            DATA_INGESTION[数据接入服务<br/>Apache Kafka<br/>海量数据接入]
            STREAM_PROCESSING[流数据处理<br/>Apache Flink<br/>实时数据分析]
            BATCH_PROCESSING[批数据处理<br/>Apache Spark<br/>历史数据分析]
            RULE_ENGINE[规则引擎<br/>Drools<br/>复杂事件处理]
            AI_PLATFORM[AI平台<br/>TensorFlow<br/>机器学习模型]
        end
        
        subgraph "业务服务"
            MONITORING_SVC[监控服务<br/>实时监控面板]
            ALERT_SVC[告警服务<br/>多渠道告警]
            MAINTENANCE_SVC[维护服务<br/>预测性维护]
            ANALYTICS_SVC[分析服务<br/>数据分析报表]
            CONTROL_SVC[控制服务<br/>远程设备控制]
        end
        
        subgraph "数据存储"
            TIMESERIES_DB[(时序数据库<br/>InfluxDB Cluster)]
            RELATIONAL_DB[(关系数据库<br/>PostgreSQL)]
            DOCUMENT_DB[(文档数据库<br/>MongoDB)]
            DATA_LAKE[(数据湖<br/>HDFS + Spark)]
            CACHE[(缓存<br/>Redis Cluster)]
        end
        
        subgraph "AI/ML平台"
            MODEL_TRAINING[模型训练<br/>Kubeflow]
            MODEL_SERVING[模型服务<br/>TensorFlow Serving]
            FEATURE_STORE[特征存储<br/>Feast]
            ML_PIPELINE[ML流水线<br/>MLflow]
        end
    end
    
    subgraph "应用层 (Application Layer)"
        WEB_PORTAL[Web管理门户<br/>React + D3.js]
        MOBILE_APP[移动应用<br/>React Native]
        HMI[人机界面<br/>SCADA客户端]
        BI_DASHBOARD[BI仪表板<br/>Grafana + Tableau]
    end
    
    %% 设备到边缘连接
    TEMP_SENSOR --> EDGE_GATEWAY1
    PRESSURE_SENSOR --> EDGE_GATEWAY1
    VIBRATION_SENSOR --> EDGE_GATEWAY2
    FLOW_SENSOR --> EDGE_GATEWAY2
    
    CAMERA1 --> EDGE_COMPUTE1
    CAMERA2 --> EDGE_COMPUTE2
    LASER_SCANNER --> EDGE_COMPUTE1
    
    PLC1 --> EDGE_GATEWAY1
    PLC2 --> EDGE_GATEWAY2
    ROBOT_CTRL --> EDGE_GATEWAY3
    SERVO_DRIVE --> EDGE_GATEWAY3
    
    %% 边缘内部连接
    EDGE_GATEWAY1 --> EDGE_BROKER
    EDGE_GATEWAY2 --> EDGE_BROKER
    EDGE_GATEWAY3 --> EDGE_BROKER
    
    EDGE_BROKER --> EDGE_RULES
    EDGE_BROKER --> EDGE_STORAGE
    
    EDGE_COMPUTE1 --> EDGE_AI
    EDGE_COMPUTE2 --> EDGE_AI
    EDGE_AI --> EDGE_RULES
    
    %% 边缘到云端连接
    EDGE_BROKER --> IOT_HUB
    EDGE_STORAGE --> DATA_INGESTION
    EDGE_RULES --> ALERT_SVC
    
    %% 云端内部连接
    IOT_HUB --> PROTOCOL_ADAPTER
    PROTOCOL_ADAPTER --> API_GATEWAY
    API_GATEWAY --> DEVICE_MGT
    API_GATEWAY --> DATA_INGESTION
    
    DATA_INGESTION --> STREAM_PROCESSING
    DATA_INGESTION --> BATCH_PROCESSING
    
    STREAM_PROCESSING --> RULE_ENGINE
    STREAM_PROCESSING --> TIMESERIES_DB
    BATCH_PROCESSING --> DATA_LAKE
    
    RULE_ENGINE --> ALERT_SVC
    
    DEVICE_MGT --> RELATIONAL_DB
    MONITORING_SVC --> TIMESERIES_DB
    ANALYTICS_SVC --> DATA_LAKE
    MAINTENANCE_SVC --> ML_PIPELINE
    
    %% AI/ML连接
    DATA_LAKE --> MODEL_TRAINING
    MODEL_TRAINING --> MODEL_SERVING
    MODEL_SERVING --> AI_PLATFORM
    AI_PLATFORM --> MAINTENANCE_SVC
    
    %% 应用层连接
    WEB_PORTAL --> API_GATEWAY
    MOBILE_APP --> API_GATEWAY
    HMI --> MONITORING_SVC
    BI_DASHBOARD --> ANALYTICS_SVC
```

### 3. 数据流处理流程

```mermaid
sequenceDiagram
    participant D as 设备传感器
    participant EG as 边缘网关
    participant EB as 边缘Broker
    participant ER as 边缘规则引擎
    participant ES as 边缘存储
    participant EA as 边缘AI
    participant IH as IoT Hub
    participant SP as 流处理
    participant RE as 云端规则引擎
    participant DB as 时序数据库
    participant AS as 告警服务
    participant MS as 监控服务
    participant ML as ML平台
    
    %% 数据采集阶段
    Note over D,ML: 数据采集与边缘处理
    loop 每秒采集
        D->>EG: 1. 发送传感器数据<br/>温度: 85°C
        EG->>EG: 2. 协议转换<br/>Modbus -> JSON
        EG->>EB: 3. 发布到MQTT主题<br/>topic: /factory/line1/temp
    end
    
    %% 边缘实时处理
    EB->>ER: 4. 触发边缘规则
    ER->>ER: 5. 检查阈值规则<br/>if temp > 80°C
    
    alt 超过阈值
        ER->>AS: 6. 发送即时告警<br/>温度异常: 85°C
        AS-->>MS: 7. 推送告警通知
    end
    
    %% 边缘数据存储
    EB->>ES: 8. 存储到边缘时序库<br/>InfluxDB
    
    %% 边缘AI推理
    opt AI推理处理
        EB->>EA: 9. 数据送入AI模型
        EA->>EA: 10. 异常检测推理<br/>TensorFlow Lite
        EA->>ER: 11. 返回异常概率<br/>0.85 (异常)
        ER->>AS: 12. 发送AI告警<br/>设备异常概率85%
    end
    
    %% 数据上云
    Note over D,ML: 数据上云与云端处理
    EB->>IH: 13. 批量上传数据<br/>每5分钟聚合
    IH->>SP: 14. 流数据处理<br/>Apache Flink
    
    %% 云端复杂分析
    SP->>SP: 15. 数据清洗与聚合<br/>计算5分钟均值
    SP->>RE: 16. 触发云端规则
    RE->>RE: 17. 复杂事件处理<br/>多设备关联分析
    
    opt 发现趋势异常
        RE->>AS: 18. 发送趋势告警<br/>生产线效率下降
    end
    
    %% 数据持久化
    SP->>DB: 19. 存储处理后数据<br/>InfluxDB Cluster
    
    %% 机器学习处理
    par 机器学习流水线
        DB->>ML: 20a. 训练数据获取
        ML->>ML: 21a. 模型训练与更新<br/>预测性维护模型
        and
        SP->>ML: 20b. 实时特征计算
        ML->>ML: 21b. 在线推理<br/>设备剩余寿命预测
        ML->>AS: 22b. 维护建议<br/>建议30天内维护
    end
    
    %% 控制反馈
    Note over D,ML: 控制指令下发
    opt 远程控制
        MS->>IH: 23. 下发控制指令<br/>降低设备转速
        IH->>EB: 24. 指令传递到边缘
        EB->>EG: 25. 发送到设备网关
        EG->>D: 26. 执行控制指令<br/>调整设备参数
        D-->>EG: 27. 反馈执行结果
        EG-->>MS: 28. 控制结果确认
    end
    
    %% 异常处理
    Note over D,ML: 异常情况处理
    alt 网络断开
        EB->>ES: 边缘离线运行
        ES->>ER: 本地规则处理
        ER->>ER: 离线告警缓存
        Note over EB,ER: 网络恢复后同步数据
    else 设备故障
        D->>EG: 设备离线信号
        EG->>ER: 触发设备离线规则
        ER->>AS: 发送设备故障告警
        AS->>MS: 推送维护工单
    end
```

### 4. 设备管理数据模型

```mermaid
erDiagram
    %% 设备基础信息
    DEVICE {
        varchar device_id PK "设备唯一标识"
        varchar device_name "设备名称"
        varchar device_type "设备类型"
        varchar manufacturer "制造商"
        varchar model "设备型号"
        varchar serial_number UK "序列号"
        varchar firmware_version "固件版本"
        json configuration "设备配置"
        varchar location "安装位置"
        varchar production_line "所属生产线"
        tinyint status "设备状态"
        datetime install_date "安装日期"
        datetime last_maintenance "最后维护时间"
        datetime created_at "创建时间"
        datetime updated_at "更新时间"
    }
    
    DEVICE_TYPE {
        varchar type_id PK "设备类型ID"
        varchar type_name "类型名称"
        varchar category "设备分类"
        json default_config "默认配置"
        json telemetry_schema "遥测数据模式"
        json command_schema "控制指令模式"
        text description "类型描述"
        datetime created_at "创建时间"
    }
    
    %% 生产线和区域
    PRODUCTION_LINE {
        varchar line_id PK "生产线ID"
        varchar line_name "生产线名称"
        varchar workshop "车间"
        varchar factory "工厂"
        tinyint status "运行状态"
        json process_flow "工艺流程"
        int capacity "产能"
        datetime created_at "创建时间"
    }
    
    DEVICE_GROUP {
        varchar group_id PK "设备组ID"
        varchar group_name "设备组名称"
        varchar group_type "组类型"
        text description "组描述"
        json group_config "组配置"
        datetime created_at "创建时间"
    }
    
    DEVICE_GROUP_MEMBER {
        varchar group_id FK "设备组ID"
        varchar device_id FK "设备ID"
        datetime joined_at "加入时间"
    }
    
    %% 遥测数据
    DEVICE_TELEMETRY {
        varchar telemetry_id PK "遥测记录ID"
        varchar device_id FK "设备ID"
        varchar metric_name "指标名称"
        varchar metric_type "指标类型"
        decimal value "数值"
        varchar unit "单位"
        json tags "标签"
        datetime timestamp "时间戳"
        datetime created_at "创建时间"
    }
    
    DEVICE_ALARM {
        varchar alarm_id PK "告警ID"
        varchar device_id FK "设备ID"
        varchar alarm_type "告警类型"
        varchar severity "严重程度"
        varchar title "告警标题"
        text description "告警描述"
        json context_data "上下文数据"
        tinyint status "告警状态"
        datetime alarm_time "告警时间"
        datetime ack_time "确认时间"
        datetime resolved_time "解决时间"
        varchar ack_user "确认用户"
        text resolution "解决方案"
        datetime created_at "创建时间"
    }
    
    %% 控制指令
    DEVICE_COMMAND {
        varchar command_id PK "指令ID"
        varchar device_id FK "设备ID"
        varchar command_name "指令名称"
        json parameters "指令参数"
        varchar operator "操作员"
        tinyint status "执行状态"
        datetime issued_at "下发时间"
        datetime executed_at "执行时间"
        datetime completed_at "完成时间"
        json result "执行结果"
        text error_message "错误信息"
        datetime created_at "创建时间"
    }
    
    %% 设备维护
    MAINTENANCE_PLAN {
        varchar plan_id PK "维护计划ID"
        varchar device_id FK "设备ID"
        varchar plan_name "计划名称"
        varchar plan_type "计划类型"
        int interval_days "维护间隔天数"
        text checklist "维护清单"
        text description "计划描述"
        tinyint status "计划状态"
        datetime created_at "创建时间"
    }
    
    MAINTENANCE_RECORD {
        varchar record_id PK "维护记录ID"
        varchar device_id FK "设备ID"
        varchar plan_id FK "维护计划ID"
        varchar maintenance_type "维护类型"
        varchar technician "维护人员"
        datetime start_time "开始时间"
        datetime end_time "结束时间"
        text work_description "工作描述"
        json parts_used "使用配件"
        decimal cost "维护成本"
        tinyint status "记录状态"
        json photos "现场照片"
        text notes "备注"
        datetime created_at "创建时间"
    }
    
    %% 配件管理
    SPARE_PART {
        varchar part_id PK "配件ID"
        varchar part_name "配件名称"
        varchar part_number "配件编号"
        varchar manufacturer "制造商"
        varchar category "配件类别"
        decimal price "价格"
        varchar unit "单位"
        int stock_quantity "库存数量"
        int min_stock "最低库存"
        text description "配件描述"
        datetime created_at "创建时间"
    }
    
    DEVICE_PART {
        varchar device_id FK "设备ID"
        varchar part_id FK "配件ID"
        int quantity "数量"
        datetime installed_at "安装时间"
        datetime expected_life "预期寿命"
    }
    
    %% 数据模型关系
    DEVICE_TYPE ||--o{ DEVICE : "设备类型"
    PRODUCTION_LINE ||--o{ DEVICE : "所属生产线"
    DEVICE ||--o{ DEVICE_TELEMETRY : "产生遥测数据"
    DEVICE ||--o{ DEVICE_ALARM : "产生告警"
    DEVICE ||--o{ DEVICE_COMMAND : "接收指令"
    DEVICE ||--o{ MAINTENANCE_PLAN : "维护计划"
    DEVICE ||--o{ MAINTENANCE_RECORD : "维护记录"
    DEVICE ||--o{ DEVICE_PART : "使用配件"
    
    DEVICE_GROUP ||--o{ DEVICE_GROUP_MEMBER : "包含设备"
    DEVICE ||--o{ DEVICE_GROUP_MEMBER : "属于设备组"
    
    MAINTENANCE_PLAN ||--o{ MAINTENANCE_RECORD : "执行记录"
    SPARE_PART ||--o{ DEVICE_PART : "设备使用"
```

### 5. 边缘计算部署架构

```mermaid
graph TB
    subgraph "工厂现场环境"
        subgraph "生产线A区域"
            subgraph "边缘网关A"
                EG_A[边缘网关A<br/>Intel NUC i5<br/>Ubuntu 20.04<br/>Docker]
                EG_A_SERVICES[网关服务<br/>• Protocol Adapter<br/>• Data Collector<br/>• Local Cache]
            end
            
            subgraph "边缘计算节点A"
                EC_A[计算节点A<br/>NVIDIA Jetson AGX<br/>JetPack 4.6<br/>Kubernetes]
                EC_A_SERVICES[计算服务<br/>• AI Inference<br/>• Video Analytics<br/>• Real-time Processing]
            end
            
            DEVICES_A[设备群A<br/>• 50个传感器<br/>• 5个摄像头<br/>• 2个PLC]
        end
        
        subgraph "生产线B区域"
            subgraph "边缘网关B"
                EG_B[边缘网关B<br/>Intel NUC i5<br/>Ubuntu 20.04<br/>Docker]
                EG_B_SERVICES[网关服务<br/>• Protocol Adapter<br/>• Data Collector<br/>• Local Cache]
            end
            
            subgraph "边缘计算节点B"
                EC_B[计算节点B<br/>NVIDIA Jetson AGX<br/>JetPack 4.6<br/>Kubernetes]
                EC_B_SERVICES[计算服务<br/>• AI Inference<br/>• Video Analytics<br/>• Real-time Processing]
            end
            
            DEVICES_B[设备群B<br/>• 60个传感器<br/>• 8个摄像头<br/>• 3个PLC]
        end
        
        subgraph "边缘存储集群"
            EDGE_STORAGE_1[存储节点1<br/>Intel NUC i7<br/>InfluxDB + MinIO<br/>2TB SSD]
            EDGE_STORAGE_2[存储节点2<br/>Intel NUC i7<br/>InfluxDB + MinIO<br/>2TB SSD]
            EDGE_STORAGE_3[存储节点3<br/>Intel NUC i7<br/>InfluxDB + MinIO<br/>2TB SSD]
        end
        
        subgraph "边缘网络"
            EDGE_SWITCH[工业交换机<br/>24口千兆<br/>支持VLAN]
            EDGE_ROUTER[边缘路由器<br/>防火墙功能<br/>VPN支持]
        end
    end
    
    subgraph "企业网络层"
        subgraph "网络安全"
            FIREWALL[企业防火墙<br/>深度包检测]
            VPN_GATEWAY[VPN网关<br/>加密通道]
            NAT[NAT网关<br/>地址转换]
        end
        
        subgraph "边缘管理"
            EDGE_MGT[边缘管理平台<br/>K3s Master<br/>设备监控管理]
            CONFIG_MGT[配置管理<br/>Ansible<br/>自动化部署]
        end
    end
    
    subgraph "云端数据中心"
        subgraph "Kubernetes集群"
            K8S_MASTER[K8s Master节点<br/>3个节点<br/>高可用集群]
            K8S_WORKER[K8s Worker节点<br/>10个节点<br/>容器工作负载]
        end
        
        subgraph "云端服务"
            IOT_PLATFORM[IoT平台服务<br/>设备管理<br/>数据接入]
            AI_PLATFORM[AI平台服务<br/>模型训练<br/>推理服务]
            DATA_PLATFORM[数据平台<br/>大数据处理<br/>数据湖]
        end
        
        subgraph "数据存储"
            CLOUD_DB[云端数据库集群<br/>PostgreSQL + MongoDB<br/>高可用部署]
            CLOUD_CACHE[云端缓存集群<br/>Redis Cluster<br/>6主6从]
            OBJECT_STORAGE[对象存储<br/>MinIO集群<br/>分布式存储]
        end
    end
    
    %% 设备连接
    DEVICES_A --> EG_A
    DEVICES_A --> EC_A
    DEVICES_B --> EG_B  
    DEVICES_B --> EC_B
    
    %% 边缘内部连接
    EG_A --> EDGE_SWITCH
    EC_A --> EDGE_SWITCH
    EG_B --> EDGE_SWITCH
    EC_B --> EDGE_SWITCH
    EDGE_STORAGE_1 --> EDGE_SWITCH
    EDGE_STORAGE_2 --> EDGE_SWITCH
    EDGE_STORAGE_3 --> EDGE_SWITCH
    
    EDGE_SWITCH --> EDGE_ROUTER
    
    %% 边缘到企业网络
    EDGE_ROUTER --> FIREWALL
    FIREWALL --> VPN_GATEWAY
    VPN_GATEWAY --> NAT
    
    %% 边缘管理连接
    EDGE_MGT --> EG_A
    EDGE_MGT --> EC_A
    EDGE_MGT --> EG_B
    EDGE_MGT --> EC_B
    CONFIG_MGT --> EDGE_STORAGE_1
    CONFIG_MGT --> EDGE_STORAGE_2
    CONFIG_MGT --> EDGE_STORAGE_3
    
    %% 到云端连接
    NAT --> K8S_MASTER
    K8S_MASTER --> K8S_WORKER
    
    K8S_WORKER --> IOT_PLATFORM
    K8S_WORKER --> AI_PLATFORM
    K8S_WORKER --> DATA_PLATFORM
    
    IOT_PLATFORM --> CLOUD_DB
    AI_PLATFORM --> CLOUD_CACHE
    DATA_PLATFORM --> OBJECT_STORAGE
    
    %% 样式定义
    classDef edgeDevice fill:#e3f2fd
    classDef edgeCompute fill:#e8f5e8
    classDef edgeStorage fill:#fff3e0
    classDef networkLayer fill:#fce4ec
    classDef cloudLayer fill:#f3e5f5
    
    class EG_A,EG_B,EC_A,EC_B edgeDevice
    class EDGE_STORAGE_1,EDGE_STORAGE_2,EDGE_STORAGE_3 edgeStorage
    class EDGE_SWITCH,EDGE_ROUTER,FIREWALL,VPN_GATEWAY networkLayer
    class K8S_MASTER,K8S_WORKER,IOT_PLATFORM,AI_PLATFORM cloudLayer
```

## 关键技术决策

### 1. 边缘计算架构选择

**决策**: 采用边缘-云协同的三层架构
- **设备层**: 工业设备 + 边缘网关
- **边缘层**: 边缘计算节点 + 本地存储  
- **云端层**: 云平台服务 + 大数据分析

**理由**:
- 降低网络延迟（毫秒级响应）
- 减少带宽压力（边缘预处理）
- 提高系统可靠性（离线工作能力）
- 保证数据安全（敏感数据本地处理）

### 2. 实时数据处理策略

**边缘实时处理**:
```mermaid
flowchart LR
    DATA[设备数据] --> FILTER[数据过滤]
    FILTER --> AGGREGATE[数据聚合]
    AGGREGATE --> RULE[规则引擎]
    RULE --> ACTION[动作执行]
    ACTION --> ALERT[告警通知]
    ACTION --> CONTROL[设备控制]
```

**云端批处理**:
```mermaid
flowchart LR
    BATCH_DATA[批量数据] --> ETL[数据清洗]
    ETL --> ANALYSIS[统计分析]
    ANALYSIS --> ML[机器学习]
    ML --> INSIGHT[业务洞察]
    INSIGHT --> OPTIMIZE[优化建议]
```

### 3. 数据传输优化

**数据压缩策略**:
- 时序数据：采用 Snappy 压缩，压缩率70%
- 图像数据：边缘 H.264 编码，降低90%带宽
- 协议优化：MQTT 替代 HTTP，减少30%开销

**传输调度策略**:
- 告警数据：实时传输，最高优先级
- 关键指标：秒级传输，高优先级  
- 历史数据：批量传输，低优先级
- 非关键数据：压缩后离线传输

### 4. 边缘AI部署

**模型部署策略**:
```yaml
# 边缘AI服务配置
apiVersion: apps/v1
kind: Deployment
metadata:
  name: edge-ai-service
spec:
  replicas: 2
  template:
    spec:
      containers:
      - name: tensorflow-lite
        image: tensorflow/tensorflow:2.8.0-gpu
        resources:
          limits:
            nvidia.com/gpu: 1
            memory: "4Gi"
            cpu: "2"
        volumeMounts:
        - name: model-storage
          mountPath: /models
        env:
        - name: MODEL_VERSION
          value: "v1.2.3"
```

**模型更新流程**:
1. 云端训练新模型
2. 模型验证和测试
3. 边缘A/B测试部署
4. 性能监控和回滚机制

## 监控与运维

### 关键性能指标

**业务KPI**:
- 设备在线率 > 99.5%
- 告警响应时间 < 3秒
- 预测准确率 > 90%
- 数据采集完整率 > 99%

**技术KPI**:
- 边缘延迟 < 100ms
- 云端处理延迟 < 5秒
- 数据传输成功率 > 99.9%
- 边缘存储可用性 > 99%

### 监控架构

```mermaid
graph TB
    subgraph "监控数据采集"
        DEVICE_METRICS[设备指标采集<br/>Prometheus Agent]
        EDGE_METRICS[边缘指标采集<br/>Node Exporter]
        APP_METRICS[应用指标采集<br/>Application Metrics]
        LOG_COLLECTOR[日志采集<br/>Fluentd]
    end
    
    subgraph "监控数据处理"
        PROMETHEUS[Prometheus<br/>指标数据存储]
        ELASTICSEARCH[Elasticsearch<br/>日志数据存储]
        JAEGER[Jaeger<br/>链路追踪]
    end
    
    subgraph "监控数据展示"
        GRAFANA[Grafana<br/>监控仪表板]
        KIBANA[Kibana<br/>日志分析]
        ALERTMANAGER[AlertManager<br/>告警管理]
    end
    
    subgraph "告警通知"
        EMAIL_ALERT[邮件告警]
        SMS_ALERT[短信告警]
        WEBHOOK_ALERT[Webhook告警]
        MOBILE_PUSH[移动推送]
    end
    
    DEVICE_METRICS --> PROMETHEUS
    EDGE_METRICS --> PROMETHEUS
    APP_METRICS --> PROMETHEUS
    LOG_COLLECTOR --> ELASTICSEARCH
    
    PROMETHEUS --> GRAFANA
    PROMETHEUS --> ALERTMANAGER
    ELASTICSEARCH --> KIBANA
    
    ALERTMANAGER --> EMAIL_ALERT
    ALERTMANAGER --> SMS_ALERT
    ALERTMANAGER --> WEBHOOK_ALERT
    ALERTMANAGER --> MOBILE_PUSH
```

## 项目经验总结

### 成功关键因素

1. **架构设计合理**: 边缘-云协同架构有效解决了延迟和带宽问题
2. **技术选型务实**: 选择成熟稳定的开源技术栈，降低风险
3. **分层设计清晰**: 设备层、边缘层、云端层职责分明
4. **LLM辅助高效**: 利用AI快速生成架构设计和代码框架

### 挑战与解决

1. **设备协议复杂**: 
   - 挑战: 工业设备协议多样化，集成复杂
   - 解决: 开发统一的协议适配器框架

2. **实时性要求高**:
   - 挑战: 毫秒级响应要求
   - 解决: 边缘计算 + 硬件加速

3. **数据量大**:
   - 挑战: 海量时序数据存储和查询
   - 解决: 分层存储 + 数据压缩

4. **网络不稳定**:
   - 挑战: 工业环境网络质量差
   - 解决: 边缘离线能力 + 数据同步机制

### 可复用模式

1. **边缘计算模式**: 适用于延迟敏感的IoT场景
2. **协议适配模式**: 解决多协议设备集成问题
3. **数据分层模式**: 热数据边缘，冷数据云端
4. **AI边缘推理**: 模型轻量化和边缘部署

---

**相关资源**：
- [系统架构模板](../../templates/system-architecture.mmd)
- [部署架构模板](../../templates/deployment-diagram.mmd)
- [时序图模板](../../templates/sequence-diagram.mmd)
