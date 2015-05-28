# Cypress.Retrieval APIs

Cypress でメイン機能となる装備の抽出・検索するページの定数とメソッドを定義している。

## API List
* [Consts](#Consts)
	* [`CYPRESS.CONSTS.FORGING_DATA`](#FORGING_DATA)
	* [`CYPRESS.CONSTS.FORGING_DATA.QUALITY`](#QUALITY)
	* [`CYPRESS.CONSTS.FORGING_DATA.GP`](#GP)
	* [`CYPRESS.CONSTS.FORGING_DATA.WEIGHT`](#WEIGHT)
	* [`CYPRESS.CONSTS.FORGING_DATA.RANGE`](#RANGE)
	* [`CYPRESS.CONSTS.FORGING_DATA.SPECIAL_QUALITY`](#SPECIAL_QUALITY)
	* [`CYPRESS.CONSTS.STANDARD_LEVEL_FLOOR`](#STANDARD_LEVEL_FLOOR)
	* [`CYPRESS.EQUIPMENT_STYLE.ORDERS`](#ORDERS)
	* [`CYPRESS.EQUIPMENT_STYLE.ORDERS.CLASSES`](#CLASSES)
	* [`CYPRESS.EQUIPMENT_STYLE.ORDERS.PHYSICAL_ATTRIBUTES`](#PHYSICAL_ATTRIBUTES)
	* [`CYPRESS.EQUIPMENT_STYLE.ORDERS.SPECIAL_EFFECTS`](#SPECIAL_EFFECTS)
	* [`CYPRESS.EQUIPMENT_STYLE.ORDERS.RESISTANCE`](#RESISTANCE)
	* [`CYPRESS.EQUIPMENT_STYLE.ORDERS.ATTRIBUTES`](#ATTRIBUTES)
	* [`CYPRESS.EQUIPMENT_STYLE.ORDERS.FLAGS`](#FLAGS)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP`](#REGEXP)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.DISABLE_FORGE`](#DISABLE_FORGE)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.RANGED_WEAPONS`](#RANGED_WEAPONS)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHOTS`](#SHOTS)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.ACCESSORIES`](#ACCESSORIES)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHIELDS`](#SHIELDS)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITHOUT_PHYSICAL_ATTRIBUTES`](#WITHOUT_PHYSICAL_ATTRIBUTES)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITH_SPECIAL_PROPERTIES`](#WITH_SPECIAL_PROPERTIES)
* [Fields](#Fields)
	* [`CYPRESS.SORT_CONFIG`](#SORT_CONFIG)
	* [`CYPRESS.STATUS`](#STATUS)
	* [`CYPRESS.STATUS.rarity`](#rarity)
	* [`CYPRESS.STATUS.class`](#class)
	* [`CYPRESS.STATUS.type`](#type)
	* [`CYPRESS.STATUS.flag`](#flag)
* [Classes](#Classes)
	* [`CYPRESS.BuilderUtils`](#BuilderUtils)
	* [`CYPRESS.BuilderUtils.isWeapon( type )`](#isWeapon)
	* [`CYPRESS.Forging`](#Forging)
	* [`CYPRESS.Forging.getForgedEquipment( catalog, forgeValue )`](#getForgedEquipment)
	* [`CYPRESS.Forging.rewriteEquipmentCard( $card, forgedEquipment )`](#rewriteEquipmentCard)
	* [`CYPRESS.Manager`](#Manager)
	* [`CYPRESS.Manager.display()`](#display)
	* [`CYPRESS.Manager.forging( $pushButton, forging )`](#Mforging)
	* [`CYPRESS.Manager.getEquipmentName()`](#getEquipmentName)
	* [`CYPRESS.Manager.search()`](#search)
	* [`CYPRESS.Manager.setStatus( category, key, value )`](#setStatus)
* [Functions](#Functions)
	* [`CYPRESS.getEquipmentCard( catalog )`](#getEquipmentCard)
	* [`CYPRESS.getEquipmentString( equipment )`](#getEquipmentString)
	* [`CYPRESS.displayEquipmentCard( catalogs )`](#displayEquipmentCard)
	* [`CYPRESS.makeRequest()`](#makeRequest)
	* [`CYPRESS.makeCompareFunction()`](#makeCompareFunction)

## <a name="Consts"></a>Consts
### <a name="FORGING_DATA"></a>`CYPRESS.CONSTS.FORGING_DATA`
鍛錬システムに関するデータを定義。鍛錬に関するデータは [鍛錬シミュレーション 根拠データ](https://github.com/miramiku/Cypress/wiki/Forging-Data) に記載。このページに記載されている内容と同等のデータを扱いやすい形で定義している。

see also:

* [`CYPRESS.Forging`](#Forging)

### <a name="QUALITY"></a>`CYPRESS.CONSTS.FORGING_DATA.QUALITY`
[*`Array`*] 物理/魔法・攻撃力/防御力に関する係数を記載。`0`（未強化）起点で配列の添え字と鍛錬値に対応。 e.g. 鍛錬値 `+5` の係数は `FORGING_DATA.QUALITY[ 5 ]` に定義されている。

### <a name="GP"></a>`CYPRESS.CONSTS.FORGING_DATA.GP`
[*`Object`*] GP の盾種別による公差を定義。参照名は種別名で定義。

### <a name="WEIGHT"></a>`CYPRESS.CONSTS.FORGING_DATA.WEIGHT`
[*`Array`*] 重量の鍛錬値による減少量を定義。減少量は正整数により定義されているので、ベース重量から減算して鍛錬済の値を求める。また、装備のベース重量によりクラス分けされている。各クラス内の配列の添え字は鍛錬値と対応。 e.g. ベースとなる重量が `1.5` の装備が鍛錬値 `+5` の重量減少量は `WEIGHT[ 2 ][ 5 ]` に定義されている。
````
< 0.2  : WEIGHT[ 0 ]
< 0.4  : WEIGHT[ 1 ]
< 1.0  : WEIGHT[ 2 ]
< 2.0  : WEIGHT[ 3 ]
< 4.0  : WEIGHT[ 4 ]
4.0 <= : WEIGHT[ 5 ]
````

### <a name="RANGE"></a>`CYPRESS.CONSTS.FORGING_DATA.RANGE`
[*`Array`*] 弓・銃の鍛錬値による射程距離の増加量を記載。配列の添え字と鍛錬値は対応している。

### <a name="SPECIAL_QUALITY"></a>`CYPRESS.CONSTS.FORGING_DATA.SPECIAL_QUALITY`
[*`Object`*] 弓の溜め性能の増加量、銃の装填性能の増加量を定義。オブジェクトのキーは装備種別名であり値は配列であり増加量が定義されている。配列の添え字と鍛錬値は対応している。

### <a name="STANDARD_LEVEL_FLOOR"></a>`CYPRESS.CONSTS.STANDARD_LEVEL_FLOOR`
[*`Array`*] 標準の装備可能レベルの下限を定義している（装備可能レベルが標準より低いものまたは高いもを判別するため）。配列の添え字は `グレード` と対応。

### <a name="ORDERS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS`
項目の表示順序を定義している。それぞれの順序と順序付けした根拠は [オーダー](https://github.com/miramiku/Cypress/wiki/Orders) を参照。

### <a name="CLASSES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.CLASSES`
[*`Array`*] 職業の順序を定義

see also:

* [オーダー#職業のオーダーとマスク](https://github.com/miramiku/Cypress/wiki/Orders#classes-and-masks)

### <a name="PHYSICAL_ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.PHYSICAL_ATTRIBUTES`
[*`Array`*] 物理属性の順序を定義

see also:

* [オーダー#物理属性](https://github.com/miramiku/Cypress/wiki/Orders#physical-attributes)

### <a name="SPECIAL_EFFECTS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.SPECIAL_EFFECTS`
[*`Array`*] ステータスの順序を定義

see also:

* [オーダー#ステータス](https://github.com/miramiku/Cypress/wiki/Orders#status)

### <a name="RESISTANCE"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.RESISTANCE`
[*`Array`*] 状態異常耐性の順序を定義

see also:

* [オーダー#状態異常耐性](https://github.com/miramiku/Cypress/wiki/Orders#bad-status)

### <a name="ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.ATTRIBUTES`
[*`Array`*] 魔法属性の順序を定義

see also:

* [オーダー#魔法属性](https://github.com/miramiku/Cypress/wiki/Orders#magic-attributes)

### <a name="FLAGS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.FLAGS`
[*`Array`*] フラグの順序を定義

see also:

* [オーダー#フラグ](https://github.com/miramiku/Cypress/wiki/Orders#flag)

### <a name="REGEXP"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP`
装備種別による条件分岐の判定で用いる正規表現を定義。未知の装備種別で判別しても誤判定されないように完全一致するように定義。

### <a name="DISABLE_FORGE"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.DISABLE_FORGE`
[*`RegExp`*] 鍛錬できない **グレード** の正規表現

### <a name="RANGED_WEAPONS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.RANGED_WEAPONS`
[*`RegExp`*] 遠隔武器の正規表現

### <a name="SHOTS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHOTS`
[*`RegExp`*] 遠隔武器の消耗品の正規表現

### <a name="ACCESSORIES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.ACCESSORIES`
[*`RegExp`*] 装飾品の正規表現

### <a name="SHIELDS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHIELDS`
[*`RegExp`*] 盾の正規表現

### <a name="WITHOUT_PHYSICAL_ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITHOUT_PHYSICAL_ATTRIBUTES`
[*`RegExp`*] 物理属性を持たない装備の正規表現

### <a name="WITH_SPECIAL_PROPERTIES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITH_SPECIAL_PROPERTIES`
[*`RegExp`*] 装備種別固有の属性を持つ正規表現

## <a name="Fields"></a>Fields

### <a name="SORT_CONFIG"></a>`CYPRESS.SORT_CONFIG`
Cypress の UI から選択したソート要求をここに記録する。キーは以下の3つである。

* `category` 以下の3種類
	* `CATALOG`: 整理番号順。（実質、装備種別準）
	* `LAXICOGRAPHIC`: 文字列項目（辞書式配列を行う）
	* `NUMERIC`: 順序・数値項目（順序項目は装備種別と品質のみ。ただし装備種別は `CATALOG` と同じなので実装は品質のみ）
* `key` ソートするキー。コラム定義名を利用
* `order` ソートの順序。 `ASC` と `DESC` の2種

see also:

* [データベース](https://github.com/miramiku/Cypress/wiki/Database) - コラム定義名の記載元


CYPRESS.SORT_CONFIG = {
	category: "CATALOG",
	key: "CATALOG",
	order: "ASC"
};

### <a name="STATUS"></a>`CYPRESS.STATUS`
Cypres の UI におけるチェックボックスの on/off またはラジオボックスの値を保持。値参照時に毎回 UI から取得しなくてもいいように、UI 操作時にここに記録する。

このフィールドは [`CYPRESS.makeRequest()`](#makeRequest) で値を読み取り利用している。また、値の設定は [CYPRESS.Manager.setStatus()](#setStatus) で行われている。2つの関数をまたぐことと `CYPRESS.makeRequest()` のプライベートフィールドにする必然性はないので、グローバルフィールドに位置している。

### <a name="rarity"></a>`CYPRESS.STATUS.rarity`
[*`Object`*] 品質の on/off 情報を保持

### <a name="class"></a>`CYPRESS.STATUS.class`
[*`Object`*] 職業の on/off 情報を保持

### <a name="type"></a>`CYPRESS.STATUS.type`
[*`Object`*] 装備種別の on/off 情報を保持

### <a name="flag"></a>`CYPRESS.STATUS.flag`
[*`Object`*] フラグのチェック情報を保持

## <a name="Classes"></a>Classes ([*`Object`*])
### <a name="BuilderUtils"></a>`CYPRESS.BuilderUtils`
Cypress における装備データ構築に関して共通する処理をまとめたクラス

### <a name="isWeapon"></a>`CYPRESS.BuilderUtils.isWeapon( type )`
@param [*`String`*] `type` 装備種別<br>
@return [*`Boolean`*] 装備種別が武器なら `true` を返す

装備種別が武器なら物理・魔法性能 (`COLUMN.PHYSICAL, COLUMN.MAGICAL`) が「攻撃力」の扱いになる。また、種別が防具または装飾品なら「防御力」の扱いになるため、その条件分岐の判断に用いる。

### <a name="Forging"></a>`CYPRESS.Forging`
鍛錬シミュレーションに関するクラス。純粋にデータだけを扱う `Forging.getForgedEquipment()` (Model) と HTML の操作を行う `Forging.rewriteEquipmentCard()` (View) がある。 UI のコントロールは [`Manager.forging()`](#Mforging) にされている。このクラスでは、装備レコードに対して鍛錬可否の検査を行っていない。そのため、通常では鍛錬できない装備であっても適切な引数を与えるとその装備の鍛錬シミュレートは可能である。

### <a name="getForgedEquipment"></a>`CYPRESS.Forging.getForgedEquipment( catalog, forgeValue )`
@param [*`Number`*] `catalog` 鍛錬する装備の整理番号<br>
@param [*`Number`*] `forgeValue` 鍛錬値<br>
@return [*`Object`*] 鍛錬シミュレートした装備データオブジェクト

鍛錬をシミュレートして鍛錬後の装備データを返却する。返却される装備データオブジェクトの構造は以下の通り。
````javascript
{
	changeColumns:   Array, // 鍛錬により変化したコラム（文字列）
	equipmentrecord: Array  // 鍛錬をシミュレートしたデータに書き換えた装備レコード
}
````

### <a name="rewriteEquipmentCard"></a>`CYPRESS.Forging.rewriteEquipmentCard( $card, forgedEquipment )`
@param [*`jQuery`*] `$card` 装備データを書き換えるカード<br>
@param [*`Object`*] `forgedEquipment` 鍛錬シミュレートした装備データオブジェクト<br>
@return [*`undefined`*]

`forgedEquipment` にもとづいて装備カードを書き換える

### <a name="Manager"></a>`CYPRESS.Manager`
Cypress の UI 操作を主に行うクラス。 Cypress (Retrieval) における UI 操作のイベントはすべてこのクラスが呼び出される。

### <a name="display"></a>`CYPRESS.Manager.display()`
@return [*`undefined`*]

内部に保持している検索結果から装備カードを描写する。検索ボタンを押した時のイベント。

### <a name="Mforging"></a>`CYPRESS.Manager.forging( $pushButton, forging )`
@param [*`jQuery`*] `$pushButton` 押されたボタンの `jQuery` オブジェクト<br>
@param [*`Number`*] `forging` 鍛錬の上昇値 (-1 or +1)<br>
@return [*`undefined`*]

処理内容としてはカードを鍛錬シミュレートしたデータに書き換えるとともに、鍛錬ボタンの操作可否の設定を行う。鍛錬ボタンを押されたときのイベント。

see also:

* [`CYPRESS.Forging`](#Forging)

### <a name="getEquipmentName"></a>`CYPRESS.Manager.getEquipmentName()`
@return [*`String`*] 装備名

全装備の中からランダムに1つ装備名を取得する。検索ワードのプレースホルダに入れるため。

### <a name="search"></a>`CYPRESS.Manager.search()`
@return [*`undefined`*]

UI から装備を抽出・検索を行う（カードの描写は行われない）。処理内容は以下の通り。

1. UI から検索条件を生成する
1. 生成した検索条件から一致する装備を抽出・検索する
1. ヒットしたレコード数を UI に描写する


### <a name="setStatus"></a>`CYPRESS.Manager.setStatus( category, key, value )`
@param [*`String`*] `category` 分類<br>
@param [*`String`*] `key` 項目<br>
@param [*`*`*] `value` セットする値<br>
@return [*`undefined`*]

UI のチェックボックス・ラジオボックスを操作した内容を `CYPRESS.STATUS` に値を設定する。 `value` はチェックボックスの場合 [*`Boolean`*] となり、ラジオボタンの場合は [*`String`*] となる。ラジオボタンの場合 `value` に入る文字列と意味は以下の通り。
````javascript
"all",      // すべて
"only",     // 該当するもののみ
"eliminate" // 該当するものを除外
````

see also:

* [`CYPRESS.STATUS`](#STATUS)

## <a name="Functions"></a>Functions
### <a name="getEquipmentCard"></a>`CYPRESS.getEquipmentCard( catalog )`
@param [*`Number`*] `caralog` 装備の整理番号<br>
@return [*`HTML`*] 装備データカード

装備データカードを取得する（画面に表示されるもの）。

see also:

* [`CYPRESS.displayEquipmentCard()`](#displayEquipmentCard) - `CYPRESS.getEquipmentCard()` は `CYPRESS.displayEquipmentCard()` に呼び出されて利用


### <a name="getEquipmentString"></a>`CYPRESS.getEquipmentString( equipment )`
@param [*`Array`*] `record` 文字列表現を取得したい装備レコード<br>
@return [*`String`*] 装備データの文字列表現

装備データの文字列表現を返す。クリップボードにコピーされるテキストに利用。


### <a name="displayEquipmentCard"></a>`CYPRESS.displayEquipmentCard( catalogs )`
@param [*`Array`*] `catalogs` カタログ番号の配列<br>
@return [*`undefined`*]

カタログ番号の配列から装備カードを生成して表示する。

see also:

* [`CYPRESS.getEquipmentCard()`](#getEquipmentCard) - 内部で `CYPRESS.getEquipmentCard()` を利用


### <a name="makeRequest"></a>`CYPRESS.makeRequest()`
@return [*`Function`*] 検索条件

UI から検索条件の生成する。

see also:

* [`CYPRESS.search()`](https://github.com/miramiku/Cypress/wiki/Core-APIs#search) - `CYPRESS.makeRequest()` は `CYPRESS.search()` の引数となる関数を生成する

### <a name="makeCompareFunction"></a>`CYPRESS.makeCompareFunction()`
@return [*`Function`*] `Array.sort()` 用の比較関数

装備カードの表示順序を決定する比較関数を生成する。

see also:

* [`CYPRESS.SORT_CONFIG`](#SORT_CONFIG) - 関数生成に際し引数のような振る舞いを行うフィールド
