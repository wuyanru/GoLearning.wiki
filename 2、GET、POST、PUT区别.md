REST全称：Representational State Transfer，翻译成中文就是“表述性状态转移”，表述的对象就是资源，在web的rertful架构中都是通过uri来一一对应资源，比如：/api/person/1。
URI既可以看成是资源的地址，也可以看成是资源的名称，代表的就是唯一的资源，但是不能表示对资源的操作，操作是结合标准的http方法（get、post、put等）来实现的。

下面说下restful的http方法：GET、HEAD、POST、PUT、DELETE、OPTIONS、TRACE、PATCH
根据RFC2616第九章说明，http方法的定义有两点：safe and Idempotent，即安全性和幂等性，可以结合这两点对以上方法进行说明

1，GET 安全、幂等； 用于取资源；

2，HEAD 安全、幂等；
 与get方法类似，但不返回message body内容，仅仅是获得获取资源的部分信息（content-type、content-length）；

 restful框架中较少使用

3，POST 非安全、非幂等；用于创建子资源

4，PUT 非安全、幂等； 用于创建、更新资源；

5，DELETE 非安全、幂等；删除资源；

6，OPTIONS 安全、幂等；
 
用于url验证，验证接口服务是否正常；

7，TEACE 安全、幂等；

 维基百科“回显服务器收到的请求，这样客户端可以看到（如果有）哪一些改变或者添加已经被中间服务器实现。”
 restful框架中较少使用

8，PATCH 非安全、幂等；

 用于创建、更新资源，于PUT类似，区别在于PATCH代表部分更新；
 后来提出的接口方法，使用时可能去要验证客户端和服务端是否支持；


# put和POST的区别
POST和PUT的区别容易被简单地误认为“POST表示创建资源，PUT表示更新资源.但实际上两者都可以用来创建或是更新数据.单从技术上来说,他们并没有什么区别.但是在HTTP规范中POST是非等幂的,多次调用会产生不同的结果,比如:创建一个用户,由于网络原因或是其他原因多创建了几次,那么将会有多个用户被创建.而PUT id/456则会创建一个id为456的用户,多次调用还是会创建的结果是一样的,所以PUT是等幂的.

# PUT可以路径中传值，也可body传对象
.PUT("/query/auths/", r.openapiHXXX.GrantAppList)

.PUT("/query/auths/:api_id/:sql_id", r.openapiHXXX.GrantAppList)

`{
    "query_ids": [
        "7163457520105948204"
    ],
    "app_id": "7163398861329990700"
}`

