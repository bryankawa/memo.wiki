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

week_ago = Date.today - 7  

InstaUser.official.where("created_at >= ?", weekago.strftime("%Y-%m-%d")) #

インデントを入れるとき・・・内包、分岐とループ！！