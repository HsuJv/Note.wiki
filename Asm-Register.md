### 寄存器

1. 通用寄存器
    1. ax, bx, cx, dx通常用来存放一般性数据
    2. 可以分别为分8位的ah, al, bh, bl, etc.以兼容8位程序
    3. 32位CPU中每个寄存器名前面加e(eax等),64位中为r

2. 字的在寄存器中的存储
    1. *字(Word)* = 2 Bytes
    2. 高8位存放在ah中，低8位在al中

3. 物理地址
    1. CPU访问内存单元时要给出内存单元的地址，所有内存单元一维线性分布
    2. 他们的唯一的地址编号即为物理地址
    3. 80x86CPU的物理地址 = 段地址 * 16 + 偏移地址(用内部16位的数据线充分利用外部20位的地址总线进行寻址)

4. *段(Segment)* 的概念
    1. 段的划分来自CPU，因为偏移寻址的存在，给出段的概念方便管理内存
    2. 一个段可以定位ffff = 64K个内存单元
    3. 根据需要，将地址联系、起始地址为16的倍数的一组内存单元定义为一个段

5. 段寄存器
    1. 80x86CPU有四个段寄存器: *CS(Code Segment)*, *(Data Segment)*, *SS(Stack Segment)*, *ES(Extra Segment)*
    2. 32、64位CPU中的拓展同通用寄存器

6. CS:IP
    1. CS: 代码段寄存器
    2. IP: 指令指针寄存器
    3. 任意时刻，CPU总在执行CS:IP指向的内存单元的指令
    4. 80x86CPU加点启动或复位的时候，CS = ffffH, IP = 0000H
    5. CS, IP无法通过mov指令改变，可以通过转移指令jmp的相关指令改变

[Previouse Chapter](Asm-Basic)

[Next Chapter](Asm-MemAccess)
