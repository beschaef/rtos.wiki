# Problems and bugs during development

There were some major bugs and problems which are here desribed.

## 1. page_faults during task switches
**Symptoms**

Sometimes, when switching between two tasks , which respectively increment a number and display these on the screen, after some time a page_fault exception occurs

**Assumptions/Guesses**

Not sure where it came from. Dissappeared while the system get more stable.

**Caus(es)**

Not sure where it came from. Disappeared while the system get more stable.

**Fix**

Not sure where it came from. Disappeared while the system get more stable.

***
## 2. Deadlocks
**Symptoms**

The system freeze.

**Assumptions/Guesses**

vga_buffer locks its write, trace locks its write to the serial port, too. 
 
**Caus(es)**

.lock() on several Mutex-guarded variables, e.g. PICS, TASKS, PIECES (Tetris), ...  

**Fix**
usage of try_lock() and adequate treating of situations where the lock could not have been obtained
***
## 3. Too fast writing to vga_buffer results in random/unwanted print positions on the screen

**Symptoms**

wrong and unwanted ascii-symbols are printed to the screen.

**Assumptions/Guesses**

To fast writing to the vga_buffer.

**Caus(es)**

To fast writing to the vga_buffer.

**Fix**

Slow down the system. These bugs happend before we had any method to slow down a task or sleep or similiar things.
***
## 4. Self-implemented sleep function not working

**Symptoms**

Functions/Tasks woke up to early.

**Assumptions/Guesses**

Problem in calculation

**Caus(es)**

Wrong position of brackets.

**Fix**

Fixed position of brackets.
one_sec * (ms / 1000); // (one_sec * ms / 1000)

## 5. Double Faults
**Symptoms**
(Random) Double Faults occur during runtime. Noticeable they often appear after dragging the qemu-window or resizing it. 

**Assumptions/Guesses**

**Caus(es)**

**Fix**

## 6. Shell - random inputs which are not caused by user
**Symptoms**
Sometimes random characters appear on the shell. 

**Assumptions/Guesses**
These random characters may not be caused by any user input. 
**Caus(es)**

**Fix**

## 7. Shell - High CPU usage of shell task
**Symptoms**

The CPU usage of shell task raises enormously when a task is started and during runtime of this task.

**Caus(es)**

When the flag [TASK_STARTED](https://github.com/beschaef/rtos/blob/v1.0/src/tasks/mod.rs#L762) was set to true,
the code of the shell task looped permanently, which caused the high cpu usage. 

**Fix**

After adding an [else-block](https://github.com/beschaef/rtos/blob/v1.0/src/tasks/mod.rs#L768), the shell task sleeps for 100 ms when a task is running. This reduced the cpu usage of the shell task significantly.