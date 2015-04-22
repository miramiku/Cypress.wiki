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
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.RANGED_WEAPONS`](#RANGED_WEAPONS)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHOTS`](#SHOTS)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.ACCESSORIES`](#ACCESSORIES)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHIELDS`](#SHIELDS)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITHOUT_PHYSICAL_ATTRIBUTES`](#WITHOUT_PHYSICAL_ATTRIBUTES)
	* [`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITH_SPECIAL_PROPERTIES`](#WITH_SPECIAL_PROPERTIES)
* [Fields](#Fields)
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
	* [`CYPRESS.Manager.forging( $pushButton, forging )`](#forging)
	* [`CYPRESS.Manager.getEquipmentName()`](#getEquipmentName)
	* [`CYPRESS.Manager.search()`](#search)
	* [`CYPRESS.Manager.setStatus( category, key, value )`](#setStatus)
* [Functions](#Functions)
	* [`CYPRESS.getEquipmentCard( catalog )`](#getEquipmentCard)
	* [`CYPRESS.getEquipmentString( equipment )`](#getEquipmentString)
	* [`CYPRESS.displayEquipmentCard( catalogs )`](#displayEquipmentCard)
	* [`CYPRESS.makeRequest()`](#makeRequest)

## <a name="Consts"></a>Consts
### <a name="FORGING_DATA"></a>`CYPRESS.CONSTS.FORGING_DATA`
鍛錬システムに関するデータを定義。鍛錬に関するデータは [鍛錬シミュレーション 根拠データ](https://github.com/miramiku/Cypress/wiki/Forging-Data) に記載。このページに記載されている内容と同等のデータを扱いやすい形で定義している。

see also: [`CYPRESS.Forging`](#Forging)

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
[*`Array`*] 標準の装備可能レベルの下限を定義している（装備可能レベルが標準より低いものまたは高いもを判別するため）。配列の添え字は `グレード - 1` と対応。

### <a name="ORDERS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS`
項目の表示順序を定義している。それぞれの順序と順序付けした根拠は [オーダー](https://github.com/miramiku/Cypress/wiki/Orders) を参照。

### <a name="CLASSES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.CLASSES`
[*`Array`*] 職業の順序を定義。

see also: [オーダー#職業のオーダーとマスク](https://github.com/miramiku/Cypress/wiki/Orders#classes-and-masks)

### <a name="PHYSICAL_ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.PHYSICAL_ATTRIBUTES`
[*`Array`*] 物理属性の順序を定義。

see also: [オーダー#物理属性](https://github.com/miramiku/Cypress/wiki/Orders#physical-attributes)

### <a name="SPECIAL_EFFECTS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.SPECIAL_EFFECTS`
[*`Array`*] ステータスの順序を定義。

see also: [オーダー#ステータス](https://github.com/miramiku/Cypress/wiki/Orders#status)

### <a name="RESISTANCE"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.RESISTANCE`
[*`Array`*] 状態異常耐性の順序を定義。

see also: [オーダー#状態異常耐性](https://github.com/miramiku/Cypress/wiki/Orders#bad-status)

### <a name="ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.ATTRIBUTES`
[*`Array`*] 魔法属性の順序を定義。

see also: [オーダー#魔法属性](https://github.com/miramiku/Cypress/wiki/Orders#magic-attributes)

### <a name="FLAGS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.FLAGS`
[*`Array`*] フラグの順序を定義。

see also: [オーダー#フラグ](https://github.com/miramiku/Cypress/wiki/Orders#flag)

### <a name="REGEXP"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP`
装備種別による条件分岐の判定で用いる正規表現を定義。未知の装備種別で判別しても誤判定されないように完全一致するように定義。

### <a name="RANGED_WEAPONS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.RANGED_WEAPONS`
[*`RegExp`*] 遠隔武器の正規表現。

### <a name="SHOTS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHOTS`
[*`RegExp`*] 遠隔武器の消耗品の正規表現。

### <a name="ACCESSORIES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.ACCESSORIES`
[*`RegExp`*] 装飾品の正規表現。

### <a name="SHIELDS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHIELDS`
[*`RegExp`*] 盾の正規表現。

### <a name="WITHOUT_PHYSICAL_ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITHOUT_PHYSICAL_ATTRIBUTES`
[*`RegExp`*] 物理属性を持たない装備の正規表現。

### <a name="WITH_SPECIAL_PROPERTIES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITH_SPECIAL_PROPERTIES`
[*`RegExp`*] 装備種別固有の属性を持つ正規表現。

## <a name="Fields"></a>Fields
### <a name="STATUS"></a>`CYPRESS.STATUS`
Cypres の UI におけるチェックボックスの on/off またはラジオボックスの値を保持。値参照時に毎回 UI から取得しなくてもいいように、UI 操作時にここに記録する。

### <a name="rarity"></a>`CYPRESS.STATUS.rarity`
[*`Object`*] 品質の on/off 情報を保持。

### <a name="class"></a>`CYPRESS.STATUS.class`
[*`Object`*] 職業の on/off 情報を保持。

### <a name="type"></a>`CYPRESS.STATUS.type`
[*`Object`*] 装備種別の on/off 情報を保持。

### <a name="flag"></a>`CYPRESS.STATUS.flag`
[*`Object`*] フラグのチェック情報を保持。

## <a name="Classes"></a>Classes ([*Object*])
### <a name="BuilderUtils"></a>`CYPRESS.BuilderUtils`
 データ構築に共通する処理をまとめたクラス
### <a name="isWeapon"></a>`CYPRESS.BuilderUtils.isWeapon( type )`
### <a name="Forging"></a>`CYPRESS.Forging`
### <a name="getForgedEquipment"></a>`CYPRESS.Forging.getForgedEquipment( catalog, forgeValue )`

 * 鍛錬をシミュレートして鍛錬後の装備データを返却する
 * @param  Number 装備の整理番号
 * @param  Number 鍛錬値
 * @return Object 鍛錬後装備データオブジェクト

### <a name="rewriteEquipmentCard"></a>`CYPRESS.Forging.rewriteEquipmentCard( $card, forgedEquipment )`

 * 鍛錬後のデータに基づいてカードを書き換える
 * @param $card jQuery 書きかえるカード
 * @param forgedEquipment Object 鍛錬後装備データオブジェクト

### <a name="Manager"></a>`CYPRESS.Manager`
 Cypress 操作ファサード（クラス）
### <a name="display"></a>`CYPRESS.Manager.display()`
 検索結果から装備一覧を描写する
### <a name="forging"></a>`CYPRESS.Manager.forging( $pushButton, forging )`

 * カードを鍛錬シミュレートしたデータに書き換える。
 * 鍛錬ボタンの利用可否の操作も行う
 * @param $pushButton jQuery 押されたボタンの jQuery オブジェクト
 * @param forging number 鍛錬の上限値 (-1 or (+)1)

 ### <a name="getEquipmentName"></a>`CYPRESS.Manager.getEquipmentName()`

 * 装備名をランダムに1つ返す。
 * 検索ワードのプレースホルダに入れるため
 * @return string 装備名

 ### <a name="search"></a>`CYPRESS.Manager.search()`

 * UIから検索する（描写はしない）。
 * 1: UIから検索条件を生成する
 * 2: 生成した検索条件から一致する装備を検索する
 * 3: ヒットしたレコード数をUIに描写する

 ### <a name="setStatus"></a>`CYPRESS.Manager.setStatus( category, key, value )`

 * UIから操作した内容を状態保持用変数にセットする。
 * 各UIのイベント操作で利用
 * @param category string  分類
 * @param key      string  項目
 * @param value    boolean セットする値


## <a name="Functions"></a>Functions
### <a name="getEquipmentCard"></a>`CYPRESS.getEquipmentCard( catalog )`

 * EquipmentCardの内容 (HTML) を取得するする。
 * @param caralog Number 装備の整理番号
 * @return HTML 装備データカード


### <a name="getEquipmentString"></a>`CYPRESS.getEquipmentString( equipment )`

 * 装備データの文字列表現を返す（コピーテキスト用）
 * @param record （鍛錬済）装備のレコード
 * @return string 装備データの文字列表現


### <a name="displayEquipmentCard"></a>`CYPRESS.displayEquipmentCard( catalogs )`

 * カタログ番号からカードを表示する。
 * @param array catalogs カタログ番号


### <a name="makeRequest"></a>`CYPRESS.makeRequest()`

 * UIから検索条件の生成。
 * @return function 検索条件

