Inner memory contains three parts: registers, stack and heap.

stack stores only four types of data:
   1. address of instructions memory
   2. address of stack
   3. address of heap 
   4. local variable of basic type
each unit of stack is 8 bytes. The size of stack can be defined by user and is default 4M.

heap stores global and non-basic type of local variables(array, class). the address is randomly allocated by the virtual machine.

registers contains following:
1. r[0]~r[15]: store address or basic type, 8 bytes of each
2. sp(r[15]): the address of stack top
3. ip(r[14]): the address of current instrunctions