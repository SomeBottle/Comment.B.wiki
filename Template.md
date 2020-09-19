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