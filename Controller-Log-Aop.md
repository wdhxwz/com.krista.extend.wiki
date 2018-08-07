## 基于Spring Aop 记录Controller请求日志

1. Aop拦截规则：所有以`com`或`cn`名字开头的包中类名以`Controller`结尾的所有`public`方法
2. 如果对应的方法不需要记录参数，可以打上`@NoLog`注解