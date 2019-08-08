# Why Stream

The only purpose why stream is created is that we want to make it easy to manage the code that you are developing for developer. Stream is sprited by the idea that programe can also be guided to do the work following a pre-recorded action list just like people using a note book or design document.

# How Stream is implemented

Stream framework is briefly composed by two components: 1) Procedure definition tool ; 2) Procedure execution engine and it's facilities.

## Procedure definition tool

A tool suite to define procedure and parse procedures into java language model. Procedure execution engines would follow the steps to complete the all the actions in the procedure.

A procedure(the things that need to be done as a unit) which is technically abstracted as a graph in java model is used to define the work task flows.

Stream framework provides two kinds of approaches to define a procedure； 1）a well designed json strcuct file ; 2) java programe language model.

### Json struct file
> https://github.com/guanxwei/stream/blob/master/core/src/test/resources/graph/ComprehensiveWithAsyncNodeCanceledCase.graph

#### Manual
A graph(procedure) is constructed with several fields, like graphName, nodes, .etc, developers can refer to the code in node configuration for detail.
>
https://github.com/guanxwei/stream/blob/master/core/src/main/java/org/stream/core/helper/NodeConfiguration.java

#### graphName
    The name of the graph(procedure), for example "PlaceOrderProcedure", which will be used by the workflow engine to find the graph when executing the procedure.

#### resourceType
    Is deprecated, should always be set as OBJECT.

#### startNode
    The entrance of the procedure, that is the first actiont to be done in the procedure. Sjould be one of the nodes' nodeName in nodes field.

#### defaultErrorNode
    The default eorror handle node, when anything wrong happens this action will be done(if the host node's error handle action is not specified).

#### nodes
    The actions to be done in the procedure.

The nodes is composed with a list of nodes, the node is consturcted with below fields:

#### nodeName
    The name of node.
#### activityClass
    The action to done, a java class's name, the programe.
    should always be a subclass of Activity or AsyncActivity.
#### successNode
    What to do when the this node return ActivityResult.SUCCESS, should be another node's nodeName.
#### failNode
    What to do when the this node return ActivityResult.FAIL, should be another node's nodeName.
#### suspendNode
    What to do when the this node return ActivityResult.SUSPEND, should be another node's nodeName.
#### checkNode
    What to do when the this node return ActivityResult.UNKNOWN, should be another node's nodeName.
#### asyncDependencies
    Actions should be done asynchronously when executing the current node.
#### intervals
    Optional, only works when AutoScheduledEngine is used to execute the procedure. A list of integer in milliseconds.
Used to specify the times to be delayed when the next time to be retryed(when the current node return SUSPENDE or UNKNOW).
The auto schedule workflow engine will retry a node's action at most 24 times, that is customers could at most specify 24 elements in the list, if less than 24 elements are listed, then the last one will always be picked up as the delay period when the retry times exceeds the elements's size. FOr example [10, 100, 1000, 5000] is listed as the intervals, then the fifth and subsequent retry's delay will always be 5000 milliseconds.

#### actorClass
    Optional, only works when AutoScheduledEngine is used to execute the procedure. Like activityClass the java class's name.
Not like activity class, actor class should always be a subclass of interface Actor. Will be automatically wrapped into a ActorActivity instance.

### Notes
* Procedure or graph definition file should be saved as a file with suffix .graph
* The *.graph file should located with in folder src/main/resources/graph
* The content should be a legal json object, please check them before pushing them to online environments.

### Java model
>
https://github.com/guanxwei/stream/blob/master/core/src/test/java/org/stream/assemble/ProcedureTest.java

Another way to define a procedure, will be compiled to a graph like the json file. For defail please refer to the sample.

## Execution engine
Currently two engines are provides in stream, DefaultEngine and AutoScheduleEngine.
### DefaultEngine
Suitable for the cases that the procedures that could be terminated at any point without any side-effect. It's simple and non-reentranced.

### AutoScheduleEngine
A enhanced execution engine, supports to rerun temporary failure tasks. The engine depends several sub-modules to reserve task information and execution status. Stream framework only define the APIs it needs to operate the actions, users can extends the APIs themselves to fulfill their specific requirements.

AutoScheduleEngine mainly depends on below infrustures, stream provides some default implement some not.
1. Data persist layer object
1. Fifo queue and delay queue
1. Events bus
1. Exucution pool
#### Data persist layer object
    Interface is provides, different users can implement them in different ways according to their own technical stack.
#### Fifo queue and delay queue
    Interfaces are provides, a redis cluster based implement is also provided, users are encourated to implement them too.
#### Events bus
    A kafka based bus is also provides, so that the execution data can be analized in time.
#### Exucution pool
    Interface is defined, a java thread pool basdd implement is also provides.

