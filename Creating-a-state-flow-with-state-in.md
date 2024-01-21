![1682361921792](https://github.com/devrath/KotlinAlchemy/assets/1456191/d1c1bb87-25e4-451a-b7f6-060f4ad9fd2c)
* The `shareIn` is similar to `stateIn` but here the replay cache is set to `1`
* We can also check the existing value in the flow
* We do not necessarily need to be collecting the flow to check the new value in the flow so we can check it directly also.
**code**
```kotlin
private suspend fun generateDemoFlowTwo() = flow {
        repeat(1000){
            emit("Emitting value => $it")
            delay(2000)
        }
    }.stateIn(
        scope = viewModelScope
    )

    fun demoTwo() = viewModelScope.launch {
        
        println("Before second subscriber subscription -> ${generateDemoFlowTwo().value}")
        
        // Give a delay of 1 second before subscribing
        delay(1000)

        generateDemoFlowTwo().collect{
            println("Collected value (A) => $it")
        }
    }

    fun addNewSubscriberDemoTwo() = viewModelScope.launch{
        generateDemoFlow().collect{
            println("Collected value (B) => $it")
        }
    }
```