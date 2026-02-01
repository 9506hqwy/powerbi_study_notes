# 集計関数

## AVERAGEX

平均値を評価する。

### AVERAGEX 例1

年代ごとに平均値を評価する。

```text
平均 = CALCULATE(AVERAGEX('総人口', [総人口]), ALLEXCEPT('時点','時点'[年代]))
```

時点テーブルの時点列のフィルタコンテキストを削除して平均値を評価する。

![AVERAGEX01](../_static/image/dax/aggregation-averagex-example-01.png)

## 参考

- [集計関数](https://learn.microsoft.com/ja-jp/dax/aggregation-functions-dax)
