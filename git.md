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
pushする　　
```
$git status  #変更されたファイルを確認
$git diff   #変更の中身を確認
$git status  #念のためもう一度ファイルを確認
$git add lib/tasks/slack.rake #プッシュしたいファイルを選択  
$git status  #プッシュされたファイルがちゃんとプッシュされているか確認。（ファイルの表示がなければ成功）
$git commit -m "週間KPI通知の仕組みを追加"  #コミットする。作業した内容を記載する
$git branch  ＃ブランチの一覧を確認
$git push origin weekly-kpi-report　　＃プッシュする（最後はプッシュする先のブランチ名）
```

#####基本的なコマンドの記事  
http://qiita.com/2m1tsu3/items/6d49374230afab251337#revert  

[Differences between "commit" and "push"](http://stackoverflow.com/questions/2745076/what-are-the-differences-between-git-commit-and-git-push)  

#####改行コードを無視してdiffを開く
```
$ git diff -w
```