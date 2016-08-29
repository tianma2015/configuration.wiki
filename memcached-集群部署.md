什么是Memcached
Memcached 是一个高性能的分布式内存对象缓存系统，用于动态Web应用以减轻数据库负载。它通过在内存中缓存数据和对象来减少读取数据库的次数，从而提供动态、数据库驱动网站的速度。
Memcached基于一个存储键/值对的HashMap，它并不提供冗余（复制其HashMap条目），当某个服务器停止运行或崩溃了，所有存放在服务器上的键/值对都将丢失。但目前Memcached的客户端和代理程序可以提供多服务器的并联方式，可以提供一定的处理能力。
Memcached与其他分布式缓存的区别
Memcached与其它常用的分布式缓存（例如EhCache、OSCache、JBoss Cache）最主要的区别在于Memcached采用集中式缓存方式（即一台或多台缓存服务器为所有应用系统提供缓存能力），自身不提供集群能力，不提供缓存复制功能；而其他分布式缓存系统采用分布式缓存方式，各个应用系统内部提供数据缓存的能力，多个缓存间采用组播或点对点的方式进行缓存同步。
在性能上来看，Memcached比其它分布式缓存系统低一半以上（未考虑大量数据在其它缓存系统进行复制的影响）；但从管理方面来看，Memcached的缓存采用集中管理的模式，应用系统可以水平扩展，而其它分布式缓存在水平扩展的同时，必须同时调整缓存复制策略，一旦应用服务器节点大量扩展，对于缓存服务器间的数据复制将成几何数增加。

下载 ：
* wget http://cloud.github.com/downloads/libevent/libevent/libevent-2.0.21-stable.tar.gz
* wget http://memcached.googlecode.com/files/memcached-1.4.15.tar.gz  
* wget http://memagent.googlecode.com/files/magent-0.5.tar.gz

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
10.magent工作方式
  1）get操作，先到普通mem上读取；如果失败，再到备份mem上读取(即服务器失效会导致两次读，不过只是特殊情况下的处理，可以接受)
  2）如果一次get多个key的值，会逐个执行1中的步骤
  3）delete,incr,decr,add,set,replace,prepend,append,cas，同时操作{普通mem,备份mem}
    * 写操作：先操作备份men，再操作普通mem
    * 不关联两者之间操作的成功/失败
  4）client从magent上断开，不影响magent保持与集群server的链接
  5）建议：client和magent部署在一起，client通过127.0.0.1访问magent时，效率会更高
11.magent命令参数
  -h this message
  -u uid
  -g gid
  -p port, default is 11211. (0 to disable tcp support)
  -s ip:port, set memcached server ip and port
  -b ip:port, set backup memcached server ip and port
  -l ip, local bind ip address, default is 0.0.0.0
  -n number, set max connections, default is 4096
  -D don’t go to background
  -k use ketama key allocation algorithm
  -f file, unix socket path to listen on. default is off
  -i number, max keep alive connections for one memcached server, default is 20
  -v verbose
12.telnet测试memcached
  【】$ telnet 127.0.0.1 11211
   Trying 127.0.0.1...
   Connected to njdyw (127.0.0.1).
   Escape character is '^]'.
   set zhang 0 10 3
   bar
   STORED
   get zhang
   VALUE zhang 0 3
   bar
   END

