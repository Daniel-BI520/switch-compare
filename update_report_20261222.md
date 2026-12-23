# 交换机参数数据更新报告（20261222）

- 执行时间：202612220139—202612220151（Asia/Shanghai）
- 任务：交换机参数数据自动更新（每2天，核心参数优先校验）
- 数据源：华为 / 新华三 / 锐捷中文官网及官方产品规格页
- 当前总量：**569款**（锐捷100 / 华为205 / H3C 264）
- 上轮总量：559款（锐捷100 / 华为203 / H3C 256）
- 说明：任务描述中的363款为早期基线；经此前多轮补录，本轮开始前实际为559款。

## 一、变更总览

| 项目 | 数量 |
|---|---:|
| 新增/补录入库 | 10款 |
| 参数更新 | 1款 |
| 下架/停产标记 | 0款 |
| 失效URL修复 | 0款 |
| 删除历史型号 | 0款 |
| 热门标签变化 | 0款（保持21款） |
| “新”标签变化 | 0款（保持8款） |

## 二、参数修正（1款）

| 厂商 | 型号 | 字段 | 原值 | 官网校准值 | 依据 |
|---|---|---|---|---|---|
| H3C | S5590-24X4YC-EI | 包转发率 | 1110Mpps | **1200Mpps** | H3C官网 S5590-EI 产品规格表2/2；交换容量维持2.56Tbps/25.6Tbps |

该型号端口、扩展槽、电源、特性与官网一致，未作其他改动。

## 三、新增/补录型号（10款）

### H3C S5560X-EI（5款）

官网系列页：
https://www.h3c.com/cn/Products_And_Solution/InterConnect/Products/Switches/Products/Park_Switches/Access_Switch/S5500/S5560X-EI/

| 型号 | 层级 | 交换容量 | 包转发率 | 关键形态 |
|---|---|---|---|---|
| S5560X-30F-EI | 汇聚 | 756Gbps/7.56Tbps | 222Mpps/396Mpps | 24千兆SFP（8 Combo）+4万兆SFP+，1扩展槽 |
| S5560X-54F-EI | 汇聚 | 756Gbps/7.56Tbps | 252Mpps/594Mpps | 48千兆SFP（8 Combo）+4万兆SFP+，1扩展槽 |
| S5560X-30C-PWR-EI | 接入 | 756Gbps/7.56Tbps | 222Mpps/396Mpps | 24千兆电口+4万兆SFP+，PoE+，1扩展槽 |
| S5560X-54C-PWR-EI | 接入 | 756Gbps/7.56Tbps | 252Mpps/594Mpps | 48千兆电口+4万兆SFP+，PoE+，1扩展槽 |
| S5560X-54S-EI | 汇聚 | 756Gbps/7.56Tbps | 252Mpps/594Mpps | 48千兆电口+4万兆SFP++2个40GE QSFP+，无扩展槽 |

### H3C S5590-EI（3款）

官网规格页：
https://www.h3c.com/cn/Products_And_Solution/InterConnect/Products/Switches/Products/Park_Switches/Aggregation_Switch/S5500/S5590_EI/Home/Detail_Material_List/Specifications/

| 型号 | 层级 | 交换容量 | 包转发率 | 关键形态 |
|---|---|---|---|---|
| S5590-48TS4X2QC-EI | 汇聚 | 2.56Tbps/25.6Tbps | 672Mpps | 24千兆电+24千兆光+4万兆SFP++2个40GE，1扩展槽 |
| S5590-8N24NS6X-EI | 汇聚 | 2.56Tbps/25.6Tbps | 672Mpps | 8个1/2.5G电口+24个1/2.5G SFP+6万兆SFP+，无扩展槽 |
| S5590-48NS6X-EI | 汇聚 | 2.56Tbps/25.6Tbps | 852Mpps | 48个1/2.5G SFP+6万兆SFP+，无扩展槽 |

### 华为 S5735-L-V2（2款）

官网系列页：
https://e.huawei.com/cn/products/switches/campus-switches/s5735-l-v2

| 型号 | 层级 | 交换容量 | 包转发率 | 关键形态 |
|---|---|---|---|---|
| S5735-L24T4XE-D-V2 | 接入 | 672Gbps/6.72Tbps | 171Mpps | 24千兆电+4万兆SFP+，D款内置DC电源 |
| S5735-L48T4XE-D-V2 | 接入 | 672Gbps/6.72Tbps | 207Mpps | 48千兆电+4万兆SFP+，D款内置DC电源 |

以上均为官网已列示、此前库中缺失的在售/渠道型号；不是本次新发布产品，因此不打“新”标签，也不打“热门”标签。

## 四、核心参数校验覆盖

本轮采用“搜索摘要 + 官网系列规格页”方式，重点比对约66款（含新增候选），其余503款沿用上轮已校验基线，未逐页爬取。

1. **H3C S5135S-EI系列24款**：官网规格表交换容量、包转发率与库内一致，0变更。
2. **H3C S5560X-EI系列8个主力型号**：核对756G/7.56T及222/252/396/594Mpps，补录缺失5款。
3. **H3C S5590-EI规格表1/2六款**：2.4T/24T、672Mpps与库内一致。
4. **H3C S5590-EI规格表2/2四款**：修正24X4YC转发率，补录其余3款。
5. **华为 S5735-L-V2系列17个表列型号**：核对672G/6.72T及132/135/159/171/201/207Mpps，补录D-V2两款；A-V2现有型号参数一致。
6. **华为 S6730-H-V2两款、锐捷 RG-S2910XS-E/RG-S6120系列5款**：核心参数与官网/官方彩页一致。

## 五、URL与反扒执行

- 新增10条URL全部属于厂商中文官网：华为 `e.huawei.com/cn/`、H3C `www.h3c.com/cn/`。
- 本轮访问的H3C S5560X、H3C S5590规格页、华为S5735-L-V2页面均成功返回，新增/变更URL无需替换。
- 未使用第三方经销商、电商或测评站作为收录URL；搜索摘要仅用于发现线索和交叉核对。
- 未遇到403、验证码或封禁；未进行全量559款逐页爬取。

## 六、标签与数据同步

- 热门标签21款：华为6款、H3C 15款，本轮无调整；锐捷不打标签。
- “新”标签8款均为2026年发布且距本次不超过12个月，全部保留；无到期移除。
- 已更新：
  - `/Coze/Drive/友商交换机分析/switch_data_normalized.json`
  - `/Coze/Drive/友商交换机分析/index.html`（`switchData`、`allSwitches`、更新时间）
  - `/Coze/Drive/友商交换机分析/validation_logs/changes_20261222.json`
- 已同步GitHub `Daniel-BI520/switch-compare` main分支：
  - index.html commit：`c4a3a0a4d619`
  - switch_data_normalized.json commit：`bb003a688dfd`

## 七、结论

本轮核心指标总体稳定，发现并修正1款H3C包转发率错误，补录10款官网已列示但库中缺失的型号；无下架、无URL失效、无历史型号删除。工具总型号由559增至569。
