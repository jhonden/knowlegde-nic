# NIC 包结构示例

## 示例 1: 简单的 NIC 包结构

```
my_nic_package.tar.gz
├── neinfo.txt
├── my_package_report.tar.gz
└── vUGW_1_IP_192_168_1_1_PPR_UGW01/
    ├── dataconfiguration/
    │   └── mmlconf_ugw_v1.0.0.tar.gz
    ├── dynamic_mml/
    │   └── dynamic_ugw_20250320_211518.txt
    └── statistics/
        └── stats_20250320_211518.csv
```

### neinfo.txt 内容

```text
# 网元信息配置文件
# 格式: 网元名称 网元类型_网元实例ID 分组ID IP地址

PPR_UGW01 vUGW_1 1 192.168.1.1
```

### TaskExtValue.xml 内容

```xml
<?xml version="1.0" encoding="UTF-8"?>
<task>
    <CollectRange>2025-03-20 21:15:18|2025-03-21 21:15:18</CollectRange>
    <AnonymousAuthMode>false</AnonymousAuthMode>
</task>
```

**说明：**
- 采集时间范围：24 小时（满足网优评估要求）
- 匿名化模式：false（非匿名化，满足网优评估要求）

---

## 示例 2: 包含多个网元的 NIC 包

```
multi_ne_nic_package.tar.gz
├── neinfo.txt
├── multi_report.tar.gz
├── vUGW_1_IP_192_168_1_1_PPR_UGW01/
│   ├── omo/mml/omo_config.txt
│   ├── ugw/mml/mmlconf_ugw_20250320.txt
│   ├── vnrs/mml/vnrs_config.txt
│   └── 0/mml/m0_config.txt
├── vCG_1_IP_192_168_1_2_PPR_CGW01/
│   ├── cg/mml/cg_config.txt
│   ├── vnrs/mml/vnrs_config.txt
│   └── 0/mml/m0_config.txt
├── ATS_1_IP_10_140_1_1_PPR_ATS01/
│   └── dataconfiguration/
│       └── ALLME_20250320_211518.txt
└── CSCF_1_IP_10_140_1_2_PPR_CSCF01/
    └── dataconfiguration/
        └── mmlconfig_cscf_v1.0.0.zip
```

### neinfo.txt 内容

```text
PPR_UGW01 vUGW_1 1 192.168.1.1
PPR_CGW01 vCG_1 1 192.168.1.2
PPR_ATS01 ATS_1 1 10.140.1.1
PPR_CSCF01 CSCF_1 1 10.140.1.2
```

---

## 示例 3: vUGW 的不同部署模式

### CGW 模式部署

```
vUGW_1_IP_192_168_1_1_UGW_CGW01/
├── omo/mml/
│   └── omo_config.txt
├── cgw/mml/
│   └── mmlconf_cgw_20250320.txt
├── vnrs/mml/
│   └── vnrs_config.txt
└── 0/mml/
    └── m0_config.txt
```

**校验结果：** 通过（CGW 模式完整）

---

### DGW 模式部署

```
vUGW_1_IP_192_168_1_1_UGW_DGW01/
├── omo/mml/
│   └── omo_config.txt
├── dgw/mml/
│   └── mmlconf_dgw_20250320.txt
├── vnrs/mml/
│   └── vnrs_config.txt
└── 0/mml/
    └── m0_config.txt
```

**校验结果：** 通过（DGW 模式完整）

---

### UGW 模式部署

```
vUGW_1_IP_192_168_1_1_UGW_UGW01/
├── omo/mml/
│   └── omo_config.txt
├── ugw/mml/
│   └── mmlconf_ugw_20250320.txt
├── vnrs/mml/
│   └── vnrs_config.txt
└── 0/mml/
    └── m0_config.txt
```

**校验结果：** 通过（UGW 模式完整）

---

## 示例 4: 不完整的 NIC 包（校验失败）

```
incomplete_nic_package.tar.gz
├── neinfo.txt
└── vUGW_1_IP_192_168_1_1_PPR_UGW01/
    ├── omo/mml/
    │   └── omo_config.txt
    ├── ugw/mml/
    │   └── mmlconf_ugw_20250320.txt
    └── vnrs/mml/
        └── vnrs_config.txt
```

### neinfo.txt 内容

```text
PPR_UGW01 vUGW_1 1 192.168.1.1
```

**校验结果：** 失败

**失败原因：** 缺少 `0/mml/*.txt` 路径

**缺失路径：** `0/mml/*.txt`

---

## 示例 5: 采集时间不足的 NIC 包

### TaskExtValue.xml 内容

```xml
<?xml version="1.0" encoding="UTF-8"?>
<task>
    <CollectRange>2025-03-20 21:15:18|2025-03-21 09:15:18</CollectRange>
    <AnonymousAuthMode>false</AnonymousAuthMode>
</task>
```

**采集时间范围：**
- 开始时间：2025-03-20 21:15:18
- 结束时间：2025-03-21 09:15:18
- 总时长：12 小时

**校验结果：** 失败

**失败原因：** 采集时间范围不足 24 小时（实际：12 小时）

---

## 示例 6: 匿名化采集的 NIC 包

### TaskExtValue.xml 内容

```xml
<?xml version="1.0" encoding="UTF-8"?>
<task>
    <CollectRange>2025-03-20 21:15:18|2025-03-22 21:15:18</CollectRange>
    <AnonymousAuthMode>true</AnonymousAuthMode>
</task>
```

**采集时间范围：**
- 开始时间：2025-03-20 21:15:18
- 结束时间：2025-03-22 21:15:18
- 总时长：48 小时

**匿名化模式：** true

**校验结果：** 失败

**失败原因：** 使用匿名化模式，无法满足网优评估需求

---

## 示例 7: 包含不支持网元类型的 NIC 包

### neinfo.txt 内容

```text
PPR_UGW01 vUGW_1 1 192.168.1.1
PPR_CGW01 vCG_1 1 192.168.1.2
PPR_XYZ01 XYZ_1 1 10.0.0.1
```

**校验结果：** 部分失败

**不支持的网元类型：**
- `XYZ_1`（第 3 行）

**警告：** 发现不支持的网元类型 XYZ，跳过校验

---

## 示例 8: 包含注释和空行的 neinfo.txt

```text
# 生产环境网元配置
# 自动生成于: 2025-03-20

PPR_UGW01 vUGW_1 1 192.168.1.1
PPR_CGW01 vCG_1 1 192.168.1.2

# 测试环境网元
PPR_ATS01 ATS_1 2 10.140.1.1

PPR_CSCF01 CSCF_1 2 10.140.1.2
```

**说明：**
- 以 `#` 开头的行会被视为注释，忽略
- 空行会被忽略
- 有效配置行：4 个网元

---

## 示例 9: UDM 网元的特殊文件命名

```
UDM_1_IP_172_16_0_10_PPR_UDM01/
└── UDM/
    └── MML/
        └── MMLConfig/
            ├── UDM_MDM_v1.0.0.zip
            ├── UDM_UDM_20250320.tar.gz
            └── ALLME_20250320_211518.txt
```

**文件匹配：**
- `*_MDM_*.zip` → `UDM_MDM_v1.0.0.zip` ✓
- `*_UDM_*.tar.gz` → `UDM_UDM_20250320.tar.gz` ✓
- `ALLME_*.txt` → `ALLME_20250320_211518.txt` ✓

**校验结果：** 通过

---

## 示例 10: 完整的 NIC 包结构（多网元、多类型）

```
complete_nic_package.tar.gz
├── neinfo.txt
├── report.tar.gz
├── vUGW_1_IP_192_168_1_1_PPR_UGW01/
│   ├── omo/mml/omo_config.txt
│   ├── ugw/mml/mmlconf_ugw_20250320.txt
│   ├── vnrs/mml/vnrs_config.txt
│   ├── 0/mml/m0_config.txt
│   ├── dynamic_mml/dynamic_ugw.txt
│   └── statistics/stats_ugw.csv
├── vCG_1_IP_192_168_1_2_PPR_CGW01/
│   ├── cg/mml/cg_config.txt
│   ├── vnrs/mml/vnrs_config.txt
│   ├── 0/mml/m0_config.txt
│   ├── dynamic_mml/dynamic_cg.txt
│   └── statistics/stats_cg.csv
├── ATS_1_IP_10_140_1_1_PPR_ATS01/
│   ├── dataconfiguration/ALLME_20250320_211518.txt
│   ├── dynamic_mml/dynamic_ats.txt
│   └── statistics/stats_ats.csv
├── CSCF_1_IP_10_140_1_2_PPR_CSCF01/
│   ├── dataconfiguration/mmlconfig_cscf_v1.0.0.zip
│   ├── dynamic_mml/dynamic_cscf.txt
│   └── statistics/stats_cscf.csv
├── UDM_1_IP_172_16_0_10_PPR_UDM01/
│   ├── UDM/MML/MMLConfig/UDM_MDM_v1.0.0.zip
│   ├── dynamic_mml/dynamic_udm.txt
│   └── statistics/stats_udm.csv
├── HSS9860_1_IP_172_16_0_20_PPR_HSS01/
│   ├── dataconfiguration/mmlconfig_hss.tar.gz
│   ├── dynamic_mml/dynamic_hss.txt
│   └── statistics/stats_hss.csv
└── UPCF_1_IP_172_16_0_30_PPR_UPCF01/
    ├── UPCF/dataconfiguration/ALLMML/mmlconfig_upcf.zip
    ├── dynamic_mml/dynamic_upcf.txt
    └── statistics/stats_upcf.csv
```

### neinfo.txt 内容

```text
PPR_UGW01 vUGW_1 1 192.168.1.1
PPR_CGW01 vCG_1 1 192.168.1.2
PPR_ATS01 ATS_1 1 10.140.1.1
PPR_CSCF01 CSCF_1 1 10.140.1.2
PPR_UDM01 UDM_1 1 172.16.0.10
PPR_HSS01 HSS9860_1 1 172.16.0.20
PPR_UPCF01 UPCF_1 1 172.16.0.30
```

### TaskExtValue.xml 内容

```xml
<?xml version="1.0" encoding="UTF-8"?>
<task>
    <CollectRange>2025-03-20 21:15:18|2025-03-23 21:15:18</CollectRange>
    <AnonymousAuthMode>false</AnonymousAuthMode>
</task>
```

**校验结果：** 通过

**通过原因：**
- neinfo.txt 格式正确
- 所有网元类型均在支持列表中
- 所有网元数据文件夹均存在
- 采集时间范围：72 小时（≥ 24 小时）
- 非匿名化采集模式
- 所有静态 MML 配置文件均存在
