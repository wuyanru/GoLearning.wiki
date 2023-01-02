# 为什么需要集群
单机的elasticsearch做数据存储，必然面临两个问题：海量数据存储问题、单点故障问题。

* 海量数据存储问题：将索引库从逻辑上拆分为N个分片（shard），存储到多个节点

* 单点故障问题：将分片数据在不同节点备份（replica ）

# ES集群相关概念

集群（cluster）：一组拥有共同的 cluster name 的 节点。

节点（node) ：集群中的一个 Elasticearch 实例

分片（shard）：索引可以被拆分为不同的部分进行存储，称为分片。在集群环境下，一个索引的不同分片可以拆分到不同的节点中

解决问题：数据量太大，单点存储量有限的问题。
![image](https://user-images.githubusercontent.com/19523161/210242257-bcf36be1-4ccc-41a6-8274-842c104dcd5f.png)


* 主分片（Primary shard）：相对于副本分片的定义。

* 副本分片（Replica shard）每个主分片可以有一个或者多个副本，数据和主分片一样。

数据备份可以保证高可用，但是每个分片备份一份，所需要的节点数量就会翻一倍，成本实在是太高了！

为了在高可用和成本间寻求平衡，我们可以这样做：

* 首先对数据分片，存储到不同节点

* 然后对每个分片进行备份，放到对方节点，完成互相备份

这样可以大大减少所需要的服务节点数量，如图，我们以3分片，每个分片备份一份为例：

![image](https://user-images.githubusercontent.com/19523161/210243117-f66bd6ea-aa90-4faf-84a9-d66ab9babc7b.png)

# 集群职责划分
elasticsearch中集群节点有不同的职责划分：

![image](https://user-images.githubusercontent.com/19523161/210251418-1db92349-34d1-47d9-844c-e6483780010f.png)

但是真实的集群一定要将集群职责分离：

master节点：对CPU要求高，但是内存要求低

data节点：对CPU和内存要求都高

coordinating节点：对网络带宽、CPU要求高

职责分离可以让我们根据不同节点的需求分配不同的硬件去部署。而且避免业务之间的互相干扰。

一个典型的es集群职责划分如图：

# 集群脑裂问题

![image](https://user-images.githubusercontent.com/19523161/210251700-e2cfeeca-815e-457d-b964-9b75d37a6a59.png)

当node3当选后，集群继续对外提供服务，node2和node3自成集群，node1自成集群，两个集群数据不同步，出现数据差异。

当网络恢复后，因为集群中有两个master节点，集群状态的不一致，出现脑裂的情况：


![image](https://user-images.githubusercontent.com/19523161/210251776-2e75a347-3962-4ddd-bf1f-804c69d9efcf.png)


解决脑裂的方案是，要求选票超过 ( eligible节点数量 + 1 ）/ 2 才能当选为主，因此eligible节点数量最好是奇数。对应配置项是discovery.zen.minimum_master_nodes，在es7.0以后，已经成为默认配置，因此一般不会发生脑裂问题

例如：3个节点形成的集群，选票必须超过 （3 + 1） / 2 ，也就是2票。node3得到node2和node3的选票，当选为主。node1只有自己1票，没有当选。集群中依然只有1个主节点，没有出现脑裂。



