# リレーションシップ

## 非アクティブなリレーションシップ

テーブル間に複数のリレーションシップを作成した場合は
1 つのリレーションシップがアクティブにでき、それ以外のリレーションシップは非アクティブとなる。

非アクティブなリレーションシップを使用して DAX で評価するには `USERELATIONSHIP` 関数を使用する。

## リレーションシップがないテーブルの参照

`LOOKUPVALUE` 関数を使用してリレーションシップがないテーブルの値を参照する。

`TREATAS` 関数を使用してリレーションシップがないテーブル間に関連があるように扱う。

## 日付テーブル

日付カラムを他のテーブルとリレーションシップ(多側)を作成すると自動の日付テーブルは作成されない。

## 参考

- [USERELATIONSHIP](https://learn.microsoft.com/ja-jp/dax/userelationship-function-dax)
- [LOOKUPVALUE](https://learn.microsoft.com/ja-jp/dax/lookupvalue-function-dax)
- [TREATAS](https://learn.microsoft.com/ja-jp/dax/treatas-function-dax)
- [Power BI Desktop での日付テーブルの設計ガイダンス](https://learn.microsoft.com/ja-jp/power-bi/guidance/model-date-tables)
