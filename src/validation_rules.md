# NIC 包校验规则参考

## 1. 校验规则配置格式

### 1.1 YAML 配置文件结构

```yaml
static_mml_rules:
  # 网元类型规则
  {ne_type}:
    # 匹配模式: any/all/custom
    match_mode: string

    # 自定义校验器（仅 match_mode: custom 时需要）
    custom_validator: string

    # 是否必需校验
    required: boolean

    # 描述信息
    description: string

    # 路径（仅 match_mode: any/all 时需要）
    path: string

    # 文件匹配模式（仅 match_mode: any/all 时需要）
    patterns:
      - string
```

---

## 2. 校验规则示例

### 2.1 普通网元（any 模式）

```yaml
ATS:
  path: "dataconfiguration"
  patterns:
    - "*.tar.gz"
    - "*.zip"
    - "ALLME_*.txt"
  match_mode: any
  required: true
  description: "Static MML Configuration"
```

**校验逻辑：** 在 `dataconfiguration` 目录下，匹配任意一个文件模式即通过。

---

### 2.2 普通网元（all 模式）

```yaml
CUSTOM_NE:
  path: "custom/path"
  patterns:
    - "config_a.txt"
    - "config_b.txt"
    - "config_c.txt"
  match_mode: all
  required: true
  description: "All configurations required"
```

**校验逻辑：** 在 `custom/path` 目录下，所有文件模式都必须匹配才通过。

---

### 2.3 自定义校验网元

```yaml
vUGW:
  match_mode: custom
  custom_validator: vUGW_validator
  required: true
  description: "Static MML Configuration (vUGW - supports CGW/DGW/UGW deployment modes)"
```

**校验逻辑：** 使用 `vUGW_validator.py` 中的自定义校验函数。

---

## 3. 匹配模式说明

### 3.1 any 模式

**规则：** 匹配任意一个文件模式即通过校验。

**示例：**
```yaml
path: "dataconfiguration"
patterns:
  - "*.tar.gz"
  - "*.zip"
  - "ALLME_*.txt"
match_mode: any
```

**校验结果：**
- 存在 `dataconfig.tar.gz` → 通过 ✓
- 存在 `ALLME_20250320.txt` → 通过 ✓
- 不存在任何匹配文件 → 失败 ✗

---

### 3.2 all 模式

**规则：** 所有文件模式都必须匹配才通过校验。

**示例：**
```yaml
path: "config"
patterns:
  - "base.txt"
  - "ext.txt"
match_mode: all
```

**校验结果：**
- 存在 `base.txt` 和 `ext.txt` → 通过 ✓
- 只存在 `base.txt` → 失败 ✗（缺少 `ext.txt`）
- 不存在任何匹配文件 → 失败 ✗

---

### 3.3 custom 模式

**规则：** 使用自定义校验器进行校验。

**示例：**
```yaml
vUGW:
  match_mode: custom
  custom_validator: vUGW_validator
  required: true
  description: "vUGW 静态配置"
```

**校验器：** `custom_validators/vUGW_validator.py`

---

## 4. 自定义校验器规范

### 4.1 函数签名

```python
def validate_static_mml(
    ne_folder_path: str,
    ne_name: str,
    ne_type: str,
    config: Dict
) -> Dict:
    """
    自定义静态 MML 校验函数

    Args:
        ne_folder_path: 网元数据文件夹路径
        ne_name: 网元实例名称
        ne_type: 网元类型
        config: 配置信息

    Returns:
        {
            'ne_name': str,
            'ne_type': str,
            'valid': True/False,
            'missing_paths': List[str],
            'found_paths': List[str],
            'deployment_mode': str or None,
            'description': str
        }
    """
    pass
```

### 4.2 返回值说明

| 字段 | 类型 | 说明 |
|-----|------|------|
| `ne_name` | str | 网元实例名称 |
| `ne_type` | str | 网元类型 |
| `valid` | bool | 校验结果：true=通过，false=失败 |
| `missing_paths` | List[str] | 缺失的路径列表 |
| `found_paths` | List[str] | 找到的文件路径列表 |
| `deployment_mode` | str/None | 部署模式（可选） |
| `description` | str | 结果描述 |

---

## 5. 文件匹配模式

### 5.1 通配符

| 通配符 | 说明 | 示例 |
|-------|------|------|
| `*` | 匹配任意数量的字符 | `*.txt` 匹配所有 .txt 文件 |
| `?` | 匹配单个字符 | `file?.txt` 匹配 file1.txt, file2.txt |
| `[]` | 匹配字符集中的任意字符 | `file[123].txt` 匹配 file1.txt, file2.txt, file3.txt |

### 5.2 常见模式

| 模式 | 匹配 | 不匹配 |
|-----|------|-------|
| `*.tar.gz` | `config.tar.gz`, `data.tar.gz` | `config.zip` |
| `*.zip` | `config.zip`, `data.zip` | `config.tar.gz` |
| `ALLME_*.txt` | `ALLME_20250320.txt`, `ALLME_v1.0.0.txt` | `config.txt` |
| `*_MDM_*.zip` | `UDM_MDM_v1.0.0.zip` | `UDM_config.zip` |
| `mmlconf_*.txt` | `mmlconf_cgw_20250320.txt`, `mmlconf_ugw.txt` | `mmlconfig.txt` |

---

## 6. 校验优先级

### 6.1 校验顺序

1. **包级校验**
   - neinfo.txt 存在性
   - 网元类型支持性
   - 采集时间范围
   - 匿名化模式
   - 网元数据文件夹存在性

2. **网元级校验**
   - 静态 MML 配置校验
   - 采集场景校验

### 6.2 校验失败处理

| 失败类型 | 处理方式 |
|---------|---------|
| neinfo.txt 不存在 | 整体校验失败 |
| 采集时间不足 | 整体校验失败 |
| 匿名化采集 | 整体校验失败 |
| 网元类型不支持 | 警告，继续校验支持的网元 |
| 网元数据文件夹缺失 | 记录缺失，继续校验其他网元 |
| 静态配置缺失 | 网元级校验失败，记录缺失路径 |

---

## 7. 校验结果示例

### 7.1 整体校验通过

```json
{
  "valid": true,
  "neinfo_exists": true,
  "unsupported_types": [],
  "missing_folders": [],
  "collect_range_too_short": false,
  "collect_range_hours": 72.0,
  "anonymous_mode_invalid": false,
  "anonymous_mode": false,
  "warnings": [],
  "errors": [],
  "static_mml_validation": {
    "total_ne_count": 3,
    "valid_ne_count": 3,
    "warning_ne_count": 0,
    "invalid_ne_count": 0,
    "ne_results": [...]
  }
}
```

### 7.2 整体校验失败（采集时间不足）

```json
{
  "valid": false,
  "neinfo_exists": true,
  "unsupported_types": [],
  "missing_folders": [],
  "collect_range_too_short": true,
  "collect_range_hours": 12.0,
  "anonymous_mode_invalid": false,
  "anonymous_mode": false,
  "warnings": [],
  "errors": [
    "NIC package collection time range is too short, cannot support network assessment requirements. System requires at least 24h, please re-collect. (Actual: 12.00h)"
  ],
  "static_mml_validation": null
}
```

### 7.3 部分校验失败（存在不支持的网元）

```json
{
  "valid": true,
  "neinfo_exists": true,
  "unsupported_types": [
    {
      "name": "PPR_XYZ01",
      "ne_type": "XYZ",
      "line": 3
    }
  ],
  "missing_folders": [],
  "collect_range_too_short": false,
  "collect_range_hours": 48.0,
  "anonymous_mode_invalid": false,
  "anonymous_mode": false,
  "warnings": [
    "Unsupported NE type: XYZ, skipping validation"
  ],
  "errors": [],
  "static_mml_validation": {
    "total_ne_count": 3,
    "valid_ne_count": 2,
    "warning_ne_count": 0,
    "invalid_ne_count": 1,
    "ne_results": [...]
  }
}
```

### 7.4 网元级校验结果

```json
{
  "ne_name": "PPR_UGW01",
  "ne_type": "vUGW",
  "valid": true,
  "missing_paths": [],
  "found_paths": [
    "/path/omo/mml/omo_config.txt",
    "/path/ugw/mml/mmlconf_ugw_20250320.txt",
    "/path/vnrs/mml/vnrs_config.txt",
    "/path/0/mml/m0_config.txt"
  ],
  "deployment_mode": "ugw",
  "description": "Valid (ugw)"
}
```

---

## 8. 常见校验问题

### 8.1 静态配置文件缺失

**问题：** 网元数据文件夹中缺少必需的静态配置文件

**解决方法：**
1. 检查网元类型对应的静态配置路径
2. 确认文件匹配模式
3. 确认文件是否存在

### 8.2 部署模式不完整

**问题（针对 vUGW）：** 部署模式的路径不完整

**解决方法：**
1. 检查实际部署模式（CGW/DGW/UGW）
2. 确认该模式的 4 个必需路径都存在
3. 如需切换部署模式，确保新模式的所有路径都存在

### 8.3 文件名不匹配

**问题：** 文件名不匹配匹配模式

**解决方法：**
1. 检查文件命名规则
2. 使用正确的通配符模式
3. 确认文件扩展名正确

### 8.4 路径错误

**问题：** 静态配置路径不正确

**解决方法：**
1. 检查网元类型对应的路径配置
2. 确认目录结构是否正确
3. 使用相对路径时确认基准目录

---

## 9. 校验规则维护

### 9.1 添加新网元类型

1. 在配置文件中添加新网元类型规则
2. 如果使用标准匹配模式，配置 path 和 patterns
3. 如果使用自定义校验，创建自定义校验器
4. 更新支持的网元类型列表

### 9.2 修改现有网元规则

1. 修改配置文件中的对应网元类型规则
2. 如需修改匹配模式，更新 match_mode
3. 如需修改匹配文件，更新 patterns
4. 如需切换到自定义校验，添加 custom_validator

### 9.3 测试校验规则

1. 准备测试数据包
2. 运行校验器
3. 检查校验结果
4. 验证通过/失败情况是否符合预期
