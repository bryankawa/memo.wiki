```
raise "test"  #通っているか確認する（わざとエラーを出す）
```


``
alert("文字列")
``
<br>ブラウザ上で今自分がみているところから次に飛びたいところもしくはsublime上どこへつながっているか確認したいとき
alertコマンドを入力すると飛んだところで警告がでる。

もしくは  
``
alert 確認したい変数.inspect
``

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