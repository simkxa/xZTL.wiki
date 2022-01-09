Linux 读写锁分析
（1）读写锁：只有一把锁，但是有两种状态（读，写）

    1）读写锁的三种状态：读锁，写锁，不加锁

    2）读写锁特性（12字）：写锁优先级高，写独占，读共享
1>写模式加锁时，解锁前，所有对该线程加锁的线程都会被阻塞。
 		2>读模式加锁时，如果线程是读加锁则成功，如果线程是写加锁会阻塞。
    3>读锁、写锁并行阻塞时，写锁优先级高，即解锁后优先执行写锁操作。
    3）读写锁非常适合对数据读的次数比写的次数多。

（2）读写锁函数：成功返回0，失败直接返回错误号。
     pthread_rwlock_t类型 用于定义一个读写锁变量
     1）pthread_rwlock_init:初始化一把读写锁
        int pthread_rwolck_init(pthread_rwlock_t*restrict rwlock,const pthread_rwlockattr_t*restrict attr);    
        restrict关键字：只用于限制指针，所有修改该指针指向内存中内容的操作，只能通过本指针来完成，不能通过除本指针之外的其它变量或指针修改。
       参数2：attr表读写属性，通常使用NULL，表示默认属性
2）销毁一把读写锁：pthread_rwlock_destroy

               int pthread_rwlock_destroy(pthread_rwlock_t * rwlock);   

    3)以读方式请求加锁：pthread_rwlock_rdlock

                int pthread_rwlock_rdlock(pthread_rwlock_t * rwlock);   

    4)以写方式请求加锁：pthread_rwlock_rdlock

                int pthread_rwlock_wrlock(pthread_rwlock_t * rwlock);    

     5)解锁：pthread_rwlock_unlock

               int pthread_rwlock_unlock(pthread_rwlock_t * rwlock);   

     6)非阻塞请求读锁:pthread_rwlock_tryrdlock

                int pthread_rwlock_tryrdlock(pthread_rwlock_t * rwlock); 

     7)非阻塞请求写锁:pthread_rwlock_trywrlock

                int pthread_rwlock_trywrock(pthread_rwlock_t * rwlock); 

关于读，写锁在xztl中的可能应用范围: 
1）在给线程分配node的时候， 会对pro->spin 加锁， 因为这个是线程修改内容，因此用读写锁不合适
pthread_spin_lock(&pro->spin);  

2）pthread_spin_lock(&td->ucmd_spin)
第二处加锁是针对ucmd 隶属的线程队列， 这个属于生产者消费者模型，但是两个线程都有对队列的修改操作， 不符合读，写锁的模型假设。