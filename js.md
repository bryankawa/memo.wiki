``
alert("文字列")
``
<br>ブラウザ上で今自分がみているところから次に飛びたいところもしくはsublime上どこへつながっているか確認したいとき
alertコマンドを入力すると飛んだところで警告がでる。
 
``
alert 確認したい変数.inspect
``

リンクで右クリック->別のタグでリンクを開く->中身全てコピー->ファイルに保存（保存場所はfile:///Users/kawakamikenta/works/tmp/js/libs/swiper.jquery.min.js?1454281670であればworks/tmp/js/libsに保存）->作業中のコードにその部分に”/”をとる。

**Parameter 追加**  
以下はスワイパー機能を追加するためのコードである。  
もしスワイバーの機能を追加したい場合はこのコードの中にparameterを追加する。  
```
    var swiper = new Swiper('.swiper-container', {
      pagination: '.swiper-pagination',
      paginationClickable: true,
      nextButton: '.swiper-button-next',
      prevButton: '.swiper-button-prev',
      parallax: true,
      speed: 600,
      loop: true,
      width: 315,            <- resize width
      slidesOffsetBefore: 20,
      preloadImages: true,   <- When enabled Swiper will force to load all images
      lazyLoading: false
    })
```
