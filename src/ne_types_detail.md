# 网元类型详细说明

## 1. 核心控制面网元

### 1.1 CSCF (Call Session Control Function)

**说明：** 呼叫会话控制功能，负责 SIP 信令处理和会话控制。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.tar.gz`
- `*.zip`
- `ALLME_*.txt`

---

### 1.2 ATS (Application Traffic Server)

**说明：** 应用接入网关，负责业务接入和流量控制。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.tar.gz`
- `*.zip`
- `ALLME_*.txt`

---

### 1.3 UNC (Unified Network Controller)

**说明：** 统一网络控制器，负责网络资源管理和调度。

**静态配置路径：**
```
CSP/Configuration/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

### 1.4 UDG (Unified Data Gateway)

**说明：** 统一数据网关，负责数据转发和路由。

**静态配置路径：**
```
CSP/Configuration/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

## 2. 网关类网元

### 2.1 vUGW (Virtual Universal Gateway)

**说明：** 虚拟通用网关，支持 CGW/DGW/UGW 三种部署模式。

**部署模式：**

#### CGW (Call Gateway) 模式
```
omo/mml/*.txt
cgw/mml/mmlconf_cgw_*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

#### DGW (Data Gateway) 模式
```
omo/mml/*.txt
dgw/mml/mmlconf_dgw_*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

#### UGW (Unified Gateway) 模式
```
omo/mml/*.txt
ugw/mml/mmlconf_ugw_*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

**校验规则：** 任意一种部署模式完整即通过校验。

---

### 2.2 vCG (Virtual Call Gateway)

**说明：** 虚拟呼叫网关。

**必需路径：**
```
cg/mml/*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

---

## 3. 用户数据管理类网元

### 3.1 vUSN (Virtual User Session Node)

**说明：** 虚拟用户会话节点，负责用户会话管理。

**配置校验：** 使用自定义校验器

---

### 3.2 USCDB (User Service Database)

**说明：** 用户数据库，存储用户服务数据。

**配置校验：** 使用自定义校验器，支持两套校验规则

---

### 3.3 USC (Unified Service Control)

**说明：** 统一服务控制。

**静态配置路径：**
```
USC/conf/
```

**文件匹配模式：**
- `*.tar.gz`
- `*.zip`
- `ALLME_*.txt`

---

### 3.4 HSS9860 (Home Subscriber Server)

**说明：** 归属用户服务器，存储用户签约数据。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

### 3.5 UDM (Unified Data Management)

**说明：** 统一数据管理，5G 核心网的用户数据管理功能。

**静态配置路径：**
```
UDM/MML/MMLConfig/
```

**文件匹配模式：**
- `*_MDM_*.zip`
- `*_UDM_*.tar.gz`
- `ALLME_*.txt`

---

## 4. 策略和计费类网元

### 4.1 UPCC (Unified Policy and Charging Control)

**说明：** 统一策略和计费控制。

**静态配置路径：**
```
UPCC/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

### 4.2 UPCF (Unified Policy Control Function)

**说明：** 统一策略控制功能，5G 核心网的策略控制功能。

**静态配置路径：**
```
UPCF/dataconfiguration/ALLMML/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

## 5. 安全类网元

### 5.1 SE2900 (Security Engine)

**说明：** 安全引擎，提供网络安全功能。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.zip`
- `*.txt`
- `*.tar.gz`

---

### 5.2 CloudSE2980 (Cloud Security Engine)

**说明：** 云安全引擎，提供云环境安全功能。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.txt`
- `*.tar.gz`
- `*.zip`

---

### 5.3 SPSV3 (Security Policy Server V3)

**说明：** 安全策略服务器 V3。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

## 6. 核心云功能类网元

### 6.1 CCF (Core Cloud Function)

**说明：** 核心云功能。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

### 6.2 ENS (Event Notification Service)

**说明：** 事件通知服务。

**静态配置路径：**
```
dataconfiguration/
```

**文件匹配模式：**
- `*.zip`
- `*.tar.gz`
- `ALLME_*.txt`

---

## 7. 不需要静态 MML 校验的网元

### 7.1 CSP (Cloud Service Provider)

**说明：** 云服务提供商。

**静态配置校验：** 不需要

---

### 7.2 CGPOMU (Cluster Gateway Operation and Maintenance Unit)

**说明：** 集群网关操作维护单元。

**静态配置校验：** 不需要

---

## 8. 网元实例ID说明

网元实例ID用于标识同一类型网元的多个实例，通常从 1 开始递增。

**示例：**
- `vUGW_1`: vUGW 的第 1 个实例
- `vUGW_2`: vUGW 的第 2 个实例
- `ATS_1`: ATS 的第 1 个实例

---

## 9. 网元分组ID说明

网元分组ID用于标识网元所属的分组，便于进行分批管理。

**常见分组：**
- `1`: 生产环境
- `2`: 测试环境
- 其他自定义分组

---

## 10. IP地址格式化

在网元数据文件夹命名中，IP地址的点（.）会被替换为下划线（_）。

**示例：**
- `192.168.1.1` → `192_168_1_1`
- `10.140.1.2` → `10_140_1_2`
- `172.16.0.100` → `172_16_0_100`
