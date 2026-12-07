# 框架与组件文章调整记录

日期：2026-12-07。按确认的blog-doc方案，将45篇文章整理为25篇。保留代码、图片、原始版本背景和独立案例，正文标题按层级编号，不设关联阅读章节。

## 当前文章与字数

沿用README统计口径，代码计入，图片中的文字不计入。以下是整理后的实际统计。

| 子目录 | 文章 | 字数 |
| --- | --- | ---: |
| 1.Spring | [Spring容器启动、Bean生命周期与循环依赖](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md>) | 2,238 |
| 1.Spring | [SpringAOP与代理机制](<../blog/2.框架与组件/1.Spring/2.SpringAOP与代理机制.md>) | 1,199 |
| 1.Spring | [Spring事务：代理、回滚与嵌套调用](<../blog/2.框架与组件/1.Spring/3.Spring事务：代理、回滚与嵌套调用.md>) | 688 |
| 1.Spring | [SpringBoot启动：配置读取、Import与自动配置](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md>) | 2,164 |
| 1.Spring | [Spring第三方组件集成：JSF、MyBatis与自定义组件](<../blog/2.框架与组件/1.Spring/5.Spring第三方组件集成：JSF、MyBatis与自定义组件.md>) | 3,762 |
| 2.Netty | [JavaIO模型：同步异步、阻塞非阻塞与NIO](<../blog/2.框架与组件/2.Netty/1.JavaIO模型：同步异步、阻塞非阻塞与NIO.md>) | 3,143 |
| 2.Netty | [零拷贝：操作系统、Java缓冲区与组件实践](<../blog/2.框架与组件/2.Netty/2.零拷贝：操作系统、Java缓冲区与组件实践.md>) | 1,936 |
| 2.Netty | [ScalableIOinJava：Reactor设计译文](<../blog/2.框架与组件/2.Netty/3.ScalableIOinJava：Reactor设计译文.md>) | 2,592 |
| 2.Netty | [Netty核心组件与高性能实现](<../blog/2.框架与组件/2.Netty/4.Netty核心组件与高性能实现.md>) | 1,172 |
| 2.Netty | [Netty聊天室：编解码与处理器链实践](<../blog/2.框架与组件/2.Netty/5.Netty聊天室：编解码与处理器链实践.md>) | 1,061 |
| 3.RPC与Dubbo | [Dubbo架构与服务调用链](<../blog/2.框架与组件/3.RPC与Dubbo/1.Dubbo架构与服务调用链.md>) | 844 |
| 3.RPC与Dubbo | [DubboSPI与扩展点加载](<../blog/2.框架与组件/3.RPC与Dubbo/2.DubboSPI与扩展点加载.md>) | 1,149 |
| 3.RPC与Dubbo | [Dubbo服务发布源码分析](<../blog/2.框架与组件/3.RPC与Dubbo/3.Dubbo服务发布源码分析.md>) | 1,652 |
| 3.RPC与Dubbo | [Dubbo服务引入源码分析](<../blog/2.框架与组件/3.RPC与Dubbo/4.Dubbo服务引入源码分析.md>) | 3,152 |
| 3.RPC与Dubbo | [Dubbo超时与重试机制](<../blog/2.框架与组件/3.RPC与Dubbo/5.Dubbo超时与重试机制.md>) | 833 |
| 3.RPC与Dubbo | [RPC线程池与集群容量评估](<../blog/2.框架与组件/3.RPC与Dubbo/6.RPC线程池与集群容量评估.md>) | 875 |
| 4.HttpClient | [HttpClient结构、连接池与连接获取](<../blog/2.框架与组件/4.HttpClient/1.HttpClient结构、连接池与连接获取.md>) | 2,538 |
| 4.HttpClient | [HttpClient超时配置与故障排查](<../blog/2.框架与组件/4.HttpClient/2.HttpClient超时配置与故障排查.md>) | 1,659 |
| 5.Camel与表达式 | [CamelExchange与消息流转](<../blog/2.框架与组件/5.Camel与表达式/1.CamelExchange与消息流转.md>) | 827 |
| 5.Camel与表达式 | [流程执行异常排查：EL分支、环境配置与Camel启动](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md>) | 1,262 |
| 6.日志 | [SLF4J加载、桥接与日志冲突排查](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md>) | 2,977 |
| 7.序列化 | [JSON反序列化：Gson对象构造与Fastjson类型兼容](<../blog/2.框架与组件/7.序列化/1.JSON反序列化：Gson对象构造与Fastjson类型兼容.md>) | 921 |
| 7.序列化 | [MessagePack字段变更与兼容性排查](<../blog/2.框架与组件/7.序列化/2.MessagePack字段变更与兼容性排查.md>) | 743 |
| 8.测试 | [单元测试、断言与CSV回归案例](<../blog/2.框架与组件/8.测试/1.单元测试、断言与CSV回归案例.md>) | 698 |
| 8.测试 | [JUnit4测试实例与执行流程源码分析](<../blog/2.框架与组件/8.测试/2.JUnit4测试实例与执行流程源码分析.md>) | 796 |

## 原文章去向

原文名称用于追溯；链接指向当前文章或合并章节。MessagePack案例由RPC目录移入序列化目录。

| 原文章 | 当前文章/章节 |
| --- | --- |
| 1.Spring/0.SpringIOC.md | [1.Spring容器启动、Bean生命周期与循环依赖](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#spring-container>) |
| 1.Spring/1.Spring循环依赖.md | [1.Spring容器启动、Bean生命周期与循环依赖](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#circular-dependencies>) |
| 1.Spring/10.扩展接口SmartInitializingSingleton.md | [1.Spring容器启动、Bean生命周期与循环依赖](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#smart-singleton>) |
| 1.Spring/11.Springboot自动配置.md | [4.SpringBoot启动：配置读取、Import与自动配置](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#auto-configuration>) |
| 1.Spring/2.SpingAop.md | [2.SpringAOP与代理机制](<../blog/2.框架与组件/1.Spring/2.SpringAOP与代理机制.md#spring-aop>) |
| 1.Spring/3.Spring事务.md | [3.Spring事务：代理、回滚与嵌套调用](<../blog/2.框架与组件/1.Spring/3.Spring事务：代理、回滚与嵌套调用.md>) |
| 1.Spring/4.SpingAopProxy.md | [2.SpringAOP与代理机制](<../blog/2.框架与组件/1.Spring/2.SpringAOP与代理机制.md#aop-proxies>) |
| 1.Spring/5.Spring注解Import.md | [4.SpringBoot启动：配置读取、Import与自动配置](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#spring-import>) |
| 1.Spring/6.Spring集成第三方组件-JSF.md | [5.Spring第三方组件集成：JSF、MyBatis与自定义组件](<../blog/2.框架与组件/1.Spring/5.Spring第三方组件集成：JSF、MyBatis与自定义组件.md#jsf-integration>) |
| 1.Spring/7.Spring集成第三方组件-Mybatis.md | [5.Spring第三方组件集成：JSF、MyBatis与自定义组件](<../blog/2.框架与组件/1.Spring/5.Spring第三方组件集成：JSF、MyBatis与自定义组件.md#mybatis-integration>) |
| 1.Spring/8.Spring集成示例组件实战.md | [5.Spring第三方组件集成：JSF、MyBatis与自定义组件](<../blog/2.框架与组件/1.Spring/5.Spring第三方组件集成：JSF、MyBatis与自定义组件.md#custom-integration>) |
| 1.Spring/9.Springboot配置文件读取顺序.md | [4.SpringBoot启动：配置读取、Import与自动配置](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#configuration-loading>) |
| 2.Netty/1.IO.md | [1.JavaIO模型：同步异步、阻塞非阻塞与NIO](<../blog/2.框架与组件/2.Netty/1.JavaIO模型：同步异步、阻塞非阻塞与NIO.md#java-nio>) |
| 2.Netty/2.零拷贝.md | [2.零拷贝：操作系统、Java缓冲区与组件实践](<../blog/2.框架与组件/2.Netty/2.零拷贝：操作系统、Java缓冲区与组件实践.md>) |
| 2.Netty/3.Netty聊天室Demo.md | [5.Netty聊天室：编解码与处理器链实践](<../blog/2.框架与组件/2.Netty/5.Netty聊天室：编解码与处理器链实践.md>) |
| 2.Netty/3.同步异步和阻塞非阻塞.md | [1.JavaIO模型：同步异步、阻塞非阻塞与NIO](<../blog/2.框架与组件/2.Netty/1.JavaIO模型：同步异步、阻塞非阻塞与NIO.md#io-dimensions>) |
| 2.Netty/4.Netty核心组件源码分析.md | [4.Netty核心组件与高性能实现](<../blog/2.框架与组件/2.Netty/4.Netty核心组件与高性能实现.md#netty-components>) |
| 2.Netty/5.Netty高性能分析.md | [4.Netty核心组件与高性能实现](<../blog/2.框架与组件/2.Netty/4.Netty核心组件与高性能实现.md#netty-performance>) |
| 2.Netty/6.Scalable_IO_in_Java.md | [3.ScalableIOinJava：Reactor设计译文](<../blog/2.框架与组件/2.Netty/3.ScalableIOinJava：Reactor设计译文.md>) |
| 3.RPC与Dubbo/1.Dubbo速览.md | [1.Dubbo架构与服务调用链](<../blog/2.框架与组件/3.RPC与Dubbo/1.Dubbo架构与服务调用链.md#dubbo-architecture>) |
| 3.RPC与Dubbo/2.Dubbo扩展点.md | [2.DubboSPI与扩展点加载](<../blog/2.框架与组件/3.RPC与Dubbo/2.DubboSPI与扩展点加载.md>) |
| 3.RPC与Dubbo/3.Dubbo服务发布源码分析.md | [3.Dubbo服务发布源码分析](<../blog/2.框架与组件/3.RPC与Dubbo/3.Dubbo服务发布源码分析.md>) |
| 3.RPC与Dubbo/4.Dubbo服务引入源码分析.md | [4.Dubbo服务引入源码分析](<../blog/2.框架与组件/3.RPC与Dubbo/4.Dubbo服务引入源码分析.md>) |
| 3.RPC与Dubbo/5.Dubbo服务调用源码分析.md | [1.Dubbo架构与服务调用链](<../blog/2.框架与组件/3.RPC与Dubbo/1.Dubbo架构与服务调用链.md#dubbo-invocation-chains>) |
| 3.RPC与Dubbo/6.RPC服务线程池大小及集群规模评估.md | [6.RPC线程池与集群容量评估](<../blog/2.框架与组件/3.RPC与Dubbo/6.RPC线程池与集群容量评估.md>) |
| 3.RPC与Dubbo/7.关于Dubbo的重试机制.md | [5.Dubbo超时与重试机制](<../blog/2.框架与组件/3.RPC与Dubbo/5.Dubbo超时与重试机制.md>) |
| 3.RPC与Dubbo/8.使用msgpack实体增加字段序列异常.md | [2.MessagePack字段变更与兼容性排查](<../blog/2.框架与组件/7.序列化/2.MessagePack字段变更与兼容性排查.md>) |
| 4.HttpClient/5.HttpClient未设置connectTimeout导致线程池耗尽.md | [2.HttpClient超时配置与故障排查](<../blog/2.框架与组件/4.HttpClient/2.HttpClient超时配置与故障排查.md#thread-exhaustion-case>) |
| 4.HttpClient/7.HttpClient（一）连接池.md | [1.HttpClient结构、连接池与连接获取](<../blog/2.框架与组件/4.HttpClient/1.HttpClient结构、连接池与连接获取.md#connection-pool-config>) |
| 4.HttpClient/8.HttpClient（二）结构.md | [1.HttpClient结构、连接池与连接获取](<../blog/2.框架与组件/4.HttpClient/1.HttpClient结构、连接池与连接获取.md#httpclient-structure>) |
| 4.HttpClient/9.HttpClient（三）连接池获取连接.md | [1.HttpClient结构、连接池与连接获取](<../blog/2.框架与组件/4.HttpClient/1.HttpClient结构、连接池与连接获取.md#connection-acquisition>) |
| 4.HttpClient/9.抓包分析http请求超时.md | [2.HttpClient超时配置与故障排查](<../blog/2.框架与组件/4.HttpClient/2.HttpClient超时配置与故障排查.md#network-timeout-case>) |
| 5.Camel与表达式/1.el中函数调用结果始终为null.md | [2.流程执行异常排查：EL分支、环境配置与Camel启动](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#el-branch-case>) |
| 5.Camel与表达式/1.为什么我的EL在测试和线上环境结果不同.md | [2.流程执行异常排查：EL分支、环境配置与Camel启动](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#environment-flow-case>) |
| 5.Camel与表达式/5.刚发现的虫子原来很早之前就有了.md | [2.流程执行异常排查：EL分支、环境配置与Camel启动](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#camel-startup-case>) |
| 5.Camel与表达式/6.Camel的Exchange分析.md | [1.CamelExchange与消息流转](<../blog/2.框架与组件/5.Camel与表达式/1.CamelExchange与消息流转.md>) |
| 6.日志/16.proxool的log4j冲突.md | [1.SLF4J加载、桥接与日志冲突排查](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#proxool-case>) |
| 6.日志/3.这不是我想要的日志.md | [1.SLF4J加载、桥接与日志冲突排查](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-simple-case>) |
| 6.日志/5.slf4j加载实现.md | [1.SLF4J加载、桥接与日志冲突排查](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-binding>) |
| 6.日志/7.SLF4J日志框架.md | [1.SLF4J加载、桥接与日志冲突排查](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-usage>) |
| 7.序列化/12.Gson如何实例化类.md | [1.JSON反序列化：Gson对象构造与Fastjson类型兼容](<../blog/2.框架与组件/7.序列化/1.JSON反序列化：Gson对象构造与Fastjson类型兼容.md#gson-construction>) |
| 7.序列化/2.fastjson升级不兼容的问题.md | [1.JSON反序列化：Gson对象构造与Fastjson类型兼容](<../blog/2.框架与组件/7.序列化/1.JSON反序列化：Gson对象构造与Fastjson类型兼容.md#fastjson-compatibility>) |
| 8.测试/1.单元测试才是绩效的保命符.md | [1.单元测试、断言与CSV回归案例](<../blog/2.框架与组件/8.测试/1.单元测试、断言与CSV回归案例.md#csv-regression-case>) |
| 8.测试/2.Junit源码分析.md | [2.JUnit4测试实例与执行流程源码分析](<../blog/2.框架与组件/8.测试/2.JUnit4测试实例与执行流程源码分析.md>) |
| 8.测试/4.断言.md | [1.单元测试、断言与CSV回归案例](<../blog/2.框架与组件/8.测试/1.单元测试、断言与CSV回归案例.md#assertions>) |

## 内容校正与证据边界

- 保留Netty 4.0.19.Final、HttpClient 4.x、Camel 2.20.1及原有Spring Boot加载路径的版本背景。
- Spring循环依赖的三阶段解释是阅读模型，不是实际发布版本时间线。
- 明确AOP代理选择受配置影响，Netty的单线程执行是对应Channel/EventLoop的路径。
- 校正ServiceLoader吞异常的笼统说法，保留原fail调用源码。
- 区分SLF4J Throwable重载与格式化参数，删除重复强调。
- 明确HttpClient超时阶段及重启后日志定位的现场边界。
- 校正EL三元表达式、CSV测试总结的明确笔误。
- RPC容量示例仍是基于假设的评估模型，没有补造压测结果。
- 序列化构造、升级兼容与MessagePack字段变更分别说明原因。
