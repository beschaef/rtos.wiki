Welcome to the rtos wiki!

During summer term 2018 we developed a basic operating systems with Rust based on [Phil Oppermann's blog series](https://os.phil-opp.com/). With the help of this blog series we implemented:
* a minimal Rust kernel
* a possibility to print on the screen
* a frame allocator
* paging
* a kernel heap and memory allocator
* exception handling

After having these things done, we enhanced the system by the following features:
* Tracing
    * Possibility to trace information or errors via the serial port in qemu.
* Scheduler
    * Schedule different tasks with *EDF*.
* Tasks
    * Structure and functions to implement different tasks.
* Tetris
    * A game to play with scheduling, interrupts and user input.
* Shell
    * Possibility to interact with the OS.

A detailed description of the named features can be found in the rustdoc of our project.
We are aware of the fact that some of the implemented features should or can be done in a more proficient way.
If so, we make proposals in our rustdoc with how to make things more professional to make the system more stable and flexible. 


[Problems and Bugs during development](https://github.com/beschaef/rtos/wiki/Problems-and-bugs-during-development)

[Debugging](https://github.com/beschaef/rtos/wiki/Debugging)