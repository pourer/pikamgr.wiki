# pikamgr是什么
pikamgr是类redis存储系统—[Qihoo360/pika](https://github.com/Qihoo360/pika)的集群管理平台，基于[CodisLabs/codis3.2.2-dashboard 和codis3.2.2-fe](https://github.com/CodisLabs/codis/tree/3.2.2)开发

# 为什么要有pikamgr
相信接触过redis的同学都对[codis](https://github.com/CodisLabs/codis)很熟悉，redis的集群方案之一就是用codis作为proxy。很多使用pika的同学也都正在或已经采用codis+pika的组合方式，来提高pika集群的可扩展性，但是pika毕竟跟redis还是有很多不同的地方，比如存储方式、线程模型、info信息、事务块命令等，正因为如此，在使用codis+pika组合方案时，总是有很多别扭的地方。并且如果想做到不同业务数据的隔离，需要从codis-proxy层就开始进行隔离，导致网络拓扑较为复杂。

另外，在对codis+pika组合方案进行压测的时候，总有2%-3%的请求时延在40-50ms以上，并且无论对codis-proxy、pika的配置如何优化、或者增加codis-proxy节点，都依旧存在这个问题。毕竟pika和redis的数据存储方式不同，pika的数据存储在磁盘，存取效率要比redis差一些，再加上一些大K/V的影响、codis-proxy环节的性能消耗，最终导致某些问题无法避免。

因此，结合上述问题以及自身场景，最终催生pikamgr出现的四点主要原因如下：
1. 上面提到的2%-3%的请求时延问题，由于需求场景的原因，无法达到我们的标准
2. pika的数据存储在磁盘，底层基于rocksdb，会对数据进行压缩处理，根据官方提供的数据：单个pika实例最多可以存储200G数据（压缩后），这些数据如果使用redis存储则需要大约800-1000G的内存，对于我们的需求场景单个pika实例的数据容量已经完全满足，我们只需要做好pika集群的性能和高可用保障即可
3. 轻量级的平台，便捷的运维操作，直观的pika集群监控
4. pika官方因为一些原因以及用户各异的使用场景没有提供统一的pika集群搭建方案，我也想把在自身使用场景下的线上pika集群方案做分享，希望能帮助使用pika作为线上K/V存储方案的同学们消除一些困惑

综上，基于codis3.2.2-dashboard 和 codis3.2.2-fe开发了pikamgr，在保证pika集群性能的前提下，提供了对pika集群的便捷管理及高可用方案的支持

# 与codis-dashboard、codis-fe的比较
1. 去除了codis原有的proxy、slot相关的管理功能
2. codis-fe的前端assets中的文件index.html、dashboard-fe.js为支持相关功能做了部分修改
3. 对pika info信息格式的支持，可以以原生的info信息格式进行展示，并且显示正常的Memory、DBSize、Keys信息
4. 对lvs+haproxy代理集群的管理
5. 对相关配置模板文件的管理（注：目前平台还没有支持模板文件的CUD操作，只支持查看）
6. 在不影响代码功能、代码整洁度的前提下，尽可能使用golang基础库中的package
