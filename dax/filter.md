# フィルター関数

## ALL / ALLEXCEPT

`ALL` 関数はフィルタを削除してテーブルの行を返却する。
削除する列の指定もできる。

`ALLEXCEPT` 関数は指定した列のフィルタのみ保持してテーブルの行を返却する。

`CALCULATE` 関数のフィルタ修飾子として使用することでフィルタの削除もできる。

### ALL 例1

総人口テーブルのすべての行を返却して合計を評価する。

```text
総合計 = SUMX(ALL('総人口'), '総人口'[総人口])
```

各行にすべての合計を表示する。

![ALL01](../_static/image/dax/filter-all-example-01.png)

### ALL 例2

フィルター修飾子関数として総人口テーブルのすべてのフィルタを解除して合計を評価する。

```text
総合計 = CALCULATE(SUM('総人口'[総人口]), ALL('総人口'))
```

各行にすべての合計を表示する。

![ALL02](../_static/image/dax/filter-all-example-02.png)

## ALLSELECTED

ビジュアル外部によるフィルタは保持し
ビジュアル内部のフィルタ(行フィルタ、列フィルタ)を削除してテーブルの行を返却する。

テーブルビジュアルの場合は行フィルタは削除されスライサのフィルタは保持される。

### ALLSELECTED 例1

スライサで選択した項目の合計を評価する。

```text
選択した総合計 = SUMX(ALLSELECTED('総人口'), '総人口'[総人口])
```

各行に選択した項目の合計を表示する。

![ALLSELECTED01](../_static/image/dax/filter-allselected-example-01.png)

## CALCULATE

フィルタを指定して集計値を評価する。

- ブール型フィルター式は [FILTER](https://learn.microsoft.com/ja-jp/dax/filter-function-dax) 関数と等価な評価になる。
  - メジャーを使用するときは `FILTER` 関数を使用する必要がある。
- テーブルフィルター式はテーブルまたはテーブルを返却する関数を指定する。
  - たとえば `DATEADD` 関数を使用して時間をシフトさせて集計できる。
- フィルタ修飾子関数
  - `ALL` 関数など

`CALCULATE` 関数は `filter` に指定したフィルタコンテキストを適用して `expression` を評価する。
そのため `CALCULATE` 関数をネストして使用する場合は外側の `filter` から評価される。

### CALCULATE 例1

2000 年の総人口の合計を評価する。

```text
2000年 = CALCULATE(SUM('総人口'[総人口]), YEAR('時点'[時点]) = 2000)
```

地域ごとに 2000 年の総人口を表示する。

![CALCULATE01](../_static/image/dax/filter-calculate-example-01.png)

### CALCULATE 例2

メジャーを使用して 2000 年の総人口の合計を評価する。

```text
IS_2K = MIN('時点'[時点].[年]) == 2000
```

メジャーを使用するため `FILTER` 関数を明示する。

```text
2000年 = CALCULATE(SUM('総人口'[総人口]), FILTER('総人口', [IS_2K]))
```

地域ごとに 2000 年の総人口を表示する。

![CALCULATE02](../_static/image/dax/filter-calculate-example-02.png)

### CALCULATE 例3

時間移動したテーブルを使用して評価する。

```text
5年前 = CALCULATE(SUM('総人口'[総人口]), DATEADD('総人口'[時点], -5, YEAR))
```

各行に 5 年前の総人口を表示する。

![CALCULATE03](../_static/image/dax/filter-calculate-example-03.png)

## EARLIER

ネストしたループの外側のコンテキストの値を参照する。

ただし、外側のコンテキストの値を変数に代入できるため `EARLIER` 関数を使用せずに同じ処理ができる。

## KEEPFILTERS

`CALCULATE` 関数や `CALCULATETABLE` 関数で既存のフィルタに条件を追加する。
`KEEPFILTERS` 関数を使用しない場合は上書きになる。

### KEEPFILTERS 例1

既存のフィルタに条件を追加する。

```text
総人口東京都 = CALCULATE(SUM('総人口'[総人口]), KEEPFILTERS('地域'[地域] = "東京都"))
```

東京都の場合のみ表示する。

![KEEPFILTERS01](../_static/image/dax/filter-keepfilters-example-01.png)

## FILTER

指定した条件を適用してテーブルを返却する。

### FILTER 例1

東京都を条件に総人口の計算テーブルを作成する。

```text
総人口東京都 = FILTER('総人口', RELATED('地域'[地域]) == "東京都")
```

東京都の値を表示する。

![FILTER01](../_static/image/dax/filter-filter-example-01.png)

## LOOKUPVALUE

リレーションシップがないテーブルの値を参照する。

## SELECTEDVALUE

1 つの値が選択されているときのみ値を返却する。それ以外は `alternateResult` を返却する。

下記の式と同等となる。

```text
IF(HASONEVALUE(<columnName>), VALUES(<columnName>), <alternateResult>)
```

## 参考

- [フィルター関数](https://learn.microsoft.com/ja-jp/dax/filter-functions-dax)
- [Calculate filters are easier to use](https://powerbi.microsoft.com/en-us/blog/power-bi-march-2021-feature-summary/?cdn=disable)
