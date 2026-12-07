# Blog文章体系与目录重规划

日期：2026-12-07。状态：8个主题目录已调整；编程与算法已按确认方案整理为33篇，框架与组件已按确认方案由45篇整理为25篇，数据库与分布式已按确认方案由34篇整理为20篇，其余主题的合并、导读与归档仍为后续规划。

## 整理目标

用户明确的两个目标：之前文档太零碎、不成体系；根据文章实际内容调整整体目录。

本方案先明确每篇文章要回答的问题，再组织主题和阅读顺序。目录是文章体系的结果。所有目标标题、合并组和章节顺序均为本轮建议，尚未逐篇改写定稿。

## 调整前情况

- `blog/` 中有261篇Markdown文章、16个一级目录。
- 按现有README字数统计口径，111篇不足500字、164篇不足800字。此口径包含中文字符与非中文词，不等同于正文字符数。
- 原理、使用方法、源码和排障案例散在不同一级目录。例如SLF4J分布在JavaSE、源码、TroubleShooting。
- 排障以“观察日志、Debug、流程分析”分类，分类依据是排查手段，同一个技术主题被拆开。
- “代码架构”“工程实践”有交叉；“源码”是文章形式，应按具体组件归属。
- 原“容器”仅有Nginx架构翻译；一致性Hash属于分布式原理，不能因为使用缓存场景就归为Redis专属知识。
- 读书笔记是资料型内容，与原创工作经验分开；几乎没有正文的占位文章转为草稿或阅读资料。

## 当前目录（已调整）

已采用两层编号目录，兼容现有README遍历和Hexo分类工具。目录调整阶段保留了261篇独立文章；随后编程与算法按确认方案由50篇整理为33篇。该模块当前方案见[编程与算法调整记录](programming-article-reorganization.md)，框架与组件当前方案见[框架与组件调整记录](framework-article-reorganization.md)。数据库与分布式当前方案见[数据库与分布式调整记录](database-article-reorganization.md)。系统网络与安全已由29篇整理为16篇，当前方案见[系统网络与安全调整记录](system-article-reorganization.md)。架构与工程实践已由32篇整理为15篇，当前方案见[架构与工程实践调整记录](architecture-article-reorganization.md)。研发工具已由45篇整理为25篇，当前方案见[研发工具调整记录](tools-article-reorganization.md)。工作与思考已由19篇整理为17篇，当前方案见[工作与思考调整记录](thought-article-reorganization.md)。下文全站合并清单保留为初版规划快照。

```text
blog/
├── 1.编程与算法/
│   ├── 1.Java基础/
│   ├── 2.Java并发/
│   ├── 3.JVM/
│   ├── 4.数值与时间/
│   ├── 5.Go/
│   └── 6.算法/
├── 2.框架与组件/
│   ├── 1.Spring/
│   ├── 2.Netty/
│   ├── 3.RPC与Dubbo/
│   ├── 4.HttpClient/
│   ├── 5.Camel与表达式/
│   ├── 6.日志/
│   ├── 7.序列化/
│   └── 8.测试/
├── 3.数据库与分布式/
│   ├── 1.MySQL/
│   ├── 2.Redis/
│   ├── 3.Elasticsearch/
│   ├── 4.消息队列/
│   └── 5.分布式原理/
├── 4.系统网络与安全/
│   ├── 1.Linux/
│   ├── 2.HTTP与网络/
│   ├── 3.Nginx/
│   ├── 4.文件传输/
│   ├── 5.加密与认证/
│   └── 6.Web安全/
├── 5.架构与工程实践/
│   ├── 1.代码设计/
│   ├── 2.抽象与重构/
│   ├── 3.依赖与版本/
│   ├── 4.配置与部署/
│   ├── 5.容量规划/
│   └── 6.问题排查方法/
├── 6.研发工具/
│   ├── 1.Git/
│   ├── 2.Maven/
│   ├── 3.开发环境/
│   └── 4.远程访问/
├── 7.工作与思考/
│   ├── 1.沟通与规划/
│   ├── 2.架构治理/
│   ├── 3.分析与决策/
│   ├── 4.AI协作/
│   └── 5.学习与随笔/
└── 8.读书笔记/
    ├── 工作.md
    ├── 学习.md
    ├── 思考.md
    ├── 心理.md
    ├── 传记.md
    └── 其他.md
```

### 归类边界

- 原理、源码、使用和排障案例按主题放在一起；每篇文章只有一个主归属，其他主题通过链接关联。
- 类加载和实际类冲突归JVM；Maven的依赖调停与构建解析归Maven，两者交叉引用。
- HTTP协议和消息格式归系统网络；HttpClient连接池、源码和超时配置归框架组件。
- 日志框架加载与兼容归日志；排查证据和观察方法归通用排查方法；日志队列问题归并发。
- 代码/模块职责、重构和集成边界归工程实践；组织层面的架构度量、治理推广和事故制度反思归工作与思考。
- Nginx配置和转发案例放在Nginx，与原有架构翻译形成同主题阅读入口。
- 消息积压与Kafka顺序消费共享消息队列目录，但不能暗示原MQ案例使用Kafka。
- 不设置统一的TroubleShooting或源码目录，不用“杂记”吸收所有短文。

## 怎样形成文章体系

保留独立问题的文章，以链接组成系列；同一问题的零散说明合成完整专题。不要将一个分类下的所有内容合成一本书。

| 主题 | 推荐阅读顺序 |
| --- | --- |
| Java类加载 | 类加载机制与委托规则 → URLClassPath源码 → Tomcat类加载器 → Java类冲突案例 |
| Java并发 | CPU内存模型 → JMM → volatile/synchronized → AQS → 线程池 → ThreadLocal与队列案例 |
| Spring | 容器与循环依赖 → AOP与代理 → 事务 → Import与自动配置 → 配置读取 → 第三方集成实战 |
| Maven | 仓库与更新 → 依赖管理 → 生命周期与插件 → 多模块构建 → 源码阅读入口 → 主流程 → 依赖解析源码 |
| MySQL | B+树 → 事务与MVCC → 锁与死锁 → 执行计划与索引优化 → 数据可靠性；SQL语义作为应用专题 |
| 日志 | SLF4J加载与桥接 → 冲突案例 → 异步日志队列案例 → 日志组件异常边界；跨目录部分使用关联链接 |
| 工程实践 | 职责划分 → 扩展点与责任链 → 持续重构 → 组件适配与隔离 → 版本管理 → 配置部署 → 容量规划 |
| 工作与治理 | 发现问题 → 分析与决策 → 项目规划与目标 → 架构治理 → 项目/事故复盘 → AI协作 |

导读由人工整理，首页优先展示专题入口；完整文章树由原有工具生成，用于查找。Git分享稿已有基础，先改为Git导读；其他专题先在现有文章中增加“前置阅读/后续阅读”，按需要再补独立导读。

## 合并写作规则

1. 一篇文章应回答一个明确的问题。字数只用来发现候选，不能作为合并的唯一理由。
2. 原理、方法、案例形成连续结构：问题与边界 → 必要原理 → 方法 → 案例证据 → 结论和局限。
3. 删除重复背景和重复原理；原有案例可以保留原标题作为章节，保留其时间、版本和来源。
4. 不把不同事故拼成一次事故，不把经验公式写成普遍结论，不凭空补造实验、指标和结果。
5. 代码、图片、附件和参考链接保留。长异常堆栈放到案例末尾或附件，正文保留支持判断的关键片段。
6. 成熟长文和有独立推理链的短文保留，例如架构治理事故复盘、抽象假设和验证假设、AI调研协作。
7. 历史内容只整理表达，涉及JDK、Spring、ES、Redis、JSch等版本行为先保留原版本边界；技术更新另行核实。
8. 读书笔记暂保持原有六篇。当前长篇笔记需通过目录和锚点改善查找，后续可按书籍拆分，不纳入本轮小文章合并。

## 实施顺序与检查

先按本文映射整理一组文章的内容，再迁移该组及资源；没有合并的文章按映射移动。内容与目录在同一批闭环，避免先搬完全部文件再寻找原文。

- 第一批：Maven、Java类冲突、SLF4J、内存案例、重构与依赖隔离、容量规划。关联明确且内容散落最明显。
- 第二批：并发、Spring、MySQL、HTTP、证书、Git、Go及其他已列合并组。
- 第三批：剩余保留文章的目录迁移、分享稿导读化、占位文章归档、README和站点导航更新。

### 现有发布机制的约束

- Hexo分类由源目录自动生成，调整目录会改变分类页。
- 发布标题使用去除数字前缀后的文件名，当前permalink是`:year/:month/:day/:title/`。改标题或日期会改变文章地址。
- 默认日期从Git历史获取；新合并文章需要明确首行日期，不能依赖新文件的历史推算。保留原文应记录原日期。
- 图片从源文件同级的`pic/`复制。跨目录合并时要搬移引用图片、处理同名冲突，并改正文引用。
- 文内相对链接、HTML图片、非图片附件及章节锚点都需要更新。迁移前形成旧文件→目标文件→目标章节映射。
- 旧站点链接需要检查实际生成地址并制定跳转映射；当前规划不假定已存在重定向插件。
- 发布器会把文章复制到同一个目录，因此所有目标文章的文件名应全局唯一。
- README是生成产物，正式迁移后通过现有生成工具更新，并检查文章数量、分类、图片、链接和日期。

### 完成标准

所有261篇都有明确去向；同一主题的知识与案例可连贯阅读；合并内容没有证据丢失或重复章节；图片和附件可访问；README、分类与文章地址符合新规划；旧文章能定位到新文章对应章节。

## 逐组合并方案

以下组号与完整文章映射表对应。当前只完成目录迁移，以下合并尚未执行。标题和大纲是编辑建议，实施时先阅读整组全文再改写。

### M01 问题排查方法：证据、日志与Debug

归属：`5.架构与工程实践/6.问题排查方法`。批次：第一批。

来源：

- [TroubleShooting方法论](<../blog/5.架构与工程实践/6.问题排查方法/1.故障定位方法：复现、变化分析与源码阅读.md#troubleshooting>)
- [模糊的异常信息让人蒙圈](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#wrapped-error-case>)
- [返回值里藏着异常信息](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#jgit-result-case>)
- [看堆栈，勿急躁](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#serialization-stack-case>)
- [Debug时科学观察变量](<../blog/5.架构与工程实践/6.问题排查方法/2.Debugger观察陷阱：对象当前值与表达式副作用.md#debug-object-state>)
- [Debug时加的观察变量影响了debug](<../blog/5.架构与工程实践/6.问题排查方法/2.Debugger观察陷阱：对象当前值与表达式副作用.md#debug-evaluation-effects>)
- [日志先行，Debug其次](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#invisible-character-case>)

章节顺序：明确现象和假设 → 收集上下文 → 返回值与完整异常链 → 日志与Debug的选择 → 观察变量的时刻与副作用 → 排查检查表。

### M02 Java类冲突：原理、定位与案例

归属：`1.编程与算法/3.JVM`。批次：第一批。

来源：

- [包冲突](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#class-conflict-principles>)
- [发现冲突，解决冲突](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#duplicate-class-case>)
- [归约问题定位思路](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#single-jar-case>)
- [commons-io依赖冲突](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#commons-io-case>)

章节顺序：类冲突与依赖冲突的区别 → 相同坐标的版本选择 → 不同JAR含同名类 → 定位实际加载来源 → singleJar与commons-io案例。

### M03 类加载机制与委托规则

归属：`1.编程与算法/3.JVM`。批次：第二批。

来源：

- [类加载机制](<../blog/1.编程与算法/3.JVM/1.类加载机制与委托规则.md#class-loading>)
- [ClassNotFound与类加载的全盘委托机制](<../blog/1.编程与算法/3.JVM/1.类加载机制与委托规则.md#class-loading-case>)

章节顺序：类加载阶段 → 委派与定义类加载器 → 依赖类的加载 → 自定义类加载器案例；URLClassPath和Tomcat源码文章保持独立。

### M04 SLF4J：加载、桥接与冲突排查

归属：`2.框架与组件/6.日志`。批次：第一批。

来源：

- [SLF4J日志框架](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-usage>)
- [slf4j加载实现](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-binding>)
- [这不是我想要的日志](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-simple-case>)
- [proxool的log4j冲突](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#proxool-case>)

章节顺序：门面、实现与桥接 → 绑定加载源码 → 实际绑定确认 → slf4j-simple误绑定 → proxool兼容；标注源码对应的SLF4J版本。

### M05 Java内存异常排查：四个案例

归属：`1.编程与算法/3.JVM`。批次：第一批。

来源：

- [内存飚高排查（一）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#mail-scan-case>)
- [内存飚高排查（二）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#async-log-case>)
- [内存飚高排查（三）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#finalizer-case>)
- [内存飚高排查（四）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#ftp-retention-case>)

章节顺序：现象与指标 → 排查入口 → 四个独立案例及证据链 → 横向比较 → 排查顺序；不要把不同原因改写成同一次事故。

### M06 MQ积压与消费速率异常排查

归属：`3.数据库与分布式/4.消息队列`。批次：第二批。

来源：

- [MQ积压2亿了](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#backlog-case>)
- [MQ消费出现陡增和断崖](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#offset-case>)

章节顺序：生产与消费速率 → 积压案例 → 消费速率突变案例 → 指标观察与恢复验证；Kafka顺序消费独立保留。

### M07 数值精度陷阱：Java、EL与JavaScript

归属：`1.编程与算法/4.数值与时间`。批次：第二批。

来源：

- [小心JS中数字精度损失](<../blog/1.编程与算法/4.数值与时间/2.数值精度与类型转换：Java、EL与JavaScript.md#javascript-integer-case>)
- [el表达式与BigDecimal](<../blog/1.编程与算法/4.数值与时间/2.数值精度与类型转换：Java、EL与JavaScript.md#el-division-case>)
- [因浮点精度损失了1分钱](<../blog/1.编程与算法/4.数值与时间/2.数值精度与类型转换：Java、EL与JavaScript.md#money-precision-case>)

章节顺序：浮点与十进制表示 → Java金额换算案例 → EL类型转换案例 → JavaScript整数精度案例 → 跨端传输约定；明确三类问题的不同边界。

### M08 ThreadLocal的使用陷阱与内存泄漏

归属：`1.编程与算法/2.Java并发`。批次：第二批。

来源：

- [工厂类中使用ThreadLocal的陷阱](<../blog/1.编程与算法/2.Java并发/7.ThreadLocal：线程隔离、工厂误用与内存泄漏.md#thread-local-factory>)
- [ThreadLocal内存泄漏](<../blog/1.编程与算法/2.Java并发/7.ThreadLocal：线程隔离、工厂误用与内存泄漏.md#thread-local-lifetime>)

章节顺序：线程隔离与对象生命周期 → 工厂类误用 → 泄漏原因 → 清理时机 → 使用检查项。

### M09 JVM运行参数与诊断工具

归属：`1.编程与算法/3.JVM`。批次：第二批。

来源：

- [JDK自带的性能监控工具](<../blog/1.编程与算法/3.JVM/9.JVM运行参数与诊断工具.md#jdk-tools>)
- [JVM运行参数](<../blog/1.编程与算法/3.JVM/9.JVM运行参数与诊断工具.md#jvm-flags>)
- [使用hsdb查看运行时类](<../blog/1.编程与算法/3.JVM/9.JVM运行参数与诊断工具.md#hsdb>)

章节顺序：参数种类 → 查看实际参数 → 线程与堆诊断 → hsdb查看运行时类 → 命令适用JDK版本。

### M10 字符串编码、转义与BOM

归属：`1.编程与算法/1.Java基础`。批次：第二批。

来源：

- [String](<../blog/1.编程与算法/1.Java基础/1.Java字符串与文本处理.md#string-operations>)
- [StringEscapeUtils](<../blog/1.编程与算法/1.Java基础/1.Java字符串与文本处理.md#string-escaping>)
- [文件正确写入bom](<../blog/1.编程与算法/1.Java基础/1.Java字符串与文本处理.md#text-bom>)

章节顺序：字符与字节转换 → 明确编码 → 转义与反转义 → BOM与文件读写；String.compareTo原有内容作为字符串操作附节。

### M11 单元测试：断言、边界与回归案例

归属：`2.框架与组件/8.测试`。批次：第二批。

来源：

- [断言](<../blog/2.框架与组件/8.测试/1.单元测试、断言与CSV回归案例.md#assertions>)
- [单元测试才是绩效的保命符](<../blog/2.框架与组件/8.测试/1.单元测试、断言与CSV回归案例.md#csv-regression-case>)

章节顺序：Java assert与测试断言的区别 → CSV分隔符和首行案例 → 边界输入 → 回归检查；JUnit源码独立保留。

### M12 Go包、模块与依赖管理

归属：`1.编程与算法/5.Go`。批次：第二批。

来源：

- [go包和模块](<../blog/1.编程与算法/5.Go/1.Go包、模块与依赖管理.md#go-packages-modules>)
- [依赖树查看](<../blog/1.编程与算法/5.Go/1.Go包、模块与依赖管理.md#go-dependency-tools>)

章节顺序：包名与目录名 → import与模块路径 → 依赖解析 → 查看依赖树 → 排查步骤。

### M13 Spring容器与循环依赖

归属：`2.框架与组件/1.Spring`。批次：第二批。

来源：

- [SpringIOC](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#spring-container>)
- [Spring循环依赖](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#circular-dependencies>)

章节顺序：IOC职责 → Bean创建和注入 → 循环依赖处理 → 适用边界。

### M14 Spring AOP与代理机制

归属：`2.框架与组件/1.Spring`。批次：第二批。

来源：

- [SpingAop](<../blog/2.框架与组件/1.Spring/2.SpringAOP与代理机制.md#spring-aop>)
- [SpingAopProxy](<../blog/2.框架与组件/1.Spring/2.SpringAOP与代理机制.md#aop-proxies>)

章节顺序：切面概念 → 代理构建 → JDK与CGLIB → 调用链 → 代理使用边界。

### M15 Spring Boot自动配置与Import机制

归属：`2.框架与组件/1.Spring`。批次：第二批。

来源：

- [Spring注解Import](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#spring-import>)
- [Springboot自动配置](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#auto-configuration>)

章节顺序：Import入口 → 配置类导入 → 自动配置加载流程 → 条件与扩展；配置文件读取顺序独立保留并建立链接。

### M16 Maven仓库与版本更新机制

归属：`6.研发工具/2.Maven`。批次：第一批。

来源：

- [Maven仓库类型](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-29-1>)
- [Maven仓库更新策略](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-33-1>)
- [打包后-JAR包名为时间戳orSNAPSHOT](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-5-1>)

章节顺序：仓库类型与查找 → SNAPSHOT和Release → 更新策略 → 时间戳命名 → 验证命令。

### M17 Maven依赖管理与解析问题

归属：`6.研发工具/2.Maven`。批次：第一批。

来源：

- [DependencyManagment作用](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-35-1>)
- [Maven依赖协调原则及依赖顺序的影响](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-43-1>)
- [mvn_dependency_tree和assembly不一致](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-22-1>)
- [Maven间接依赖未下载](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-12-1>)

章节顺序：dependencyManagement边界 → 依赖调停 → dependency tree与打包结果 → 缺失依赖案例 → 定位清单；链接到类冲突专题。

### M18 Maven多模块依赖与并行构建

归属：`6.研发工具/2.Maven`。批次：第一批。

来源：

- [Maven并行参数加快编译](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-17-1>)
- [Maven如何处理循环依赖](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-18-1>)
- [Maven查看模块依赖图](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-19-1>)

章节顺序：模块依赖图 → 构建顺序与循环依赖 → 并行构建 → 测量与适用条件。

### M19 Maven源码阅读与调试入门

归属：`6.研发工具/2.Maven`。批次：第一批。

来源：

- [Maven源码-模块说明](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-11-1>)
- [Maven源码-调试方法](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-14-1>)

章节顺序：源码版本 → 模块结构 → 调试入口 → 断点路径 → 主流程和依赖解析文章的阅读顺序。

### M20 时间与时区：JVM、JDBC与MySQL

归属：`1.编程与算法/4.数值与时间`。批次：第二批。

来源：

- [System.currentTimeMillis()与GMT](<../blog/1.编程与算法/4.数值与时间/1.时间与时区：JVM、JDBC与MySQL.md#epoch-time>)
- [时区与时间：Mysql，JDBC，JVM](<../blog/1.编程与算法/4.数值与时间/1.时间与时区：JVM、JDBC与MySQL.md#jdbc-mysql-time>)
- [JDBC的时区调停](<../blog/1.编程与算法/4.数值与时间/1.时间与时区：JVM、JDBC与MySQL.md#timezone-case>)

章节顺序：时间戳与本地时间 → JVM时区 → JDBC转换 → MySQL时间类型 → 完整读写链路 → 配置与验证。

### M21 MySQL执行计划与索引优化

归属：`3.数据库与分布式/1.MySQL`。批次：第二批。

来源：

- [explain](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#explain>)
- [Mysql优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#query-optimization>)
- [Mysql索引优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#index-design>)

章节顺序：优化目标 → explain字段 → 索引选择 → SQL与索引调整 → 前后验证；B+树原理独立保留。

### M22 SQL语义陷阱：LEFT JOIN与NULL

归属：`3.数据库与分布式/1.MySQL`。批次：第二批。

来源：

- [left_join时on后多条件AND](<../blog/3.数据库与分布式/1.MySQL/5.SQL语义：LEFTJOIN与NULL.md#left-join-semantics>)
- [Mysql对Null的判断](<../blog/3.数据库与分布式/1.MySQL/5.SQL语义：LEFTJOIN与NULL.md#null-semantics>)

章节顺序：LEFT JOIN与过滤位置 → ON条件 → NULL语义 → 最小SQL示例与结果对照。

### M23 MySQL事务隔离与MVCC

归属：`3.数据库与分布式/1.MySQL`。批次：第二批。

来源：

- [Mysql事务及其隔离级别](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#transaction-isolation>)
- [MVCC的InnoDB实现](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#innodb-mvcc>)

章节顺序：隔离问题 → 隔离级别 → 一致性读 → MVCC实现 → 实验与适用边界。

### M24 InnoDB锁与死锁分析

归属：`3.数据库与分布式/1.MySQL`。批次：第二批。

来源：

- [Mysql_InnoDB锁](<../blog/3.数据库与分布式/1.MySQL/3.InnoDB锁机制与死锁分析.md#innodb-locks>)
- [InnoDb死锁分析](<../blog/3.数据库与分布式/1.MySQL/3.InnoDB锁机制与死锁分析.md#deadlock-cases>)

章节顺序：锁类型 → 锁定范围 → 死锁案例 → 日志分析 → 避免与恢复。

### M25 Elasticsearch分片、副本与容量规划

归属：`3.数据库与分布式/3.Elasticsearch`。批次：第二批。

来源：

- [ES索引分片数设置原则](<../blog/3.数据库与分布式/3.Elasticsearch/1.Elasticsearch分片、副本与容量规划.md#es-capacity>)
- [ES分片和副本](<../blog/3.数据库与分布式/3.Elasticsearch/1.Elasticsearch分片、副本与容量规划.md#es-shards>)

章节顺序：分片副本职责 → 写入和查询路径 → 分片数量与大小 → 日增长量和保留时间 → 容量估算；注明原有经验的ES版本。

### M26 Git撤销与恢复操作

归属：`6.研发工具/1.Git`。批次：第二批。

来源：

- [Git基础操作之撤销操作](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-1>)
- [检出文件夹时注意事项](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-10-1>)

章节顺序：按撤销对象分类 → amend/reset/revert与文件恢复 → 目录恢复的残留文件案例 → 场景选择表。

### M27 Git分支合并与仓库迁移

归属：`6.研发工具/1.Git`。批次：第二批。

来源：

- [手动合并分支的技巧](<../blog/6.研发工具/1.Git/11.Git仓库迁移与手动整合.md#source-8-1>)
- [合并两个仓库](<../blog/6.研发工具/1.Git/11.Git仓库迁移与手动整合.md#source-13-1>)

章节顺序：选择普通合并或手动迁移 → 公共祖先和差异定位 → 手动合并 → 保留历史的仓库合并 → 验证步骤。

### M28 持续重构：抽象时机、范围与实施顺序

归属：`5.架构与工程实践/2.抽象与重构`。批次：第一批。

来源：

- [尽早抽象和持续重构](<../blog/5.架构与工程实践/2.抽象与重构/1.渐进重构：抽象时机、变更范围与验证.md#abstraction-timing>)
- [替换日志框架过程中对重构的思考](<../blog/5.架构与工程实践/2.抽象与重构/1.渐进重构：抽象时机、变更范围与验证.md#logging-refactoring>)
- [关于重构时信息量的思考](<../blog/5.架构与工程实践/2.抽象与重构/1.渐进重构：抽象时机、变更范围与验证.md#refactoring-scope>)

章节顺序：识别抽象 → 明确不变、修改和废弃部分 → 业务链路与修改范围 → 实施顺序 → 日志框架案例与验证。

### M29 第三方组件适配与依赖隔离

归属：`5.架构与工程实践/2.抽象与重构`。批次：第一批。

来源：

- [第三方组件的中间层](<../blog/5.架构与工程实践/2.抽象与重构/2.第三方组件隔离：薄适配层与依赖剥离.md#thin-adapter>)
- [科学的剥离其他中间件](<../blog/5.架构与工程实践/2.抽象与重构/2.第三方组件隔离：薄适配层与依赖剥离.md#middleware-isolation>)

章节顺序：适配层目标 → API边界 → 多版本兼容 → 可选依赖与启动隔离 → RPC组件案例。

### M30 职责划分：从类到工程模块

归属：`5.架构与工程实践/1.代码设计`。批次：第二批。

来源：

- [从一个pojo类来看单一性原则](<../blog/5.架构与工程实践/1.代码设计/1.单一职责与类型引用：对象转换、类名和包名.md#single-responsibility>)
- [工程命名与职责](<../blog/5.架构与工程实践/1.代码设计/2.模块边界与扩展点：API、Core和实现.md#module-roles>)

章节顺序：单一职责 → 配置与转换分离 → API与实现职责 → 模块命名 → 类与工程两个层面的案例。

### M31 责任链与拦截器的实现细节

归属：`5.架构与工程实践/1.代码设计`。批次：第二批。

来源：

- [拦截器实现的细节](<../blog/5.架构与工程实践/1.代码设计/4.责任链与拦截器：Filter、Interceptor和包装模式.md#custom-interceptor-chain>)
- [从Filter和Interceptor看责任链模式](<../blog/5.架构与工程实践/1.代码设计/4.责任链与拦截器：Filter、Interceptor和包装模式.md#filter-interceptor>)

章节顺序：责任链模型 → Filter与Interceptor源码 → 前后置执行顺序 → 异常处理 → 实现对照。

### M32 容量规划：压测、扩容与缩容

归属：`5.架构与工程实践/5.容量规划`。批次：第一批。

来源：

- [使用CPU百分位作容器缩容的参考指标](<../blog/5.架构与工程实践/5.容量规划/1.容量评估与压测：CPU分位数、扩缩容与模型验证.md#cpu-percentiles>)
- [大促扩容要有数据支撑](<../blog/5.架构与工程实践/5.容量规划/1.容量评估与压测：CPU分位数、扩缩容与模型验证.md#capacity-model>)
- [你的压测结果真的符合预期吗](<../blog/5.架构与工程实践/5.容量规划/1.容量评估与压测：CPU分位数、扩缩容与模型验证.md#load-test-validation>)

章节顺序：指标与SLA → CPU百分位 → 业务峰值与扩容假设 → 压测梯度验证 → 缩容边界 → 案例假设与局限。

### M33 项目规划与目标设定

归属：`7.工作与思考/1.沟通与规划`。批次：第二批。

来源：

- [关于规划](<../blog/7.工作与思考/1.沟通与规划/3.可执行规划：问题、目标与实施路径.md#source-9-1>)
- [关于项目目标](<../blog/7.工作与思考/1.沟通与规划/3.可执行规划：问题、目标与实施路径.md#source-11-1>)

章节顺序：愿景与阶段规划 → 明确问题 → 可执行事项 → 结果指标 → 目标和动作的对应 → 反例。

### M34 Java证书信任链与证书管理

归属：`4.系统网络与安全/5.加密与认证`。批次：第二批。

来源：

- [CA认证的证书为什么还需要手动导入？](<../blog/4.系统网络与安全/5.加密与认证/3.Java证书信任：证书链、cacerts与PKIX排查.md#certificate-chain-case>)
- [cacert证书查看和导入](<../blog/4.系统网络与安全/5.加密与认证/3.Java证书信任：证书链、cacerts与PKIX排查.md#certificate-tools>)

章节顺序：证书链与信任库 → 中间证书缺失案例 → 查看与导入 → 验证步骤 → 工具与JDK版本。

### M35 SSH密钥结构与格式兼容

归属：`4.系统网络与安全/5.加密与认证`。批次：第二批。

来源：

- [非对称密码的私钥包含了公钥信息](<../blog/4.系统网络与安全/5.加密与认证/1.SSH密钥：公钥推导与私钥格式兼容.md#public-key-derivation>)
- [ssh-keygen生成PEM格式密钥](<../blog/4.系统网络与安全/5.加密与认证/1.SSH密钥：公钥推导与私钥格式兼容.md#private-key-format>)

章节顺序：私钥与公钥 → 密钥容器格式 → JSch兼容案例 → 格式转换与验证；保留原有版本条件。

### M36 URI结构、编码与路径语义

归属：`4.系统网络与安全/2.HTTP与网络`。批次：第二批。

来源：

- [URI格式](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#uri-format>)
- [Http_trailing_slashes](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#trailing-slash>)
- [签名验证异常](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#form-encoding-case>)

章节顺序：URI结构 → 解析错误定位 → 尾斜杠 → 表单编码与加号 → 签名源数据差异案例。

### M37 HTTP请求体与消息边界

归属：`4.系统网络与安全/2.HTTP与网络`。批次：第二批。

来源：

- [Http_Content-Length](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#content-length>)
- [Http上传文件的Content-Type格式](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#multipart-case>)

章节顺序：Content-Type与Content-Length各自职责 → 长度不匹配 → multipart boundary → 复现与请求验证。

### M38 DNS解析与HTTP重定向

归属：`4.系统网络与安全/2.HTTP与网络`。批次：第二批。

来源：

- [DNS和URL重定向](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#dns-and-redirect>)
- [对Http响应码“302”的误判](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#redirect-case>)

章节顺序：DNS到IP → HTTP重定向 → 301与302 → 302误判案例 → 如何判断实际跳转链路。

### M39 SFTP连接异常与抓包分析

归属：`4.系统网络与安全/4.文件传输`。批次：第二批。

来源：

- [STFP报错Connection_reset](<../blog/4.系统网络与安全/4.文件传输/2.SFTP连接异常排查：超时与连接重置.md#sftp-reset>)
- [用tcpdump、wireShark分析sftp连接时readtimeout](<../blog/4.系统网络与安全/4.文件传输/2.SFTP连接异常排查：超时与连接重置.md#sftp-timeout>)

章节顺序：连接阶段 → reset案例 → read timeout案例 → SSH握手与抓包证据 → 排查路径；两次故障分别保留。

### M40 sshuttle使用与FTP代理边界

归属：`6.研发工具/4.远程访问`。批次：第二批。

来源：

- [sshuttle使用](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-37-1>)
- [FTP和sshuttle的故事](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-20-1>)

章节顺序：使用场景 → 配置 → FTP工作方式与代理边界 → 案例验证；openfortivpn和通用请求代理继续独立。

### M41 Linux CPU负载与进程信息

归属：`4.系统网络与安全/1.Linux`。批次：第二批。

来源：

- [CPU使用率和负载](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#cpu-and-load>)
- [进程运行信息](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#process-information>)

章节顺序：CPU使用率 → 活跃任务与负载 → 进程环境变量和启动命令 → 从指标定位到进程。

### M42 IO模型：同步异步与阻塞非阻塞

归属：`2.框架与组件/2.Netty`。批次：第二批。

来源：

- [IO](<../blog/2.框架与组件/2.Netty/1.JavaIO模型：同步异步、阻塞非阻塞与NIO.md#java-nio>)
- [同步异步和阻塞非阻塞](<../blog/2.框架与组件/2.Netty/1.JavaIO模型：同步异步、阻塞非阻塞与NIO.md#io-dimensions>)

章节顺序：两个维度的定义 → 常见IO模型 → 系统调用与通知 → Java接口映射 → 示例对照；零拷贝和Netty实现另文保留。

### M43 EL表达式排查：配置匹配与条件分支

归属：`2.框架与组件/5.Camel与表达式`。批次：第二批。

来源：

- [为什么我的EL在测试和线上环境结果不同](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#environment-flow-case>)
- [el中函数调用结果始终为null](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#el-branch-case>)

章节顺序：实际执行的流程和表达式 → 环境配置匹配案例 → 条件分支未执行案例 → 记录实际输入和执行路径。

### M44 Map与共享集合的边界

归属：`1.编程与算法/1.Java基础`。批次：第二批。

来源：

- [Map](<../blog/1.编程与算法/1.Java基础/2.Map的实现与共享集合边界.md#map-internals>)
- [方法返回集合的副本，避免污染](<../blog/1.编程与算法/1.Java基础/2.Map的实现与共享集合边界.md#shared-map-case>)

章节顺序：Map存储结构与put流程 → 可变集合与共享引用 → 返回副本 → 商家函数注册污染案例 → 不可修改视图与副本的区别。

## 数量与覆盖校验

- 原始文章：261篇。
- 合并组：44组，涉及111篇原文，整理为44篇目标文章。
- 保留：147篇；改为导读：1篇；转草稿：1篇；转阅读资料：1篇。
- 按当前映射，正式文章/导读共192篇。这是映射结果，不是减篇数指标；改写时以阅读完整性为准。

| 一级目录 | 目标文章/导读数 |
| --- | ---: |
| 1.编程与算法 | 32 |
| 2.框架与组件 | 36 |
| 3.数据库与分布式 | 27 |
| 4.系统网络与安全 | 21 |
| 5.架构与工程实践 | 18 |
| 6.研发工具 | 34 |
| 7.工作与思考 | 18 |
| 8.读书笔记 | 6 |

## 完整文章去向表

每行对应一篇现有文章，来源链接已更新为当前目录；共享同一目标路径的行属于同一个后续合并组。合并目标路径尚未创建。保留文章去掉编号只为展示目标命名，若影响现有发布地址则保留原标题。

### 原目录：1.TroubleShooting

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [TroubleShooting方法论](<../blog/5.架构与工程实践/6.问题排查方法/1.故障定位方法：复现、变化分析与源码阅读.md#troubleshooting>) | 合并 | M01 | `blog/5.架构与工程实践/6.问题排查方法/问题排查方法：证据、日志与Debug.md` |
| [为什么我的EL在测试和线上环境结果不同](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#environment-flow-case>) | 合并 | M43 | `blog/2.框架与组件/5.Camel与表达式/EL表达式排查：配置匹配与条件分支.md` |
| [fastjson升级不兼容的问题](<../blog/2.框架与组件/7.序列化/1.JSON反序列化：Gson对象构造与Fastjson类型兼容.md#fastjson-compatibility>) | 保留 | — | `blog/2.框架与组件/7.序列化/fastjson升级不兼容的问题.md` |
| [这不是我想要的日志](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-simple-case>) | 合并 | M04 | `blog/2.框架与组件/6.日志/SLF4J：加载、桥接与冲突排查.md` |
| [模糊的异常信息让人蒙圈](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#wrapped-error-case>) | 合并 | M01 | `blog/5.架构与工程实践/6.问题排查方法/问题排查方法：证据、日志与Debug.md` |
| [刚发现的虫子原来很早之前就有了](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#camel-startup-case>) | 保留 | — | `blog/2.框架与组件/5.Camel与表达式/刚发现的虫子原来很早之前就有了.md` |
| [发现冲突，解决冲突](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#duplicate-class-case>) | 合并 | M02 | `blog/1.编程与算法/3.JVM/Java类冲突：原理、定位与案例.md` |
| [小心JS中数字精度损失](<../blog/1.编程与算法/4.数值与时间/2.数值精度与类型转换：Java、EL与JavaScript.md#javascript-integer-case>) | 合并 | M07 | `blog/1.编程与算法/4.数值与时间/数值精度陷阱：Java、EL与JavaScript.md` |
| [STFP报错Connection_reset](<../blog/4.系统网络与安全/4.文件传输/2.SFTP连接异常排查：超时与连接重置.md#sftp-reset>) | 合并 | M39 | `blog/4.系统网络与安全/4.文件传输/SFTP连接异常与抓包分析.md` |
| [返回值里藏着异常信息](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#jgit-result-case>) | 合并 | M01 | `blog/5.架构与工程实践/6.问题排查方法/问题排查方法：证据、日志与Debug.md` |
| [看堆栈，勿急躁](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#serialization-stack-case>) | 合并 | M01 | `blog/5.架构与工程实践/6.问题排查方法/问题排查方法：证据、日志与Debug.md` |
| [归约问题定位思路](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#single-jar-case>) | 合并 | M02 | `blog/1.编程与算法/3.JVM/Java类冲突：原理、定位与案例.md` |
| [CA认证的证书为什么还需要手动导入？](<../blog/4.系统网络与安全/5.加密与认证/3.Java证书信任：证书链、cacerts与PKIX排查.md#certificate-chain-case>) | 合并 | M34 | `blog/4.系统网络与安全/5.加密与认证/Java证书信任链与证书管理.md` |
| [Http上传文件的Content-Type格式](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#multipart-case>) | 合并 | M37 | `blog/4.系统网络与安全/2.HTTP与网络/HTTP请求体与消息边界.md` |
| [nginx反向代理自调用时小心Header里的host](<../blog/4.系统网络与安全/3.Nginx/2.Nginx虚拟主机路由：Host复制导致404.md#nginx-host-case>) | 保留 | — | `blog/4.系统网络与安全/3.Nginx/nginx反向代理自调用时小心Header里的host.md` |
| [Webmethod的IS加入Cluster异常](<../blog/3.数据库与分布式/5.分布式原理/6.WebMethods集群连接异常排查.md>) | 保留 | — | `blog/3.数据库与分布式/5.分布式原理/Webmethod的IS加入Cluster异常.md` |
| [proxool的log4j冲突](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#proxool-case>) | 合并 | M04 | `blog/2.框架与组件/6.日志/SLF4J：加载、桥接与冲突排查.md` |
| [el中函数调用结果始终为null](<../blog/2.框架与组件/5.Camel与表达式/2.流程执行异常排查：EL分支、环境配置与Camel启动.md#el-branch-case>) | 合并 | M43 | `blog/2.框架与组件/5.Camel与表达式/EL表达式排查：配置匹配与条件分支.md` |
| [Debug时科学观察变量](<../blog/5.架构与工程实践/6.问题排查方法/2.Debugger观察陷阱：对象当前值与表达式副作用.md#debug-object-state>) | 合并 | M01 | `blog/5.架构与工程实践/6.问题排查方法/问题排查方法：证据、日志与Debug.md` |
| [Debug时加的观察变量影响了debug](<../blog/5.架构与工程实践/6.问题排查方法/2.Debugger观察陷阱：对象当前值与表达式副作用.md#debug-evaluation-effects>) | 合并 | M01 | `blog/5.架构与工程实践/6.问题排查方法/问题排查方法：证据、日志与Debug.md` |
| [ClassNotFound与类加载的全盘委托机制](<../blog/1.编程与算法/3.JVM/1.类加载机制与委托规则.md#class-loading-case>) | 合并 | M03 | `blog/1.编程与算法/3.JVM/类加载机制与委托规则.md` |
| [日志先行，Debug其次](<../blog/5.架构与工程实践/6.问题排查方法/3.异常证据排查：日志、返回值与完整调用链.md#invisible-character-case>) | 合并 | M01 | `blog/5.架构与工程实践/6.问题排查方法/问题排查方法：证据、日志与Debug.md` |
| [对Http响应码“302”的误判](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#redirect-case>) | 合并 | M38 | `blog/4.系统网络与安全/2.HTTP与网络/DNS解析与HTTP重定向.md` |
| [原来是IDE和Rest版本不同步](<../blog/5.架构与工程实践/3.依赖与版本/1.模块版本与发布兼容：依赖约束、分支模型与客户端协同.md#client-server-compatibility>) | 保留 | — | `blog/5.架构与工程实践/3.依赖与版本/原来是IDE和Rest版本不同步.md` |
| [FTP和sshuttle的故事](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-20-1>) | 合并 | M40 | `blog/6.研发工具/4.远程访问/sshuttle使用与FTP代理边界.md` |
| [方法返回集合的副本，避免污染](<../blog/1.编程与算法/1.Java基础/2.Map的实现与共享集合边界.md#shared-map-case>) | 合并 | M44 | `blog/1.编程与算法/1.Java基础/Map与共享集合的边界.md` |
| [签名验证异常](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#form-encoding-case>) | 合并 | M36 | `blog/4.系统网络与安全/2.HTTP与网络/URI结构、编码与路径语义.md` |
| [HttpClient未设置connectTimeout导致线程池耗尽](<../blog/2.框架与组件/4.HttpClient/2.HttpClient超时配置与故障排查.md#thread-exhaustion-case>) | 保留 | — | `blog/2.框架与组件/4.HttpClient/HttpClient未设置connectTimeout导致线程池耗尽.md` |
| [用tcpdump、wireShark分析sftp连接时readtimeout](<../blog/4.系统网络与安全/4.文件传输/2.SFTP连接异常排查：超时与连接重置.md#sftp-timeout>) | 合并 | M39 | `blog/4.系统网络与安全/4.文件传输/SFTP连接异常与抓包分析.md` |
| [MQ积压2亿了](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#backlog-case>) | 合并 | M06 | `blog/3.数据库与分布式/4.消息队列/MQ积压与消费速率异常排查.md` |
| [MQ消费出现陡增和断崖](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#offset-case>) | 合并 | M06 | `blog/3.数据库与分布式/4.消息队列/MQ积压与消费速率异常排查.md` |
| [抓包分析http请求超时](<../blog/2.框架与组件/4.HttpClient/2.HttpClient超时配置与故障排查.md#network-timeout-case>) | 保留 | — | `blog/2.框架与组件/4.HttpClient/抓包分析http请求超时.md` |
| [CPU飚高排查](<../blog/1.编程与算法/3.JVM/10.CPU飙高排查：从GC线程到日志冲突.md>) | 保留 | — | `blog/1.编程与算法/3.JVM/CPU飚高排查.md` |
| [commons-io依赖冲突](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#commons-io-case>) | 合并 | M02 | `blog/1.编程与算法/3.JVM/Java类冲突：原理、定位与案例.md` |
| [wsdl获取逻辑修改事故的复盘](<../blog/5.架构与工程实践/2.抽象与重构/3.WSDL地址选择事故：兼容性与监控职责.md#wsdl-incident>) | 保留 | — | `blog/5.架构与工程实践/2.抽象与重构/wsdl获取逻辑修改事故的复盘.md` |
| [Maven间接依赖未下载](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-12-1>) | 合并 | M17 | `blog/6.研发工具/2.Maven/Maven依赖管理与解析问题.md` |
| [内存飚高排查（一）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#mail-scan-case>) | 合并 | M05 | `blog/1.编程与算法/3.JVM/Java内存异常排查：四个案例.md` |
| [内存飚高排查（二）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#async-log-case>) | 合并 | M05 | `blog/1.编程与算法/3.JVM/Java内存异常排查：四个案例.md` |
| [内存飚高排查（三）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#finalizer-case>) | 合并 | M05 | `blog/1.编程与算法/3.JVM/Java内存异常排查：四个案例.md` |
| [内存飚高排查（四）](<../blog/1.编程与算法/3.JVM/11.Java内存异常排查：四个案例.md#ftp-retention-case>) | 合并 | M05 | `blog/1.编程与算法/3.JVM/Java内存异常排查：四个案例.md` |
| [单元测试才是绩效的保命符](<../blog/2.框架与组件/8.测试/1.单元测试、断言与CSV回归案例.md#csv-regression-case>) | 合并 | M11 | `blog/2.框架与组件/8.测试/单元测试：断言、边界与回归案例.md` |
| [el表达式与BigDecimal](<../blog/1.编程与算法/4.数值与时间/2.数值精度与类型转换：Java、EL与JavaScript.md#el-division-case>) | 合并 | M07 | `blog/1.编程与算法/4.数值与时间/数值精度陷阱：Java、EL与JavaScript.md` |
| [因浮点精度损失了1分钱](<../blog/1.编程与算法/4.数值与时间/2.数值精度与类型转换：Java、EL与JavaScript.md#money-precision-case>) | 合并 | M07 | `blog/1.编程与算法/4.数值与时间/数值精度陷阱：Java、EL与JavaScript.md` |

### 原目录：2.Golang

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [go包和模块](<../blog/1.编程与算法/5.Go/1.Go包、模块与依赖管理.md#go-packages-modules>) | 合并 | M12 | `blog/1.编程与算法/5.Go/Go包、模块与依赖管理.md` |
| [共享变量](<../blog/1.编程与算法/5.Go/2.Go配置与参数传递：编译注入、命令行和环境变量.md>) | 保留 | — | `blog/1.编程与算法/5.Go/共享变量.md` |
| [依赖树查看](<../blog/1.编程与算法/5.Go/1.Go包、模块与依赖管理.md#go-dependency-tools>) | 合并 | M12 | `blog/1.编程与算法/5.Go/Go包、模块与依赖管理.md` |

### 原目录：3.Java

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [包冲突](<../blog/1.编程与算法/3.JVM/4.Java类冲突：原理、定位与案例.md#class-conflict-principles>) | 合并 | M02 | `blog/1.编程与算法/3.JVM/Java类冲突：原理、定位与案例.md` |
| [String](<../blog/1.编程与算法/1.Java基础/1.Java字符串与文本处理.md#string-operations>) | 合并 | M10 | `blog/1.编程与算法/1.Java基础/字符串编码、转义与BOM.md` |
| [Map](<../blog/1.编程与算法/1.Java基础/2.Map的实现与共享集合边界.md#map-internals>) | 合并 | M44 | `blog/1.编程与算法/1.Java基础/Map与共享集合的边界.md` |
| [断言](<../blog/2.框架与组件/8.测试/1.单元测试、断言与CSV回归案例.md#assertions>) | 合并 | M11 | `blog/2.框架与组件/8.测试/单元测试：断言、边界与回归案例.md` |
| [工厂类中使用ThreadLocal的陷阱](<../blog/1.编程与算法/2.Java并发/7.ThreadLocal：线程隔离、工厂误用与内存泄漏.md#thread-local-factory>) | 合并 | M08 | `blog/1.编程与算法/2.Java并发/ThreadLocal的使用陷阱与内存泄漏.md` |
| [误用BlockingQueue方法导致日志丢失](<../blog/1.编程与算法/2.Java并发/8.BlockingQueue方法语义与异步日志丢失.md>) | 保留 | — | `blog/1.编程与算法/2.Java并发/误用BlockingQueue方法导致日志丢失.md` |
| [SLF4J日志框架](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-usage>) | 合并 | M04 | `blog/2.框架与组件/6.日志/SLF4J：加载、桥接与冲突排查.md` |
| [System.currentTimeMillis()与GMT](<../blog/1.编程与算法/4.数值与时间/1.时间与时区：JVM、JDBC与MySQL.md#epoch-time>) | 合并 | M20 | `blog/1.编程与算法/4.数值与时间/时间与时区：JVM、JDBC与MySQL.md` |
| [StringEscapeUtils](<../blog/1.编程与算法/1.Java基础/1.Java字符串与文本处理.md#string-escaping>) | 合并 | M10 | `blog/1.编程与算法/1.Java基础/字符串编码、转义与BOM.md` |
| [文件正确写入bom](<../blog/1.编程与算法/1.Java基础/1.Java字符串与文本处理.md#text-bom>) | 合并 | M10 | `blog/1.编程与算法/1.Java基础/字符串编码、转义与BOM.md` |
| [echo无法清空日志](<../blog/4.系统网络与安全/1.Linux/4.日志截断后大小恢复：RandomAccessFile案例.md#log-truncation>) | 保留 | — | `blog/4.系统网络与安全/1.Linux/echo无法清空日志.md` |
| [Gson如何实例化类](<../blog/2.框架与组件/7.序列化/1.JSON反序列化：Gson对象构造与Fastjson类型兼容.md#gson-construction>) | 保留 | — | `blog/2.框架与组件/7.序列化/Gson如何实例化类.md` |
| [Java异常堆栈丢失仅剩一行](<../blog/1.编程与算法/3.JVM/8.JVM执行与优化：字节码、JIT与FastThrow.md#fast-throw-case>) | 保留 | — | `blog/1.编程与算法/3.JVM/Java异常堆栈丢失仅剩一行.md` |
| [SFTP和FTPS，HTTPS](<../blog/4.系统网络与安全/4.文件传输/1.SFTP、FTPS与HTTPS：协议与客户端选择.md#transfer-protocols>) | 保留 | — | `blog/4.系统网络与安全/5.加密与认证/SFTP和FTPS，HTTPS.md` |
| [使用hsdb查看运行时类](<../blog/1.编程与算法/3.JVM/9.JVM运行参数与诊断工具.md#hsdb>) | 合并 | M09 | `blog/1.编程与算法/3.JVM/JVM运行参数与诊断工具.md` |
| [ServiceLoader](<../blog/1.编程与算法/1.Java基础/3.JavaSPI与ServiceLoader加载机制.md>) | 保留 | — | `blog/1.编程与算法/1.Java基础/ServiceLoader.md` |
| [JMM](<../blog/1.编程与算法/2.Java并发/2.Java内存模型.md>) | 保留 | — | `blog/1.编程与算法/2.Java并发/JMM.md` |
| [CPU内存模型和LOCK指令](<../blog/1.编程与算法/2.Java并发/1.CPU内存模型与LOCK指令.md>) | 保留 | — | `blog/1.编程与算法/2.Java并发/CPU内存模型和LOCK指令.md` |
| [volatile](<../blog/1.编程与算法/2.Java并发/3.volatile原理与使用边界.md>) | 保留 | — | `blog/1.编程与算法/2.Java并发/volatile.md` |
| [synchronized](<../blog/1.编程与算法/2.Java并发/4.synchronized原理与实现.md>) | 保留 | — | `blog/1.编程与算法/2.Java并发/synchronized.md` |
| [AQS及其实现](<../blog/1.编程与算法/2.Java并发/5.AQS与线程同步实践.md#aqs-internals>) | 保留 | — | `blog/1.编程与算法/2.Java并发/AQS及其实现.md` |
| [线程池剖析](<../blog/1.编程与算法/2.Java并发/6.Java线程池、任务调度与FutureTask应用.md#thread-pool>) | 保留 | — | `blog/1.编程与算法/2.Java并发/线程池剖析.md` |
| [ThreadLocal内存泄漏](<../blog/1.编程与算法/2.Java并发/7.ThreadLocal：线程隔离、工厂误用与内存泄漏.md#thread-local-lifetime>) | 合并 | M08 | `blog/1.编程与算法/2.Java并发/ThreadLocal的使用陷阱与内存泄漏.md` |
| [线程同步](<../blog/1.编程与算法/2.Java并发/5.AQS与线程同步实践.md#condition-example>) | 保留 | — | `blog/1.编程与算法/2.Java并发/线程同步.md` |
| [FutureTask构建高效缓存](<../blog/1.编程与算法/2.Java并发/6.Java线程池、任务调度与FutureTask应用.md#future-cache>) | 保留 | — | `blog/1.编程与算法/2.Java并发/FutureTask构建高效缓存.md` |
| [类加载机制](<../blog/1.编程与算法/3.JVM/1.类加载机制与委托规则.md#class-loading>) | 合并 | M03 | `blog/1.编程与算法/3.JVM/类加载机制与委托规则.md` |
| [Java运行时内存区域](<../blog/1.编程与算法/3.JVM/5.JVM运行时内存与对象布局.md>) | 保留 | — | `blog/1.编程与算法/3.JVM/Java运行时内存区域.md` |
| [垃圾回收](<../blog/1.编程与算法/3.JVM/6.垃圾回收原理.md>) | 保留 | — | `blog/1.编程与算法/3.JVM/垃圾回收.md` |
| [垃圾回收器](<../blog/1.编程与算法/3.JVM/7.垃圾收集器与适用场景.md>) | 保留 | — | `blog/1.编程与算法/3.JVM/垃圾回收器.md` |
| [JDK自带的性能监控工具](<../blog/1.编程与算法/3.JVM/9.JVM运行参数与诊断工具.md#jdk-tools>) | 合并 | M09 | `blog/1.编程与算法/3.JVM/JVM运行参数与诊断工具.md` |
| [字节码解释器和JIT](<../blog/1.编程与算法/3.JVM/8.JVM执行与优化：字节码、JIT与FastThrow.md#execution-mechanisms>) | 保留 | — | `blog/1.编程与算法/3.JVM/字节码解释器和JIT.md` |
| [JVM运行参数](<../blog/1.编程与算法/3.JVM/9.JVM运行参数与诊断工具.md#jvm-flags>) | 合并 | M09 | `blog/1.编程与算法/3.JVM/JVM运行参数与诊断工具.md` |
| [SpringIOC](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#spring-container>) | 合并 | M13 | `blog/2.框架与组件/1.Spring/Spring容器与循环依赖.md` |
| [Spring循环依赖](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#circular-dependencies>) | 合并 | M13 | `blog/2.框架与组件/1.Spring/Spring容器与循环依赖.md` |
| [SpingAop](<../blog/2.框架与组件/1.Spring/2.SpringAOP与代理机制.md#spring-aop>) | 合并 | M14 | `blog/2.框架与组件/1.Spring/Spring AOP与代理机制.md` |
| [Spring事务](<../blog/2.框架与组件/1.Spring/3.Spring事务：代理、回滚与嵌套调用.md>) | 保留 | — | `blog/2.框架与组件/1.Spring/Spring事务.md` |
| [SpingAopProxy](<../blog/2.框架与组件/1.Spring/2.SpringAOP与代理机制.md#aop-proxies>) | 合并 | M14 | `blog/2.框架与组件/1.Spring/Spring AOP与代理机制.md` |
| [Spring注解Import](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#spring-import>) | 合并 | M15 | `blog/2.框架与组件/1.Spring/Spring Boot自动配置与Import机制.md` |
| [Spring集成第三方组件-JSF](<../blog/2.框架与组件/1.Spring/5.Spring第三方组件集成：JSF、MyBatis与自定义组件.md#jsf-integration>) | 保留 | — | `blog/2.框架与组件/1.Spring/Spring集成第三方组件-JSF.md` |
| [Spring集成第三方组件-Mybatis](<../blog/2.框架与组件/1.Spring/5.Spring第三方组件集成：JSF、MyBatis与自定义组件.md#mybatis-integration>) | 保留 | — | `blog/2.框架与组件/1.Spring/Spring集成第三方组件-Mybatis.md` |
| [Spring集成示例组件实战](<../blog/2.框架与组件/1.Spring/5.Spring第三方组件集成：JSF、MyBatis与自定义组件.md#custom-integration>) | 保留 | — | `blog/2.框架与组件/1.Spring/Spring集成示例组件实战.md` |
| [Springboot配置文件读取顺序](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#configuration-loading>) | 保留 | — | `blog/2.框架与组件/1.Spring/Springboot配置文件读取顺序.md` |
| [扩展接口SmartInitializingSingleton](<../blog/2.框架与组件/1.Spring/1.Spring容器启动、Bean生命周期与循环依赖.md#smart-singleton>) | 保留 | — | `blog/2.框架与组件/1.Spring/扩展接口SmartInitializingSingleton.md` |
| [Springboot自动配置](<../blog/2.框架与组件/1.Spring/4.SpringBoot启动：配置读取、Import与自动配置.md#auto-configuration>) | 合并 | M15 | `blog/2.框架与组件/1.Spring/Spring Boot自动配置与Import机制.md` |
| [mvn_clean_deploy出错](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-3-1>) | 保留 | — | `blog/6.研发工具/2.Maven/mvn_clean_deploy出错.md` |
| [mvn_dependency_tree和assembly不一致](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-22-1>) | 合并 | M17 | `blog/6.研发工具/2.Maven/Maven依赖管理与解析问题.md` |
| [maven插件的依赖的查找顺序](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-26-1>) | 保留 | — | `blog/6.研发工具/2.Maven/maven插件的依赖的查找顺序.md` |
| [Maven仓库类型](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-29-1>) | 合并 | M16 | `blog/6.研发工具/2.Maven/Maven仓库与版本更新机制.md` |
| [Maven仓库更新策略](<../blog/6.研发工具/2.Maven/1.Maven仓库：下载、更新与发布.md#source-33-1>) | 合并 | M16 | `blog/6.研发工具/2.Maven/Maven仓库与版本更新机制.md` |
| [DependencyManagment作用](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-35-1>) | 合并 | M17 | `blog/6.研发工具/2.Maven/Maven依赖管理与解析问题.md` |
| [Maven属性替换](<../blog/6.研发工具/2.Maven/3.EffectivePOM与依赖解析：继承、属性和Resolver.md#source-38-1>) | 保留 | — | `blog/6.研发工具/2.Maven/Maven属性替换.md` |
| [Maven常用命令](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-42-1>) | 保留 | — | `blog/6.研发工具/2.Maven/Maven常用命令.md` |
| [Maven依赖协调原则及依赖顺序的影响](<../blog/6.研发工具/2.Maven/2.Maven依赖管理：版本调停与缺失依赖排查.md#source-43-1>) | 合并 | M17 | `blog/6.研发工具/2.Maven/Maven依赖管理与解析问题.md` |
| [打包后-JAR包名为时间戳orSNAPSHOT](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-5-1>) | 合并 | M16 | `blog/6.研发工具/2.Maven/Maven仓库与版本更新机制.md` |
| [Maven生命周期和插件MOJO](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-7-1>) | 保留 | — | `blog/6.研发工具/2.Maven/Maven生命周期和插件MOJO.md` |
| [Maven分类classifier使用](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-9-1>) | 保留 | — | `blog/6.研发工具/2.Maven/Maven分类classifier使用.md` |
| [Maven源码-模块说明](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-11-1>) | 合并 | M19 | `blog/6.研发工具/2.Maven/Maven源码阅读与调试入门.md` |
| [Maven源码-调试方法](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-14-1>) | 合并 | M19 | `blog/6.研发工具/2.Maven/Maven源码阅读与调试入门.md` |
| [Maven源码-主流程](<../blog/6.研发工具/2.Maven/4.Maven执行流程：源码模块、生命周期与Mojo.md#source-15-1>) | 保留 | — | `blog/6.研发工具/2.Maven/Maven源码-主流程.md` |
| [Maven源码-依赖解析](<../blog/6.研发工具/2.Maven/3.EffectivePOM与依赖解析：继承、属性和Resolver.md#source-16-1>) | 保留 | — | `blog/6.研发工具/2.Maven/Maven源码-依赖解析.md` |
| [Maven并行参数加快编译](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-17-1>) | 合并 | M18 | `blog/6.研发工具/2.Maven/Maven多模块依赖与并行构建.md` |
| [Maven如何处理循环依赖](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-18-1>) | 合并 | M18 | `blog/6.研发工具/2.Maven/Maven多模块依赖与并行构建.md` |
| [Maven查看模块依赖图](<../blog/6.研发工具/2.Maven/6.Maven构建操作：命令、并行与模块依赖图.md#source-19-1>) | 合并 | M18 | `blog/6.研发工具/2.Maven/Maven多模块依赖与并行构建.md` |
| [Maven3.x兼容笔记](<../blog/6.研发工具/2.Maven/5.Maven构件打包：classifier、Assembly与SNAPSHOT命名.md#source-24-1>) | 保留 | — | `blog/6.研发工具/2.Maven/Maven3.x兼容笔记.md` |
| [IO](<../blog/2.框架与组件/2.Netty/1.JavaIO模型：同步异步、阻塞非阻塞与NIO.md#java-nio>) | 合并 | M42 | `blog/2.框架与组件/2.Netty/IO模型：同步异步与阻塞非阻塞.md` |
| [零拷贝](<../blog/2.框架与组件/2.Netty/2.零拷贝：操作系统、Java缓冲区与组件实践.md>) | 保留 | — | `blog/2.框架与组件/2.Netty/零拷贝.md` |
| [Netty聊天室Demo](<../blog/2.框架与组件/2.Netty/5.Netty聊天室：编解码与处理器链实践.md>) | 保留 | — | `blog/2.框架与组件/2.Netty/Netty聊天室Demo.md` |
| [Netty核心组件源码分析](<../blog/2.框架与组件/2.Netty/4.Netty核心组件与高性能实现.md#netty-components>) | 保留 | — | `blog/2.框架与组件/2.Netty/Netty核心组件源码分析.md` |
| [Netty高性能分析](<../blog/2.框架与组件/2.Netty/4.Netty核心组件与高性能实现.md#netty-performance>) | 保留 | — | `blog/2.框架与组件/2.Netty/Netty高性能分析.md` |
| [Scalable_IO_in_Java](<../blog/2.框架与组件/2.Netty/3.ScalableIOinJava：Reactor设计译文.md>) | 保留 | — | `blog/2.框架与组件/2.Netty/Scalable_IO_in_Java.md` |
| [Dubbo速览](<../blog/2.框架与组件/3.RPC与Dubbo/1.Dubbo架构与服务调用链.md#dubbo-architecture>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/Dubbo速览.md` |
| [Dubbo扩展点](<../blog/2.框架与组件/3.RPC与Dubbo/2.DubboSPI与扩展点加载.md>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/Dubbo扩展点.md` |
| [Dubbo服务发布源码分析](<../blog/2.框架与组件/3.RPC与Dubbo/3.Dubbo服务发布源码分析.md>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/Dubbo服务发布源码分析.md` |
| [Dubbo服务引入源码分析](<../blog/2.框架与组件/3.RPC与Dubbo/4.Dubbo服务引入源码分析.md>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/Dubbo服务引入源码分析.md` |
| [Dubbo服务调用源码分析](<../blog/2.框架与组件/3.RPC与Dubbo/1.Dubbo架构与服务调用链.md#dubbo-invocation-chains>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/Dubbo服务调用源码分析.md` |
| [RPC服务线程池大小及集群规模评估](<../blog/2.框架与组件/3.RPC与Dubbo/6.RPC线程池与集群容量评估.md>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/RPC服务线程池大小及集群规模评估.md` |
| [关于Dubbo的重试机制](<../blog/2.框架与组件/3.RPC与Dubbo/5.Dubbo超时与重试机制.md>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/关于Dubbo的重试机制.md` |
| [使用msgpack实体增加字段序列异常](<../blog/2.框架与组件/7.序列化/2.MessagePack字段变更与兼容性排查.md>) | 保留 | — | `blog/2.框架与组件/3.RPC与Dubbo/使用msgpack实体增加字段序列异常.md` |
| [看源码的姿势](<../blog/5.架构与工程实践/6.问题排查方法/1.故障定位方法：复现、变化分析与源码阅读.md#source-reading>) | 保留 | — | `blog/5.架构与工程实践/6.问题排查方法/看源码的姿势.md` |
| [while(true)和for(;;)分析](<../blog/1.编程与算法/3.JVM/8.JVM执行与优化：字节码、JIT与FastThrow.md#loop-bytecode>) | 保留 | — | `blog/1.编程与算法/1.Java基础/while(true)和for(;;)分析.md` |
| [Junit源码分析](<../blog/2.框架与组件/8.测试/2.JUnit4测试实例与执行流程源码分析.md>) | 保留 | — | `blog/2.框架与组件/8.测试/Junit源码分析.md` |
| [URLClassPath源码分析](<../blog/1.编程与算法/3.JVM/2.URLClassLoader与URLClassPath源码分析.md>) | 保留 | — | `blog/1.编程与算法/3.JVM/URLClassPath源码分析.md` |
| [Tomcat类加载器](<../blog/1.编程与算法/3.JVM/3.Tomcat类加载器与应用隔离.md>) | 保留 | — | `blog/1.编程与算法/3.JVM/Tomcat类加载器.md` |
| [slf4j加载实现](<../blog/2.框架与组件/6.日志/1.SLF4J加载、桥接与日志冲突排查.md#slf4j-binding>) | 合并 | M04 | `blog/2.框架与组件/6.日志/SLF4J：加载、桥接与冲突排查.md` |
| [Camel的Exchange分析](<../blog/2.框架与组件/5.Camel与表达式/1.CamelExchange与消息流转.md>) | 保留 | — | `blog/2.框架与组件/5.Camel与表达式/Camel的Exchange分析.md` |
| [HttpClient（一）连接池](<../blog/2.框架与组件/4.HttpClient/1.HttpClient结构、连接池与连接获取.md#connection-pool-config>) | 保留 | — | `blog/2.框架与组件/4.HttpClient/HttpClient（一）连接池.md` |
| [HttpClient（二）结构](<../blog/2.框架与组件/4.HttpClient/1.HttpClient结构、连接池与连接获取.md#httpclient-structure>) | 保留 | — | `blog/2.框架与组件/4.HttpClient/HttpClient（二）结构.md` |
| [HttpClient（三）连接池获取连接](<../blog/2.框架与组件/4.HttpClient/1.HttpClient结构、连接池与连接获取.md#connection-acquisition>) | 保留 | — | `blog/2.框架与组件/4.HttpClient/HttpClient（三）连接池获取连接.md` |

### 原目录：4.Mysql

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [时区与时间：Mysql，JDBC，JVM](<../blog/1.编程与算法/4.数值与时间/1.时间与时区：JVM、JDBC与MySQL.md#jdbc-mysql-time>) | 合并 | M20 | `blog/1.编程与算法/4.数值与时间/时间与时区：JVM、JDBC与MySQL.md` |
| [MySql和B+树](<../blog/3.数据库与分布式/1.MySQL/1.MySQL索引结构与B+树.md>) | 保留 | — | `blog/3.数据库与分布式/1.MySQL/MySql和B+树.md` |
| [Mysql_InnoDB锁](<../blog/3.数据库与分布式/1.MySQL/3.InnoDB锁机制与死锁分析.md#innodb-locks>) | 合并 | M24 | `blog/3.数据库与分布式/1.MySQL/InnoDB锁与死锁分析.md` |
| [Mysql事务及其隔离级别](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#transaction-isolation>) | 合并 | M23 | `blog/3.数据库与分布式/1.MySQL/MySQL事务隔离与MVCC.md` |
| [MVCC的InnoDB实现](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#innodb-mvcc>) | 合并 | M23 | `blog/3.数据库与分布式/1.MySQL/MySQL事务隔离与MVCC.md` |
| [explain](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#explain>) | 合并 | M21 | `blog/3.数据库与分布式/1.MySQL/MySQL执行计划与索引优化.md` |
| [Mysql优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#query-optimization>) | 合并 | M21 | `blog/3.数据库与分布式/1.MySQL/MySQL执行计划与索引优化.md` |
| [InnoDb死锁分析](<../blog/3.数据库与分布式/1.MySQL/3.InnoDB锁机制与死锁分析.md#deadlock-cases>) | 合并 | M24 | `blog/3.数据库与分布式/1.MySQL/InnoDB锁与死锁分析.md` |
| [MySQL_Workbench常用操作](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#workbench-transactions>) | 保留 | — | `blog/3.数据库与分布式/1.MySQL/MySQL_Workbench常用操作.md` |
| [left_join时on后多条件AND](<../blog/3.数据库与分布式/1.MySQL/5.SQL语义：LEFTJOIN与NULL.md#left-join-semantics>) | 合并 | M22 | `blog/3.数据库与分布式/1.MySQL/SQL语义陷阱：LEFT JOIN与NULL.md` |
| [Mysql索引优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#index-design>) | 合并 | M21 | `blog/3.数据库与分布式/1.MySQL/MySQL执行计划与索引优化.md` |
| [Mysql对Null的判断](<../blog/3.数据库与分布式/1.MySQL/5.SQL语义：LEFTJOIN与NULL.md#null-semantics>) | 合并 | M22 | `blog/3.数据库与分布式/1.MySQL/SQL语义陷阱：LEFT JOIN与NULL.md` |
| [JDBC的时区调停](<../blog/1.编程与算法/4.数值与时间/1.时间与时区：JVM、JDBC与MySQL.md#timezone-case>) | 合并 | M20 | `blog/1.编程与算法/4.数值与时间/时间与时区：JVM、JDBC与MySQL.md` |
| [分库分表](<../blog/3.数据库与分布式/1.MySQL/6.分库分表：拆分策略与适用场景.md>) | 保留 | — | `blog/3.数据库与分布式/1.MySQL/分库分表.md` |
| [Mysql如何保证数据不丢失](<../blog/3.数据库与分布式/1.MySQL/7.MySQL日志、提交与数据可靠性.md>) | 保留 | — | `blog/3.数据库与分布式/1.MySQL/Mysql如何保证数据不丢失.md` |

### 原目录：5.Git

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [Git分享](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-1-1>) | 改为导读 | — | `blog/6.研发工具/1.Git/Git系列导读与分享.md` |
| [VCS简介](<../blog/6.研发工具/1.Git/1.版本控制与Git快照模型.md#source-2-1>) | 保留 | — | `blog/6.研发工具/1.Git/VCS简介.md` |
| [Git配置](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-21-1>) | 保留 | — | `blog/6.研发工具/1.Git/Git配置.md` |
| [Git内部原理](<../blog/6.研发工具/1.Git/4.Git暂存区与仓库结构：index和底层命令.md#source-25-1>) | 保留 | — | `blog/6.研发工具/1.Git/Git内部原理.md` |
| [Git标签和分支](<../blog/6.研发工具/1.Git/5.Git对象与引用：内容寻址、提交图和标签.md#source-28-1>) | 保留 | — | `blog/6.研发工具/1.Git/Git标签和分支.md` |
| [Git基础操作之正常提交](<../blog/6.研发工具/1.Git/3.Git日常提交与差异查看.md#source-32-1>) | 保留 | — | `blog/6.研发工具/1.Git/Git基础操作之正常提交.md` |
| [Git基础操作之撤销操作](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-36-1>) | 合并 | M26 | `blog/6.研发工具/1.Git/Git撤销与恢复操作.md` |
| [git工作流](<../blog/6.研发工具/1.Git/9.Git工作流与提交规范.md#source-39-1>) | 保留 | — | `blog/6.研发工具/1.Git/git工作流.md` |
| [Git补充内容](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-41-1>) | 保留 | — | `blog/6.研发工具/1.Git/Git补充内容.md` |
| [常见问题](<../blog/6.研发工具/1.Git/2.Git配置与远程协作：忽略规则、认证与refspec.md#source-44-1>) | 保留 | — | `blog/6.研发工具/1.Git/常见问题.md` |
| [查看文件变更](<../blog/6.研发工具/1.Git/10.Git历史排查与仓库维护.md#source-6-1>) | 保留 | — | `blog/6.研发工具/1.Git/查看文件变更.md` |
| [手动合并分支的技巧](<../blog/6.研发工具/1.Git/11.Git仓库迁移与手动整合.md#source-8-1>) | 合并 | M27 | `blog/6.研发工具/1.Git/Git分支合并与仓库迁移.md` |
| [检出文件夹时注意事项](<../blog/6.研发工具/1.Git/7.Git撤销与历史恢复：reset、revert和reflog.md#source-10-1>) | 合并 | M26 | `blog/6.研发工具/1.Git/Git撤销与恢复操作.md` |
| [合并两个仓库](<../blog/6.研发工具/1.Git/11.Git仓库迁移与手动整合.md#source-13-1>) | 合并 | M27 | `blog/6.研发工具/1.Git/Git分支合并与仓库迁移.md` |

### 原目录：6.Linux

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [CPU使用率和负载](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#cpu-and-load>) | 合并 | M41 | `blog/4.系统网络与安全/1.Linux/Linux CPU负载与进程信息.md` |
| [Debian包管理](<../blog/4.系统网络与安全/1.Linux/2.Debian包管理与仓库签名验证.md#debian-packages>) | 保留 | — | `blog/4.系统网络与安全/1.Linux/Debian包管理.md` |
| [同步异步和阻塞非阻塞](<../blog/2.框架与组件/2.Netty/1.JavaIO模型：同步异步、阻塞非阻塞与NIO.md#io-dimensions>) | 合并 | M42 | `blog/2.框架与组件/2.Netty/IO模型：同步异步与阻塞非阻塞.md` |
| [User_vs_Kernel](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#threads-and-modes>) | 保留 | — | `blog/4.系统网络与安全/1.Linux/User_vs_Kernel.md` |
| [Vim笔记](<../blog/6.研发工具/3.开发环境/5.Vim编辑：导航、寄存器、窗口与撤销树.md#source-34-1>) | 保留 | — | `blog/6.研发工具/3.开发环境/Vim笔记.md` |
| [OOM_Killer](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#oom-killer>) | 保留 | — | `blog/4.系统网络与安全/1.Linux/OOM_Killer.md` |
| [进程运行信息](<../blog/4.系统网络与安全/1.Linux/1.Linux进程与资源排查：线程、CPU负载与OOM.md#process-information>) | 合并 | M41 | `blog/4.系统网络与安全/1.Linux/Linux CPU负载与进程信息.md` |
| [shell脚本编写](<../blog/4.系统网络与安全/1.Linux/3.Bash脚本：参数、文本处理与错误判断.md#bash-scripting>) | 保留 | — | `blog/4.系统网络与安全/1.Linux/shell脚本编写.md` |

### 原目录：7.分布式中间件

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [分布式网络及共识协议](<../blog/3.数据库与分布式/5.分布式原理/1.分布式网络与共识基础.md>) | 保留 | — | `blog/3.数据库与分布式/5.分布式原理/分布式网络及共识协议.md` |
| [常见分布式中间件的共识协议](<../blog/3.数据库与分布式/5.分布式原理/2.分布式中间件的一致性、复制与持久化.md#replication-consistency>) | 保留 | — | `blog/3.数据库与分布式/5.分布式原理/常见分布式中间件的共识协议.md` |
| [落盘机制](<../blog/3.数据库与分布式/5.分布式原理/2.分布式中间件的一致性、复制与持久化.md#storage-durability>) | 保留 | — | `blog/3.数据库与分布式/5.分布式原理/落盘机制.md` |
| [ES索引分片数设置原则](<../blog/3.数据库与分布式/3.Elasticsearch/1.Elasticsearch分片、副本与容量规划.md#es-capacity>) | 合并 | M25 | `blog/3.数据库与分布式/3.Elasticsearch/Elasticsearch分片、副本与容量规划.md` |
| [ES倒排索引](<../blog/3.数据库与分布式/3.Elasticsearch/2.Elasticsearch检索与更新：倒排索引、分页与并发控制.md#inverted-index>) | 保留 | — | `blog/3.数据库与分布式/3.Elasticsearch/ES倒排索引.md` |
| [ES的乐观锁](<../blog/3.数据库与分布式/3.Elasticsearch/2.Elasticsearch检索与更新：倒排索引、分页与并发控制.md#es-concurrency>) | 保留 | — | `blog/3.数据库与分布式/3.Elasticsearch/ES的乐观锁.md` |
| [ES分片和副本](<../blog/3.数据库与分布式/3.Elasticsearch/1.Elasticsearch分片、副本与容量规划.md#es-shards>) | 合并 | M25 | `blog/3.数据库与分布式/3.Elasticsearch/Elasticsearch分片、副本与容量规划.md` |
| [ES脑裂问题](<../blog/3.数据库与分布式/3.Elasticsearch/3.Elasticsearch主节点选举与脑裂.md>) | 保留 | — | `blog/3.数据库与分布式/3.Elasticsearch/ES脑裂问题.md` |
| [ES分页](<../blog/3.数据库与分布式/3.Elasticsearch/2.Elasticsearch检索与更新：倒排索引、分页与并发控制.md#es-pagination>) | 保留 | — | `blog/3.数据库与分布式/3.Elasticsearch/ES分页.md` |
| [ES_CPU飚高](<../blog/3.数据库与分布式/3.Elasticsearch/4.Elasticsearch运行异常排查：CPU与磁盘.md#es-cpu-cases>) | 保留 | — | `blog/3.数据库与分布式/3.Elasticsearch/ES_CPU飚高.md` |
| [索引备份实践](<../blog/3.数据库与分布式/3.Elasticsearch/5.Elasticsearch索引迁移与备份实践.md>) | 保留 | — | `blog/3.数据库与分布式/3.Elasticsearch/索引备份实践.md` |
| [ES磁盘不足拒绝写](<../blog/3.数据库与分布式/3.Elasticsearch/4.Elasticsearch运行异常排查：CPU与磁盘.md#es-disk-case>) | 保留 | — | `blog/3.数据库与分布式/3.Elasticsearch/ES磁盘不足拒绝写.md` |
| [Consistent_Hashing_and_Random_Trees翻译](<../blog/3.数据库与分布式/5.分布式原理/4.一致性Hash与随机树：论文节选译文.md>) | 保留 | — | `blog/3.数据库与分布式/5.分布式原理/Consistent_Hashing_and_Random_Trees翻译.md` |
| [一致性hash](<../blog/3.数据库与分布式/5.分布式原理/3.一致性Hash与Dynamo实践.md>) | 保留 | — | `blog/3.数据库与分布式/5.分布式原理/一致性hash.md` |
| [缓存常见问题](<../blog/3.数据库与分布式/2.Redis/1.Redis原理与缓存实践.md#cache-consistency>) | 保留 | — | `blog/3.数据库与分布式/2.Redis/缓存常见问题.md` |
| [Redis总结](<../blog/3.数据库与分布式/2.Redis/1.Redis原理与缓存实践.md#redis-mechanisms>) | 保留 | — | `blog/3.数据库与分布式/2.Redis/Redis总结.md` |
| [Zookeeper概念](<../blog/3.数据库与分布式/5.分布式原理/5.ZooKeeper协调机制与应用.md>) | 保留 | — | `blog/3.数据库与分布式/5.分布式原理/Zookeeper概念.md` |
| [顺序消费](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#message-order>) | 保留 | — | `blog/3.数据库与分布式/4.消息队列/顺序消费.md` |
| [数据密集型系统设计](<../blog/8.读书笔记/6.数据密集型系统设计.md>) | 转阅读资料 | — | `docs/reading-resources/数据密集型系统设计.md` |

### 原目录：8.代码架构

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [从一个pojo类来看单一性原则](<../blog/5.架构与工程实践/1.代码设计/1.单一职责与类型引用：对象转换、类名和包名.md#single-responsibility>) | 合并 | M30 | `blog/5.架构与工程实践/1.代码设计/职责划分：从类到工程模块.md` |
| [从Camel中学习FluntApi设计](<../blog/5.架构与工程实践/1.代码设计/3.FluentAPI设计：语句层级与返回类型.md#fluent-api>) | 保留 | — | `blog/5.架构与工程实践/1.代码设计/从Camel中学习FluntApi设计.md` |
| [扩展点的设计](<../blog/5.架构与工程实践/1.代码设计/2.模块边界与扩展点：API、Core和实现.md#extension-points>) | 保留 | — | `blog/5.架构与工程实践/1.代码设计/扩展点的设计.md` |
| [装饰器和代理的区别](<../blog/5.架构与工程实践/1.代码设计/4.责任链与拦截器：Filter、Interceptor和包装模式.md#decorator-and-proxy>) | 保留 | — | `blog/5.架构与工程实践/1.代码设计/装饰器和代理的区别.md` |
| [拦截器实现的细节](<../blog/5.架构与工程实践/1.代码设计/4.责任链与拦截器：Filter、Interceptor和包装模式.md#custom-interceptor-chain>) | 合并 | M31 | `blog/5.架构与工程实践/1.代码设计/责任链与拦截器的实现细节.md` |
| [从Filter和Interceptor看责任链模式](<../blog/5.架构与工程实践/1.代码设计/4.责任链与拦截器：Filter、Interceptor和包装模式.md#filter-interceptor>) | 合并 | M31 | `blog/5.架构与工程实践/1.代码设计/责任链与拦截器的实现细节.md` |
| [代码整洁之道](<../blog/5.架构与工程实践/1.代码设计/1.单一职责与类型引用：对象转换、类名和包名.md#clean-code-image>) | 转草稿 | — | `docs/drafts/代码整洁之道.md` |

### 原目录：9.算法

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [排序](<../blog/1.编程与算法/6.算法/1.常见排序算法与实现.md>) | 保留 | — | `blog/1.编程与算法/6.算法/排序.md` |
| [算法题型总结](<../blog/1.编程与算法/6.算法/3.数组与字符串常用解法.md#array-patterns>) | 保留 | — | `blog/1.编程与算法/6.算法/算法题型总结.md` |

### 原目录：10.工具

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [日常使用-Ubuntu](<../blog/6.研发工具/3.开发环境/1.Ubuntu开发环境：软件、桌面与常见问题.md#source-4-1>) | 保留 | — | `blog/6.研发工具/3.开发环境/日常使用-Ubuntu.md` |
| [日常使用-Mac](<../blog/6.研发工具/3.开发环境/2.macOS开发环境：终端、键盘与工具配置.md#source-23-1>) | 保留 | — | `blog/6.研发工具/3.开发环境/日常使用-Mac.md` |
| [日常使用-JetbrainsIDE](<../blog/6.研发工具/3.开发环境/3.JetBrainsIDE：插件、项目配置与排查.md#source-27-1>) | 保留 | — | `blog/6.研发工具/3.开发环境/日常使用-JetbrainsIDE.md` |
| [日常使用-Chrome](<../blog/6.研发工具/3.开发环境/4.Chrome使用：扩展、开发工具与脚本冲突.md#source-30-1>) | 保留 | — | `blog/6.研发工具/3.开发环境/日常使用-Chrome.md` |
| [sshuttle使用](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-37-1>) | 合并 | M40 | `blog/6.研发工具/4.远程访问/sshuttle使用与FTP代理边界.md` |
| [openfortivpn使用](<../blog/6.研发工具/4.远程访问/2.openfortivpn连接与配置.md#source-40-1>) | 保留 | — | `blog/6.研发工具/4.远程访问/openfortivpn使用.md` |

### 原目录：11.网络

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [网络上行和下行](<../blog/4.系统网络与安全/2.HTTP与网络/1.网络流量方向与四层、七层负载均衡.md#traffic-directions>) | 保留 | — | `blog/4.系统网络与安全/2.HTTP与网络/网络上行和下行.md` |
| [负载均衡4层和7层区别](<../blog/4.系统网络与安全/2.HTTP与网络/1.网络流量方向与四层、七层负载均衡.md#load-balancing>) | 保留 | — | `blog/4.系统网络与安全/2.HTTP与网络/负载均衡4层和7层区别.md` |
| [session_cookie_token](<../blog/4.系统网络与安全/6.Web安全/1.浏览器同源与身份状态：Cookie、Session、Token与跨域.md#identity-state>) | 保留 | — | `blog/4.系统网络与安全/6.Web安全/session_cookie_token.md` |
| [笔记本通过网线分享网络给台式机](<../blog/6.研发工具/4.远程访问/3.Windows向Ubuntu共享网络：配置与故障恢复.md#source-31-1>) | 保留 | — | `blog/6.研发工具/4.远程访问/笔记本通过网线分享网络给台式机.md` |
| [DNS和URL重定向](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#dns-and-redirect>) | 合并 | M38 | `blog/4.系统网络与安全/2.HTTP与网络/DNS解析与HTTP重定向.md` |
| [URI格式](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#uri-format>) | 合并 | M36 | `blog/4.系统网络与安全/2.HTTP与网络/URI结构、编码与路径语义.md` |
| [Http_trailing_slashes](<../blog/4.系统网络与安全/2.HTTP与网络/2.从域名到资源：DNS、URI与HTTP重定向.md#trailing-slash>) | 合并 | M36 | `blog/4.系统网络与安全/2.HTTP与网络/URI结构、编码与路径语义.md` |
| [Http_Content-Length](<../blog/4.系统网络与安全/2.HTTP与网络/3.HTTP请求体：长度、表单编码与文件上传.md#content-length>) | 合并 | M37 | `blog/4.系统网络与安全/2.HTTP与网络/HTTP请求体与消息边界.md` |
| [请求代理配置](<../blog/6.研发工具/4.远程访问/1.SSH与代理访问：sshuttle、HTTP代理与FTP排查.md#source-45-1>) | 保留 | — | `blog/6.研发工具/4.远程访问/请求代理配置.md` |

### 原目录：12.工程实践

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [多应用混合部署](<../blog/5.架构与工程实践/4.配置与部署/2.多应用部署与发布切换：资源隔离、蓝绿、灰度和滚动.md#mixed-deployment>) | 保留 | — | `blog/5.架构与工程实践/4.配置与部署/多应用混合部署.md` |
| [尽早抽象和持续重构](<../blog/5.架构与工程实践/2.抽象与重构/1.渐进重构：抽象时机、变更范围与验证.md#abstraction-timing>) | 合并 | M28 | `blog/5.架构与工程实践/2.抽象与重构/持续重构：抽象时机、范围与实施顺序.md` |
| [工程命名与职责](<../blog/5.架构与工程实践/1.代码设计/2.模块边界与扩展点：API、Core和实现.md#module-roles>) | 合并 | M30 | `blog/5.架构与工程实践/1.代码设计/职责划分：从类到工程模块.md` |
| [由日志框架的异常处理引发的思考](<../blog/5.架构与工程实践/1.代码设计/5.异常策略：辅助模块容错与关键链路失败.md#failure-policy>) | 保留 | — | `blog/5.架构与工程实践/1.代码设计/由日志框架的异常处理引发的思考.md` |
| [替换日志框架过程中对重构的思考](<../blog/5.架构与工程实践/2.抽象与重构/1.渐进重构：抽象时机、变更范围与验证.md#logging-refactoring>) | 合并 | M28 | `blog/5.架构与工程实践/2.抽象与重构/持续重构：抽象时机、范围与实施顺序.md` |
| [第三方组件的中间层](<../blog/5.架构与工程实践/2.抽象与重构/2.第三方组件隔离：薄适配层与依赖剥离.md#thin-adapter>) | 合并 | M29 | `blog/5.架构与工程实践/2.抽象与重构/第三方组件适配与依赖隔离.md` |
| [科学的引用类名和包名](<../blog/5.架构与工程实践/1.代码设计/1.单一职责与类型引用：对象转换、类名和包名.md#type-references>) | 保留 | — | `blog/5.架构与工程实践/1.代码设计/科学的引用类名和包名.md` |
| [使用CPU百分位作容器缩容的参考指标](<../blog/5.架构与工程实践/5.容量规划/1.容量评估与压测：CPU分位数、扩缩容与模型验证.md#cpu-percentiles>) | 合并 | M32 | `blog/5.架构与工程实践/5.容量规划/容量规划：压测、扩容与缩容.md` |
| [大促扩容要有数据支撑](<../blog/5.架构与工程实践/5.容量规划/1.容量评估与压测：CPU分位数、扩缩容与模型验证.md#capacity-model>) | 合并 | M32 | `blog/5.架构与工程实践/5.容量规划/容量规划：压测、扩容与缩容.md` |
| [关于重构时信息量的思考](<../blog/5.架构与工程实践/2.抽象与重构/1.渐进重构：抽象时机、变更范围与验证.md#refactoring-scope>) | 合并 | M28 | `blog/5.架构与工程实践/2.抽象与重构/持续重构：抽象时机、范围与实施顺序.md` |
| [你的压测结果真的符合预期吗](<../blog/5.架构与工程实践/5.容量规划/1.容量评估与压测：CPU分位数、扩缩容与模型验证.md#load-test-validation>) | 合并 | M32 | `blog/5.架构与工程实践/5.容量规划/容量规划：压测、扩容与缩容.md` |
| [关于配置中心设计的思考](<../blog/5.架构与工程实践/4.配置与部署/1.配置中心设计：注册、动态生效与客户端状态.md#configuration-center>) | 保留 | — | `blog/5.架构与工程实践/4.配置与部署/关于配置中心设计的思考.md` |
| [蓝绿发布vs灰度发布vs滚动发布](<../blog/5.架构与工程实践/4.配置与部署/2.多应用部署与发布切换：资源隔离、蓝绿、灰度和滚动.md#deployment-strategies>) | 保留 | — | `blog/5.架构与工程实践/4.配置与部署/蓝绿发布vs灰度发布vs滚动发布.md` |
| [科学的剥离其他中间件](<../blog/5.架构与工程实践/2.抽象与重构/2.第三方组件隔离：薄适配层与依赖剥离.md#middleware-isolation>) | 合并 | M29 | `blog/5.架构与工程实践/2.抽象与重构/第三方组件适配与依赖隔离.md` |
| [版本管理](<../blog/5.架构与工程实践/3.依赖与版本/1.模块版本与发布兼容：依赖约束、分支模型与客户端协同.md#module-versioning>) | 保留 | — | `blog/5.架构与工程实践/3.依赖与版本/版本管理.md` |

### 原目录：13.安全

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [XSRF和XSS](<../blog/4.系统网络与安全/6.Web安全/2.CSRF与XSS：攻击机制与防护边界.md#csrf-and-xss>) | 保留 | — | `blog/4.系统网络与安全/6.Web安全/XSRF和XSS.md` |
| [浏览器跨域](<../blog/4.系统网络与安全/6.Web安全/1.浏览器同源与身份状态：Cookie、Session、Token与跨域.md#same-origin-and-cors>) | 保留 | — | `blog/4.系统网络与安全/6.Web安全/浏览器跨域.md` |
| [非对称密码的私钥包含了公钥信息](<../blog/4.系统网络与安全/5.加密与认证/1.SSH密钥：公钥推导与私钥格式兼容.md#public-key-derivation>) | 合并 | M35 | `blog/4.系统网络与安全/5.加密与认证/SSH密钥结构与格式兼容.md` |
| [RSA与Padding模式](<../blog/4.系统网络与安全/5.加密与认证/2.RSA加密与随机填充.md#rsa-padding>) | 保留 | — | `blog/4.系统网络与安全/5.加密与认证/RSA与Padding模式.md` |
| [ssh-keygen生成PEM格式密钥](<../blog/4.系统网络与安全/5.加密与认证/1.SSH密钥：公钥推导与私钥格式兼容.md#private-key-format>) | 合并 | M35 | `blog/4.系统网络与安全/5.加密与认证/SSH密钥结构与格式兼容.md` |
| [cacert证书查看和导入](<../blog/4.系统网络与安全/5.加密与认证/3.Java证书信任：证书链、cacerts与PKIX排查.md#certificate-tools>) | 合并 | M34 | `blog/4.系统网络与安全/5.加密与认证/Java证书信任链与证书管理.md` |

### 原目录：14.容器

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [Nginx架构翻译](<../blog/4.系统网络与安全/3.Nginx/1.Nginx进程模型与事件驱动架构：译文.md#nginx-architecture>) | 保留 | — | `blog/4.系统网络与安全/3.Nginx/Nginx架构翻译.md` |

### 原目录：15.学习

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [传记](<../blog/8.读书笔记/传记.md>) | 保留 | — | `blog/8.读书笔记/传记.md` |
| [其他](<../blog/8.读书笔记/其他.md>) | 保留 | — | `blog/8.读书笔记/其他.md` |
| [学习](<../blog/8.读书笔记/学习.md>) | 保留 | — | `blog/8.读书笔记/学习.md` |
| [工作](<../blog/8.读书笔记/工作.md>) | 保留 | — | `blog/8.读书笔记/工作.md` |
| [心理](<../blog/8.读书笔记/心理.md>) | 保留 | — | `blog/8.读书笔记/心理.md` |
| [思考](<../blog/8.读书笔记/思考.md>) | 保留 | — | `blog/8.读书笔记/思考.md` |
| [工作和学习](<../blog/7.工作与思考/5.学习与随笔/1.工作学习与日常复盘：知识积累和经验沉淀.md#source-8-1>) | 保留 | — | `blog/7.工作与思考/5.学习与随笔/工作和学习.md` |
| [央行的基础货币怎么流入市场](<../blog/7.工作与思考/5.学习与随笔/3.基础货币与派生货币：论坛摘录.md#source-10-1>) | 保留 | — | `blog/7.工作与思考/5.学习与随笔/央行的基础货币怎么流入市场.md` |
| [复盘](<../blog/7.工作与思考/5.学习与随笔/1.工作学习与日常复盘：知识积累和经验沉淀.md#source-12-1>) | 保留 | — | `blog/7.工作与思考/5.学习与随笔/复盘.md` |
| [原则](<../blog/7.工作与思考/5.学习与随笔/2.个人原则：生活选择与工作思考.md#source-13-1>) | 保留 | — | `blog/7.工作与思考/5.学习与随笔/原则.md` |
| [随笔](<../blog/7.工作与思考/5.学习与随笔/4.生活随笔：观察、判断与行动.md#source-16-1>) | 保留 | — | `blog/7.工作与思考/5.学习与随笔/随笔.md` |

### 原目录：16.工作

| 原文章 | 操作 | 组号 | 目标路径 |
| --- | --- | --- | --- |
| [关于会议](<../blog/7.工作与思考/1.沟通与规划/1.会议协作：评审、冲突与决策.md#source-1-1>) | 保留 | — | `blog/7.工作与思考/1.沟通与规划/关于会议.md` |
| [关于信息同步](<../blog/7.工作与思考/1.沟通与规划/2.信息同步：关键决策、进度与预期.md#source-7-1>) | 保留 | — | `blog/7.工作与思考/1.沟通与规划/关于信息同步.md` |
| [关于规划](<../blog/7.工作与思考/1.沟通与规划/3.可执行规划：问题、目标与实施路径.md#source-9-1>) | 合并 | M33 | `blog/7.工作与思考/1.沟通与规划/项目规划与目标设定.md` |
| [关于项目目标](<../blog/7.工作与思考/1.沟通与规划/3.可执行规划：问题、目标与实施路径.md#source-11-1>) | 合并 | M33 | `blog/7.工作与思考/1.沟通与规划/项目规划与目标设定.md` |
| [架构治理的若干思考](<../blog/7.工作与思考/2.架构治理/1.架构治理策略：必要性、长期机制与现实约束.md#source-14-1>) | 保留 | — | `blog/7.工作与思考/2.架构治理/架构治理的若干思考.md` |
| [一般的分析问题](<../blog/7.工作与思考/3.分析与决策/2.分析问题：有效性、假设与系统归因.md#source-15-1>) | 保留 | — | `blog/7.工作与思考/3.分析与决策/一般的分析问题.md` |
| [小数决策和审查数据](<../blog/7.工作与思考/3.分析与决策/3.小数决策和审查数据.md>) | 保留 | — | `blog/7.工作与思考/3.分析与决策/小数决策和审查数据.md` |
| [抽象假设和验证假设](<../blog/7.工作与思考/2.架构治理/3.治理试点复盘：度量建设与CI假设验证.md#source-18-1>) | 保留 | — | `blog/7.工作与思考/2.架构治理/抽象假设和验证假设.md` |
| [架构度量项目复盘](<../blog/7.工作与思考/2.架构治理/3.治理试点复盘：度量建设与CI假设验证.md#source-19-1>) | 保留 | — | `blog/7.工作与思考/2.架构治理/架构度量项目复盘.md` |
| [代码治理及研发心理](<../blog/7.工作与思考/2.架构治理/4.推动研发参与治理：收益、成本与风险.md#source-2-1>) | 保留 | — | `blog/7.工作与思考/2.架构治理/代码治理及研发心理.md` |
| [LLM与架构治理](<../blog/7.工作与思考/4.AI协作/1.LLM辅助架构治理：重构工具、验证与应用边界.md#source-3-1>) | 保留 | — | `blog/7.工作与思考/4.AI协作/LLM与架构治理.md` |
| [架构治理事故复盘](<../blog/7.工作与思考/2.架构治理/5.架构治理事故：IDL复用、自动合入与责任机制.md#source-4-1>) | 保留 | — | `blog/7.工作与思考/2.架构治理/架构治理事故复盘.md` |
| [如何发现问题](<../blog/7.工作与思考/3.分析与决策/1.发现问题：从用户痛点到系统优化机会.md#source-5-1>) | 保留 | — | `blog/7.工作与思考/3.分析与决策/如何发现问题.md` |
| [AI提效之写调研方案](<../blog/7.工作与思考/4.AI协作/2.AI辅助技术调研：人机分工与CI耗时案例.md#source-6-1>) | 保留 | — | `blog/7.工作与思考/4.AI协作/AI提效之写调研方案.md` |
