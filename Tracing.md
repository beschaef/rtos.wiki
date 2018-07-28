# [Tracing](https://github.com/beschaef/rtos/blob/benny/src/features/trace/mod.rs)

## Preliminary considerations
* When should the tracing functionality be active?
    * Every time a function is entered or left
* Which information is necessary to implement a very basic tracing system?
    * Name of calling function
    * timestamp

## Implementation details
The Trace is an empty struct, wrapped by a spin::Mutex. Actually the trace writes on the stdio Port (0x03f8).
To prevent Errors and or faults interrupts are disabled while writing.
For a better usage and more detailed informations there are different leven for tracing. There is a simple macro to change the trace level. It is also possible to change the level in the running system.
Also there are different macros for each trace level.
 
For easier usage the trace!() macro has three rules:
 * no argument prints -> "travelevel - function name - timestamp(tsc) - ""
 * with argument prints -> "travelevel - function name - timestamp(tsc) - "argument"
 * with multiple arguments prints -> "travelevel - function name - timestamp(tsc) - "text with arguments"


