#  环境说明
•	做为基础数据同步功能，至少必须部署在两个带有Mysql Server的服务器上。
•	要求JDK1.8 或以上的运行环境
 2. 框架概述 
2.1 框架背景
•	xx项目需要稳定而有效的数据同步组件。原系统的数据同步是建立在接口调用来实现同步，每个表都需要两边编写不同的业务逻辑代码同步实现。这样存在大量的开发成本，而且原同步模块并不能保证数据的一至性。所有很需求一个跟业务逻辑无关，通过配置即能实现数据同步的程序来完成xx云端与xx本地的数据同步。
2.2 框架目的
•	实现两个不同数据之间的双向数据准确同步，即使网络断开后重连仍能继续同步。
•	通过配置可以动态的实现需要同步的表及表字段。
•	加入此项目的系统无需额外的编写业务逻辑代码。
 3. 框架原理 
3.1 为每个需要同步的数据表添加用于同步的字段，基于MySql 的触发器机制，当数据发生更新时修改同步字段状态，及更新需要同步的数据表来达到通知服务进行数据更新的功能。
3.2 基于自定义的Netty Socket服务进行Node与Master之间的数据传递
3.3 典型管理系统架构， Master（主节点）+Node（同步节点）
•	Manager 运行时可动态设置同步配置，通过Master 同步到Node
•	Node收到更新配置后扫瞄本地需要更新数据上报给Master进行同步，Master同时返回需要同步的数据给Node.
3.4 新增和修改数据时的活动图
 
 
3.5 一条数据的状态生命周期图
 
3.6 整个服务的原理图如下

 
 
 4. 运行环境要求 
JDK1.8 或以上版本
MySQL 5.5 或以上版本
 
 5. 部署过程 
 数据库初始化 
创建终端认证表 
CREATE TABLE `sync_client` (
`channel` varchar(20) NOT NULL DEFAULT '' COMMENT '渠道号',
`token` varchar(36) NOT NULL DEFAULT '' COMMENT '用于比较的token',
`private_key` varchar(36) NOT NULL DEFAULT '' COMMENT '加密的密钥',
`create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (`channel`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 ROW_FORMAT=COMPACT COMMENT='用于客户端认证';
创建同步配置表 
CREATE TABLE `sync_config` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `channel` varchar(20) NOT NULL DEFAULT '' COMMENT '渠道编号',
  `server_db` varchar(30) NOT NULL DEFAULT '' COMMENT '服务端数据库名',
  `client_db` varchar(30) NOT NULL DEFAULT '' COMMENT '客户端数据库名',
  `table_name` varchar(30) NOT NULL DEFAULT '' COMMENT '要同步的表',
  `columns` varchar(500) NOT NULL DEFAULT '' COMMENT '以,号做隔开的列',
  `roles` tinyint(3) NOT NULL DEFAULT '1' COMMENT '1. s（服务端） to c（客户端）,2. c to s, 3. 1 and 2',
  `last_sync_time` datetime DEFAULT NULL COMMENT '最后更新时间',
  `query_maximum` smallint(6) DEFAULT '100' COMMENT '最大获取同步数',
  PRIMARY KEY (`id`),
  KEY `channel` (`channel`)
) ENGINE=MyISAM AUTO_INCREMENT=3 DEFAULT CHARSET=utf8 ROW_FORMAT=COMPACT;
为要同步的数据表添加同步相关的列
1）进入项目的svn目录 
2）修改tables.txt, 填入要同步的表名
 
3）修改install_tables.bat 的配置，如果没有特殊配置，只需修改sqlUser、sqlPass、sqlHost、sqlDb 这几个值
4）在DOS窗口运行 install_tables.bat 程序完成添加列的工作
 项目搭建 
•	通过eclipse 导入项目
•	设置db.properties文件到访问原数据
•	展开lib目录选中所有的jar文件，右击选择Build Path -->Add to Build Path
 
•	设置配置文件
 clientetc/conf/config.properties 客户端基础配置
clientetc/conf/druid.properties 客户端数据库配置
 clientetc/conf/log4j.properties  客户端log4j配置

 etc/conf/druid.properties           服务端数据库配置
etc/conf/configdruid.properties 服务端[设置]数据配置
etc/conf/log4j.properties log4j    服务端日志配置
etc/conf/ProtocalConfig.xml       服务端基础服务和接口配置
 6. 验证结果 
初始化数据库配置信息 
INSERT INTO `sync_client` VALUES ('test_channel','60f6dc8e-26d6-11e6-8f23-b870f409a570','ssecret', '0000-00-00 00:00:00');
INSERT INTO `sync_config` VALUES (1,'test_channel','yc_sync_test','sync_test','t1','name,pass',3,NULL,100),(2,'test_channel','yc_sync_test','sync_test ','t2','*',2,NULL,100);
#上面两条语句也可以通过parkconfig管理程序来添加
分别在云端和终端创建要同步的表 
CREATE TABLE `t1` ( 
`name` varchar(255) DEFAULT NULL,
`pass` varchar(255) DEFAULT NULL,
`team_id` int(11) NOT NULL,
`other_column` varchar(20) DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;
 
CREATE TABLE `t2` (
`ip` varchar(255) DEFAULT NULL,
`port` varchar(255) DEFAULT NULL,
`team_id` int(11) NOT NULL,
`other_anything` varchar(20) DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;
修改终端基础配置 
#客户端渠道
authenticChannel=test_channel
#在服务端分配的token
authenticToken=60f6dc8e-26d6-11e6-8f23-b870f409a570
#在服务端分配的key
authenticKey=ssecret
#访问后台的域，可以是ip和域名
serverDomain=localhost
#访问后台的端口
serverPort=6401
分别启动服务端与客户端程序
 
 
终端新增数据 
insert into `sync_test`.`t1`(`name`,`pass`) values('cname10','cpass10');
insert into `sync_test`.`t2`(`ip`,`port`) values('c172.168.5.10',6666);
#期望：t1,t2 数据应该同步到服务端
云端新增数据 
insert into `yc_sync_test`.`t1`(`name`,`pass`) values('sname100','spass100');
insert into `yc_sync_test`.`t1`(`name`,`pass`) values('sname200','spass200');
#期望：t1 的第一条数据同步到客户端， t2 不应该同步
修改终端数据 
update `sync_test`.`t1` set `name`='cname010',`other_column`='column1' where `name`='cname10';
update `sync_test`.`t2` set `ip`='c172.168.50.10',`other_anything`='other1',`port`=8888 where `ip`='c172.168.5.10';
#期望：t1,t2的数据应该同步到服务端，t1 的other_column 不应用被同步，t2的 other_anything 应该同步
修改云端数据 
update `yc_sync_test`.`t1` set `name`='sname0100',`other_column`='column010' where `name`='sname100';
update `yc_sync_test`.`t2` set `ip`='s172.168.50.100',`other_anything`='other01',`port`=8888 where `ip`='s172.168.5.100';
#期望：t1 的第一条数据同步到客户端，不包括other_column , t2的数据不同步
删除终端数据 
delete from `sync_test`.`t1` where name ='cname010';
delete from `sync_test`.`t2` where `ip`='c172.168.50.10';
#期望： 云端t1，t2的数据同步删除
删除云端数据 
delete from `yc_sync_test`.`t1` where `name`='sname0100';
delete from `yc_sync_test`.`t2` wehre `ip`='s172.168.50.100';
#期望： t1 在客户端会同步删除，t2没任何操作(因为客户端没有这条数据)
