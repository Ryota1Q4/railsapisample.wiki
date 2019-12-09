#### 目的
1. Railsでサンプルアプリを作成し、自動で作られるもの、コーディングして作るものを理解する
2. ルーティングとコントローラー、アクションの対応が、Railsアプリ内でどのような動きになっているか理解する

#### 環境
[こちらを参照](https://github.com/Ryota1Q4/railsapisample/wiki/Win-10-WSL-(Ubuntu)%E4%B8%8A%E3%81%A7Rails%E3%81%AE%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89(Docker%E3%81%AA%E3%81%97))

#### 目的1のための手順と理解したこと
##### 手順
1. rails new rails_bookmark --skip-action-mailer --skip-active-storage --skip-action-cable -d mysql
2. cd rails_bookmark/
3. rails generate scaffold Bookmark url:string title:string
4. rails db:create
5. rails db:migrate
6. rails routes
   (各ルーティングが分かる)
7. rails server

##### 理解したこと
1. rails newでスケルトンを作成した後、開発するアプリ（モデル、ビュー、コントローラ）は下記のフォルダに入る
    * /app

#### 目的2で理解したこと
1. ルーティング情報は、config/routes.rbに記載されている。また、rails routesでも分かる。
2. ルーティングに対するコントローラー
```
> rails routes
       Prefix Verb   URI Pattern                   Controller#Action
    bookmarks GET    /bookmarks(.:format)          bookmarks#index
```
上記の場合、GETで/bookmarksにアクセスした場合、bookmarksコントローラーのindexメソッドにマップされていることを示す。

bookmarksコントローラーは、/app/controllersフォルダのbookmarks_controller.rbに対応する。

bookmarks_controller.rbのindexメソッド
```
  # GET /bookmarks
  # GET /bookmarks.json
  def index
    @bookmarks = Bookmark.all
  end
```
3. コントローラーに対するビュー

/app/controllers/bookmarksに対するビューは、/app/views/bookmarksフォルダに存在する。そのフォルダに、コントローラーのメソッド（アクション）に対応するhtmlファイルが存在する。

4. 全体の流れ

![RailsのMVC](images/rails_route.jpg)


