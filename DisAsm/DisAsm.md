<!-- MarkdownTOC -->

- [OllyDbg](#ollydbg)
- [小端标记法](#%E5%B0%8F%E7%AB%AF%E6%A0%87%E8%AE%B0%E6%B3%95)
- [栈帧](#%E6%A0%88%E5%B8%A7)

<!-- /MarkdownTOC -->

### OllyDbg

+ 调试器命令
``` 
     快捷键        含义
     Ctrl+F2       重新开始调试
     F7            单步步入
     F8            单步步过
     Ctrl+F9       函数内部运行直到retn, 跳出函数
     Ctrl+G        移动到指定位置, 用来查看代码或内存
     F4            执行到光标位置
     ;             添加注释
     :             添加标签
     F2            设置或取消断点
     F9            运行(若设置了断点, 则停到断点处)
     *             显示当前eip(命令指针)位置
     -             显示上一个光标位置
     Enter         若光标处有call/jmp等指令, 则跟踪并显示相关地址
```

+ 入口点
    * *EP(Entry Point* 是Windows可执行文件(exe, dll, sys等)的代码入口点, 是执行应用程序时最先执行的代码的起始位置
    * 调试器打开文件时停止的地点即为文件的入口点

+ Base Camp
    * 每次重新运行调试器时, 调试都会返回EP处
    * 通过断点, 注释, 标签等方法设置一个Base Camp和不同的Stronghold, 可以方便调试过程

+ 快速查找指定代码的方法
    * 代码执行法: 从Base Camp开始不断按下F8(Step Over), 直到某一步出现要查找的函数的事件, 则该call指令为函数入口点
    * 字符串检索法: 鼠标右键菜单-Seach for-All referenced text strings, 可以在程序中查找指定字符串, 双击即可定位到引用该字符串的函数内部
    * API检索法(1): 鼠标右键菜单-Seach for-All intermodular calls, 找到程序调用的api, 双击定位
    * API检索法(2): 鼠标右键菜单-Seach for-Name in all calls, 找到程序调用的api, 双击定位, 并设置断点, 然后按F9执行, 此时寄存器中esp的值是进程栈的地址, 它记录了调用这个api之后程序返回的地址 

### 小端标记法

+ 字节序
    * 多字节数据在计算机内存中存储或在网络传输时各个字节的存储顺序
    * 主要分: 小端序(little endian), 大端序(big endian)

```
    Byte    b       = 0x12
    Word    w       = 0x1234
    Dword   dw      = 0x12345678
    char    str[]   = "abcde"
```

```
    Name    Size    Big Endian          Little Endian
    b       1       [12]                [12]
    w       2       [12][34]            [34][12]
    dw      4       [12][34][56][78]    [78][56][34][12]
    str     6       'a''b''c''d''e'     'a''b''c''d''e'
```

+ 小端序低地址存储数据低位, 高地址存储数据高位
+ 大端序低地址存储数据高位, 高地址存储数据低位
+ 当数据为单一字节时, 无论采用大端序还是小端序, 字节的存储顺序都一样 

### 栈帧

+ 栈帧就是利用ebp寄存器访问栈内的局部变量, 参数, 函数返回地址等手段
+ 实现栈帧的汇编代码
```
    push    ebp         ; 函数开始(使用ebp前先保存)
    mov     ebp, esp    ; 把esp的值送到ebp中
    ...                 ; 函数体, 无论esp如何改变, ebp不变
    ...                 ; 以安全地访问局部变量, 参数
    mov     esp, ebp    ; 将函数起始地址返回esp
    pop     ebp         ; 返回前弹出之前保存的ebp
    retn                ; 函数终止
```

*retn* : `(eip) = (esp), (esp) = (esp) + 4`
*retn N* : `(eip) = (esp), (esp) = (esp) + 4 + N`