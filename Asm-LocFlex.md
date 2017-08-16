### 更灵活定位内存地址

+ and和or
    + *and(按位与)*: 同真为真，其余为假
    + 通常用于将某个数据的某一位置0
    + 例如 `and      al, 10111111b`，即可将al的第六位置0
    + *or(按位或)*: 同假为假，其余为真
    + 通常用于将某个数据的某一位置1
    + 例略

+ 以字符形式给出的数据
    + 用'....'表示字符串
    + 例如: `db      unIX` ，相当于 `db      75h, 6eh, 49h, 58h` 

+ 大小写转换
    + 大写字母恒比小写字母的ASCII码小20h
    + 体现在二进制代码中，大写字母的第5位恒为0，小写字母恒为1
    + 则大写字母转换成小写只需 `or     [bx], 00100000b` 
    + 小写字母转换为大写 `and       [bx], 11011111b` 
    + 大小写互相转换 `xor     [bx], 20h`

+ \[bx+idata\]
    + 还可以表述为\[idata+bx\]、idata\[bx\]、\[bx\].idata三种形式
    + idata\[bx\]形式中，idata可以表述为数组首地址
    + \[bx\].idata形式中，idata可以表述为结构体内数据的offset

+ si和di
    + *源变址寄存器si(source index)* 、*目的变址寄存器di(destination index)*常用来进行复制功能，ds:si指向被复制内存, ds:di指向目的内存，然后使用循环完成复制(或其他操作)
    + 可以利用\[bx(si/di)+idata\]使程序更加简洁

+ \[bx+si\]和\[bx+di\]
    + 还可以表述为\[bx\]\[si\]
    + 用于二维数组

+ \[bx+si+idata\]和\[bx+di+idata\]
    + 还可以表述为\[bx+idata+si\]、\[idata+bx+si\]、idata\[bx\]\[si\]、\[bx\].idata\[si\]、\[bx\]\[si\].idata
    + 用于表格中的数据项: \[bx\].idata\[si\]可以表述为表.行\[属性\], idata\[bx\]\[si\]可以表述为表\[行\]\[属性\]; idata也可以表述为某行某属性中某成员变量的offset

+ 灵活的寻址方式
    + \[idata\], 立即寻址，汇编中等效于idata
    + ds:/es:\[idata\], 直接寻址
    + \[bx\]、\[si\], 寄存器间接寻址
    + \[bx+idata\]、\[si+idata\], 寄存器相对寻址
    + \[bx+si\], 基址变址寻址
    + \[bx+si+idata\] , 相对基址变址寻址
    + *bx和bp可以相互替换，si和di同样也可以*


[Previouse Chapter](Asm-MultiSeg)

[Next Chapter](Asm-DataPro)


