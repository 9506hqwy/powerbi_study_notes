# テーブル操作関数

## SUMMARIZE / SUMMARIZECOLUMNS

グループ化したテーブルを作成する。

`SUMMARIZE` 関数の `name` と `expression` は非推奨なので列を追加する場合は `SUMMARIZECOLUMNS` を使用する。

### SUMMARIZE 例1

年代と地域でグループ化する。

```text
年代別人口 = SUMMARIZECOLUMNS('時点'[年代], '地域'[地域], "総人口", SUM('総人口'[総人口]))
```

年代と地域ごとの合計を表示する。

![SUMMARIZE01](../_static/image/dax/table-summarize-example-01.png)

## テーブルコンストラクタ

テーブルを作成する。

```text
テーブル =
{
    ("A", "x", 1),
    ("B", "y", 2),
    ("C", "z", 3)
}
```

## TOPN

上位 N のテーブルを作成する。

### TOPN 例1

上位 3 とその他のテーブルを作成する。

```text
上位 N =
VAR summary = SUMMARIZE('総人口', '地域'[地域], "総人口", SUM('総人口'[総人口]))
VAR top3 = TOPN(3, summary, [総人口], DESC)
VAR other = EXCEPT(summary, top3)
VAR rest = SUMX(other, [総人口])
VAR top4 = UNION(top3, { ("その他", rest) })
RETURN top4
```

上位 3 とその他の合計を表示する。

![TOPN01](../_static/image/dax/table-topn-example-01.png)

## TREATAS

リレーションシップがないテーブルを関連があるようにフィルタを作成する。

`table_expression` に一時的なテーブルを指定することで複数の条件を指定できる。

```text
条件 = CALCULATE(SUM('総人口'[総人口]),
    TREATAS(
        {
            ("東京都", 2000),
            ("大阪府", 2010)
        },
        '地域'[地域],
        '時点'[年代]
    )
)
```

東京都かつ 2000 年代または大阪府かつ 2010 年代のみ集計する。

![TREATAS01](../_static/image/dax/table-treatas-example-01.png)

## VALUES

一意な値のテーブルを作成する。

```text
地域名 = CONCATENATEX(VALUES('地域'[地域]), '地域'[地域], ", ")
```

スライサで選択した値を表示する。

![VALUES01](../_static/image/dax/table-values-example-01.png)

## 参考

- [テーブル操作関数](https://learn.microsoft.com/ja-jp/dax/table-manipulation-functions-dax)
