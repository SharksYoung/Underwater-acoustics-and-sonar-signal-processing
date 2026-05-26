# 水声信号处理仿真系统 - Code Wiki

## 1. 项目概述

本项目是一个完整的MATLAB水声信号处理仿真系统，用于模拟和分析海洋环境中的声学现象，包括声速计算、噪声估计、声衰减、混响效应、后向散射、信号处理以及信噪比（SNR）计算等功能。

### 1.1 项目特点
- 完整的海洋声学模型库
- 多种声衰减模型（Thorp、Schulkin-Marsh、Francois & Garrison）
- 表面、海底和体积混响计算
- 环境噪声模型
- 信号处理与波束成形
- 综合SNR仿真

## 2. 项目架构

```
水声信号处理仿真系统
├── 基础物理模型
│   ├── speedOfSound.m          # 声速计算
│   ├── Atten_Schulkin_Marsh.m  # Schulkin-Marsh声衰减模型
│   ├── Noise_Level.m           # 环境噪声计算
│
├── 混响与散射模型
│   ├── Surface_Reverberation.m    # 表面混响强度
│   ├── Bottom_Reverberation.m     # 海底混响强度
│   ├── Volume_Reverberation.m     # 体积混响强度
│   ├── surfaceBackScattering.m    # 表面后向散射
│   ├── BottomBackScattering.m     # 海底后向散射
│   ├── volumeBackScattering.m     # 体积后向散射
│
├── 信号处理工具
│   ├── nonlinear.m         # 非线性处理
│   ├── magnify.m           # 图形放大工具
│
└── 使用示例 (USP系列)
    ├── USP1_*.m            # 声速分析
    ├── USP2_*.m            # 声衰减模型比较
    ├── USP3_*.m            # 混响与散射分析
    ├── USP4_*.m            # 噪声分析
    ├── USP5.m              # SNR综合仿真
    ├── USP7_*.m            # 波束成形
    └── USP8_*.m            # 信号时域/频域分析
```

## 3. 主要模块职责

### 3.1 基础物理模型模块

#### speedOfSound.m
- **职责**：计算海洋中的声速
- **输入参数**：
  - S：盐度 (psu)
  - T：温度 (°C)
  - Z：深度 (m)
- **输出**：声速 c (m/s)

#### Atten_Schulkin_Marsh.m
- **职责**：使用Schulkin-Marsh模型计算声衰减系数
- **输入参数**：
  - f：频率 (Hz)
  - S：盐度 (psu)
  - T：温度 (°C)
  - Zmax：最大深度 (m)
- **输出**：衰减系数 A (dB/km)

#### Noise_Level.m
- **职责**：计算海洋环境各向同性噪声级
- **输入参数**：
  - f：频率 (Hz)
  - Vw：风速 (kn)
- **输出**：噪声级 NL (dB)
- **包含噪声源**：
  - 船舶交通噪声
  - 湍流噪声
  - 海况噪声
  - 热噪声
  - 平台自噪声（禁用）
  - 生物噪声（禁用）

### 3.2 混响与散射模块

#### Surface_Reverberation.m
- **职责**：计算海面混响强度
- **输入参数**：
  - f：频率 (Hz)
  - Vw：风速 (kn)
  - g：掠射角 (rad)
- **输出**：表面混响强度 Ss (dB/m²)

#### Bottom_Reverberation.m
- **职责**：计算海底混响强度
- **输入参数**：
  - f：频率 (Hz)
  - bt：底质类型（1=泥，2=沙，3=砾石）
  - g：掠射角 (rad)
- **输出**：海底混响强度 Sb (dB/m²)

#### Volume_Reverberation.m
- **职责**：计算体积混响强度
- **输入参数**：
  - f：频率 (Hz)
  - Pd：生物密度 ('1', '0.5', 或其他)
- **输出**：体积混响强度 Sv (dB/m³)

### 3.3 信号处理模块

#### magnify.m
- **职责**：提供MATLAB图形的交互式放大功能
- **特性**：鼠标交互放大、缩放倍数调整、框大小调整

## 4. 关键函数说明

### 4.1 核心计算函数

| 函数名 | 文件路径 | 功能描述 |
|--------|----------|----------|
| speedOfSound | [speedOfSound.m](file:///workspace/speedOfSound.m) | 计算海洋声速 |
| Noise_Level | [Noise_Level.m](file:///workspace/Noise_Level.m) | 计算环境噪声级 |
| Atten_Schulkin_Marsh | [Atten_Schulkin_Marsh.m](file:///workspace/Atten_Schulkin_Marsh.m) | Schulkin-Marsh衰减模型 |
| Surface_Reverberation | [Surface_Reverberation.m](file:///workspace/Surface_Reverberation.m) | 海面混响强度 |
| Bottom_Reverberation | [Bottom_Reverberation.m](file:///workspace/Bottom_Reverberation.m) | 海底混响强度 |
| Volume_Reverberation | [Volume_Reverberation.m](file:///workspace/Volume_Reverberation.m) | 体积混响强度 |
| surfaceBackScattering | [surfaceBackScattering.m](file:///workspace/surfaceBackScattering.m) | 海面后向散射 |
| BottomBackScattering | [BottomBackScattering.m](file:///workspace/BottomBackScattering.m) | 海底后向散射 |
| volumeBackScattering | [volumeBackScattering.m](file:///workspace/volumeBackScattering.m) | 体积后向散射 |

### 4.2 USP示例函数说明

#### USP1_1.m
- **功能**：分析温度、盐度和深度对声速的影响
- **输出**：多子图声速剖面

#### USP2_1.m
- **功能**：比较三种声衰减模型（Thorp、Schulkin-Marsh、Francois & Garrison）
- **输出**：对数坐标衰减系数曲线

#### USP3_1.m
- **功能**：分析表面后向散射随频率、风速和掠射角的变化
- **输出**：多子图后向散射曲线

#### USP5.m
- **功能**：综合信噪比(SNR)仿真，考虑各种环境因素
- **输入**：底质类型、风速、生物密度等
- **输出**：多幅SNR热力图

#### USP7_1.m
- **功能**：计算不同阵元间距下的线阵波束图案
- **参数**：阵元数、kd间距
- **输出**：波束方向图

#### USP8_1.m
- **功能**：信号时域和频域分析
- **分析信号**：矩形脉冲、LFM矩形包络、LFM高斯包络
- **输出**：时域波形和频谱图

## 5. 依赖关系

### 5.1 函数调用关系

```
USP5.m (综合SNR仿真)
├── speedOfSound.m
├── Atten_Schulkin_Marsh.m
├── Noise_Level.m
├── Bottom_Reverberation.m
├── Surface_Reverberation.m
└── Volume_Reverberation.m

USP3_1.m (表面散射分析)
└── surfaceBackScattering.m

USP1_1.m (声速分析)
└── speedOfSound.m
```

### 5.2 环境依赖

- **MATLAB版本**：R2016b或更高版本
- **工具箱**：无需额外工具箱，使用基础MATLAB功能

## 6. 项目运行方式

### 6.1 运行单个示例

在MATLAB命令窗口中直接运行对应的USP文件：

```matlab
% 运行声速分析示例
USP1_1

% 运行衰减模型比较示例
USP2_1

% 运行综合SNR仿真
USP5
```

### 6.2 调用核心函数

```matlab
% 计算声速
c = speedOfSound(35, 15, 100);  % 盐度35psu，温度15°C，深度100m

% 计算噪声级
NL = Noise_Level(1000, 10);     % 频率1kHz，风速10kn

% 计算衰减系数
alpha = Atten_Schulkin_Marsh(10000, 35, 15, 1000);

% 计算表面混响强度
Ss = Surface_Reverberation(10000, 10, deg2rad(30));
```

### 6.3 主要参数说明

| 参数名 | 含义 | 典型值范围 | 单位 |
|--------|------|------------|------|
| S | 盐度 | 10-35 | psu |
| T | 温度 | 0-30 | °C |
| Z | 深度 | 0-1000 | m |
| f | 频率 | 0.1-1000 | kHz |
| Vw | 风速 | 5-40 | kn |
| bt | 底质类型 | 1-3 | - (1=泥, 2=沙, 3=砾石) |

## 7. 文件索引

| 文件名 | 类型 | 描述 |
|--------|------|------|
| [speedOfSound.m](file:///workspace/speedOfSound.m) | 核心函数 | 声速计算 |
| [Atten_Schulkin_Marsh.m](file:///workspace/Atten_Schulkin_Marsh.m) | 核心函数 | Schulkin-Marsh衰减模型 |
| [Noise_Level.m](file:///workspace/Noise_Level.m) | 核心函数 | 环境噪声计算 |
| [Surface_Reverberation.m](file:///workspace/Surface_Reverberation.m) | 核心函数 | 表面混响 |
| [Bottom_Reverberation.m](file:///workspace/Bottom_Reverberation.m) | 核心函数 | 海底混响 |
| [Volume_Reverberation.m](file:///workspace/Volume_Reverberation.m) | 核心函数 | 体积混响 |
| [surfaceBackScattering.m](file:///workspace/surfaceBackScattering.m) | 核心函数 | 表面后向散射 |
| [BottomBackScattering.m](file:///workspace/BottomBackScattering.m) | 核心函数 | 海底后向散射 |
| [volumeBackScattering.m](file:///workspace/volumeBackScattering.m) | 核心函数 | 体积后向散射 |
| [magnify.m](file:///workspace/magnify.m) | 工具函数 | 图形放大工具 |
| [USP1_1.m](file:///workspace/USP1_1.m) | 示例 | 声速分析 |
| [USP1_2.m](file:///workspace/USP1_2.m) | 示例 | 声速分析2 |
| [USP2_1.m](file:///workspace/USP2_1.m) | 示例 | 衰减模型比较 |
| [USP2_2.m](file:///workspace/USP2_2.m) | 示例 | 衰减分析2 |
| [USP2_3.m](file:///workspace/USP2_3.m) | 示例 | 衰减分析3 |
| [USP2_4.m](file:///workspace/USP2_4.m) | 示例 | 衰减分析4 |
| [USP2_5.m](file:///workspace/USP2_5.m) | 示例 | 衰减分析5 |
| [USP3_1.m](file:///workspace/USP3_1.m) | 示例 | 表面散射分析 |
| [USP3_2.m](file:///workspace/USP3_2.m) | 示例 | 散射分析2 |
| [USP3_3.m](file:///workspace/USP3_3.m) | 示例 | 散射分析3 |
| [USP3_4.m](file:///workspace/USP3_4.m) | 示例 | 散射分析4 |
| [USP3_5.m](file:///workspace/USP3_5.m) | 示例 | 散射分析5 |
| [USP3_5_bestway.m](file:///workspace/USP3_5_bestway.m) | 示例 | 散射分析最佳实践 |
| [USP4_1.m](file:///workspace/USP4_1.m) | 示例 | 噪声分析 |
| [USP4_2.m](file:///workspace/USP4_2.m) | 示例 | 噪声分析2 |
| [USP5.m](file:///workspace/USP5.m) | 示例 | 综合SNR仿真 |
| [usp5_1.m](file:///workspace/usp5_1.m) | 示例 | SNR分析1 |
| [usp6.m](file:///workspace/usp6.m) | 示例 | 分析6 |
| [usp6_anotherWay.m](file:///workspace/usp6_anotherWay.m) | 示例 | 分析6替代方法 |
| [USP7_1.m](file:///workspace/USP7_1.m) | 示例 | 波束成形1 |
| [USP7_2.m](file:///workspace/USP7_2.m) | 示例 | 波束成形2 |
| [USP7_3.m](file:///workspace/USP7_3.m) | 示例 | 波束成形3 |
| [USP7_4.m](file:///workspace/USP7_4.m) | 示例 | 波束成形4 |
| [USP8_1.m](file:///workspace/USP8_1.m) | 示例 | 信号时域/频域分析1 |
| [USP8_2.m](file:///workspace/USP8_2.m) | 示例 | 信号时域/频域分析2 |
| [nonlinear.m](file:///workspace/nonlinear.m) | 工具函数 | 非线性处理 |

---

*最后更新：2026-05-26*
