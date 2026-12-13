# 交换机参数数据双日更新报告（2026-12-14）

## 一、执行摘要
| 项目 | 结果 |
|---|---|
| 本次变更 | 新增 **0款** / 参数更新 **0款** / 下架 **0款** |
| 库内总型号 | **544款**（锐捷100 / 华为188 / H3C256） |
| 标签变更 | 热门 17→**21款**（新增S6526XE系列4款）；新型号 8→**12款**（新增S6526XE系列4款） |
| URL 修复 | 0（无URL变更） |
| GitHub Pages | 待同步（本次commit） |
| 核心参数一致性 | S6526XE系列4款与官网一致，2处疑点已排除 |

## 二、本次核心变更：H3C S6526XE 系列标签补标（4款）

S6526XE 系列为 H3C 2026 年初发布的新一代园区汇聚交换机（EI/HI 两档），已在库内但此前未打标签。本次依据两点补标：

**① 标"新"（发布≤12个月）**：官网配置指导/硬件描述文档发布于 2026-01~03，截至 2026-12-14 未满12个月。

**② 标"热"（近期中标高频）**：近3个月公开招标中频繁中标，典型项目：
- 中国科学院大学 20台 S6526XE-32X4CC-EI
- 北京大学第一医院 14台（S6526XE系列）
- 清华大学 4台 S6526XE-48X6CC-HI
- 哈尔滨工程大学 2台 S6526XE-32X4CC-EI
- 长江大学、北京天坛医院（S6526XE-48X4CC-EI）、山西吕梁 等项目亦多次出现

| 型号 | 层级 | 交换容量 | 包转发率 | 端口形态 | 标签 |
|---|---|---|---|---|---|
| S6526XE-32X4CC-EI | 汇聚 | 4.8Tbps/48Tbps | 1620Mpps | 32×SFP+(1/10G)+4×QSFP28(40/100G) | 🔥新 |
| S6526XE-48X4CC-EI | 汇聚 | 4.8Tbps/48Tbps | 2000Mpps | 48×SFP+(1/10G)+4×QSFP28(40/100G) | 🔥新 |
| S6526XE-32X6CC-HI | 汇聚 | 4.8Tbps/48Tbps | 1620Mpps | 32×SFP+(1/10G)+6×QSFP28(40/100G) | 🔥新 |
| S6526XE-48X6CC-HI | 汇聚 | 4.8Tbps/48Tbps | 2000Mpps | 48×SFP+(1/10G)+6×QSFP28(40/100G) | 🔥新 |

官网产品页（均已验证有效）：
- EI 系列：https://www.h3c.com/cn/Products_And_Solution/InterConnect/Products/Switches/Products/Park_Switches/Aggregation_Switch/S6500/S6526XE_EI/
- HI 系列：https://www.h3c.com/cn/Products_And_Solution/InterConnect/Products/Switches/Products/Park_Switches/Aggregation_Switch/S6500/S6526XE_HI/

## 三、核心参数校验明细（轻量防反扒）

### 疑点排除（2处，均判定库值正确，无需修改）
1. **华为 S6730-H24X6C-V2**：第三方聚合站 manuallib 显示交换容量 2.56Tbps/25.6Tbps、包转发率 1260Mpps（与库值 4.8T/48T+1620Mpps 冲突）。经华为官方彩页 PDF（e.huawei.com marketingcloud）核实，S6730-H24X6C-V2 官方参数即 **4.8Tbps/48Tbps + 1620Mpps**，与库完全一致。判定 manuallib 数据为二手转载错误，不采信。
2. **华为 S5735-L24P4S-A-V2**：部分第三方页面（顺企网/铭枫博睿等）显示包转发率 126Mpps（与库值 171Mpps 冲突）。经乾行捷通转载的华为官方规格表核实，**S5735-L24P4S-A-V2 = 171Mpps**（672Gbps/6.72Tbps），126Mpps 实为 **L24T4S-A-V2** 的参数，第三方页面存在型号串行/标题错标，不修改库值。

### S6526XE 系列参数与官网一致（4款，0差异）
官网独立产品页（EI/HI）规格表显示的交换容量、包转发率、端口形态、扩展槽、电源/风扇冗余与库内完全一致，无需参数更新。

## 四、潜在新品观察（本次不入库，下期跟踪）
| 型号 | 参数（第三方） | 不入库原因 |
|---|---|---|
| 华为 CloudEngine S5755-H24U4Y2CZ | 2.56T/25.6T+840Mpps（ZOL/11467） | 库内已有 S5755-H 系列同平台型号；华为官网独立产品页不可达，待官网页确认后补入 |
| 华为 CloudEngine S6730-H48Y6C-V2 | 48端口万兆+6×QSFP28, 1620Mpps（b2b168） | 仅第三方数据，无华为官网独立页确认；且与库内 S6730-H48X6C-V2 型号定位重复，待官网确认 |

## 五、标签现状
- **热门（21款）**：华为6 + H3C15。H3C 新增 S6526XE 系列4款。
- **新型号（12款）**：全部 H3C。S6526XE×4（补标）+ S6550X-54H-HI（2026-04发布）+ S6526X-EI-G×7（2026-11发布）。无超12个月需移除。
- 锐捷按规则不打标签。

## 六、数据文件
- 数据：`switch_data_normalized.json`（update_time=2026-12-14，544款）
- 页面：`index.html`（switchData/allSwitches 已同步，updateTime=2026-12-14）
- 变更清单：`_gh_sync/changes_20261214.json`
- 本报告：`validation_logs/update_report_20261214.md`
