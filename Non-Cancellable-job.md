![167c71003c866270c33b1876694bba01](https://github.com/devrath/KotlinAlchemy/assets/1456191/537aebc3-5667-4e25-a14d-fd1c46090e63)

## `Background`
* Sometimes say when we have launched multiple co-routines in scope and say some are completed and some are not completed
* Now the user invokes cancel of root scope.
* In this scenario, We want the complete execution of all co-routines in the root scope or none should be executed in the root scope, In such scenarios, We can use a `non-cancellable` job.

## `Better way to add the non-cancellable block`
```kotlin
withContext(NonCancellable){
 ...
}
```

## `Code`
```kotlin
class NonCancellableDemoVm @Inject constructor( ) : ViewModel() {

    private var job: Job? = null


    fun startWithTreadSleep() {

        // Start a coroutine
        job = CoroutineScope(Dispatchers.Default ).launch {
            coRoutineOne(1)
            coRoutineOne(2)
        }
    }

    private suspend fun coRoutineOne(coroutineNo: Int) {
        withContext(NonCancellable){
            try {
                repeat(10) { index ->
                    //coroutineContext.ensureActive()

                    // Simulate some work
                    Thread.sleep(500)

                    // Check if the coroutine has been canceled
                    if (!kotlin.coroutines.coroutineContext.isActive) {
                        println("Coroutine-No:$coroutineNo canceled at index $index")
                    }else{
                        // Continue with the main logic
                        println("Coroutine-No:$coroutineNo Working at index $index")
                    }
                }
                // Additional logic after the loop
                println("Coroutine-No:$coroutineNo completed")
            }
            catch (e: CancellationException) {
                // Handle cancellation-specific tasks
                println("Coroutine-No:$coroutineNo canceled")
            }
        }
    }

    fun cancel(){
        job?.cancel()
    }
}
```