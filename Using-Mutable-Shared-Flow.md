![1_6gh2Ttj_yiu1SeYVETlvog](https://github.com/devrath/KotlinAlchemy/assets/1456191/004ebf80-081a-4b61-825f-6f89c70d46a9)
## `About the mutable shared flow`
* This flow is a type of `Shared flow`
* It provides additional functions like
  * Provides the abilities to [emit](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/emit.html) a value.
  * Here also can [tryEmit](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/try-emit.html) without suspension if possible.
  * It can track the [subscriptionCount](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/subscription-count.html)
  * It can [resetReplayCache](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/reset-replay-cache.html).


#### `Code`

**View**
```kotlin
@Composable
fun MutableStateOfFlowDemo(navController: NavHostController){

    val viewModel: MutableStateOfFlowDemoVm = hiltViewModel()

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {

        val coroutineScope = rememberCoroutineScope()

        Spacer(modifier = Modifier.height(16.dp))

        AppButton(text = "Start producing emissions", onClick = {
            coroutineScope.launch {
                repeat(100){
                    viewModel.produce(it)
                }
            }
        })

        Spacer(modifier = Modifier.height(10.dp))

        LaunchedEffect(key1 = true){
            coroutineScope.launch {
                viewModel.data.collect{
                    println("Consumed -> $it")
                }
            }
        }

    }
}
```
**VideModel**
```kotlin
class MutableStateOfFlowDemoVm @Inject constructor(
    @ApplicationContext private val context: Context,
) : ViewModel() {

    private val _data = MutableSharedFlow<Int>(0)
    val data = _data.asSharedFlow()

    suspend fun produce(value : Int) {
        println("Emitted value -> $value")
        _data.emit(value)
    }

}
```