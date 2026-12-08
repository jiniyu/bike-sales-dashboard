# 数据来源与处理说明

## 数据来源

课程分享的 `Sales.csv`（113,036 条订单、18 字段、2011–2016 年、6 个国家、130 款产品），字段含 Date、Year、Month、Country、State、Product_Category、Sub_Category、Product、Age_Group、Customer_Gender、Order_Quantity、Unit_Cost、Unit_Price、Profit、Cost、Revenue；非公开分发文件。

## 获取方式

向课程方获取，或准备字段结构一致的 CSV 放到 `data/Sales.csv`。仓库只附带聚合后的 `examples/data.json`，不含任何订单级明细。

**本仓库不分发、不镜像任何原始数据文件**，也不包含数据快照、缓存或含个人信息的样本。

## 字段与规模

113,036 行 × 18 列，时间跨度 2011–2016；数值字段 Order_Quantity、Unit_Cost、Unit_Price、Profit、Cost、Revenue，维度字段见上。

## 处理方式

`pd.read_csv(..., encoding="gbk")` → 按年 / 月 / 国家 / 类别 / 年龄段 / 季度分组聚合 → 计算 10 项 KPI 与 8 组图表序列 → 输出 JSON → `build_dashboard.py` 注入 HTML 内联常量。

## 隐私与合规

- 仓库内只有源代码、文档与聚合统计结果；不含原始明细数据、密钥、身份信息或临时缓存。
- 整理时已移除源文件中的姓名、学号、本机绝对路径等标识；所有路径改为项目内相对路径。
- 使用课程 / 竞赛 / 第三方数据时，请先向提供方取得授权并遵守其许可与引用要求。
- 若自备数据含用户生成内容（评论、账号、联系方式），请自行完成脱敏后再运行。
- ECharts 5.5.1 采用 Apache-2.0 许可，请保留其许可声明；本仓库不内置该库。