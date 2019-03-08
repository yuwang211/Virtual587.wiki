A+B problem
```
int main()
{
   int a, b;
   a = readInt();
   b = readInt();
   writeInt(a + b);
   return 0;
}
```

```
main:
sub sp, 8
call readInt
mov local[4], r[0]
call readInt
mov local[0], r[0];
push local[4]
push local[4]
mov r[1], local[0]
add sp, 4
mov r[2], local[0]
add sp, 4
add r[1], r[2]
push r[1]
call writeInt
add sp, 8
mov r[0], 0
```

A+B problem with function
```
int sum(int a, int b)
{
   return a + b;
}
int main()
{
   int a, b;
   a = readInt();
   b = readInt();
   writeInt(sum(a + b));
}
```

```
sum:
push local[8]
push local[8]
mov r[1], local[0]
add sp, 4
mov r[2], local[0]
add sp, 4
add r[1], r[2]
push r[1]
mov local[0], r[0]
add 12
jmp local[-8]
main:
sub sp, 8
call readInt
mov local[4], r[0]
call readInt
mov local[0], r[0]
push local[4]
push local[4]
call sum
push r[0]
call writeInt
add sp, 8
mov r[0], 0
```