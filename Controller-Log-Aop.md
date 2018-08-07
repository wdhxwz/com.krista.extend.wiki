## 基于Spring Aop 记录Controller请求日志

1. Aop拦截规则：所有以`com`或`cn`名字开头的包中类名以`Controller`结尾的所有`public`方法
2. 如果对应的方法不需要记录参数，可以打上`@NoLog`注解
3. 日志的记录内容为：


`
53a56d5486 qtp1003307628-17 INFO  2018-08-07 14:29:43,357 com.krista.extend.spring.aop.ControllerLogAop.doBefore(ControllerLogAop.java:60) request：/index.do,ip:172.27.18.11,data：{"model":{}},times=56ms


53a56d5486 qtp1003307628-17 INFO  2018-08-07 14:29:43,410 com.krista.extend.spring.aop.ControllerLogAop.doAfter(ControllerLogAop.java:88) response cost timemillis(ms)：52,data:"go"
`