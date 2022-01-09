12.29 优化xztl 宏定义 & 消除内存浪费
   讨论线上办公模式，制定工作计划

   目前代码足够简化，因为未包含单sector 优化方案， 单sector方案未合入主分支


   Zrocks.c （消除内存浪费）
   下面的代码在ztl-wca.c中已完成类似功能
   ret = xztl_init_thread_ctxs();
    if (ret) {
        pthread_spin_destroy(&zrocks_mp_spin);
        return -1;
    }

    if (xztl_mempool_create(ZROCKS_MEMORY, 0, ZROCKS_BUF_ENTS,
                            ZROCKS_MAX_READ_SZ, zrocks_alloc, zrocks_free)) {
        xztl_exit();
        pthread_spin_destroy(&zrocks_mp_spin);
    }


12.30 分析xztl的锁弊端
1)     当前xztl代码中主要是自旋锁和互斥锁，未考虑读写锁的应用。 
	2)     建议仅在极少路径上加锁，例如系统的初始化等调用频次减少的函数 
	3)     对于高频调用函数，减少调用次数。当前，xztl的元数据持久化部分代码在每次IO操作中路径仍有加锁操作，影响性能 
	4)     部分数据结构，没有锁操作，存在风险，最主要的是rocksdb模块中的map数据结构，这个不是线程安全的 

12.31 修改元数据持久化的锁，确定当前可以用互斥锁的位置
1） 注释掉sync函数中的锁,正确性待验证，但是当前每次sync都加锁，影响性能：
Env_zns_io.cc
  env_zns->filesMutex.Lock();
  if (env_zns->files[filename_] == NULL) {
    env_zns->filesMutex.Unlock();
    return Status::OK();
  }
 env_zns->filesMutex.Unlock();
2）修改管理命令， reset、finish zone时，当前用到的内存资源是全局共享，存在锁竞争的概率较大， 更改为按照当前进程id 获取资源；需要修改
zrocks_trim （zrocks.c ）
zrocks_node_finish(zrocks.c)  这两个函数增加uint16_t tid 参数，获取当前线程的ID，
后续针对每个线程单独分配固定数目的内存资源，承载xnvme_node_mgmt_entry 的内容；
每个线程不用竞争获取资源；
  在ztl_pro_grp_submit_mgmt 每次发送管理命令时，单独启动一个线程， 提高系统的并发性， 消除单线程处理管理命令的瓶颈。

1.4 修改rocksdb 的map 操作， 提供线程安全的锁机制
自定义实现线程安全的模板类， 参考1_4_safe_map的实现，待优化

1.5 排查代码中可以替换读，写锁的可能性
参考文档1_5_读写锁分析（代码待验证），需要排查xztl中的锁是否可以用读，写锁替代

1.6 排查xztl中可以使用RCU锁的范围， 完成RCU锁的测试
参考文档1_6_RCU锁的技术分析

1.7 整理测试代码
基于以上内容整理文档和代码