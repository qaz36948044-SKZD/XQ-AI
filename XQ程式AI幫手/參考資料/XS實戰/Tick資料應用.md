# XS 實戰：Tick 資料應用與逐筆撮合

> 來源整合：
> 1. [Tick 欄位的應用](https://www.xq.com.tw/lesson/xspractice/tick%E6%AC%84%E4%BD%8D%E7%9A%84%E6%87%89%E7%94%A8/)
> 2. [台股逐筆撮合的連續成交 Tick 序列](https://www.xq.com.tw/lesson/xspractice/%E5%8F%B0%E8%82%A1%E9%80%90%E7%AD%86%E6%92%AE%E5%90%88%E7%9A%84%E7%A9%BF%E5%83%B9tick/)

在盤中進行高頻監控或大單追蹤時，Tick (逐筆成交) 資料是最細緻的數據來源。

---

## 1. 基礎 Tick 欄位說明

在腳本中使用 `GetField("欄位名稱", "Tick")` 取得資料：

| 欄位名稱 | 說明 | 範例/數值 |
| :--- | :--- | :--- |
| **Date** | 成交日期 | 20200611 |
| **Time** | 成交時間 | 103011 (10:30:11) |
| **Close** | 成交價格 | |
| **Volume** | 成交單量 | 該筆成交的張數 |
| **BidAskFlag** | 內外盤標記 | 1:外盤(紅), -1:內盤(綠), 0:中立 |
| **BidPrice** | 買進價格 | 當時的買一價 |
| **AskPrice** | 賣出價格 | 當時的賣一價 |
| **SeqNo** | 資料編號 | 每個交易日從 1 開始重新編制 |

**語法技巧：**
- Tick 資料是一個序列，可使用 `[1]`, `[2]` 取得前一筆資料。例如：`GetField("Close", "Tick")[1]` 代表前一筆成交價。

---

## 2. 逐筆洗價 (Intrabar) 的關鍵技術

### A. 處理「快市」漏單問題
在快市情況下，兩次洗價之間可能產生多筆 Tick。為了確保不漏掉任何一筆大單，建議使用 `SeqNo` 搭配 `While` 迴圈：

```xscript
input: filterVolume(100, "大單門檻");
var: IntraBarPersist last_seqno(0); // 跨洗價保留上一次序號
var: curr_seqno(0);

curr_seqno = GetField("SeqNo", "Tick");
if last_seqno = 0 then last_seqno = curr_seqno - 1;

var: seq_no(0), offset(0);
seq_no = curr_seqno;
offset = 0;

// 從最新的一筆往回跑，直到追上上一次處理到的編號
while seq_no > last_seqno
begin
    value3 = GetField("Volume", "Tick")[offset];
    if value3 >= filterVolume then ret = 1; // 發現大單
    
    seq_no = seq_no - 1;
    offset = offset + 1;
end;

last_seqno = curr_seqno; // 更新紀錄
```

---

## 3. 逐筆撮合與連續成交序列

### TickGroup 欄位
用於識別該筆成交在「逐筆撮合」系統中的狀態：
- `-1`：非逐筆撮合（如開盤、收盤的那一筆集合競價）。
- `0`：逐筆撮合產生的單一成交。
- `1`：連續成交序列的**第一筆**。
- `2`：連續成交序列的**中間筆**。
- `3`：連續成交序列的**最後一筆**。

---

## 4. 進階函數：ReadTicks

當需要一次處理大量 Tick 時，`ReadTicks` 效率更高。它會將資料存入二維陣列：

```xscript
Array: tick_array[100, 11](0); // 宣告 100 列、11 欄的陣列
row_count = ReadTicks(tick_array, readtick_cookie);
```

### ReadTicks 陣列索引定義：
1. **日期**
2. **時間**
3. **成交價**
4. **成交量**
5. **內外盤註記** (1:買, -1:賣)
6. **Tick 編號 (SeqNo)**
7. **連續成交筆數** (若合併多筆則 > 1)
8. **連續成交序列首筆位置**
9. **連續成交序列末筆位置**
10. **總成交量** (連續序列的加總量)
11. **總成交金額** (元)

**優點：** `ReadTicks` 會自動將「連續成交序列」合併為陣列中的一列（Row），方便直接判斷該次撮合的總量。
