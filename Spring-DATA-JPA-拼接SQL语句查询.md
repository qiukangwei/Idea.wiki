利用jpa的entityManager 执行sql 并执行

其中：

EntityManager.createNativeQuery(SQL)返回的是Object对象

entityManager.createNativeQuery(SQL,WebInfo.class)返回的是映射后的实例对象

Query.getSingleResult() 执行SQL语句，返回一个查询结果，常用的还有以下方法

Query.getResultList() () 执行SQL语句，返回一个List集合

Query.getFirstResult() () 执行SQL语句，返回一个系列结果集合的第一个