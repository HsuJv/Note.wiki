### 实验: 
    > 程序如下，编写code段中的代码，将a段和b段的数据依次相加，将结果存到d段中

    ```
    assume cs : code
    ```

    ```
    a segment
        db 1, 2, 3, 4, 5, 6, 7, 8
    a ends
    ```

    ```
    b segment
        db 1, 2, 3, 4, 5, 6, 7, 8
    b ends
    ```

    ```
    d segment
        db 0, 0, 0, 0, 0, 0, 0, 0
    d ends
    ```

    ```
    code segment
    start:
    ...
    code ends
    end start
    ```

思考：80x86CPU中的段寄存器有且只有CS, DS, ES, SS四个，显然CS, SS不能用来指向abd三个段中的任意一个，则可用寄存器仅两个(DS, ES)

在不改变源数据的情况下，则最简单的解决方案就是先通过8次循环将数据段a中的数据复制到d段中
    

    ```
        mov cx, 8   ; loop for 8 times
    s1:
        xor ax, ax
        mov al, es:[bx]
        mov [bx], al
        inc bx
        loop s1      ; end loop1
                     ; 数据段a的内容被送入d
    ```


接着，再进行8次循环，一次使用 `add` 指令将b段数据与d段数据相加，结果保存在d段


    ```
        mov cx, 8
    s2:
        xor ax, ax
        mov al, es:[bx]
        add [bx], al
        inc bx
        loop s2       ; end loop2
    ```


详细代码在Repository中可见

[Return To Notes](Asm-MultiSeg)