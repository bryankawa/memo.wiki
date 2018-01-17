＊"else"のループを追記する＊

```
raise "test"  #通っているか確認する（わざとエラーを出す）
```
```
raise 確認したい変数.inspect
```

sublimeにコードを記述する前にターミナルで実験すること。成功したらsublimeに記述。  
bin/rails c  
Date.today　#本日の日付　　
Date.today - 1 ＃本日の一日前  
Date.today - 7 ＃本日の七日前 

 
```
bp_weekly_nums = BlogPost.where(created_at: weekago..to).count　　    
 
bp_weekly_nums #変数名 
 
BlogPost #モデル名
  
where #データベースから条件を指定し、条件に当てはまるレコードをすべて取得する 
 
(created_at: weekago..to) #(カラム名：　変数)　 "weekago..to"は事前にweekago = Date.today - 7,  

date = DateTime.now.utc, to = date と定義している。
  
.count ＃カウントするコマンド    
```

インデントを入れるときの注意事項・・・内包、分岐とループ！！

一つのページに対して一つのアクション！！！  
  
redirect_toとrenderの違い  
http://blog.nest-online.jp/9028  
  
blank? nil? empty?  
http://blog.nest-online.jp/9040

**新しいプロジェクトを立ち上げる時。**  
    
$rails new プロジェクト名  
この後にbundle installを入力するように求められるが、bundle install はグローバル環境に影響を及ぼすから使ってはいけない。  
使うのはこれ
```
$bundle install --path vendor/bundle -j 4
```
vendor/bundle -j 4 は入力しなくてもいいが、入力した方が処理が早い。  
  
**ローカルサーバーを指定する** 
```
bin/rails s -p 3001
```
最後に入力した数字（今回は"3001")で番号を指定する。  
こうすれば別プロジェクトと同時にそれぞれのサーバーを立ち上げることができる。  
**bundle installしたら必ずローカルサーバーを再起動すること！**

**Gem追加**  
***$gem installをしてはいけない！！***  
GemファイルにGemを追加したらbundle installをしよう。  

ここでbundle installをしたらだめなのでは！？と思うかもしれないけど、一番最初にbundle install --pathをやっていればローカルのファイルにbundleを  
取り入れているのでそのファイル内でbundle　installをしても問題なくなる。なぜなら最初はファイルにbundleが入っていないためグローバル環境にbundle installをしてしまうからだ。ローカル環境にbundleがあれば、bundle installしたらローカル環境に働くため何回やっても問題ない。  
  
  
新しいDBを作ったがrails cでActive Record::NoDataBaseErrorがでたのでrake db::createを実行したら解決。  
  
`newメソッド`は空のお弁当箱を生成する。  
  
`form_for`で学んだこと。
```
= form_for @bp do |f|
  h1 title
  = f.text_field :title  #@bpによりname属性=blog_post　が含まれている
  h2 content
  = f.content_field :content
  br
  = f.submit "Create"
```
  
controller  
```
@bp = BlogPost.new
@bp.title = params[:blog_post][:title]  #[:blog_post]=name属性 
@bo.content = params[:blog_post][:content]
           :
```

**rails consoleの使い方**  
例えば以下のコードがあったとする
```
def create
  @bp = BlogPost.new
  @bp.title = params[:blog_post][:title]
  @bp.content = params[:blog_post][:title]
  @bp.save
  redirect_to blog_post_path(@bp.id)
end
```
このコードでsaveが機能していそうだなと思った時、consoleで実験をする。
```
$ @bp = BlogPost.new
$ @bp.title = "test"
$ @bp.content = "testtest"
$ @bp.save  #trueが返ってきたら機能している、もしくはfalseだったら機能していないので`$ @bp.id = 1`みたいなことをして
　　　　　　　　　　　　　　　　　　　　　　　　　　　どのようにしたらtrueが返ってくるか探る。
```
  
**rails cからレコード追加**  
```
$ bc = BlogComment.new  
$ bc.blog_post_id = 1500   
$ bc.insta_user_id = 4
$ bc.desc = "test"
$ bc.save!
```
createを使った場合（こっちの方が一般的？）  
```
$ BlogComment.create(:blog_post_id => 110, :insta_user_id=> 4, :desc=> "test")
```
上記のコードを回数を決めてループさせる。  
```
$ count = 100
$ until count == 0
$ BlogComment.create(:blog_post_id => 110, :insta_user_id=> 4, :desc=> "test"+count.to_s)
$ count -= 1
$ end
```
なお、３行目の"test"の後ろに+count.to_sをつけたのは同じコメントを投稿できないという制限があるアプリの制限を避ける為に追加した。  
そういう制限がなく、まったく同じコメントを投稿したければ不要。  
  
`.methods`→使えるメソッドを確認するコマンド（rails c で使う）  
使用例）　`SlackApi::NotifyJob.methods`
  
  初心者歓迎！デバック方法
  https://qiita.com/jnchito/items/056325421b7e36f02335