因为C++ 未提供线程安全的集合， 需要自定义线程安全的map，被rocksdb 使用,替换原有的map 数据结构，给rocksdb的map操作提供统一接口，完成sst到znsfile的映射： 
#ifndef ThreadSafes_h__
#define ThreadSafes_h__

#include <list>

/** @class  CThreadSafeMap
 *  @brief  线程安全map
 */
template<class K, class V>
class CThreadSafeMap
{
public:
    typedef void (*DoWithKey)(K key);
    typedef void (*DoWithValue)(V val);
public:
    /** @fn  void CThreadSafeMap<K, V>::ForEachValue(DoWithValue doSth)
     *  @brief 对map中的每一个val值调用DoWithValue
     *  @param doSth[in] 
     *  @return 
     */
    void ForEachValue(DoWithValue doSth)
    {
        Your_Auto_Guard autolock(&m_tLock);
        std::map<K, V>::iterator it = m_kvMap.begin();
        for (; it!=m_kvMap.end(); it++)
        {
            V& val = it->second;
            doSth(val);
        }
    }

    /** @fn  void CThreadSafeMap<K, V>::Clear()
     *  @brief 清空map
     *  @return 
     */
    void Clear()
    {
        Your_Auto_Guard autolock(&m_tLock);
        m_kvMap.clear();
    }

    /** @fn  V CThreadSafeMap<K, V>::GetValue(K key, V def)
     *  @brief 获取key值对应value值，无则返回默认值
     *  @param key[in] 
     *  @param def[in] 
     *  @return 
     */
    V GetValue(K key, V def)
    {
        Your_Auto_Guard autolock(&m_tLock);
        if (m_kvMap.find(key) != m_kvMap.end())
        {
            return m_kvMap[key];
        }
        return def;
    }

    bool Exist(K key)
    {
        Your_Auto_Guard autolock(&m_tLock);
        return m_kvMap.find(key) != m_kvMap.end();
    }

    /** @fn  void CThreadSafeMap<K, V>::UpdateValue(K key, V val)
     *  @brief 更新key值对应的value值
     *  @param key[in] 
     *  @param val[in] 
     *  @return 
     */
    void UpdateValue(K key, V val)
    {
        Your_Auto_Guard autolock(&m_tLock);
        if (m_kvMap.find(key) != m_kvMap.end())
        {
            m_kvMap[key] = val;  
        }
    }

    /** @fn  void CThreadSafeMap<K, V>::Insert(K key, V val)
     *  @brief 插入键值对
     *  @param key[in] 
     *  @param val[in] 
     *  @return 
     */
    void Insert(K key, V val)
    {
        Your_Auto_Guard autolock(&m_tLock);
        m_kvMap.insert(std::make_pair(key, val));
    }
private:
    Your_Mutex m_tLock;
    std::map<K, V> m_kvMap;
};
#endif // ThreadSafes_h__