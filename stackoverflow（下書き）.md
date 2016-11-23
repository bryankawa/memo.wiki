Hi, I'm beginner of programming and doing the project on rails.
I'm having a problem that I can't show the data on view.  
The codes are listed bellow. 
```
#index.html.slim

  - if @pickup_links.present?
      .user-posts-area
        .inner-headline
          h2 Pickup Link
          h3 ピックアップリンク
        .top-user-posts
      - pl = @pickup_links  
          a.post href=pl.page_path
            img.lazy data-original=pl.picture
            .post-descs
              h3 = pl.title_or_notitle
              h4 = pl.name_or_no_name
              .date-area
                .right-date = pl.created_at.to_s(:md_dot_en)  
```
```
#home_controller.rb

def index
 @pickup_links = PickupLink.limit(1)
end
```
I tested  @pickup_links = PickupLink.limit(1) on terminal and could get the data from the database.
Please someone give me a hand.
