# オーダー

## 目次
* [職業のオーダーとマスク](#classes-and-masks)
* [品質](#rarity)
* [装備種別](#type)
* [アライメント](#alignment)
* [ソウルマテリアル](#soul-material)
* [攻防](#offence-defense)
* [物理属性](#physical-attributes)
* [ステータス](#status)
* [魔法属性](#magic-attributes)
* [状態異常耐性](#bad-status)
* [フラグ](#flag)

## <a name="classes-and-masks"></a>職業のオーダーとマスク
| 職業名       | 記号 | マスク値 |
| :----------- | :--: | -------: |
| ファイター   | FIG  |        1 |
| シーフ       | THI  |        2 |
| メイジ       | MAG  |        4 |
| プリースト   | PRI  |        8 |
| サムライ     | SAM  |       16 |
| ニンジャ     | NIN  |       32 |
| ビショップ   | BIS  |       64 |
| ロード       | LOR  |      128 |
| クラウン     | CLO  |      256 |
| アルケミスト | ALC  |      512 |

Figure 1 （無いよりましな兜）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/outMAG.png)

Figure 2 （ルーキーズバックラー）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/inMAG.png)

Figure 1 で MAG を除く 8 職の順序が確定。
````
FIG -> THI -> PRI -> SAM -> NIN -> BIS -> LOR -> CLO
````

Figure 2 により MAG は THI と PRI の間に入るとわかる。よって以下の通りの順序になる。
````
FIG -> THI -> MAG -> PRI -> SAM -> NIN -> BIS -> LOR -> CLO
````

## <a name="rarity"></a>品質
| 品質     | id 値 |
| :------- | ----: |
| Poor     |     1 |
| Normal   |     2 |
| Good     |     3 |
| Master   |     4 |
| Legend   |     5 |
| Artifact |     6 |

レアリティ―の低い順から順序・ id 番号付け。公知の事実でありエビデンスなし。

## <a name="type"></a>装備種別
````
武器 -> 防具 -> 装飾品
````

| 装備種別 | 種別 id | 備考             |
| :------- | ------: | :--------------- |
|          |       0 |                  |
| 暗器     |       1 | 武器             |
| 短剣     |       2 |                  |
| 片手剣   |       3 |                  |
| 両手剣   |       4 |                  |
| 刀       |       5 |                  |
| 片手斧   |       6 |                  |
| 両手斧   |       7 |                  |
| 槍       |       8 |                  |
| 片手鈍器 |       9 |                  |
| 両手鈍器 |      10 |                  |
| 両手杖   |      11 |                  |
| 弓       |      12 |                  |
| 矢       |      13 |                  |
| 銃       |      14 |                  |
| 銃弾     |      15 |                  |
| 双刃     |      16 |                  |
|          |      17 | _&lt;予約域&gt;_ |
|          |      18 | _&lt;予約域&gt;_ |
|          |      19 | _&lt;予約域&gt;_ |
|          |      20 | _&lt;予約域&gt;_ |
| 兜       |      21 | 頭装備           |
| 帽子     |      22 |                  |
| 頭巾     |      23 |                  |
|          |      24 | _&lt;予約域&gt;_ |
|          |      25 | _&lt;予約域&gt;_ |
| 鎧       |      26 | 上半身           |
| 上衣     |      27 |                  |
| 外衣     |      28 |                  |
|          |      29 | _&lt;予約域&gt;_ |
|          |      30 | _&lt;予約域&gt;_ |
| 手甲     |      31 | 腕装備           |
| 手袋     |      32 |                  |
| 腕輪     |      33 |                  |
|          |      34 | _&lt;予約域&gt;_ |
|          |      35 | _&lt;予約域&gt;_ |
| 脚鎧     |      36 | 下半身           |
| 衣服     |      37 |                  |
| 下衣     |      38 |                  |
|          |      39 | _&lt;予約域&gt;_ |
|          |      40 | _&lt;予約域&gt;_ |
| 鉄靴     |      41 | 足装備           |
| 革靴     |      42 |                  |
| 靴       |      43 |                  |
|          |      44 | _&lt;予約域&gt;_ |
|          |      45 | _&lt;予約域&gt;_ |
| 小型盾   |      46 | 盾               |
| 中型盾   |      47 |                  |
| 大型盾   |      48 |                  |
|          |      49 | _&lt;予約域&gt;_ |
|          |      50 | _&lt;予約域&gt;_ |
| 外套     |      51 | 外套             |
|          |      52 | _&lt;予約域&gt;_ |
|          |      53 | _&lt;予約域&gt;_ |
|          |      54 | _&lt;予約域&gt;_ |
|          |      55 | _&lt;予約域&gt;_ |
| 指輪     |      56 | 指輪             |
| 耳飾り   |      57 | 耳飾り           |
| 首飾り   |      58 | 首飾り           |
| ベルト   |      59 | ベルト           |
|          |      60 | _&lt;予約域&gt;_ |

装備種別の順序はオークションの「検索条件」を元にしている。

Figure 3 （大分類）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/TypeMjorOrder.png)

※ 名称変更：アクセサリ -> 装飾品<br>
「装飾鍛錬石」があるように「アクセサリ」より「装飾品」とする方が統一感があるなど。

Figure 4 （武器）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/WeaponsOrder.png)

※ 順序変更：矢・銃弾<br>
矢と銃弾はそれぞれ弓と銃に密接に関連する装備種別であるためそれぞれ隣接させた。

Figure 5 （防具）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/GuardsOrder.png)

順序に変更はないが各装備部位について装備データについて記載されいてる内容に細分化。各部位内での順序は各職業（基本職）向けで職業オーダーによる（同グレード内で防御力の高い順）。ただし、盾に関しては小型盾から順にする。また、「マント」に関しては装備データにある記載に合わせて「外套」に変更。

Figure 6 （装飾品）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/AccessoriesOrder.png)


## <a name="alignment"></a>アライメント
````
Lawful -> Chaos -> Neutral
````
順序の根拠不明。中立を中央に持ってくるか？

## <a name="soul-material"></a>ソウルマテリアル
````
（生命） -> 輪廻 -> 秩序 -> 混沌
````

ステータスウィンドウのソウルマテリアル掲載順。

Figure 7 （ソウルマテリアル）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/SoulMaterialOrder.png)


## <a name="offence-defense"></a>攻防
````
攻撃 -> 防御
````
日本語の"攻防"の順。


## <a name="physical-attributes"></a>物理属性
````
斬 -> 打 -> 突
````

装備データの物理属性掲載順。

Figure 8 （物理属性）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/PhysicalAttributes.png)

## <a name="status"></a>ステータス
````
HP -> MP -> (GP) -> (OD) -> STR -> VIT -> DEX -> AGI -> INT -> PIE -> LUK
````

ステータスウィンドウのステータス特性掲載順。

Figure 9 （ステータス特性）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/StatusProperties.png)

## <a name="magic-attributes"></a>魔法属性
````
火 -> 水 -> 風 -> 地 -> 光 -> 闇
````

ステータスウィンドウのステータス特性掲載順。<br>
注：装備データには防御魔法属性が上に書かれているが Cypress では `攻 -> 防` の順で掲載する。

Figure 10 （魔法属性）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/MagicAttributes.png)

## <a name="bad-status"></a>状態異常耐性
````
身体系状態異常 -> 精神系状態異常
身体系状態異常：毒 -> 麻痺 -> 石化 -> 気絶 -> 暗闇
精神系状態異常：睡眠 -> 沈黙 -> 魅了 -> 混乱 -> 恐怖
````

Figure 11 （状態異常耐性）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/Resists.png)

## <a name="flag"></a>フラグ
````
Unables -> Blesses
Unables: 売却不可 -> トレード不可 -> 略奪されない
Blesses: 祝福されている -> 呪われている -> 使用後トレード不可
````

Cypress では「売却不可」、「トレード不可」、「略奪されない」は装備のメタ情報として扱う。また「祝福されている」、「呪われている」、「使用後トレード不可」は装備付随情報として扱う。装備データ上は「トレード不可」と「使用後トレード不可」は排他的であり記載されている場合は、同じ位置にどちらかが記載されている。装備データでは「祝福されている」、「呪われている」は先頭に書かれているが Cypress では「使用後トレード不可」と合わせて後ろに持ってきている（根拠なし）。

Figure 12 （不可フラグ）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/DisableFlags.png)

Figure 13 （祝福 -> 使用後トレード不可）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/blessedNew.png)

Figure 14 （呪い -> 使用後トレード不可）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/cursedNew.png)

Figure 13 および Figure 14 より 使用後トレード不可が最も後ろにくる。「祝福されている」と「呪われている」はおそらく排他的であるため同時につく装備は確認されていない。順序として「祝福されている」と最初においた。
