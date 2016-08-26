1.修改tomcat/conf/server.xml配置文件。
3.<Executor name="tomcatThreadPool" namePrefix="catalina-exec-"  
4.    maxThreads="500" minSpareThreads="400" />   
6.    <Connector executor="tomcatThreadPool"   
7.    port="80" protocol="HTTP/1.1"     
8.    connectionTimeout="20000" enableLookups="false"   
9.    redirectPort="8443" URIEncoding="UTF-8" acceptCount="1000" />   
11.修改tomcat/bin/catalina.bat配置文件为以下。
12.这一句加在
14.rem ---------------------------------------------------------------------------
18.rem Guess CATALINA_HOME if not defined
20.之间的位置,不要加到那些if里面去了,否则不一定会生效.
24.set JAVA_OPTS=-Xms1024m -Xmx1024m -XX:PermSize=128M -XX:MaxPermSize=256m
26.如果有疑问.可以用
28.echo %JAVA_OPTS%>d:\JAVA_OPTS.log
主要修改了maxThreads、acceptCount。Google资料说“如果要加大并发连接数，应同时加大这两个参数。


1。 tomcat的线程数量有待商榷。 thread太多，导致切换过多，性能下降严重。这个数量应该是你单个机器的承载能力， 压力测试下得出的结果。 不可任意加大。一般情况下， 256－512个已经非常高的数值了。 
2。JVM参数配置， 你这个会导致严重的stop world时间。 如果你想应用响应平缓， 一般看你的应用对于临时内存的需求， 一般来说， -Xmn128-256m就够了， 这个要看你的停顿时间的计算， 你把gc的收集打印出来，再研究下， 最大停顿时间。 这个我的BLOG说的比较详细。 你去看看吧。 
3。 -Xss128k 这个参数， 建议你设置成256k, 不然容易造成不够用， 特别是你的程序有比较多的递归行为。 比如排序。 
4。 另外如果想提高内存的性能， 你可以看看大内存设置.不是很好操作， 我没有测试过。 
5。 在性能提升上， 我建议你使用Linux kernel 2.6.22+版本， JAVA6 是不是32位的不是很要紧。这个提升是非常大的。 

32位上， 你对JAVA能配置的内存理解是错误的。 一般来说1。5G的配置， 都可能导致JVM进程出问题， 这个测试我做过， 一般高压力运行2－3天后， JVM会CRASH， 我不是很明白为什么， 有可能JAVA5在CMS的问题导致的。一般建议在32位下配置内存为1280m. 
=================================================================================

Heap Size 最大不要超过可用物理内存的80％，一般的要将-Xms和-Xmx选项设置为相同堆内存分配 (访问量比较大时设为一致)

JVM初始分配的内存由-Xms指定，默认是物理内存的1/64；JVM最大分配的内存由-Xmx指定，默认是物理内存的1/4。默认空余堆内存小于 40%时，JVM就会增大堆直到-Xmx的最大限制；空余堆内存大于70%时，JVM会减少堆直到-Xms的最小限制。因此服务器一般设置-Xms、 -Xmx相等以避免在每次GC 后调整堆的大小。 

非堆内存分配 
JVM使用-XX:PermSize设置非堆内存初始值，默认是物理内存的1/64；由XX:MaxPermSize设置最大非堆内存的大小，默认是物理内存的1/4。 
JVM内存限制(最大值) 
首先JVM内存限制于实际的最大物理内存(废话！呵呵)，假设物理内存无限大的话，JVM内存的最大值跟操作系统有很大的关系。简单的说就32位 处理器虽然可控内存空间有4GB,但是具体的操作系统会给一个限制，这个限制一般是2GB-3GB（一般来说Windows系统下为1.5G- 2G，Linux系统下为2G-3G），而64bit以上的处理器就不会有限制了。(使用java命令测试出支持的最大值)