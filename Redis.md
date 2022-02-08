一 Redis数据结构
* 
  1. STRING: 字符串、整数或者浮点数。(GET、SET、DEL)
  2. LIST: 一个链表，链表的每个节点都包含了一个字符串。(rpush、lrange、lindex、lpop)
  3. SET: 包含字符串的无序收集器，并且被包含的每个字符串都是独一无二。(sadd、smembers(返回集合包含的元素)、sismember(是否存在)、srem(如果存在集合、即移除))
  4. HASH: 包含键值对的无序算列表。（hset、hget、hgetall、hdel(如果存在即移除)）
  5. ZSET: 字符串成员与付浮点数分值之间的有序映射，元素的排列顺序由分值的大小来决定。（zadd、zrange、zrangebyscore(获取集合给定范围值内的所有元素)、zrem）

二 Redis常见问题集锦
*  1、连接拒绝: redis-server(重启服务)


 