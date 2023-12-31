## `Representation of view model scope`
<div align="center">

![Untitled Diagram drawio](https://github.com/devrath/KotlinAlchemy/assets/1456191/e5bb0962-0e0d-4ede-9bff-5fa135cae996)

</div>


* By default the ViewModel scope has a main dispatcher and a supervisor scope.
* If you override it with another dispatcher, the main dispatcher gets overridden by the new dispatcher.
* So anything you start by default, runs on mainthread here.
