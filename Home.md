Welcome to the DroidCoroutinesUsecases wiki!



|   | **` Contents of Wiki `** |
| - | ------------------------ |
| [**`Description`**]() |
1. [**`Single network request`**](#1-perform-single-network-request)
2. [**`Sequential network request`**](#2-perform-two-sequential-network-requests)
3. [**`Concurrent network request`**](#3-perform-several-network-requests-concurrently)
4. [**`Variable number of network requests`**](#4-perform-variable-amount-of-network-requests)
5. [**`Implementing a timeout for network request`**](#5-perform-network-request-with-timeout)
6. [**`Retrying network requests in case of failure`**](#6-retrying-network-requests)
7. [**` Combining timeout and retry of network request`**](#7-network-requests-with-timeout-and-retry)
8. [**`Using room in coroutines`**](#8-room-and-coroutines)
9. [**` Analyzing and debugging of coroutines`**](#9-debugging-coroutines)
10. [**`How to perform a heavy operation in background thread`**](#10-offload-expensive-calculation-to-background-thread)
11. [**`How to perform cancellation`**](#11-cooperative-cancellation)
12. [**`Using many coroutines to pass on the work](#12-offload-expensive-calculation-to-several-coroutines)
13. [**`How to perform exception handling in the coroutines`**](#13-exception-handling)
14. [**`How to run the coroutine even if the user leaves the screen](#14-continue-coroutine-execution-when-the-user-leaves-the-screen)
15. [**`Using work manager along with coroutines`**](#15-using-workmanager-with-coroutines)
16. [**`UI intensive work without freezing the UI`**](#17-perform-expensive-calculation-on-main-thread-without-freezing-the-ui)
