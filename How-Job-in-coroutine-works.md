<p align="center">
  <img src="https://github.com/devrath/DroidCoroutinesUsecases/blob/main/documentation/images/coroutine_jobs.gif">
</p>

### Defining the coroutine job
* A coroutine returns a Job
* Using the Job we can create control the coroutine like stopping it, So a Job on a coroutine is a handle to the coroutine.
* More flexibility can be achieved using jobs, we can combine the instances of jobs using `join()`. 
* Say `Job-A` invokes `join` on `Job-B` the former won't be executed until later has finished on execution.
* We can also set up a parent and child relation using which we can ensure parent won't complete until the child has completed its execution.

### States of Jobs
<p align="center">
  <img src="https://github.com/devrath/DroidCoroutinesUsecases/blob/main/documentation/images/job_states.png">
</p>

* `New-State`:-> When you launch a co-routine, you can create a job, It returns a new state.
* `Active-State`:-> 
   * Once the coroutine is started the job goes from `new-state` into `active-state` by default.
   * If you have started the co-routine by `LAZY` then you need to invoke `start()` or `join()` to make job go from `new-state` into `active-state`.
   * A running co-routine is always in `active-state`. At any point, a running co-routine can be `canceled` or `completed`.
   * We can check if a job is in `active-state`. 
   * We can also check by looping the Job to check its children and do something for a particular state of the child.
