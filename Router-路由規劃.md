規劃路由該長什麼樣子

***

### 主頁面 Pages
直接放置於 iron-pages | neon-animation-pages | iron-swipeable-pages 之下面的 Element

**Example:**
* page?page=album
* page?page=article-list

***
### 子頁面 
浮動於所有頁面上面，可以重疊數個子頁面。  
例如，重複在文章閱讀模式中開啟另一篇文章，文章A-> 文章B-> 文章C-> 可以一直重疊下去，  
路由 tail= 需紀錄重疊的文章直到回去主頁面。  
在文章重疊的時候按上一頁就會按照路由 文章C->文章B->... 直到回到最初頁面。

**Example:**
* /article?serial=999999
* /album/image?id=999999  

  正在閱讀 No.999999，由 No.333, No.222, No.111 一路導向過來
* **nested** /article?serial=999999&tail=111,222,333,999999

***
### Popup
具有功能性的浮動面板，如發文面板、編輯文章面板等

**Example:**
* /page?page=article-list&newpost=true