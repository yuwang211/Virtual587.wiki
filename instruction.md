| Instruction | code | number of argument | arg0 | arg1 | arg2 | description |
| ------ | ------ | :------: | ------ | ------ | ------ | ------ |
| nop | 0x00 | 0 | |  |  |  |
| mov | 0x01 | 2 | reg, mem | reg, mem, num |  |  |
| add | 0x02 | 2 | reg, mem | reg, mem, num |  |  |
| sub | 0x03 | 2 | reg, mem | reg, mem, num |  |  |
| mul | 0x04 | 2 | reg, mem | reg, mem, num |  |  |
| div | 0x05 | 2 | reg, mem | reg, mem, num |  |  |
| mod | 0x06 | 2 | reg, mem | reg, mem, num |  |  |
| shl | 0x07 | 2 | reg, mem | reg, mem, num |  |  |
| shr | 0x08 | 2 | reg, mem | reg, mem, num |  |  |
| and | 0x09 | 2 | reg, mem | reg, mem, num |  |  |
| or | 0x0A | 2 | reg, mem | reg, mem, num |  |  |
| xor | 0x0B | 2 | reg, mem | reg, mem, num |  |  |
| not | 0x0C | 1 | reg, mem | |  |  |
| pow | 0x0D | 2 | reg, mem | reg, mem, num |  |  |
| sin | 0x0E | 2 | reg, mem | reg, mem, num |  |  |
| cos | 0x0F | 2 | reg, mem | reg, mem, num |  |  |
| eq  | 0x10 | 3 | reg, mem | reg, mem, num | reg, mem, num | set 1 if arg1 == arg2, 0 otherwise| 
| neq | 0x11 | 3 | reg, mem | reg, mem, num | reg, mem, num | set 1 if arg1 != arg2, 0 otherwise| 
| le  | 0x12 | 3 | reg, mem | reg, mem, num | reg, mem, num | set 1 if arg1 < arg2, 0 otherwise| 
| leq | 0x13 | 3 | reg, mem | reg, mem, num | reg, mem, num | set 1 if arg1 <= arg2, 0 otherwise| 
| int | 0x14 | 1 | reg, mem | |  | float to int |
| flt | 0x15 | 1 | reg, mem | |  | int to float |
| jmp | 0x16 | 1 | reg, mem, num | |  | |
| jz  | 0x17 | 2 | reg, mem, num | reg, mem, num |  |  jump to arg0 if arg1 is zero |
| jnz | 0x18 | 2 | reg, mem, num | reg, mem, num |  |  jump to arg0 if arg1 is non-zero |