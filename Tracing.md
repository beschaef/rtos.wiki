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
For easier usage the trace!() macro has three rules:
 * no argument prints -> "function name - timestamp(tsc) - ""
 * with argument prints -> "function name - timestamp(tsc) - "argument"
 * with multiple arguments prints -> "function name - timestamp(tsc) - "text with arguments"


## Further enhancements
* Possibility to set different tracing levels (e.g. sparse, verbose, all, ... )

