## 1.bean注入方式
~~~
 @Autowired
    private ElasticsearchTemplate elasticsearchTemplate;
~~~


## elasticsearchTemplate 方法如下：
~~~
public boolean createIndex(String indexName)

 public <T> boolean createIndex(Class<T> clazz)

public <T> boolean deleteIndex(String indexName) 

 public <T> boolean deleteIndex(Class<T> clazz)

 public <T> boolean putMapping(Class<T> clazz)

 public <T> T save(Object entity)

 public <T> T get(Object entity) 

  public <T> T get(Serializable id,Class<T> clazz)
 public <T> int delete(Object entity) 

   public <T> int delete(Class<T> entity,Serializable id)

   public <T> int deleteByIds(Class<T> entity,List<?> ids) 

  public <T> T update(Object entity)

  public <T> int update(List<T> entities)

   public <T> T update(Serializable id, Object entity)

<T> List<T> findByIds(Iterable values);

 public <T> int save(List<T> entities)

 public boolean createIndex(String indexName, String alias, int shards, int replicas, String refreshInterval, String indexStoreType)
   public boolean createIndex(String indexName, String alias, int shards, int replicas, int maxResult,String refreshInterval, String indexStoreType)
  public void refresh(String indexName)
  public <T> boolean refresh(Class<T> clazz) 
   public <T> boolean indexExist(String indexName)
 public <T> boolean indexExist(Class<T> clazz)
 public <T> long count(Class<T> clazz) 
 public <T> List<T> findAll(Class<T> clazz)
public <T> List<T> find(QueryCriteria queryCriteria, Class<T> clazz)
  public <T> Page<T> findByPage(QueryCriteria queryCriteria, Class<T> clazz)
public <T> long count(QueryCriteria queryCriteria, Class<T> clazz) 
  public <T> List<Map<String, Object>> aggregate(QueryCriteria queryCriteria, Class<T> clazz)
~~~