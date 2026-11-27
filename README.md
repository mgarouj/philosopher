<div align="center">

# 🍝 philosophers

**The Dining Philosophers problem — threads, mutexes and avoiding deadlocks.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)
![Topic](https://img.shields.io/badge/topic-concurrency-orange?style=for-the-badge)

</div>

---

## 📖 About

Some philosophers sit at a round table with a bowl of spaghetti. There is **one fork between each pair** of philosophers, and a philosopher needs **two forks** to eat. They alternate between **eating, sleeping and thinking**. If one goes too long without eating, they die — and the simulation stops.

The challenge: make sure no philosopher starves, without **data races** or **deadlocks**.

## 🧵 Implementation

- Each philosopher is a **thread** (`pthread_create`).
- Each fork is a **mutex** (`pthread_mutex_t`): every philosopher owns their left fork and borrows their neighbour's as the right fork.
- A shared table mutex protects the state (`last_meal_time`, meal counts, death flag) and the output, so log lines never mix.
- A **monitor** loop in the main thread checks every philosopher and reports a death within a few milliseconds.
- A precise `ft_usleep` built on `gettimeofday` keeps timing accurate.
- The single-philosopher case is handled separately (one fork → can't eat → dies).

## 🚀 Usage

```bash
git clone https://github.com/mgarouj/philosopher.git
cd philosopher/philo
make
```

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

| Argument | Meaning |
|---|---|
| `number_of_philosophers` | Number of philosophers (and forks) |
| `time_to_die` (ms) | Max time since the last meal before dying |
| `time_to_eat` (ms) | Time it takes to eat (holding two forks) |
| `time_to_sleep` (ms) | Time spent sleeping |
| `must_eat` *(optional)* | Stop when every philosopher has eaten this many times |

### Examples

```bash
./philo 1 800 200 200        # dies — only one fork
./philo 5 800 200 200        # nobody should die
./philo 5 800 200 200 7      # stops after everyone ate 7 times
./philo 4 310 200 100        # one philosopher dies
```

### Output

```
0 1 has taking a fork
0 1 has taking a fork
0 1 is eating
200 1 is sleeping
200 3 has taking a fork
...
800 2 died
```

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
