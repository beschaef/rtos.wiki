## Preliminary considerations
    * Which data should a task store?
    * PID - to identify a Task
    * cpu_flags - because the interrupt throws this data
    * stack_pointer - to know where on it's on stack the task is
    * instruction_pointer - to know in which instruction the task actually is
    * status - simple enum to know the status (idle, running, ready, sleeping) (use conventions?)

## Implementation details
 TODO

## Further enhancements
 TODO
