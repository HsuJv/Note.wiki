### Call和Ret指令

+ ret和retf
    * ret指令利用栈中的数据修改ip，实现近转移
    * 实现:
        ```
        pop     ip
        ```
    + retf则实现远转移
    + 实现: 
        ```
        pop     ip
        pop     cs
        ```

+ call
    * call指令通常跟ret配合
    * CPU进行call指令进行两步操作：
        1. 将当前的ip或cs:ip入栈
        1. 转移(jmp)
    + call指令不能实现短转移，除此外，call实现转移的方法和jmp的原理相同
    + 格式:
    ```
        call    标号  ; 16位位移  = 标号处地址减去call指令后第一个字节的地址
        call    far ptr     标号 
        call    r
        call    word ptr    m
        call    dword ptr   m
    ```

+ call和ret配合使用
    * 通过call和ret配合使用，实现子程序的功能，完成子程序的封装
    * 使程序更为结构化

+ mul
    * 乘法指令*mul(multiply)* : `mul    r/m`
    * 相乘的两个数，要么都是8位(al和8-bits r/m)，要么都是16位(ax和16-bits r/m)
    * 结果: ax(8-bits), dx(高位)和ax(低位)(16-bits)

+ 模块化程序设计
    * 由call和ret支持
    * 同高级语言中相关概念

### 实验1:
    > 编写一个通用的子程序来实现显示字符串的功能
    > 子程序描述: 
    > 功能: 在指定的位置，用指定的颜色，显示一个用0结束的字符串
    > 参数: (dh) = 行号, (dl) = 列号
    >       (cl) = 颜色, ds:si指向字符串的首地址
    > 返回: 无

[Think And Solve](Asm-ExCh10-1)

### 实验2:
    > 编写一个通用的子程序来实现不会溢出的除法运算，被除数为dword型，除数为word
    > 型，结果为dword型
    > 参数: (ax) = dword型数据的低16位
    >       (dx) = dword型数据的高16位
    >       (cx) = 除数
    > 返回: (dx) = 商的高16位
    >       (ax) = 商的低16位
    >       (cx) = 余数

[Think And Solve](Asm-ExCh10-2)

[Previouse Chapter](Asm-Jmp)

[Next Chapter](Asm-CallRet)