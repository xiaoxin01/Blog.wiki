# Nosql

解决了什么问题？

redis的value最大支持512M，但是请不要将内存当硬盘用

优点：
× 易于扩展
× 大数据量时高性能
× 灵活的数据模型（字段随意)

3v（海量，多样，实时）+3高（高性能，高并发，高扩展）

mongodb：分布式文件系统

ACID

CAP：强一致性，可用性，分区容错性：3选2

BASE：基本可用，软状态，最终一致

分布式：不同的服务器部署不同的模块；集群：不同的服务器部署相同的模块

# redis

remote directory server

/usr/local/bin

查看进程是否有启动：

    ps -ef | grep redis

## redis特性

* 单进程，epoll，提高大并发连接少量活跃的CPU利用率
* 默认16个数据库
* select：选库
* dbsize：key的数量
* flushdb：清空当前库
* flushall：情况所有库

## key

keys *: 查看所有key
exists key：查看key是否存在
select：选库
move：移动key到不同的库
expire key：设置key的过期时间
ttl key：查看key的过期时间
type key；查看key的类型

incr/decr/incrby/decrby：对数字加减，原子操作
getrange/setrange：获取或设置substring，getrange xx 0 -1表示获取所有
setex：设置值的同时设置过期时间
setnx：不存在才设置值
mset/mget/msetnx：批量设置key，注意，msetnx多个key的时候，只要有一个key存在，就会都报错

## list

lpush/rpush：左插，右插
lpop/rpop：右出，左出
lindex/rindex：按照位置查数据
llen：获取长度
lrem：删除n个value
ltrim：从指定位置截取指定长度的值，并赋值给原list
rpoplpush list1 list2；右出左进，从一个list到另一个list
lset list1 index value：从左边设置指定位置的值
linsert list1 before/after value valueToInsert：在指定值的左边插入值

## set

sset/smembers/sismembers：设置，获取，判断
scard：获取集合里的元素个数
srem：删除集合中的元素
srandmember key n：随机返回集合的n个元素值
spop：随机取值并删除
smove set1 set2 value1：将集合的元素移动到另一个集合
sdiff/sinter/suniom set1 set2：差集，交集，并集，注意，sdiff是在set1的集合中取，比如[1,2], [2,3]的sdiff返回1，没有3

## hash

hset/hget
hmset/hmget/hgetall
hdel：删除某个属性
hlen：属性个数
hexists：判断属性是否存在
hkeys/hvalues：获取所有属性，获取所有值
hincrby/hincrbyfloat：把某个属性值增加 n
hsetnx：不存在才赋值

## zset

zadd zset01 score1 v1 score1 v2：
zrange zset01 0 -1 [withscores]：获取所有zset01的值，[包含分数]
zrangebyscore zset 60 (90 limit index count：获取60到90分之间但不包含90的值，从index开始返回count个
zrem zset01 v1：删除v1
zcard/zcount 60 90
zrank：获取排名
zscore：获取某人的分数
zrevrank：获取倒数排名
zrevrange：倒数排名
zrevrangebyscore 90 60：注意这个分数要倒过来

47
