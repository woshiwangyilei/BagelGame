# 数字孪生程序详细设计方案

**项目名称**：基于 Unity 的工业机器人数字孪生系统  
**基础仓库**：BagelGame (Unity 6.3 LTS)  
**成熟度目标**：数字孪生成熟度模型 **三级（双向交互）**  
**文档版本**：v2.0  
**编写日期**：2026-05-07  

---

## 目录

1. [系统概述](#1-系统概述)
2. [需求分析](#2-需求分析)
3. [系统总体架构](#3-系统总体架构)
4. [模块详细设计](#4-模块详细设计)
5. [人机交互界面设计](#5-人机交互界面设计)
6. [数据流与时序设计](#6-数据流与时序设计)
7. [目录结构](#7-目录结构)
8. [技术选型](#8-技术选型)
9. [开发计划](#9-开发计划)
10. [风险分析](#10-风险分析)

---

## 1. 系统概述

### 1.1 背景

基于 BagelGame 项目的 Unity 6.3 LTS 引擎（Input System、URP、UI Toolkit），开发工业机器人数字孪生程序。通过 **Snap7** 协议与西门子 PLC 实时通信，在 3D 场景中可视化设备状态，支持用户通过 UI 界面和 VR 手柄进行双向交互操控。

### 1.2 成熟度三级定义

```mermaid
graph LR
    A[物理机器人] -->|Snap7 读取<br/>关节角度/工具状态| B[数字孪生 Unity]
    B -->|3D 模型/UI 展示| C[用户]
    C -->|UI 按钮/拖拽/VR 手柄| B
    B -->|Snap7 写入<br/>目标位姿/工具指令| A

    style A fill:#e74c3c,color:#fff
    style B fill:#3498db,color:#fff
    style C fill:#2ecc71,color:#fff
```

---

## 2. 需求分析

### 2.1 输入输出

| 方向 | 数据源/目标 | 数据内容 | 协议 |
|------|------------|----------|------|
| PLC → Unity | 伺服电机 | 6 轴关节当前角度 | Snap7 |
| PLC → Unity | 末端工具 | 工具类型 + 工具状态 | Snap7 |
| PLC → Unity | 深度相机 | RGB 帧 + 深度帧 | TCP 流 |
| Unity → PLC | 用户指令 | 目标位姿 XYZRPY | Snap7 |
| Unity → PLC | 用户指令 | 末端工具类型 + 状态 | Snap7 |
| Unity → PLC | 急停 | 急停信号 | Snap7 |
| 用户 → Unity | 键盘/鼠标/VR | UI 操作、拖拽、按钮点击 | Input System |

### 2.2 功能需求

| 编号 | 功能 | 说明 |
|------|------|------|
| F-01 | 3D 实时驱动 | 根据 PLC 关节角度实时旋转 3D 模型 |
| F-02 | 透明预览模型 | 用户拖拽时显示半透明目标位姿模型，与实时模型区分 |
| F-03 | 手动模式 | 通过 UI 面板拖拽关节角度或设置 XYZRPY，规划→移动 |
| F-04 | 半自动模式 | 选择预设作业，逐步显示下一位姿，用户手动点击移动 |
| F-05 | 自动模式 | 选择预设作业，机械臂自动依次到达各位姿完成作业 |
| F-06 | 末端工具控制 | UI 按钮切换工具类型和状态（夹爪开合等） |
| F-07 | Snap7 双向通信 | 通过 Snap7 读取 PLC DB 块 + 写入指令 |
| F-08 | 传感器视频流 | 深度相机画面实时显示在 UI 面板 |
| F-09 | 急停 | ESC 键 / UI 按钮一键急停 |

### 2.3 非功能需求

| 需求 | 指标 |
|------|------|
| 实时性 | PLC → 3D 模型延迟 < 100ms |
| 帧率 | ≥ 60 FPS |
| 可靠性 | 断线 5s 内自动重连 |
| 可扩展 | 支持 2-7 轴机器人 |

---

## 3. 系统总体架构

### 3.1 分层架构

```mermaid
graph TB
    subgraph 用户层
        UI[UI 界面<br/>手动/半自动/自动]
        VR[VR 手柄]
        KB[键盘/鼠标]
    end

    subgraph 交互层
        HMI[HMI 控制器<br/>ManualPanel / SemiAutoPanel / AutoPanel]
        CAM[轨道相机控制器]
        VRI[VR 交互管理器]
    end

    subgraph 核心层
        MGR[DigitalTwinManager<br/>总调度器]
        DB[DataBridge<br/>双向数据桥]
    end

    subgraph 可视化层
        ARM[RobotArmController<br/>实时模型驱动]
        GHOST[GhostArmController<br/>透明预览模型]
        TOOL[EndToolVisualizer<br/>末端工具可视化]
        PC[PointCloudRenderer<br/>点云渲染]
    end

    subgraph 通信层
        S7[Snap7Connector<br/>PLC 读写]
        POLL[PLCPollingService<br/>后台轮询]
        SENSOR[SensorStreamReceiver<br/>相机数据接收]
    end

    subgraph 物理层
        PLC[西门子 PLC<br/>S7-1200/1500]
        SERVO[伺服电机 ×6]
        DCAM[深度相机]
    end

    UI --> HMI
    VR --> VRI
    KB --> CAM

    HMI --> MGR
    VRI --> MGR
    CAM --> MGR

    MGR --> DB
    MGR --> ARM
    MGR --> GHOST
    MGR --> TOOL
    MGR --> PC

    DB --> POLL
    POLL --> S7
    SENSOR --> MGR

    S7 --> PLC
    PLC --> SERVO
    DCAM --> SENSOR
```

### 3.2 系统状态机

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting : 连接PLC
    Connecting --> Connected : 成功
    Connecting --> Error : 失败
    Connected --> Manual : 切换手动模式
    Connected --> SemiAuto : 切换半自动模式
    Connected --> Auto : 切换自动模式
    Manual --> SemiAuto : 模式切换
    SemiAuto --> Auto : 模式切换
    Auto --> Manual : 模式切换
    SemiAuto --> Manual : 模式切换
    Auto --> SemiAuto : 模式切换
    Manual --> Connected : 返回
    SemiAuto --> Connected : 返回
    Auto --> Connected : 返回
    Connected --> Error : 通信异常
    Manual --> Error : 通信异常
    SemiAuto --> Error : 通信异常
    Auto --> Error : 通信异常
    Error --> Reconnecting : 自动重连
    Reconnecting --> Connected : 成功
    Reconnecting --> Error : 失败
    Connected --> Disconnected : 断开
    Error --> Disconnected : 断开
    Manual --> EmergencyStop : 急停
    SemiAuto --> EmergencyStop : 急停
    Auto --> EmergencyStop : 急停
    EmergencyStop --> Connected : 复位
```

---

## 4. 模块详细设计

### 4.1 数据模型

#### RobotState（PLC → Unity）

```
RobotState
├── jointAngles: float[6]          // 各关节角度（度）
├── endEffectorPosition: Vector3   // 末端位置 XYZ（米）
├── endEffectorRPY: Vector3        // 末端姿态 Roll/Pitch/Yaw（度）
├── currentToolType: EndToolType   // 当前工具类型
├── currentToolState: EndToolState // 当前工具状态
├── timestamp: double
└── isValid: bool
```

#### CommandData（Unity → PLC）

```
CommandData
├── targetPosition: Vector3        // 目标位置 XYZ（米）
├── targetRPY: Vector3             // 目标姿态 Roll/Pitch/Yaw（度）
├── targetJointAngles: float[6]    // 目标关节角度（关节运动时使用）
├── targetToolType: EndToolType
├── targetToolState: EndToolState
├── motionType: MotionType         // Joint / Linear
├── speedPercent: float            // 速度百分比 0-100
└── commandType: CommandType       // MoveTo / ToolAction / EmergencyStop
```

#### 枚举定义

| 枚举 | 值 |
|------|-----|
| EndToolType | None, Gripper, Sucker, Welder, Drill, Laser, Custom |
| EndToolState | Idle, Open, Close, Active, Error |
| MotionType | Joint, Linear |
| CommandType | MoveTo, ToolAction, EmergencyStop |

#### 作业数据结构

```
JobDefinition
├── jobName: string                // 作业名称（"作业1"、"作业2"...）
├── steps: JobStep[]               // 步骤列表
│   └── JobStep
│       ├── stepIndex: int
│       ├── targetPosition: Vector3   // XYZ
│       ├── targetRPY: Vector3        // RPY
│       ├── toolAction: EndToolState  // 到位后执行的工具动作
│       ├── speedPercent: float
│       └── description: string       // 步骤描述
```

### 4.2 通信层 — Snap7

#### 4.2.1 Snap7 概述

采用 **Sharp7**（Snap7 的 C# 移植版本）与西门子 S7-1200/1500 PLC 通信，通过读写 **DB 块**（Data Block）实现双向数据交换。

#### 4.2.2 PLC DB 块设计

**DB100 — 状态数据块（PLC → Unity，只读）**

| 偏移地址 | 长度 | 数据类型 | 内容 |
|----------|------|----------|------|
| 0.0 | 4 | Real | 关节1角度 |
| 4.0 | 4 | Real | 关节2角度 |
| 8.0 | 4 | Real | 关节3角度 |
| 12.0 | 4 | Real | 关节4角度 |
| 16.0 | 4 | Real | 关节5角度 |
| 20.0 | 4 | Real | 关节6角度 |
| 24.0 | 4 | Real | 末端位置 X |
| 28.0 | 4 | Real | 末端位置 Y |
| 32.0 | 4 | Real | 末端位置 Z |
| 36.0 | 4 | Real | 末端姿态 Roll |
| 40.0 | 4 | Real | 末端姿态 Pitch |
| 44.0 | 4 | Real | 末端姿态 Yaw |
| 48.0 | 2 | Int | 工具类型 |
| 50.0 | 2 | Int | 工具状态 |
| 52.0 | 2 | Int | PLC 状态字（0=空闲, 1=运动中, 2=完成, 3=错误） |

**DB200 — 指令数据块（Unity → PLC，写入）**

| 偏移地址 | 长度 | 数据类型 | 内容 |
|----------|------|----------|------|
| 0.0 | 4 | Real | 目标位置 X |
| 4.0 | 4 | Real | 目标位置 Y |
| 8.0 | 4 | Real | 目标位置 Z |
| 12.0 | 4 | Real | 目标姿态 Roll |
| 16.0 | 4 | Real | 目标姿态 Pitch |
| 20.0 | 4 | Real | 目标姿态 Yaw |
| 24.0 | 4 | Real | 目标关节1角度 |
| 28.0 | 4 | Real | 目标关节2角度 |
| 32.0 | 4 | Real | 目标关节3角度 |
| 36.0 | 4 | Real | 目标关节4角度 |
| 40.0 | 4 | Real | 目标关节5角度 |
| 44.0 | 4 | Real | 目标关节6角度 |
| 48.0 | 2 | Int | 目标工具类型 |
| 50.0 | 2 | Int | 目标工具状态 |
| 52.0 | 2 | Int | 运动类型 (0=Joint, 1=Linear) |
| 54.0 | 4 | Real | 速度百分比 |
| 58.0 | 2 | Int | 指令类型 (0=MoveTo, 1=ToolAction, 2=EmergencyStop) |
| 60.0 | 2 | Int | 指令触发位 (写1触发，PLC执行后清零) |

#### 4.2.3 Snap7 通信流程

```mermaid
sequenceDiagram
    participant Unity as Unity (Sharp7)
    participant PLC as PLC (S7-1200/1500)

    Note over Unity,PLC: 建立连接
    Unity->>PLC: ConnectTo(ip, rack, slot)
    PLC-->>Unity: 连接确认

    loop 轮询周期 (50ms)
        Note over Unity,PLC: 读取状态 (Physical → Digital)
        Unity->>PLC: DBRead(DB100, 0, 54)
        PLC-->>Unity: 54 字节状态数据
        Unity->>Unity: 解析 → RobotState → 更新 3D 模型
    end

    Note over Unity,PLC: 用户发送指令 (Digital → Physical)
    Unity->>Unity: 用户点击"移动"按钮
    Unity->>PLC: DBWrite(DB200, 0, 62) 写入指令数据
    PLC-->>Unity: 写入确认
    PLC->>PLC: 读取指令触发位 → 执行运动
    PLC->>PLC: 运动完成 → 清除触发位
```

#### 4.2.4 Snap7Connector 设计

```
Snap7Connector
├── 连接管理
│   ├── Connect(ip, rack=0, slot=1) → bool
│   ├── Disconnect()
│   ├── IsConnected: bool
│   └── 自动重连 (5s 间隔)
├── 读取 (后台线程)
│   ├── ReadRobotState() → RobotState
│   │   └── client.DBRead(100, 0, 54)
│   └── ReadPLCStatus() → int
├── 写入
│   ├── WriteCommand(CommandData)
│   │   └── client.DBWrite(200, 0, 62)
│   └── WriteEmergencyStop()
│       └── 指令类型=2, 触发位=1
└── 字节转换
    ├── GetRealAt(buffer, pos) → float  // 大端 IEEE 754
    ├── SetRealAt(buffer, pos, value)
    ├── GetIntAt(buffer, pos) → short
    └── SetIntAt(buffer, pos, value)
```

### 4.3 可视化层

#### 4.3.1 RobotArmController（实时模型）

- 绑定 6 个关节 Transform，根据 `RobotState.jointAngles` 实时旋转
- 使用 `Mathf.LerpAngle()` 平滑插值
- 正常材质显示，代表物理机器人的真实位置

#### 4.3.2 GhostArmController（透明预览模型）

- 与实时模型结构完全相同的第二套机器人模型
- 使用**半透明材质**（alpha = 0.3-0.5），与实时模型区分
- 用户拖拽关节角度或 XYZRPY 时，**只驱动透明模型**到目标位姿
- 用户点击"规划"后显示运动轨迹线
- 用户点击"移动"后，指令发送到 PLC，实时模型开始运动
- 当实时模型到达目标位姿后，透明模型隐藏

```mermaid
graph LR
    A[用户拖拽 XYZRPY<br/>或关节角度] --> B[透明模型<br/>移动到目标位姿]
    B --> C{用户点击<br/>规划按钮}
    C --> D[显示轨迹预览线]
    D --> E{用户点击<br/>移动按钮}
    E --> F[Snap7 写入<br/>目标位姿到 PLC]
    F --> G[实时模型<br/>跟随物理机器人运动]
    G --> H[到达目标 → 隐藏透明模型]

    style B fill:#3498db,color:#fff,stroke-dasharray: 5 5
    style G fill:#e74c3c,color:#fff
```

#### 4.3.3 EndToolVisualizer

- 根据 `EndToolType` 切换工具 3D 预制体
- 根据 `EndToolState` 更新状态颜色指示灯（绿=Open/Active, 灰=Idle, 红=Error）

#### 4.3.4 PointCloudRenderer

- GPU Instancing 渲染深度相机点云
- URP 兼容自定义 Shader

### 4.4 核心管理层

#### DigitalTwinManager

```mermaid
graph TB
    MGR[DigitalTwinManager]

    MGR -->|初始化| INIT[创建 Snap7Connector<br/>初始化轮询服务<br/>绑定 UI 事件]
    MGR -->|PLC状态更新| VIS[更新实时模型<br/>更新工具可视化<br/>更新 UI 数据]
    MGR -->|用户指令| CMD[校验指令<br/>写入 PLC<br/>更新透明模型]
    MGR -->|急停| STOP[立即写入急停<br/>停止所有运动]
    MGR -->|模式切换| MODE[切换 手动/半自动/自动<br/>更新 UI 面板]
```

#### DataBridge

- **Physical → Digital**：PLC 状态 → 更新实时 3D 模型 + UI
- **Digital → Physical**：用户操作 → 生成 CommandData → Snap7 写入 PLC
- 维护状态历史队列（最近 1000 条）

---

## 5. 人机交互界面设计

### 5.1 界面总体布局

```mermaid
graph TB
    subgraph 顶部栏
        CONN[连接状态指示灯 + IP]
        MODE_TAB["模式选项卡: [手动] [半自动] [自动]"]
        ESTOP["[急停] 按钮 (红色)"]
    end

    subgraph 左侧面板 - 模式控制区
        MP[手动/半自动/自动面板<br/>根据模式切换显示]
    end

    subgraph 中央区域
        VIEW3D["3D 视图<br/>实时模型(不透明) + 目标模型(透明)<br/>点云 + 轨迹线"]
    end

    subgraph 右侧面板 - 状态监控区
        JOINT_DISP["关节角度实时显示<br/>J1-J6 数值 + 进度条"]
        EE_DISP["末端位姿实时显示<br/>X Y Z R P Y"]
        TOOL_DISP["工具状态显示"]
        CAM_FEED["相机画面"]
    end

    subgraph 底部栏
        HELP["快捷键提示"]
    end
```

### 5.2 手动界面（Manual Panel）

用户可自由控制机械臂的每个关节或直接设置末端 XYZRPY 位姿。

#### 界面元素

```mermaid
graph TB
    subgraph 手动控制面板
        subgraph 关节轴角度面板
            J1["J1 滑块 [-180°, 180°] + 输入框"]
            J2["J2 滑块 [-180°, 180°] + 输入框"]
            J3["J3 滑块 [-180°, 180°] + 输入框"]
            J4["J4 滑块 [-180°, 180°] + 输入框"]
            J5["J5 滑块 [-180°, 180°] + 输入框"]
            J6["J6 滑块 [-360°, 360°] + 输入框"]
        end

        subgraph 末端位姿面板
            PX["X 输入框 (米)"]
            PY["Y 输入框 (米)"]
            PZ["Z 输入框 (米)"]
            RR["Roll 输入框 (度)"]
            RP["Pitch 输入框 (度)"]
            RY["Yaw 输入框 (度)"]
        end

        subgraph 速度设置
            SPD["速度百分比滑块 [1%-100%]"]
        end

        subgraph 末端工具按钮
            TOOL_SEL["工具选择下拉框<br/>夹爪/吸盘/焊枪/..."]
            TOOL_OPEN["[打开] 按钮"]
            TOOL_CLOSE["[关闭] 按钮"]
        end

        subgraph 操作按钮
            BTN_PLAN["[规划] 按钮<br/>显示透明模型到目标位姿<br/>+ 轨迹预览线"]
            BTN_MOVE["[移动] 按钮<br/>将目标位姿发送给 PLC"]
            BTN_HOME["[回零] 按钮<br/>回到初始位姿"]
        end
    end
```

#### 手动模式操作流程

```mermaid
sequenceDiagram
    actor User as 用户
    participant UI as 手动界面
    participant Ghost as 透明模型
    participant MGR as DigitalTwinManager
    participant PLC as PLC (Snap7)
    participant Real as 实时模型

    User->>UI: 拖动 J1 滑块 到 45°<br/>或输入 XYZ RPY 值
    UI->>Ghost: 透明模型旋转到目标位姿
    Note over Ghost: 半透明显示目标位置

    User->>UI: 点击 [规划]
    UI->>Ghost: 显示从当前位姿到目标位姿的轨迹线
    Note over Ghost: 轨迹线可视化预览

    User->>UI: 点击 [移动]
    UI->>MGR: 生成 CommandData (XYZRPY + 关节角度)
    MGR->>MGR: 校验指令合法性
    MGR->>PLC: DBWrite(DB200) 写入目标位姿
    PLC->>PLC: 执行运动

    loop PLC 运动中
        PLC-->>MGR: DBRead(DB100) 实时状态
        MGR->>Real: 更新实时模型位姿
    end

    PLC-->>MGR: 状态字 = 完成
    MGR->>Ghost: 隐藏透明模型
    MGR->>UI: 更新"运动完成"提示
```

#### 关节 vs 位姿输入联动

- 用户修改**关节角度** → 通过正向运动学(FK)计算末端 XYZRPY → 自动更新位姿输入框 → 透明模型移动
- 用户修改**XYZRPY** → 通过逆向运动学(IK)计算关节角度 → 自动更新关节滑块 → 透明模型移动
- 两种输入方式互相联动，实时同步

### 5.3 半自动界面（Semi-Auto Panel）

用户选择预设作业，系统逐步展示下一个目标位姿，用户手动确认后执行每一步。

#### 界面元素

```mermaid
graph TB
    subgraph 半自动控制面板
        subgraph 作业选择
            JOB_SEL["作业下拉框<br/>执行作业1 / 执行作业2 / ..."]
            JOB_LOAD["[加载] 按钮"]
        end

        subgraph 当前步骤信息
            STEP_IDX["当前步骤: 第 2/5 步"]
            STEP_DESC["步骤描述: '移动到抓取位置'"]
            NEXT_POS["下一步位姿:<br/>X: 0.500  Y: 0.200  Z: 0.800<br/>R: 0°  P: 90°  Y: 0°"]
        end

        subgraph 速度设置
            SPD2["速度百分比滑块 [1%-100%]"]
        end

        subgraph 末端工具按钮
            TOOL_SEL2["工具选择下拉框"]
            TOOL_OPEN2["[打开] 按钮"]
            TOOL_CLOSE2["[关闭] 按钮"]
        end

        subgraph 操作按钮
            BTN_PLAN2["[规划] 按钮<br/>透明模型显示下一步位姿"]
            BTN_MOVE2["[移动] 按钮<br/>执行当前步骤<br/>完成后自动加载下一步"]
            BTN_SKIP["[跳过] 按钮<br/>跳过当前步骤"]
            BTN_RESET2["[重置] 按钮<br/>回到第一步"]
        end

        subgraph 进度条
            PROGRESS["步骤进度条: ████░░░░░░ 2/5"]
        end
    end
```

#### 半自动模式操作流程

```mermaid
sequenceDiagram
    actor User as 用户
    participant UI as 半自动界面
    participant Ghost as 透明模型
    participant MGR as DigitalTwinManager
    participant PLC as PLC (Snap7)

    User->>UI: 选择"执行作业1" → 点击 [加载]
    UI->>UI: 加载作业定义 (5个步骤)
    UI->>UI: 显示 "第 1/5 步" + 目标位姿

    User->>UI: 点击 [规划]
    UI->>Ghost: 透明模型移动到第1步位姿 + 轨迹线

    User->>UI: 点击 [移动]
    MGR->>PLC: 写入第1步目标位姿
    PLC->>PLC: 执行运动
    PLC-->>MGR: 运动完成

    UI->>UI: 自动加载第2步<br/>显示 "第 2/5 步" + 目标位姿
    Note over UI: 等待用户手动点击 [移动]

    User->>UI: 点击 [规划]
    UI->>Ghost: 透明模型移动到第2步位姿

    User->>UI: 点击 [移动]
    MGR->>PLC: 写入第2步目标位姿
    PLC->>PLC: 执行运动

    Note over UI,PLC: ... 重复直到第5步完成 ...

    UI->>UI: 显示 "作业完成!"
```

### 5.4 自动界面（Auto Panel）

用户选择预设作业后，机械臂自动依次执行所有步骤，无需手动确认每一步。

#### 界面元素

```mermaid
graph TB
    subgraph 自动控制面板
        subgraph 作业选择
            JOB_SEL3["作业下拉框<br/>执行作业1 / 执行作业2 / ..."]
        end

        subgraph 速度设置
            SPD3["速度百分比滑块 [1%-100%]"]
        end

        subgraph 末端工具按钮
            TOOL_SEL3["工具选择下拉框"]
            TOOL_OPEN3["[打开] 按钮"]
            TOOL_CLOSE3["[关闭] 按钮"]
        end

        subgraph 操作按钮
            BTN_START["[开始] 按钮 (绿色)<br/>开始自动执行作业"]
            BTN_PAUSE["[暂停] 按钮 (黄色)<br/>暂停在当前步骤完成后"]
            BTN_STOP["[停止] 按钮 (红色)<br/>停止作业回到待机"]
        end

        subgraph 执行状态
            STATUS["执行状态: 运行中 / 已暂停 / 已完成"]
            CUR_STEP["当前步骤: 第 3/5 步"]
            CUR_POS["当前目标: X:0.5 Y:0.2 Z:0.8 R:0 P:90 Y:0"]
            PROGRESS3["进度条: ██████░░░░ 3/5"]
        end

        subgraph 作业步骤列表
            LIST["步骤1: 移动到A点 ✓ 已完成<br/>步骤2: 夹爪关闭 ✓ 已完成<br/>步骤3: 移动到B点 ● 执行中<br/>步骤4: 夹爪打开 ○ 待执行<br/>步骤5: 回到原点 ○ 待执行"]
        end
    end
```

#### 自动模式操作流程

```mermaid
sequenceDiagram
    actor User as 用户
    participant UI as 自动界面
    participant MGR as DigitalTwinManager
    participant PLC as PLC (Snap7)
    participant Real as 实时模型

    User->>UI: 选择"执行作业1"
    UI->>UI: 加载作业 (5个步骤)
    UI->>UI: 显示步骤列表

    User->>UI: 点击 [开始]
    UI->>UI: 状态 → "运行中"

    loop 步骤 i = 1 to 5
        MGR->>PLC: 写入第 i 步目标位姿
        UI->>UI: 步骤 i 标记 "● 执行中"
        PLC->>PLC: 执行运动

        loop 等待完成
            PLC-->>MGR: 状态字 = 运动中
            MGR->>Real: 更新实时模型
            MGR->>UI: 更新进度
        end

        PLC-->>MGR: 状态字 = 完成
        UI->>UI: 步骤 i 标记 "✓ 已完成"

        alt 有工具动作
            MGR->>PLC: 写入工具指令
            PLC->>PLC: 执行工具动作
            PLC-->>MGR: 工具动作完成
        end

        alt 用户点击暂停
            UI->>UI: 当前步骤完成后暂停
            UI->>UI: 状态 → "已暂停"
            Note over User: 等待用户点击 [开始] 继续
        end
    end

    UI->>UI: 状态 → "已完成"
    UI->>UI: 显示 "作业完成!"
```

### 5.5 三种模式对比

| 特性 | 手动模式 | 半自动模式 | 自动模式 |
|------|----------|-----------|----------|
| 位姿来源 | 用户手动输入/拖拽 | 预设作业步骤 | 预设作业步骤 |
| 透明模型预览 | 实时跟随用户拖拽 | 显示下一步位姿 | 不显示（或显示当前步骤） |
| 规划按钮 | 有 | 有 | 无 |
| 移动按钮 | 有（每次手动点击） | 有（每步手动点击） | 自动执行 |
| 执行控制 | 单次移动 | 逐步移动 | 连续自动执行 |
| 暂停/停止 | 无 | 无 | 有 |
| 作业下拉框 | 无 | 有 | 有 |
| 关节角度滑块 | 有（可拖拽） | 无（只读显示） | 无（只读显示） |
| XYZRPY 输入框 | 有（可编辑） | 无（只读显示） | 无（只读显示） |
| 末端工具按钮 | 有 | 有 | 有 |
| 适用场景 | 调试、示教、精确定位 | 首次运行新作业验证 | 批量生产作业 |

### 5.6 公共 UI 元素

#### 顶部栏（所有模式共用）

| 元素 | 类型 | 说明 |
|------|------|------|
| 连接指示灯 | VisualElement | 绿=已连接, 黄=连接中, 红=错误, 灰=断开 |
| PLC 地址 | Label | "192.168.1.1 Rack:0 Slot:1" |
| 模式选项卡 | TabView | [手动] [半自动] [自动] 三个选项卡切换 |
| 急停按钮 | Button | 红色大按钮，点击立即发送急停到 PLC |

#### 右侧状态面板（所有模式共用）

| 元素 | 类型 | 绑定数据 |
|------|------|----------|
| J1-J6 角度 | Label + 进度条 | `RobotState.jointAngles[i]` |
| 末端 X/Y/Z | Label | `RobotState.endEffectorPosition` |
| 末端 R/P/Y | Label | `RobotState.endEffectorRPY` |
| 工具类型 | Label | `RobotState.currentToolType` |
| 工具状态 | Label + 颜色指示 | `RobotState.currentToolState` |
| 相机画面 | VisualElement | 深度相机 RGB 纹理 |

#### 样式规范

| 属性 | 值 |
|------|-----|
| 面板背景 | `rgba(20, 25, 35, 0.85)` 半透明深色 |
| 面板边框 | `rgba(100, 180, 255, 0.3)` 蓝色辉光 |
| 标题颜色 | `rgb(100, 200, 255)` 科技蓝 |
| 数值颜色 | `rgb(180, 220, 255)` 浅蓝 |
| 急停按钮 | `rgb(220, 50, 50)` 红色, 加粗, 大号 |
| 移动按钮 | `rgb(46, 204, 113)` 绿色 |
| 规划按钮 | `rgb(52, 152, 219)` 蓝色 |
| 侧面板宽度 | 300px |

---

## 6. 数据流与时序设计

### 6.1 整体数据流

```mermaid
graph LR
    subgraph 物理世界
        PLC[PLC S7-1200/1500]
        SERVO[伺服电机 ×6]
        CAM[深度相机]
    end

    subgraph Unity 数字孪生
        S7[Snap7Connector]
        POLL[PLCPollingService<br/>后台线程 50ms]
        DISP[MainThreadDispatcher]
        MGR[DigitalTwinManager]
        ARM[实时模型]
        GHOST[透明模型]
        UI_HMI[UI 界面]
        SENSOR[SensorReceiver]
    end

    subgraph 用户
        USER[用户操作<br/>拖拽/按钮/VR]
    end

    PLC -->|DB100 状态数据| S7
    S7 --> POLL
    POLL -->|RobotState| DISP
    DISP --> MGR
    MGR --> ARM
    MGR --> UI_HMI

    USER --> UI_HMI
    UI_HMI --> GHOST
    UI_HMI -->|CommandData| MGR
    MGR -->|DB200 指令| S7
    S7 --> PLC
    PLC --> SERVO

    CAM -->|TCP 视频流| SENSOR
    SENSOR --> MGR
```

### 6.2 手动模式完整时序

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as UI界面
    participant Ghost as 透明模型
    participant MGR as Manager
    participant S7 as Snap7
    participant PLC as PLC
    participant Real as 实时模型

    Note over S7,PLC: 后台持续轮询 (50ms)
    loop 持续轮询
        S7->>PLC: DBRead(DB100)
        PLC-->>S7: 状态数据
        S7->>MGR: RobotState
        MGR->>Real: 更新关节旋转
        MGR->>UI: 更新数值显示
    end

    User->>UI: 输入目标 X=0.5 Y=0.2 Z=0.8 R=0 P=90 Y=0
    UI->>UI: IK 计算目标关节角度
    UI->>Ghost: 透明模型移到目标位姿

    User->>UI: 点击 [规划]
    UI->>Ghost: 显示轨迹预览线 (当前→目标)

    User->>UI: 点击 [移动]
    UI->>MGR: CommandData{XYZRPY, speed=50%}
    MGR->>S7: DBWrite(DB200, 指令数据)
    S7->>PLC: 写入目标位姿 + 触发位=1

    PLC->>PLC: 读取触发位 → 开始运动
    PLC->>PLC: 清除触发位

    loop 运动过程
        S7->>PLC: DBRead(DB100) 状态字=运动中
        PLC-->>S7: 实时关节角度
        S7->>MGR: RobotState (更新中)
        MGR->>Real: 实时模型跟随运动
    end

    S7->>PLC: DBRead(DB100) 状态字=完成
    PLC-->>S7: 最终位姿
    MGR->>Ghost: 隐藏透明模型
    MGR->>UI: 显示"运动完成"
```

### 6.3 自动模式完整时序

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as 自动界面
    participant MGR as Manager
    participant S7 as Snap7
    participant PLC as PLC

    User->>UI: 选择"执行作业1" (3步)
    User->>UI: 点击 [开始]
    UI->>UI: 状态=运行中

    rect rgb(200, 230, 255)
        Note over UI,PLC: 步骤1: 移动到A点
        MGR->>S7: DBWrite(DB200, A点位姿)
        S7->>PLC: 写入 + 触发
        PLC-->>S7: 状态字=完成
        UI->>UI: 步骤1 ✓
    end

    rect rgb(200, 230, 255)
        Note over UI,PLC: 步骤2: 夹爪关闭
        MGR->>S7: DBWrite(DB200, 工具=Close)
        S7->>PLC: 写入 + 触发
        PLC-->>S7: 状态字=完成
        UI->>UI: 步骤2 ✓
    end

    rect rgb(200, 230, 255)
        Note over UI,PLC: 步骤3: 移动到B点
        MGR->>S7: DBWrite(DB200, B点位姿)
        S7->>PLC: 写入 + 触发
        PLC-->>S7: 状态字=完成
        UI->>UI: 步骤3 ✓
    end

    UI->>UI: 状态=已完成
    UI->>User: "作业完成!"
```

### 6.4 急停时序

```mermaid
sequenceDiagram
    participant User as 用户
    participant UI as UI界面
    participant MGR as Manager
    participant S7 as Snap7
    participant PLC as PLC

    Note over PLC: 机械臂运动中...

    User->>UI: 点击 [急停] 或按 ESC
    UI->>MGR: EmergencyStop 指令
    MGR->>S7: DBWrite(DB200, 指令类型=EmergencyStop, 触发=1)
    S7->>PLC: 立即写入
    PLC->>PLC: 停止所有运动
    PLC-->>S7: 状态字=错误/停止
    S7->>MGR: 状态更新
    MGR->>UI: 显示"急停已触发" (红色告警)
    Note over User: 需手动复位后才能继续操作
```

---

## 7. 目录结构

```
Assets/DigitalTwin/
├── DigitalTwin.asmdef
├── DataModels/
│   ├── RobotState.cs
│   ├── CommandData.cs
│   ├── JobDefinition.cs           // 作业定义
│   └── DigitalTwinConfig.cs       // ScriptableObject 配置
├── Communication/
│   ├── Snap7Connector.cs          // Sharp7 PLC 连接器
│   ├── PLCPollingService.cs       // 后台轮询服务
│   ├── SensorStreamReceiver.cs    // 相机数据接收
│   └── MainThreadDispatcher.cs
├── Visualization/
│   ├── RobotArmController.cs      // 实时模型驱动
│   ├── GhostArmController.cs      // 透明预览模型
│   ├── EndToolVisualizer.cs
│   └── PointCloudRenderer.cs
├── Interaction/
│   ├── OrbitCameraController.cs
│   ├── VRInteractionManager.cs
│   └── Kinematics.cs              // FK/IK 计算
├── Core/
│   ├── DigitalTwinManager.cs
│   ├── DataBridge.cs
│   └── JobExecutor.cs             // 作业执行器 (半自动/自动)
├── UI/
│   ├── Runtime/
│   │   ├── DigitalTwinUIController.cs
│   │   ├── ManualPanelController.cs
│   │   ├── SemiAutoPanelController.cs
│   │   └── AutoPanelController.cs
│   ├── UXML/
│   │   ├── DigitalTwinHUD.uxml
│   │   ├── ManualPanel.uxml
│   │   ├── SemiAutoPanel.uxml
│   │   └── AutoPanel.uxml
│   └── USS/
│       └── DigitalTwinHUD.uss
├── Shaders/
│   └── PointCloud.shader
└── Tests/
    ├── DataModelTests.cs
    └── DataBridgeTests.cs
```

---

## 8. 技术选型

| 技术 | 用途 | 选型理由 |
|------|------|----------|
| Unity 6.3 LTS | 主引擎 | 项目已有基础 |
| URP 17.3.0 | 渲染管线 | 项目已有 |
| Input System 1.18.0 | 输入处理 | 项目已有 |
| UI Toolkit | 界面框架 | 项目已有丰富经验 |
| **Sharp7** | PLC 通信 | Snap7 C# 移植版，无需原生 DLL，支持 S7-1200/1500 |
| OpenXR | VR 支持 | Unity 官方跨平台 VR 方案 |

### Sharp7 关键 API

| 方法 | 说明 |
|------|------|
| `ConnectTo(ip, rack, slot)` | 连接到 PLC |
| `DBRead(dbNumber, start, size, buffer)` | 读取 DB 块 |
| `DBWrite(dbNumber, start, size, buffer)` | 写入 DB 块 |
| `GetRealAt(buffer, pos)` | 从缓冲区读取 float (大端) |
| `SetRealAt(buffer, pos, value)` | 向缓冲区写入 float |
| `GetIntAt(buffer, pos)` | 从缓冲区读取 Int16 |
| `SetIntAt(buffer, pos, value)` | 向缓冲区写入 Int16 |
| `Disconnect()` | 断开连接 |

---

## 9. 开发计划

```mermaid
gantt
    title 数字孪生开发计划
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%d

    section 基础通信
    Snap7连接器 + 轮询服务           :a1, 2026-05-12, 7d
    DB块读写 + 数据模型              :a2, after a1, 5d

    section 3D 可视化
    机器人3D模型导入 + 实时驱动       :b1, after a2, 7d
    透明预览模型 + 轨迹线             :b2, after b1, 5d
    末端工具切换                      :b3, after b1, 3d

    section 人机交互界面
    手动界面 (关节/XYZRPY/规划/移动)  :c1, after b2, 7d
    半自动界面 (作业加载/逐步执行)    :c2, after c1, 5d
    自动界面 (连续执行/暂停/停止)     :c3, after c2, 5d

    section 传感器 + VR
    深度相机视频流                    :d1, after c1, 5d
    VR 手柄交互                       :d2, after c3, 7d

    section 测试与优化
    单元测试 + 集成测试               :e1, after d2, 5d
    性能优化 + 安全校验               :e2, after e1, 5d
```

---

## 10. 风险分析

| 风险 | 概率 | 影响 | 应对措施 |
|------|------|------|----------|
| Snap7 通信延迟 | 中 | 高 | 后台线程异步读写，轮询间隔可调 |
| PLC DB 块地址不匹配 | 高 | 高 | DB 块偏移地址做成 ScriptableObject 可配置 |
| IK 求解失败（位姿不可达） | 中 | 中 | UI 提示"位姿不可达"，禁用移动按钮 |
| 透明模型与实时模型重叠辨识度低 | 低 | 中 | 透明模型使用轮廓线 Shader + 不同颜色 |
| VR 设备兼容性 | 中 | 中 | 基于 OpenXR 标准 |
| 自动模式步骤执行异常 | 中 | 高 | 每步执行后校验状态字，异常时自动暂停并告警 |

---

*文档结束 — v2.0*
