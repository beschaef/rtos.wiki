# Problems and bugs during development

There were some major bugs and problems which we experienced during implementation. These are described here.

## 1. page_faults during task switches
**Symptoms**

Sometimes, when switching between two tasks, which respectively increment a number and display these on the screen, after some time a page_fault exception occurs.

**Assumptions/Guesses**

Not sure where it came from. Disappeared while the system was getting more stable.

**Caus(es)**

Not sure where it came from. Disappeared while the system was getting more stable.

**Fix**

Not sure where it came from. Disappeared while the system was getting more stable.

***
## 2. Deadlocks
**Symptoms**

The system freezes.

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

Too fast writing to the vga_buffer.

**Caus(es)**

Too fast writing to the vga_buffer.

**Fix**

We slowed down the system. These bugs happened before we had any method to slow down a task (sleep or similar things).
***
## 4. Self-implemented sleep function not working

**Symptoms**

Functions/Tasks woke up too early.

**Assumptions/Guesses**

Problem in calculation.

**Caus(es)**

Wrong position of brackets.

**Fix**

Fixed position of brackets.
```rust
one_sec * (ms / 1000); // (one_sec * ms / 1000)
```

## 5. Double Faults
**Symptoms**
(Random) Double Faults occurred during runtime. Noticeable they often appear after dragging the qemu-window or resizing it. 

**Assumptions/Guesses**

Not sure where it came from. Disappeared while the system was getting more stable.

**Caus(es)**

Not sure where it came from. Disappeared while the system was getting more stable.

**Fix**

Not sure where it came from. Disappeared while the system was getting more stable.

## 6. Shell - random inputs which are not caused by user
**Symptoms**

Sometimes random characters (mostly '7') appeared on the shell. 

**Assumptions/Guesses**

These random characters may not be caused by any user input but by other signals appearing on the port (0x64) which signalizes user input.

**Caus(es)**

Actually this input was caused by mouse events. If bit 1 of the byte on port 0x64 is set, there is some user input. With bit 5 of this byte one can distinguish between mouse and keyboard events.  In a first implementation we have'nt realized this separation.

**Fix**

Checked bit 5 of byte on port 0x64 to prevent mouse inputs [TODO]().

## 7. Shell - High CPU usage of shell task
**Symptoms**

The CPU usage of shell task raises enormously when a task is started and during runtime of this task.

**Caus(es)**

When the flag [TASK_STARTED](https://github.com/beschaef/rtos/blob/v1.0/src/tasks/mod.rs#L762) was set to true,
the code of the shell task looped permanently, which caused the high cpu usage. 

**Fix**

After adding an [else-block](https://github.com/beschaef/rtos/blob/v1.0/src/tasks/mod.rs#L768), the shell task sleeps for 100 ms when a task is running. This reduced the cpu usage of the shell task significantly from ~80% to 0 - 1%.

## 8. Task identification with strings (without lifetime parameter) causes compiler issue
**Symptoms**

If using a string instead of chars to identify a task (beneath the PID) the following compiler error shows up:
```bash
missing lifetime specifier
```

**Caus(es)**

Using strings as field in the [TaskData]() struct requires to pass lifetime specifiers.

**Fix**

Due to lack of time this has not been implemented but can be enhanced to provide a smoother handling of tasks:
* adjustment of TaskData struct (lifetime parameter)
* htop should be changed to be able to handle strings generally and strings with big lengths

