### 实验:
    > 编写一个通用的子程序来实现不会溢出的除法运算，被除数为dword型，除数为word
    > 型，结果为dword型
    > 参数: (ax) = dword型数据的低16位
    >       (dx) = dword型数据的高16位
    >       (cx) = 除数
    > 返回: (dx) = 商的高16位
    >       (ax) = 商的低16位
    >       (cx) = 余数

思考：首先，先对高16位进行除法运算，此时低16位的值被保存入栈

```
    push    ax
    mov     ax, dx
    xor     dx, dx
    div     cx
```

执行完上述代码后，ax里是商的高16位，dx里是高16位里的余数，应该和原低16合为一个新的dword数据，分别放入dx、ax，此次除法运算肯定不会溢出

```
    pop     bx
    push    ax
    mov     ax, bx
    div     cx
```

最后，将余数送入cx，用之前压入栈中的第一次除法的商覆盖dx

```
    mov     cx, dx
    pop     dx
```

详细代码在Repository-Note中可见

[Return To Notes](Asm-CallRet)