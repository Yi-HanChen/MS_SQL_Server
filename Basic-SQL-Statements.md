# MS SQL Server Notes

## Contents

- [DDL（資料定義語言）](#ddl-data-definition-language)
- [DML（資料操作語言）](#dml-data-manipulation-language)
- [DCL（資料控制語言）](#dcl-data-control-language)
- [DQL（資料查詢語言）](#dql-data-query-language)

---

## DDL (Data Definition Language)
- [CREATE](#CREATE-新增)
- [ALTER](#ALTER-修改)
- [DROP](#DROP-刪除)

### CREATE（新增）

建立資料庫或資料庫物件。

```sql
-- 建立資料庫
CREATE DATABASE DatabaseName;

-- 建立資料表
CREATE TABLE TableName (
    Column1 INT,
    Column2 VARCHAR(50)
);
```


### ALTER（修改）

修改既有資料庫物件的結構。

```sql
-- 新增欄位
ALTER TABLE TableName
ADD ColumnName INT;

-- 修改欄位資料型態
ALTER TABLE TableName
ALTER COLUMN ColumnName VARCHAR(100);

-- 刪除欄位
ALTER TABLE TableName
DROP COLUMN ColumnName;
```


### DROP（刪除）

刪除資料庫或資料庫物件，包含其結構及所包含的資料。

```sql
-- 刪除資料庫
DROP DATABASE DatabaseName;

-- 刪除資料表
DROP TABLE TableName;
```


## Notes

- `CREATE`：建立資料庫物件。
- `ALTER`：修改資料庫物件結構。
- `DROP`：刪除資料庫物件及其結構。
- `DROP TABLE` 與 `DELETE`：前者會刪除整個資料表，後者只刪除資料紀錄。

---

## DML (Data Manipulation Language)

- [INSERT](#INSERT-新增)
- [UPDATE](#UPDATE-修改)
- [DELETE](#DELETE-刪除)
- [SELECT](#SELECT-查詢)
- [MERGE](#MERGE-合併)


### INSERT（新增）

新增資料紀錄至資料表。

```sql
-- 新增單筆資料
INSERT INTO TableName (Column1, Column2)
VALUES (Value1, Value2);

-- 新增多筆資料
INSERT INTO TableName (Column1, Column2)
VALUES
    (Value1, Value2),
    (Value3, Value4);
```


### UPDATE（更新）

修改資料表中既有的資料紀錄。

```sql
UPDATE TableName
SET Column1 = Value1
WHERE Condition;
```


### DELETE（刪除）

刪除資料表中的資料紀錄，不會刪除資料表本身。

```sql
-- 刪除指定資料
DELETE FROM TableName
WHERE Condition;

-- 刪除所有資料
DELETE FROM TableName;
```


### SELECT（查詢）

查詢資料表中的資料。

```sql
-- 查詢所有欄位
SELECT *
FROM TableName;

-- 查詢指定欄位
SELECT Column1, Column2
FROM TableName;

-- 條件查詢
SELECT *
FROM TableName
WHERE Condition;
```
Note: SELECT的詳細語法將在DML部分詳細說明


### MERGE（合併）

比對來源資料（Source）與目標資料（Target），依比對結果執行新增、更新或刪除。

```sql
MERGE INTO TargetTable AS T
USING SourceTable AS S
ON T.ID = S.ID

WHEN MATCHED THEN
    UPDATE SET T.Name = S.Name

WHEN NOT MATCHED BY TARGET THEN
    INSERT (ID, Name)
    VALUES (S.ID, S.Name);
```


## Notes（注意事項）

- `INSERT`：新增資料紀錄。
- `UPDATE`：修改既有資料。
- `DELETE`：刪除資料紀錄，不影響資料表結構。
- `SELECT`：查詢資料；部分教材將其獨立歸類為 DQL。
- `MERGE`：依來源與目標資料的比對結果執行 DML 操作。
- `UPDATE`、`DELETE` 若省略 `WHERE`，會影響所有資料紀錄。
- `JOIN` 是資料表連接的查詢語法，不等同於 `MERGE`。

---

## DDL (Data ControlLanguage)

- [GRANT](#grant-授予權限)
- [REVOKE](#revoke-撤銷權限)
- [DENY](#deny-拒絕權限)


### GRANT（授予權限）

授予使用者或資料庫主體特定權限。

```sql
-- 授予查詢權限
GRANT SELECT
ON OBJECT::TableName
TO UserName;

-- 授予多種權限
GRANT SELECT, INSERT, UPDATE
ON OBJECT::TableName
TO UserName;
```


### REVOKE（撤銷權限）

撤銷先前透過 `GRANT` 或 `DENY` 設定的權限。

```sql
-- 撤銷查詢權限
REVOKE SELECT
ON OBJECT::TableName
FROM UserName;
```


### DENY（拒絕權限）

明確拒絕使用者或資料庫主體的特定權限。

```sql
-- 拒絕查詢權限
DENY SELECT
ON OBJECT::TableName
TO UserName;
```


## Notes（注意事項）

- `GRANT`：授予權限。
- `REVOKE`：撤銷權限設定，不等同於明確拒絕權限。
- `DENY`：明確拒絕權限，通常優先於透過其他方式取得的 `GRANT` 權限。
- 權限可套用於不同層級的安全性物件，例如資料庫、資料表及資料庫結構描述（Schema）。
- `GRANT`、`REVOKE`、`DENY` 的適用主體與權限範圍，依 SQL Server 的安全性設定而定。

---

## DQL (Data Query Language)
