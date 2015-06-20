df4j is a basic dataflow library. It can easily be extended for specific needs.

The primary goal is to extend java.util.concurrent package with means to synchronize tasks
task submissions to a thread pool. Tasks are treated as procedures with parameters,
which are calculated asynchronously in other tasks.
When all parameters are set, the task is submitted to the executor, attached to the task when the task was created.
For convenience, default executor can be created which can be attached to the task implicitly.
When a task executes, it calculates and passes parameters to other tasks, which eventually causes their execution.
So the tasks form a directed (but not necessarily acyclic) graph where the tasks are nodes and parameter assignments are arcs.
This graph is named dataflow graph. It also can be considered as a colored Petri net with some restrictions.
Transitions are defined together with input places in an instance of core class DataflowVariable,
so places cannot submit tokens to more than one transition. Also, DataflowVariable contains implicit token loop which
prevents parallel executions of the transition. Multiple executions can occur when
parameters are assigned multiple times.    

See examples and test directories for various custom-made dataflow objects and their usage.

If you find a bug or have a proposal, create an issue at https://github.com/rfqu/df4j/issues/new,
or send email to alexei.kaigorodov($)gmail.com.
# Intruduction
see Intruduction.md
# Intruduction2
see https://github.com/rfqu/df4j/wiki/Introduction
