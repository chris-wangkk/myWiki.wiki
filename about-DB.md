https://juejin.im/post/5d8326bc5188255457503bab?utm_source=gold_browser_extension

# 1.mysql
## 主从复制
### 涉及到的线程
主节点
binlog线程：记录所有改变了数据库数据的语句，填入master上的binlog中；
备节点
io线程：开启start slave后，负责从master上拉取binlog，并放至relay log中；
sql执行线程：执行relay log中的语句
（这里的binlog是主传给备，还是备从主拉取？）
---->多线程复制：
无论是 5.6 库级别的假多线程还是 MariaDB 或者 5.7 的真正的多线程复制，sql线程只做协调，负责把relay log中的binlog读取出来后交由worker线程，由worker来负责具体binlog event的执行
---->如何保证复制过程中的数据一致性及减少数据同步时延
一致性：
（1）.MySQL5.5 以及之前，slave的sql线程执行的relay log的位置只能保存在文件（relay-log.info）里面，并且改文件默认每执行10000次事务做一次同步到磁盘，这样若slave意外crash，sql线程执行到的位置和数据库的数据是不一致的，将导致复制报错，若不重新复制则有可能导致数据不一致。
MySQL 5.6 引入参数 relay_log_info_repository，将该参数设置为table时，mysql将sql线程执行到的位置存到mysql.slave_relay_log_info 表，这样更新该表的位置和 SQL 线程执行的用户事务绑定成一个事务，当slave 意外宕机后， slave 通过 innodb 的崩溃恢复可以把 SQL 线程执行到的位置和用户事务恢复到一致性的状态。
（2）.MySQL 5.6 引入 GTID 复制，每个 GTID 对应的事务在每个实例上面最多执行一次， 这极大地提高了复制的数据一致性
（3）.

# 2.myisam与innodb
## 区别

# 3.基本操作
insert into **table (**表字段) values (记录1对应的值),(记录2对应的值)...;
delete from where ***;
update **table set 表字段=对应的值... where ***;	
select ** from ** where **;
--->
select {distinct} 要检索的列(单列,多列,全列) from 从哪些表中检索 where 过滤条件 {order by 列名} {limit 起始,行数} 

# 4.连接DB
mysql -h主机地址 -P端口号 -u用户名 －p用户密码 -D要连接的数据库

# 5.修改密码
##方法1
mysqladmin -u用户名 -p旧密码 password 新密码
##方法2
SET PASSWORD FOR 'root'@'localhost' = PASSWORD('newpass');
##方法3
use mysql;
UPDATE user SET Password = PASSWORD('newpass') WHERE user = 'root';
FLUSH PRIVILEGES;

# 6.增加新用户
以root连入mysql
grant select on 数据库.* to 用户名@登录主机 identified by \"密码\"

# 7.显示服务器信息
show status;

# 8.显示授予用户的安全权限
show grants;


# 2.mongo
面向集合(collection):数据被分成集合的形式,每个集合(与RDBMS中的表概念类似)在数据库中有惟一的名称,集合可以包含不限数目的文档(类似于RDBMS中的记录,以BSON的格式保存)
	BSON VS JSON
		
	BSON VS PB
		BSON模式更自由,但空间压缩上不如ProtocolBuffers(每个文档都要保存字段名)
模式自由:数据库不需要知道存放在集合中的文档的结构,完全可以在同一个集合中存放不同结构的文档,支持嵌入子文档
MongoDB查询速度比MySQL要快,因为它cache了尽可能多的数据到RAM中(即使是non-cached数据也非常快?使用了内存映射文件进行数据管理)
术语
	数据库
		每个MongoDB服务器可以有多个数据库,每个数据库都有可选的安全认证
	集合
		数据库包括一个或多个集合,集合以命名空间的形式组织在一起,用“.”隔开
	文档
		集合里的数据由多个BSON格式的文档对象组成(约束:字段名不能以"$"开头;不能有".";名称"_id"被保留为主键)
		如果插入的文档没有提供“_id”字段,数据库会为文档自动生成一个ObjectId对象(一个12字节的值:包括4字节的时间戳+3字节的机器号+2字节的进程id+3字节的自增计数)作为"_id"的值插入到集合中(任意类型,只要能够保证惟一性)
VS 关系型数据库
	collection 不满足第三范式(同一个集合内的文档对象的数据模式是自由的)
资源消耗
	mongo考虑性能因素做了很多预分配,如提前在文件系统中为每个数据库分配逐渐增长大小的文件集(可以有效地避免潜在的文件系统碎片,使数据库操作更高效)
	一个数据库的文件集从序号0开始分配:0,1...(大小依次是64M,128M,256M,512M,1G,2G),然后就是一直2G的创建下去(32位系统最大到512M)-->若上一个文件是1G,而数据量刚好超过1G,则下一个文件(大小为2G)则可能有超过90%都是空的
	提高磁盘利用率
		1.只建立一个数据库,这样最多只会浪费2G
		2.每个文档使用自建的"_id"值而不要使用默认的ObjectId对象
		3.由于每个document的每个字段名都会存放(若字段名越长,document的数据占用就会越大)-->把字段名缩短会大大降低数据的占用量
一般功能
	插入
		客户端把数据序列化为BSON格式传给DB后被存储在磁盘上,在读取时数据库几乎不做什么改动直接把对象返回给客户端
		db.集合.insert(DATA)
	查询
		在shardedMongoDB配置环境中应该应该使用map/reduce来代替group()
	删除
	索引
		提供了建立(一般,惟一,组合)索引,删除索引,重建索引等各种方法
		索引信息保存在集合"system.indexes"中
	mr
		MongoDB提供了map/reduce方法来进行数据的批处理及聚集操作
GridFS
	MongoDB中用来存储大文件而定义的一种文件系统,MongoDB默认是用BSON格式来对数据进行存储和网络传输,但由于BSON文档对象在MongoDB中最大为4MB,无法存储大的对象--->GridFS