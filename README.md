# NIC 数据包结构知识库

网元（Network Element, NE）NIC 数据包的文件结构知识库，包含网元元数据、数据文件夹结构、静态/动态 MML 配置、话统文件、采集参数等完整的包组织方式。

## 知识库概述

本知识库封装了网元 NIC 数据包的完整结构规范，包括：

- **包整体结构**：neinfo.txt、report.tar.gz、网元数据文件夹
- **网元类型**：支持的 21 种网元类型及其特点
- **文件命名规则**：网元数据文件夹命名、IP 地址格式化
- **静态 MML 配置**：各网元类型的配置路径和文件匹配模式
- **校验规则**：包级和网元级的校验规范
- **部署模式**：vUGW 支持的 CGW/DGW/UGW 三种部署模式

## 包含文档

| 文档 | 说明 |
|-----|------|
| `nic_package_structure.md` | NIC 包完整结构说明 |
| `ne_types_detail.md` | 各网元类型详细说明 |
| `validation_rules.md` | 校验规则参考文档 |
| `examples.md` | 各种场景的示例包结构 |

## 支持的网元类型

- **核心控制面**：CSCF、ATS、UNC、UDG
- **网关类**：vUGW、vCG
- **用户数据管理**：vUSN、USCDB、USC、HSS9860、UDM
- **策略和计费**：UPCC、UPCF
- **安全类**：SE2900、CloudSE2980、SPSV3
- **核心云功能**：CCF、ENS
- **其他**：CSP（不需要校验）、CGPOMU（不需要校验）

## 使用 kb 工具

### 初始化依赖

```bash
kb init --path src/Knowledge.md
```

### 打包知识库

```bash
kb package
```

### 清理缓存

```bash
kb cache clean all
```

## 项目结构

```
knowlegde-nic/
├── README.md                    # 项目说明
└── src/
    ├── Knowledge.md             # 知识库元数据
    ├── deps/                  # 依赖目录
    ├── nic_package_structure.md # 包结构文档
    ├── ne_types_detail.md     # 网元类型详细说明
    ├── validation_rules.md    # 校验规则参考
    └── examples.md           # 示例文档
```

## 版本

当前版本：0.1.0

## 更新日志

### 0.1.0 (2025-03-22)

- 初始版本
- 包含 NIC 包完整结构说明
- 21 种网元类型详细说明
- 校验规则参考文档
- 多种场景示例

## 相关资源

- [cn-data-validator](https://github.com/your-org/cn-data-validator) - NIC 包校验工具
