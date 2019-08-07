# Why Stream

The only purpose why stream is created is that we want to make it easy to manage the code that you are developing for developer. Stream is sprited by the idea that programe can also be guided to the do work following a pre-recorded action list just like people using a note book.

# How Stream is implemented

Stream framework is briefly composed by two components: 1) Procedure definition tool ; 2) Procedure execution engine and it's facilities.

## Procedure definition tool

A procedure(the things that need to be done as a unit) which is technically abstract as a graph in java model is used to define the work task flows. You can imagine a procedure as a design document when a mechanist use it to 

Stream framework provides two kinds of approaches to define a procedure； 1）a well designed json strcuct file ; 2) java programe language model.

### Json struct file

`{
  "graphName":"comprehensive4",
  "resourceType":"OBJECT",
  "startNode":"node1",
  "defaultErrorNode":"node3",
  "nodes":[
    {
      "nodeName":"node1",
      "activityClass":"org.stream.core.test.base.TestActivity",
      "successNode":"node2",
      "failNode":"node3"
    },
    {
      "nodeName":"node2",
      "activityClass":"org.stream.core.test.base.SuccessTestActivity",
      "successNode":"node5",
      "failNode":"node3"
    },
    {
      "nodeName":"node5",
      "activityClass":"org.stream.core.test.base.SuspendActivity",
      "successNode":"node4",
      "failNode":"node3"
    },
    {
      "nodeName":"node4",
      "activityClass":"org.stream.core.test.base.PrintRecordActivity",
      "failNode":"node3"
    },

    {
      "nodeName":"node3",
      "activityClass":"org.stream.core.test.base.FailTestActivity"
    }
  ]
}`
### Java model

# What can be done on Stream