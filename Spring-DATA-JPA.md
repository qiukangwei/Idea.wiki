CascadeType.PERSIST

级联新增，保存父对象时会新建其中包含的子对象

 

CascadeType.MERGE

级联修改，保存父对象时会更新其中所包含的子对象数据

 

CascadeType.REMOVE

级联删除，当删除关联关系时会将子对象的数据删除

 

CascadeType.REFRESH

级联刷新，保存关联关系时会更新子对象和数据库中一致(意思是你在父对象中添加一个只包含ID的子对象，也可以保存进去)

 

CascadeType.ALL

-------------------------------------------------分割线--------------------------------------------------------

接口约定命名规则
And

Or

IS,Equals

Between

lessThan

lessThanEquals

GreaterThan

GreaterThanEquals

After

Before

IsNull

Like

Not

In

Notin

True

False

StartingWisth        查询以X开头

EndingWith           查询以X结尾

Containing           查询以含X的结果

-------------------------------------------------分割线------------------------------------------------------
利用jpa的entityManager 执行sql 并执行

其中：

EntityManager.createNativeQuery(SQL)返回的是Object对象

entityManager.createNativeQuery(SQL,WebInfo.class)返回的是映射后的实例对象

Query.getSingleResult() 执行SQL语句，返回一个查询结果，常用的还有以下方法

Query.getResultList() () 执行SQL语句，返回一个List集合

Query.getFirstResult() () 执行SQL语句，返回一个系列结果集合的第一个