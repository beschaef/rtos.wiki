## Changing from blog edition 1 (Phil Opp) to edition 2


## Own implementations - enhancement of blog posts
### 1. page_faults during task switches
**Symptoms**

Sometimes, when switching between two tasks ([Task 1](https://github.com/beschaef/rtos/blob/benny/src/scheduler/mod.rs#L58), [Task 2](https://github.com/beschaef/rtos/blob/benny/src/scheduler/mod.rs#L68)), which respectively increment a number and display these on the screen, after some time a page_fault exception occurs

**Assumptions/Guesses**

**Caus(es)**

**Fix**

***
### 2. Deadlocks
**Symptoms**
The system freeze.

**Assumptions/Guesses**

* vga_buffer locks its write, trace locks its write to the serial port, too. 
 
**Caus(es)**

* .lock() on several Mutex-guarded variables, e.g. PICS, TASKS, PIECES (Tetris), ...  

**Fix**
* usage of try_lock() and adequate treating of situations where the lock could not have been obtained
***
### 3. Too fast writing to vga_buffer results in random/unwanted print positions on the screen
**Symptoms**
wrong and unwanted ascii-symbols are printed to the screen.
**Assumptions/Guesses**
To fast writing to the vga_buffer.
**Caus(es)**
To fast writing to the vga_buffer.
**Fix**
Slow down the system. These bugs happend before we had any method to slow down a task or sleep or similiar things.
***
### 4. Self-implemented sleep function not working
**Symptoms**

**Assumptions/Guesses**

**Caus(es)**

**Fix**

### 5. Double Faults
**Symptoms**
(Random) Double Faults occur during runtime. Noticeable they often appear after dragging the qemu-window or resizing it. 

**Assumptions/Guesses**

**Caus(es)**

**Fix**

### 6. Shell - Random inputs which are not caused by user
**Symptoms**
Sometimes random characters appear on the shell. These are obviously not caused by any user input. 

**Assumptions/Guesses**

**Caus(es)**

**Fix**