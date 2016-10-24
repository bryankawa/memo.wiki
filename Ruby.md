## "yield"って何？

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