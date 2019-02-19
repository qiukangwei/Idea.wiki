CascadeType.PERSIST

级联新增，保存父对象时会新建其中包含的子对象

 

CascadeType.MERGE

级联修改，保存父对象时会更新其中所包含的子对象数据

 

CascadeType.REMOVE

级联删除，当删除关联关系时会将子对象的数据删除

 

CascadeType.REFRESH

级联刷新，保存关联关系时会更新子对象和数据库中一致(意思是你在父对象中添加一个只包含ID的子对象，也可以保存进去)

 

CascadeType.ALL

-------------------------------------------------分割线---------------------------------------------------------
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

