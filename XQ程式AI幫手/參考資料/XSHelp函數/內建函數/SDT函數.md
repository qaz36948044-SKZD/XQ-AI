# SDT函數（共享資料表）

> 分類代碼：`SDTFUNC`
> 來源：[XSHelp](https://xshelp.xq.com.tw/XSHelp/lists?a=SDTFUNC)、[官方教學](https://www.xq.com.tw/lesson/xspractice/sdt-sharedatatable/)
> 整理日期：2026-12-31。需 XQ 企業版 v7.20.01／個人版 v3.20.01 以上。
> 共 **38** 個函數（19 個功能，各有一般版與 `_L` 版）

SDT 是以字串 Key 查列的二維表格，每格可存數值或字串。

## 範圍與支援平台

- 無後綴：每個執行商品各有一份，互相看不到。
- `_L`：同一策略內所有商品共用一份。參數與用法和無後綴版相同。

| 執行平台 | 無後綴 | `_L` | CSV 匯入 |
|---|:-:|:-:|:-:|
| 指標 | ✅ | ❌ | ❌ |
| 選股、選股回測 | ✅ | ❌ | ❌ |
| 策略雷達（警示） | ✅ | ✅ | ❌ |
| 策略雷達回測 | ✅ | ❌ | ❌ |
| 自動交易 | ✅ | ✅ | ✅ |
| 自動交易回測 | ✅ | ❌ | ❌ |

在不支援的平台呼叫 `_L` 會回傳錯誤。

## 規則

- 兩種範圍各只有 1 份表；上限 5000 列、100 行（不含 Key），超過 100 行會執行錯誤。
- Key 與欄名不分大小寫，各最長 100 字元。
- `column` 可用 1～100 的數字或欄名；同一腳本不要混用兩種指定方式。
- 只保留最新狀態，與 K 棒無關，**不能用 `[n]` 取前期值**。
- 取回的 Key 沒有固定順序；需要順序時用 `SDT_SortKey`／`SDT_Sort`／`SDT_SortString`。
- 接收 Key 的陣列要宣告成一維字串空陣列：`array: _keyName[]("");`，筆數用 `Array_GetMaxIndex(_keyName)`。
- `order` 為 **-1 由小到大（預設）、1 由大到小**，容易寫反。
- `_L` 只保證單次函數呼叫安全。「先讀、再依結果寫」要用 `SDT_SetValueIf_L`／`SDT_SetStringIf_L` 一次完成。
- CSV 只在策略啟動時讀一次；勾選自動儲存後約每 10 秒寫回，異常關閉時不保證完整。

---

### `SDT_Average`

（共用版：`SDT_Average_L`）

**語法：**

```
取得SDT中指定行的數值平均。
回傳數值=SDT_Average(column)
傳入一個參數：
- 第一個參數column：要計算平均的直行，可傳入 1~100 的數字，或直行名稱字串。
```

**說明：**

回傳SDT指定直行的平均值。
統計前會嘗試將直行值轉為數值，無法轉換的列以 0 計算後納入平均。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_Average&group=SDTFUNC)

---

### `SDT_GetKeys`

（共用版：`SDT_GetKeys_L`）

**語法：**

```
取得SDT所有的key。
SDT_GetKeys(output_key_array)
傳入一個參數：
- 第一個參數output_key_array：一維字串陣列(輸出用)，函數會將目前所有 key 填入此陣列。
```

**說明：**

將 SDT 內目前存在的 key 寫入傳入的字串陣列，供腳本逐一取出查詢。
取回的 key 沒有順序保證(存入順序不等於取回順序)；若需依序處理，請改用 SDT_SortKey / SDT_Sort。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_GetKeys&group=SDTFUNC)

---

### `SDT_GetString`

（共用版：`SDT_GetString_L`）

**語法：**

```
取得SDT中指定欄位的字串。
回傳字串=SDT_GetString(key, column, default:="")
傳入三個參數(default為選填)：
- 第一個參數key：要讀取的資料列鍵值，字串，大小寫不分。
- 第二個參數column：要讀取的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第三個參數default(選填)：當 key 或 column 不存在時要回傳的預設值，預設為空字串。
```

**說明：**

回傳SDT指定key列、column行的字串。
若找不到key或column，回傳 default(未指定時為空字串)。
若欄位實際存放的是數值，會自動轉為字串 (例如 12 轉成 "12"，轉換樣式由系統決定)。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_GetString&group=SDTFUNC)

---

### `SDT_GetValue`

（共用版：`SDT_GetValue_L`）

**語法：**

```
取得SDT中指定欄位的數值。
回傳數值=SDT_GetValue(key, column, default:=0)
傳入三個參數(default為選填)：
- 第一個參數key：要讀取的資料列鍵值，字串，可為商品代碼或任意字串，大小寫不分。
- 第二個參數column：要讀取的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第三個參數default(選填)：當 key 或 column 不存在時要回傳的預設值，預設為 0。
```

**說明：**

回傳SDT指定key列、column行的數值。
若找不到key或column，回傳 default(未指定時為 0)。
若欄位實際存放的是字串，會嘗試自動轉為數值 (例如 "1" 轉成 1)，無法轉換則回傳 0。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_GetValue&group=SDTFUNC)

---

### `SDT_HasKey`

（共用版：`SDT_HasKey_L`）

**語法：**

```
判斷傳入的字串是否包含在SDT的key中。
回傳布林值=SDT_HasKey(key)
傳入一個參數：
- 第一個參數key：要檢查的資料列鍵值，字串，大小寫不分。
```

**說明：**

檢查 SDT 內是否存在指定的key。
存在回傳 True，不存在回傳 False。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_HasKey&group=SDTFUNC)

---

### `SDT_Max`

（共用版：`SDT_Max_L`）

**語法：**

```
取得SDT中指定行的最大值以及對應key。
回傳數值=SDT_Max(column)
回傳數值=SDT_Max(column, output_key)
傳入一至兩個參數：
- 第一個參數column：要取最大值的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第二個參數output_key(選填)：字串變數(輸出用)，用以取回最大值所在列的 key。
```

**說明：**

回傳SDT指定直行的最大值；若傳入output_key，會一併將最大值所在列的 key 寫入該變數。
無法轉為數值的列會被略過；若有多個 key 同為最大值，output_key回傳字串排序較小的 key。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_Max&group=SDTFUNC)

---

### `SDT_Median`

（共用版：`SDT_Median_L`）

**語法：**

```
取得SDT中指定行的中位數以及對應key。
回傳數值=SDT_Median(column)
回傳數值=SDT_Median(column, output_key)
傳入一至兩個參數：
- 第一個參數column：要取中位數的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第二個參數output_key(選填)：字串變數(輸出用)，用以取回中位數所在列的 key。
```

**說明：**

回傳SDT指定直行的中位數；若傳入output_key，會一併將該列的 key 寫入該變數。
無法轉為數值的列會被略過後再計算中位數。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_Median&group=SDTFUNC)

---

### `SDT_Min`

（共用版：`SDT_Min_L`）

**語法：**

```
取得SDT中指定行的最小值以及對應key。
回傳數值=SDT_Min(column)
回傳數值=SDT_Min(column, output_key)
傳入一至兩個參數：
- 第一個參數column：要取最小值的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第二個參數output_key(選填)：字串變數(輸出用)，用以取回最小值所在列的 key。
```

**說明：**

回傳SDT指定直行的最小值；若傳入output_key，會一併將最小值所在列的 key 寫入該變數。
無法轉為數值的列會被略過；若有多個 key 同為最小值，output_key回傳字串排序較小的 key。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_Min&group=SDTFUNC)

---

### `SDT_RemoveAll`

（共用版：`SDT_RemoveAll_L`）

**語法：**

```
將整個SDT移除。
SDT_RemoveAll()
```

**說明：**

一次移除此 SDT 內的所有資料(清空整張表)。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_RemoveAll&group=SDTFUNC)

---

### `SDT_RemoveKey`

（共用版：`SDT_RemoveKey_L`）

**語法：**

```
移除指定的SDT key及該列的資料。
SDT_RemoveKey(key)
傳入一個參數：
- 第一個參數key：要移除的資料列鍵值，字串，大小寫不分。
```

**說明：**

移除SDT指定key所對應的整列資料，包含key一併移除。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_RemoveKey&group=SDTFUNC)

---

### `SDT_SetColumnName`

（共用版：`SDT_SetColumnName_L`）

**語法：**

```
命名或修改SDT指定行的名稱。
SDT_SetColumnName(column_num, column_name)
傳入兩個參數：
- 第一個參數column_num：要命名的直行序號(數字)。
- 第二個參數column_name：該直行的新名稱(字串)。
```

**說明：**

將SDT中第column_num行的名稱設定或修改為column_name。
適用於初次以 SDT_SetValue / SDT_SetString 未指定欄名，或需修改既有欄名時。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_SetColumnName&group=SDTFUNC)

---

### `SDT_SetString`

（共用版：`SDT_SetString_L`）

**語法：**

```
寫入SDT中指定欄位的字串。
SDT_SetString(key, column, value)
傳入三個參數：
- 第一個參數key：要寫入的資料列鍵值，字串，大小寫不分。
- 第二個參數column：要寫入的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第三個參數value：要寫入的字串。
```

**說明：**

將字串value寫入SDT指定的key列，column行。
若column為字串且不存在，會在最後一行之後新增該行。
若column傳數字且大於現有行數，會一併補齊中間的空白欄，例如目前有1 ~ 5行，若傳入10則會建立6~10行。
欄號超過 100 或直行總數超過 100 時回傳錯誤。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_SetString&group=SDTFUNC)

---

### `SDT_SetStringIf`

（共用版：`SDT_SetStringIf_L`）

**語法：**

```
若SDT指定欄位條件符合的話則寫入字串。
回傳布林值=SDT_SetStringIf(key, column, newvalue, oldvalue)
傳入四個參數：
- 第一個參數key：要寫入的資料列鍵值，字串，大小寫不分。
- 第二個參數column：要寫入的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第三個參數newvalue：欲寫入的新字串。
- 第四個參數oldvalue：預期的目前字串，用以比對。
```

**說明：**

只有在目前SDT指定欄位字串等於oldvalue時，才會將其覆寫為newvalue並回傳 True；否則不寫入並回傳 False。
此函數可用以確保同一時間點只有一個商品/策略能成功寫入。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_SetStringIf&group=SDTFUNC)

---

### `SDT_SetValue`

（共用版：`SDT_SetValue_L`）

**語法：**

```
寫入SDT中指定欄位的數值。
SDT_SetValue(key, column, value)
傳入三個參數：
- 第一個參數key：要寫入的資料列鍵值，字串，大小寫不分。
- 第二個參數column：要寫入的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第三個參數value：要寫入的數值。
```

**說明：**

將數值value寫入SDT指定的 key列、column行。
若column為字串且不存在，會在最後一行之後新增該行。
若column傳數字且大於現有行數，會一併補齊中間的空白欄，例如目前有1 ~ 5行，若傳入10則會建立6~10行。
欄號超過 100 或直行總數超過 100 時回傳錯誤。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_SetValue&group=SDTFUNC)

---

### `SDT_SetValueIf`

（共用版：`SDT_SetValueIf_L`）

**語法：**

```
若SDT指定欄位條件符合的話則寫入數值。
回傳布林值=SDT_SetValueIf(key, column, newvalue, oldvalue)
傳入四個參數：
- 第一個參數key：要寫入的資料列鍵值，字串，大小寫不分。
- 第二個參數column：要寫入的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第三個參數newvalue：欲寫入的新數值。
- 第四個參數oldvalue：預期的目前數值，用以比對。
```

**說明：**

只有在目前SDT指定欄位數值等於oldvalue時，才會將其覆寫為newvalue並回傳 True；否則不寫入並回傳 False。
此函數可用以確保同一時間點只有一個商品/策略能成功寫入。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_SetValueIf&group=SDTFUNC)

---

### `SDT_Sort`

（共用版：`SDT_Sort_L`）

**語法：**

```
取得依照SDT指定行的數值排序後的key陣列。
SDT_Sort(column, sorted_key_array, order:=-1)
傳入三個參數(order為選填)：
- 第一個參數column：作為排序依據的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第二個參數sorted_key_array：一維字串陣列(輸出用)，用以接收排序後的 key。
- 第三個參數order(選填)：排序方向，-1 為由小到大(預設)，1 為由大到小。
```

**說明：**

依SDT指定直行的數值作排序，並將排序後的 key 寫入傳入的字串陣列。
欄位值會先轉為數值再排序，無法轉換的列會排在陣列最後面。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_Sort&group=SDTFUNC)

---

### `SDT_SortKey`

（共用版：`SDT_SortKey_L`）

**語法：**

```
取得依照SDT key排序的陣列。
SDT_SortKey(sorted_key_array, order:=-1)
傳入兩個參數(order為選填)：
- 第一個參數sorted_key_array：一維字串陣列(輸出用)，用以接收排序後的 key。
- 第二個參數order(選填)：排序方向，-1 為由小到大(預設)，1 為由大到小。
```

**說明：**

依SDT的 key 排序，並將排序後的 key 寫入傳入的字串陣列。
可用來在腳本中依序讀取各列資訊。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_SortKey&group=SDTFUNC)

---

### `SDT_SortString`

（共用版：`SDT_SortString_L`）

**語法：**

```
取得依照SDT指定行的字串排序後的key陣列。
SDT_SortString(column, sorted_key_array, order:=-1)
傳入三個參數(order為選填)：
- 第一個參數column：作為排序依據的直行，可傳入 1~100 的數字，或直行名稱字串。
- 第二個參數sorted_key_array：一維字串陣列(輸出用)，用以接收排序後的 key。
- 第三個參數order(選填)：排序方向，-1 為由小到大(預設)，1 為由大到小。
```

**說明：**

依SDT指定直行的字串作排序，並將排序後的 key 寫入傳入的字串陣列。
欄位值會先轉為字串再排序，無法轉換的列會排在結果最後面。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_SortString&group=SDTFUNC)

---

### `SDT_Sum`

（共用版：`SDT_Sum_L`）

**語法：**

```
取得SDT中指定行的數值加總。
回傳數值=SDT_Sum(column)
傳入一個參數：
- 第一個參數column：要加總的直行，可傳入 1~100 的數字，或直行名稱字串。
```

**說明：**

回傳SDT中指定直行所有列的數值總和。
統計前會嘗試將直行值轉為數值，無法轉換的列以 0 計算。

> [查看文件](https://xshelp.xq.com.tw/XSHelp/?HelpName=SDT_Sum&group=SDTFUNC)

---

