[![](https://github.com/pourer/pikamgr/blob/master/doc/系统架构图.png)](https://github.com/pourer/pikamgr/blob/master/doc/系统架构图.png)

* 每个`pika集群`对应一个启用的`pika-dashboard`实例(为了确保pika-dashboard的可用性，一个pika集群可以部署多个pika-dashboard，但是需要确保同一时间只能有一个pika-dashboard实例启用)。理论上，pika集群的信息都会存储在coordination的`/cache-manager/products`路径下对应的pika集群名称中，即使pika-dashboard挂掉，`pika集群`依旧可以按照最近一次的集群状态信息正常提供服务，所以每个`pika集群`对应一个启用的pika-dashboard实例即可，无需一个`pika集群`部署多个pika-dashboard。

* pika集群信息、pika的代理服务相关信息、templates模板文件依次存储在coordination(etcd/zookeeper)的`/cache-manager/products`、`/cache-manager/gslb`、`/cache-manager/template-files`路径下

* 单个`pika-fe`实例可以同时管理多个`pika集群`，前提是pika-fe跟所有`pika集群`的pika-dashboard之间的网络是互通的

* pika是360开源的类redis存储系统，暂不支持select命令，因此如果需要对多种类型的数据(多种类型数据之间key存在冲突可能)进行隔离，可以分为不同的`pika组`，每个pika组负责一类数据，pika组内的pika实例可根据自身需求搭建一主、一主一从、一主多从
  > 从目前官方提供的单个pika实例的容量上限来看，一类数据使用单个pika-master即满足绝大多数场景，而且运维复杂度相对较低，只需要做好高可用即可

* redis-sentinel负责管理`所有pika组内的pika实例`之间的master-slave状态，由于redis-sentinel集群需要协商状态，因此建议至少部署三个实例，并且最好是单数个实例
  > 当pika组内的master-slave实例出现问题时，会执行配置的notify.sh脚本进行异常通知(redis-sentinel相关命令以及监控的各种pika实例的状态请参考：[https://redis.io/topics/sentinel](https://redis.io/topics/sentinel))

  > 当redis-sentinel集群协商一致确认pika组内的master实例出现问题时，则会自动从slave的pika实例中选取一个作为new-master，若old-master在之后恢复正常，则以new-slave的角色进入pika组

* haproxy作为pika集群的代理服务，可部署多个haproxy点
  > confd会根据模板文件以及存储在coordination(etcd/zookeeper)的`/cache-manager/gslb`路径中对应pika集群的/haproxy路径下的数据(主要包括：pika组的代理读端口、代理写端口，master-slave的IP:Port等信息)，动态生成最新的haproxy.cfg

* lvs为haproxy集群做负载均衡，可同时部署多个lvs+keepalived点，并且分配多个VIP，多个lvs+keepalived点之间互为主备，充分利用服务器资源
  > confd会根据模板文件以及存储在coordination(etcd/zookeeper)的`/cache-manager/gslb`路径中对应pika集群的/lvs路径下的数据(主要包括：haproxy的IP、代理端口等信息)，动态生成最新的keepalived.conf

  > lvs使用DR模式，DR模式只会替换网络包的MAC地址，网络包返回时由haproxy直接返回给client端无需再通过lvs转发，因此效率非常高，由于只是替换了网络包MAC地址，因此需要lvs和haproxy在同一个局域网内(基本上lvs和haproxy都会部署在同一个局域网下)，同时为了避免无谓的配置复杂度，请避免lvs和haproxy部署在同一个服务器内

* 业务服务可以使用VIP:Port的方式或者域名的方式(local dns)对pika集群进行访问