![1_ZOk_FRAP6q93CZrMQRnKvQ](https://github.com/devrath/KotlinAlchemy/assets/1456191/1ac2f977-3b9e-4059-9a9f-b5aea71922ba)

<div align="center">

| `Contents` |
| ---------- |
| [`1-N --> Communicaton - Fan-Out approach`](https://github.com/devrath/KotlinAlchemy/wiki/End-to-end-communication-types-in-channels#1-n----communicaton) |
| [`N-1 --> Communicaton - Fan-In approach`](https://github.com/devrath/KotlinAlchemy/wiki/End-to-end-communication-types-in-channels#n-1----communicaton) |
| [`N-N --> Communication - Load balancers`](https://github.com/devrath/KotlinAlchemy/wiki/End-to-end-communication-types-in-channels#n-n----communication---load-balancers) |

</div>


# `1-N --> Communicaton`
* Here basically there is one producer and multiple consumers.
* Note in the output when the consumer is consuming an emission or if it's suspended, another consumer receives the emission.
* Also you can observe all the consumers share the emissions meaning an emission received by one consumer is not received in another emission.
* We call it `Fan-Out` approach
<img width="500" alt="Screenshot 2024-01-18 at 3 19 58 PM" src="https://github.com/devrath/KotlinAlchemy/assets/1456191/ef52dc67-c1c7-4a05-87ad-c8c1944531f9">

**output**
```kotlin
Consumer-1 <-> (1-n) : ----> 1
Consumer-2 <-> (1-n) : ----> 3
Consumer-3 <-> (1-n) : ----> 5
Consumer-2 <-> (1-n) : ----> 7
Consumer-3 <-> (1-n) : ----> 9
```
**Code**
```kotlin
    private var one_to_n_channel : ReceiveChannel<Int> = Channel()

    fun usingOneToMany() {
       viewModelScope.launch {
           // Producer -1
           one_to_n_channel = produce(capacity = UNLIMITED){
               repeat(10){ currentValue -> send(currentValue) }
           }
       }

      viewModelScope.launch {
          // Coroutine - 1
          viewModelScope.launch {
              // Consumer - 1
              one_to_n_channel.consumeEach {
                  println("Consumer-1 <-> (1-n) : ----> $it")
                  delay(300)
              }
          }

          // Coroutine - 2
          viewModelScope.launch {
              // Consumer - 2
              one_to_n_channel.consumeEach {
                  println("Consumer-2 <-> (1-n) : ----> $it")
                  delay(100)
              }
          }
          // Coroutine - 3
          viewModelScope.launch {
              // Consumer - 3
              one_to_n_channel.consumeEach {
                  println("Consumer-3 <-> (1-n) : ----> $it")
                  delay(150)
              }
          }
      }
    }
```

# `N-1 --> Communicaton`
* Here there are multiple producers and just one consumer. 
* They use one channel for their mode of communication.
* We call it `Fan-In` approach
<img width="500" alt="Screenshot 2024-01-18 at 3 17 27 PM" src="https://github.com/devrath/KotlinAlchemy/assets/1456191/72bbc275-c8f4-44bb-879d-65b9827bf884">

**Output**
```kotlin
Consumer <-> (N-1) : ----> FromProducer-1 0
Consumer <-> (N-1) : ----> FromProducer-2 0
Consumer <-> (N-1) : ----> FromProducer-2 1
Consumer <-> (N-1) : ----> FromProducer-1 1
Consumer <-> (N-1) : ----> FromProducer-2 2
Consumer <-> (N-1) : ----> FromProducer-1 2
```

**Code**
```kotlin
    private var n_to_one_channel : Channel<String> = Channel()

    fun usingManyToOne() {
        viewModelScope.launch {
            // Producer -1
            val firstProducer = viewModelScope.async {
                repeat(3){ currentValue ->
                    n_to_one_channel.send("FromProducer-1 $currentValue")
                    delay(150)
                }
            }
            // Producer -2
            val secondProducer = viewModelScope.async {
                repeat(3){ currentValue ->
                    n_to_one_channel.send("FromProducer-2 $currentValue")
                    delay(100)
                }
            }
            awaitAll(secondProducer,firstProducer)
        }


        // Consumer-1
        viewModelScope.launch {
            n_to_one_channel.consumeEach {
                println("Consumer <-> (N-1) : ----> $it")
            }
        }
    }
```

# `N-N --> Communication - Load balancers`
<img width="500" alt="Screenshot 2024-01-18 at 3 26 12 PM" src="https://github.com/devrath/KotlinAlchemy/assets/1456191/1825e9fd-fa1d-4b12-9a70-4c43300cf958">
