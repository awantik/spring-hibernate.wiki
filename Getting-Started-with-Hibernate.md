### Steps
* Create a POJO.
* Have an id field here.
* @Entity on the class - When hibernate sees the @Entity, it creates a corresponding database table for that class.
* Hibernate uses the field annotated with @Id as primary key.
* @GeneratedValues tells Hibernate/Database how to generate value value for the primary key.

### Using hibernate in application
* Create sessionFactory object.
* Get session out of it.

### SessionFactory
* Based on Factory Design Pattern. 
* Capable of generating objects.
* In this case capable of creating session objects.

### Sessions
* They have all the information required to access database.
* Placeholder for all the objects that will be mapped to database.
* On doing commit, all the objects will be mapped to database.

## DEMO


## Terminology
* Persistent Object - Objects along with which you call save() or persist().

### save
* Used to save entity in database
* Issue: If we use this without transaction & we have cascading between entities, then only primary key gets save unless we flush the session.

> For example, Employee have address. Employee & Address gets saved to different table. If we use save() without doing session.flush()/close(), only primary key gets saved not others.

* We should not use save outside transaction boundaries.
* save() method returns generated id immediately, this is possible because primary object is saved as soon as save method is invoked
* If there are other objects mapped to the primary object, they gets saved at the time of committing transaction.
* For the objects in persistent state, save updates the data through update query. This happens when tx.commit() is done.
* save() load entity object to persistent context.

### persist
* Similar to save() & persist() adds entity object to persistent context.
* Persist itself takes care of cascaded objects. That means the related objects.
* Persist doesn't return anything, persist object is used to get generated identifier.

### saveOrUpdate
* This results into insert or update queries based on data. If the data is present in the database, update will be executed.
* We can use saveOrUpdate without transaction, but issue will mapped objects.
* adds entity objects to persistent cotext & track any further changes. Any further changes can be persisted using persist.

### update
* Should be used only when you know that you are updating the entity information.
* Update doesn't return anything.

### Merge
* Used to update existing values.
* This method creates a copy from the passed entity object & return it.
* This means the returned object is different from passed object.
* Return object can be tracked for further changes but passed object cannot.

 
     Employee emp = (Employee) session.load(Employee.class, 1L);
     emp.age = 66;
     emp.addr.name = "bangalore";
     Transaction tx = session.beginTransaction();
     Employee emp1 = session.merge(emp);
     //emp1 is tracked for changes
     //emp is not tracked for changes
     emp1.age = 100
     emp.age = 50
     tx.commit()
     session.close()


### session.load(Student.class,1L)
This is to bring persistent object as entity
1. This always return a proxy object.
2. Proxy Object - hibernate will always prepare some fake object with a id (1L) in memory without hitting db.
3. Delay's memory access
4. It won't populate other member information like name & salary.
5. The other information will be populated only when we try to retrieve the other properties.
6. If row is null, it returns ObjectNotFoundException

     Employee e1 = (Employee) session.load(Employee.class, 45L);
     if ( e1  !=  null ){
	System.out.println("E1 present");
     }
     
     Hibernate database query don't happen & log printed 
     

### session.get(Student.class,1L)
This is to bring persistent object as entity
1. It hits database immediately & returns the original object.
2. If row is null, it returns null 

    Employee e1 = (Employee) session.get(Employee.class, 35L);
    if ( e1  !=  null ){
	System.out.println("E1 present");
    }

    Hibernate database query happens & log not printed

### Performance
1. Load will do little better but if object is not found, it throws exception.

### When to use
Use get to check if entity is existing in db & load only when you are sure that entity is existing & entity non-existing is not an option.
 
***
Compounded Primary Key
***

## Introduction
Not only one key, but group of keys together working as primary key. This is known as compounded primary key.

### Terms expected to be known
* Serializable - Marker Interface. A class implementing this is capable of converting object into bitstream. This is required since primary key comparison will be done in database.


### There are 3 ways to achieve it
* Annotating members of primary key with @Id
* Create a separate class with Primary Key Elements & use @EmbeddedId
* Using Embeddable class

### 1st Approach
* Annotating each member with @Id
* Mentioning the Id class with @IdClass
* Id Class should always be serializable 
* Constructor, setter-getter, equals & hashcode implemented.
* Mostly converting existing stuff into compounded primary key

### 2nd Approach
* Annotating the primary key with @EmbeddedId
* Primary class should be serializable
* Constructor, setter-getter, equals & hashcode implemented.
* Absolutely nothing needs to be mentioned in Key Class. 
* Mostly primary class definition library is not editable

### 3rd Approach
* Annotate the Primary Key class with @Id
* Primary Key Class should be @Embeddable & Serializable 
* Constructor, setter-getter, equals & hashcode implemented.

Notes:
* Embedded Class should be serializable 
* Should have implemented constructors, setter-getters, hashcode & equals

***
## DEMO
***

### One to One mapping

DEMO - Email & Mesg Demo

### One to Many mapping

DEMO - 

### Many to Many mapping

DEMO - Meeting & Employee