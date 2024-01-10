# `Blocking`



**`Code`:**
```kotlin
class Exercise2vm @Inject constructor( ) : ViewModel() {

    fun blockingTypeDemo() {
        val beforeThreadName = Thread.currentThread().name
        println("Before calling threads, Execute in -> $beforeThreadName")
        // Call thread 1
        initiateNewThread(1)
        // Call thread 2
        initiateNewThread(2)
        val threadNameLater = Thread.currentThread().name
        Thread.sleep(600)
        println("After calling threads, Execute in -> $threadNameLater")
    }

    private fun initiateNewThread(threadNo : Int) {
        thread {
            val threadName = Thread.currentThread().name
            for (i in 1..4){
                println("Task $threadNo with count$i is running on -> $threadName")
                Thread.sleep(100)
            }
        }
    }

}
```
**`Output`:**
```kotlin
Before calling threads, Execute in -> main
Task 1 with count1 is running on -> Thread-2
Task 2 with count1 is running on -> Thread-3
Task 1 with count2 is running on -> Thread-2
Task 2 with count2 is running on -> Thread-3
Task 1 with count3 is running on -> Thread-2
Task 2 with count3 is running on -> Thread-3
Task 1 with count4 is running on -> Thread-2
Task 2 with count4 is running on -> Thread-3
After calling threads, Execute in -> main
```


# `Suspending`

**`Code`:**
```kotlin
class Exercise2vm @Inject constructor( ) : ViewModel() {

    fun suspendingTypeDemo() {
        val beforeThreadName = Thread.currentThread().name
        println("Before calling threads, Execute in -> $beforeThreadName")
        CoroutineScope(Dispatchers.Default).launch {
            joinAll(
                // Call thread 1
                launch { initiateNewCoroutine(1) },
                // Call thread 2
                launch { initiateNewCoroutine(2) }
            )
        }
        val threadNameLater = Thread.currentThread().name
        println("After calling threads, Execute in -> $threadNameLater")
    }


    private suspend fun initiateNewCoroutine(threadNo : Int) {
        val threadName = Thread.currentThread().name
        for (i in 1..4){
            println("Task $threadNo with count$i is running on -> $threadName")
            delay(100)
        }
    }

}
```
**`Output`:**
```kotlin
Before calling threads, Execute in -> main
After calling threads, Execute in -> main
Task 1 with count1 is running on -> DefaultDispatcher-worker-2
Task 2 with count1 is running on -> DefaultDispatcher-worker-3
Task 1 with count2 is running on -> DefaultDispatcher-worker-2
Task 2 with count2 is running on -> DefaultDispatcher-worker-3
Task 1 with count3 is running on -> DefaultDispatcher-worker-2
Task 2 with count3 is running on -> DefaultDispatcher-worker-3
Task 1 with count4 is running on -> DefaultDispatcher-worker-2
Task 2 with count4 is running on -> DefaultDispatcher-worker-3
```