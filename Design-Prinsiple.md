# Why Stream

The only purpose why stream is created is that we want to make it easy to manage the code that you are developing for developer. Stream is sprited by the idea that programe can also be guided to the do work following a pre-recorded action list just like people using a note book or design document.

# How Stream is implemented

Stream framework is briefly composed by two components: 1) Procedure definition tool ; 2) Procedure execution engine and it's facilities.

## Procedure definition tool

A procedure(the things that need to be done as a unit) which is technically abstract as a graph in java model is used to define the work task flows.

Stream framework provides two kinds of approaches to define a procedure； 1）a well designed json strcuct file ; 2) java programe language model.

### Json struct file
> https://github.com/guanxwei/stream/blob/master/core/src/test/resources/graph/ComprehensiveWithAsyncNodeCanceledCase.graph

Manual
A graph(procedure) is constructed with below fields:
#### graphName
   The name of the graph(procedure), for example "PlaceOrderProcedure", which will be used by the workflow engine
to find the graph when executing the procedure.

#### resourceType
    Is deprecated, should always be set as OBJECT.
#### startNode
    The entrance of the procedure, that is the first actiont to be done in the procedure.
#### defaultErrorNode
    The default eorror handle node, when anything wrong happens this action will be done(if the host node's error handle action is not specified).

#### nodes
    The actions to be done in the procedure.

The nodes is composed with a list of nodes, the node is consturcted with below fields:


### Notes
* Procedure or graph definition file should be saved as a file with suffix .graph
* The *.graph file should located with in folder src/main/resources/graph

### Java model

# What can be done on Stream