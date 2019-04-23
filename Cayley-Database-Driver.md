### Cayley Database 

#### How to start work

Instruction for Cayley you can find [here](https://github.com/cayleygraph/cayley/blob/master/docs/Quickstart-As-Application.md). Example of the configuration file for the current (21.04.2019) version of Cayley [here](https://github.com/fenchelfen/gantt-cayley/blob/master/cayley_db/config.yml)


### Class DatabaseDriver

> Our great appreciation to [ziyasal](https://github.com/ziyasal) for his Python client for Cayley [Pyley](https://github.com/ziyasal/pyley) 

#### Setup

First of all, there is a need to specify relations between labels of database and models' classes using types and labels dictionaries
    
     types = {
        "USER": User,
        "GROUP": Group,
        "PROJECT": Project,
        "TASK": Task
    }

    labels = {
        type(User): "USER",
        type(Group): "GROUP",
        type(Project): "PROJECT",
        type(Task): "TASK"
    }

#### def \_\_init\_\_(self, address="")

Address specifies url of Cayley Database  
Default is http://localhost:64210/api/v1/query/gizmo 

#### def get_user_by_id(self, user_id)

Returns User object with given user_id. If such user_id is not present in the database, returns None. 
user_id is an integer value

#### def get_object_by_id(self, object_type, object_id)

Returns object of the given type with the given id. 
If such an object is not present in the database, returns None. 

object_type is a string (e.g., "user", "group", etc.) 

#### def filter_by(self, node_type, value=None)

Returns list of objects of the given **type** if it is an **object type** (e.g., "user", "group", etc.). Values are not considered  
  
or   
  
Returns list of values of the given **type** if it is an **attribute type** with the given value. Allows checking whether the given value is present in the database. 

#### def get_quads(self, label, relation, value):
???? Misha, help

#### def add_object(self, object_)

Adds given object to the database, generates a new id for it

#### def add_objects(self, objects)

Adds given objects to the database, generates new ids for them  
  
objects is a list (may contain objects of different types)

#### def edit(self, old_object, new_object)

Deletes an old version of the object and adds new to the database

#### def delete_object(self, object_)

Deletes the given object from the database

#### def delete_objects(self, objects)

Deletes the given objects from the database

objects is a list (may contain objects of different types)

```Python 
