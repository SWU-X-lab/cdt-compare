# 全探测变化觉察任务（CDT Compare）

## 使用
- 组别 1/2 仍然表示 FCDT / CLT 任务先后（导出为 `Order`）。正式实验另由主试按预先平衡的分配表选择反应映射。建议分别在两个任务先后组内平衡两种映射，不由被试自行选，也不按匿名编号自动分配。
- `change-left`：有变化点左半屏、无变化点右半屏；`change-right`：有变化点右半屏、无变化点左半屏。一名被试练习和正式试次都固定用同一映射。两边都用同一个鼠标左键点击各自半屏的任意色块，不要求点中变化色块。
- 可选填主试发放的研究编号（6–64 位英文字母、数字、下划线或连字符，首位为字母/数字，大小写有区别）。跨任务配对可使用同一码；不要填写个人信息。留空则自动生成匿名编号，每次打开仍生成独立会话编号。
- 组别 0：调试模式，只下载本地 Excel，不写入 Supabase；可选择任一映射，不选则默认有变化点左。
- 正式实验仍为 250 ms、4/6 个色块、4 组各 20 个试次。每个 set size 有 20 个不变、10 个左变、10 个右变；按 80 个完整正式试次平衡，不要求每个小区块单独平衡。变化侧用独立随机流分配，不改原来的 set size / change 顺序。
- 如果浏览器退出指针锁定或全屏，或切到后台，本次提前结束，已完成正式试次与正在进行的中断试次下载本地 Excel；不把中断记录写入正式服务器结果。中断与正常超时单独计数。
- Supabase 完整写入失败时保留本地 Excel、提示错误，不删除研究字段重试。部署前先在独立测试库确认 `vwm_data` 的字段，并按需使用 [新增字段 SQL](supabase/add_spatial_mapping_columns.sql)。程序不会自动执行迁移。

## 试次导出

`Trial Data` 与 `Grouped Trials` 保留既有列和数值反应编码（1 = change，0 = no-change）。新数据的 `ExperimentVersion` 为 `cdt_compare_spatial_v2`，不要混入旧版。新增列如下：

| 列 | 含义 |
|---|---|
| `ResponseMapping` | 主试给此被试指定的 `change-left` 或 `change-right` |
| `PlannedChangeSide` | 有变化试次预排的左/右，未出现探测屏的中断也保留计划值 |
| `ChangeSide` | 探测屏实际发生颜色变化的左/右，无变化或未呈现探测屏时留空 |
| `CorrectClickSide` | 本试次正确作答应点的左/右，包含无变化试次 |
| `Congruency` | 仅在探测屏确有变化时标记：变化侧与正确点击侧相同为 `congruent`（促进），否则为 `incongruent`（抑制） |

原有 `ClickSide` 始终是实际点击侧，超时和未点击的中断留空；点错不会改变 `Congruency`。无变化试次的 `ChangeItem`、`OrigColorIdx`、`ProbeColorIdx` 也留空。有续做后端时，只续接同版本、同映射的进度。

## 验证
`node --test tests/data-quality.test.cjs`

测试以模拟 DOM、计时器、Excel 接口和 Supabase 运行实际脚本，不提交在线数据。两种映射均覆盖练习和完整 80 个正式试次。请在测试部署上另行手测指针锁定、全屏、后台切换、Excel 实际下载及正式数据字段；当前未连接 JATOS。
