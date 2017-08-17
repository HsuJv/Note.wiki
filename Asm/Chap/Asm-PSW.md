### 标志寄存器

+ 80x86CPU中的PSW结构
>      15  14  13  12  11  10  9   8   7   6   5   4   3   2   1   0
>                      OF  DF  IF  TF  SF  ZF      AF      PF      CF

+ ZF
    * *ZF(Zero Flag)*
    * 当相关指令执行后
        - 结果为0, ZF = 1
        - 结果为非0, ZF = 0
    * 80x86CPU中有的指令会影响标志寄存器，他们大多是运算指令
    * 有些指令不会影响，他们多少传送指令

+ PF
    * *PF(Parity Flag)*
    * 当相关指令执行后，结果的所有二进制中1的个数
        - 为偶数, PF = 1
        - 为奇数, PF = 0

+ SF
    * *SF(Sign Flag)*
    * 它记录指令执行后，结果的最高位
    * SF仅对有符号数起作用

+ CF
    * *CF(Carry Flag)*
    * 记录 **无符号** 运算中，运算结果最高有效位向更高位的进位或借位
        - 有进位或借位, CF = 1
        - 无进位或借位, CF = 0
+ OF
    * *OF(Overflow Flag)*
    * 记录  **有符号** 运算时是否发生溢出
        - 有溢出, OF = 1
        - 无溢出, OF = 0

+ adc
    * 带进位加法
    * adc   ax, bx 等效于 (ax) = (ax) + (bx) + CF
    * 利用adc指令可以对任意大数据进行相加运算

+ sbb
    * 带借位减法
    * sbb   ax, bx 等效于 (ax) = (ax) - (bx) - CF
    * 利用sbb指令可以对任意大数据进行相减运算

+ cmp
    * 功能相当于减法指令
    * cmp   r1/m1, r2/m2
    * 执行后仅影响PSW，不保存结果
    * cmp对无符号数的比较
        - r1 = r2, ZF = 1
        - r1 != r2, ZF = 0
        - r1 < r2, CF = 1
        - r1 >= r2, CF = 0
        - r1 <= r2, CF | ZF = 1
        - r1 > r2, CF & ZF = 0
    * cmp对有符号数的比较
        - r1 = r2, ZF = 1
        - r1 != r2, ZF = 0
        - r1 < r2, (SF = 1 & OF = 0) | (SF = 0 & OF = 1)
        - r1 >= r2, (SF = 0 & OF = 0) | (SF = 1 & OF = 1)

+ 检测比较结果的条件转移指令
>     指令    含义              检测标志位
>     je    jump if equal       ZF = 1
>     jne   jump if not equal   ZF = 0
>     jb    jump if below       CF = 1
>     jnb   jump if not below   CF = 0
>     ja    jump if above       CF = 0 and ZF = 0
>     jna   jump if not above   CF or ZF = 0

+ DF标志和串传送
    * *DF(Direction flag)*
    * 在串处理指令中，控制si、di的增减
    * DF = 0 (CLD): 每次串处理指令操作后si、di递增
    * DF = 1 (STD): 每次串处理指令操作后si、di递减
    * 串处理指令有movsb、movsw等，一般和rep配合使用
    * rep指令，根据cx的值，重复执行后面的串传送指令

+ pushf和popf
    * pushf: 将标志寄存器的值压入栈
    * popf: 从栈中弹出数据，送入标志寄存器中

+ 标志寄存器在Debug中的显示
>     标志位   =1  =0
>       ZF     ZR  NZ
>       PF     PE  PO
>       SF     NG  PL
>       OF     OV  NV
>       AF     AC  NA
>       DF     DN  UP 
>       IF     EI  DI
>       TF     --  --

[Previouse Chapter](Asm-CallRet)

[Next Chapter](Asm-In_Interrupt)
