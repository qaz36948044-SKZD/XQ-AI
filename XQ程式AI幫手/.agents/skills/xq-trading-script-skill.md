---
description: 撰寫 XQ XScript「交易」（自動交易）腳本的 Skill。以 SetPosition／Buy／Sell／Short／Cover 控制部位，理解 Position 與 Filled 的差異，可使用報價欄位與資料欄位。使用前須先讀 xq-common-rules.md。
---
# XQ 交易腳本撰寫 Skill

> **開始前先讀 `xq-common-rules.md`**（需求假設、查詢來源、欄位／函數驗證、頻率、跨頻率、交付與回覆格式）。
> 本檔只列交易腳本的特有規則。

## 適用時機

「寫一個自動交易策略」「設定進出場條件」「均線交叉買賣」等，在 XQ 自動交易中自動下單的需求。

---

## 需求假設（補充共用規則第 1 節）

- 未說明交易方向 → **只做多**，並在回覆開頭註明。
- 使用者要求放空時，提醒：台股現貨放空需帳戶具備融券／當沖資格；期貨可直接做空。
- 會實際下單，任何不確定的價格、數量、停損設定都要在回覆的「採用假設」中明列。

---

## 交易腳本特有規則

### 1. 類型宣告與輸出
- 第一行：`{@type:autotrade}`
- 用交易函數控制部位（見 `內建函數\交易函數.md`）；不用 `ret`、不用 Plot。

| 函數                          | 作用                         | 說明                                         |
| ----------------------------- | ---------------------------- | -------------------------------------------- |
| `SetPosition(目標部位)`       | 調整到指定部位               | 0 空手、正數多單、負數空單                   |
| `SetPosition(N, 價格)`        | 指定委託價                   | 不傳價格則用策略預設價；`MARKET` 為市價      |
| `SetPosition(N, label:="…")`  | 加指令標記                   | 價格與 label 可同時傳                        |
| `Buy(N)` / `Sell(N)`          | 多單加碼／減碼 N             | `Sell(0)`：有多單時全部平倉                  |
| `Short(N)` / `Cover(N)`       | 空單加碼／回補 N             | `Cover(0)`：有空單時全部回補                 |
| `AddSpread(價格, 檔數)`       | 價格加減 N 檔                | 不會超過漲跌停                               |

注意：持空單時執行 `Buy` 會先把空單全部平倉再加碼；持多單時執行 `Short` 亦同。

### 2. Position 與 Filled（最重要）
| 名稱             | 意義                           |
| ---------------- | ------------------------------ |
| `Position`       | 預期部位（呼叫交易函數後即改變） |
| `Filled`         | 實際成交部位（成交回報後才更新） |
| `FilledAvgPrice` | 未平倉成本；Filled = 0 時為 0  |

- 進出場條件判斷用 `Position`（避免重複送單）。
- 停損停利以實際成本計算時用 `Filled` 與 `FilledAvgPrice`。

### 3. 同一次洗價只執行第一個交易指令
官方說明：「XS 自動交易的執行方式是只執行第一個交易指令，忽略之後的交易指令。」
→ 多個進出場條件要用 `If … Else If …` 排出優先順序，**停損放最前面**。

### 4. 可用的欄位
報價欄位（GetQuote）、資料欄位、共用欄位皆可用；選股欄位專屬（`選股 函數`）不可用。
- `GetQuote` 只有最新值，**不支援回測**。使用者要回測時改用 `GetField`；一定要用時，在回覆註明無法回測。
- 期權保證金：`GetField("原始保證金")`、`GetField("維持保證金")`（只支援指數與 ETF 期貨類商品，不帶頻率）。
- 期權損益金額要乘契約乘數：`GetSymbolInfo("合約乘數")`（台灣期貨、選擇權）。以上需 v7.20.01／個人版 v3.20.01 以上。

### 5. 限制
- `EnterMarketCloseTime(N)` 只支援台股與台灣期貨常用商品。
- `DaysToExpirationTF` 只支援指數類期權；個股期貨到期日用 `GetSymbolInfo("到期日")`。
- 當沖或期貨策略建議加入收盤前平倉。

### 6. 參考範例
`XS_Sample\自動交易\`：0-基本語法、1-常用下單方式、2-下單出場方式、3-Algo策略委託、常見技術分析。

### 7. 變數跨洗價保留：用 `IntrabarPersist` 宣告個別變數，沒有 `[IntrabarPersist = true]` 這種寫法
- ❌ `[IntrabarPersist = true]`（XQ 不支援此語法，編譯失敗）
- ✅ 在 `Var:` 宣告時逐一標註：`Var: IntrabarPersist entryPx(0), IntrabarPersist doneToday(false);`
- 只有需要在同一根 K 棒多次洗價之間保留、或跨 K 棒累積的狀態變數才加（旗標、計數、進場價）；一般計算用的變數不加。
- 若變數宣告在 `Begin … End` 區塊內也可以：`var: intrabarpersist max_profit_point(0);`（見 XS_Sample 2-下單出場方式/08-多單移動停利）。

### 8. 策略層級控管（總資金上限、最多持有 N 檔）
多檔商品同時執行，單一商品的變數看不到其他商品的部位，要用 `SDT_*_L`（共用規則第 11 節）：
- 各商品以 `Symbol` 為 Key 寫入占用資金，進場前用 `SDT_Sum_L("占用資金")` 檢查上限。
- 只在即時區間送單與登記：`GetInfo("IsRealTime") = 1`。
- 送單時先以漲停價估算占用資金，成交後改用 `Filled * FilledAvgPrice` 更新，出場後歸零。
- 「先加總、再送單」之間其他商品可能也送單，會短暫超出上限。上限必須嚴格遵守時，改用 `SDT_SetValueIf_L` 搶名額。
- `_L` 不能回測，回覆中要註明。
- 官方教學範例 2 的參數宣告名稱與使用名稱不一致，不要直接照抄。

---

## 範例

```xscript
{@type:autotrade}
// ==============================================================
// 腳本名稱：均線交叉＋停損停利＋收盤平倉
// 腳本類型：交易　執行頻率：5分　目標商品：台股（只做多，1張）
// ==============================================================

input: StopLossPct(1, "停損%"), TakeProfitPct(2, "停利%");
Var: MA5(0), MA20(0);

MA5  = Average(Close, 5);
MA20 = Average(Close, 20);

// 優先順序：收盤平倉 > 停損 > 停利 > 訊號出場 > 進場
If Position > 0 And EnterMarketCloseTime(5) Then
  SetPosition(0, MARKET, label:="收盤平倉")
Else If Filled > 0 And Close <= FilledAvgPrice * (1 - StopLossPct / 100) Then
  SetPosition(0, MARKET, label:="停損")
Else If Filled > 0 And Close >= FilledAvgPrice * (1 + TakeProfitPct / 100) Then
  SetPosition(0, label:="停利")
Else If Position > 0 And MA5 Cross Below MA20 Then
  SetPosition(0, label:="死亡交叉出場")
Else If Position = 0 And MA5 Cross Above MA20 And Not EnterMarketCloseTime(30) Then
  SetPosition(1, label:="黃金交叉進場");
```

---

## 交易特有常見錯誤

| 錯誤                            | 正確做法                                       |
| ------------------------------- | ---------------------------------------------- |
| 用一般變數控制「全策略」持股檔數或資金 | 變數只屬於單一商品；用 `SDT_*_L`        |
| 用 GetQuote 或 `SDT_*_L` 的策略拿去回測 | 兩者都不支援回測                       |
| 用 `ret = 1` 或 Plot            | 用 SetPosition 等交易函數                      |
| 混淆 Position 與 Filled         | 判斷進出場用 Position；算成本用 Filled／FilledAvgPrice |
| 多個交易指令沒排優先順序        | 同次洗價只執行第一個，用 If／Else If 排序      |
| 在非台股／台期商品用 EnterMarketCloseTime | 該函數只支援台股與台灣期貨             |
| 未說明假設就決定放空或數量      | 預設只做多 1 張，並在回覆中註明                |
| 寫 `[IntrabarPersist = true]` 全域開關 | 不存在此語法；逐一在 `Var:` 以 `IntrabarPersist` 標註需保留的變數 |
