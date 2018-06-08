## Changing from blog edition 1 (Phil Opp) to edition 2


## Own implementations - enhancement of blog posts
### 1. page_faults during task switches
**Symptoms**

When switching between two tasks ([Task 1](https://github.com/beschaef/rtos/blob/benny/src/scheduler/mod.rs#L79), [Task 2](https://github.com/beschaef/rtos/blob/benny/src/scheduler/mod.rs#L102)) which respectively increment a number and display these on the screen, after some time a page_fault exception occurs
Task 1

**Assumptions/Guesses**

**Caus(es)**

**Fix**

***
### 2. Deadlocks during task switches
**Symptoms**

**Assumptions/Guesses**

**Caus(es)**

**Fix**
***
### 3. Too fast writing to vga_buffer results in random/unwanted print positions on the screen**
**Symptoms**

**Assumptions/Guesses**

**Caus(es)**

**Fix**