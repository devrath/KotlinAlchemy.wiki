![167c71003c866270c33b1876694bba01](https://github.com/devrath/KotlinAlchemy/assets/1456191/537aebc3-5667-4e25-a14d-fd1c46090e63)

## `Background`
* Sometimes say when we have launched multiple co-routines in scope and say some are completed and some are not completed
* Now the user invokes cancel of root scope.
* In this scenario, We want the complete execution of all co-routines in the root scope or none should be executed in the root scope, In such scenarios, We can use a `non-cancellable` job.
