Welcome to the principle wiki!
一  HashMap

   1、jdk1.7数组+链表（16个元素）,jdk1.8数组+链表（8个元素）+红黑树
   2、扩容机制，出现hash碰撞且到达0.75因子
   3、put源码 -new HashMapEntry(),在每个数组元素上都有一个链表结构，当数据被Hash后，得到数组下标，把数据放在对应下标元素的链表上

二  Binder和Linux进程通讯

   1、binder由 client、sm、service