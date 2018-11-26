# EQL Example

## Model
```
@Table("UserInfo")
class UInfo : Model {

    mixin MakeModel;

    @AutoIncrement @PrimaryKey 
    int id;


    @Column("nickname")
    string nickName;
    int age;
}

@Table("AppInfo")
class AppInfo : Model {

    mixin MakeModel;

    @AutoIncrement @PrimaryKey 
    int id;


    string name;
    string desc;

}

@Table("LoginInfo")
class LoginInfo : Model
{
    mixin MakeModel;

    @AutoIncrement @PrimaryKey 
    int id;

    int create_time;
    int update_time;
    
    // int uid;
    @JoinColumn("uid",true)
    UInfo uinfo;

    @JoinColumn("appid")
    AppInfo app;
}
```
## Entity
```
    EntityOption option = new EntityOption();
    option.database.driver = "mysql";
    option.database.host = "xxx.xxx.xxx.xxx";
    option.database.port = 3306;
    option.database.database = "eql_test";
    option.database.username = "root";
    option.database.password = "xxxxxxx";

    
    EntityManagerFactory entityManagerFactory = Persistence.createEntityManagerFactory("mysql", option);
    EntityManager em = entityManagerFactory.createEntityManager();
```
## Select Statement
```
       auto query1 = em.createEqlQuery!(UInfo)(" select a from UInfo a ;");
	foreach(d ; query1.getResultList())
	{
		logDebug("UInfo( %s , %s , %s ) ".format(d.id,d.nickName,d.age));
	}

	auto query2 = em.createEqlQuery!(LoginInfo)(" select a,b  from LoginInfo a left join a.uinfo b ;");
	foreach(d ; query2.getResultList())
	{
		logDebug("LoginInfo.UInfo( %s , %s , %s ) ".format(d.uinfo.id,d.uinfo.nickName,d.uinfo.age));
		logDebug("LoginInfo( %s , %s , %s ) ".format(d.id,d.create_time,d.update_time));
	}

	auto query3 = em.createEqlQuery!(LoginInfo)(" select b  from LoginInfo a left join a.uinfo b ;");
	foreach(d ; query3.getResultList())
	{
		logDebug("LoginInfo.UInfo( %s , %s , %s ) ".format(d.uinfo.id,d.uinfo.nickName,d.uinfo.age));

	}

	auto query4 = em.createEqlQuery!(LoginInfo)(" select a.id, a.create_time ,b.nickName  from LoginInfo a left join a.uinfo b where a.id in (:id1,:id2) order by a.id desc limit 0 ,1 ;");
	query4.setParameter("id1",2);
	query4.setParameter("id2",1);
	foreach(d ; query4.getResultList())
	{
		logDebug("Mixed Results( %s , %s , %s ) ".format(d.id,d.create_time,d.uinfo.nickName));
	}

	auto query5 = em.createEqlQuery!(LoginInfo)(" select a, b ,c from LoginInfo a left join a.uinfo b  join a.app c where a.id = :id order by a.id desc;");
	query5.setParameter("id",2);
	foreach(d ; query5.getResultList())
	{
		logDebug("LoginInfo.UInfo( %s , %s , %s ) ".format(d.uinfo.id,d.uinfo.nickName,d.uinfo.age));
		logDebug("LoginInfo.AppInfo( %s , %s , %s ) ".format(d.app.id,d.app.name,d.app.desc));
		logDebug("LoginInfo( %s , %s , %s ) ".format(d.id,d.create_time,d.update_time));
	}
```
## Update Statement
```
       auto update = em.createEqlQuery!(UInfo)(" update UInfo u set u.age = :age where u.id = :id "); // update UInfo u set u.age = 5 where u.id = 2
	update.setParameter("age",2);
	update.setParameter("id",5);
	logDebug(" update result : ",update.exec());
```

## Delete Statement
```
        auto del = em.createEqlQuery!(UInfo)(" delete UInfo u where u.id = :id  "); 
	del.setParameter("id",3);
	logDebug(" del result : ",del.exec());
```