![key](https://github.com/devrath/KotlinAlchemy/assets/1456191/23ef315e-263b-4984-8260-5172592c1136)

## `Scenario: Where there can cause an exception`
_**Observation**_
* Note since the name variable is not initialized and is accessed in kotlin.
* Since kotlin explicitly does not check the null and kotlin compiler does not know it can be nullable.

_**Consider the Java code**_
```java
public class SuperHero {

    private String name;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```
_**Consider accessing in kotlin**_
```kotlin
fun nullableNotNull() {
        val superHero = SuperHero()
        val heroName : String? = superHero.name
        println(heroName)
        //superHero.setName(null)
}
```
_**Output**_
```kotlin
FATAL EXCEPTION: main
Process: com.istudio.app, PID: 13088
java.lang.NullPointerException: getName(...) must not be null
```
_**Solution**_
```kotlin
public class SuperHero {

    private String name;

    public @Nullable String getName() {
        return name;
    }

    public void setName(@NotNull String name) {
        this.name = name;
    }

}
```

**Accessing a null will point to the error** 
```kotlin
Type mismatch.
Required: String
Found: String?
```
**Setting the null value** 
```kotlin
Null can not be a value of a non-null type String
```