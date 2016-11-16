ターミナルで「rails generate controller notes new」コマンドを入力すると、notesコントローラのnewアクション、ルーティング、views/notes/new.html.erbが自動生成されます。 　　

*new.html.erbで入力されたフォームの内容を、notesコントローラのcreateアクションに送信できるようにしましょう。ルーティングとコントローラとビューを追加します。 
コントローラにフォームの内容を送信する場合は、ルーティングの設定を「get」ではなく「post」とします。  
routes.rb  
``  
post 'notes' => 'notes#creat'  
``  
notes_controller.rb  
``
def create  
end  
``  
create.html.erb  
``  
...  
``  

*フォームを送信できるようにするために、new.html.erbを編集します。form_tagヘルパーの第一引数に「送信先のURL」を指定します。 
「投稿する」ボタンを押すと、指定したURL（ここではnotesコントローラのcreateアクション）にリクエストが送られます。  
new.html.erb  
``  
<%form_tag notes_path%>  
...    
<%end%>    
``  

*フォームの入力値を送信するために、<input>タグなどの入力欄に「name属性」を指定する必要があります。「name属性」とは、ユーザーが入力する値につける「名前」のようなものです。 
```  
<%form_tag notes_path do%>    
タイトル    
<input type="text" name="title">    
内容    
<textarea name="content"></textarea>    
<input type="submit" value="投稿する">    
<%end%>    
```  
  