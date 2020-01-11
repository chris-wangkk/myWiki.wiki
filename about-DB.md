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

# 9.分页查询
select * from ** limit {offset_val} {limit_val};
select * from ** limit {limit_val} offset {offset_val};