# 1、SpringMVC 

![image](https://user-images.githubusercontent.com/19523161/198995037-cba308c6-5e2a-40fc-a65d-dd672c6c63ba.png)

1.客户端请求提交到DispatcherServlet

2.DispatcherServlet接收到请求后、将提交的信息交给处理器映射器(HandlerMapping)

3.HandlerMapping根据用户的url请求、匹配该url的Handler(Controller)，并返回一个执行链

4.DispatcherServlet调用HandlerAdapter(处理器适配器)

5.HandlerAdapter经过适配调用具体的处理器(Controller)扫描

6.Controller扫描完成后返回一个ModelAndView

7.HandlerAdapter将Controller扫描结果(ModelAndView)返回给DispatcherServlet

8.DispatcherServlet将ModelAndView请求试图解析器(ViewReslover)进行解析

9.ViewReslover解析后返回具体的View给前端控制器DispatcherServlet

10.DispatcherServlet将view进行渲染试图(即将模型数据填充到视图中)

11.DispatcherServlet将页面响应给个用户


# 2、Filter
[Sping Filter深度解析](https://www.jianshu.com/p/61b248d5b87a)

SpringMVC的拦截器与 Servlet 的 Filter 有相似之处，比如二者都是 AOP 思想的体现，都能实现权限检查，日志记录等。不同的是：

● 使用范围不同： Filter 是 Servlet 规范规定的，只能用于 Web 程序中。而拦截器既可以用于 Web 程序，也可以用于 Application 、 Swing 程序中。

● 规范不同：Filter 是在 Servlet 规范中定义的，是 Servlet 容器支持的。而拦截器是在 Spring 容器内的，是 Spring 框架支持的。

● 使用的资源不同：同其他代码块一样，拦截器也是一个 Spring 的组件，归 Spring 管理，配置在 Spring 文件中，因此能使用 Spring 里的任何资源、对象，例如 Service 对象、
数据源、事务管理等，通过 IOC 注入到拦截器即可；而 Filter 则不能。

● 深度不同：Filter 只在 Servlet 前后起作用。而拦截器能够深入到方法前后、异常抛出前后等，因此拦截器的使用具有更大的弹性。所以在 Spring 架构的程序中，要优先使用拦截器。

# 3、过滤器、拦截器、关系
![image](https://user-images.githubusercontent.com/19523161/198996366-ae5b95ea-7cdf-4946-adae-1816b3bd7045.png)

![image](https://user-images.githubusercontent.com/19523161/198996474-44f75fdd-47ce-4abc-ad8b-3bd440c54f77.png)

# 4、分别解决什么问题

1、HandlerInterceptoer拦截的是请求地址，针对请求地址做一些验证、预处理等操作比较合适。

当你需要统计请求的响应时间时MethodInterceptor将不太容易做到，因为它可能跨越很多方法或者只涉及到已经定义好的方法中一部分代码。MethodInterceptor利用的是AOP的实现机制，在本文中只说明了使用方式，关于原理和机制方面介绍的比较少，因为要说清楚这些需要讲出AOP的相当一部分内容。在对一些普通的方法上的拦截HandlerInterceptoer就无能为力了，这时候只能利用AOP的MethodInterceptor。

2、Filter。

Filter是Servlet规范规定的，不属于spring框架，也是用于请求的拦截。但是它适合更**粗粒度的拦截**，在请求前后做一些编解码处理、日志记录等。

而拦截器则可以提供更细粒度的，更加灵活的，针对某些请求、某些方法的组合的解决方案。






