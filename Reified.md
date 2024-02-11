With `reified generics` we can avoid `type-erasure` that comes with `java-generics`

### `Type Erasure`
* Type erasure means that whenever a code is compiled every `generic param` is erased and replaced with `specific object type`.
* So during the runtime we don't have any generic type arguments.
* So JAVA byte code does not know generics.

**code(With error)**
```kotlin
fun <T : Any> newInstance(clazz:Class<T>) {
    val clazz = T::class.java
}
```
**error**

<img width="591" alt="Screenshot 2024-02-11 at 9 16 07 AM" src="https://github.com/devrath/KotlinAlchemy/assets/1456191/1ae1f5c2-5696-4c01-bce4-aa57333b1727">

**code(With Solution)**
```kotlin
inline fun <reified T : Any> newInstance() {
    val clazz = T::class.java
}
```
### `Marking with reified keyword`
* _**When you mark your generic type with a reified keyword, You will be able to access it during the runtime.**_
* _**When using the `refied keyword`, it is necessary to mark the function as `inline`, As it enables the substitution of inline keyword with code**_
