## Comment.B - 小贴士
* 发送url的时候如果url后面紧贴有文字请一定用空格分离开，不然情况和github的会一样：  
  https://github.com文字没有分离开  
  https://github.com 文字成功分离开  

* 在部分使用pjax的博客中可能出现Comment.B.js尚未载入但已经执行你放在页面的CB.const()并**报错**的问题，这样只需要把文章页面中的改成：  
  ```javascript
  try{CB.const()}catch{}  
  ```
  来进行容错处理就行了  