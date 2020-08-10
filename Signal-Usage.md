****Signal types with special use. Unless stated, effects described are when applied to the execute line and can otherwise be used freely.****


|  Signal | Use | Notes |
|-|-|-|
| signal-dot | Internal Use, Primary instruction indexes | Preferred for internal use signals of custom hardware. External application to the execute line will result in immediate execution of any instruction of that index. External application to the literal or data lines may result in activation of bus gates on that line. |
| signal-info | Alternate instruction indexes | Used for instructions which must be executed 1 tick after an instruction with a signal-dot index. |
| signal-check | Delay time | Value will be added to delay jump timer. When delay jump timer reaches 0 the accumulated delay jump index will be executed. A simultaneous delay jump index will be delayed by the value+3 ticks. |
| signal-black | Delay jump | Value will be added to delay jump index. Accumulated value is the next signal-dot index instruction to execute. Reset to 0 upon execution. |
| signal-grey | Short delay jump |  Execute any signal-dot instruction of equal index after 2 ticks. |
| signal-white | Halt | >0 to set Halt state, <0 to unset. Halt set only holds delay jump, delay timer continues decrementing and other jump types are unaffected.  |
| signal-Z | Gate control start | Controls bus gates for first addresses. Once exhausted preceding signals will be used in order. |