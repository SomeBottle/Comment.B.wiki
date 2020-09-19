## Comment.B - 模板  
* Comment.B的模板中可更改内容很多，不过如果对模板没什么要求可以不作更改  

### 模板提取标识符  
* ﻿{{Main}}-{{MainEnd}} 之间是模板的主体，样式和必要的函数都写在这里  
* {{NoLoginTop}}-{{NoLoginTopEnd}} 之间是未登录时的顶部模板，主要用于显示“使用github账号登录”一类的登录引导信息  
* {{LoginTop}}-{{LoginTopEnd}} 之间是登录后的顶部模板，这里包括头部输入框、用户名、发送按钮一系列的内容  
* {{CommentItem}}-{{CommentItemEnd}} 之间是主评论的渲染模板，每一项**主评论**都是由这个模板渲染出来的  
* {{CommentTopItem}}-{{CommentTopItemEnd}} 之间是**页面置顶评论**的渲染模板  
* {{CommentGlobalTopItem}}-{{CommentGlobalTopItemEnd}} 之间是**全局置顶评论**的渲染模板  
* {{CommentReplyItem}}-{{CommentReplyItemEnd}} 之间是子评论的渲染模板，每一项**回复评论**都是由这个模板渲染出来的
* {{CommentPicsCon}}-{{CommentPicsConEnd}} 之间是主评论**显示图片**的容器
* {{CommentReplyPicsCon}}-{{CommentReplyPicsConEnd}} 之间是子评论**显示图片**的容器
* {{CommentPics}}-{{CommentPicsEnd}} 之间是主评论**装进容器**的图片
* {{CommentReplyPics}}-{{CommentReplyPicsEnd}} 之间是子评论**装进容器**的图片
* {{Bottom}}-{{BottomEnd}} 之间是在所有评论下方的底部内容，主要用于显示**共有xxx条评论**一类的内容  
* {{BottomMore}}-{{BottomMoreEnd}} 之间是在所有评论下方的底部内容，当**有评论没有加载**的时候不会显示上面Bottom里的内容而是BottomMore  
* {{NoConfigBottom}}-{{NoConfigBottomEnd}} 之间是在所有评论下方的底部内容，当**评论框没有配置相应域名**的时候不会显示上面Bottom和BottomMore里的内容而是这个
* {{ReplyBtn}}-{{ReplyBtnEnd}} 之间是评论下方的**回复按钮**  
* {{DeleteBtn}}-{{DeleteBtnEnd}} 之间是评论下方的**删除按钮**
* {{MoreSubBtn}}-{{MoreSubBtnEnd}} 之间是子评论（回复）下方的**展开更多**按钮，当**有回复没有加载**的时候，会显示这个  

### 模板替换符  
* {[CommentBTop]} 用来替换成上述***LoginTop**有关内容  
* {[aid]} 会被替换为每个评论框**在页面中的独有ID**，用于防串线  
* {[Comments]} 用来渲染**评论列表**  
* {[CommentBBottom]} 用来渲染上述\*Bottom\*有关内容
* {[akey]} 用来替换评论框**初始化时候获得的akey属性**，可以理解为是一个页面标识  
* {[mainpath]} 用来替换为**你在comment.b.js头部mainpath**里设置的内容  
* {[nowpath]} 等价于**window.location.href**  
* {[user]} 用于在顶部替换**用户名**，只能**在{{LoginTop}}中**使用
* {[avatar]} 用于在评论项目中替换头像，只能在{{**Comment*Item**}}中使用
* {[blog]} 用于在评论项目中替换用户名url，只能在{{**Comment*Item**}}中使用
* {[username]} 用于在评论项目中替换用户名，只能在{{**Comment*Item**}}中使用
* {[content]} 用于替换评论内容，只能在{{**Comment*Item**}}中使用
* {[commentpics]} 用于替换为图片容器{{**Comment*PicsCon**}}中的内容，只能在{{**Comment*Item**}}中使用  
* {[date]} 用于在评论项目中替换日期，只能在{{**Comment*Item**}}中使用
* {[replybtn]} 用于在评论项目中替换回复按钮，只能在{{**Comment*Item**}}中使用
* {[deletebtn]} 用于在评论项目中替换删除按钮，只能在{{**Comment*Item**}}中使用
* {[ReplyContent]} 用于在评论项目中替换**回复楼层**，只能在{{**Comment*Item**}}中使用
* {[MoreSubBtn]} 用于在评论项目中替换为**展开更多**按钮，只能在{{**Comment*Item**}}中使用
* {[Pics]} 用于替换为{{**Comment*Pics**}}中的内容，只能在{{**Comment*PicsCon**}}中使用
* {[ImgUrl]} 用于替换为图片URL，只能在{{**Comment*Pics**}}中使用
* {[CommentsNum]} 用于替换为评论数目，只能在{{Bottom}}中使用
* {[rid]} 用于替换为每个评论项目的特有RID，只能在{{**Comment*Item**}}和{{***Btn**}}中使用
* {[mrid]} 用于替换为回复楼层对应的**主评论RID**，只能在{{MoreSubBtn}}中使用  
* {[rpart]} 用于替换为**当前回复楼层展开的进度**，只能在{{MoreSubBtn}}中使用

### 函数与元素标识  
* 所有函数都**用{[aid]}进行了区分**，保证评论框之间不串线  
* 默认模板中**图片**和**表情**添加的功能都是写在模板里的，**和comment.b.js**没有很大关系
* 回复处理函数CB.rp  
  ```javascript
  CB.rp(rid, aid, 操作的容器ID, 回调函数(name) )
  ```
  默认模板中你可以看到我是把rid写在元素属性上的，直接getAttribute.另外值得一说的就是**操作容器ID**，默认是{[aid]}rpct{[mrid]}  
  ![](https://s1.ax1x.com/2020/09/19/wI4QeO.png)  
  而这个ID就附在主评论中**回复楼层操作div上**，用于在发表回复后直接附加到这里  
  回调函数第一个参数会返回一个你回复的**用户的昵称**，默认模板中就是靠这个来显示**Reply to : xxx**的  
  ![](https://s1.ax1x.com/2020/09/19/wI5K9s.png)  

* 发送评论函数CB.sm
  ```javascript
  CB.sm(akey，aid, 评论部分容器元素ID，提交内容,callback(返回数据,mrid))
  ```
  **评论部分容器元素ID**其实也是操作容器的ID，默认是cb{[aid]}，你可以看到这个ID附在评论楼层操作的div上  
  ![](https://s1.ax1x.com/2020/09/19/wIIEx1.png)  
  回调函数返回的第一个参数是**完整返回数据（已经JSON解析过）**，第二个参数是mrid，也就是**回复楼层**对应的主评论的RID（只有是发送回复的时候才是）  

* 删除评论函数CB.del
  ```javascript
  CB.del(rid，akey，回调函数)  
  ```
  这里的回调函数单纯只是成功后回调，没有返回参数  

* 撤销回复函数CB.crp
  ```javascript
  CB.crp(aid,回调函数)  
  ```
  这里的回调函数单纯只是成功后回调，没有返回参数

* 展开更多函数CB.mr
  ```javascript
  CB.mr(akey,mrid，rpart,aid,容器id,是否展开的是子回复，回调函数)
  ```
  * 1.当**是否展开的是子回复=false**时，模式是获取**更多主评论**，此时不需要填写mrid和rpart  
 
    2.回调函数此时第一个参数为**是否还有更多的bool值**，第二个参数是新的**Bottom部分html**。默认模板直接替换了Bottom部分的html，没有用第一个参数进行判断  

    3.容器ID和**CB.sm**函数里的容器操作ID是同一个      

  
  * 1.当**是否展开的是子回复=true**时，模式是获取**更多回复**，此时需要填写mrid和rpart，这两个属性附加到了回复楼层中的**展开更多**按钮上，所以在默认模板中直接用的getAttribute  

    2.回调函数第一个参数为**是否还有更多的bool值**，第二个参数是**目前加载了多少回复楼（加载区间）**，第三个参数是**mrid**。默认模板中回调函数后通过**.setAttribute('rpart',where)**来设定了新的加载区间，同时也用到第一个参数判断是否还有更多，如果没有更多就**隐藏“展开更多”按钮**    

    3.容器ID和**CB.rp**中的容器操作ID是同一个    

### 登录使用函数  
默认模板中登入登出都使用了表单提交的方法，最开始的用意是**保证重定向URL**的准确性。但是在我写完这个项目后想起来js这边可以用encodeURIComponent，这样可以直接加到地址栏query里，也不见得要用表单，于是我新增了一种方法.  

* 默认方法：表单post提交，提交键为**r**，提交值为评论框所在页面地址，我用到了{[nowpath]}直接替换为**window.location.href**  

* query方法：在请求加上r={[nowpath]}，例如请求登出可以直接这样\'u.php?q=destroy&r=\'+encodeURIComponent(\'{[nowpath]}\')  
  请求登录可以直接这样\'oa/?r=\'+encodeURIComponent(\'{[nowpath]}\')  