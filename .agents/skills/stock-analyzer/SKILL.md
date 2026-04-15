---
name: stock-analyzer
description: AI驱动的A股综合分析工具。当用户提到分析股票、查看某只股票、研究上市公司、做股票研究报告、评估A股投资价值、分析公司基本面/财务/估值/股东结构时，必须使用此skill。即使用户只说"帮我看看XX股票"、"XX公司怎么样"、"分析一下XXX"，只要涉及A股个股分析，都应触发此skill。使用AKShare获取数据，从基本面、财务健康、行业对比、估值、行情强弱、股东机构动向六个维度做综合判断，输出结构化分析报告。
---

# 股票综合分析 Skill

## 概述

本 skill 对A股个股进行系统性多维分析，使用 AKShare 获取公开数据，从基本面到资金面全方位评估，最终给出结构化评级报告。

分析维度：
1. 业绩增长质量
2. 主营业务结构
3. 盈利质量与费用稳定性
4. 财务健康校验
5. 项目与产能兑现验证
6. 管理层承诺兑现度
7. 同行业对比
8. 估值分析
9. 行情与相对强弱
10. 题材热度与板块活跃度
11. 十大股东与机构动向

---

## 执行流程

### 第一步：识别股票代码

从用户输入中提取股票代码或公司名称。如果用户给的是公司名，先用 AKShare 搜索对应代码：

```python
import akshare as ak
df = ak.stock_info_a_code_name()
result = df[df['name'].str.contains('公司名关键词')]
```

明确告知用户你找到的是哪只股票（代码+名称），然后继续。

### 第一步（补充）：从交易所获取年报原文

**在数据抓取之前，先从巨潮资讯（CNINFO，A股官方披露平台）拉取年报/半年报摘要，用于 M1/M5/M6 归因分析时引用管理层原话。**

```python
import requests, pdfplumber, io, subprocess, sys

# 确保 pdfplumber 已安装
try:
    import pdfplumber
except ImportError:
    subprocess.run([sys.executable, "-m", "pip", "install", "pdfplumber", "-q"], check=True)
    import pdfplumber

CNINFO_HEADERS = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
    'Referer': 'https://www.cninfo.com.cn'
}

def get_cninfo_org_id(stock_code):
    """从巨潮资讯获取公司 orgId（必须先查，再拉公告）"""
    r = requests.post(
        'https://www.cninfo.com.cn/new/information/topSearch/query',
        data={'keyWord': stock_code, 'maxNum': 5},
        headers=CNINFO_HEADERS, timeout=15)
    results = r.json()
    if results:
        return results[0].get('orgId'), results[0].get('zwjc', '')
    return None, ''

def get_cninfo_annual_reports(stock_code, org_id, plate='sh'):
    """
    获取巨潮资讯年报列表
    plate: 'sh'=沪市, 'sz'=深市, 'bj'=北交所
    返回: [{'title': ..., 'date': ..., 'url': ...}, ...]
    """
    r = requests.post(
        'https://www.cninfo.com.cn/new/hisAnnouncement/query',
        data={
            'stock': f'{stock_code},{org_id}',
            'tabName': 'fulltext',
            'pageSize': 10, 'pageNum': 1,
            'column': 'sse' if plate == 'sh' else 'szse',
            'category': 'category_ndbg_szsh',  # 年度报告
            'plate': plate, 'seDate': '',
            'searchkey': '', 'sortName': '', 'sortType': '', 'isHLtitle': True
        },
        headers=CNINFO_HEADERS, timeout=15)
    announcements = r.json().get('announcements') or []
    return [{
        'title': a.get('announcementTitle', ''),
        'date': a.get('announcementTime', ''),
        'url': 'https://static.cninfo.com.cn/' + a.get('adjunctUrl', '')
    } for a in announcements]

def extract_mda_from_annual_report(pdf_url):
    """
    下载年报 PDF 并提取"经营情况讨论与分析"关键段落
    返回: dict with keys 'revenue_change', 'profit_change', 'business_review', 'outlook'
    """
    try:
        r = requests.get(pdf_url, headers=CNINFO_HEADERS, timeout=60)
        pdf = pdfplumber.open(io.BytesIO(r.content))
        text = '\n'.join(page.extract_text() or '' for page in pdf.pages)
        
        # 提取关键数据段落
        keywords = ['经营情况', '营业收入', '净利润', '同比增长', '同比下降',
                    '主要原因', '业绩', '重大变化', '主营业务收入']
        lines = text.split('\n')
        relevant = []
        seen = set()
        for i, line in enumerate(lines):
            if any(kw in line for kw in keywords) and line not in seen and len(line) > 15:
                seen.add(line)
                ctx = '\n'.join(lines[max(0,i-1):i+5])
                relevant.append(ctx[:400])
        
        return '\n---\n'.join(relevant[:20])
    except Exception as e:
        return f'⚠️ PDF解析失败: {e}'

# 执行流程：
# 1. 获取 orgId
org_id, company_name = get_cninfo_org_id(stock_code)

# 2. 获取年报列表（自动判断板块）
plate = 'sh' if stock_code.startswith('6') else 'sz'
annual_reports = get_cninfo_annual_reports(stock_code, org_id, plate)
print(f"找到 {len(annual_reports)} 份年报：")
for r in annual_reports[:5]:
    print(f"  {r['title']} → {r['url']}")

# 3. 下载最新年报摘要 PDF，提取 MD&A 内容
if annual_reports:
    # 优先用"摘要"（文件较小），找不到用完整年报
    summary = next((r for r in annual_reports if '摘要' in r['title']), annual_reports[0])
    mda_text = extract_mda_from_annual_report(summary['url'])
    annual_report_urls = {r['title']: r['url'] for r in annual_reports[:4]}
else:
    mda_text = '⚠️ 未能从巨潮资讯获取年报'
    annual_report_urls = {}
```

**提取管理层 MD&A 关键段落：**
从年报正文中查找"经营情况讨论与分析"、"业务回顾"、"影响业绩的主要因素"等章节，提取管理层对当期业绩变化的官方解释，在报告中用 `📋` 格式引用。

### 第二步：并行数据抓取

同时抓取以下数据（能并行的尽量并行，减少等待时间）。

**数据源优先级与 Fallback 策略**

每类数据按以下顺序依次尝试，失败立即切换下一个，全部失败才标注"数据暂不可用"：

```
① AKShare 默认接口
    ↓ 失败
② AKShare 新浪财经接口（_sina 后缀）
    ↓ 失败
③ AKShare 东方财富接口（_em 后缀）
    ↓ 失败
④ efinance（直接封装东方财富，无需token）
    ↓ 失败
⑤ BaoStock（免费历史数据）
    ↓ 全部失败
⚠️ 数据暂不可用，在报告中标注
```

> AKShare 本身已封装新浪财经和东方财富，优先用 AKShare 各接口变体，避免引入额外依赖。

首先确认备用库是否已安装：
```python
import subprocess, sys
for pkg in ["efinance", "baostock"]:
    try:
        __import__(pkg)
    except ImportError:
        subprocess.run([sys.executable, "-m", "pip", "install", pkg, "-q"], check=True)
```

---

**基础信息**
```python
try:
    info = ak.stock_individual_info_em(symbol="000001")       # 东方财富
except:
    info = ak.stock_profile_cninfo(symbol="000001")           # 巨潮备用
```

**财务数据（近8个季度）**
```python
# 利润表
try:
    profit = ak.stock_financial_report_sina(stock="sh000001", symbol="利润表")   # ① 新浪
except:
    try:
        profit = ak.stock_profit_sheet_by_quarterly_em(symbol="000001")          # ③ 东方财富
    except:
        import efinance as ef
        profit = ef.stock.get_financial_statement("000001")                       # ④ efinance

# 资产负债表
try:
    balance = ak.stock_financial_report_sina(stock="sh000001", symbol="资产负债表")
except:
    try:
        balance = ak.stock_balance_sheet_by_quarterly_em(symbol="000001")
    except:
        import efinance as ef
        balance = ef.stock.get_balance_sheet("000001")

# 现金流量表
try:
    cashflow = ak.stock_financial_report_sina(stock="sh000001", symbol="现金流量表")
except:
    try:
        cashflow = ak.stock_cash_flow_sheet_by_quarterly_em(symbol="000001")
    except:
        import efinance as ef
        cashflow = ef.stock.get_cash_flow_statement("000001")

# 综合财务指标（ROE/毛利率/负债率等）
try:
    fin_ind = ak.stock_financial_analysis_indicator(symbol="000001", start_year="2021")  # 新浪
except:
    try:
        fin_ind = ak.stock_financial_abstract_ths(symbol="000001", indicator="按年度")   # 同花顺
    except:
        import efinance as ef
        fin_ind = ef.stock.get_financial_analysis_indicator("000001")

# 主营业务构成
try:
    main_biz = ak.stock_zygc_em(symbol="000001")               # 东方财富
except:
    try:
        main_biz = ak.stock_zygc_ym(symbol="000001")           # 云蒙备用
    except:
        main_biz = None  # 标注：主营拆分数据暂不可用
```

**行情数据**
```python
try:
    hist = ak.stock_zh_a_hist(symbol="000001", period="daily",
                               start_date="20240101", adjust="qfq")              # 东方财富
except:
    try:
        hist = ak.stock_zh_a_daily(symbol="sh000001", adjust="qfq")             # 新浪
    except:
        try:
            import efinance as ef
            hist = ef.stock.get_quote_history("000001")                          # efinance
        except:
            try:
                import baostock as bs, pandas as pd
                lg = bs.login()
                rs = bs.query_history_k_data_plus(
                    "sh.000001", "date,close,volume",
                    start_date="2024-01-01", frequency="d", adjustflag="2")
                rows = []
                while rs.error_code == '0' and rs.next():
                    rows.append(rs.get_row_data())
                hist = pd.DataFrame(rows, columns=rs.fields)
                bs.logout()
            except:
                hist = None  # 标注：行情数据暂不可用

# 实时行情
try:
    spot = ak.stock_zh_a_spot_em()
    realtime = spot[spot["代码"] == "000001"]                                    # 东方财富实时
except:
    try:
        realtime = ak.stock_bid_ask_em(symbol="000001")                          # 东方财富盘口
    except:
        import efinance as ef
        realtime = ef.stock.get_realtime_quotes(["000001"])
```

**股东数据**
```python
for date in ["20241231", "20240930", "20240630"]:
    try:
        holders = ak.stock_gdfx_free_top_10_em(symbol="000001", date=date)      # 东方财富
    except:
        try:
            holders = ak.stock_main_stock_holder(stock="000001")                # 新浪
        except:
            holders = None

try:
    holder_count = ak.stock_zh_a_gdhs_detail_em(symbol="000001")                # 东方财富户数
except:
    holder_count = None
```

**行业数据**
```python
try:
    industry_peers = ak.stock_board_industry_cons_em(symbol="行业名称")         # 东方财富
except:
    try:
        import efinance as ef
        industry_peers = ef.stock.get_industry_stocks("行业名称")
    except:
        industry_peers = None
```

**估值数据**
```python
try:
    pe = ak.stock_zh_valuation_baidu(symbol="000001", indicator="市盈率(TTM)", period="近三年")
    pb = ak.stock_zh_valuation_baidu(symbol="000001", indicator="市净率", period="近三年")
except:
    try:
        valuation = ak.stock_a_lg_indicator(symbol="000001")                    # 乐咕乐股（东方财富）
        pe = valuation[["date", "pe"]]
        pb = valuation[["date", "pb"]]
    except:
        try:
            pe_df = ak.stock_financial_analysis_indicator(symbol="000001", start_year="2021")
            pe = pb = pe_df  # 从综合指标中提取
        except:
            pe = pb = None  # 标注：估值历史数据暂不可用
```

> **重要原则：**
> - 静默切换备用源，不因单个接口报错中断整体分析
> - 全部备用源均失败时，标注：`⚠️ 数据暂不可用（新浪/东方财富/efinance 均失败）`
> - 禁止捏造或估算数据填充，宁可留白


### 第三步：各模块分析

逐一运行以下分析模块。详细分析逻辑见 `references/analysis-modules.md`。

| 模块编号 | 模块名称 | 核心判断输出 |
|---------|---------|------------|
| M1 | 业绩增长分析 | 增长趋势标签（高增/稳健/放缓/衰退） |
| M2 | 主营业务结构 | 核心盈利业务 + 增长驱动业务 |
| M3 | 盈利质量与费用 | 是否存在异常（毛利骤降/费用失控） |
| M4 | 财务健康校验 | 财务逻辑是否自洽 |
| M5 | 项目产能验证 | 项目兑现：落地/进行中/仅讲故事 |
| M6 | 管理层承诺兑现 | 兑现率与可信度：高/中/低 |
| M7 | 同行业对比 | 行业内地位：领先/中等/偏弱 |
| M8 | 估值分析 | 估值状态：高估/合理/低估 |
| M9 | 行情强弱 | 超额收益情况 |
| M10 | 题材热度 | 是否当前主线题材 |
| M11 | 股东机构动向 | 机构态度：增持/持平/减仓 |

### 第四步：输出结构化报告并保存到文件

**先生成完整报告内容，再写入 Markdown 文件：**

```python
import os
from datetime import date

# 报告保存路径：当前工作目录下的 reports/ 文件夹
report_dir = os.path.join(os.getcwd(), "reports")
os.makedirs(report_dir, exist_ok=True)

# 文件名格式：股票代码_股票名称_日期.md
filename = f"{stock_code}_{stock_name}_{date.today().strftime('%Y%m%d')}.md"
report_path = os.path.join(report_dir, filename)

# 将报告内容写入文件
with open(report_path, "w", encoding="utf-8") as f:
    f.write(report_content)

print(f"✅ 报告已保存：{report_path}")
```

完成后告知用户文件保存路径。

### 第五步：导出 PDF（使用 Playwright MCP / Edge 无头模式）

**先将 Markdown 渲染为带样式的 HTML，再用 Playwright MCP 或 Edge 无头模式打印为 PDF。**

#### 5.1 生成 HTML

```python
import re, os

def md_to_html_file(md_path):
    """将分析报告 Markdown 转为带样式的 HTML"""
    html_path = md_path.replace('.md', '.html')
    with open(md_path, encoding='utf-8') as f:
        md = f.read()
    html = md
    # Code blocks
    def escape_code(m):
        code = m.group(1).replace('&','&amp;').replace('<','&lt;').replace('>','&gt;')
        return '<pre><code>' + code + '</code></pre>'
    html = re.sub(r'```[\w]*\n(.*?)```', escape_code, html, flags=re.DOTALL)
    for level, tag in [(4,'h4'),(3,'h3'),(2,'h2'),(1,'h1')]:
        html = re.sub(rf'^{"#"*level} (.+)$', rf'<{tag}>\1</{tag}>', html, flags=re.MULTILINE)
    html = re.sub(r'\*\*(.+?)\*\*', r'<strong>\1</strong>', html)
    html = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', lambda m: f'<a href="{m.group(2)}">{m.group(1)}</a>', html)
    def convert_table(match):
        lines = [l.strip() for l in match.group(0).strip().split('\n') if l.strip()]
        rows = [l for l in lines if not re.match(r'^\|[-| :]+\|$', l)]
        result = '<table>\n'
        for i, row in enumerate(rows):
            cells = [c.strip() for c in row.strip('|').split('|')]
            tag = 'th' if i == 0 else 'td'
            result += '<tr>' + ''.join(f'<{tag}>{c}</{tag}>' for c in cells) + '</tr>\n'
        return result + '</table>\n'
    html = re.sub(r'(\|.+\|\n?)+', convert_table, html)
    html = re.sub(r'^> (.+)$', r'<blockquote>\1</blockquote>', html, flags=re.MULTILINE)
    html = re.sub(r'^---$', '<hr>', html, flags=re.MULTILINE)
    html = re.sub(r'^- (.+)$', r'<li>\1</li>', html, flags=re.MULTILINE)
    html = re.sub(r'^\d+\. (.+)$', r'<li>\1</li>', html, flags=re.MULTILINE)
    html = re.sub(r'(<li>.*?</li>\n?)+', lambda m: '<ul>\n'+m.group(0)+'</ul>\n', html, flags=re.DOTALL)
    lines_out = []
    for line in html.split('\n'):
        s = line.strip()
        if s and not s.startswith('<') and not s.endswith('>'):
            lines_out.append(f'<p>{s}</p>')
        else:
            lines_out.append(line)
    html = '\n'.join(lines_out)
    CSS = """
    body{font-family:"Microsoft YaHei","PingFang SC",sans-serif;font-size:13.5px;line-height:1.85;
         color:#1a1a1a;max-width:980px;margin:0 auto;padding:28px 44px;background:#fff}
    h1{font-size:21px;color:#1a237e;border-bottom:3px solid #3f51b5;padding-bottom:10px;margin-top:0}
    h2{font-size:17px;color:#283593;margin-top:32px;border-left:5px solid #3f51b5;
       padding:7px 7px 7px 12px;background:#f5f6ff;border-radius:0 4px 4px 0}
    h3{font-size:15px;color:#37474f;margin-top:22px;border-bottom:1px solid #e0e0e0;padding-bottom:4px}
    table{border-collapse:collapse;width:100%;margin:14px 0;font-size:13px}
    th{background:#3f51b5;color:#fff;padding:9px 13px;text-align:left}
    td{padding:7px 13px;border:1px solid #dde;vertical-align:top}
    tr:nth-child(even) td{background:#f7f8ff}
    blockquote{background:#e8f4fd;border-left:5px solid #2196f3;margin:10px 0;
               padding:10px 18px;border-radius:0 6px 6px 0;font-size:13px}
    pre code{display:block;background:#f5f5f5;padding:14px;border-radius:5px;
             font-size:12px;white-space:pre-wrap;color:#333}
    a{color:#1565c0;text-decoration:none}
    hr{border:none;border-top:1.5px solid #e0e0e0;margin:24px 0}
    @media print{body{padding:15px 25px;font-size:12.5px}h2{page-break-after:avoid}
                 table{page-break-inside:avoid}}
    """
    full = f'<!DOCTYPE html>\n<html lang="zh-CN"><head><meta charset="utf-8"><title>股票分析报告</title><style>{CSS}</style></head><body>{html}</body></html>'
    with open(html_path, 'w', encoding='utf-8') as f:
        f.write(full)
    print(f"✅ HTML 已生成：{html_path}")
    return html_path

html_path = md_to_html_file(report_path)
file_url = "file:///" + html_path.replace("\\", "/")
pdf_path = report_path.replace('.md', '.pdf')
```

#### 5.2 调用 Playwright MCP 生成 PDF

**使用 Playwright MCP（VSCode 中已配置 `microsoft/playwright-mcp`）：**

```
# Playwright MCP 调用步骤：
browser_navigate(url=file_url)       # 打开本地 HTML（file:/// 格式）
browser_pdf_save(filename=pdf_path)  # 保存为 PDF
```

**降级方案 — Edge 无头模式（不需要 MCP，直接可用）：**

```python
import subprocess

def generate_pdf_edge(html_path, pdf_path):
    edge_paths = [
        r"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe",
        r"C:\Program Files\Microsoft\Edge\Application\msedge.exe",
    ]
    edge = next((p for p in edge_paths if os.path.exists(p)), None)
    if not edge:
        print("⚠️ 未找到 Edge，请在浏览器中打开 HTML 后手动 Ctrl+P 打印为 PDF")
        return
    file_url = "file:///" + html_path.replace("\\", "/")
    subprocess.run([edge, "--headless", "--disable-gpu", "--no-sandbox",
                    f"--print-to-pdf={pdf_path}", "--print-to-pdf-no-header", file_url],
                   capture_output=True, timeout=30)
    if os.path.exists(pdf_path):
        print(f"✅ PDF 已生成：{pdf_path} ({os.path.getsize(pdf_path)//1024} KB)")
    else:
        print("⚠️ PDF 生成失败，请手动打印")

generate_pdf_edge(html_path, pdf_path)
```

> 生成文件清单：
> - `reports/{code}_{name}_{date}.md` — Markdown 原文
> - `reports/{code}_{name}_{date}.html` — 带样式 HTML（可在浏览器预览）
> - `reports/{code}_{name}_{date}.pdf` — PDF 打印版本

严格按以下模板生成报告内容，不要省略任何章节：

---

## 📊 [股票名称]（[代码]）综合分析报告

**分析日期：** YYYY-MM-DD  
**数据来源：** AKShare / 公司公告

---

### 一、核心结论

| 维度 | 评分（1-10） | 标签 |
|-----|------------|-----|
| 基本面综合 | X/10 | 标签 |
| 财务健康 | X/10 | 标签 |
| 业务逻辑与兑现度 | X/10 | 标签 |
| 行业地位与估值 | X/10 | 标签 |
| 行情强弱与题材 | X/10 | 标签 |
| 股东机构认可度 | X/10 | 标签 |

**综合评级：** 🟢 强烈看好 / 🔵 看好 / 🟡 观望 / 🟠 谨慎 / 🔴 回避

**一句话总结：** （50字以内概括核心逻辑）

---

### 二、业绩增长分析（M1）

**输出内容：**
1. 近8个季度/近5年营收、净利润的数值表格（数据来自 AKShare）
2. 增长趋势判断
3. **归因分析**：解释业绩变动背后的原因
4. 增长质量标签：**高增 / 稳健 / 放缓 / 衰退**

### ⚠️ 归因分析写作规则（M1 核心要求）

**目标：** 解释"为什么"业绩变动，而不是重复"变动了多少"。

年报中的营收/利润数字已经在数据表格中呈现，归因分析段落**不要再复述这些数字**。年报引用的用途是：**从管理层视角解释驱动业绩变化的原因**（如成本变化、业务量增减、政策影响、汇率等）。

**写作结构：**
```
营收/利润发生了[上升/下降]，原因是：
├─ 📋 管理层解释：引用年报中对该变化的官方说明（解释原因的段落，非重复数字）
└─ <span style="color:red">【推测】</span>：年报未提及但合理推断的原因
```

**好的示例：**
> 2024年营收同比下降1.6%。
>
> **归因：**
> 📋 **管理层解释（2024年报，巨潮资讯）：** "受贷款市场报价利率下调影响，净利息收益率较上年下降0.17个百分点，净利息收入承压……"
>
> <span style="color:red">【推测】</span> 代销基金、理财产品手续费受资本市场低迷影响有所下滑，加剧了非利息收入的萎缩。

**错误示例（禁止）：**
> 📋 **管理层解释（2024年报）：** "报告期内，公司实现营业收入XX亿元，同比增长XX%，实现净利润XX亿元……"
> *(这是在重复已有的数字，而非解释原因，禁止这样引用)*

**引用规则：**
- **📋 格式**：仅用于引用年报中**解释原因**的段落，注明年报年份及来源
- **<span style="color:red">【推测】</span>**：凡无法在官方公告中找到明确依据的分析，必须标注；不得以确定性语气表述推断内容

### 三、主营业务结构（M2）

**数据获取：**
```python
main_biz = ak.stock_zygc_em(symbol="000001")  # 主营业务构成（按产品/地区）
```

**必须输出以下表格（使用实际数据，若接口不可用则注明）：**

| 业务板块 | 营收（亿元） | 营收占比 | 毛利润（亿元） | 毛利占比 | 毛利率 | YoY |
|---------|-----------|---------|-------------|---------|-------|-----|
| 业务A | | | | | | |
| 业务B | | | | | | |
| 合计 | | 100% | | 100% | | |

- 核心盈利业务（毛利占比最高）& 增长驱动业务（营收增速最快）识别
- 若数据不可用（AKShare接口报错），说明原因并基于年报已知信息补充

### 四、盈利质量与费用分析（M3）

- 毛利率趋势（图/表）
- 三费费率变化及合理性
- 异常点标注

### 五、财务健康校验（M4）

- 经营现金流 vs 净利润匹配度
- 资产负债率、有息负债
- 应收账款周转天数
- 财务数据逻辑自洽性判断

### 六、项目与产能验证（M5）

- 在建/新建项目列表
- 各项目进展跟踪（兑现/延期/未兑现）
- 资本开支与产能对应

**归因分析规则（同M1）：**
- 📋 **管理层解释（巨潮年报原文）：** "……"
- 推测须标红：`<span style="color:red">【推测】……</span>`

### 七、管理层承诺兑现（M6）

- 历史公告中的目标与承诺（**从巨潮资讯获取年报原文，直接引用**，注明出处年份）
- 实际兑现情况（用财务数据对照）
- **可信度评分：高 / 中 / 低**

> 格式示例：
> | 时间 | 承诺原文（巨潮年报原句） | 实际结果 | 兑现情况 |
> |-----|----------------------|---------|---------|
> | 2023年报 | "预计2024年营收增长20%以上" | 实际增长X% | ✅/❌/⚠️ |
>
> 若无法获取原文：`<span style="color:red">【推测】无法从巨潮获取原文，以下为推断。</span>`

### 八、同行业对比（M7）

| 指标 | 本公司 | 行业均值 | 行业地位 |
|-----|-------|---------|--------|
| 营收增速 | | | |
| 毛利率 | | | |
| 负债率 | | | |

**行业地位：领先 / 中等 / 偏弱**

### 九、估值分析（M8）

- 当前PE/PB/PS/PEG
- 历史估值分位
- 与行业均值对比
- **估值判断：高估 / 合理 / 低估**

### 十、行情与相对强弱（M9）

| 周期 | 个股涨幅 | 行业涨幅 | 大盘涨幅 | 超额收益 |
|-----|---------|---------|---------|---------|
| 近1日 | | | | |
| 近7日 | | | | |
| 近30日 | | | | |
| 近90日 | | | | |

### 十一、题材热度与板块活跃度（M10）

- 所属热门题材
- 题材强度与资金热度
- 是否当前主线

### 十二、十大股东与机构动向（M11）

- 十大流通股东近3期变动表
- 机构类型分布（社保/公募/北向/私募）
- **社保信号：是否入驻、动向**
- 筹码集中度：集中 / 分散

---

### 十三、核心风险点

1. [风险点1]
2. [风险点2]
3. [风险点3]
...

---

### 十四、数据来源与引用链接

> 所有数据来源于公开披露，以下为本报告引用的原始资料链接：

| 来源 | 文件/链接 | 说明 |
|------|---------|------|
| 巨潮资讯（上交所/深交所官方披露） | [2024年年度报告全文](https://static.cninfo.com.cn/...) | 年报 PDF |
| 巨潮资讯 | [2024年年度报告摘要](https://static.cninfo.com.cn/...) | 摘要 PDF |
| 巨潮资讯 | [2024年三季报](https://static.cninfo.com.cn/...) | 季报 |
| 巨潮资讯公告检索 | [https://www.cninfo.com.cn/new/disclosure/stock?scode=XXXXXX](https://www.cninfo.com.cn/new/disclosure/stock?scode=XXXXXX) | 公司全部公告入口 |
| AKShare | [https://akshare.akfamily.xyz/](https://akshare.akfamily.xyz/) | 财务/行情/估值数据接口 |
| BaoStock | [http://www.baostock.com/](http://www.baostock.com/) | 历史行情备用数据源 |

> 📌 **巨潮资讯公司公告页**：`https://www.cninfo.com.cn/new/disclosure/stock?scode={stock_code}`  
> 📌 **上交所公司信息**（沪市）：`https://www.sse.com.cn/assetsservice/assetssearch.do?keyword={stock_code}`  
> 📌 **深交所公司信息**（深市）：`https://www.szse.cn/market/product/stock/list/index.html`

---

*本报告基于公开数据（交易所官方披露+AKShare）自动生成，仅供参考，不构成投资建议。*  
*生成时间：YYYY-MM-DD HH:MM*

---

## 重要注意事项

- **数据时效**：AKShare 部分财务数据可能有季度延迟，在报告中注明数据截止日期
- **Fallback 策略**：数据获取按 AKShare新浪接口 → AKShare东方财富接口 → efinance → BaoStock 顺序自动降级，全部失败才标注"数据暂不可用"
- **备用库安装**：efinance 和 baostock 在第二步开始前自动检测并安装
- **不捏造数据**：所有备用源均失败时，用 `⚠️ 数据暂不可用` 标注，禁止估算或虚构数据
- **A股代码格式**：沪市以"sh"前缀，深市以"sz"前缀；部分接口只需纯数字代码，注意区分
- **科创板/创业板**：注意估值逻辑差异，科创板用PS/市值比营收更有意义
- **北向数据**：沪股通/深股通持仓数据可通过 `ak.stock_hsgt_north_net_flow_in_em()` 获取

## 参考文件

如需各分析模块的详细计算方法，请读取：
- `references/analysis-modules.md` — 各模块详细分析逻辑与指标计算公式
