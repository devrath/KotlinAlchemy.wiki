Welcome to the DroidCoroutinesUsecases wiki!



|   | **` Contents of Wiki `** |
| - | ------------------------ |
| [**`Description`**]() |
| [**`Single network request`**](#1-perform-single-network-request) |
| [**`Sequential network request`**](#2-perform-two-sequential-network-requests) |
| [**`Concurrent network request`**](#3-perform-several-network-requests-concurrently) |
| [**`Variable number of network requests`**](#4-perform-variable-amount-of-network-requests) |
| [**`Implementing a timeout for network request`**](#5-perform-network-request-with-timeout) |
| [**`Retrying network requests in case of failure`**](#6-retrying-network-requests) |
| [**` Combining timeout and retry of network request`**](#7-network-requests-with-timeout-and-retry) |
| [**`Using room in coroutines`**](#8-room-and-coroutines) |
| [**` Analyzing and debugging of coroutines`**](#9-debugging-coroutines) |
| [**`How to perform a heavy operation in background thread`**](#10-offload-expensive-calculation-to-background-thread) |
| [**`How to perform cancellation`**](#11-cooperative-cancellation) |
| [**`Using many coroutines to pass on the work](#12-offload-expensive-calculation-to-several-coroutines) |
| [**`How to perform exception handling in the coroutines`**](#13-exception-handling) |
| [**`How to run the coroutine even if the user leaves the screen](#14-continue-coroutine-execution-when-the-user-leaves-the-screen) |
| [**`Using work manager along with coroutines`**](#15-using-workmanager-with-coroutines) |
| [**`UI intensive work without freezing the UI`**](#17-perform-expensive-calculation-on-main-thread-without-freezing-the-ui) |
