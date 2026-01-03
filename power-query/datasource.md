# データソース

## ファイルを結合する

データソースにフォルダを指定してフォルダにあるファイルをすべて読み込む。

![Power Query エディタ](../_static/image/power-query/datasource-folder-01.png)

「Binary」をクリックするとファイルを展開するステップが追加される。
「適用したステップ」を削除することで元のテーブルに戻る。

![Binary](../_static/image/power-query/datasource-folder-01-binary.png)

「適用」すると表示されている結果がテーブルになる。

![適用](../_static/image/power-query/datasource-folder-01-apply.png)

ファイルの内容を結合するには「Content」列を選択して「ファイルの結合」をクリックする。

![ファイルの結合01](../_static/image/power-query/datasource-file-merge-01.png)

同じ列名が結合される。

![ファイルの結合02](../_static/image/power-query/datasource-file-merge-02.png)

「サンプル ファイルの変換」を更新することで各ファイルのテーブルを変換して結合できる。

![ファイルの結合03](../_static/image/power-query/datasource-file-merge-03.png)

結合するテーブルの列名が異なる場合は「ファイルの結合」で「データ型抽出」を行わない。

![ファイルの結合04](../_static/image/power-query/datasource-file-merge-04.png)

列名が ColumnN で結合されるため結合後にヘッダを設定する。
ただし、この手順は列の順序が同じ場合のみ使用できる。

![ファイルの結合05](../_static/image/power-query/datasource-file-merge-05.png)

列の順序が異なる場合は変換テーブルを用意して「サンプル ファイルの変換」で、
[Table.TransformColumnNames](https://learn.microsoft.com/ja-jp/powerquery-m/table-transformcolumnnames) や
[Table.RenameColumns](https://learn.microsoft.com/ja-jp/powerquery-m/table-renamecolumns)
を使用して列名を変換後にファイルを結合する。

変換テーブルを用意する。

![ファイルの結合06](../_static/image/power-query/datasource-file-merge-06.png)

「リスト」列を選択して「リストに変換」をクリックする。

![ファイルの結合07](../_static/image/power-query/datasource-file-merge-07.png)

「サンプル ファイルの変換」にステップを追加して列名を一括で変更する。

![ファイルの結合08](../_static/image/power-query/datasource-file-merge-08.png)
