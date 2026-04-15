# Stock-Analysis

本项目是一个AI驱动的A股综合分析工具，支持对A股上市公司进行多维度分析，并自动生成结构化分析报告。

## 目录结构

```
reports/
    002478_常宝股份_20260413.html
    002478_常宝股份_20260413.md
    600036_招商银行_20260402.html
    600036_招商银行_20260402.md
    603871_嘉友国际_20260402.html
    603871_嘉友国际_20260402.md
```

- `reports/` 目录下存放自动生成的分析报告，支持 Markdown 和 HTML 格式，文件名格式为：`股票代码_公司名_报告日期.后缀`

## 功能简介

- 支持输入A股股票代码或公司名称，自动抓取并分析相关数据
- 分析维度包括：基本面、财务健康、行业对比、估值、行情强弱、股东机构动向
- 输出结构化的分析报告，便于投资决策

## 使用方法

1. 克隆本项目：

```bash
git clone <repo-url>
cd Stock-Analysis
```

2. 安装依赖（需Python 3.8+）：

```bash
pip install -r requirements.txt
```

3. 运行分析工具（假设有 main.py 或入口脚本）：

```bash
python main.py
```

4. 按提示输入股票代码或公司名称，分析报告将自动生成在 `reports/` 目录下。

## 依赖说明

- AKShare：用于获取A股相关数据
- 其他依赖详见 requirements.txt

## 贡献

欢迎提交 issue 或 pull request 以完善本项目。

## License

MIT
