* Co-routines allow functions to `yield` control, Meaning functions can co-operate
* Co-routines can be suspended and re-run from that point at a later stage. The Important thing to observe here is that we will not rely on threading to achieve this.
* Co-routines provide the context in suspend functions that can be run. When the suspend function is run, We need some extra information and that extra information is provided by the co-routine.  
* The context is created when we create a coroutine builder.