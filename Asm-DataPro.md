### 数据处理的两个基本问题

+ bx, si, di, bp
    * 80x86CPU中，有且只有四个寄存器(bx, si, di, bp)可以用在'\[...\]'进行内存单元的寻址
    * bx和bp不能同时出现在一个'\[ \]'中
    * si和di不能同时出现在一个'\[ \]'中
    * 只要没有显式指明段地址，若bp出现，则默认为ss段，否则为ds段

+ 机器指令处理的数据所在位置
    * 绝大部分机器指令都是进行数据处理(读取、写入、运算)的指令
    * 指令所要处理的数据可以位于CPU内部、内存、端口

+ 指令要处理的数据有多长
    * 通过寄存器名指明要处理的数据长度
    * 没有寄存器名的情况下，用操作符X ptr(X = byte/word/dword/qword)指明内存单元的长度
    * 有些指令默认了数据长度，例如: push、pop

+ div
    * *除法指令div(division)* : `div    r/m`
    * 除数: 8-bits/16-bits，在寄存器或内存单元中
    * 被除数: (默认)放在ax(8-bits)或dx(high)和ax(low)(16-bits)中
    * 商: al(8-bits)或ax(16-bits)
    * 余数: ah(8-bits)或dx(16-bits)

+ dup
    * 伪指令 *dup(duplication)*
    * 配合db、dw、dd等伪指令使用
    * `db   x dup(y)    ;重复定义x次数据y`

### 实验: 
    > Power idea 公司从1975年成立一直到1995年的基本情况如下
    > 
    > 年份    收入(千美元)     雇佣(人)       人均收入(千美元)
    > 1975      16              3                   ?
    > 1976      22              7                   ?
    > 1977      38              9                   ?
    > ...
    > 1995      5937000         17800               ?
    > 
    > 下面的程序中，已经定义好了这些数据

```
assume cs:codesg, ds:datasg, ss:stacksg

datasg segment
    db     '1975','1976','1977','1978','1979','1980','1981','1982','1983'
    db     '1984','1985','1986','1987','1988','1989','1990','1991','1992'
    db     '1993','1994','1995'    ; 21年
    dd      16, 22, 382, 1356, 2390, 8000, 16000, 24486, 50065 
    dd      97479, 140417, 197514, 345980, 590827, 803530, 1183000, 1843000, 2759000
    dd      3753000, 4649000, 5937000    ; 21年内的总收入
    dw      3, 7, 9, 12, 28, 38, 130, 220, 476
    dw      778, 1001, 1442, 2258, 2793, 4037, 5635, 8226, 11542
    dw      14430, 15257, 17800  ; 21年雇佣员工数
datasg ends

table segment
    db      21  dup('year summ ne ?? ')
table ends
```

    > 编程，将data段中的数据按如下格式写入到table段中，并计算21年中的人均收入(取整)，结果也按照下面的格式保存在table段中
<img src="data:image/png;base64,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