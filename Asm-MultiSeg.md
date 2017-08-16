### 包含多个段的程序

1. 在代码段中使用数据
    1. db: define byte, 定义字节型数据
    1. dw: define word
    1. dd: define dword(double word)

1. 在代码段中使用栈
    + 略

1. 把数据、代码、栈放入不同的段
    1. 把数据、代码、栈都放在代码段中显得很混乱
    1. 80x86CPU中，一个段的容量最大为64KB
    1. 用类似定义代码段的方法定义栈段和数据段，将它们放入不同的段中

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

[Think And Solve](Asm-ExCh06)

[Previouse Chapter](Asm-Bx_Loop)

[Next Chapter](Asm-LocFlex)
