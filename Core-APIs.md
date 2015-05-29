# Cypress.Core APIs

Cypress で中核となる定数とメソッドを定義している。

## API List
* [Consts](#Consts)
	* [`CYPRESS.CONSTS`](#CONSTS)
	* [`CYPRESS.CONSTS.CAPS.GRADE`](#GRADE)
	* [`CYPRESS.CONSTS.CAPS.LEVEL`](#LEVEL)
	* [`CYPRESS.CONSTS.CLASSMASKS`](#CLASSMASKS)
	* [`CYPRESS.CONSTS.ALL_RECORDS`](#ALL_RECORDS)
	* [`CYPRESS.COLUMN`](#COLUMN)
	* [`CYPRESS.EQUIPMENT`](#EQUIPMENT)
* [Functions](#Functions)
	* [`CYPRESS.search`](#search)

## <a name="Consts"></a>Consts
### <a name="CONSTS"></a>`CYPRESS.CONSTS`
Cypress で共通して用いる定数格納オブジェクト

他のファイルでも `CYPRESS.CONSTS` オブジェクトに追加して特定目的に利用する定数を追加しているので、ここに定義されているのがすべてではない。また、定数であってもこの `CONSTS` オブジェクトに含めず独立して存在しているのが望ましいものは含めていない。

see also: [`CYPRESS.COLUMN`](#COLUMN), [`CYPRESS.EQUIPMENT`](#EQUIPMENT)

### <a name="GRADE"></a>`CYPRESS.CONSTS.CAPS.GRADE`
[*`Number`*] 現在実装されている装備の最高グレード数値

### <a name="LEVEL"></a>`CYPRESS.CONSTS.CAPS.LEVEL`
[*`Number`*] 現在のレベルキャップ

### <a name="CLASSMASKS"></a>`CYPRESS.CONSTS.CLASSMASKS`
[*`Object`*] 各職業のマスク値

装備データベースに記載されいてる装備可能職業 (`COLUMN.CLASS`) の値とビット AND をとり値が 0 を超えるならば職が装備可能であると判定する。各マスクの参照名と具体的な値は [オーダー#職業のオーダーとマスク](https://github.com/miramiku/Cypress/wiki/Orders#classes-and-masks) 参照。

````javascript
var CLASSMASKS = CYPRESS.CONSTS.CLASSMASKS,
	requireMask = 5, // FIG と MAG のみ装備可。他職 装備不可。
	outtext = "";

/* if による使用例 */
if ( requireMask & CLASSMASKS.FIG ) {
    outtext = "FIG 装備可能";
} else {
    outtext = "FIG 装備不可";
}
// outtext: FIG 装備可能

/* 三項演算子による使用例 */
outtext = requireMask & CLASSMASKS.THI ? "THI 装備可能" : "THI 装備不可";
// outtext: THI 装備不可
````

### <a name="ALL_RECORDS"></a>`CYPRESS.CONSTS.ALL_RECORDS`
[*`Number`*] 装備データの全レコード数

装備データベースを取得時にカウントされ格納される。

see also: [`CYPRESS.EQUIPMENT`](#EQUIPMENT)

### <a name="COLUMN"></a>`CYPRESS.COLUMN`
[*`Object`*] 装備レコード (*`Array`*) の添え字とコラム名の対応

コラムの参照名や具体的な値は [データベース#コラム](https://github.com/miramiku/Cypress/wiki/Database#Column) を参照。

### <a name="EQUIPMENT"></a>`CYPRESS.EQUIPMENT`
[*`Object`*] Cypress での装備データベース

初期化時に**同期で** JSON 形式の装備データベースを取得して格納する。
格納時に品質 (`COLUMN.RARITY`) と分類 (`COLUMN.TYPE`) は ID 値から文字列に変換する。
また、同時に装備データの件数もカウントして `CYPRESS.CONSTS.ALL_RECORDS` にカウントした値を格納する。

see also: [`CYPRESS.CONSTS.ALL_RECORDS`](#ALL_RECORDS)

## <a name="Functions"></a>Functions
### <a name="search"></a>`CYPRESS.search( request )`
@param [*`Function`*] `request` 検索条件<br>
@return [*`Array`*] 装備データオブジェクトの配列

装備レコードを与えられ目的の条件に合致すれば `true` を返却する関数を引数に受け取り、合致した装備のデータオブジェクトの配列を返却する。

#### `装備データオブジェクト`

````javascript
{
	catalog,   // Number 整理番号
	forge,     // Number 鍛錬値
	equipment  // Array  装備レコードのクローン
}
````