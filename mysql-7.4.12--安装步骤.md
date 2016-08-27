官网下载mysql-cluster-gpl-7.4.12-linux-glibc2.5-x86_64.tar.gz.tar.gz

1. tar 解压文件
2. 拷贝到/usr/local,ln -s mysql-cluster-gpl-7.4.12-linux-glibc2.5-x86_64 mysql 
3. groupadd mysql;adduser -r -g mysql mysql
4. chown -R mysql:mysql mysql
5. 执行 ./scripe/mysql_install_db 报错，缺少perl module  Data:dumperk,yum install antoconf 解决问题，可以单独安装（perl-Data-Dumper）
6. ./script/mysql_install_db 初始化成功
7. 删除data 文件中的ib*文件， mysqld_safe 启动  
8. 拷贝my.cnf 到/etc/ 下，在[mysqld] 添加 user=mysql, mysqld 启动,生成mysql.sock 