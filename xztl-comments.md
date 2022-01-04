1 ztl-wca.c 
  pthread_spin_lock (&ucmd->inflight_spin); 同一线程处理，没有必要加锁？


2 linux 锁机制研究 
https://blog.csdn.net/qq_16775293/article/details/107871847

3 未找到线程安全的容器（C++）
  需要自定义实现

4 rocksdb 中需要修改env_zns.cc env_zns_io.cc env_zns.h 等文件，确保map 线程安全

