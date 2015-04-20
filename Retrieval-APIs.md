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
### <a name="FORGING_DATA"></a>`CYPRESS.CONSTS.FORGING_DATA`]
* 鍛錬値データ
* ref: https://github.com/miramiku/Cypress/wiki/Forging-Data

### <a name="QUALITY"></a>`CYPRESS.CONSTS.FORGING_DATA.QUALITY`]
	QUALITY: [ 1.00, 1.05, 1.15, 1.27, 1.39, 1.54, 1.69, 1.84, 1.99, 2.14, 2.29 ],

### <a name="GP"></a>`CYPRESS.CONSTS.FORGING_DATA.GP`]
	GP: { "小型盾":  5, "中型盾": 10, "大型盾": 15 },

### <a name="WEIGHT"></a>`CYPRESS.CONSTS.FORGING_DATA.WEIGHT`]
	WEIGHT: [
		//              0   +1   +2   +3   +4   +5   +6   +7   +8   +9  +10
		/* < 0.2 */ [ 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 ],
		/* < 0.4 */ [ 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.1, 0.1, 0.1, 0.1 ],
		/* < 1.0 */ [ 0.0, 0.0, 0.0, 0.0, 0.1, 0.1, 0.1, 0.1, 0.2, 0.2, 0.2 ],
		/* < 2.0 */ [ 0.0, 0.0, 0.0, 0.1, 0.1, 0.1, 0.2, 0.2, 0.2, 0.2, 0.2 ],
		/* < 4.0 */ [ 0.0, 0.0, 0.1, 0.1, 0.1, 0.2, 0.2, 0.3, 0.3, 0.3, 0.4 ],
		/* 4.0 < */ [ 0.0, 0.1, 0.1, 0.2, 0.2, 0.3, 0.3, 0.4, 0.4, 0.5, 0.5 ]
	],
### <a name="RANGE"></a>`CYPRESS.CONSTS.FORGING_DATA.RANGE`]
	//       0  +1  +2  +3  +4  +5  +6   +7   +8   +9  +10
	RANGE: [ 0, 10, 20, 30, 40, 60, 80, 100, 120, 120, 120 ],

### <a name="SPECIAL_QUALITY"></a>`CYPRESS.CONSTS.FORGING_DATA.SPECIAL_QUALITY`]
	SPECIAL_QUALITY: {
		//      0 +1 +2 +3 +4 +5  +6  +7  +8  +9 +10
		"弓": [ 0, 0, 0, 1, 2, 3,  4,  5,  7,  7,  7 ],
		"銃": [ 0, 1, 2, 4, 6, 9, 12, 16, 21, 21, 21 ]
	}


### <a name="STANDARD_LEVEL_FLOOR"></a>`CYPRESS.CONSTS.STANDARD_LEVEL_FLOOR`
標準装備下限レベル（定数）

### <a name="ORDERS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS`
// 表示順序定義
### <a name="CLASSES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.CLASSES`
[ "FIG", "THI", "MAG", "PRI", "SAM", "NIN", "BIS", "LOR", "CLO" ],
### <a name="PHYSICAL_ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.PHYSICAL_ATTRIBUTES`
[ "SLASH", "STRIKE", "PIERCE" ],
### <a name="SPECIAL_EFFECTS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.SPECIAL_EFFECTS`
[ "hp", "mp", "str", "vit", "dex", "agi", "int", "pie", "luk" ],
### <a name="RESISTANCE"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.RESISTANCE`
[ "poison", "paralyze", "petrify", "faint", "blind", "sleep", "silence", "charm", "confusion", "fear" ],
### <a name="ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.ATTRIBUTES`
[ "fire", "water", "wind", "earth", "light", "dark" ],
### <a name="FLAGS"></a>`CYPRESS.EQUIPMENT_STYLE.ORDERS.FLAGS`
[ "SELL", "TRADE", "STOLEN", "BLESSED", "CURSED", "USED" ]

### <a name="REGEXP"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP`
// 条件分岐用正規表現
### <a name="RANGED_WEAPONS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.RANGED_WEAPONS`
/^弓$|^銃$/,
### <a name="SHOTS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHOTS`
/^矢$|^銃弾$/,
### <a name="ACCESSORIES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.ACCESSORIES`
/^指輪$|^耳飾り$|^首飾り$|^ベルト$/,
### <a name="SHIELDS"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.SHIELDS`
/^[大中小]型盾$/,
### <a name="WITHOUT_PHYSICAL_ATTRIBUTES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITHOUT_PHYSICAL_ATTRIBUTES`
/^弓$|^銃$|^指輪$|^耳飾り$|^首飾り$|^ベルト$/, // RANGED_WEAPONS + ACCESSORIES
### <a name="WITH_SPECIAL_PROPERTIES"></a>`CYPRESS.EQUIPMENT_STYLE.REGEXP.WITH_SPECIAL_PROPERTIES`
/^弓$|^銃$|^矢$|^銃弾$|^[大中小]型盾$/        // RANGED_WEAPONS + SHOTS + SHIELDS

## <a name="Fields"></a>Fields
### <a name="STATUS"></a>`CYPRESS.STATUS`
### <a name="rarity"></a>`CYPRESS.STATUS.rarity`
### <a name="class"></a>`CYPRESS.STATUS.class`
### <a name="type"></a>`CYPRESS.STATUS.type`
### <a name="flag"></a>`CYPRESS.STATUS.flag`

## <a name="Classes"></a>Classes ([*Object*])
### <a name="BuilderUtils"></a>`CYPRESS.BuilderUtils`
/** データ構築に共通する処理をまとめたクラス */
### <a name="isWeapon"></a>`CYPRESS.BuilderUtils.isWeapon( type )`
### <a name="Forging"></a>`CYPRESS.Forging`
### <a name="getForgedEquipment"></a>`CYPRESS.Forging.getForgedEquipment( catalog, forgeValue )`
/**
 * 鍛錬をシミュレートして鍛錬後の装備データを返却する
 * @param  Number 装備の整理番号
 * @param  Number 鍛錬値
 * @return Object 鍛錬後装備データオブジェクト
 */
### <a name="rewriteEquipmentCard"></a>`CYPRESS.Forging.rewriteEquipmentCard( $card, forgedEquipment )`
/**
 * 鍛錬後のデータに基づいてカードを書き換える
 * @param $card jQuery 書きかえるカード
 * @param forgedEquipment Object 鍛錬後装備データオブジェクト
 */
### <a name="Manager"></a>`CYPRESS.Manager`
/** Cypress 操作ファサード（クラス） */
### <a name="display"></a>`CYPRESS.Manager.display()`
/** 検索結果から装備一覧を描写する */
### <a name="forging"></a>`CYPRESS.Manager.forging( $pushButton, forging )`
/**
 * カードを鍛錬シミュレートしたデータに書き換える。
 * 鍛錬ボタンの利用可否の操作も行う
 * @param $pushButton jQuery 押されたボタンの jQuery オブジェクト
 * @param forging number 鍛錬の上限値 (-1 or (+)1)
 */
 ### <a name="getEquipmentName"></a>`CYPRESS.Manager.getEquipmentName()`
/**
 * 装備名をランダムに1つ返す。
 * 検索ワードのプレースホルダに入れるため
 * @return string 装備名
 */
 ### <a name="search"></a>`CYPRESS.Manager.search()`
/**
 * UIから検索する（描写はしない）。
 * 1: UIから検索条件を生成する
 * 2: 生成した検索条件から一致する装備を検索する
 * 3: ヒットしたレコード数をUIに描写する
 */
 ### <a name="setStatus"></a>`CYPRESS.Manager.setStatus( category, key, value )`
/**
 * UIから操作した内容を状態保持用変数にセットする。
 * 各UIのイベント操作で利用
 * @param category string  分類
 * @param key      string  項目
 * @param value    boolean セットする値
 */

## <a name="Functions"></a>Functions
### <a name="getEquipmentCard"></a>`CYPRESS.getEquipmentCard( catalog )`
/**
 * EquipmentCardの内容 (HTML) を取得するする。
 * @param caralog Number 装備の整理番号
 * @return HTML 装備データカード
 */

### <a name="getEquipmentString"></a>`CYPRESS.getEquipmentString( equipment )`
/**
 * 装備データの文字列表現を返す（コピーテキスト用）
 * @param record （鍛錬済）装備のレコード
 * @return string 装備データの文字列表現
 */

### <a name="displayEquipmentCard"></a>`CYPRESS.displayEquipmentCard( catalogs )`
/**
 * カタログ番号からカードを表示する。
 * @param array catalogs カタログ番号
 */

### <a name="makeRequest"></a>`CYPRESS.makeRequest()`
/**
 * UIから検索条件の生成。
 * @return function 検索条件
 */
