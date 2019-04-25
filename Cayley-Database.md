### Cayley Database 

#### How to start work

Instruction for Cayley you can find [here](https://github.com/cayleygraph/cayley/blob/master/docs/Quickstart-As-Application.md). Example of the configuration file for the current (21.04.2019) version of Cayley [here](https://github.com/fenchelfen/gantt-cayley/blob/master/cayley_db/config.yml)

#### Structure 

![](https://imgur.com/Tas4GKa.png)

Such structure is consistent with the nature of our project. 
1) Find User who wants to log in. 
2) Find all groups where he is a part of. 
3) Find all the projects of this group.
4) Find all projects' tasks and build a chart

### Class Database Driver

> Our great appreciation to [ziyasal](https://github.com/ziyasal) for his Python client for Cayley [Pyley](https://github.com/ziyasal/pyley) 

#### Setup

First of all, there is a need to specify relations between labels of database and models' classes using types and labels dictionaries
In labels first part of the tuple is a label which is used to identify the type of object in the database, second part indicates quad where this label is placed.   
For example, for user:   
```
user/2 username "Coder" USER .   
user/2 email "some@ya.ru" . 
```

     types = {
        "USER": User,
        "GROUP": Group,
        "PROJECT": Project,
        "TASK": Task
    }

    labels = {
        type(User()): ("USER", "username"),
        type(Group()): ("GROUP" "name"),
        type(Project()): ("PROJECT", "name"),
        type(Task()): ("TASK", "title")
    }

#### Usage

``` Python
def __init__(self, address="") 
``` 

The address specifies url of Cayley Database  
Default is http://localhost:64210/

``` Python
def get_user_by_id(self, user_id)
```

Returns User object with given user_id. If such user_id is not present in the database, returns None. 
user_id is an integer value

``` Python
def get_object_by_id(self, object_type, object_id)
``` 

Returns object of the given type with the given id. 
If such an object is not present in the database, returns None. 

object_type is a string (e.g., "user", "group", etc.) 

``` Python
def filter_by(self, **kwargs)
``` 

Returns list of objects that match given filter arguments. 

Examples:
* driver.filter_by(type="user", username="BestCoder") will return a list containing one User object with username "BestCoder". 
* driver.filter_by(in_group="group/1") will return a list of User objects that are part of group/1 

If objects of different types will have attributes with the same name (e.g. we have Group and Project with attribute "name"), it will return list with objects of different types.

* driver.filter_by(name="somename") will return a list of Project/Group objects that have name "somename". 

``` Python
def add_object(self, object_)
``` 

Adds given object to the database, generates a new id for it

``` Python
def add_objects(self, objects)
```

Adds given objects to the database, generates new ids for them  
  
objects is a list (may contain objects of different types)

``` Python
def edit(self, old_object, new_object)
``` 

Deletes an old version of the object and adds new to the database

``` Python
def delete_object(self, object_)
```

Deletes the given object from the database

``` Python
def delete_objects(self, objects)
```

Deletes the given objects from the database

objects is a list (may contain objects of different types)
