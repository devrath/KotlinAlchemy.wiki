### `Example-1: Invoking a variable`
**Code**
```kotlin
val action :() -> Unit = { println("Hello World!!")  }

fun main(args: Array<String>) {
    // Calling the action
    action()
    action.invoke()
}
```
**Output**
```kotlin
Hello World!!
Hello World!!
```

### `Example-2: Consuming action`
**Code**
```kotlin
val action :() -> Unit = { println("Hello World!!")  }

fun main(args: Array<String>) {
    // Calling the action
    consumeAction(action)
}

fun consumeAction( action :()-> Unit ){
    action()
    action.invoke()
}
```
**Output**
```kotlin
Hello World!!
Hello World!!
```