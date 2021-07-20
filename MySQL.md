一、一条SQL查询语句是如何执行的 (MySQL分为Serve层和存储引擎)
   存储引擎：InnoDB、MyISAM、Merony等，一般MySQL默认的存储引擎InnoDB

* 1、连接器、查询缓存（之前有没有执行过当前语句）、分析器（词法、语法分析，语句是否正确）、优化器（索引、多表关联）、执行器（调用InnoDB引擎接口）

二、一条SQL更新语句是如何执行的 （redo log（重做日志）和 binlog（归档日志））
* 1、当一条记录需要更新的时候，InnoDB引擎先把记录写到redo log里面，并更新内存（更新完毕）。InnoDB会在系统空闲时写入到磁盘里面。
* 2、crash-safe是指，有了redo log，InnoDB保证数据库异常发生重启之后数据不会丢失。
* 3、redo log是InnoDB引擎特有的；binlog是MySQL的Server层实现的，所有引擎都可以使用。
* 4、redo log是物理日志，记录的是“在某个数据页上做了什么修改”；binlog是逻辑日志，记录的是这个语句的原始逻辑，比如“给ID=2这一行的c字段加1 ”

三、两阶段提交
   目的：为了两份日志逻辑一致
* redo log和binlog都可以用于表示事务的提交状态，而两阶段提交就是让这两个状态保持逻辑上的一致
