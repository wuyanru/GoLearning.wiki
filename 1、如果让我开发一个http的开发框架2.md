# 1、需要包含的模块或者流程图

1. http请求
2. request前、response后的逻辑
3. 发送到枢纽类似dispatcherServlet
4. 拦截器寻找对应的HandlerMapping
5. 更具Handlermapping 返回结果找到具体处理的Controller，Controller进一步向里面透传：service、DAO 
6. 由Controller把结果返回


问题：
为什么要有个一个dispather枢纽，


