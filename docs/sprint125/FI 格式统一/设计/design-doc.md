# FI 格式统一 · 设计文档

> 关联文档: [需求文档](../需求/requirement-doc.md)

本文是功能设计，写清每个页面、导出、图表最终显示成什么样，以及后端数据和文案的修正。实现方案留给开发设计。

## 0. 目标

FI 板块里，比率、百分比、金额三类数字用同一套写法。同一个指标在页面、图表、导出里看到的必须一样。

这套写法以 Financial Statements 查看模式为准。Financial Statements 已经是 K/M 缩写、负数括号标红，其他地方向它看齐。本文没有单独写到的显示细节，一律向 Financial Statements 靠齐。

## 1. 格式规则

后面所有改动都按这一节执行。

### 1.1 货币

| 情况 | 规则 | 例子 |
|---|---|---|
| 绝对值 ≥ 1,000 | 缩写成 K / M / B / T，保留 1 位小数，`.0` 也保留 | 1,234 → `$1.2K`；340,000 → `$340.0K`；1,000,000 → `$1.0M`；1,200,000,000 → `$1.2B` |
| 绝对值 < 1,000 | 不缩写，加千分位，保留 2 位小数 | 999 → `$999.00`；50 → `$50.00` |
| 进位到 1000 | 升一级单位 | 999,950 → `$1.0M`（现在显示成 `$1000.0K`，这次修掉）；999,950,000 → `$1.0B` |
| 符号位置 | 货币符号在前，不加空格 | `$1.2M`，不写 `$ 1.2M` |
| 悬停 | 现在已有"缩写数字悬停看完整金额"的地方保持：Financial Statements 查看模式、Portfolio list、Company overview 的 Growth / Cash 数字、组合级 Benchmarking 明细表、公司级 Benchmarking 的数值行。Company overview 改成缩写的金额新增悬停（见 2.3）。悬停里是 2 位小数的完整金额，负数同样加括号。图表悬浮框和公司级 Benchmarking 的悬停提示本身就是显示数值的地方，按缩写显示（见 2.8–2.10） | `$1.2M` 悬停显示 `$1,234,567.89` |

### 1.2 百分比

| 情况 | 规则 | 例子 |
|---|---|---|
| 一般 | 四舍五入取整，只带一个 `%` | 12.5 → `13%`；45.23 → `45%` |
| 负数 | 先取绝对值再四舍五入，然后加括号 | -12.5 → `(13%)` |
| 取整后为 0 的负数 | 显示 `0%`，不加括号，不标红 | -0.4 → `0%`；Rule of 40 现在的 `-0%` 改成 `0%` |

Financial Statements 的四个百分比行（Gross Margin、Net Profit Margin、MRR YoY Growth、Rule of 40）已经是这个规则。

### 1.3 比率

比率只有两个：Sales Efficiency Ratio（SER）和 Debts/Assets Ratio（D/A）。

| 情况 | 规则 | 例子 |
|---|---|---|
| 一般 | 保留 2 位小数，后面加 `x` | 1.23 → `1.23x`；0.45 → `0.45x` |
| 大于等于 1,000 | 不缩写，加千分位 | 1234.56 → `1,234.56x` |
| 负数 | 加括号 | -0.5 → `(0.50x)` |
| SER 为 0 或缺数据 | 现在显示 `$0.00` 的地方，改成 `0.00x`；数值不变，只换单位 | `$0.00` → `0.00x` |

比率不是金额，不再加货币符号，也不做 K/M 缩写。

2026-12-18 改：比率后缀由乘号 `×` 改成小写字母 `x`。乘号在字体里画在小写字母的中间高度，紧跟在数字后面显得偏高（Company overview 的 `2.96×`），字母 `x` 和数字一样贴着底边。

### 1.4 负数

- 金额、百分比、比率、普通数字，负数一律加括号，括号和数字一起标红。
- 红色统一用 `#DA5858`。FI Overview、Company overview 现在用的 `#D01D1D` 一起换掉。例外是按状态着色的两处：Rule of 40 大数字（见 2.3、2.6），和 Company overview / Company Report PDF 的收入增长标签（保留标签自己的状态色，负数只加括号；取整后为 `0%` 时隐藏标签）。
- 货币符号放在括号里面：`($340.0K)`，不写 `$(340.0K)` 或 `$-340.0K`。
- 预测数据是紫色字（`#833ACE`）。负数时红色优先，系统预测的魔杖图标仍是紫色。
- 取整后为 0 的负金额、负比率：和 Financial Statements 现在一致，照负数处理，显示红色 `($0.00)`、`(0.00x)`。负百分比取整后为 0 时显示 `0%`（见 1.2），Financial Statements 也是这样。接口已经取整成 `"-0.00"` 的字符串（如 Growth / Cash 接口）按 0 处理，显示 `$0.00`、`0.00x`，和 Java、Python 的格式化一致。
- AI chatbot 的文字回答和 Ask Goldie 聊天图表不标红，只加括号（见 2.11、2.12）。

### 1.5 零值和空值

保持现在的写法，不统一：原来显示 `0` 的还是 `0`，`0.00` 还是 `0.00`，`$0` 还是 `$0`；`N/A`、`-`、`—` 也不变。

例外只有一条：SER、D/A 原来显示 `$0.00` 的地方改成 `0.00x`（见 1.3）。D/A 在总资产为 0 时也是 0，同样显示 `0.00x`。另一处：Portfolio list 导出里金额为 0 原来显示 `$0`，页面显示 `$0.00`，统一成 `$0.00`（导出跟页面，2026-12-15 定）。Company overview 的 Sales Forecast 为 0 时原来不显示，改成 `$0.00`；Revenue growth 取整后为 `0%` 时隐藏增长标签（和 Company Report PDF 一致）。

### 1.6 货币符号

不改现在的规则：

- 跟公司币种走：USD / CAD / MXN 显示 `$`，EUR 显示 `€`，GBP 显示 `£`，NOK 显示 `Kr`，其他币种把币种代码放在前面（如 `AUD1.2M`）。
- 打开 "Convert all currencies to USD" 后一律 `$`。
- Benchmarking 一律 `$`，后端已经折算成美元。

要修的只有一处：Portfolio list 的 PDF / PNG 导出把 `$` 写死了，改成和页面一样（见 2.2）。

### 1.7 不属于这三类的数值

- Runway（月数）：保持原样，如 `10.50`、`12.5 months`。
- 百分位：`37%ile`、`37% ile`、`P51` 这类写法不改。

### 1.8 例子汇总

| 原始值 | 类型 | 显示 | 颜色 |
|---|---|---|---|
| 1,234,567.89 | 货币 | `$1.2M`，悬停 `$1,234,567.89` | 默认 |
| -340,123.45 | 货币 | `($340.1K)`，悬停 `($340,123.45)` | `#DA5858` |
| 999,950 | 货币 | `$1.0M` | 默认 |
| 999 | 货币 | `$999.00` | 默认 |
| -50 | 货币 | `($50.00)` | `#DA5858` |
| 0 | 货币 | 保持原样 | 默认 |
| 12.5 | 百分比 | `13%` | 默认 |
| -12.5 | 百分比 | `(13%)` | `#DA5858` |
| -0.4 | 百分比 | `0%` | 默认 |
| -0.004 | 货币 | `($0.00)` | `#DA5858` |
| 1.234 | 比率 | `1.23x` | 默认 |
| -0.5 | 比率 | `(0.50x)` | `#DA5858` |
| 1234.56 | 比率 | `1,234.56x` | 默认 |
| SER 0 或缺数据 | 比率 | `0.00x` | 默认 |
| 10.5 | Runway | 原样 | 默认 |

## 2. 各页面、导出、图表的改动

### 2.1 Portfolio list 页面

- 金额（ARR、Cash、AR、Long-Term Debt、Burn Rate）：`$1.48M`（2 位小数）→ `$1.5M`；负数 `$(1.48M)` → `($1.5M)`。悬停完整金额不变。
- 百分比（Rev Growth、Rule of 40、Gross Margin、Delta AR）：负数加括号标红。
- Sales Efficiency：`1.20` → `1.20x`。
- Runway：不变。

### 2.2 Portfolio list 导出（PDF / PNG）

导出由 Java 后端用模板生成。前端的 `companyTableExport.tsx` 只挂在页面上一个用户看不到的位置，不参与导出，不改。

- 每一列都和 2.1 的页面写法一致：金额 1 位小数缩写，负数括号标红，SER 加 `x`。
- Delta AR 去掉重复的 `%`：现在显示 `-99%%`，因为数据里已经带了 `%`，模板又拼了一个。改完显示 `(99%)`。
- 货币符号跟页面一样，按公司币种；打开 "Convert all currencies to USD" 时用 `$`。现在模板里写死了 `$`。

### 2.3 Company overview 页面

- Revenue 三张卡、Sales Forecast、R&D、Gross Margin 等金额：从完整金额改成 K/M 缩写，新增悬停看完整金额，和同页 Growth / Cash 的缩写数字一致。
- Revenue growth：`22.6%` → `23%`。
- Net Profit Margin：负数加括号标红。现在代码专门把它排除了，这次去掉这个例外。
- 负数红色：Growth、Cash 两块里的负数从 `#D01D1D` 换成 `#DA5858`。Rule of 40 大数字除外。
- SER：`$1.23` → `1.23x`。
- SER 数值下面的标签：`For each dollar spent in MKT` → `S&M spend per $1 of new MRR`。
- SER 说明文案换成新文案（见 3.3）。
- **Rule of 40 大数字（方案 B）**：保留状态色，负数只加括号。
  - 颜色仍按状态：Attention `#D01D1D`、Warning `#E3C200`、Normal `#009344`。负数一定是 Attention，所以负数显示成 `#D01D1D` 的 `(25%)`。
  - 这个数字不用 `#DA5858`，是"负数统一红色"的唯一例外。
  - `-0%` 改成 `0%`。
  - 旁边的状态标签和图标不变。
- R&D Cost 下方的标签（后端返回的 `20% of MRR`）：负数由后端写成 `(20%) of MRR`，页面把括号里的部分标红。
- Forecast Metrics 弹框的 Accuracy、Stability：取整，负数红色加括号，和 Performance 的 Sales Forecast Metrics 一致。

### 2.4 Company Report PDF（Export Company Report）

PDF 里没有页面上的 Growth、Cash 两块，只有财务表格和几张指标卡。

- 金额：改成 K/M 缩写，负数括号标红。
- SER、D/A：改成 `x`。D/A 现在按百分比处理，会显示成 `0%`。
- Monthly Runway：去掉误加的 `$`。原因是行定义把它标成了货币（见 3.2）。
- Revenue growth：去掉前面的 `+` 号。
- SER 标签改成 `S&M spend per $1 of new MRR`。
- 货币符号：金额是按当前用户的 "Convert all currencies to USD" 开关折算的，符号也按同一个开关取，打开时为 `$`（原来固定取公司币种）。
- R&D Cost 下方的标签：负数显示红色 `(20%) of MRR`，和页面用同一个后端文本。

财务表格的格式函数和季度 Benchmark 报告共用，改一处两份 PDF 都会变。

### 2.5 季度 Benchmark 报告 PDF

这份报告是自动生成的，会上传到 S3、SharePoint 和 Documents。改动只影响上线后新生成的报告，已经上传的文件不变。

要改两部分：

1. **财务表格**：和 Company Report 共用，按 2.4 改。
2. **报告自己的指标卡**：
   - Net Burn：`-$1,234.56` → K/M 缩写，负数括号标红，如 `($1.2K)`。
   - ARR Growth、Gross Margin、Rule of 40：负数加括号标红。现在已经处理了 `-0`。
   - SER：`1.23` → `1.23x`。
   - Runway：不变。
   - 空值 `—`、`N/A`：不变。

### 2.6 FI Overview

- SER：`$1.23 / $0.76`（数值 / 门槛值）→ `1.23x / 0.76x`。
- Net Profit Margin：负数加括号标红。现在被代码排除，这次去掉这个例外。
- Rule of 40 大数字：同 2.3 的方案 B。
- 负数红色：Growth、Cash 两块里的负数从 `#D01D1D` 换成 `#DA5858`。Rule of 40 大数字除外。
- **顺带修一个 bug**：门槛值要不要加括号，现在看的是数值本身的正负，不是门槛值的正负。数值是负数时，正的门槛值也被加了括号；反过来，负的门槛值不加括号。改成看门槛值自己的正负。
- SER 说明文案换成新文案（见 3.3）。

### 2.7 Financial Statements

**查看模式**：

- 只有 SER、D/A 两行要改，`$1.23` → `1.23x`。其他行已经符合规则。
- 金额的进位 bug 一起修：999,950 显示 `$1.0M`。
- SER 说明文案换成新文案（新旧两版行提示都要换，见 3.3）。

**编辑模式**：

| 格子 | 现在 | 改后 |
|---|---|---|
| 输入框 | `$ 1,234.00`，负数用负号、不标红 | 不变 |
| 不能编辑的计算行 | `$1,234.00`，负数红色 `($340,000.00)` | 不变；SER、D/A 两行改成 `1.23x` |
| Actuals 表里锁住的月份 | ≥1000 时显示缩写 `$ 1.2K`，多一个空格，不能悬停看完整数字 | 改成完整数字 `$1,234.00`，负数 `($340,000.00)` 红色，和其他不能编辑的格子一样 |

锁住的月份有两种情况：Edit Financial Actuals 时的当月及以后；Edit Committed Forecast 时的过去月份。两种都改成完整数字。哪些月份锁住的规则本身不变。

**修复：先开 Compare 再点 Edit，格子显示 `N/A`**

- 现象：查看时开着 Compare，再点 Edit，用预测数据补位的月份里，不能编辑的格子都显示 `N/A`，看不到数字。以当前月为 12 月、实际数据只录到 4 月的 Manual 公司为例：5–11 月的计算行和 12 月整列都显示 `N/A`。
- 原因：查看模式下 Compare 开着时，预测补位月份的主值显示 `N/A`，对比值显示在下面，这是有意的设计。但点 Edit 时 Compare 的选择没有清掉，编辑时又沿用了这条规则。编辑时对比行和 Compare 按钮都隐藏了，于是只剩一个 `N/A`。
- 改法：编辑时不再套用这条 `N/A` 规则。格子按上表正常显示。
- 退出编辑后，Compare 的选择还在，对比行恢复显示。
- 输入框和保存不受影响，以前也不受影响。

### 2.8 Performance（图表）

6 个 Tab：Revenue、Gross Margin、Sales Efficiency Ratio、R&D Cost、Sales Forecast Metrics、Net Income。

| 位置 | 金额 | 百分比 | SER |
|---|---|---|---|
| Y 轴刻度 | `$1,200,000.00` → `$1.2M`；负数 `$-200,000.00` → 红色 `($200.0K)` | `-10%` → 红色 `(10%)` | `$1.50` → `1.50x` |
| 悬浮框数值 | `$1,234,567.89` → `$1.2M`；`$-340,123.45` → 红色 `($340.1K)`；<1000 不变 | `45.23%` → `45%`；`-12.5%` → 红色 `(13%)` | `$1.23` → `1.23x`；负数红色 `(0.50x)` |
| 置信区间 p05 / p50 / p95 | 同悬浮框 | 同悬浮框 | 同悬浮框 |
| 缺数据月份的红色标签和悬浮框 | 不变（`$0.00`） | 不变（`0%`） | `$0.00` → `0.00x`，颜色不变 |

另外三点：

- **左边留白**：现在按数字的显示长度算，格式变短后要重新算。现在只按最大值算，数据全是负数时 Y 轴刻度会超出左边界，改成同时看最大值和最小值。
- **百分比 Y 轴**：最小刻度间隔设为 1。整年没有数据时，现在会出现 `0%, 0%, 1%, 1%` 这种重复刻度，Sales Forecast Metrics 里很常见。金额轴没有这个问题。
- **悬浮框底色**：见第 5 节。

### 2.9 公司级 Benchmarking

- Burn Rate：`$-1.2M` → `($1.2M)`，标红。
- 百分比指标：负数加括号标红。
- SER：`2.50` → `2.50x`。
- Runway：不变。
- 悬停提示（指标条上的 "Value: ..."）：现在是后端拼好的完整金额，如 `$-1,234,567.89`，改成缩写写法 `($1.2M)`。
- 后端没给格式化值时，前端有一套备用写法，现在是 `12.3%`（1 位小数）、`$340k`（小写 k、不带小数），一起改成本规则。
- **预测色不变**：数值仍是现在的深蓝 `#0D2B56`，不区分预测，不扩大范围。负数照样标红。
- 百分位写法不变。

### 2.10 组合级 Benchmarking

**明细表**：

- Burn：`$-1.2M` → `($1.2M)`；百分比负数 `(12%)`；SER `2.50` → `2.50x`；Runway 不变。
- 参考值（P25 / P50 等）里的完整金额改成缩写，如 `$1,234.56` → `$1.2K`。
- 缩写过的数字，悬停显示完整金额，负数写成 `($1,234,567.89)`。
- 颜色沿用现在跟 Financial Statements 一致的规则：实际数据灰色 `#4E5153`，预测紫色 `#833ACE`，系统预测带魔杖图标。这次只补上"负数红色加括号"，红色优先，图标仍是紫色。
- 百分位文字（如 `P51`）不变红，仍按实际 / 预测显示灰色或紫色。

**趋势图悬浮框**（选 Trend 视图后悬停在趋势图上）：

| 行 | 百分比 | Net Burn | SER | Runway |
|---|---|---|---|---|
| 各公司的数值 | `-12%` → 红色 `(12%)` | `$-340.0K` → 红色 `($340.0K)` | `$1.23` → `1.23x` | `10.50` 不变 |
| 参考值（P0 … P100） | `-8%` → 红色 `(8%)` | `$-340,000.00` → 红色 `($340.0K)`；`$1,234.56` → `$1.2K` | `1.23` → `1.23x` | 不变 |

- 这两行现在写法就不一样，SER 在主行里被当成了金额。改完统一按原始数值格式化。
- 数值后面的百分位（如 `P51`）、没有数据时的 `N/A`：不变。
- Y 轴是 P0–P100，不动。
- 底色见第 5 节。

### 2.11 Ask Goldie 聊天里的图表

chatbot 回答里的图表由前端画，现在比率写成 `x`、负数金额写成 `$-340,000` 且不缩写。chatbot 的文字改成新写法后，图会跟文字对不上，所以一起改。

- Y 轴刻度和悬浮框：金额 K/M 缩写，负数加括号；百分比取整，只带一个 `%`；比率 2 位小数加 `x`。
- 符号仍是 `$`。
- 不标红：聊天里的图表做不到页面那样的配色，只给负数标红会很突兀。

### 2.12 AI chatbot 回答（Python 提示词和工具）

chatbot 输出的是 Markdown，不做红色要求，只做括号和 `x`。SER、D/A 按 `$` 显示是历史遗留：2026-07-13 为了"和当时的前端一致"改成了 `$`，数据库字段注释写的是 "dimensionless. Not a currency amount."。

- **回答提示词的数字规则**：
  - SER、D/A 改成比率，2 位小数加 `x`；写明"值已经是倍数，不要再乘 100"。
  - 补上"≥1,000 一定缩写，<1,000 不缩写"。
  - 新增"负数一律加括号"。
  - 括号只用来表示负数，不能写 "Revenue ($1.2M)" 这种当注释用的括号。
  - 给图表的数据仍写原始数值，负数用 `-`。
  - Burn：句子里已经用了 "burned" 这类表示方向的词时，写绝对值，如 "burned $340.0K"；括号只用在表格和单独出现的数值。
- **指标目录和工具说明**：两个指标的单位从 `$` 改成比率，`get_financials` 的工具说明同步改。
- **Benchmark 工具自己拼的格式**：SER 从金额改成比率；负金额 `-$58.0K` → `($58.0K)`；负百分比 `-64%` → `(64%)`。字段说明和接口文档同步改。
- **单测**：检查提示词规则的 1 条测试要重写；Benchmark 工具的测试有 4 处要改。
- **版本号**：提示词原地改，不升版本号。回答是给人看的，不算接口格式变化。
- **影响**：发版后提示词缓存会失效一次。老会话里有旧写法，模型短期内可能新旧混用。
- **取数工具的取整**：`get_financials` 交给模型前的两位小数取整，改成和页面一样的逢五进一。

### 2.13 Benchmark 邮件

邮件里的指标数值原来是旧写法（SER 不带单位，负数 `-$1,234.56`）。改用后端共用的 FI 格式方法：金额缩写、负数加括号、百分比取整、SER 写成 `x`；邮件模板支持内联颜色的话负数标红 `#DA5858`。Runway 和空值不变。

## 3. 后端数据和文案修正

### 3.1 D/A 统一返回小数（前置条件）

- 现在：编辑过的月份（有编辑缓存的月份）后端返回 `45%`，其他月份返回 `0.45`。前端会在 `$0.45` 和 `$45.00` 之间跳。
- 改后：一律返回小数 `0.45`，前端显示 `0.45x`。
- 这个值是返回时现算的，不涉及存量数据迁移。
- 必须先改这里，前端才能显示 `x`，否则会显示 `45.00x`。

### 3.2 指标单位定义

Financial Statements 的行定义里，单位写错了三处。Company Report PDF 等后端生成的内容按这个单位来格式化：

| 行 | 现在 | 改后 |
|---|---|---|
| Sales Efficiency Ratio | 货币 | 比率 |
| Debts/Assets Ratio | 百分比 | 比率 |
| Monthly Runway | 货币 | 月数（不加货币符号） |

前端 Financial Statements 按行名判断单位，SER、D/A 也要从货币改成比率。

### 3.3 SER 说明文案

SER 的公式是 (S&M Expenses + S&M Payroll) / New MRR LTM。原文写的 "represented as a dollar amount" 和改成 `x` 矛盾。新文案：

> This ratio, expressed as a multiple (e.g., 1.50x), compares the amount of money spent on sales and marketing with the new monthly recurring revenue the company secures as a result. For example, 1.50x means $1.50 was spent for every $1.00 of new MRR.

和原文比改了三处：换成倍数的说法；"marketing" 改成 "sales and marketing"，和公式一致；加了一句例子。

一共 7 处一起换：

- 前端 4 处：Company overview 的说明、Financial Statements 新旧两版的行提示、Growth 区块的提示（growthTip）。
- Java 3 处：FI Overview 的提示、健康分指标的提示、Financial Statements 的行定义。

### 3.4 SER 标签

`For each dollar spent in MKT` → `S&M spend per $1 of new MRR`。原句读起来像"每花 1 美元能换回多少"，和公式正好相反，配上 `1.23x` 更容易误读。

两处：Company overview 的 Financials 卡片、Company Report PDF。

### 3.5 Portfolio list 的金额缩写字段

Portfolio list 的金额缩写串（ARR、Cash、AR、Long-Term Debt、Burn Rate）是后端拼的，原来保留 2 位小数，已按规则改成 1 位。开发后页面和导出都改成直接用原始数值格式化，这几个串已经没有读取方，记在 Java 待优化项里以后删。

## 4. 接口和跨项目影响

- **接口结构不变**：不加字段，不删字段，不改路径。
- **会变的字段值**：
  - Portfolio list 的金额缩写串（如 `arrStr`）从 2 位小数变成 1 位。
  - 编辑快照里的 D/A 从 `45%` 变成 `0.45`。
  - 行定义里 SER、D/A、Monthly Runway 的单位值。
  - SER 的说明文案和标签。
  - Company overview 接口里 R&D Cost 的标签文本：负数从 `-20% of MRR` 变成 `(20%) of MRR`。
- **Python**：功能不受影响。Python 会调 `/invite/portfolio`，但不读这次变了值的那几个字段。和 Python 共用的 `/portfolio-benchmark/trend` 返回原始数值，这次不动。Python 侧只改提示词、工具说明和工具自己拼的格式（见 2.12）。
- **上线顺序**：Web 和 Java 必须同一版上线。只上 Web：编辑保存过的月份 D/A 会显示成 `45.00x`，SER 标签和提示还是旧文案，导出还是旧格式。只上 Java：编辑快照里 SER、D/A 两行会显示成不带单位的数字，导出和 PDF 比页面先变。Python 提示词可以单独上线，最好和前端同一版，这样 chatbot 回答和页面写法一致。

## 5. 悬浮框底色

图表悬浮框是半透明深灰底，红字放上去看不清。两个悬浮框统一改成 rgb(37, 37, 37)，不透明度 0.95。

| 悬浮框 | 现在 | 改后 |
|---|---|---|
| 组合级 Benchmarking 趋势图 | `rgba(37, 37, 37, 0.6)` | `rgba(37, 37, 37, 0.95)` |
| Performance | `rgba(50, 50, 50, 0.9)` | `rgba(37, 37, 37, 0.95)` |

叠在白色页面上的对比度：

| 底色 | 实际看到的颜色 | 红字 `#DA5858` | 白字 |
|---|---|---|---|
| 趋势图现状（不透明度 0.6） | `#7C7C7C` | 1.1 : 1，看不见 | 4.2 : 1 |
| Performance 现状 | `#474747` | 2.5 : 1 | 9.4 : 1 |
| **改后（不透明度 0.95）** | `#303030` | 3.5 : 1 | 13.2 : 1 |

悬浮框的其他样式（边框、字号、内边距）不变。

## 6. 不在范围、已拍板不改

- 百分位写法（`37%ile`、`37% ile`、`P51`）。
- 公司级 Benchmarking 的预测色。
- Financial Statements 编辑时的输入框。
- Financial Statements 锁定规则：Edit Financial Actuals 只开放当月之前的月份，这是正确的。
- Runway 月数的写法。
- 零值和空值的写法。Performance 缺数据的月份仍显示 `$0.00` / `0%`（SER 只换单位）；缺数据显示 0 还是 `N/A`，后续另开任务统一。
- Benchmarking 的雷达图和趋势线（只画百分位 P0–P100，不是 FI 数值）。
- Health Score 的评分条。
- Investments 列表的 CSV / XLS 导出（内容是投资记录，不是 FI 指标）。FI 没有 Excel 导出。
- 前端 `companyTableExport.tsx`：只挂在用户看不到的位置，不参与导出，不改。
- chatbot 文字回答不标红。
- 已经上传的季度 Benchmark 报告不重新生成。
- 没有页面入口的 QBO 原始报表下载接口：已记到 Java 待优化项，另行清理。

## 7. 开发中查清的三个问题

需求方的口径都已确定。下面三个技术问题在开发中查清了：

1. **Portfolio list 导出怎么拿到币种**：导出和页面用同一份数据，后端已经按 "Convert all currencies to USD" 选好每家公司的数据行，行里带币种。导出的货币符号就取这一行的币种。
2. **Benchmarking 接口里后端拼好的格式化文本**：后端不改。前端两级 Benchmarking 都改成用原始数值格式化，这个文本只在 Runway 和空值时用来兜底。Java 其他代码和 Python 都不读它。
3. **标准化相关代码仍把 D/A、SER 当金额**：只影响 Normalization Tracing 页的显示，不在 FI 范围内，没改。

## 附录：涉及位置

供开发设计参考，路径相对各子仓库根目录。

**web（`web/CIOaas-web/src/`）**

- `components/moneyFormat/Index.tsx`：Financial Statements 金额格式，进位 bug 在这里。
- `utils/utils.ts`：通用缩写函数 `formatNumberAbbreviated` / `formatARRWithUnit`。
- `pages/financial/FinancialEntry/utils.ts`：`formatValue`、锁定列用的 `formatValueWithAbbreviation`、一份重复的缩写函数。
- `pages/financial/FinancialEntry/components/FinanceTable.tsx`：编辑模式锁定列、Compare `N/A` 规则（编辑分支和查看分支各一处）。
- `pages/financial/FinancialEntry/hooks/useFinanceData.ts`、`pages/financial/FinancialEntryV2/hooks/useFinanceData.ts`：行单位判断、SER 行提示。
- `pages/financial/FinancialEntryV2/Index.tsx`：Compare 选择的清空时机（切换 Tab）。
- `pages/financial/overview/index.tsx`：FI Overview（格式函数、Growth 表、门槛值括号、Rule of 40）。
- `pages/companyOverview/home/CompanyOverviewPage.tsx`：Company overview（两份格式函数、Rule of 40、Financials 卡片、SER 说明）。
- `utils/enum.ts`：growthTip。
- `pages/portfolioCompanies/general/companyTable.tsx`：Portfolio list 页面。
- `pages/financial/histories/lineChartsInterval.tsx`、`lineCharts.tsx`、`salesEfficiencyRatio.tsx`：Performance 图表。
- `pages/financial/benchmark/components/OverallScoreBar.tsx`、`components/MetricPercentileBar.tsx`、`services/api/companyFinance/benchmarkAdapters.ts`：公司级 Benchmarking。
- `pages/portfolioCompanies/Benchmarking/components/SnapshotTable.tsx`、`components/TrendChartCard.tsx`：组合级 Benchmarking。两级 Benchmarking 共用的指标格式函数 `formatBenchmarkMetric` 在 `utils/utils.ts`。
- `services/api/benchmark/portfolioBenchmarkService.ts`：趋势图数值格式（SER 被当成金额）。
- `pages/devSupport/chat/utils/charts/shared.ts`：Ask Goldie 图表。

**Java（`java/CIOaas-api/gstdev-cioaas-web/src/main/`）**

- `resources/templates/PortfolioDetailViewPdf.html`、`PortfolioDetailViewImage.html`：Portfolio list 导出模板。
- `java/.../web/system/service/FolderServiceImpl.java`：Portfolio list 导出入口。
- `java/.../web/system/service/CompanyServiceImpl.java`：Portfolio list 金额缩写串。
- `java/.../web/fi/service/FinancialPdfService.java`、`resources/templates/financials-page.html`、`java/.../web/fi/contract/FinancialPdfData.java`：Company Report PDF，财务表格格式函数与季度报告共用。
- `java/.../web/fi/benchmarkreport/service/BenchmarkReportPdfService.java`：季度 Benchmark 报告自己的指标卡格式。
- `java/.../web/fi/util/FinancialStatementsMeta.java`：行定义（单位、SER 说明）。
- `java/.../web/fi/editing/service/FinancialEditingServiceImpl.java`、`java/.../web/fi/service/FiDataCalculateServiceImpl.java`：D/A 两条返回路径。
- `java/.../web/fi/service/FinancialOverviewServiceImpl.java`：FI Overview 提示、SER 标签。
- `java/.../web/fi/service/FinancialSummaryServiceImpl.java`：健康分指标提示、Rule of 40 阈值。
- `java/.../web/fi/util/NumberParseUtil.java`：Benchmarking 格式化文本。
- `java/.../web/fi/enums/NormalizationMetricEnum.java`：仍把 D/A、SER 当金额（第 7 节第 3 条）。

**Python（`python/CIOaas-python/`）**

- `source/ai/prompts/chatbot/retrieval_agent_prompt.py`：回答提示词的数字规则。
- `source/ai/tools/financials_tool.py`：指标单位与工具说明。
- `source/ai/tools/benchmark_data_tool.py`、`source/ai/tools/dto/portfolio_benchmark_result.py`：Benchmark 工具的格式与字段说明。
- `docs/AI-Chatbot/chatbot-tools-v2-interface.md`：工具接口文档。
- `tests/ai/chatbotgraph/test_number_format_directive.py`、`tests/ai/tools_v2/test_benchmark_data_v2.py`：要改的单测。
