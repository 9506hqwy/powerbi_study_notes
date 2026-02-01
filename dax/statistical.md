# 統計関数

## RANKX

順序付けする。

### RANKX 例1

総人口テーブルのすべての行に対して順序付けする。

```text
順序 = RANKX('総人口', [総人口], [総人口], DESC, Skip)
```

すべての行に順序列を表示する。

![RANKX01](../_static/image/dax/statistical-rankx-example-01.png)

### RANKX 例2

地域ごとに順序付けする。

```text
順序 = 
VAR currentArea = [地域コード]
VAR areaTable = FILTER('総人口', [地域コード] = currentArea)
RETURN RANKX(areaTable, [総人口], [総人口], DESC, Skip)
```

すべての行に地域ごとの順序列を表示する。

![RANKX02](../_static/image/dax/statistical-rankx-example-02.png)

## 参考

- [統計関数](https://learn.microsoft.com/ja-jp/dax/statistical-functions-dax)
