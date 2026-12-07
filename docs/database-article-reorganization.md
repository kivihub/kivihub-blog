# 数据库与分布式文章调整记录

日期：2026-12-07。按确认的blog-doc方案，将34篇整理为20篇；保留原有代码、图示、附件和案例证据，标题按层级编号，参考章节合并到文末，不设关联阅读。

## 当前文章与字数

沿用README统计口径，代码计入，图片文字不计入。以下为整理后的实际字数。

| 子目录 | 文章 | 字数 |
| --- | --- | ---: |
| 1.MySQL | [MySQL索引结构与B+树](<../blog/3.数据库与分布式/1.MySQL/1.MySQL索引结构与B+树.md>) | 2,733 |
| 1.MySQL | [MySQL事务隔离、MVCC与事务验证](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md>) | 2,534 |
| 1.MySQL | [InnoDB锁机制与死锁分析](<../blog/3.数据库与分布式/1.MySQL/3.InnoDB锁机制与死锁分析.md>) | 2,519 |
| 1.MySQL | [MySQL执行计划与查询优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md>) | 3,079 |
| 1.MySQL | [SQL语义：LEFTJOIN与NULL](<../blog/3.数据库与分布式/1.MySQL/5.SQL语义：LEFTJOIN与NULL.md>) | 850 |
| 1.MySQL | [分库分表：拆分策略与适用场景](<../blog/3.数据库与分布式/1.MySQL/6.分库分表：拆分策略与适用场景.md>) | 585 |
| 1.MySQL | [MySQL日志、提交与数据可靠性](<../blog/3.数据库与分布式/1.MySQL/7.MySQL日志、提交与数据可靠性.md>) | 1,086 |
| 2.Redis | [Redis原理与缓存实践](<../blog/3.数据库与分布式/2.Redis/1.Redis原理与缓存实践.md>) | 2,813 |
| 3.Elasticsearch | [Elasticsearch分片、副本与容量规划](<../blog/3.数据库与分布式/3.Elasticsearch/1.Elasticsearch分片、副本与容量规划.md>) | 2,959 |
| 3.Elasticsearch | [Elasticsearch检索与更新：倒排索引、分页与并发控制](<../blog/3.数据库与分布式/3.Elasticsearch/2.Elasticsearch检索与更新：倒排索引、分页与并发控制.md>) | 1,245 |
| 3.Elasticsearch | [Elasticsearch主节点选举与脑裂](<../blog/3.数据库与分布式/3.Elasticsearch/3.Elasticsearch主节点选举与脑裂.md>) | 817 |
| 3.Elasticsearch | [Elasticsearch运行异常排查：CPU与磁盘](<../blog/3.数据库与分布式/3.Elasticsearch/4.Elasticsearch运行异常排查：CPU与磁盘.md>) | 990 |
| 3.Elasticsearch | [Elasticsearch索引迁移与备份实践](<../blog/3.数据库与分布式/3.Elasticsearch/5.Elasticsearch索引迁移与备份实践.md>) | 1,373 |
| 4.消息队列 | [消息队列消费：顺序保障、积压与位点异常](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md>) | 1,499 |
| 5.分布式原理 | [分布式网络与共识基础](<../blog/3.数据库与分布式/5.分布式原理/1.分布式网络与共识基础.md>) | 2,363 |
| 5.分布式原理 | [分布式中间件的一致性、复制与持久化](<../blog/3.数据库与分布式/5.分布式原理/2.分布式中间件的一致性、复制与持久化.md>) | 4,602 |
| 5.分布式原理 | [一致性Hash与Dynamo实践](<../blog/3.数据库与分布式/5.分布式原理/3.一致性Hash与Dynamo实践.md>) | 1,525 |
| 5.分布式原理 | [一致性Hash与随机树：论文节选译文](<../blog/3.数据库与分布式/5.分布式原理/4.一致性Hash与随机树：论文节选译文.md>) | 4,974 |
| 5.分布式原理 | [ZooKeeper协调机制与应用](<../blog/3.数据库与分布式/5.分布式原理/5.ZooKeeper协调机制与应用.md>) | 762 |
| 5.分布式原理 | [WebMethods集群连接异常排查](<../blog/3.数据库与分布式/5.分布式原理/6.WebMethods集群连接异常排查.md>) | 1,190 |

## 原文章去向

链接指向当前文章及合并章节。

| 原文章 | 当前文章/章节 |
| --- | --- |
| 1.MySQL/10.left_join时on后多条件AND.md | [5.SQL语义：LEFTJOIN与NULL](<../blog/3.数据库与分布式/1.MySQL/5.SQL语义：LEFTJOIN与NULL.md#left-join-semantics>) |
| 1.MySQL/11.Mysql索引优化.md | [4.MySQL执行计划与查询优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#index-design>) |
| 1.MySQL/12.Mysql对Null的判断.md | [5.SQL语义：LEFTJOIN与NULL](<../blog/3.数据库与分布式/1.MySQL/5.SQL语义：LEFTJOIN与NULL.md#null-semantics>) |
| 1.MySQL/14.分库分表.md | [6.分库分表：拆分策略与适用场景](<../blog/3.数据库与分布式/1.MySQL/6.分库分表：拆分策略与适用场景.md>) |
| 1.MySQL/15.Mysql如何保证数据不丢失.md | [7.MySQL日志、提交与数据可靠性](<../blog/3.数据库与分布式/1.MySQL/7.MySQL日志、提交与数据可靠性.md>) |
| 1.MySQL/2.MySql和B+树.md | [1.MySQL索引结构与B+树](<../blog/3.数据库与分布式/1.MySQL/1.MySQL索引结构与B+树.md>) |
| 1.MySQL/3.Mysql_InnoDB锁.md | [3.InnoDB锁机制与死锁分析](<../blog/3.数据库与分布式/1.MySQL/3.InnoDB锁机制与死锁分析.md#innodb-locks>) |
| 1.MySQL/4.Mysql事务及其隔离级别.md | [2.MySQL事务隔离、MVCC与事务验证](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#transaction-isolation>) |
| 1.MySQL/5.MVCC的InnoDB实现.md | [2.MySQL事务隔离、MVCC与事务验证](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#innodb-mvcc>) |
| 1.MySQL/6.explain.md | [4.MySQL执行计划与查询优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#explain>) |
| 1.MySQL/7.Mysql优化.md | [4.MySQL执行计划与查询优化](<../blog/3.数据库与分布式/1.MySQL/4.MySQL执行计划与查询优化.md#query-optimization>) |
| 1.MySQL/8.InnoDb死锁分析.md | [3.InnoDB锁机制与死锁分析](<../blog/3.数据库与分布式/1.MySQL/3.InnoDB锁机制与死锁分析.md#deadlock-cases>) |
| 1.MySQL/9.MySQL_Workbench常用操作.md | [2.MySQL事务隔离、MVCC与事务验证](<../blog/3.数据库与分布式/1.MySQL/2.MySQL事务隔离、MVCC与事务验证.md#workbench-transactions>) |
| 2.Redis/2.缓存常见问题.md | [1.Redis原理与缓存实践](<../blog/3.数据库与分布式/2.Redis/1.Redis原理与缓存实践.md#cache-consistency>) |
| 2.Redis/3.Redis总结.md | [1.Redis原理与缓存实践](<../blog/3.数据库与分布式/2.Redis/1.Redis原理与缓存实践.md#redis-mechanisms>) |
| 3.Elasticsearch/1.ES索引分片数设置原则.md | [1.Elasticsearch分片、副本与容量规划](<../blog/3.数据库与分布式/3.Elasticsearch/1.Elasticsearch分片、副本与容量规划.md#es-capacity>) |
| 3.Elasticsearch/2.ES倒排索引.md | [2.Elasticsearch检索与更新：倒排索引、分页与并发控制](<../blog/3.数据库与分布式/3.Elasticsearch/2.Elasticsearch检索与更新：倒排索引、分页与并发控制.md#inverted-index>) |
| 3.Elasticsearch/3.ES的乐观锁.md | [2.Elasticsearch检索与更新：倒排索引、分页与并发控制](<../blog/3.数据库与分布式/3.Elasticsearch/2.Elasticsearch检索与更新：倒排索引、分页与并发控制.md#es-concurrency>) |
| 3.Elasticsearch/4.ES分片和副本.md | [1.Elasticsearch分片、副本与容量规划](<../blog/3.数据库与分布式/3.Elasticsearch/1.Elasticsearch分片、副本与容量规划.md#es-shards>) |
| 3.Elasticsearch/5.ES脑裂问题.md | [3.Elasticsearch主节点选举与脑裂](<../blog/3.数据库与分布式/3.Elasticsearch/3.Elasticsearch主节点选举与脑裂.md>) |
| 3.Elasticsearch/6.ES分页.md | [2.Elasticsearch检索与更新：倒排索引、分页与并发控制](<../blog/3.数据库与分布式/3.Elasticsearch/2.Elasticsearch检索与更新：倒排索引、分页与并发控制.md#es-pagination>) |
| 3.Elasticsearch/7.ES_CPU飚高.md | [4.Elasticsearch运行异常排查：CPU与磁盘](<../blog/3.数据库与分布式/3.Elasticsearch/4.Elasticsearch运行异常排查：CPU与磁盘.md#es-cpu-cases>) |
| 3.Elasticsearch/8.索引备份实践.md | [5.Elasticsearch索引迁移与备份实践](<../blog/3.数据库与分布式/3.Elasticsearch/5.Elasticsearch索引迁移与备份实践.md>) |
| 3.Elasticsearch/9.ES磁盘不足拒绝写.md | [4.Elasticsearch运行异常排查：CPU与磁盘](<../blog/3.数据库与分布式/3.Elasticsearch/4.Elasticsearch运行异常排查：CPU与磁盘.md#es-disk-case>) |
| 4.消息队列/1.顺序消费.md | [1.消息队列消费：顺序保障、积压与位点异常](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#message-order>) |
| 4.消息队列/7.MQ积压2亿了.md | [1.消息队列消费：顺序保障、积压与位点异常](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#backlog-case>) |
| 4.消息队列/8.MQ消费出现陡增和断崖.md | [1.消息队列消费：顺序保障、积压与位点异常](<../blog/3.数据库与分布式/4.消息队列/1.消息队列消费：顺序保障、积压与位点异常.md#offset-case>) |
| 5.分布式原理/0.Consistent_Hashing_and_Random_Trees翻译.md | [4.一致性Hash与随机树：论文节选译文](<../blog/3.数据库与分布式/5.分布式原理/4.一致性Hash与随机树：论文节选译文.md>) |
| 5.分布式原理/1.Zookeeper概念.md | [5.ZooKeeper协调机制与应用](<../blog/3.数据库与分布式/5.分布式原理/5.ZooKeeper协调机制与应用.md>) |
| 5.分布式原理/1.一致性hash.md | [3.一致性Hash与Dynamo实践](<../blog/3.数据库与分布式/5.分布式原理/3.一致性Hash与Dynamo实践.md>) |
| 5.分布式原理/1.分布式网络及共识协议.md | [1.分布式网络与共识基础](<../blog/3.数据库与分布式/5.分布式原理/1.分布式网络与共识基础.md>) |
| 5.分布式原理/15.Webmethod的IS加入Cluster异常.md | [6.WebMethods集群连接异常排查](<../blog/3.数据库与分布式/5.分布式原理/6.WebMethods集群连接异常排查.md>) |
| 5.分布式原理/2.常见分布式中间件的共识协议.md | [2.分布式中间件的一致性、复制与持久化](<../blog/3.数据库与分布式/5.分布式原理/2.分布式中间件的一致性、复制与持久化.md#replication-consistency>) |
| 5.分布式原理/3.落盘机制.md | [2.分布式中间件的一致性、复制与持久化](<../blog/3.数据库与分布式/5.分布式原理/2.分布式中间件的一致性、复制与持久化.md#storage-durability>) |

## 内容校正与证据边界

- 区分InnoDB快照读、当前读、锁范围扩大与锁升级；校正锁示例的FOR UPDATE拼写。
- 校正ReadView活跃事务判断中的笔误与边界，保留版本链图示。
- 校正Using filesort、LEFT JOIN条件与NULL的笼统说法。
- 校正redo/binlog两阶段提交与恢复判断，不把写binlog失败描述为从redo重建后自动提交。
- 区分Redis缓存穿透、击穿、雪崩及双写策略边界，保留原有TODO。
- 保留ES旧版选主、容量经验及测试背景；修正translog durability配置为request。
- 保留Kafka旧Producer配置，但明确producer.type和acks不等价于刷盘。
- 保留MQ消费与位点案例的实际观测，区分rebalance与位点重置条件。
- WebMethods案例只记录排查及重启恢复，未补造连接泄漏原因；论文仍是节选译文。
