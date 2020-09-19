## Comment.B - 部署
1. 将项目上传到带PHP环境的网站服务器  

2. 创建OAuth应用，这里的演示是Github创建OA应用    
   **Settings->Developer Settings**  
   ![](https://s1.ax1x.com/2020/09/19/wIBxRe.png) 
   ![](https://s1.ax1x.com/2020/09/19/wIBvGD.png) 

3. 编辑**oa/conf.php**，将上图的clientid和clientsecret填入，并修改重定向地址为对应**rd.php**的地址  

4. 编辑**comment.b.js**，将头部的mainpath改为你的域名，**末尾带/**. 比如我把Comment.B部署在https://cm.xxx.moe ，那么这里就填https://cm.xxx.moe/ 

5. 编辑**config.php**，根据提示进行自定义配置。值得注意的是，**allowedones**的数组值需要填写对应用户的id，用户id在后台管理评论可以看到    

6. 访问评论框后台，登录账号，创建评论框，进行配置  

### 初始化完毕
   

   