![1_6gh2Ttj_yiu1SeYVETlvog](https://github.com/devrath/KotlinAlchemy/assets/1456191/004ebf80-081a-4b61-825f-6f89c70d46a9)
## `About the mutable shared flow`
* This flow is a type of `Shared flow`
* It provides additional functions like
  * Provides the abilities to [emit](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/emit.html) a value.
  * Here also can [tryEmit](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/try-emit.html) without suspension if possible.
  * It can track the [subscriptionCount](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/subscription-count.html)
  * It can [resetReplayCache](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-mutable-shared-flow/reset-replay-cache.html).