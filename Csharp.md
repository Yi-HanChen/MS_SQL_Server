### 01. 基本概念介紹
- [物件導向](#1-物件導向)
- [存取修飾詞](#2-存取修飾詞)
- 
### 02.

<br>

# 基本概念介紹
## 1. 物件導向
- 封裝 (Encapsulation)
  - 將多個屬性、方法和其他成員包裝成單一物件

```
public class Rectangle
{
  int Length;
  int Width;
}
```

- 繼承 (Inheritance)
- 多型 (Polymorphism)

Note:
- 抽象化 (Abstraction)
- 動態繫結 (Dynamic Binding)

## 2. 存取修飾詞

|存取修飾詞|權限範圍|
|---|---|
| private | 類別本身 |
| protectde | 類別本身及子類別 |
| public | ALL |
| internal | 同一組件（專案）中的類別 |
| protected interal | 同一組件中的類別、類別本身及子類別 |

Note:
- 類別（Class）預設為internal
- 類別中的成員（方法、屬性等）預設為private
- 介面（interface）中的成員預設為public
