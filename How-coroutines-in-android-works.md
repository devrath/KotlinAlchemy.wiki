<p align="center">
  <img src="https://github.com/devrath/DroidCoroutinesUsecases/blob/main/documentation/images/coroutines_android.png">
</p>

* Every time you launch the process -> In our scenario launching the application. Android OS creates something called **`main routine**
* In a program we call also as `main function` -> This main function is the entry part of your program and **`part of the main routine`**
* Now the program gets bigger and bigger and so does the number of functions and number of calls to other functions.
* Now say you call another function from the **`main-routine`** we call it as **`sub-routine**. So a `sub routine` is just another routine nested in a routine
* The android os stack all these routines in a `stack`,  A construct that keeps track of what’s currently running and how the current routine has been called. when the subroutine is finished, that routine is popped off the stack and the control is passed back to the routine that called that stack -> finally if the stack is empty and there are no more routines the program finishes 
* A subroutine is a blocking call and a coroutine is a non blocking call. so a non blocking call saying coroutine can run in parallel 