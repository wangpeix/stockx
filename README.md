# stockx

11 只 A 股 / 港股标的的日线与技术指标数据，机器可读。

## 文件

| 文件 | 说明 |
|---|---|
| `daily.json` | 全标的日线 + 均线 + MACD，单文件 |
| `daily.html` | 同一份数据的浏览器可视化（自包含，双击可开） |

## 更新

每个交易日 17:00 之后更新（A 股、港股均已收盘），只包含已收盘的完整交易日。

## 标的

| 代码 | 名称 | 市场 | 币种 |
|---|---|---|---|
| 03032 | 恒生科技ETF | 港股 | HKD |
| 00700 | 腾讯控股 | 港股 | HKD |
| 09988 | 阿里巴巴 | 港股 | HKD |
| 588170 | 科创半导体ETF | 上交所 | CNY |
| 516080 | 创新药ETF | 上交所 | CNY |
| 603259 | 药明康德 | 上交所 | CNY |
| 161725 | 中证白酒 | 深交所 | CNY |
| 600519 | 贵州茅台 | 上交所 | CNY |
| 512890 | 红利低波ETF | 上交所 | CNY |
| 588060 | 科创50ETF | 上交所 | CNY |
| 510300 | 沪深300ETF | 上交所 | CNY |

## 字段

| 字段 | 说明 |
|---|---|
| date | 交易日 YYYY-MM-DD |
| open / high / low / close | 开盘、最高、最低、收盘（不复权） |
| adj_close | 前复权收盘价 |
| adj_factor | 复权因子，adj_close = close × adj_factor |
| volume | 成交量 |
| ma5 / ma10 / ma20 / ma30 / ma60 / ma120 / ma200 / ma250 | 基于 adj_close 的简单移动平均 |
| dif | EMA12 − EMA26 |
| dea | dif 的 9 日 EMA |
| macd | 2 × (dif − dea) |

`_meta.corporate_actions` 记录各标的的除权除息与拆股事件（除权日、每股现金分红、送转比例），用于复权计算。

## 结构

```json
{
  "_meta": { "title": "...", "updated": "YYYY-MM-DD", "macd": "...", "mas": [...],
             "fields": {...}, "corporate_actions": {...}, "symbols": [...] },
  "symbols": {
    "00700": { "name": "腾讯控股", "market": "HK", "currency": "HKD",
               "rows": [ { "date": "2015-01-02", "open": ..., "ma200": ..., "macd": ... } ] }
  }
}
```
