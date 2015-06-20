Theoretical background
----------------------

Dataflow graph can be compared to a Petri Net. Actors corresponds to transitions, actor parameters to places, argument values to tokens. Semafor is a place for plain tokens, and other parameter classes contain colored tokens. By default, each place feeds only one transition. How to program places shared between multiple transitions, will be explained later. 
Each actor has also one hidden place for single plain token which represents access to the actor instance, just like methods of an object have a hidden parameter which references the object's state.

Firing is not an atomic action and consists of following steps:

- when all private (not shared) places are not empty, references to shared places are activated to request tokens from there

- when all tokens from both private and shared places ar obtained, hidden token is consumed (removed from its place) to prevent parallel executions of the same actor's instance 

- actor is submitted to a thread pool executor. Its run method first invokes  user defined method act(). This method reads information (colored) tokens from their places, computes values of output tokens and sends them to other actors. Unlike input places, output places are not declared in the actor's body. Programmer can choose any suitable way to pass references to output places to the actor: pass as constructor's arguments, assign to global or instance variables, or send as tokens to the input places. 

- then method run consumes tokens from explicitly declared places and returns the hidden token to its place. This may cause the actor to be submitted to the thread pool, and for short period of time the same actor's instance can run in parallel on two threads, but this does no harm as the method run in the first invocation immediately returns and does not access the actor's instance. 

A wide range of computational dataflow models ant their implementations has been developed in Ptolemy project at Berkely  
http://ptolemy.eecs.berkeley.edu/ptolemyII/index.htm

# Next
Advanced Features: https://github.com/rfqu/df4j/wiki/Advanced
