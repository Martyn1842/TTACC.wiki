Components are the individual pieces of hardware which add onto the bus and core of a computer, extending its functionality. A component may evaluate a function, hold memory, communicate with things outside the computer, or any combination of these things. At least some connection to the bus is required, otherwise the computer would not be able to interface with it.
<br><br>
Whatever category they may fall into any component with both input and output must take a constant number of ticks for an input to reach an output. These delays being constant for each component is necessary to the scheduling of instructions and to facilitate [instruction pipelining](https://en.wikipedia.org/wiki/Instruction_pipelining). If data may take multiple paths of different length through a component the paths should be padded to equal length.

> A component is likely to follow this general template, but unlikely to contain all of it
>
> <img src="https://github.com/Martyn1842/TTACC/wiki/images/Template Component.svg" width = 50%>


<br><br>
***
## Function Components
The fundamental caluclating hardware of the computer. A strict function component has no memory and no side effects, except for the result(s) it returns nothing within or without the computer is changed. Such a component can have one or more inputs corresponding to its arguments and one or more outputs for its returns (a pure function with none of either would do nothing).

> NEG has one input which it arithmetically negates and returns to one output.
>
> <img src="https://github.com/Martyn1842/TTACC/wiki/images/NEG Component.svg" width = 50%>


<br><br>
***
## Memory Components
Components with memory only simply hold data and form the various kinds of storage a computer uses; such as registers, ROM, RAM, and anything more exotic that may be required. It is likely that all components with memory in a TTACC computer will be memory only to streamline other components as memory is not required for computation. It is possible that specialised signal processing hardware or similar may need no memory of any kind.
<br><br>
Many components lacking memory does result in data being lost if the program is not ready to 'catch' it when it is made available to the bus, the scheduling necessary to do this is handled by the compiler however.

> RAM has inputs for Write Address and Write Data, which are written to simultaneously to store data. Writing to the Read Address input will cause it to return the fetched value to the Read Data output. (See RAM for its additional features.)
>
> <img src="https://github.com/Martyn1842/TTACC/wiki/images/RAM Component.svg" width = 50%>


<br><br>
***
## I/O Components
As interesting as a computer may still be without the ability to communicate with anything else it probably won't be of any use, that is where I/O components come in. They may include signal sanitisation or latches but fundamentally they allow the computer to listen, speak, and respond to the world around it.
<br><br>
I/O devices in TTACC computers have one or more addresses on the bus and are written to or read from just like any other component, so may be considered [memory mapped I/O](https://en.wikipedia.org/wiki/Memory-mapped_I/O). Writing to I/O however will always have side effects as the computer affects the world outside it. I/O is also by its nature external and undefined, the compiler therefore is unable to do any partial interpreting of it.

> These simple I/O components write data out to and read data in from external devices respectively, they might report the contents of a logistics network or dispatch a train, or any number of things.
>
> <img src="https://github.com/Martyn1842/TTACC/wiki/images/IO Components.svg" width = 50%>