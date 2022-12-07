# MySQL部分
### Mysql修改密码流程
在Mac想使用MySQL时，输入
```shell
mysql -u root -p
```
提示要输入密码，可是好久不用已经忘记了，试了5,6个都不对，于是查找资料后把修改MySQL的密码过程记录如下：

##### 1.先关闭MySQL服务

打开系统偏好设置，点击MySQL，选择“Stop MySQL Server”选项停掉服务。



##### 2.再打开终端依次执行如下命令：
```shell
cd /usr/local/mysql/bin/ # mysql默认安装位置

sudo su

./mysqld_safe --skip-grant-tables &


./mysql # 可直接进入mysql

ALTER USER 'root'@'localhost' IDENTIFIED BY '你的新密码';
```
即可完成修改密码
### 数据库和数据表管理基本操作
```mysql
--库操作
SHOW DATABASES;
CREATE DATABASE test;
DROP DATABASE test;
--表操作
SHOW TABLES;
DESC tb_tmp1;
DROP TABLE tb_tmp1;
--查看创建表的SQL语句
SHOW CREATE TABLE tb_tmp1;
--修改表->增加列
ALTER TABLE tb_tmp1 ADD <col_name> <col_type> <col_attrs>
--修改表-->修改列
ALTER TABLE tb_tmp1 CHANGE <col_from_name> <col_to_name> <col_to_attrs>
--修改表-->删除列
ALTER TABLE tb_tmp1 DROP <col_name>
```
创建【删除、修改】数据库、表结构
```mysql
--创建数据库
SHOW DATABASES;
CREATE DATABASE test;
USE test;

--创建数据表
create table tb_tmp1( id INT(11), name VARCHAR(25), class_id INT(11));
create table if not exists tb_tmp2(
  id INT(11) UNSIGNED PRIMARY KEY AUTO_INCREMENT, 
  name VARCHAR(25) NOT NULL, --VARCHAR必须赋予长度，否则语法报错
  class_id INT(11) NOT NULL)
  
--修改表结构-添加字段
ALTER TABLE tb_tmp1 ADD gender VARCHAR(2);
ALTER TABLE tb_tmp1 ADD score FLOAT;
--修改表名
ALTER TABLE tb_tmp1 RENAME TO tb_tmp2;
--修改字符集
ALTER TABLE tm_tmp1 CHARACTER SET gb2312  DEFAULT COLLATE gb2312_chinese_ci;
--查看表结构
SHOW tables;
DESCRIBE tb_tmp1;

--删除数据库
drop database test;
--删除数据表
drop table tb_tmp1;
```
### MySQL插入数据
插入数据
```mysql
INSERT INTO tb_tmp1 (field1, field2, ...) VALUES (val1, val2, ...);
```
批量插入
```mysql
# 按行插入
sql = 'insert into tb_tmp1 values(%s, %s, %s, %s)'
for xxx:
	 cur.execute(sql, xxx)
# 一次性插入
data = []
for xxx:
    data.append(xxx)
cur.executemany(sql, data)
从文件中载入
LOAD DATA LOCAL INFILE 'dump.txt' INTO TABLE mytbl --此处TABLE一定不可省略
  -> FIELDS TERMINATED BY ':'
  -> LINES TERMINATED BY '\\r\\n'
  (<field_name1>, <field_name2>, ..);

```
### MySQL查询数据
查询和排序
```mysql
--基本查询
select * from tb_tmp1;
--条件查询
select * from tb_tmp1 where score > 80;
select * from tb_tmp1 where score > 80 or gender = 'M';
--投影查询
SELECT id, score points, name FROM tb_tmp1 WHERE gender = 'M';
--排序
SELECT id, name, gender, score FROM tb_tmp1 ORDER BY score;
SELECT id, name, gender, score FROM tb_tmp1 ORDER BY score DESC;
--追加列执行多重排序
SELECT id, name, gender, score FROM tb_tmp1 ORDER BY score DESC, gender;
```
分页查询
```mysql
一般默认1-100条为第1页，101-200为第二页，以此类推；
LIMIT <M> OFFSET <N> M表示每页显示数量，OFFSET为查询起始位置
LIMIT M 总是设定为pageSize; OFFSET <N>总是设定为pageSize * (pageIndex-1)
--分页查询：
SELECT id, name, gender, score FROM tb_tmp1 ORDER BY score DESC LIMIT 3 OFFSET 20;
```
聚合查询
```mysql
# 对于统计总数、平均数这类计算，SQL提供了专门的聚合函数，使用聚合函数进行查询就是聚合查询

SELECT COUNT(*) FROM tb_tmp1;
--聚合结果增加列名为NUM
SELECT COUNT(*) AS NUM FROM tb_tmp1;
--其余聚合函数
--SUM/AVG/MAX/MIN
SELECT FLOOR(COUNT(*)/3) FROM tb_tmp1;
```
分组聚合查询
```mysql
SELECT COUNT(*) as num FROM tb_tmp1 GROUP BY class_id;

--分组结果一同展示
SELECT class_id, COUNT(*) as num FROM tb_tmp1 GROUP BY class_id;
--下述代码不符合规范，查询错误==>分组聚合查询列必须在分组列之内
SELECT name, class_id, COUNT(*) as num FROM tb_tmp1 GROUP BY class_id;
--多列分组
SELECT class_id, gender, COUNT(*) num FROM tb_tmp1 GROUP BY class_id, gender;
```
多表查询
```mysql
# 笛卡尔查询
select * from tb_tmp1, tb_tmp2;
--上述代码返回两个表的乘积，又称笛卡尔查询；列数为两个表的列数之和，tb_tmp1的每一行和tb_tmp2的每一行两两拼在一起返回
--exp: 两个表分别有100行，则返回结果为100*100=10000行
# 别名使得查询更为简洁
SELECT
    s.id sid, -- 别名
    s.name,
    s.gender,
    s.score,
    c.id cid, --别名
    c.name cname
FROM tb_tmp1 s, tb_tmp2 c; --别名
```
多表查询的结果集可能非常巨大，要小心使用

连接查询
```
内连接:
  ○ 先确定主表，仍然使用FROM <tb1>语法
  ○ 再确定需要连接的表，使用 INNER JOIN <tb2>语法
  ○ 然后确定连接条件，使用 ON <condition>
  ○ 可选，加上WHERE/ORDER BY等子句
```
```mysql
SELECT s.id, s.name, s.class_id, c.name class_name, s.gender, s.score FROM tb_tmp1 s
INNER JOIN tb_tmp2 c ON s.class_id = c.id;
```
```
右外连接
  ○ RIGHT OUTER JOIN返回右表都存在的行。如果某一行仅在右表存在，那么结果集就会以NULL填充剩下的字段。
左外连接
  ○ LEFT OUTER JOIN则返回左表都存在的行。右表如不存在该行，以NULL填充改行。
全外连接
  ○ FULL OUTER JOIN会把两张表的所有记录全部选择出来，并且，自动把对方不存在的列填充为NULL。
OUTER JOIN语法均和INNER JOIN 一致。
```
子查询
```mysql
select sname from student where
ssex=(select ssex from student where sname='李军')
and
  class=(select class from student where sname='李军');
```
having子句
```mysql
select class from student where
	ssex='man' group by class having count(*) > 1;
```
any & all的使用
```mysql
select * from score where cno='3-105' and degree >
	any(select degree from score where cno='3-245')
  ) order by degree desc; 
```
复制表数据作条件查询
```mysql
select * from score a where degree < (
  select avg(degree) from score b where a.cno=b.cno);
  ```
 这里b表是a表的备份

### 更新数据表
```mysql
UPDATE students SET name='大牛', score=66 WHERE id=1;
-- 查询并观察结果:
SELECT * FROM students WHERE id=1;

--一次更新多次记录
UPDATE students SET name='小牛', score=77 WHERE id>=5 AND id<=7;
-- 查询并观察结果:
SELECT * FROM students;

--更新字段时使用表达式
UPDATE students SET score=score+10 WHERE score<80;
-- 查询并观察结果:
SELECT * FROM students;

--WHERE条件未匹配到任何记录时UPDATE语句不会报错，也不会有任何记录更新
UPDATE students SET score=100 WHERE id=999;
-- 查询并观察结果:
SELECT * FROM students;

--UPDATE可以没有WHERE条件，此时整个表的所有记录都会被更新
UPDATE students SET score=60;
```
### 删除数据表记录
```mysql
--删除单条记录
DELETE FROM students WHERE id=1;

--删除多条记录
DELETE FROM students WHERE id>=5 AND id<=7;

--未匹配到，不会报错，也不执行删除
DELETE FROM students WHERE id=999;
```
### 查询数据和索引大小
```mysql
# 重点使用内部的SQL语句
def query_table_size(cursor, database, table_name):
    # TABLE_SCHEMA: 数据库名  TABLE_NAME：表名
    sql = "use information_schema;"
    cursor.execute(sql)
    sql = "select concat(round(sum(DATA_LENGTH / 1024 / 1024), 2), 'MB') as data from TABLES where table_schema = '{}' and table_name = '{}'".format(database, table_name)
    cursor.execute(sql)
    r = cursor.fetchall()
    print(r)

def query_index_size(cursor, database, table_name):
    # TABLE_SCHEMA: 数据库名  TABLE_NAME：表名
    sql = "use information_schema;"
    cursor.execute(sql)
    sql = "SELECT CONCAT(ROUND(SUM(index_length)/(1024*1024), 2), ' MB') AS 'Total Index Size' FROM TABLES  WHERE table_schema = '{}' and table_name='{}';".format(
        database, table_name)
    cursor.execute(sql)
    r = cursor.fetchall()
    print(r)
```

### SQL索引
sql索引类型
```
  ○ 普通索引：普通索引（由关键字KEY或INDEX定义的索引）的唯一任务是加快对数据的访问速度。因此，应该只为那些最经常出现在查询条件（WHEREcolumn=）或排序条件（ORDERBYcolumn）中的数据列创建索引。只要有可能，就应该选择一个数据最整齐、最紧凑的数据列（如一个整数类型的数据列）来创建索引。
  ○ 唯一索引：普通索引允许被索引的数据列包含重复的值。比如说，因为人有可能同名，所以同一个姓名在同一个“员工个人资料”数据表里可能出现两次或更多次。如果能确定某个数据列将只包含彼此各不相同的值，在为这个数据列创建索引的时候就应该用关键字UNIQUE把它定义为一个唯一索引。这么做的好处：一是简化了MySQL对这个索引的管理工作，这个索引也因此而变得更有效率；二是MySQL会在有新记录插入数据表时，自动检查新记录的这个字段的值是否已经在某个记录的这个字段里出现过了；如果是，MySQL将拒绝插入那条新记录。也就是说，唯一索引可以保证数据记录的唯一性。事实上，在许多场合，人们创建唯一索引的目的往往不是为了提高访问速度，而只是为了避免数据出现重复。
  ○ 主键索引：主键索引是唯一索引的特殊类型。数据库表通常有一列或列组合，其值用来唯一标识表中的每一行。该列称为表的主键。在数据库关系图中为表定义一个主键将自动创建主键索引，主键索引是唯一索引的特殊类型。主键索引要求主键中的每个值是唯一的。当在查询中使用主键索引时，它还允许快速访问数据。
```
```mysql
--查看索引
SHOW INDEX FROM table_name;
--创建普通索引
CREATE INDEX indexName ON table_name (column_name);
--添加普通索引
ALTER table tableName ADD INDEX indexName(columnName);
--删除索引
DROP INDEX [indexName] ON mytable; 
--创建前缀索引
ALTER TABLE table_name ADD KEY(column_name(prefix_length));
--创建唯一索引
CREATE UNIQUE INDEX index_name ON table_name (column_name);
```
### SQL视图
在控制台里创建视图
```mysql
create view tabl2 as select t.entity_name, t.entity_tag, t.property, n.entity_name as tgt_name, n.entity_tag as tgt_tag from tabl as t inner join nodes n on t.tgt_ent_id=n.entity_id;
```
删除视图
```mysql
drop view tabl2;
```
### Python MySQL使用永久连接
```py
# _*_ coding:utf-8 _*_

"""
@Time: 2022/6/18 5:22 下午
@Author: jingcao
@Email: xinbao.sxb@alibaba-inc.com
"""

import sys, pymysql, traceback
import time
import traceback

from ab.utils import logger


class MysqlEngine:
    def __init__(self,
                 host='localhost',
                 user='root',
                 password='ssss',
                 database='',
                 port=3306,
                 charset='utf8',
                 system='Linux'
                 ):
        self.host = host
        self.user = user
        self.password = password
        self.db = database
        self.port = port
        self.charset = charset
        self.conn = None
        self.system = system
        self._conn()
    
    def _conn(self):
        try:
            if self.system == 'Linux':
                self.conn = pymysql.connect(
                    host=self.host,
                    user=self.user,
                    password=self.password,
                    database=self.db,
                    port=self.port,
                    charset=self.charset
                )
            else:
                self.conn = pymysql.connect(
                    host=self.host,
                    user=self.user,
                    password=self.password,
                    database=self.db,
                    port=self.port,
                    charset=self.charset,
                    unix_socket="/tmp/mysql.sock"
                )
            return True
        except Exception as e:
            err_msg = traceback.format_exc()
            logger.error(err_msg)
            return False
    
    def _reConn(self, num=10000, stime=5):  # 重试连接总次数为1天,这里根据实际情况自己设置,如果服务器宕机1天都没发现就......
        _number = 0
        _status = True
        while _status and _number <= num:
            try:
                self.conn.ping()  # cping 校验连接是否异常
                _status = False
            except:
                if self._conn() is True:  # 重新连接,成功退出
                    _status = False
                    break
                _number += 1
                time.sleep(stime)  # 连接不成功,休眠3秒钟,继续循环，知道成功或重试次数结束
    
    def select(self, sql=''):
        try:
            # self._reConn()
            self.cursor = self.conn.cursor()
            self.cursor.execute(sql)
            result = self.cursor.fetchall()
            self.cursor.close()
            return result
        except Exception as e:
            err_msg=traceback.format_exc()
            logger.error(err_msg)
            return False
    
    def select_limit(self, sql='', offset=0, length=20):
        sql = '%s limit %d , %d ;' % (sql, offset, length)
        return self.select(sql)
    
    def query(self, sql=''):
        try:
            self._reConn()
            self.cursor = self.conn.cursor()
            self.cursor.execute("set names utf8")  # utf8 字符集
            result = self.cursor.execute(sql)
            self.conn.commit()
            self.cursor.close()
            return (True, result)
        except Exception as e:
            err_msg = traceback.format_exc()
            logger.error(err_msg)
            return False
    
    def close(self):
        self.conn.close()


if __name__ == '__main__':
    my = MysqlEngine('localhost', 'root', 'ssss', 'medical_kg', 3306, system='MacOS')
    #
    r = my.select_limit('select * from nodes', 1, 1)
    print(r)

    # my.close()
```
### 数据库三大范式
数据库设计的三大范式-1 INF

数据表中所有字段都是不可分割的原子值
```mysql
create table student(
  id int primary key,
  name varchar(20),
  address varchar(30)
  );
  
  insert into student2 values(1, 'zhangsan', 'zhongguo sichuan chengdu')
  insert into student2 values(2, 'lisi', 'zhongguo anhui hefei')

# 字段值还可以继续拆分的，就不满足第一范式，如上面的address，可进一步拆分；
# 但无需一定满足，需根据实际开发需求决定；
```

数据库设计的三大范式-2 INF

满足第一范式前提下，除主键外的每一列都必需完全依赖于主键；如果出现不完全依赖，只可能发生在联合主键的情况下；
```mysql
create table student(
  id int primary key,
  name varchar(20),
  address varchar(30)
  primary key(id, name);
  );
  # 这种情况下不满足第二范式，可以考虑拆为多个表
```
数据库设计的三大范式-3 INF

3 INF前提条件为 2 INF，除开主键列的其它列之间不能有传递依赖关系；

### 实用SQL语句
```mysql
--如果我们希望插入一条新记录（INSERT），但如果记录已经存在，就啥事也不干直接忽略，此时，可以使用INSERT IGNORE INTO ...语句：

INSERT IGNORE INTO students (id, class_id, name, gender, score) VALUES (1, 1, '小明', 'F', 99);

--如果想要对一个表进行快照，即复制一份当前表的数据到一个新表，可以结合CREATE TABLE和SELECT：
CREATE TABLE students_of_class1 SELECT * FROM students WHERE class_id=1;


--以下为一个实战案例，07和06两个分区表冗余存储，现仅想从07中取出增量部分
select distinct url from( 
select url, max(source)over(partition by url) as s1 from (
select distinct url,0 as source from yuzhi.policy_table where pt='20211007'
union ALL 
select distinct url,1 as source from yuzhi.policy_table where pt='20211006'
 ) foo) where s1=0
);

```
### SQL连接池
连接池的使用
```py
# _*_ coding:utf-8 _*_

"""
@Time: 2022/7/26 4:34 下午
@Author: jingcao
@Email: xinbao.sxb@alibaba-inc.com
"""
import time
from ab.utils import logger
import mysql.connector.pooling


dbconfig = {
    "host":"127.0.0.1",
    "port":"3306",
    "user":"root",
    "password":"123456",
    "database":"test",
}


class MySQLPool(object):
    """
    create a pool when connect mysql, which will decrease the time spent in
    request connection, create connection and close connection.
    """
    def __init__(self, host="172.0.0.1", port="3306", user="root",
                 password="123456", database="test", pool_name="mypool",
                 pool_size=3):
        res = {}
        self._host = host
        self._port = port
        self._user = user
        self._password = password
        self._database = database
        
        res["host"] = self._host
        res["port"] = self._port
        res["user"] = self._user
        res["password"] = self._password
        res["database"] = self._database
        self.dbconfig = res
        self.pool = self.create_pool(pool_name=pool_name, pool_size=pool_size)
        
        def create_pool(self, pool_name="mypool", pool_size=3):
            """
            Create a connection pool, after created, the request of connecting
            MySQL could get a connection from this pool instead of request to
            create a connection.
            :param pool_name: the name of pool, default is "mypool"
            :param pool_size: the size of pool, default is 3
            :return: connection pool
            """
            pool = mysql.connector.pooling.MySQLConnectionPool(
                pool_name=pool_name,
                pool_size=pool_size,
                pool_reset_session=True,
                **self.dbconfig)
            return pool
        
        def close(self, conn, cursor):
            """
            A method used to close connection of mysql.
            :param conn:
            :param cursor:
            :return:
            """
            cursor.close()
            conn.close()
            
            def execute(self, sql, args=None, commit=False):
                """
                Execute a sql, it could be with args and with out args. The usage is
                similar with execute() function in module pymysql.
                :param sql: sql clause
                :param args: args need by sql clause
                :param commit: whether to commit
                :return: if commit, return None, else, return result
                """
                # get connection form connection pool instead of create one.
                conn = self.pool.get_connection()
                cursor = conn.cursor()
                if args:
                    cursor.execute(sql, args)
                else:
                    cursor.execute(sql)
                    if commit is True:
                        conn.commit()
                        self.close(conn, cursor)
                        return None
                    else:
                        res = cursor.fetchall()
                        self.close(conn, cursor)
                        return res
                    
                    def executemany(self, sql, args, commit=False):
                        """
                        Execute with many args. Similar with executemany() function in pymysql.
                        args should be a sequence.
                        :param sql: sql clause
                        :param args: args
                        :param commit: commit or not.
                        :return: if commit, return None, else, return result
                        """
                        # get connection form connection pool instead of create one.
                        conn = self.pool.get_connection()
                        cursor = conn.cursor()
                        cursor.executemany(sql, args)
                        if commit is True:
                            conn.commit()
                            self.close(conn, cursor)
                            return None
                        else:
                            res = cursor.fetchall()
                            self.close(conn, cursor)
                            return res
                        
                        def init_db_conn_engine(db_cfg, system='Linux'):
                            import re
                            db_elems = re.split('[:@/]', db_cfg)
                            if len(db_elems) != 5:
                                logger.error("env db config error!")
                                return None
                            user, pswd, addr, port, db_name = db_elems
                            config_dict = {'host': addr, 'user':user, 'password': pswd, 'database': db_name, 'port': int(port)}
                            engine = MySQLPool(**config_dict)
                            return engine
                        
                        if __name__ == "__main__":
                            port = 3306
                            host = 'rm-bp1yxypl1bi8z37s6fo.mysql.rds.aliyuncs.com'
                            user = 'dmr_test_db'
                            paswd = 'Aliyun_dmr_test_db'
                            db = 'emr_parse_util'
                            
                            config_dict = {
                                "host": host,
                                "user": user,
                                "password": paswd,
                                "database": db,
                                "port":3306
                            }
                            mysql_pool = MySQLPool(**config_dict)
                            sql = "SELECT id,content FROM hp_emr_record WHERE import_type=1 AND org_name='47226007-0' limit 10"
                            
                            
                            # test...
                            while True:
                                t0 = time.time()
                                for i in range(10):
                                    r = mysql_pool.execute(sql)
                                    print(i,r)
        print("time cousumed:", time.time() - t0)
```
### PostgreSQL部分
安装
```
参考https://juejin.cn/post/6917861478926123021
```