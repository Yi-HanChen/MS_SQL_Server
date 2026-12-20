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



# 資料型態 (Data Types)

## 1. 數值型態 (Numeric)

| 資料型態 | 說明 |
|---|---|
| `BIT` | 0、1 或 NULL |
| `TINYINT` | 0～255 的整數 |
| `SMALLINT` | 小範圍整數 |
| `INT` | 整數 |
| `BIGINT` | 大範圍整數 |
| `DECIMAL(p,s)` | 精確小數 |
| `NUMERIC(p,s)` | 等同於 DECIMAL |
| `FLOAT` | 近似浮點數 |
| `REAL` | 近似浮點數，精度較低 |


## 2. 字元型態 (Character)

| 資料型態 | 說明 |
|---|---|
| `CHAR(n)` | 固定長度非 Unicode 字串 |
| `VARCHAR(n)` | 可變長度非 Unicode 字串 |
| `VARCHAR(MAX)` | 可變長度大型非 Unicode 字串 |
| `NCHAR(n)` | 固定長度 Unicode 字串 |
| `NVARCHAR(n)` | 可變長度 Unicode 字串 |
| `NVARCHAR(MAX)` | 可變長度大型 Unicode 字串 |


## 3. 日期與時間型態 (Dateime）

| 資料型態 | 說明 |
|---|---|
| `DATE` | 日期 |
| `TIME` | 時間 |
| `SMALLDATETIME` | 日期與時間，精度為分鐘 |
| `DATETIME` | 日期與時間 |
| `DATETIME2` | 日期與時間，較高精度 |
| `DATETIMEOFFSET` | 包含時區偏移量的日期與時間 |


## 4. 其他型態

| 資料型態 | 說明 |
|---|---|
| `BINARY(n)` | 固定長度二進位資料 |
| `VARBINARY(n)` | 可變長度二進位資料 |
| `VARBINARY(MAX)` | 可變長度大型二進位資料 |
| `UNIQUEIDENTIFIER` | GUID／UUID |
| `XML` | XML 格式資料 |
| `JSON` | JSON 資料型態（SQL Server 2025 新增） |
| `SQL_VARIANT` | 可儲存多種 SQL Server 資料型態的值 |


## 5. Important Notes（重要觀念）

- `CHAR` 與 `VARCHAR`：固定長度與可變長度。
- `NCHAR` 與 `NVARCHAR`：Unicode 字串，適合儲存中文等多國語言文字。
- `DECIMAL(p,s)`：
  - `p`（Precision）：總位數。
  - `s`（Scale）：小數位數。
- `FLOAT` 與 `REAL`：近似數值，不適合需要精確小數運算的情境。
- `DATETIME2`：通常比舊式 `DATETIME` 更適合新設計。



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



# 基本SQL語法及常用函式
- Basic-SQL-Statements.md


## Reference（參考資料）

- [Microsoft Learn - Data Types](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql)
