# 自行车销售经营数据大屏（ECharts）

用 Python 聚合订单 CSV，再用 ECharts 构建离线可用的经营数据大屏（8 个可视化组件），复现 DataV 式「导入数据源 → 创建看板 → 组件绑定字段 → 发布」链路。

## 目录结构

```
├── src/prepare_data.py      # CSV → 指标 JSON
├── src/build_dashboard.py   # 指标注入模板 → index.html
├── src/index_template.html  # 大屏模板（引用 assets/echarts.min.js）
├── examples/data.json       # 预生成聚合指标，可直接演示
├── docs/
├── data/sample/            # 随仓库附带的练习数据与在线预览
└── requirements.txt
```

## 数据说明

原始 `Sales.csv` 不入库；仓库自带聚合后的 `examples/data.json`（仅指标，不含订单明细），可直接生成大屏查看效果。接入自有数据时把同结构 CSV 放到 `data/Sales.csv`。

> **随仓库附带的练习数据已脱敏、合成或来自公开数据集，不含任何个人身份信息、密钥或隐私内容。** 数据来源、字段含义、文件格式与注意事项见 [`docs/DATA.md`](docs/DATA.md)，下载入口见下方「练习数据」。

## 练习数据 · 查看 / 下载

本仓库附带可直接用于练习的数据。在 GitHub 上点开 CSV 可**在线查看表格**，进入文件详情页后用 `Raw` 或 `Download` **下载**；也可以 `git clone` 整个仓库一次性取回。

| 文件 | 格式 | 规模 | 大小 | 性质 |
|---|---|---|---|---|
| [`data/sample/Sales.csv`](data/sample/Sales.csv) | CSV | 113036 行 × 18 列 | 14883 KB | Kaggle 公开数据集（全量） |
| [`data/sample/Sales_preview_200.csv`](data/sample/Sales_preview_200.csv) | CSV | 200 行 × 18 列 | 27 KB | 在线预览（前 200 行） |

清单与合规说明见 [`data/sample/README.md`](data/sample/README.md)，完整字段字典见 [`docs/DATA.md`](docs/DATA.md)。

[查看全部 6 个项目的数据总览 →](DATA_CATALOG.md)

### 放到脚本能读的位置

```bash
python src/prepare_data.py --data data/sample/Sales.csv --out examples/data.json
python src/build_dashboard.py
```

## 运行 / 使用

### 环境准备

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 运行步骤

```bash
# 1) 用仓库自带示例指标直接生成大屏
python src/build_dashboard.py

# 2) 离线打开前下载 ECharts（Apache-2.0）
mkdir -p assets && curl -L -o assets/echarts.min.js \
  https://cdn.jsdelivr.net/npm/echarts@5.5.1/dist/echarts.min.js
# 浏览器打开 index.html

# 3) 接入自己的数据重新聚合
python src/prepare_data.py --data data/Sales.csv --out examples/data.json
python src/build_dashboard.py --data examples/data.json --out index.html
```

## 结果摘要

8 个组件：年度营收与利润、类别占比、月度分布、国家排行、年龄结构、季度趋势、国家 × 类别堆叠、热销单品 Top10。示例指标：累计营收 8527 万元、利润 3222 万元、113,036 笔订单、平均利润率 37.79%、平均客单价 754.37 元。

## 复现与注意事项

- 指标以 `const DATA` 内联进 HTML，避免 `file://` 下 fetch 跨域，双击即可打开。
- 所有图表监听 `window.resize` 自动重绘；样式为深蓝科技风三行网格。
- ECharts 5.5.1 由使用者自行下载（不内置第三方库）；也可把模板中的本地引用改为 CDN 地址。

## 许可

代码与文档采用 [MIT](LICENSE) 许可。原始数据权利归原提供方所有；第三方库与数据集请遵守各自许可与引用要求。
