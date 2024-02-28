**`Code to override the getter`**
```kotlin
class MainActivity : ComponentActivity()
{

    private val obj by MyLazy {
        println("Hello world")
        3
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            DelegationTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) { Text(text = "Hello") }
            }
        }
    }

    class MyLazy<out T: Any>(
        private val initialize: () -> T
    ) {
        private var value: T? = null

        operator fun getValue(thisRef: Any?, property: KProperty<*>): T {
            return if(value == null) {
                value = initialize()
                value!!
            } else value!!
        }
    }

}
```