### 内存访问


+ DS和\[address\]
    + 80x86CPU中的DS段寄存器同常用来存放要访问的数据的段地址
    + 索引时默认使用DS中的段地址，和指令给出的偏移地址进行寻址
    + 当然，也可以显示的给出段寄存器


+ mov、add、sub
    + mov 可以: 
        + *立即数(idata)* 送入通用寄存器
        + 立即数送入内存单元
        + 寄存器和寄存器间相互传送
        + 内存单元和寄存器间相互传送
        + **不能直接将数据送入段寄存器**
    + add、sub:
        + 格式: `add   r1(register)/m1(memory), r2/m2`
        + 返回: r1/m1 

+ 栈
    + 同高级语言相关概念
    + 栈寄存器SS(Stack Segment)和栈顶指针SP(Stack Point)时刻指向栈最顶端的数据
    + 栈空时，栈顶指针指向最高地址的下一位地址

+ 栈顶越界
    + 当栈空间满，再执行push指令，就会超出我们分配的栈空间，产生溢出，覆盖掉不应该被覆盖的数据
    + 当栈空，再指向pop指令，同理也产生溢出
    + 若栈空间占据了一整个栈段，则会覆盖掉最底/顶的数据

+ push、pop
    + 80x86CPU中，push指令的实现为: 
        ```
        sub     sp, 2  
        mov     ss:[sp], r/m
        ```
    + pop指令的实现为:
        ```
        mov     r/m, ss:[sp]  
        add     sp, 2
        ```


[Previouse Chapter](Asm-Register)

[Next Chapter](Asm-Debug)
