# 数字孪生程序详细设计方案

## Digital Twin System — Detailed Design Document

**项目名称**：基于 Unity 的工业机器人数字孪生系统  
**基础仓库**：BagelGame (Unity 6.3 LTS)  
**成熟度目标**：数字孪生成熟度模型 **三级（双向交互）**  
**文档版本**：v1.0  
**编写日期**：2026-05-07  

---

## 目录

1. [系统概述](#1-系统概述)
2. [需求分析](#2-需求分析)
3. [系统总体架构](#3-系统总体架构)
4. [模块详细设计](#4-模块详细设计)
   - 4.1 [数据模型层](#41-数据模型层)
   - 4.2 [通信层](#42-通信层)
   - 4.3 [3D 可视化层](#43-3d-可视化层)
   - 4.4 [交互层](#44-交互层)
   - 4.5 [核心管理层](#45-核心管理层)
   - 4.6 [UI 层](#46-ui-层)
5. [数据流设计](#5-数据流设计)
6. [接口设计](#6-接口设计)
7. [目录结构](#7-目录结构)
8. [技术选型](#8-技术选型)
9. [性能设计](#9-性能设计)
10. [安全性设计](#10-安全性设计)
11. [部署方案](#11-部署方案)
12. [开发计划](#12-开发计划)
13. [风险分析与应对](#13-风险分析与应对)

---

## 1. 系统概述

### 1.1 背景

本系统基于 BagelGame 项目的 Unity 6.3 LTS 引擎和现有技术栈（Input System、URP、UI Toolkit、Cinemachine），开发一套工业级数字孪生程序。该程序实时读取 PLC 和传感器数据，在 3D 场景中可视化设备状态，并支持用户通过多种输入设备（键盘、鼠标、VR 手柄）进行双向交互操控。

### 1.2 核心目标

| 目标 | 描述 |
|------|------|
| **实时同步** | PLC 伺服电机角度、末端工具状态在 3D 场景中实时映射，延迟 < 100ms |
| **双向交互** | 用户操作可转换为终点位姿、末端工具指令，回写至 PLC（成熟度三级） |
| **多模态输入** | 支持键盘/鼠标桌面模式 和 VR 手柄沉浸模式 |
| **传感器融合** | 深度相机/激光雷达视频流实时显示与点云渲染 |
| **工业可靠** | 断线重连、急停机制、指令校验、数据日志 |

### 1.3 成熟度三级定义

根据数字孪生成熟度模型，**三级（双向交互）** 要求：

```
┌──────────────────────────────────────────────────────────┐
│  Level 3: Bidirectional Interaction                      │
│                                                          │
│  物理实体 ──读取──▶ 数字孪生 ──展示──▶ 用户              │
│  物理实体 ◀──写入── 数字孪生 ◀──操作── 用户              │
│                                                          │
│  • 实时数据从物理系统流向数字模型（Physical → Digital）   │
│  • 用户通过数字模型发送指令至物理系统（Digital → Physical）│
│  • 双向数据流闭环，支持远程操控与状态监控                 │
└──────────────────────────────────────────────────────────┘
```

---

## 2. 需求分析

### 2.1 输入需求

| 编号 | 输入源 | 数据内容 | 协议/接口 | 频率 |
|------|--------|----------|-----------|------|
| IN-1 | PLC 伺服电机 | 各关节当前角度（6轴） | Modbus TCP / OPC UA | 20-50 Hz |
| IN-2 | PLC 末端工具 | 工具类型（枚举）、工具状态（枚举） | Modbus TCP / OPC UA | 20-50 Hz |
| IN-3 | 深度相机 | RGB 彩色帧 + 深度帧 | TCP 流 / ROS Bridge | 30 Hz |
| IN-4 | 激光雷达 | 3D 点云数据 | TCP 流 / ROS Bridge | 10-30 Hz |
| IN-5 | 键盘/鼠标 | 视角控制、关节选择与调整、位姿微调 | Unity Input System | 实时 |
| IN-6 | VR 手柄 | 6DoF 手柄位姿、按键（握持/扳机/摇杆） | OpenXR + Input System | 实时 |

### 2.2 输出需求

| 编号 | 输出目标 | 数据内容 | 协议/接口 |
|------|----------|----------|-----------|
| OUT-1 | PLC | 终点位姿（Position XYZ + Rotation XYZW） | Modbus TCP / OPC UA |
| OUT-2 | PLC | 末端工具类型（枚举） | Modbus TCP / OPC UA |
| OUT-3 | PLC | 末端工具状态（枚举） | Modbus TCP / OPC UA |
| OUT-4 | PLC | 运动参数（速度百分比、加速度百分比、运动类型） | Modbus TCP / OPC UA |
| OUT-5 | PLC | 急停信号 | Modbus TCP Coil |

### 2.3 功能需求

| 编号 | 功能 | 优先级 | 说明 |
|------|------|--------|------|
| F-01 | 3D 机器人模型实时驱动 | P0 | 根据 PLC 关节角度实时旋转 3D 模型各关节 |
| F-02 | 末端工具可视化 | P0 | 根据工具类型切换 3D 模型，根据状态切换颜色/动画 |
| F-03 | PLC 双向通信 | P0 | 读取状态 + 写入指令，支持 Modbus TCP 和 OPC UA |
| F-04 | 桌面交互模式 | P0 | 鼠标轨道相机、键盘选择关节/微调位姿 |
| F-05 | VR 交互模式 | P1 | VR 手柄映射到末端执行器位姿，握持/扳机控制工具 |
| F-06 | 传感器视频流显示 | P1 | 深度相机 RGB/深度画面实时显示在 UI 面板 |
| F-07 | 点云渲染 | P1 | 激光雷达/深度相机点云在 3D 场景中渲染 |
| F-08 | 设备状态 HUD | P0 | UI Toolkit 面板显示关节角度、位姿、工具状态、连接状态 |
| F-09 | 指令预览与确认 | P1 | 发送前在 UI 中预览目标位姿，可选确认发送 |
| F-10 | 急停机制 | P0 | ESC 键 / VR 菜单键一键急停 |
| F-11 | 断线重连 | P0 | PLC 连接断开后自动重连 |
| F-12 | 数据日志 | P2 | 记录状态历史和指令历史，支持回放分析 |

### 2.4 非功能需求

| 需求 | 指标 |
|------|------|
| 实时性 | PLC → 3D 模型更新延迟 < 100ms |
| 帧率 | 桌面模式 ≥ 60 FPS，VR 模式 ≥ 72 FPS |
| 可靠性 | 连续运行 8h 无崩溃，断线 5s 内自动重连 |
| 可扩展性 | 支持 2-7 轴机器人、多种末端工具类型 |
| 安全性 | 指令写入前校验，急停优先级最高 |

---

## 3. 系统总体架构

### 3.1 分层架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│                          用户层 (User Layer)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   键盘/鼠标   │  │  VR 手柄     │  │  UI 面板（状态/指令）     │  │
│  └──────┬───────┘  └──────┬───────┘  └────────────┬─────────────┘  │
│         │                 │                        │                │
├─────────┼─────────────────┼────────────────────────┼────────────────┤
│         ▼                 ▼                        ▼                │
│                      交互层 (Interaction Layer)                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  OrbitCameraController  │  VRInteractionMgr  │  DesktopMgr  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                               │                                    │
│                          CommandData                               │
│                               ▼                                    │
├────────────────────────────────────────────────────────────────────┤
│                     核心管理层 (Core Layer)                         │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │           DigitalTwinManager (总调度器)                       │   │
│  │           DataBridge (双向数据桥)                              │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                    │                        │                       │
│               RobotState              CommandData                  │
│                    ▼                        ▼                       │
├────────────────────────────────────────────────────────────────────┤
│              通信层 (Communication Layer)                           │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────────┐  │
│  │ PLCPollingService│ │ ModbusTCPConn  │  │ SensorStreamReceiver │  │
│  │                 │ │ OPCUAConnector │  │                      │  │
│  └────────┬────────┘ └────────┬───────┘  └──────────┬───────────┘  │
│           │                   │                      │             │
├───────────┼───────────────────┼──────────────────────┼─────────────┤
│           ▼                   ▼                      ▼             │
│                       物理层 (Physical Layer)                       │
│  ┌──────────────────┐  ┌────────────────┐  ┌───────────────────┐   │
│  │   PLC 控制器      │  │  伺服电机 x6    │  │  深度相机/LiDAR   │   │
│  │  (Modbus/OPC UA) │  │               │  │                   │   │
│  └──────────────────┘  └────────────────┘  └───────────────────┘   │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                 机器人本体 + 末端工具                          │   │
│  └──────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────┘
```

### 3.2 可视化层架构

```
┌─────────────────────────────────────────────────┐
│               可视化层 (Visualization Layer)      │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  RobotArmController                      │    │
│  │  - Forward Kinematics (DH 参数)          │    │
│  │  - 关节旋转平滑插值                       │    │
│  │  - Gizmos 调试可视化                      │    │
│  └──────────────────────────────────────────┘    │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  EndToolVisualizer                        │    │
│  │  - 工具模型动态切换                       │    │
│  │  - 状态颜色/动画映射                      │    │
│  └──────────────────────────────────────────┘    │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  PointCloudRenderer                       │    │
│  │  - GPU Instancing 高性能点云渲染          │    │
│  │  - ComputeBuffer 数据传输                 │    │
│  └──────────────────────────────────────────┘    │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  EquipmentStatusDisplay                   │    │
│  │  - 世界空间 UI (Billboard)               │    │
│  │  - 跟随机器人末端显示状态                 │    │
│  └──────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

---

## 4. 模块详细设计

### 4.1 数据模型层

#### 4.1.1 RobotState（机器人状态）

描述从 PLC 读取到的物理机器人当前状态。

```
RobotState
├── jointAngles: float[6]          // 各关节角度（单位：度）
├── endEffectorPosition: Vector3   // 末端执行器世界坐标（米）
├── endEffectorRotation: Quaternion// 末端执行器姿态四元数
├── currentToolType: EndToolType   // 当前末端工具类型
├── currentToolState: EndToolState // 当前末端工具状态
├── timestamp: double              // 时间戳
├── isValid: bool                  // 数据有效性标志
└── connectionStatus: ConnectionStatus // PLC 连接状态
```

**EndToolType 枚举定义：**

| 值 | 名称 | 说明 |
|----|------|------|
| 0 | None | 无工具 |
| 1 | Gripper | 夹爪 |
| 2 | Sucker | 吸盘 |
| 3 | Welder | 焊枪 |
| 4 | Drill | 钻头 |
| 5 | Camera | 相机 |
| 6 | Laser | 激光头 |
| 99 | Custom | 自定义工具 |

**EndToolState 枚举定义：**

| 值 | 名称 | 说明 |
|----|------|------|
| 0 | Idle | 空闲 |
| 1 | Active | 工作中 |
| 2 | Grabbing | 抓取中 |
| 3 | Releasing | 释放中 |
| 4 | Error | 错误 |
| 5 | Calibrating | 校准中 |

#### 4.1.2 CommandData（指令数据）

描述从数字孪生发送至 PLC 的目标指令。

```
CommandData
├── targetPosition: Vector3         // 目标位置（米）
├── targetRotation: Quaternion      // 目标姿态四元数
├── targetToolType: EndToolType     // 目标工具类型
├── targetToolState: EndToolState   // 目标工具状态
├── speedPercent: float [0-100]     // 运动速度百分比
├── accelerationPercent: float [0-100] // 加速度百分比
├── motionType: MotionType          // 运动类型 (Joint/Linear/Circular)
├── timestamp: double               // 时间戳
├── sequenceNumber: int             // 序列号（用于指令追踪）
└── priority: CommandPriority       // 优先级 (Low/Normal/High/Emergency)
```

**指令校验规则：**

| 校验项 | 规则 | 失败处理 |
|--------|------|----------|
| 位置范围 | `|targetPosition| < 10000` | 拒绝发送，UI 提示 |
| NaN 检查 | 各分量不为 NaN | 拒绝发送 |
| 速度范围 | `speedPercent > 0` | 拒绝发送 |
| 工作空间 | 不超出机器人可达范围 | 警告提示 |

#### 4.1.3 SensorData（传感器数据）

```
SensorData
├── sensorType: SensorType          // 传感器类型
├── timestamp: double               // 时间戳
├── colorWidth/Height: int          // 彩色图分辨率
├── colorData: byte[]               // RGB 像素数据
├── depthWidth/Height: int          // 深度图分辨率
├── depthData: float[]              // 深度值（米）
├── pointCloud: Vector3[]           // 点云坐标
├── pointCloudColors: Color[]       // 点云颜色
└── pointCount: int                 // 有效点数
```

#### 4.1.4 DigitalTwinConfig（系统配置）

以 Unity ScriptableObject 形式存储，可在编辑器中可视化配置：

```
DigitalTwinConfig (ScriptableObject)
├── PLC 连接配置
│   ├── plcProtocol: PLCProtocol    // Modbus TCP / OPC UA
│   ├── plcIpAddress: string        // "192.168.1.1"
│   ├── plcPort: int                // 502 (Modbus) / 4840 (OPC UA)
│   ├── pollingIntervalMs: float    // 50ms → 20Hz
│   ├── timeoutMs: int              // 3000
│   └── reconnectDelayMs: int       // 5000
├── 传感器配置
│   └── sensorConfigs: SensorConfig[]
├── 机器人配置
│   ├── jointCount: int             // 6
│   ├── jointMinAngles: float[]     // 各关节最小角度
│   ├── jointMaxAngles: float[]     // 各关节最大角度
│   └── DH 参数 (a, d, alpha)      // 正向运动学参数
├── 可视化配置
│   ├── modelUpdateRateHz: float    // 60
│   ├── showJointAxes: bool
│   ├── pointCloudPointSize: float  // 0.01
│   └── 颜色配置
├── 交互配置
│   ├── cameraOrbitSpeed: float
│   ├── cameraZoomSpeed: float
│   └── enableVRMode: bool
└── 日志配置
    ├── enableDataLogging: bool
    └── logIntervalSeconds: float
```

---

### 4.2 通信层

#### 4.2.1 IPLCConnector 接口

所有 PLC 通信协议的抽象接口：

```
<<interface>> IPLCConnector
├── Properties
│   └── Status: ConnectionStatus (只读)
├── Events
│   ├── OnConnectionStatusChanged(ConnectionStatus)
│   ├── OnRobotStateReceived(RobotState)
│   └── OnError(string)
├── Methods
│   ├── ConnectAsync(ip, port) → bool
│   ├── DisconnectAsync()
│   ├── ReadRobotStateAsync() → RobotState
│   ├── WriteCommandAsync(CommandData) → bool
│   └── WriteEmergencyStopAsync() → bool
└── IDisposable
```

#### 4.2.2 Modbus TCP 连接器

**寄存器映射表（Holding Registers）：**

| 起始地址 | 寄存器数 | 数据类型 | 内容 | 方向 |
|----------|----------|----------|------|------|
| HR 0 | 12 | 6×float32 | 关节角度 J1-J6 | PLC → Unity |
| HR 12 | 6 | 3×float32 | 末端位置 XYZ | PLC → Unity |
| HR 18 | 8 | 4×float32 | 末端姿态 XYZW | PLC → Unity |
| HR 26 | 2 | 2×int16 | 工具类型 + 状态 | PLC → Unity |
| HR 100 | 6 | 3×float32 | 目标位置 XYZ | Unity → PLC |
| HR 106 | 8 | 4×float32 | 目标姿态 XYZW | Unity → PLC |
| HR 120 | 2 | 2×int16 | 目标工具类型 + 状态 | Unity → PLC |
| HR 122 | 2 | 2×int16 | 速度% + 加速度% | Unity → PLC |

**线圈映射表（Coils）：**

| 地址 | 内容 | 方向 |
|------|------|------|
| Coil 0 | 急停信号 | Unity → PLC |
| Coil 1 | 指令执行触发 | Unity → PLC |

**Modbus TCP 帧格式：**

```
┌──────────┬──────────┬──────────┬──────────┬──────────────────┐
│ 事务ID   │ 协议ID   │ 长度     │ 单元ID   │ PDU              │
│ 2 bytes  │ 2 bytes  │ 2 bytes  │ 1 byte   │ 功能码 + 数据    │
│          │ (0x0000) │          │ (0x01)   │                  │
└──────────┴──────────┴──────────┴──────────┴──────────────────┘
```

**float32 ↔ Registers 转换规则：**
- 大端字节序（Big-Endian）
- 1 个 float32 = 2 个 Holding Register
- Register[i] = 高16位, Register[i+1] = 低16位

#### 4.2.3 OPC UA 连接器

**节点 ID 映射表：**

| 逻辑名称 | OPC UA Node ID | 数据类型 |
|----------|----------------|----------|
| 关节1角度 | `ns=2;s=Robot.Joint0.Angle` | Float |
| 关节2角度 | `ns=2;s=Robot.Joint1.Angle` | Float |
| ... | ... | ... |
| 关节6角度 | `ns=2;s=Robot.Joint5.Angle` | Float |
| 末端位置X | `ns=2;s=Robot.EndEffector.Position.X` | Float |
| 末端位置Y | `ns=2;s=Robot.EndEffector.Position.Y` | Float |
| 末端位置Z | `ns=2;s=Robot.EndEffector.Position.Z` | Float |
| 末端姿态X | `ns=2;s=Robot.EndEffector.Rotation.X` | Float |
| 末端姿态Y | `ns=2;s=Robot.EndEffector.Rotation.Y` | Float |
| 末端姿态Z | `ns=2;s=Robot.EndEffector.Rotation.Z` | Float |
| 末端姿态W | `ns=2;s=Robot.EndEffector.Rotation.W` | Float |
| 工具类型 | `ns=2;s=Robot.Tool.Type` | Int32 |
| 工具状态 | `ns=2;s=Robot.Tool.State` | Int32 |
| 目标位置X | `ns=2;s=Robot.Target.Position.X` | Float |
| ... | ... | ... |
| 急停 | `ns=2;s=Robot.EmergencyStop` | Boolean |

**通信流程：**

```
Hello → Acknowledge → OpenSecureChannel → CreateSession
    → ActivateSession → Read/Write/Subscribe → CloseSession
```

建议生产环境采用 OPC Foundation .NET Standard SDK 或 Unified Automation SDK。

#### 4.2.4 PLCPollingService

后台轮询服务，运行在独立线程：

```
PLCPollingService (MonoBehaviour)
├── 初始化
│   └── 根据 DigitalTwinConfig.plcProtocol 创建对应 Connector
├── 轮询循环 (后台 Task)
│   ├── 检查连接状态
│   │   └── 若断开 → 等待 reconnectDelay → 重连
│   ├── ReadRobotStateAsync()
│   ├── 通过 MainThreadDispatcher 回调主线程
│   └── 等待 pollingInterval
├── 指令发送
│   ├── SendCommandAsync(CommandData)
│   └── SendEmergencyStopAsync()
└── 生命周期
    └── OnDestroy → 停止轮询，释放连接
```

**状态机：**

```
Disconnected ──ConnectAsync()──▶ Connecting
Connecting ──成功──▶ Connected
Connecting ──失败──▶ Error
Connected ──通信异常──▶ Error
Error ──等待后重连──▶ Reconnecting
Reconnecting ──成功──▶ Connected
Reconnecting ──失败──▶ Error
任意状态 ──DisconnectAsync()──▶ Disconnected
```

#### 4.2.5 SensorStreamReceiver

传感器数据接收服务：

```
SensorStreamReceiver (MonoBehaviour)
├── TCP 服务端监听 (可配置端口)
├── 帧协议
│   ├── Header: [4B 帧类型][4B 载荷长度]
│   ├── 帧类型 0x01 = 彩色帧 (RGB24)
│   ├── 帧类型 0x02 = 深度帧 (float32[])
│   └── 帧类型 0x03 = 点云 (每点 24B: XYZ+RGB, 6×float32)
├── 纹理更新
│   ├── colorTexture: Texture2D (RGB24)
│   └── depthTexture: Texture2D (RFloat)
└── 事件
    ├── OnColorFrameReceived(Texture2D)
    ├── OnDepthFrameReceived(Texture2D)
    └── OnDataReceived(SensorData)
```

#### 4.2.6 MainThreadDispatcher

将后台线程回调安全分发到 Unity 主线程：

```
MainThreadDispatcher (MonoBehaviour, DontDestroyOnLoad)
├── static Queue<Action> 线程安全队列
├── Enqueue(Action) — 后台线程调用
└── Update() — 主线程逐帧执行队列中的 Action
```

---

### 4.3 3D 可视化层

#### 4.3.1 RobotArmController

核心 3D 模型控制器，驱动机器人臂各关节旋转。

**设计要点：**

| 要素 | 设计 |
|------|------|
| 关节绑定 | 在 Inspector 中拖拽 6 个关节 Transform |
| 旋转轴配置 | 每关节独立配置旋转轴（X/Y/Z）及方向 |
| 平滑插值 | `Mathf.LerpAngle()` 平滑过渡，可配速度 |
| DH 正向运动学 | 支持 DH 参数计算末端位姿（用于校验） |
| Gizmos | 编辑器中显示各关节轴线和末端位置 |

**正向运动学（FK）算法：**

```
输入：θ1, θ2, ... θ6 (关节角度)
      a[], d[], α[] (DH 参数)

T = I (单位矩阵)
For i = 1 to 6:
    Ti = DH_Matrix(θi, di, ai, αi)
    T = T × Ti

输出：T 的平移分量 = 末端位置, T 的旋转分量 = 末端姿态

DH_Matrix(θ, d, a, α):
┌ cos(θ)  -sin(θ)cos(α)   sin(θ)sin(α)  a·cos(θ) ┐
│ sin(θ)   cos(θ)cos(α)  -cos(θ)sin(α)  a·sin(θ) │
│ 0        sin(α)         cos(α)         d        │
└ 0        0              0              1        ┘
```

**关节轴配置数据结构：**

```
JointAxisConfig
├── axis: RotationAxis (X/Y/Z)
└── inverted: bool
```

#### 4.3.2 EndToolVisualizer

末端工具可视化管理器：

```
EndToolVisualizer
├── 工具预制体映射
│   ├── Gripper → GripperPrefab
│   ├── Sucker → SuckerPrefab
│   ├── Welder → WelderPrefab
│   └── ...
├── 工具切换逻辑
│   ├── 销毁当前工具实例
│   └── 实例化新工具预制体到 ToolMountPoint
├── 状态可视化
│   ├── Idle → 灰色指示灯
│   ├── Active → 绿色指示灯
│   ├── Error → 红色指示灯
│   ├── Calibrating → 黄色指示灯
│   └── 通过 MaterialPropertyBlock 更新 _BaseColor
└── 动画驱动
    └── Animator.SetInteger("ToolState", stateValue)
```

#### 4.3.3 PointCloudRenderer

GPU 加速点云渲染器：

```
PointCloudRenderer
├── 数据缓冲
│   ├── _positionBuffer: ComputeBuffer (float3 × maxPoints)
│   ├── _colorBuffer: ComputeBuffer (float4 × maxPoints)
│   └── _argsBuffer: ComputeBuffer (IndirectArguments)
├── 渲染方式
│   └── Graphics.DrawMeshInstancedIndirect()
├── Shader
│   ├── 程序化实例 (procedural:setup)
│   ├── Billboard 面向相机的四边形
│   └── 圆形裁剪 (discard 超出半径像素)
├── 参数
│   ├── _PointSize: 点大小
│   ├── _MinDepth / _MaxDepth: 深度过滤
│   └── _ClipBounds: 空间裁剪
└── 性能
    └── 最大 50 万点，超出时降采样
```

**PointCloud Shader 结构 (URP 兼容)：**

```hlsl
Shader "DigitalTwin/PointCloud"
├── Properties: _PointSize, _BaseColor
├── SubShader: Tags { "RenderPipeline"="UniversalPipeline" }
├── Pass: "UniversalForward"
│   ├── StructuredBuffer<float3> _Positions
│   ├── StructuredBuffer<float4> _Colors
│   ├── Vertex: 将实例 ID 映射到世界位置 + Billboard 偏移
│   └── Fragment: 圆形裁剪 + 输出颜色
```

#### 4.3.4 EquipmentStatusDisplay

机器人上方的世界空间浮动 UI：

```
EquipmentStatusDisplay
├── UI Toolkit UIDocument (世界空间渲染模式)
├── 跟随目标 Transform + 偏移
├── Billboard 朝向主相机
├── 显示内容
│   ├── 连接状态指示灯
│   ├── 6 轴关节角度概览
│   ├── 工具类型和状态
│   └── 末端位置坐标
└── 复用 BagelGame 的 UI Toolkit 主题系统
```

---

### 4.4 交互层

#### 4.4.1 OrbitCameraController（轨道相机）

桌面模式的 3D 场景导航：

| 操作 | 输入 | 功能 |
|------|------|------|
| 旋转 | 鼠标右键 + 拖拽 | 围绕目标点旋转视角 |
| 平移 | 鼠标中键 + 拖拽 | 平移观察点 |
| 缩放 | 鼠标滚轮 | 拉近/推远 |
| 聚焦 | F 键 | 聚焦到机器人基座 |
| 重置 | R 键 | 恢复默认视角 |

**参数：**

```
OrbitCameraController
├── 旋转速度: 5°/s
├── 垂直角度范围: [-80°, 80°]
├── 距离范围: [0.5m, 50m]
├── 平移速度: 0.5 m/s
└── 平滑系数: 10 (Lerp)
```

#### 4.4.2 VRInteractionManager（VR 交互）

VR 手柄操控机器人末端执行器：

**手柄映射表：**

| VR 输入 | OpenXR 绑定 | 功能 |
|---------|-------------|------|
| 右手手柄位姿 | `<XRController>{RightHand}/pointerPosition` | 映射为末端目标位姿 |
| 右手握持键 | `<XRController>{RightHand}/grip` | 开始/结束位姿映射 |
| 右手扳机键 | `<XRController>{RightHand}/trigger` | 工具抓取/释放 |
| 左手摇杆 | `<XRController>{LeftHand}/thumbstick` | 场景导航移动 |
| 右手摇杆 | `<XRController>{RightHand}/thumbstick` | 速度调节 |
| 菜单键 | `<XRController>{LeftHand}/menu` | 急停 |

**操控流程：**

```
1. 用户按住右手 Grip（握持度 > 0.8）
   → 记录 Controller 起始位姿
   → 记录机器人末端当前位姿

2. 持续追踪 Controller 位移 ΔPos 和旋转 ΔRot
   → targetPosition = startPos + ΔPos × positionScale
   → targetRotation = ΔRot × startRotation
   → 实时发送 CommandData 到 PLC

3. 用户松开 Grip（握持度 < 0.2）
   → 发送最终 CommandData
   → 停止追踪

4. 用户按下 Trigger（扳机度 > 0.8）
   → 发送 ToolState = Grabbing

5. 用户松开 Trigger（扳机度 < 0.2）
   → 发送 ToolState = Idle
```

**控制模式：**

| 模式 | 说明 |
|------|------|
| DirectMapping | 手柄世界位姿直接映射到机器人末端 |
| RelativeOffset | 手柄位移叠加到当前末端位姿上 |

#### 4.4.3 DesktopInteractionManager（桌面交互）

键盘 + 鼠标操控：

**快捷键映射表：**

| 按键 | 功能 |
|------|------|
| 鼠标左键点击 | 选择关节（射线检测） |
| 数字键 1-6 | 直接选择对应关节 |
| Q / E | 减少/增加选中关节角度 |
| 方向键 ↑↓←→ | 末端位置 XZ 平面微调 |
| PageUp / PageDown | 末端位置 Y 轴微调 |
| I / K | 末端旋转 X 轴 |
| J / L | 末端旋转 Y 轴 |
| U / O | 末端旋转 Z 轴 |
| ESC | 急停 |
| Delete | 取消选择 |

**步进参数：**
- 位置步进：0.01 m/帧
- 旋转步进：1°/帧
- 关节调整速度：30°/s

---

### 4.5 核心管理层

#### 4.5.1 DigitalTwinManager（总调度器）

系统中枢，协调所有子模块：

```
DigitalTwinManager (MonoBehaviour)
├── 初始化流程 (Start)
│   ├── 初始化 PLCPollingService
│   ├── 初始化 SensorStreamReceiver[]
│   ├── 绑定交互事件
│   ├── 设置相机目标
│   ├── 检测 VR/Desktop 模式
│   └── 自动连接 PLC（若配置）
├── 事件处理
│   ├── HandleStateUpdated(RobotState)
│   │   ├── → RobotArmController.UpdateFromState()
│   │   ├── → EndToolVisualizer.UpdateTool()
│   │   ├── → EquipmentStatusDisplay.UpdateDisplay()
│   │   └── → UIController.UpdateRobotState()
│   ├── HandleSensorData(SensorData)
│   │   └── → PointCloudRenderer.UpdatePointCloud()
│   ├── HandleUserCommand(CommandData)
│   │   ├── → DataBridge.UpdateDigitalCommand()
│   │   ├── → UIController.UpdateCommandPreview()
│   │   └── → PLCPollingService.SendCommandAsync()
│   ├── HandleEmergencyStop()
│   │   └── → PLCPollingService.SendEmergencyStopAsync()
│   └── HandleToolStateRequest(EndToolState)
│       └── → 构建 CommandData 并发送
└── 生命周期
    └── OnDestroy → DisconnectAsync()
```

**模式切换逻辑：**

```
if (config.enableVRMode && VR 设备已连接):
    启用 VRInteractionManager
    禁用 OrbitCameraController
    禁用 DesktopInteractionManager
else:
    禁用 VRInteractionManager
    启用 OrbitCameraController
    启用 DesktopInteractionManager
```

#### 4.5.2 DataBridge（双向数据桥）

实现成熟度三级的核心——双向数据流：

```
DataBridge
├── 物理 → 数字方向
│   ├── UpdatePhysicalState(RobotState)
│   ├── 存入 stateHistory (Queue, 最大 1000 条)
│   └── 触发 OnPhysicalStateUpdated 事件
├── 数字 → 物理方向
│   ├── UpdateDigitalCommand(CommandData)
│   ├── 存入 commandHistory (Queue, 最大 1000 条)
│   └── 触发 OnDigitalCommandUpdated 事件
├── 同步偏差检测
│   ├── 比较 latestState.endEffectorPosition 与 latestCommand.targetPosition
│   ├── 偏差 > 0.1m 时触发 OnSyncDivergenceDetected
│   └── 用于告警或自动校准
└── 历史查询
    ├── GetStateHistory() → RobotState[]
    ├── GetCommandHistory() → CommandData[]
    └── ClearHistory()
```

---

### 4.6 UI 层

#### 4.6.1 整体布局

采用 UI Toolkit (UXML + USS) 构建，复用 BagelGame 的 UI Toolkit 经验。

```
┌──────────────────────────────────────────────────────────────┐
│  [●] Connected  192.168.1.1:502        [EMERGENCY STOP!]    │  ← 顶栏
├────────────┬─────────────────────────────┬───────────────────┤
│            │                             │                   │
│  关节角度   │                             │  指令预览         │
│  J1: 45.0° │                             │  目标位置:        │
│  ████░░░░  │                             │  X:0.500          │
│  J2: -30.0°│        3D 视图区域          │  Y:0.200          │
│  ░░░████░░ │     (机器人 + 点云)          │  Z:0.800          │
│  J3: 90.0° │                             │  目标姿态:        │
│  ████████░ │                             │  Rx:0  Ry:90      │
│  ...       │                             │  速度: 50%        │
│            │                             │                   │
│  末端执行器 │                             │  传感器画面       │
│  位置: ... │                             │  ┌─────────────┐  │
│  姿态: ... │                             │  │ RGB 画面     │  │
│  工具: 夹爪│                             │  ├─────────────┤  │
│  状态: 工作│                             │  │ 深度画面     │  │
│            │                             │  └─────────────┘  │
├────────────┴─────────────────────────────┴───────────────────┤
│  F:聚焦  R:重置  1-6:选关节  Q/E:调整  ESC:急停  方向键:移动  │  ← 底栏
└──────────────────────────────────────────────────────────────┘
```

#### 4.6.2 UI 元素清单

| 元素名 | 类型 | 绑定数据 |
|--------|------|----------|
| `connection-indicator` | VisualElement | ConnectionStatus → 颜色 |
| `connection-status` | Label | "Connected" / "Disconnected" |
| `plc-address` | Label | IP:Port |
| `joint-{0-5}-label` | Label | "J{n}: {angle}°" |
| `joint-{0-5}-bar` | VisualElement | 角度归一化 → 宽度百分比 |
| `ee-position` | Label | "X:{x} Y:{y} Z:{z}" |
| `ee-rotation` | Label | "Rx:{rx} Ry:{ry} Rz:{rz}" |
| `tool-type` | Label | EndToolType 名称 |
| `tool-state` | Label | EndToolState 名称 |
| `target-position` | Label | 目标位置 |
| `target-rotation` | Label | 目标姿态 |
| `command-speed` | Label | 速度百分比 |
| `sensor-status` | Label | 传感器状态 |
| `color-feed` | VisualElement | RGB 纹理背景 |
| `depth-feed` | VisualElement | 深度纹理背景 |
| `notification-panel` | VisualElement | 通知/告警 |
| `notification-text` | Label | 通知文本 |

#### 4.6.3 样式设计

| 属性 | 值 |
|------|-----|
| 面板背景 | `rgba(20, 25, 35, 0.85)` 半透明深色 |
| 面板边框 | `rgba(100, 180, 255, 0.3)` 蓝色辉光 |
| 标题颜色 | `rgb(100, 200, 255)` 科技蓝 |
| 数值颜色 | `rgb(180, 220, 255)` 浅蓝 |
| 进度条颜色 | `rgb(60, 160, 255)` 亮蓝 |
| 错误颜色 | `rgb(255, 80, 80)` 红色 |
| 警告颜色 | `rgb(255, 200, 0)` 黄色 |
| 侧面板宽度 | 280px |
| 字体大小 | 标题 13px, 标签 12px, 次级 10px |

---

## 5. 数据流设计

### 5.1 物理 → 数字（读取方向）

```
┌───────────┐    Modbus/OPC UA    ┌──────────────┐    Main Thread    ┌─────────────┐
│    PLC    │ ──────────────────▶ │ PLCPolling   │ ────────────────▶ │ DigitalTwin │
│  伺服电机  │    ReadHolding     │  Service     │   OnStateUpdated │   Manager   │
│  工具状态  │    Registers       │  (后台线程)   │                  │             │
└───────────┘                    └──────────────┘                   └──────┬──────┘
                                                                          │
                    ┌─────────────────────────────────────────────────────┼──────┐
                    ▼                  ▼                  ▼               ▼      │
             ┌────────────┐  ┌───────────────┐  ┌──────────────┐  ┌──────────┐  │
             │ RobotArm   │  │ EndTool       │  │ Equipment    │  │ UI       │  │
             │ Controller │  │ Visualizer    │  │ StatusDisplay│  │Controller│  │
             │ (3D 旋转)  │  │ (工具切换)    │  │ (浮动状态)   │  │ (HUD)   │  │
             └────────────┘  └───────────────┘  └──────────────┘  └──────────┘  │
```

### 5.2 数字 → 物理（写入方向）

```
┌──────────────┐               ┌──────────────┐               ┌──────────┐
│ 键盘/鼠标    │──CommandData──▶│              │               │          │
│              │               │  DigitalTwin │──CommandData──▶│ PLCPoll  │
├──────────────┤               │    Manager   │               │  Service │
│ VR 手柄      │──CommandData──▶│              │               │          │
│              │               │  DataBridge  │               │ WriteMult│
└──────────────┘               │  (指令校验)   │               │ Registers│
                               └──────────────┘               └─────┬────┘
                                                                    │
                                                             Modbus/OPC UA
                                                                    │
                                                                    ▼
                                                              ┌──────────┐
                                                              │   PLC    │
                                                              │ 执行运动 │
                                                              └──────────┘
```

### 5.3 传感器数据流

```
┌──────────────┐     TCP 流      ┌────────────────┐    Main Thread    ┌─────────────┐
│  深度相机    │ ──────────────▶ │ SensorStream   │ ────────────────▶ │ PointCloud  │
│  激光雷达    │   帧协议:       │  Receiver      │  OnDataReceived  │  Renderer   │
│              │   [Type][Len]   │  (后台线程)     │                  │  (GPU)      │
│              │   [Payload]     │                │                  ├─────────────┤
│              │                 │  → Texture2D   │  OnColorFrame    │  UI Feed    │
│              │                 │  → float[]     │  OnDepthFrame    │  (纹理显示)  │
└──────────────┘                 └────────────────┘                   └─────────────┘
```

### 5.4 双向闭环时序图

```
时间 ──────────────────────────────────────────────────────────────────▶

PLC:        [状态1]──────[状态2]──────[状态3]──────[执行指令]──[状态4]
               │            │            │                        │
PLCPoll:    读取───回调──读取───回调──读取───回调────────────────读取
               │            │            │                        │
Manager:    更新3D模型──更新3D──────更新3D──────                更新3D
               │            │            │                        │
User:       ──────────────────────[按下VR Grip]──[移动手柄]──[松开]
                                          │          │
Manager:                              记录起始──生成Cmd──发送Cmd
                                                     │
PLCPoll:                                          WriteMultiple
                                                     │
PLC:                                             接收指令──执行
```

---

## 6. 接口设计

### 6.1 模块间接口矩阵

| 调用方 | 被调用方 | 接口方法 | 数据类型 | 调用频率 |
|--------|----------|----------|----------|----------|
| PLCPollingService | IPLCConnector | ReadRobotStateAsync | RobotState | 20-50 Hz |
| PLCPollingService | IPLCConnector | WriteCommandAsync | CommandData | 按需 |
| DigitalTwinManager | PLCPollingService | SendCommandAsync | CommandData | 按需 |
| DigitalTwinManager | PLCPollingService | SendEmergencyStopAsync | - | 按需 |
| DigitalTwinManager | RobotArmController | UpdateFromState | RobotState | 20-50 Hz |
| DigitalTwinManager | EndToolVisualizer | UpdateTool | EndToolType, State | 变化时 |
| DigitalTwinManager | PointCloudRenderer | UpdatePointCloud | SensorData | 10-30 Hz |
| DigitalTwinManager | UIController | UpdateRobotState | RobotState | 20-50 Hz |
| DigitalTwinManager | UIController | UpdateCommandPreview | CommandData | 按需 |
| VRInteractionMgr | DigitalTwinManager | OnCommandGenerated(event) | CommandData | 实时 |
| DesktopInteractionMgr | DigitalTwinManager | OnCommandGenerated(event) | CommandData | 按需 |
| DataBridge | - | UpdatePhysicalState | RobotState | 20-50 Hz |
| DataBridge | - | UpdateDigitalCommand | CommandData | 按需 |

### 6.2 外部接口

| 接口名称 | 协议 | 方向 | 端口 | 说明 |
|----------|------|------|------|------|
| PLC Modbus TCP | TCP/IP | 双向 | 502 | 读写 Holding Registers / Coils |
| PLC OPC UA | TCP/IP | 双向 | 4840 | 读写 OPC UA 节点 |
| 深度相机流 | TCP/IP | 输入 | 8080 | 自定义帧协议 |
| 激光雷达流 | TCP/IP | 输入 | 8081 | 自定义帧协议 |
| OpenXR Runtime | USB/系统 | 输入 | - | VR 设备接入 |

---

## 7. 目录结构

```
Assets/
├── DigitalTwin/                          # 数字孪生模块根目录
│   ├── DigitalTwin.asmdef                # Assembly Definition
│   │
│   ├── DataModels/                       # 数据模型
│   │   ├── RobotState.cs                 # 机器人状态
│   │   ├── CommandData.cs                # 指令数据
│   │   ├── SensorData.cs                 # 传感器数据
│   │   └── DigitalTwinConfig.cs          # 系统配置 (ScriptableObject)
│   │
│   ├── Communication/                    # 通信层
│   │   ├── IPLCConnector.cs              # PLC 连接器接口
│   │   ├── ModbusTCPConnector.cs         # Modbus TCP 实现
│   │   ├── OPCUAConnector.cs             # OPC UA 实现
│   │   ├── PLCPollingService.cs          # PLC 轮询服务
│   │   ├── SensorStreamReceiver.cs       # 传感器数据接收
│   │   └── MainThreadDispatcher.cs       # 主线程分发器
│   │
│   ├── Visualization/                    # 3D 可视化
│   │   ├── RobotArmController.cs         # 机器人臂控制器
│   │   ├── EndToolVisualizer.cs          # 末端工具可视化
│   │   ├── PointCloudRenderer.cs         # 点云渲染器
│   │   └── EquipmentStatusDisplay.cs     # 设备状态浮动显示
│   │
│   ├── Interaction/                      # 交互层
│   │   ├── OrbitCameraController.cs      # 轨道相机
│   │   ├── VRInteractionManager.cs       # VR 手柄交互
│   │   └── DesktopInteractionManager.cs  # 桌面键鼠交互
│   │
│   ├── Core/                             # 核心管理
│   │   ├── DigitalTwinManager.cs         # 总调度器
│   │   └── DataBridge.cs                 # 双向数据桥
│   │
│   ├── UI/                               # UI 层
│   │   ├── Runtime/
│   │   │   └── DigitalTwinUIController.cs
│   │   ├── UXML/
│   │   │   ├── DigitalTwinHUD.uxml       # 主 HUD 布局
│   │   │   └── EquipmentStatusWorldSpace.uxml  # 世界空间状态
│   │   └── USS/
│   │       └── DigitalTwinHUD.uss        # 样式表
│   │
│   ├── Shaders/                          # 自定义 Shader
│   │   └── PointCloud.shader             # URP 点云着色器
│   │
│   ├── Editor/                           # 编辑器扩展
│   │   └── DigitalTwinConfigEditor.cs    # 配置编辑器
│   │
│   └── Tests/                            # 单元测试
│       ├── DigitalTwin.Tests.asmdef
│       ├── DataModelTests.cs
│       └── DataBridgeTests.cs
│
├── Scenes/
│   └── DigitalTwinScene.unity            # 数字孪生主场景
│
└── (原 BagelGame 代码保持不变)
```

---

## 8. 技术选型

### 8.1 引擎与框架

| 技术 | 版本 | 用途 | 选型理由 |
|------|------|------|----------|
| Unity | 6.3 LTS | 主引擎 | BagelGame 已使用，稳定 LTS |
| URP | 17.3.0 | 渲染管线 | 项目已有，平衡质量与性能 |
| Input System | 1.18.0 | 输入处理 | 项目已有，统一支持键鼠+手柄+VR |
| UI Toolkit | 内置 | 界面框架 | 项目已有丰富经验，支持世界空间 UI |
| Cinemachine | 3.1.5 | 相机管理 | 项目已有 |
| OpenXR | 需新增 | VR 支持 | Unity 官方推荐的跨平台 VR 方案 |

### 8.2 通信协议

| 协议 | 用途 | 库/实现 | 说明 |
|------|------|---------|------|
| Modbus TCP | PLC 通信 | 自行实现 / NModbus4 | 工业标准，简单可靠 |
| OPC UA | PLC 通信 | OPC Foundation .NET | 工业 4.0 标准，安全性高 |
| TCP Socket | 传感器流 | System.Net.Sockets | 自定义帧协议，高性能 |

### 8.3 需要新增的 Unity Package

| Package | 用途 |
|---------|------|
| `com.unity.xr.management` | XR 设备管理 |
| `com.unity.xr.openxr` | OpenXR 运行时 |
| `com.unity.xr.interaction.toolkit` | XR 交互工具包（可选） |

---

## 9. 性能设计

### 9.1 性能目标

| 指标 | 桌面模式 | VR 模式 |
|------|----------|---------|
| 帧率 | ≥ 60 FPS | ≥ 72 FPS |
| PLC 数据延迟 | < 100ms | < 100ms |
| 点云渲染 | ≤ 50 万点 | ≤ 20 万点 |
| 内存占用 | < 500 MB | < 500 MB |

### 9.2 优化策略

| 策略 | 说明 |
|------|------|
| **后台线程通信** | PLC 轮询和传感器接收在后台线程，不阻塞渲染 |
| **GPU Instancing** | 点云使用 `DrawMeshInstancedIndirect`，减少 DrawCall |
| **ComputeBuffer** | 点云数据直接传入 GPU，避免 CPU-GPU 来回拷贝 |
| **对象池** | 重用 RobotState/CommandData 对象，减少 GC |
| **Lerp 插值** | 关节旋转平滑插值而非直接赋值，避免画面跳变 |
| **LOD** | 点云远距离自动降低分辨率 |
| **数据节流** | UI 更新降低到 30Hz（每 2 帧），不需要 60Hz |
| **纹理复用** | 传感器帧复用 Texture2D，不每帧创建新纹理 |

### 9.3 线程模型

```
┌─────────────────────────────────────────┐
│               Main Thread               │
│  Unity Update Loop (60/72 Hz)           │
│  - 关节旋转插值                          │
│  - UI 更新                              │
│  - 点云渲染提交                          │
│  - 输入处理                             │
│  - MainThreadDispatcher 执行队列         │
└──────────────────┬──────────────────────┘
                   │ Enqueue(Action)
┌──────────────────┴──────────────────────┐
│            Background Threads            │
│  ┌──────────────┐  ┌─────────────────┐  │
│  │ PLC Polling  │  │ Sensor Receiver │  │
│  │ Task (async) │  │ Task (async)    │  │
│  │ 20-50 Hz     │  │ 10-30 Hz        │  │
│  └──────────────┘  └─────────────────┘  │
└─────────────────────────────────────────┘
```

---

## 10. 安全性设计

### 10.1 指令安全

| 安全措施 | 说明 |
|----------|------|
| 指令校验 | 发送前检查 NaN、范围、速度合法性 |
| 急停最优先 | Emergency Stop 绕过所有队列直接发送 |
| 速度限制 | 默认最大速度 50%，VR 模式限制 30% |
| 确认发送（可选） | 大幅度运动指令可配置需用户确认 |
| 指令序列号 | 每条指令带递增序列号，用于追踪 |
| 死区过滤 | VR 摇杆/手柄微小抖动过滤（deadzone = 0.1） |

### 10.2 通信安全

| 安全措施 | 说明 |
|----------|------|
| 连接超时 | 3 秒超时，避免阻塞 |
| 自动重连 | 断线后 5 秒重连，指数退避 |
| OPC UA 加密 | 支持 Basic256Sha256 安全策略（OPC UA 模式） |
| 工作空间校验 | 目标位姿不超出机器人可达空间 |

### 10.3 操作安全

| 安全措施 | 说明 |
|----------|------|
| ESC 急停 | 桌面模式一键急停 |
| VR 菜单键急停 | VR 模式一键急停 |
| 连接丢失告警 | PLC 断线时 UI 红色告警 + 停止发送指令 |
| 状态偏差告警 | 物理 vs 数字偏差 > 0.1m 时告警 |

---

## 11. 部署方案

### 11.1 桌面模式部署

```
目标平台: Windows 10/11 (64-bit)
Unity Build Target: Standalone Windows
最低配置:
  - CPU: Intel i5 / AMD Ryzen 5
  - GPU: GTX 1060 / RX 580 (支持 DX11)
  - RAM: 8 GB
  - 网络: 千兆以太网（与 PLC 同一子网）
```

### 11.2 VR 模式部署

```
目标平台: Windows 10/11 + OpenXR
支持设备:
  - Meta Quest 2/3 (Link 有线或 Air Link)
  - HTC Vive Pro 2
  - Valve Index
推荐配置:
  - CPU: Intel i7 / AMD Ryzen 7
  - GPU: RTX 3060 以上
  - RAM: 16 GB
  - USB 3.0 / Wi-Fi 6 (Air Link)
```

### 11.3 网络部署拓扑

```
┌─────────────┐     以太网      ┌──────────────────┐     以太网     ┌──────────┐
│  数字孪生    │ ◀──────────────▶│    工业交换机     │ ◀────────────▶│  PLC     │
│  工作站      │  192.168.1.x   │                  │  192.168.1.1  │          │
│  (Unity)     │                │                  │               │  伺服 ×6 │
└─────────────┘                 │                  │               │  工具    │
                                │                  │               └──────────┘
┌─────────────┐                 │                  │
│  深度相机    │ ◀──────────────▶│                  │
│  192.168.1.x │                └──────────────────┘
└─────────────┘
```

---

## 12. 开发计划

### 12.1 分阶段里程碑

| 阶段 | 时间 | 内容 | 交付物 |
|------|------|------|--------|
| **P1: 基础通信** | 第 1-2 周 | 数据模型、Modbus TCP 连接器、PLC 轮询服务 | PLC 读取数据并在 Console 打印 |
| **P2: 3D 可视化** | 第 3-4 周 | 机器人 3D 模型导入、RobotArmController、末端工具切换 | 关节角度驱动 3D 模型旋转 |
| **P3: 桌面交互** | 第 5-6 周 | OrbitCamera、DesktopInteraction、指令发送 | 键鼠操控并回写 PLC |
| **P4: UI HUD** | 第 7 周 | UI Toolkit HUD、状态面板、指令预览 | 完整桌面模式可用 |
| **P5: 传感器集成** | 第 8-9 周 | SensorStreamReceiver、点云渲染 | 深度相机/LiDAR 数据显示 |
| **P6: VR 模式** | 第 10-12 周 | OpenXR 集成、VR 手柄交互 | VR 操控机器人 |
| **P7: 测试与优化** | 第 13-14 周 | 单元测试、性能优化、安全校验 | 稳定可发布版本 |

### 12.2 关键路径

```
数据模型 → Modbus TCP → PLCPolling → RobotArmController → 桌面交互 → 指令回写
   │                                                                    │
   └─── 这条路径是成熟度三级（双向交互）的最短实现路径 ──────────────────────┘
```

---

## 13. 风险分析与应对

| 风险 | 概率 | 影响 | 应对措施 |
|------|------|------|----------|
| PLC 通信延迟过高 | 中 | 高 | 优化轮询频率，使用异步 I/O，考虑 OPC UA 订阅模式 |
| VR 设备兼容性 | 中 | 中 | 基于 OpenXR 标准，测试多款设备 |
| 点云数据量过大 | 高 | 中 | GPU Instancing + 降采样 + LOD |
| 网络抖动导致数据丢失 | 中 | 中 | 加入超时重试、数据缓冲、状态外推 |
| 机器人 3D 模型精度不足 | 低 | 低 | 支持导入 URDF/STEP 模型，DH 参数可配置 |
| Unity VR 性能不达标 | 中 | 高 | VR 模式降低点云数量、简化 Shader、使用 Fixed Foveated Rendering |
| PLC 寄存器地址与实际不匹配 | 高 | 高 | 寄存器映射表做成可配置项，支持热修改 |

---

## 附录 A: BagelGame 可复用技术点

基于对 BagelGame 仓库的分析，以下现有技术可直接复用：

| 技术 | BagelGame 中的使用 | 数字孪生中的复用 |
|------|-------------------|------------------|
| Unity Input System | `PlayInputActions` 键鼠/手柄输入 | 扩展为桌面+VR 双模式输入 |
| UI Toolkit (UXML/USS) | 全部 UI 均用 UI Toolkit 构建 | 数字孪生 HUD 使用相同技术栈 |
| 状态机模式 | `PlayManagerState` 游戏状态管理 | `ConnectionStatus` / 系统状态管理 |
| Cinemachine | `PlayCamera` 多虚拟相机切换 | 桌面/VR 相机切换 |
| URP 渲染管线 | 全局 URP 配置 | 点云 Shader 基于 URP |
| MonoBehaviour 架构 | 所有游戏脚本 | 数字孪生各 Manager/Controller |
| ScriptableObject | 游戏数据配置 | `DigitalTwinConfig` 系统配置 |
| 测试框架 | `Assets/Tests/` 完整测试套件 | 数字孪生单元测试 |

---

## 附录 B: 术语表

| 缩写 | 全称 | 中文 |
|------|------|------|
| PLC | Programmable Logic Controller | 可编程逻辑控制器 |
| FK | Forward Kinematics | 正向运动学 |
| IK | Inverse Kinematics | 逆向运动学 |
| DH | Denavit-Hartenberg | DH 参数 |
| EE | End Effector | 末端执行器 |
| DoF | Degrees of Freedom | 自由度 |
| URP | Universal Render Pipeline | 通用渲染管线 |
| HUD | Head-Up Display | 抬头显示 |
| OPC UA | Open Platform Communications Unified Architecture | 开放平台通信统一架构 |
| URDF | Unified Robot Description Format | 统一机器人描述格式 |

---

*文档结束 — v1.0*
