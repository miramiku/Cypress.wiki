# 高度な検索
パネル（ページ右側）では指定できない細かな条件での検索

Google Chrome では JavaScript コンソール `Ctrl + Shift + J`（Internet Explorer では開発者ツール、Mozilla Firefox では Firebug プラグインなど）を使って Cypress の公開 API を直接操作すると極めて細かな検索が可能になります
以下の API を利用します。

## 利用する関数
* `CYPRESS.search( request )` ：装備データベースのレコードを受け取りそのレコードが条件に一致するか否かをブール値で返却する関数を引数に装備の整理番号の配列を生成します
* `CYPRESS.displayEquipmentCard( catalogs )` ：（データベースに内部的に利用している）整理番号の配列を引数に装備を表示します
* `CYPRESS.COLUMN` ：装備データベースのレコードとコラム名の対応オブジェクト

以下に検索例を示します（コンソールにコピー＆ペーストすると実際に実行できます）

サンプル1： HP のステータス補正が 300 以上の装備
```` JavaScript
CYPRESS.displayEquipmentCard( CYPRESS.search( function ( r ) { return 300 <= r[ CYPRESS.COLUMN.HP ] ? true : false; } ) );
````


サンプル2： 装備時の付与効果に "キラー" が含まれる装備
```` JavaScript
CYPRESS.displayEquipmentCard( CYPRESS.search( function ( r ) { return r[ CYPRESS.COLUMN.WHEN_EQUIPPED ].match( "キラー" ) ? true : false; } ) );
````
