![github-header-image](https://github.com/devrath/KotlinAlchemy/assets/1456191/00762ab1-346f-4608-b08d-d9c55d4fca38)

| Dispatcher           | Description                                                        | Example Usage                                      |
| -------------------- | ------------------------------------------------------------------ | --------------------------------------------------- |
| `Dispatchers.Default` | Optimized for CPU-intensive work.                                   | `GlobalScope.launch(Dispatchers.Default) { /* ... */ }` |
| `Dispatchers.Main`    | Designed for UI-related work.                                      | `GlobalScope.launch(Dispatchers.Main) { /* ... */ }`    |
| `Dispatchers.IO`      | Optimized for I/O-intensive work (network, database operations).   | `GlobalScope.launch(Dispatchers.IO) { /* ... */ }`      |
| `Dispatchers.Unconfined` | Does not confine the coroutine to any specific thread.           | `GlobalScope.launch(Dispatchers.Unconfined) { /* ... */ }` |
| Custom Dispatcher     | Create a custom dispatcher based on specific requirements.        | `val customDispatcher = newFixedThreadPoolContext(4, "CustomDispatcher")`<br>`GlobalScope.launch(customDispatcher) { /* ... */ }` |
