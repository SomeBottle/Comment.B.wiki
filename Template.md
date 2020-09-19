## Comment.B - 模板  
* Comment.B的模板中可更改内容很多，不过如果对模板没什么要求可以不作更改  

### 模板提取标识符  
* ﻿{{Main}}-{{MainEnd}}之间是模板的主体，样式和必要的函数都写在这里  
* {{NoLoginTop}}-{{NoLoginTopEnd}}之间是未登录时的顶部模板，主要用于显示“使用github账号登录”一类的登录引导信息  
* {{LoginTop}}-{{LoginTopEnd}}之间是登录后的顶部模板，这里包括头部输入框、用户名、发送按钮一系列的内容  
* {{CommentItem}}-{{CommentItemEnd}}之间是主评论的渲染模板，每一项**主评论**都是由这个模板渲染出来的  
* {{CommentTopItem}}-{{CommentTopItemEnd}}之间是**页面置顶评论**的渲染模板  
* {{CommentGlobalTopItem}}-{{CommentGlobalTopItemEnd}}之间是**全局置顶评论**的渲染模板  
* {{CommentReplyItem}}-{{CommentReplyItemEnd}}之间是子评论的渲染模板，每一项**回复评论**都是由这个模板渲染出来的
* {{CommentPicsCon}}-{{CommentPicsConEnd}}之间是主评论**显示图片**的容器
* {{CommentReplyPicsCon}}-{{CommentReplyPicsConEnd}}之间是子评论**显示图片**的容器
* {{CommentPics}}-{{CommentPicsEnd}}之间是主评论**装进容器**的图片
* {{CommentReplyPics}}-{{CommentReplyPicsEnd}}之间是子评论**装进容器**的图片
* {{Bottom}}-{{BottomEnd}}之间是在所有评论下方的底部内容，主要用于显示**共有xxx条评论**一类的内容  
* {{BottomMore}}-{{BottomMoreEnd}}之间是在所有评论下方的底部内容，当**有评论没有加载**的时候不会显示上面Bottom里的内容而是BottomMore  
* {{NoConfigBottom}}-{{NoConfigBottomEnd}}之间是在所有评论下方的底部内容，当**评论框没有配置相应域名**的时候不会显示上面Bottom和BottomMore里的内容而是这个
* {{ReplyBtn}}-{{ReplyBtnEnd}}之间是评论下方的**回复按钮**  
* {{DeleteBtn}}-{{DeleteBtnEnd}}之间是评论下方的**删除按钮**
* {{MoreSubBtn}}-{{MoreSubBtnEnd}}之间是子评论（回复）下方的**展开更多**按钮，当**有回复没有加载**的时候，会显示这个  

### 模板替换符  
* {[CommentBTop]}用来替换成上述***LoginTop**有关内容  
* {[aid]}会被替换为每个评论框**在页面中的独有ID**，用于防串线  
* {[Comments]}用来渲染**评论列表**  
* {[CommentBBottom]}用来渲染上述**Bottom***有关内容
* {[akey]}用来替换评论框**初始化时候获得的akey属性**，可以理解为是一个页面标识  
* {[mainpath]}用来替换为**你在comment.b.js头部mainpath**里设置的内容  
* {[nowpath]}等价于**window.location.href**  
* {[user]}用于在顶部替换**用户名**，只能**在{{LoginTop}}中**使用
* {[avatar]}用于在评论项目中替换头像，只能在{{**Comment*Item**}}中使用
* {[blog]}用于在评论项目中替换用户名url，只能在{{**Comment*Item**}}中使用
* {[username]}用于在评论项目中替换用户名，只能在{{**Comment*Item**}}中使用
* {[content]}用于替换评论内容，只能在{{**Comment*Item**}}中使用
* {[commentpics]}用于替换为图片容器{{**Comment*PicsCon**}}中的内容，只能在{{**Comment*Item**}}中使用  
* 