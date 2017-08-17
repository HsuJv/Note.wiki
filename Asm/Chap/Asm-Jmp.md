### 转移指令的原理

+ 80x86CPU中转移指令的分类
    * 无条件转移(如: jmp)
    * 条件转移(如: ja, jz, jb等)
    * 循环指令
    * 过程
    * 中断

+ offset
    * 伪指令 *offset* 取得一个标号的偏移地址
    * 例如 `mov   ax, offset 标号`
    * 可以通过 `offset 标号end - 标号start` 计算某一段数据的长度

+ jmp
    * 无条件转移指令 *jmp(jump)*
    * 可以只修改ip，也可以同时修改cs:ip
    * 需要给出转移的目的地址、转移的距离(short(-128~127), near(-32769~32767), far(between segments))
    * 除远转移外，其余转移通过计算相对当前ip的偏移量修改ip，从而实现跳转
    * 当转移地址在寄存器中，相当于短转移或近转移
    * 当转移地址在内存中，通过word ptr实现段内转移，dword ptr实现段间转移，其中低地址存放ip，高地址存放cs

+ jcxz
    * *jcxz(jump if cx is zero)*是有条件转移指令
    * 所有有条件转移指令都是短转移
    * 格式: `jcxz     标号`

+ loop
    * loop指令为循环指令，所有的循环指令都是短转移

### 实验1: 
    > 分析下面程序，在运行前思考，这个程序可以正确返回吗？
    > 运行后思考，为什么会是这种结果？

```
assume cs:codesg
codesg segment
    mov     ax, 4c00h
    int     21h
start:
s:
    nop
    nop
    mov di, offset s
    mov si, offset s2
    mov ax, cs:[si]
    mov cs:[di], ax     

s0:
    jmp     short   s

s1:
    mov     ax, 0
    int     21h
    mov     ax, 0

s2:
    jmp     short   s1
    nop
codesg ends
end start
```

[Think And Solve](Asm-ExCh09-1)

### 实验2:
    > 编程。在屏幕中间分别显示绿色、绿底红色、白底蓝色的字符串'Welcome to 
    > masm!'
    > 
    > 编程所需的知识通过阅读、分析下面的材料获得
    > 80x25彩色字符模式显示缓冲区的结构：
    > 
    > 内存地址空间中，b8000h-bffffh共32KB的空间，为80x25彩色字符模式显示 缓冲区
    > 向这个地址空间写入数据，写入的数据，写入的内容会立即出现在显示器上
    > 
    > 在80x25彩色字符模式下，显示器可以显示25行，每行80个字符，每个字符可以有
    > 256种属性(背景色、前景色、闪烁、高亮等组合信息)
    > 
    > 这样，一个字符在显示缓冲区中要占两个字节，分别存放字符的ASCII码(低地址)
    > 和属性(高地址)，80x25模式下，一屏的内容在显示缓冲区共占4000个字节
    > 
    > 显示缓冲区分为8页，每页4KB≈4000B。显示器可以显示任意一页的内容，一般情况
    > 下，显示第0页(b8000h-b8f9f)的内容
    > 
    > 属性字节的格式：
    >           7   6   5   4   3   2   1   0
    > 含义     BL   R   G   B   I   R   G   B
    >          闪烁    背景    高亮    前景

[Think And Solve](Asm-ExCh09-2)

[Previouse Chapter](Asm-DataPro)

[Next Chapter](Asm-CallRet)
