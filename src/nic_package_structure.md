# NIC 数据包结构

本文档描述网元（Network Element, NE）NIC 数据包的完整文件结构和组织方式。

## 1. NIC 包整体结构

```
nic_package.tar.gz
├── neinfo.txt                      # 网元信息文件（必需）
├── report.tar.gz                   # 报告文件（可选）
└── [网元数据文件夹]                 # 每个网元对应一个文件夹
    ├── {ne_type}_{instance_id}_IP_{ip_formatted}_{name}/
    └── ...
```

### 1.1 neinfo.txt（必需）

网元信息文件，包含所有网元的基本信息。

**文件格式：**
```
网元名称 网元类型_网元实例ID 分组ID IP地址
```

**示例：**
```
PPR_UGW01 UDG_1 1 10.140.1.1
PPR_ATS01 ATS_1 1 10.140.1.2
```

**字段说明：**
- `网元名称`: 网元实例的名称
- `网元类型_网元实例ID`: 网元类型和实例ID的组合，使用下划线分隔
- `分组ID`: 网元所属的分组标识
- `IP地址`: 网元的IP地址

**注意事项：**
- 以 `#` 开头的行为注释
- 空行会被忽略
- 每行字段之间使用多个空格分隔

### 1.2 report.tar.gz（可选）

报告文件，包含采集任务的参数信息。

**内部结构：**
```
report.tar.gz
└── taskparam/
    └── TaskExtValue.xml    # 采集扩展参数
```

**TaskExtValue.xml 关键标签：**
- `CollectRange`: 采集时间范围，格式：`开始时间|结束时间`
  - 时间格式：`YYYY-MM-DD HH:MM:SS`
  - 示例：`2025-03-20 21:15:18|2025-03-21 21:15:18`
- `AnonymousAuthMode`: 匿名化采集模式
  - `true`: 匿名化模式（不支持网优评估）
  - `false`: 非匿名化模式（支持网优评估）

**采集时间校验规则：**
- 最小采集时间范围：24 小时
- 采集时间不足 24 小时的包无法满足网优评估要求

## 2. 支持的网元类型

| 网元类型 | 说明 | 静态MML校验 |
|---------|------|------------|
| UNC | 统一网络控制器 | ✓ |
| UDG | 统一数据网关 | ✓ |
| vCG | 虚拟呼叫网关 | ✓ (自定义) |
| vUGW | 虚拟通用网关 | ✓ (自定义) |
| vUSN | 虚拟用户会话节点 | ✓ (自定义) |
| ATS | 应用接入网关 | ✓ |
| CSCF | 呼叫会话控制功能 | ✓ |
| CloudSE2980 | 云安全引擎 | ✓ |
| SE2900 | 安全引擎 | ✓ |
| CCF | 核心云功能 | ✓ |
| SPSV3 | 安全策略服务器V3 | ✓ |
| USC | 统一服务控制 | ✓ |
| HSS9860 | 归属用户服务器 | ✓ |
| UDM | 统一数据管理 | ✓ |
| UPCC | 统一策略和计费控制 | ✓ |
| UPCF | 统一策略控制功能 | ✓ |
| ENS | 事件通知服务 | ✓ |
| USCDB | 用户数据库 | ✓ (自定义) |
| CSP | 云服务提供商 | ✗ (不需要) |
| CGPOMU | 集群网关操作维护单元 | ✗ (不需要) |

## 3. 网元数据文件夹

### 3.1 文件夹命名规则

**格式：**
```
{ne_type}_{instance_id}_IP_{ip_formatted}_{name}
```

**说明：**
- `ne_type`: 网元类型
- `instance_id`: 网元实例ID
- `ip_formatted`: IP地址中的点替换为下划线
- `name`: 网元名称

**示例：**
```
vUGW_1_IP_192_168_1_1_UGW01
ATS_1_IP_10_140_1_2_PPR_ATS01
```

### 3.2 文件夹内部结构

每个网元数据文件夹包含以下标准目录：

```
{ne_type}_{instance_id}_IP_{ip_formatted}_{name}/
├── dataconfiguration/    # 静态MML配置
├── dynamic_mml/        # 动态MML配置（某些网元）
└── statistics/         # 话统文件（某些网元）
```

## 4. 静态 MML 配置结构

### 4.1 普通网元类型（使用 any/all 匹配模式）

以下网元使用标准路径匹配模式：

| 网元类型 | 静态配置路径 | 文件匹配模式 |
|---------|------------|-----------|
| ATS | `dataconfiguration/` | `*.tar.gz`, `*.zip`, `ALLME_*.txt` |
| CSCF | `dataconfiguration/` | `*.tar.gz`, `*.zip`, `ALLME_*.txt` |
| SE2900 | `dataconfiguration/` | `*.zip`, `*.txt`, `*.tar.gz` |
| CloudSE2980 | `dataconfiguration/` | `*.txt`, `*.tar.gz`, `*.zip` |
| SPSV3 | `dataconfiguration/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |
| USC | `USC/conf/` | `*.tar.gz`, `*.zip`, `ALLME_*.txt` |
| UNC | `CSP/Configuration/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |
| UDG | `CSP/Configuration/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |
| UPCC | `UPCC/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |
| UPCF | `UPCF/dataconfiguration/ALLMML/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |
| HSS9860 | `dataconfiguration/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |
| UDM | `UDM/MML/MMLConfig/` | `*_MDM_*.zip`, `*_UDM_*.tar.gz`, `ALLME_*.txt` |
| ENS | `dataconfiguration/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |
| CCF | `dataconfiguration/` | `*.zip`, `*.tar.gz`, `ALLME_*.txt` |

### 4.2 vCG（使用自定义校验）

**必需路径（必须全部存在）：**
```
cg/mml/*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

### 4.3 vUGW（使用自定义校验，支持3种部署模式）

vUGW 支持三种部署模式：CGW、DGW、UGW。任意一种模式完整即通过校验。

**CGW 模式：**
```
omo/mml/*.txt
cgw/mml/mmlconf_cgw_*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

**DGW 模式：**
```
omo/mml/*.txt
dgw/mml/mmlconf_dgw_*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

**UGW 模式：**
```
omo/mml/*.txt
ugw/mml/mmlconf_ugw_*.txt
vnrs/mml/*.txt
0/mml/*.txt
```

### 4.4 vUSN（使用自定义校验）

**必需路径：**（具体路径待补充）

### 4.5 USCDB（使用自定义校验，两套校验规则）

**两套校验规则：**（具体规则待补充）

## 5. 文件匹配模式说明

### 5.1 通配符模式

- `*.tar.gz`: 匹配所有 .tar.gz 扩展名的文件
- `*.zip`: 匹配所有 .zip 扩展名的文件
- `*.txt`: 匹配所有 .txt 扩展名的文件
- `ALLME_*.txt`: 匹配以 ALLME_ 开头的 .txt 文件
- `*_MDM_*.zip`: 匹配包含 _MDM_ 的 .zip 文件

### 5.2 匹配模式

- **any**: 匹配任意一个文件模式即通过
- **all**: 所有文件模式都必须匹配

## 6. 校验规则

### 6.1 NIC 包级校验

| 校验项 | 说明 | 校验结果 |
|-------|------|---------|
| neinfo.txt 存在性 | 检查是否存在 neinfo.txt 文件 | 必需 |
| 网元类型支持性 | 检查所有网元类型是否在支持列表中 | 部分/全部支持 |
| 网元数据文件夹存在性 | 检查 neinfo.txt 中的每个网元是否有对应的数据文件夹 | 必需 |
| 采集时间范围 | 检查采集时间是否 ≥ 24 小时 | ≥ 24小时 |
| 匿名化模式 | 检查是否为非匿名化模式 | false |

### 6.2 网元级校验

| 校验项 | 说明 |
|-------|------|
| 静态 MML 配置 | 检查静态配置文件是否存在 |
| 采集场景校验 | 检查采集场景是否完整（待补充） |

## 7. 文件编码

- neinfo.txt：优先使用 UTF-8 编码，如果解析失败则尝试 GBK 编码
- TaskExtValue.xml：UTF-8 编码

## 8. 常见错误

### 8.1 缺失文件

- neinfo.txt 不存在：无法解析网元信息
- 网元数据文件夹缺失：对应网元的数据不完整

### 8.2 格式错误

- neinfo.txt 格式错误：每行至少需要 4 个字段
- 时间范围格式错误：必须使用 `YYYY-MM-DD HH:MM:SS|YYYY-MM-DD HH:MM:SS` 格式

### 8.3 校验失败

- 采集时间不足：采集时间小于 24 小时
- 匿名化采集：使用匿名化模式，无法满足网优评估需求
- 静态配置缺失：静态 MML 配置文件不存在
