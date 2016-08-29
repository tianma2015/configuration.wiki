什么是Memcached
Memcached 是一个高性能的分布式内存对象缓存系统，用于动态Web应用以减轻数据库负载。它通过在内存中缓存数据和对象来减少读取数据库的次数，从而提供动态、数据库驱动网站的速度。
Memcached基于一个存储键/值对的HashMap，它并不提供冗余（复制其HashMap条目），当某个服务器停止运行或崩溃了，所有存放在服务器上的键/值对都将丢失。但目前Memcached的客户端和代理程序可以提供多服务器的并联方式，可以提供一定的处理能力。
Memcached与其他分布式缓存的区别
Memcached与其它常用的分布式缓存（例如EhCache、OSCache、JBoss Cache）最主要的区别在于Memcached采用集中式缓存方式（即一台或多台缓存服务器为所有应用系统提供缓存能力），自身不提供集群能力，不提供缓存复制功能；而其他分布式缓存系统采用分布式缓存方式，各个应用系统内部提供数据缓存的能力，多个缓存间采用组播或点对点的方式进行缓存同步。
在性能上来看，Memcached比其它分布式缓存系统低一半以上（未考虑大量数据在其它缓存系统进行复制的影响）；但从管理方面来看，Memcached的缓存采用集中管理的模式，应用系统可以水平扩展，而其它分布式缓存在水平扩展的同时，必须同时调整缓存复制策略，一旦应用服务器节点大量扩展，对于缓存服务器间的数据复制将成几何数增加。

下载 ：

wget http://cloud.github.com/downloads/libevent/libevent/libevent-2.0.21-stable.tar.gz
wget http://memcached.googlecode.com/files/memcached-1.4.15.tar.gz
wget http://memagent.googlecode.com/files/magent-0.5.tar.gz

1. yum install gcc
2. libevent setup: configure --prefix=/usr;make && make install
3. yum install libevent-devel
4. memcached setup: configure --prfix=/usr/local/memcached/ --with-libevent=/usr ;make && make install
5. memcached -m 1 -u root -d -l 192.168.81.128 -p 11211 ;ps -ef|grep mem 查看是否启动成功
6. magent-0.5 setup:mkdir magent-0.5;cp magent-0.5.tar.gz ./magent-0.5 ;tar zxvf magent-0.5.tar.gz;
   # vi ketama.h 
   在开头加入
   #ifndef SSIZE_MAX
   # define SSIZE_MAX      32767
   #endif
   # vim Makefile （magent-0.6版本）
   LIBS = /usr/lib64/libevent.a /usr/lib64/libm.a 改为 LIBS = -lrt /usr/lib64/libevent.a /usr/lib64/libm.a 
   CFLAGS = -Wall -g -O2 -I/usr/local/include $(M64) 改为 CFLAGS = -lrt -Wall -g -O2 -I/usr/local/include $(M64)
   # vim Makefile （magent-0.5版本）
   CFLAGS = -Wall -O2 -g 改为 CFLAGS = -lrt -Wall -O2 -g
   LIBS = -levent 改为 LIBS = -levent -lm
   make
   cp magent /usr/bin/magent
7. 测试memcached是否安装成功：
   启动一个memcached进程
   memcached -m 1 -u root -d -l 192.168.81.128 -p 11211
   ps -ef|grep mem
9. 测试magent是否安装成功：
   启动一个magent进程
   magent -u root -n 51200 -l 192.168.81.128 -p 12000 -s 192.168.81.128:11211
   ps -ef|grep magent
   ps 查看。 



