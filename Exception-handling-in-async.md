![1_em1BIBosLwpbUQZZUEXgaw](https://github.com/devrath/KotlinAlchemy/assets/1456191/671ff7a7-49d3-4413-a71c-f77c721d7ab5)

## `About`
* Here, When we invoke the `async` the exception is enclosed in the deferred and the exception is thrown when you call await. 


## `Usecase-1`
**Observation**
Program crashed

**Output**
```kotlin
Exception caught in main: java.lang.RuntimeException: Simulated exception in async task
FATAL EXCEPTION: main Process: com.istudio.app, PID: 16265 java.lang.RuntimeException: Simulated exception in async task
```

**Code**
```kotlin
class UsingAsyncExceptionHandleDemoVm @Inject constructor( ) : ViewModel() {

    private val scopeJob = Job()

    private val ourScope =  CoroutineScope(scopeJob + Dispatchers.Default)

    // <----------------------->   Using Exception Handler   <------------------->
    fun demo() {

        val handler = CoroutineExceptionHandler { _, exception ->
            println("Caught an exception: $exception")
        }
        viewModelScope.launch {
            val deferredResult = async(handler) {
                // Call the function that performs the asynchronous task
                performAsyncTask()
            }

            try {
                // Wait for the result of the async task
                val result = deferredResult.await()
                println("Async task result: $result")
            } catch (e: Exception) {
                // Exception will be caught by the exception handler
                println("Exception caught in main: $e")
            }
        }
    }

    private suspend fun performAsyncTask(): String {
        // Simulate some asynchronous work
        delay(1000)

        // Simulate an exception
        throw RuntimeException("Simulated exception in async task")
    }
    // <----------------------->   Using Exception Handler   <------------------->

}
```
