# Dining Philosophers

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
