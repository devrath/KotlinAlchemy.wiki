![1_ZOk_FRAP6q93CZrMQRnKvQ](https://github.com/devrath/KotlinAlchemy/assets/1456191/1ac2f977-3b9e-4059-9a9f-b5aea71922ba)


# `1-N --> Communicaton`
* Here basically there is one producer and multiple consumers.
* Note in the output when the consumer is consuming an emission or if it's suspended, another consumer receives the emission.
* Also you can observe all the consumers share the emissions meaning an emission received by one consumer is not received in another emission.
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
                  println("Consumer-1 <-> (1-n) : ----> ${one_to_n_channel.receive()}")
                  delay(300)
              }
          }

          // Coroutine - 2
          viewModelScope.launch {
              // Consumer - 2
              one_to_n_channel.consumeEach {
                  println("Consumer-2 <-> (1-n) : ----> ${one_to_n_channel.receive()}")
                  delay(100)
              }
          }
          // Coroutine - 3
          viewModelScope.launch {
              // Consumer - 3
              one_to_n_channel.consumeEach {
                  println("Consumer-3 <-> (1-n) : ----> ${one_to_n_channel.receive()}")
                  delay(150)
              }
          }
      }
    }
```