### This is highly unlikely since we use an `enum` instead of `sealed class` for this requirement

**`Enum representation`**
```kotlin
enum class Student {
    Mahesh,
    Suresh,
    Smitha
}
```

**`SealedClass representation`**
```kotlin
sealed class Student {
    object Mahesh
    object Suresh
    object Smitha
}
```