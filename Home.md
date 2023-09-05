# Welcome to the trade-manager wiki!（がばがば）

## APIs
* https://qiita.com/denzow/items/8032e2d2e0535cac8b5a

## 設計

### DB設計
* products
  * id int(pk)
  * card_id int(fk: api)
  * count int
  * trader_id int(fk: traders)
  * price int

* traders
  * id int(pk)
  * name string

* wishlists
  * id int(pk)
  * card_id int(fk: api)
  * count int
  * trader_id int(fk: traders)
  * priority int(1~5)

* profit
  * id int(pk)
  * card_id int(fk: api)
  * count int
  * trader_id int(fk: traders)


### 画面設計
* 所持一覧画面 get /products/
  * (簡易検索・追加フォーム)
  * (数量・価格変更モーダル)
    * 売上処理 post /products/buy
* 所持編集画面 get /products/:id/edit, post /products/:id/update, delete /products/:id
* 売上一覧 get /profits/
* 検索画面 get /cards/
  * 登録フォーム post /products/create, post /wishlists/create
* ウィッシュリスト get /wishlists/
  * (数量変更簡易フォーム)
  * (簡易検索・追加フォーム)
* ウィッシュリスト編集画面 get /wishlists/:id/edit, post /wishlists/:id/update, delete /wishlists/:id
* 所持者登録画面 get /traders, post /traders/create
