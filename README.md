# Dining Philosophers

[Resource ownership and timing](#resource-ownership-and-timing) · [Monitoring versus worker activity](#monitoring-versus-worker-activity)

Five philosophers sit at a table. Each needs two forks to eat. What changes when the seats become threads in one process, or separate processes sharing semaphores?

| | Threaded implementation | Process implementation |
| --- | --- | --- |
| Source | [philo/](philo/) | [philo_bonus/](philo_bonus/) |
| Coordination | Mutexes | Named semaphores |
| Build | `make -C philo` | `make -C philo_bonus` |
| Run | `./philo/philo 5 800 200 200 7` | `./philo_bonus/philo_bonus 5 800 200 200 7` |

### Read the experiment

The arguments specify **5 philosophers**, **800 ms** before starvation, **200 ms** eating, **200 ms** sleeping, and an optional target of **7 meals** per philosopher. Try both commands with the same arguments and compare when the philosophers acquire forks.

A POSIX toolchain, Make, and a C compiler are required. Supply `CFLAGS="-Wall -Wextra -Werror -pthread"` to Make if your toolchain requires explicit pthread linkage.

## Resource ownership and timing

In `philo`, each philosopher is a thread with a numeric ID, left/right fork indices, last-meal time, and meal counter. Fork indices wrap around the shared array with modulo arithmetic. Acquiring two fork mutexes gates entry to the eating phase. A print mutex serializes status lines, while separate mutexes guard last-meal and meal-count data.

Even-numbered philosophers initially wait for one eating interval, staggering fork acquisition. Timing uses `gettimeofday` converted to milliseconds, and output timestamps are relative to the simulation’s start.

## Monitoring versus worker activity

The main thread creates workers and repeatedly checks their last-meal timestamps. When elapsed time reaches the starvation limit, it prints a death event. With a meal target, it also checks the number of philosophers that have met their count. Worker scheduling makes the exact line order nondeterministic.

The bonus version replaces shared-memory fork mutexes with named semaphores and separate child processes. Its state includes semaphore handles for forks, printing, last-meal access, and meal completion. [Thread routine](philo/threads.c) · [Monitor](philo/philo.c) · [Process setup](philo_bonus/init_open.c)

### Reading the output

A representative line follows `<elapsed>ms <philosopher_id> <state>`, such as `200ms 2 is eating`. Timings vary between runs. Small starvation limits can produce an early death even when a larger timing budget succeeds.

### Implementation constraints

The threaded worker loops continue indefinitely, while the main routine handles termination and cleanup. Mutex and thread shutdown deserve specific review before treating repeated runs as a concurrency correctness guarantee. The implementation includes a duplicated unlock path in meal counting and destroys shared resources without joining all worker threads. These are source-level limitations, separate from the documented concurrency design.
