![Context-Image](https://github.com/devrath/KotlinAlchemy/assets/1456191/9fcd875f-5456-4403-a466-9055b78c735a)

## `Generating a flow with a certain context` 
* Say you have a flow that is generating certain values and if you want to modify the context within the scope as below
* It would result in an error `java.lang.IllegalStateException: Flow invariant is violated`

**Code(That generates error)**
```kotlin
    private fun generateIntegers() = flow {
        withContext(Dispatchers.Default){
            var currentValue = 0
            repeat(15){
                // Increment value
                currentValue ++
                // keep a delay
                delay(1000)
                // Emit a value
                println("Value on emission: $currentValue")
                emit(currentValue)
            }
        }
    }

    fun flowContextDemo() = viewModelScope.launch {
        generateIntegers().collect{
            println("Value on received: $it")
        }
    }
```

**Code(Solution)**
```kotlin
    private fun generateIntegers() = flow {
        var currentValue = 0
        repeat(15){
            // Increment value
            currentValue ++
            // keep a delay
            delay(1000)
            // Emit a value
            println("Value on emission: $currentValue")
            emit(currentValue)
        }
    }.flowOn(Dispatchers.IO)

    fun flowContextDemo() = viewModelScope.launch {
        generateIntegers().collect{
            println("Value on received: $it")
        }
    }
```