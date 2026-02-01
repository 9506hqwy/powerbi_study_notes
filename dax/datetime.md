# 日付と時刻の関数

## CALENDAR

日付テーブルを作成する。

### CALENDAR 例1

秒単位のカレンダーを作成する。

```text
カレンダー = 
VAR dateTable = CALENDAR(DATE(2026, 1, 15), DATE(2026, 1, 16))
VAR timeTable = GENERATESERIES(TIME(0, 0, 0), TIME(23, 59, 59), TIME(0, 0, 1))
VAR datetimeTable = CROSSJOIN(dateTable, timeTable)
RETURN ADDCOLUMNS(datetimeTable, "日時", [Date] + [Value])
```

`CALENDAR` は `Date` 列のテーブルを作成する。
`GENERATESERIES` 関数は `Value` 列のテーブルを作成する。

![CALENDAR01](../_static/image/dax/datetime-calender-example-01.png)

## 参照

- [日付と時刻の関数](https://learn.microsoft.com/ja-jp/dax/date-and-time-functions-dax)
