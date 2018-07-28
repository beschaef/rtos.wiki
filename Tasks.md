## Preliminary considerations
  * Which data should a task store?
  * PID - to identify a Task
  * cpu_flags - because the interrupt throws this data
  * stack_pointer - to know where on it's on stack the task is
  * instruction_pointer - to know in which instruction the task actually is
  * status - simple enum to know the status (idle, running, ready, sleeping) (use conventions?)

## Implementation details
Each Task get its own TaskData. The TaskData is implemented as a struct.
In the following all stored data are described:

* name: char - for simplification only a char is used to represent the name of the task. Strings are problems, due to allocation and ownership.
* pid: usize - identification of a task. The main Task starts by `1` each new task will increment this value by 1.
* cpu_flags: u64 - stores the `cpu_flags` for scheduling
* stack_pointer: VirtualAddress - stores the `stack_pointer` for scheduling
* instruction_pointer: VirtualAddress - stores the `instruction_pointer` for scheduling
* status: TaskStatus - stores the `TaskStatus` to show the scheduler in which status a task is.
* sleep_ticks: usize - saves a timestamp. The task sleeps until this timestamp.
* time_sleep: usize - used for logging / `htop`. stores the time the task slept.
* time_active: usize - used for logging / `htop`. stores the time the task was active.
* last_time_stamp: usize - used for logging / `htop`. stores a delta value for calculation.

## Further enhancements
 change the name from a char to a string. For now this causes a lot of trouble, due to allocation and ownership.
