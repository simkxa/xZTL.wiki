1 ztl-wca.c 
  pthread_spin_lock (&ucmd->inflight_spin); 同一线程处理，没有必要加锁？


2 linux 锁机制研究 
https://blog.csdn.net/qq_16775293/article/details/107871847
  2.1） 自旋锁
  2.2） 互斥锁
  2.3） 读写锁
  2.4） RCU 

3 未找到线程安全的容器（C++）
  需要自定义实现

4 rocksdb 中需要修改env_zns.cc env_zns_io.cc env_zns.h 等文件，确保map 线程安全
  rocksdb 代码未下载 

5 需要写一个读，写锁的范例； 

