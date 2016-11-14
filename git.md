ブランチを切ってからプッシュ
```
$git status  
$git add  
$git status  
$git commit -m  
$git commit -m "作業内容を一言で表す"  
$git branch  
$git checkout -b ブランチ名  
$git branch  
$git push origin ブランチ名    
```
pull request(プルリク)する　　
```
$git status  #変更されたファイルを確認
$git diff   #変更の中身を確認
$git status  
$git add lib/tasks/slack.rake #プッシュしたいファイルを選択  
$git status  
$git commit -m "週間KPI通知の仕組みを追加"  #コミットする。作業した内容を記載する
$git branch  ＃？？
$git push origin weekly-kpi-report　　＃プッシュする（最後はブランチ名）
```