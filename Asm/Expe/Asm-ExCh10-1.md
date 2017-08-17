### 实验:
    > 编写一个通用的子程序来实现显示字符串的功能
    > 子程序描述: 
    > 功能: 在指定的位置，用指定的颜色，显示一个用0结束的字符串
    > 参数: (dh) = 行号, (dl) = 列号
    >       (cl) = 颜色, ds:si指向字符串的首地址
    > 返回: 无

思考：在子程序中，首先通过dh和dl定位到b800段中相应的偏移处

```
    xor     ax, ax  ; ax置0
    mov     al, dh  ; 得到dh的值
    sub     ax, 1   
    mov     bl, 0a0h
    mul     bl      ; 计算出第dh行0列相对b800:0的偏移
    xor     dh, dh
    add     dx, dx
    add     ax, dx      
    sub     ax, 2   ;要打印的第一个字符的偏移
```

接着，cx置零，开始循环复制，在循环中不停的将源字符串的值送入cl, 再送入al，ah被送入颜色代码，最后将ax送入显示缓冲区，当字符串尾的0被送入cl时，
cx = 0， 退出循环。

```
    xor     cx, cx
trans:      
    mov     cl, [si]
    mov     al, [si]
    mov     es:[bx], ax
    add     bx, 2
    inc     si
    inc     cx
    loop    trans
    ret
```

详细代码在Repository-Note中可见

[Return To Notes](Asm-CallRet)
