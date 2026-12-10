# Philosophers

> C · POSIX threads · Processes and semaphores

Two implementations of the dining philosophers problem for the 42 curriculum. Each simulates philosophers competing for forks under timing constraints.

![Sharing the forks. Each philosopher needs the two forks beside their seat to eat.](docs/project-diagram.svg)

## Compare the implementations

| Version | Concurrency model |
| --- | --- |
| [`philo/`](philo/) | Threads and mutexes |
| [`philo_bonus/`](philo_bonus/) | Separate processes and named semaphores |

## Build and experiment

Use Make and a C compiler on a POSIX system. In the examples below, each simulation uses five philosophers, an 800 ms time-to-die limit, 200 ms to eat, 200 ms to sleep, and a target of seven meals per philosopher.

~~~bash
make -C philo
./philo/philo 5 800 200 200 7

make -C philo_bonus
./philo_bonus/philo_bonus 5 800 200 200 7
~~~

The final meal-count argument is optional. On toolchains that require explicit pthread linkage, pass `CFLAGS="-Wall -Wextra -Werror -pthread"` to Make.
