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
   writeInt(sum(a, b));
   return 0;
}
```

```
sum:
push s[2]
push s[2]
mov r[0], s[0]
mov r[1], s[1]
add sp, 2
add r[1], r[0]
push r[1]
mov r[0], s[0]
add sp, 1
add sp, 3
jmp local[-1]
main:
sub sp, 2
call readInt
mov local[1], r[0]
call readInt
mov local[0], r[0]
push local[1]
push local[1]
call sum
push r[0]
call writeInt
add sp, 2
mov r[0], 0
```