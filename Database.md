# データベース

## 目次
* [コラム](#column)
* [データベース編集方針](#policy)
	* [誤り例](#error-case)

## <a name="column"></a>コラム
| コラム定義名  | 実際の値 | データの型             | 意味                             | 備考                                                                   |
| :------------ | -------: | :--------------------- | :------------------------------- | :--------------------------------------------------------------------- |
| TYPE          |        0 | `list-string`          | 種別                             | 存在する装備種別の中から選択                                           |
| NAME          |        1 | `string`               | 装備名                           |                                                                        |
| RARITY        |        2 | `list-string`          | 品質                             | 存在する品質名から選択                                                 |
| GRADE         |        3 | `non-negative_integer` | グレード                         |                                                                        |
| PHYSICAL      |        4 | `non-negative_integer` | 物理攻撃力・防御力               | 武器なら攻撃力、防具・装飾品なら防御力を表す                           |
| MAGICAL       |        5 | `non-negative_integer` | 魔法攻撃力・防御力               | 武器なら攻撃力、防具・装飾品なら防御力を表す                           |
| RANGE         |        6 | `non-negative_integer` | 射程距離                         | 弓・銃なら射程距離、矢・銃弾なら射程効率を表す                         |
| QUALITY       |        7 | `non-negative_integer` | 特殊性能（GP/溜め性能/装填性能） | 盾はGP、弓は溜め性能、矢は溜め効率、銃は装填性能、銃弾は装填効率を表す |
| CHARGE_WEIGHT |        8 | `non-negative_integer` | 装填数                           | 銃専用                                                                 |
| DURABILITY    |        9 | `non-negative_integer` | 最大耐久度                       |                                                                        |
| WEIGHT        |       10 | `non-negative_real`    | 重量                             | 小数第 2 位まで記載                                                    |
| HARDNESS      |       11 | `non-negative_integer` | 硬度                             |                                                                        |
| SLASH         |       12 | `non-negative_integer` | 物理属性：斬                     | 斬/打/突 を合計して 100 になるはず                                     |
| STRIKE        |       13 | `non-negative_integer` | 物理属性：打                     | 斬/打/突 を合計して 100 になるはず                                     |
| PIERCE        |       14 | `non-negative_integer` | 物理属性：突                     | 斬/打/突 を合計して 100 になるはず                                     |
| CLASS         |       15 | `non-negative_integer` | 装備可能職業                     | マスク計算された値。最低 1 となる                                      |
| HP            |       16 | `integer`              | HP 補正                          |                                                                        |
| MP            |       17 | `integer`              | MP 補正                          |                                                                        |
| STR           |       18 | `integer`              | STR 補正                         |                                                                        |
| VIT           |       19 | `integer`              | VIT 補正                         |                                                                        |
| DEX           |       20 | `integer`              | DEX 補正                         |                                                                        |
| AGI           |       21 | `integer`              | AGI 補正                         |                                                                        |
| INT           |       22 | `integer`              | INT 補正                         |                                                                        |
| PIE           |       23 | `integer`              | PIE 補正                         |                                                                        |
| LUK           |       24 | `integer`              | LUK 補正                         |                                                                        |
| POISON        |       25 | `non-negative_integer` | 毒耐性補正                       |                                                                        |
| PARALYZE      |       26 | `non-negative_integer` | 麻痺耐性補正                     |                                                                        |
| PETRIFY       |       27 | `non-negative_integer` | 石化耐性補正                     |                                                                        |
| FAINT         |       28 | `non-negative_integer` | 気絶耐性補正                     |                                                                        |
| BLIND         |       29 | `non-negative_integer` | 暗闇耐性補正                     |                                                                        |
| SLEEP         |       30 | `non-negative_integer` | 睡眠耐性補正                     |                                                                        |
| SILENCE       |       31 | `non-negative_integer` | 沈黙耐性補正                     |                                                                        |
| CHARM         |       32 | `non-negative_integer` | 魅了耐性補正                     |                                                                        |
| CONFUSION     |       33 | `non-negative_integer` | 混乱耐性補正                     |                                                                        |
| FEAR          |       34 | `non-negative_integer` | 恐怖耐性補正                     |                                                                        |
| FIRE_RESIST   |       35 | `integer`              | 防御魔法属性：火                 |                                                                        |
| WATER_RESIST  |       36 | `integer`              | 防御魔法属性：水                 |                                                                        |
| WIND_RESIST   |       37 | `integer`              | 防御魔法属性：風                 |                                                                        |
| EARTH_RESIST  |       38 | `integer`              | 防御魔法属性：地                 |                                                                        |
| LIGHT_RESIST  |       39 | `integer`              | 防御魔法属性：光                 |                                                                        |
| DARK_RESIST   |       40 | `integer`              | 防御魔法属性：闇                 |                                                                        |
| FIRE_ATTACK   |       41 | `integer`              | 攻撃魔法属性：火                 |                                                                        |
| WATER_ATTACK  |       42 | `integer`              | 攻撃魔法属性：水                 |                                                                        |
| WIND_ATTACK   |       43 | `integer`              | 攻撃魔法属性：風                 |                                                                        |
| EARTH_ATTACK  |       44 | `integer`              | 攻撃魔法属性：地                 |                                                                        |
| LIGHT_ATTACK  |       45 | `integer`              | 攻撃魔法属性：光                 |                                                                        |
| DARK_ATTACK   |       46 | `integer`              | 攻撃魔法属性：闇                 |                                                                        |
| SELL          |       47 | `boolean`              | 売却可能                         | 値が `false` の時、カードに表示                                        |
| TRADE         |       48 | `boolean`              | トレード可能                     | 値が `false` の時、カードに表示                                        |
| STOLEN        |       49 | `boolean`              | 略奪可能                         | 値が `false` の時、カードに表示                                        |
| BLESSED       |       50 | `boolean`              | 祝福されている                   | 値が `true` の時、カードに表示                                         |
| CURSED        |       51 | `boolean`              | 呪われている                     | 値が `true` の時、カードに表示                                         |
| USED          |       52 | `boolean`              | 使用後トレード不可               | 値が `true` の時、カードに表示                                         |
| LEVEL_FLOOR   |       53 | `non-negative_integer` | 装備可能レベル下限               |                                                                        |
| LEVEL_CEIL    |       54 | `integer`              | 装備可能レベル上限               | `-1` なら装備可能レベル上限なし                                        |
| RESTRICTION   |       55 | `string`               | その他装備条件                   |                                                                        |
| WHEN_EQUIPPED |       56 | `string`               | 装備時付与効果                   |                                                                        |
| WEPN          |       57 | `boolean`              | 装備時付与効果の積極・消極       |                                                                        |
| STATUS_CHANGE |       58 | `string`               | 状態異常付与                     |                                                                        |
| PERCENT       |       59 | `non-negative_integer` | 状態異常付与確率                 |                                                                        |
| SCPN          |       60 | `boolean`              | 状態異常付与の積極・消極         |                                                                        |
| COMMENTS      |       61 | `html_string`          | 装備コメント                     | 装備データに書かれているコメント。                                     |
| SOURCES       |       62 | `html_string`          | 入手先                           | 装備の入手先                                                           |
| NOTES         |       63 | `html_string`          | ノート                           | この装備について言及したい事。装備時に付与される効果の具体的な内容など |
| CHECKUP       |       64 | `string`               | 第三者によるデータチェック       | みくではない第三者にデータのチェックをしてもらいたい                   |
| EVIDENCE      |       65 | `boolean`              | 装備画像の有無                   | 装備データの画像の存在有無                                             |

※ 百分率は 100 倍して整数で表す（例：2% -> 2, 120% -> 120）<br>
※ `html_string` の項目では `<br>` タグを挿入することで改行を行う


## <a name="policy"></a>データベース編集方針
装備データを正義とする。たとえ、誤りであろうと推測できても公式に修正されるまではその通り掲載する。

### <a name="error-case"></a>誤り例
case 1: 物理属性がすべて 0（3周年記念ウサギリュック/旅人の外套）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/PhysicalAttributesAllZero.png)

case 2: 物理属性の合計が 100 を越えている（無用の杖）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/PhysicalAttributesOverOneHundred.png)

case 3: 誤字（欲巣の杖と暁のメイス）<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/StaffOfYokusu.png)<br>
![](https://github.com/miramiku/Cypress/wiki/img/evidences/MaceOfDawn.png)
