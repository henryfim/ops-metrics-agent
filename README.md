运营管理后台
============

面向销售复盘的 Windows 桌面工具。导入日度 Excel 或 CSV，就能用中文查支付订单数和金额，比较两个日期区间，再追问具体哪几天有变化。

[获取 Windows Demo](./运营指标分析系统.zip)

快速上手
--------

1. 下载并解压，双击运行 `运营管理后台.exe`。
2. 把压缩包里的 `示例数据集.xlsx` 拖入软件，也可以导入自己的日度汇总表。
3. 在首页看趋势，或者打开聊天窗口试问下面几个问题。

- 最近 7 天支付订单数环比变化多少？
- 支付金额呢？
- 看看每天的明细。
- 支付订单数是怎么算的？

前三句可以连着问。问到支付金额时，系统会沿用刚才的日期范围。打开逐日明细后，可以核对变化主要集中在哪几天。

项目做法
--------

- 经营概览提供 7 天、14 天和 30 天视图，并显示各期有记录的天数。
- Agent 从问题中提取指标、日期范围和对比方式。后端用 Python 和 FastAPI 查询日度汇总表并计算结果。
- 系统用指标名称和别名检索计算口径，回答会附上来源。使用云端模型时，只把相关口径和必要的计算摘要交给模型。
- 本地规则模式无需 API 密钥。需要使用千问或 DeepSeek 时，可以在软件设置里切换并填入自己的密钥。

样例表由公开零售数据整理成日度汇总。[UCI Online Retail](https://doi.org/10.24432/C5BW33)

Ops Metrics Agent
=================

A Windows desktop demo for reviewing sales performance. Import a daily Excel or CSV report, ask about paid orders or payment totals in Chinese, and compare figures across date ranges. Follow up in the same chat to see the daily figures behind a change.

[Get the Windows demo](./运营指标分析系统.zip)

Quick start
-----------

1. Extract the ZIP archive and run `运营管理后台.exe`.
2. Drag `示例数据集.xlsx` into the app, or import your own daily report.
3. Open the dashboard or ask `最近 7 天支付订单数环比变化多少？` to compare the latest seven days of paid orders with the preceding period.

How it works
------------

The dashboard shows 7-, 14-, and 30-day views and indicates how many days have records. The agent extracts the metric, date range, and comparison method from a question. A Python and FastAPI backend calculates the figures from daily aggregates.

The app retrieves metric definitions by name and alias and cites the source in its answer. When a cloud model is enabled, it receives the relevant definition and a short calculation summary. The local rules mode works without an API key. Qwen and DeepSeek can be configured in the app settings.

The sample workbook contains daily aggregates derived from a public retail dataset. [UCI Online Retail](https://doi.org/10.24432/C5BW33)
