### 实验: 
    > 分析下面程序，在运行前思考，这个程序可以正确返回吗？
    > 运行后思考，为什么会是这种结果？

```
assume cs:codesg
codesg segment
    mov     ax, 4c00h
    int     21h
start:
s:
    nop
    nop
    mov     di, offset s
    mov     si, offset s2
    mov     ax, cs:[si]
    mov     cs:[di], ax     

s0:
    jmp     short   s

s1:
    mov     ax, 0
    int     21h
    mov     ax, 0

s2:
    jmp     short   s1
    nop
codesg ends
end start
```

思考: 因为编译器在编译程序时就会根据offset给出的标号计算出偏移量， 所以 `mov   cs:[di], ax` 复制给cs:\[offset s\]的开头的指令并不是 `jmp   short   s1` 而是 `jmp     short   offset s2 - offset s1 + 2` 从而导致程序跳转到s标号后，ip的值继续变小，接着执行代码段最开始的返回指令

[Return To Notes](Asm-Jmp)
