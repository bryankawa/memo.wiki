## "yield"って何？
## オブジェクト指向の簡単な説明  
http://tdak.hateblo.jp/entry/20140406/1396773476  
## わかりやすいクラスとインスタンスとインスタンスメソッド  
http://d.hatena.ne.jp/micdonalds/20110220/1298134837
## "インスタンス変数"と　”インスタンスメソッド”

@で始まる変数はインスタンス変数と呼ばれ、そのインスタンスの持つ「データ」を表す。
Carインスタンスが名前「@name」,色「@color」というデータ（インスタンス変数）を持つ。
newメソッドで与えられたデータがinitializeメソッドでインスタンス変数に代入されて、それぞれのインスタンス固有のデータになる。
````
class Car
  def initialize(name, color)
      @name = name
      @color = color
  end

  def info
   puts "私の名前は#{@name}です"
  end
end

car1 = Car.new("プリウス", "白")
car2 = Car.new("GT-R", "赤")
````
<br><br>
``
bin/rails c ->　Blog.first -> bp -> bp.title ->　bp.id -> bp.page_path
``<br><br>
firstメソッドは、配列の最初の要素を返します。配列が空のときはnilを返します。  
  
-- bin/rails c でテストする際は変数、メソッド等を一から定義する必要がある。　　

```
[1,2,3].sum #6  

[1,2,3].count #3 
```  
  
tryメソッド  
ざっくり説明すると、エラーが起きそうな情報を受け取った時でもnilを返してくれる。（tryの利点）