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

#### def """__init__"""(self, address="")

Address specifies url of Cayley Database  
Default is http://localhost:64210/api/v1/query/gizmo 

#### def get_user_by_id(
```Python 
