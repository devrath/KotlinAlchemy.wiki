```kotlin
class MainActivity : AppCompatActivity() {

    val exceptionHandler = CoroutineExceptionHandler { coroutineContext, throwable ->
        Log.d("hello", "Caught Exception:-> ${throwable.message}")
    }

    val parentScope = CoroutineScope(SupervisorJob() + Dispatchers.Default + exceptionHandler)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        Log.d("hello", "Starting point")

        val job1 = parentScope.launch {
            Log.d("hello", "Starting JOB-1")

            Log.d("hello", "<----------------------------->")
            collectionOfNumbers().filter {
                item -> (item > 4)
            }.map {
                item -> item.toString()
            }.collect{
                Log.d("hello", it)
            }
            Log.d("hello", "<----------------------------->")

            Log.d("hello", "Ending JOB-1")
        }.invokeOnCompletion {
            if(it is CancellationException){
                Log.d("hello", "Canceled JOB-1: ${it.message}")
            }else{
                Log.d("hello", "Completed JOB-1")
            }
        }


    }

    private fun collectionOfNumbers() : Flow<Int> = listOf(2,5,6,7).asFlow()

}
```

**Output**
```kotlin
2022-08-30 13:53:53.102 28169-28169/com.droid.test D/hello: Starting point
2022-08-30 13:53:53.178 28169-28280/com.droid.test D/hello: Starting JOB-1
2022-08-30 13:53:53.178 28169-28280/com.droid.test D/hello: <----------------------------->
2022-08-30 13:53:53.266 28169-28280/com.droid.test D/hello: 5
2022-08-30 13:53:53.266 28169-28280/com.droid.test D/hello: 6
2022-08-30 13:53:53.266 28169-28280/com.droid.test D/hello: 7
2022-08-30 13:53:53.266 28169-28280/com.droid.test D/hello: <----------------------------->
2022-08-30 13:53:53.266 28169-28280/com.droid.test D/hello: Ending JOB-1
2022-08-30 13:53:53.266 28169-28280/com.droid.test D/hello: Completed JOB-1
```

