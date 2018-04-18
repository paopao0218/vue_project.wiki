Welcome to the vue_project wiki!
# 一：项目提交思路
   ## 1、配置路由，配置公共组件开发
      keep-alive 
      router-view
      2、axios请求页面
      安装axios
         axios.post(
            '路径',
              {'传递':'参数'},
          )
         .then(
            (res)=>{
              
             }
          ).
          catch(
             (res)=>{
                   
              }
           )  
      3:mock.js
        生成数据，拦截js请求
        模拟后端数据返回，前段独立开发
        npm install mockjs --save 注意没有点
        
        | '@url(1,n)'


     4:使用$http.get 方法
        需要引入vue-resource方法使用