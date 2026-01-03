# データの変換

テーブルを変換する。

「変換」メニューは下記がある。

![変換メニュー](../_static/image/power-query/power-query-editor-transform-menu.png)

「列の追加」メニューは下記がある。

![列の追加メニュー](../_static/image/power-query/power-query-editor-add-column-menu.png)

## 列の分割

1つの値を列・行方向に分割する。

分割する列を選択して「列の分割」をクリックする。

![列の分割01](../_static/image/power-query/transform-column-split-01.png)

### 列に分割

分割設定をする。

![列の分割02](../_static/image/power-query/transform-column-split-02.png)

列に分割される。

![列の分割03](../_static/image/power-query/transform-column-split-03.png)

### 行に分割

「分割する方向」で「行」を選択して分割設定をする。

![列の分割04](../_static/image/power-query/transform-column-split-04.png)

行に分割される。

![列の分割05](../_static/image/power-query/transform-column-split-05.png)

## 列の追加

### 条件列

別の列をもとに列を追加する。

![条件列01](../_static/image/power-query/transform-column-add-condition-01.png)

式の結果から列が追加される。

![条件列02](../_static/image/power-query/transform-column-add-condition-02.png)

### インデックス列

現在の状態で連番の列を追加する。

![インデックス列01](../_static/image/power-query/transform-column-add-index-01.png)

### 列の結合

クエリを結合して列を追加する。

「クエリの追加」をクリックして結合の設定をする。
結合のキーとなる列を選択して「結合の種類」を選択する。

![列のマージ01](../_static/image/power-query/transform-query-merge-01.png)

2 つめのクエリが列として結合される。
値がないセルは null となる。

![列のマージ02](../_static/image/power-query/transform-query-merge-02.png)

#### 左外部

SQL の LEFT OUTER JOIN を行う。

![列のマージ 左外部01](../_static/image/power-query/transform-query-merge-left-outer-join-01.png)

1 つめのクエリに含まれる行が一致する。

![列のマージ 左外部02](../_static/image/power-query/transform-query-merge-left-outer-join-02.png)

#### 右外部

SQL の RIGHT OUTER JOIN を行う。

![列のマージ 右外部01](../_static/image/power-query/transform-query-merge-right-outer-join-01.png)

2 つめのクエリに含まれる行が一致する。

![列のマージ 右外部02](../_static/image/power-query/transform-query-merge-right-outer-join-02.png)

#### 完全外部

SQL の FULL OUTER JOIN を行う。

![列のマージ 完全外部01](../_static/image/power-query/transform-query-merge-full-outer-join-01.png)

1 つめのクエリまたは 2 つめのクエリに含まれる行が一致する。

#### 内部

SQL の INNER JOIN を行う。
1 つめのクエリと 2 つめのクエリに含まれる行が一致する。

#### 左反

![列のマージ 左反01](../_static/image/power-query/transform-query-merge-left-anti-join-01.png)

1 つめのクエリに含まれて、2 つめのクエリに含まれない行が一致する。

#### 右反

![列のマージ 右反01](../_static/image/power-query/transform-query-merge-right-anti-join-01.png)

2 つめのクエリに含まれて、1 つめのクエリに含まれない行が一致する。

#### クロス結合

```{warning}
「結合の種類」で選択できない。
```

SQL の CROSS JOIN を行う。
1 つめのクエリと 2 つめのクエリの組み合わせる。

「カスタム列」としてクエリを追加してテーブルを展開する。

## 行の並び替え

列の末尾のアイコンをクリックして順序を設定する。
複数の列を基準にする設定できる。

![行の並び替え](../_static/image/power-query/transform-ordering-01.png)

## グループ化

グループする列を選択して「グループ化」をクリックする。

![グループ化01](../_static/image/power-query/transform-grouping-01.png)

グループ化する列と追加する列を設定する。

![グループ化02](../_static/image/power-query/transform-grouping-02.png)

指定したテーブルが表示される (※1)。

![グループ化03](../_static/image/power-query/transform-grouping-03.png)

### グループに順序列を追加する

行の順序を設定する。
PowerBI Desktop は [ランク列](https://learn.microsoft.com/ja-jp/power-query/rank-column) が使えない。

順序付けしたい列で並び替えて「インデックス列」を追加する。

![全ランキング01](../_static/image/power-query/transform-grouping-all-ranking-01.png)

ただし、インデックスのため同じ順位でも連番が割り振られる。
並び替えに使用した列でグループ化し順序列を追加する。

#### `DENSE`

※1 の状態で並び替えし、並び替えに使用した列でグループ化する。

![全ランキング DENSE 01](../_static/image/power-query/transform-grouping-all-ranking-dense-01.png)

「インデックス列」を追加する。

![全ランキング DENSE 02](../_static/image/power-query/transform-grouping-all-ranking-dense-02.png)

不要な列の削除とテーブルを展開する。

![全ランキング DENSE 03](../_static/image/power-query/transform-grouping-all-ranking-dense-03.png)

#### `SKIP`

※1 の状態で並び替えし、「インデックス列」を追加したあと並び替えに使用した列でグループ化する。

![全ランキング SKIP 01](../_static/image/power-query/transform-grouping-all-ranking-skip-01.png)

不要な列の削除とテーブルを展開する。

![全ランキング SKIP 02](../_static/image/power-query/transform-grouping-all-ranking-skip-02.png)

### グループごとの順位列を追加する

グループ化時に「すべての行」を設定する。

![グループランキング01](../_static/image/power-query/transform-grouping-group-ranking-01.png)

「Table」の中にグループ化した行が含まれる。

![グループランキング02](../_static/image/power-query/transform-grouping-group-ranking-02.png)

順序付けしたい列で並び替えて「インデックス列」を追加する。

![グループランキング03](../_static/image/power-query/transform-grouping-group-ranking-03.png)

不要な列を削除する。

![グループランキング04](../_static/image/power-query/transform-grouping-group-ranking-04.png)

列名の末尾にあるアイコンをクリックして列を展開する。

![グループランキング05](../_static/image/power-query/transform-grouping-group-ranking-05.png)

展開したすべての行に「インデックス」列が追加された状態になる。

![グループランキング06](../_static/image/power-query/transform-grouping-group-ranking-06.png)

### グループ内の順位列を追加する

順序付けしたい列で並び替えてたあとグループ化時に「すべての行」を設定する。

![グループ内ランキング01](../_static/image/power-query/transform-grouping-ingroup-ranking-01.png)

インデックス列を追加する「新しいクエリ」を追加する。
クエリをカスタム列に指定することでカスタム関数を使用せずに列を追加できる。

![グループ内ランキング02](../_static/image/power-query/transform-grouping-ingroup-ranking-02.png)

「カスタム関数の呼び出し」を追加する。

![グループ内ランキング03](../_static/image/power-query/transform-grouping-ingroup-ranking-03.png)

各テーブルに「インデックス」列が追加された状態になる。

![グループ内ランキング04](../_static/image/power-query/transform-grouping-ingroup-ranking-04.png)

不要な列の削除とテーブルを展開してグループ化ごとの「インデックス」列が追加された状態になる。

![グループ内ランキング05](../_static/image/power-query/transform-grouping-ingroup-ranking-05.png)

## 行と列の入れ替え

### 入れ替え

行と列を入れ替える。元のテーブルが下記とする。

![行と列の入れ替え01](../_static/image/power-query/transform-transpose-01.png)

「入れ替え」を実行すると下記になる。

![行と列の入れ替え02](../_static/image/power-query/transform-transpose-02.png)

### ピボット

値を列に変換して集計する。

変換する列を選択して「列のピボット」をクリックする。元のテーブルが下記とする。

![ピボット01](../_static/image/power-query/transform-pivot-01.png)

値にする列を設定する。

![ピボット02](../_static/image/power-query/transform-pivot-02.png)

値が列に変換される。
値がないセルは null となる。

![ピボット03](../_static/image/power-query/transform-pivot-03.png)

### ピボット解除

列を値に変換してピボットを解除する。

値に変換する列を選択して「列のピボット解除」をクリックする。

「属性」と「値」の列に変換される。

![ピボット04](../_static/image/power-query/transform-pivot-04.png)
