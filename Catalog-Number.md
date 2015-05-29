# 整理番号

## 決定式
````
( type × 100,000 ) + ( grade * 1000 ) + ( rarity * 100 ) + order

装備分類（2桁） ＋ グレード（2桁） ＋ 品質（1桁） + オーダー（2桁）
````

装備分類と品質の数値は[オーダー](https://github.com/miramiku/Cypress/wiki/Orders)のページに記載されています。
* [装備分類](https://github.com/miramiku/Cypress/wiki/Orders#type)
* [品質](https://github.com/miramiku/Cypress/wiki/Orders#rarity)

## オーダー
オーダーを除く 3 つの整理番号決定要素で重複してしまうので手動で重複しないように数値を与えて整理番号の重複を回避しています。

おちついたらオーダーの決定規則を考えたいと思っています。
