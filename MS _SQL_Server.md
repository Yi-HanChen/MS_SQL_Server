# MS SQL Server Notes

SQL Server 2025 學習筆記

## Contents

### 01. SQL (Structured Query Language)
- [資料型態](#資料型態-data-types)
- [資料庫完整性限制](#資料庫完整性限制-database-integrity-constraints)
- [基本SQL語法及常用函式](#基本SQL語法及常用函式)

### 02. T-SQL
- 變數
- 常用語法
- 預存程序 (Stored Procrdures)
- 錯誤及例外處理

### 03. Environment
- Microsoft SQL Server 2025
- 常用操作

<br>

# 資料型態 (Data Types)

## 1. 布林值 (bit)

- 布林值只能儲存 0、1 或 NULL 三種狀態
  
- SQL Server 會對 bit 欄位的儲存做最佳化：
  - 資料表的 bit 欄位數小於等於 8 時，用 1 Byte的空間儲存
  - 資料表的 bit 欄位數介於 8 ~ 16 時，用 2 Bytes的空間儲存，以此類推

<br>

## 2. 整數型態

| 資料型態 | 儲存體大小 | 範圍 |
|---|---|---|
| `TINYINT` | 1 Byte | 0～255 的整數 |
| `SMALLINT` | 2 Bytes | -32768 ~ 32767 |
| `INT` | 4 Bytes | -2147483648 ~ 2147483647 |
| `BIGINT` | 8 Bytes | -2⁶³ ~ 2⁶³-1 |

<br>

## 2. 精確數值資料
- `DECIMAL(p,s)` 和 `NUMERIC(p,s)` 功能相同，具有固定有效位數與小數位數

- `p`（Precision）：有效位數，為 1 ~ 38 之間的值，預設為 18
- `s`（Scale）：小數位數，預設為 0

<br>

| 有效位數 | 儲存空間 |
|---|---|
| 1 ~ 9 | 5 Bytes |
| 10 ~ 19 | 9 Bytes |
| 20 ~ 28 | 13 Bytes |
| 29 ~ 38 | 17 Bytes |

<br>

## 3. 近似數值資料

| 資料型態 | 有效位數 | 儲存空間 |
|---|---|---|
| `REAL` | 7 | 4 Bytes |
| `FLOAT(1~24)` | 7 | 4 Bytes |
| `FLOAT(25~53)` | 15 | 8 Bytes |

Note: 
- `FLOAT(24)` 等同於 ISO 的 `REAL`
- `FLOAT(53)` 等同於 ISO 的 `DOUBLE`
- 近似值不適合用於精確計算
- 不建議使用近似值欄位做為主鍵

<br>

## 4. 日期與時間型態

| 資料型態 | 預設格式 | 精確度 | 儲存空間 |
|---|---|---|---|
| `DATE` | YYYY-MM-DD | 1 天 | 3 Bytes |
| `TIME` | hh:mm:ss[.nnnnnnn] | 100ns | 5 Bytes |
| `SMALLDATETIME` | YYYY-MM-DD hh:mm:ss | 1 m | 4 Bytes |
| `DATETIME` | YYYY-MM-DD hh:mm:ss.nnn | 3.33 ms | 8 Bytes |
| `DATETIME2` | YYYY-MM-DD hh:mm:ss[.nnnnnnn] | 100 ns | 6 ~ 8 Bytes |
| `DATETIMEOFFSET` | YYYY-MM-DD hh:mm:ss[.nnnnnnn] [+/-]hh:mm | 100ns | 10 Bytes |

Note:
- 為方便移植，在新的開發中建議使用符合 SQL 標準的 `DATE` `TIME` `DATETIME2` `DATETIMEOFFSET`
- `TIME` `DATETIME2` `DATETIMEOFFSET`秒數小數部分有效位數預設為 7

<br>

## 5. 字元型態

| 資料型態 | 說明 | 字串最大長度 | 儲存空間 |
|---|---|---|---|
| `CHAR(n)` | 固定長度非 Unicode 字串 | 1 ~ 8000 | n Bytes |
| `VARCHAR(n)` | 可變長度非 Unicode 字串 | 1 ~ 8000 | n Bytes |
| `VARCHAR(MAX)` | 可變長度大型非 Unicode 字串 | 約 2 GB | n+2 Bytes |
| `NCHAR(n)` | 固定長度 Unicode 字串 | 1 ~ 4000 | 2n Bytes |
| `NVARCHAR(n)` | 可變長度 Unicode 字串 | 1 ~ 4000 | 2n Bytes|
| `NVARCHAR(MAX)` | 可變長度大型 Unicode 字串 | 約 2 GB | 2n+2 Bytes |

Note: 
- Unicode 字串前須加上 N
- 舉例：N'這是一個Unicode字串'

<br>

## 6. 其他型態

| 資料型態 | 說明 |
|---|---|
| `BINARY(n)` | 固定長度二進位資料 |
| `VARBINARY(n)` | 可變長度二進位資料 |
| `VARBINARY(MAX)` | 可變長度大型二進位資料 |
| `UNIQUEIDENTIFIER` | GUID／UUID |
| `XML` | XML 格式資料 |
| `JSON` | JSON 資料型態（SQL Server 2025 新增） |
| `SQL_VARIANT` | 可儲存多種 SQL Server 資料型態的值 |

<br>

# 資料庫完整性限制 (Database Integrity Constraints)

## 1. 實體完整性 (Entity Integrity)
- 每筆資料必須是可識別的
- 主鍵 (PRIMARY KEY) 必須唯一
- 主鍵不可為空值 (NULL)

## 2. 參考完整性 (Referential Integrity)
- 外鍵可允許為NULL
- 外鍵不為NULL時，必須對應到父表中的有效鍵值

## 3. 使用者定義之完整性 (User-Defined Integrity)
- 根據實際需求設定資料限制
- 常用：
  - `NOT NULL`：不可為 NULL
  - `CHECK`：限制資料值範圍
  - `DEFAULT`：設定預設值
  - `UNIQUE`：確保資料不重複

<br>

# 基本SQL語法及常用函式
- [Basic-SQL-Statements.md](Basic-SQL-Statements.md)


## Reference（參考資料）

- [Microsoft Learn - Data Types](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql)
