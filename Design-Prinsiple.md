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
#### resourceType
#### startNode
#### defaultErrorNode
#### nodes

Notes
* Procedure or graph definition file should be saved as a file with suffix .graph
* The *.graph file should located with in folder src/main/resources/graph

### Java model

# What can be done on Stream