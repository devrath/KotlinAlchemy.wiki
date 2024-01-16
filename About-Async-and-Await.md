## `Why not use launch with join combo to achieve this`
* Since the `launch+join` combo does not return a result, We would need to share the state between the coroutines which would cause issues when multiple co-routines would share the state and cause issues.
* Bugs caused by shared mutable state would result in bugs that are hard to fix.

## `What is the significance of using async and await`
Basically `Async` is used to compute the code asynchronously and `Await` is used to return the result of that computation. They are called in suspending function.

Here's a brief explanation of when to use `async` and `await` in Android Kotlin coroutines:

1. **Use `async` when you want to perform concurrent tasks:**
   - When you have multiple independent tasks that can be executed concurrently, you can use `async` to launch coroutines for each task.
   - `async` returns an instance of `Deferred`, which is a lightweight non-blocking future representing a value that may or may not be available.

   ```kotlin
   val result1: Deferred<ResultType1> = async { // ... }
   val result2: Deferred<ResultType2> = async { // ... }
   ```

2. **Use `await` to retrieve the results:**
   - After launching multiple `async` coroutines, you can use `await` to retrieve the results of each coroutine when needed.
   - `await` is a suspending function, meaning it can only be called from within a coroutine or another suspending function.

   ```kotlin
   val result1: ResultType1 = result1.await()
   val result2: ResultType2 = result2.await()
   ```

3. **Use `async` and `await` within a `suspend` function:**
   - It's common to use `async` and `await` within a `suspend` function to perform asynchronous operations.
   - The `async` coroutines can be launched and awaited within a `suspend` function, allowing you to structure your asynchronous code more sequentially.

   ```kotlin
   suspend fun performAsyncTasks(): CombinedResult {
       val result1: Deferred<ResultType1> = async { /* ... */ }
       val result2: Deferred<ResultType2> = async { /* ... */ }

       val combinedResult = CombinedResult(result1.await(), result2.await())
       return combinedResult
   }
   ```

Remember that coroutines are generally used to handle asynchronous operations in a more structured and readable way, making the code easier to reason about. Always be mindful of the coroutine context, and try to avoid blocking operations within coroutines whenever possible.

## `More simpler terms`
It helps to concurrently run multiple tasks and get the result from all the tasks

## `Demo`
**code**
```kotlin
class UsingAsyncAwaitDemoVm @Inject constructor( ) : ViewModel() {

    private val scopeJob = Job()

    private val ourScope =  CoroutineScope(scopeJob + Dispatchers.Default)

    fun demo() {
        try {
            ourScope.launch(CoroutineName("GrandParent")) {

                val endResult = (1..15).toList().map { inputValue ->
                    async {
                        delay(100)
                        inputValue
                    }
                }.awaitAll().sum()
                println("Final Result:-> $endResult")
            }
        }catch (ex:Exception){
            println("Exception caught outside GrandParent scope")
        }
    }

    fun rootCancel() {
        scopeJob?.cancel()
    }

}
```
**Output**
```kotlin
Final Result:-> 120
```