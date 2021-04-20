一  JVM

* 
  1、jvm包括一套字节码指令集、一组寄存器、一个栈、一个垃圾回收、堆和一个存储方法域。
  2、内存空间：方法区、堆、方法栈、本地方法栈、PC寄存器。
  3、jvm中一次完整的GC,对象诞生即新生代-->eden,在进行minor gc过程中，如果依旧存活移动到from,变成survivor。
     进行标记代数，如此检查，晋升为老年代。
  4、jvm内存区域

*
      A 线程私有区域
        a程序计数器:是唯一个在虚拟机中没有规定oom的情况的区域.每个线程都有一个独立的程序计数器，是当前线程执行字节码的指示器。
        b虚拟机栈:  每个方法被执行时都会创建一个栈帧用于存储局部变量、操作数栈、动态链接、方法出口等信息。每个方法调用直至执行完成的过程，就对应着一个栈帧在虚拟机栈中的
                   入栈到出栈的过程。
      C 本地方法区
      B 线程共享区域
        aJava堆:运行使数据区，创建对象和数组都保存在堆内存中。
        b方法区/永久代: 永久代：用于存储jvm加载的类信息、常量、静态变量、即使编译器编译后的代码，HotSpotvm把GC分代收集扩展至方法区，即使用Java堆的永久代来实现方法区
      D 直接内存

  5、垃圾回收与算法

* 
     A根搜索算法：通过一系列成为GCRoot，向下搜索当一个对象到任何GCRoot没有引用链时，即被回收。GCRoot --> JVM栈中的引用、方法去中的静态、常量引用、JNI引用。
     B垃圾收集算法：标记清楚、复制、标记整理、分代收集。收集器：seriol、ParNew、seriol old pael old。

  6、内存模型

* 
     A 内存屏障：保障执行顺序和可见性的一条CPU指令。
     B 重排序: 为了提高性能、编译器和处理器会进行重排。
     C Happen-before:操作间的执行顺序关系。
     D 主内存：共享变量存储的区域即是主内存。
     E 工作内存:每个线程copy的本地内存，存储了改线程的读写。

二 四种引用类型

* 
  1、强引用
  2、软引用：SoftReference内存不足时,会回收。
  3、弱引用：WeakReference 垃圾回收机制启动，就回收。
  4、虚引用：跟组对象被垃圾回收的状态。

三 Java IO/NIO 

* 
  1、java nio实际就是多路复用的io.io是基于字节流和字符流操作的。
  2、nio: channel、buffer、selector。nio基于通道和缓冲区进行的。
     BIO是同步阻塞式IO，就是传统的IO.AIO是NIO的升级版也叫NIO2,实现了异步非阻塞。

四 JVM类的加载机制

* 
  1、加载、验证、准备、解析、初始化

五 集合

* 
  1、ArrayList:有序、重复，查询速度块、增删慢。底层是RandomAccess快速随机访问，内存地址上是分开的。
  2、LinkedList:有序、重复，底层使用双向循环，查慢、增删块，链表支持顺序访问。
  3、set:hashset、treeset无序、不重复。
  4、map:hashTable底层hash线程安全，key、value都不为null。treeMpa底层二叉树。

六 多线程

*
  1、线程创建方式
  A 继承Thread类
  B 实现Runable接口
  C Callable有返回值的的线程

  2、四种线程池 (两种开启方式：subumit有返回值、 execute没有)

* 
  A newCachedThreadPool
  B newFixedThreadPool:固定线程数的线程池
  C newScheduledThreadPool:延迟线程池
  D newSingleThreadExecutor:保证所有任务按照任务欧提交顺序，数据存储、防止同一张表同一条数据

  3、线程生命周期
  new - runable - runing - blocked - dead

  4、阻塞状态

* 
  A 等待阻塞: 运行线程执行o.wait（），jvm会把该线程放入等待队列
  B 同步阻塞: lock-锁池
  C 其它阻塞: 执行sleep或join方法时、或者发生了I/O请求时，jvm会把该线程置为阻塞状态
