[![](https://github.com/pourer/pikamgr/blob/master/doc/系统架构图.png)](https://github.com/pourer/pikamgr/blob/master/doc/系统架构图.png)

每个`pika集群`对应一个启用的`pika-dashboard`实例(为了确保pika-dashboard的可用性，一个pika集群可以部署多个pika-dashboard，但是需要确保同一时间只能有一个pika-dashboard实例启用)。理论上，pika集群的信息都会存储在coordination的`/cache-manager/products`路径下对应的pika集群名称中，即使pika-dashboard挂掉，`pika集群`依旧可以按照最近一次的集群状态信息正常提供服务，所以每个`pika集群`对应一个启用的pika-dashboard实例即可，无需一个`pika集群`部署多个pika-dashboard。

> pika集群信息、pika的代理服务相关信息、templates模板文件依次存储在coordination的`/cache-manager/products`、`/cache-manager/gslb`、`/cache-manager/template-files`路径下

> 单个`pika-fe`实例可以同时管理多个`pika集群`，前提是pika-fe跟所有`pika集群`的pika-dashboard之间的网络是互通的
   
 > haproxy作为pika集群的代理服务，根据pika组内的
  > lvs为haproxy集群做负载均衡
  > lvs使用DR模式，DR模式只会替换网络包的MAC地址，网络包返回时由haproxy直接返回给client端无需再通过lvs转发，因此效率非常高，由于只是替换了网络包MAC地址，因此需要lvs和haproxy在同一个局域网内(基本上lvs和haproxy都会部署在同一个局域网下)，同时为了避免无谓的配置复杂度，请避免lvs和haproxy部署在同一个服务器内