## `Example-1: Calling a function that has generic parameters`

**output**
```kotlin
Result:-> 6
Result:-> x-y-x
```

**code**
```kotlin
fun main(args: Array<String>) {
    // Pass Integers
    demoOne(1,2,3)
    // Pass Strings
    demoOne("x","y","x")
}

fun <T,R,P>demoOne(a : T, b:R, c:P){
    if(a is Int && b is Int && c is Int){
        val result = a+b+c
        println("Result:-> $result")
    }else if(a is String && b is String && c is String){
        val result = a.plus("-").plus(b).plus("-").plus(c)
        println("Result:-> $result")
    }
}
```