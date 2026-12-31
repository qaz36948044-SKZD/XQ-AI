# XS 實戰：isfirstcall 函數說明

> 來源：[XQ 官網教學](https://www.xq.com.tw/lesson/xspractice/xs%E5%87%BD%E6%95%B8%E3%80%8Cisfirstcall%E3%80%8D%E8%AA%AA%E6%98%8E/)

`isfirstcall` 函數用來判斷目前的洗價（Wash）是否為特定區間內的「第一次」。這在需要進行初始化、歸零、或單次執行邏輯時非常實用。

---

## 1. 五種參數情境

根據傳入的字串參數，`isfirstcall` 會判斷不同的時間點：

### A. `isfirstcall("")`：此次執行的第一次
腳本啟動後的絕對第一次洗價。
- **用途**：全域變數初始化。

### B. `isfirstcall("Bar")`：此根 K 棒的第一次
每一根 K 棒產生的第一筆洗價。
- **用途**：在 K 棒開盤時重置「單根 K 棒內的計數器」。
- **範例**：
  ```xscript
  var: IntraBarPersist counts(0);
  if isfirstcall("Bar") then counts = 0; // 每根 K 棒開始時歸零
  if condition1 then counts += 1;
  ```

### C. `isfirstcall("Date")`：此交易日的第一次
新交易日開始的第一筆洗價（包含台指期夜盤）。
- **用途**：跨日清倉、重置每日交易上限。
- **範例**：
  ```xscript
  if isfirstcall("Date") and Position > 0 then SetPosition(0, label:="開盤清倉");
  ```

### D. `isfirstcall("Realtime")`：進入即時洗價的第一次
腳本跑完歷史回補，剛進入「目前最新行情」的第一筆洗價。
- **用途**：啟動計時器、紀錄進入盤中的起始時間。

### E. `isfirstcall("RealBar")`：即時區間產生成交後的第一次
進入即時區間後，且該商品**真正產生第一筆成交事件**時。
- **優點**：比 `"Date"` 更安全。若市場暫緩開盤（無成交），此條件不會成立，避免空洗。
- **用途**：確保有成交量後才啟動指標計算。

---

## 2. 語法優化對比

### 傳統寫法 (不使用 `isfirstcall`)
需要手動維護 `IntraBarPersist` 變數與 `currentbar` 的比較。
```xscript
var: intrabarpersist _lastBar(0);
if _lastBar <> currentbar then 
begin
    // 執行一次性邏輯
    _lastBar = currentbar;
end;
```

### 使用 `isfirstcall` 寫法
語法更直觀，且易於閱讀。
```xscript
if isfirstcall("Bar") then 
begin
    // 執行一次性邏輯
end;
```

---

## 3. 注意事項
- **洗價速度**：在快市時，`isfirstcall("Bar")` 依然保證只會觸發一次。
- **商品頻率**：不同頻率（日、分、Tick）的「第一筆」定義會隨之改變，使用時需確認目前的腳本執行頻率。
