<!-- MarkdownTOC -->

- [OllyDbg](#ollydbg)
    - [调试器命令](#%E8%B0%83%E8%AF%95%E5%99%A8%E5%91%BD%E4%BB%A4)
    - [入口点](#%E5%85%A5%E5%8F%A3%E7%82%B9)
    - [Base Camp](#base-camp)
    - [快速查找指定代码的方法](#%E5%BF%AB%E9%80%9F%E6%9F%A5%E6%89%BE%E6%8C%87%E5%AE%9A%E4%BB%A3%E7%A0%81%E7%9A%84%E6%96%B9%E6%B3%95)
- [小端标记法](#%E5%B0%8F%E7%AB%AF%E6%A0%87%E8%AE%B0%E6%B3%95)
    - [字节序](#%E5%AD%97%E8%8A%82%E5%BA%8F)
- [栈帧](#%E6%A0%88%E5%B8%A7)
- [函数调用约定](#%E5%87%BD%E6%95%B0%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)
    - [cdecl](#cdecl)
    - [stdcall](#stdcall)
    - [fastcall](#fastcall)
- [PE文件格式](#pe%E6%96%87%E4%BB%B6%E6%A0%BC%E5%BC%8F)
    - [*PE\(Portable Executable\)* 文件](#peportable-executable-%E6%96%87%E4%BB%B6)
    - [PE文件种类](#pe%E6%96%87%E4%BB%B6%E7%A7%8D%E7%B1%BB)
    - [基本结构](#%E5%9F%BA%E6%9C%AC%E7%BB%93%E6%9E%84)
    - [VA & RVA](#va--rva)
    - [PE头](#pe%E5%A4%B4)
    - [映像\(Image\)](#%E6%98%A0%E5%83%8Fimage)
    - [IAT](#iat)
    - [EAT](#eat)
- [运行时压缩](#%E8%BF%90%E8%A1%8C%E6%97%B6%E5%8E%8B%E7%BC%A9)
    - [数据压缩](#%E6%95%B0%E6%8D%AE%E5%8E%8B%E7%BC%A9)

<!-- /MarkdownTOC -->

### OllyDbg

##### 调试器命令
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

##### 入口点
* *EP(Entry Point* 是Windows可执行文件(exe, dll, sys等)的代码入口点, 是执行应用程序时最先执行的代码的起始位置
* 调试器打开文件时停止的地点即为文件的入口点

##### Base Camp
* 每次重新运行调试器时, 调试都会返回EP处
* 通过断点, 注释, 标签等方法设置一个Base Camp和不同的Stronghold, 可以方便调试过程

##### 快速查找指定代码的方法
* 代码执行法: 从Base Camp开始不断按下F8(Step Over), 直到某一步出现要查找的函数的事件, 则该call指令为函数入口点
* 字符串检索法: 鼠标右键菜单-Seach for-All referenced text strings, 可以在程序中查找指定字符串, 双击即可定位到引用该字符串的函数内部
* API检索法(1): 鼠标右键菜单-Seach for-All intermodular calls, 找到程序调用的api, 双击定位
* API检索法(2): 鼠标右键菜单-Seach for-Name in all calls, 找到程序调用的api, 双击定位, 并设置断点, 然后按F9执行, 此时寄存器中esp的值是进程栈的地址, 它记录了调用这个api之后程序返回的地址 

### 小端标记法

##### 字节序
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

### 函数调用约定

+ *Calling Convention* 即函数调用约定, 它是对函数调用时如何穿参的一种约定
    * 调用函数前先把参数压入栈然后再传递给函数
    * 栈是定义在进程中的一段内存空间, 向下扩展, 其大小被记录在PE头中
    * 函数执行完成后, 栈中参数会被自然覆盖, 无须清理空间
    * 函数执行完毕后, ESP恢复到调用前, 这样可引用的栈的大小才不会缩减
    * 主要的函数调用约定如下: cdecl, stdcall, fastcall

##### cdecl
* cdecl是主要用在C语言中的使用方式, 调用者负责处理栈
* 好处在于, 它可以像C语言的printf()函数一样, 向被调用函数传递长度可变的参数, 这种长度可变的参数在其他调用约定中很难实现
```
push    argn
push    arg(n-1)
...
push    arg1
calls   func
```

##### stdcall
* stdcall方式常用win32 api, 该方式由被调用者负责清理栈.
* 如果在c语言中想使用stdcall方式编译, 使用关键字_stdcall即可
```
return_type     _stdcall    function_name(arg1, arg2, ...)
```
+ 好处在于, 被调用者内部存在着栈清理代码, 与每次调用函数时都要用`add     esp, xxx` 命令的cdecl方式相比, 代码尺寸要小.
```
push    ebp
mov     ebp, esp
...
mov     esp, ebp
pop     ebp
retn    xxx     ; 用retn N指令完成栈的清理
                ; cdecl方式中该处为retn指令
```

##### fastcall
* fastcall方式与stdcall方式基本类似, 但是该方式同常使用寄存器(而非栈内存)去传递部分参数(前两个)
* 若函数有4个参数, 则前2个参数分别用ecx, edx传递

### PE文件格式

##### *PE(Portable Executable)* 文件
* PE文件是Windows操作系统下使用的可执行文件格式
* PE文件指32位可执行文件, 也称PE32
* 64位的可执行文件称为PE+或PE32+

##### PE文件种类
* 可执行系列: exe, scr
* 库系列: dll, ocx, cpl, drv
* 驱动程序系列: sys, vxd
* 对象文件系列: obj 
* 根据PE规范, obj也视为PE文件, 但是obj文件本身不能以任何形式执行

##### 基本结构
* 从DOS头(DOS header)到节区头(Section header)是PE头部分
* 其下的节区合称PE体
* 文件中使用偏移(offset), 内存中使用VA(Virtual Address)来表示位置
* 各节区头定义了各节区在文件或内存中的大小, 位置, 属性等
* PE头与各节区尾部存在一个区域, 称为NULL填充(NULL padding)

##### VA & RVA
* VA指的是进程虚拟内存的绝对地址, RVA(Relative Virtual Address)指从某个基准位置(ImageBase)开始的相对地址
* VA和RVA满足: `RVA + ImageBase = VA` 
* PE头内部信息大多以RVA形式存在

##### PE头
* DOS头: 考虑PE文件对DOS文件的兼容性, 在PE头最前面添加了IMAGE_DOS_HEADER结构体, 用来扩展已有的DOS EXE头
```
typedef struct _IMAGE_DOS_HEADER {      // DOS .EXE header
    WORD   e_magic;                     // Magic number
    WORD   e_cblp;                      // Bytes on last page of file
    WORD   e_cp;                        // Pages in file
    WORD   e_crlc;                      // Relocations
    WORD   e_cparhdr;                   // Size of header in paragraphs
    WORD   e_minalloc;                  // Minimum extra paragraphs needed
    WORD   e_maxalloc;                  // Maximum extra paragraphs needed
    WORD   e_ss;                        // Initial (relative) SS value
    WORD   e_sp;                        // Initial SP value
    WORD   e_csum;                      // Checksum
    WORD   e_ip;                        // Initial IP value
    WORD   e_cs;                        // Initial (relative) CS value
    WORD   e_lfarlc;                    // File address of relocation table
    WORD   e_ovno;                      // Overlay number
    WORD   e_res[4];                    // Reserved words
    WORD   e_oemid;                     // OEM identifier (for e_oeminfo)
    WORD   e_oeminfo;                   // OEM information; e_oemid specific
    WORD   e_res2[10];                  // Reserved words
    LONG   e_lfanew;                    // File address of new exe header
} IMAGE_DOS_HEADER, *PIMAGE_DOS_HEADER
```
* IMAGE_DOS_HEADER结构体为0x40字节, 其中有两个重要成员:
    - e_magic: DOS签名(signature, 0x5a4d = 'MZ')
    - e_lfanew: 指示NT头的偏移
* DOS存根(stub): 在DOS头下方, 是个可选项, 且大小不固定, 由代码和数据混合而成, 在32位的Windows OS中不会运行该命令, 但在16位的DOS环境中可以执行
* NT头
```
typedef struct _IMAGE_NT_HEADERS {
    DWORD                     Signature;        // PE Signature
    IMAGE_FILE_HEADER         FileHeader;
    IMAGE_OPTIONAL_HEADER32   OptionalHeader;
} IMAGE_NT_HEADERS32, *PIMAGE_NT_HEADERS32;
```
* IMAGE_NT_HEADERS结构体为0xf8字节, 成员有:
    - Signature 其值为0x00004550（"PE"00）
    - FileHeader 文件头:
    ```
    typedef struct _IMAGE_FILE_HEADER {
        WORD    Machine;
        WORD    NumberOfSections;
        DWORD   TimeDateStamp;
        DWORD   PointerToSymbolTable;
        DWORD   NumberOfSymbols;
        WORD    SizeOfOptionalHeader;
        WORD    Characteristics;
    } IMAGE_FILE_HEADER, *PIMAGE_FILE_HEADER;
    ```
    - IMAGE_FILE_HEADER结构体中有如下4种重要成员, 如果它们设置不正确, 将导致文件无法正常运行:
        + Machine: 每个CPU都拥有唯一的Machine码, 兼容32位Intel x86芯片的Machine码为0x014C, 64位为0x0200
        + NumberOfSections: 用来指出文件中存在的节区数量, 该值严格大于0, 若与实际节区不等, 将发生运行错误
        + SizeOfOptionalHeader: 用来指出IMAGE_NT_HEADERS最后一个成员IMAGE_OPTIONAL_HEADER32结构体的大小(PE32+格式的文件中使用的是IMAGE_OPTIONAL_HEADER64结构体)
        + Characteristics: 标识文件属性, 文件是否是可运行的形态, 是否为DLL等文件信息, 以bit OR形式组合起来(常用值: 0x0002 - exe; 0x2000 - dll)
    - TimeDateStamp成员用来记录编译器创建此文件的时间, 但有的开发工具未提供设置该值的工具
    - Optionalheader 可选头: 是PE结构体中最大的
    ```
    typedef struct _IMAGE_DATA_DIRECTORY{
        DWORD   VirtualAddress;
        DWORD   Size;
    } IMAGE_DATA_DIRECTORY, *PIMAGE_DATA_DIRECTORY;

    typedef struct _IMAGE_OPTIONAL_HEADER {
    //
    // Standard fields.
    //
    +18h WORD    Magic; // 标志字, ROM 映像（0107h）,普通可执行文件（010Bh）
    +1Ah BYTE    MajorLinkerVersion; // 链接程序的主版本号
    +1Bh BYTE    MinorLinkerVersion; // 链接程序的次版本号
    +1Ch DWORD   SizeOfCode; // 所有含代码的节的总大小
    +20h DWORD   SizeOfInitializedData; // 所有含已初始化数据的节的总大小
    +24h DWORD   SizeOfUninitializedData; // 所有含未初始化数据的节的大小
    +28h DWORD   AddressOfEntryPoint; // 程序执行入口RVA
    +2Ch DWORD   BaseOfCode; // 代码的区块的起始RVA
    +30h DWORD   BaseOfData; // 数据的区块的起始RVA
    //
    // NT additional fields. 以下是属于NT结构增加的领域。
    //
    +34h DWORD   ImageBase; // 程序的首选装载地址
    +38h DWORD   SectionAlignment; // 内存中的区块的对齐大小
    +3Ch DWORD   FileAlignment; // 文件中的区块的对齐大小
    +40h WORD    MajorOperatingSystemVersion; // 要求操作系统最低版本号的主版本号
    +42h WORD    MinorOperatingSystemVersion; // 要求操作系统最低版本号的副版本号
    +44h WORD    MajorImageVersion; // 可运行于操作系统的主版本号
    +46h WORD    MinorImageVersion; // 可运行于操作系统的次版本号
    +48h WORD    MajorSubsystemVersion; // 要求最低子系统版本的主版本号
    +4Ah WORD    MinorSubsystemVersion; // 要求最低子系统版本的次版本号
    +4Ch DWORD   Win32VersionValue; // 莫须有字段，不被病毒利用的话一般为0
    +50h DWORD   SizeOfImage; // 映像装入内存后的总尺寸
    +54h DWORD   SizeOfHeaders; // 所有头 + 区块表的尺寸大小
    +58h DWORD   CheckSum; // 映像的校检和
    +5Ch WORD    Subsystem; // 可执行文件期望的子系统
    +5Eh WORD    DllCharacteristics; // DllMain()函数何时被调用，默认为 0
    +60h DWORD   SizeOfStackReserve; // 初始化时的栈大小
    +64h DWORD   SizeOfStackCommit; // 初始化时实际提交的栈大小
    +68h DWORD   SizeOfHeapReserve; // 初始化时保留的堆大小
    +6Ch DWORD   SizeOfHeapCommit; // 初始化时实际提交的堆大小
    +70h DWORD   LoaderFlags; // 与调试有关，默认为 0
    +74h DWORD   NumberOfRvaAndSizes; 
    // 下边数据目录的项数，这个字段自Windows NT 发布以来 
    // 一直是16
    +78h IMAGE_DATA_DIRECTORY DataDirectory[IMAGE_NUMBEROF_DIRECTORY_ENTRIES];
    // 数据目录表
    } IMAGE_OPTIONAL_HEADER32, *PIMAGE_OPTIONAL_HEADER32;
    ```
    - 重要成员:
        - Magic: 为IMAGA_OPTIONAL_HEADER32结构体时, 其值为10B; 64位时为20B
        - AddressOfEntryPoint: 持有EP的RVA值, 指出程序最先执行的代码起始地址
        - ImageBase: 进程虚拟内存的范围为0-ffffffff(32位系统). 该值指出文件的优先装入地址
            + exe, dll文件被装载到0-7fffffff
            + sys文件被载入80000000-ffffffff
            + 一般而言, 使用开发工具创建好exe后, 其值为00400000, dll文件为10000000
            + 执行PE文件时:
                * PE装载器创建进程
                * 将文件载入内存
                * 把eip值设置为ImageBase+AddressOfEntryPoint
        - SectionAlignment, FileAlignment: SectionAlignment指定了节区在内存中的最小单位, FileAlignment指定了节区在磁盘文件中的最小单位
        - Subsystem: 用来区分系统驱动文件(\*.sys)与普通的可执行文件(\*.exe, \*.dll), Subsystem可拥有的值如下:
        ```
        值       含   义          备注
         1      Driver文件        系统驱动
         2       GUI文件          窗口应用程序
         3       GUI文件          控制台应用程序
        ```
        - NumberOfRvaAndSizes: 用来指定DataDirectory数组的个数, 虽然结构体定义中明确指出了数组个数为16, 但是PE装载器通过查看NumberOfRvaAndSizes值来识别数组大小, 换言之, 数组大小也可能不是16
        - DataDirectory: 有IMAGE_DATA_DIRECTORY结构体组成的数组, 每项都被定义有值
        ```
        DataDirectory[0] = EXPORT Directory
        DataDirectory[1] = IMPORT Directory
        DataDirectory[2] = RESOURCE Directory
        DataDirectory[3] = EXCEPTION Directory
        DataDirectory[4] = SECURITY Directory
        DataDirectory[5] = BASERELOC Directory
        DataDirectory[6] = DEBUG Directory
        DataDirectory[7] = COPYRIGHT Directory
        DataDirectory[8] = GLOBALPTR Directory
        DataDirectory[9] = TLS Directory
        DataDirectory[A] = LOAD_CONFIG Directory
        DataDirectory[B] = BOUND_IMPORT Directory
        DataDirectory[C] = IAT Directory
        DataDirectory[D] = DELAY_IMPORT Directory
        DataDirectory[E] = COM_DESCRIPTOR Directory
        DataDirectory[F] = Reserved Directory
        ```
* 节区头: 定义了各节区属性, 是由IMAGE_SECTION_HEADER结构体组成的数组, 每个结构体对应一个节区
```
类别          访问权限
code          执行, 读取权限
data          非执行, 读写权限
resource      非执行, 读取权限
```
```
#define     IMAGE_SIZEOF_SHORT_NAME     8
typedef struct _IMAGE_SECTION_HEADER {
    BYTE    Name[IMAGE_SIZEOF_SHORT_NAME];
    union   {
        DWORD   PhysicalAddress;
        DWORD   VirtualSize;
    } Misc;
    DWORD   VirtualAddress;
    DWORD   SizeofRawData;
    DWORD   PointerToRawData;
    DWORD   PointToRelocations;
    DWORD   PointerToLinenumbers;
    WORD    NumberOfRelocations;
    WORD    NumberOfLinenumbers;
    DWORD   Characteristics;
} IMAGE_SECTION_HEADER, *PIMAGE_SECTION_HEADER
```
* 重要成员:
    - VirtualSize: 内存中节区所占大小
    - VirtualAddress: 内存中节区起始地址(RVA)
    - SizeofRawData: 磁盘文件中节区所占大小
    - PointerToRawData: 磁盘文件中节区起始位置
    - Characteristics: 节区属性(bit OR)
    ```
    #define IMAGE_SCN_CNT_CODE              0x00000020 // Section 
                                                          contains code
    #define IMAGE_SCN_CNT_INITIALIED_DATA   0x00000040 // Section contains
                                                          initialized data
    #define IMAGE_SCN_CNT_UNINITIALIED_DATA 0x00000080 // Section contains
                                                          uninitialized data
    #define IMAGE_SCN_MEM_EXECUTE           0x20000000 // Section is 
                                                          executable
    #define IMAGE_SCN_MEM_READ              0x40000000 // Section is
                                                          readable
    #define IMAGE_SCN_MEM_WRITE             0x80000000 // Section is
                                                          writeable
    ```
    - Name字段: 不以NULL结束, 没有必须使用ASCII值的限制, PE规范未明确规定节区的Name, 所以可以向其中放入任何值
* RVA to RAW
    - PE文件加载到内存时, 每个节区都要能准确完成内存地址与文件偏移间的映射, 这种映射一般称为RVA to RAW
    - (1) 查找RVA所在节区
    - (2)使用公司计算文件偏移(RAW): `RAW = RVA - VirtualAddress + PointerToRawData` 

##### 映像(Image)
* PE文件加载到内存时, 文件不会原封不动地加载
* 而要根据节区头定义的节区起始地址, 节区大小等加载
* 因此, 磁盘文件中的PE与内存中的PE具有不同的形态
* 将加载到内存中的形态称为"映像"以示区别

##### IAT
* DLL
    - 16位DOS的时代并不存在DLL(Dynamic Linked Library)的概念, 只有"库(Library)"
    - C语言在使用函数时编译器会先从C库中读取相应函数的二进制代码, 然后插入应用程序
    - Windows OS支持多任务, 用包含库的方式会非常没有效率
    - 于是有了DLL这一概念:
        + 不把库包含到程序中, 单独组成DLL文件, 需要时调用即可
        + 内存映射技术使加载后的DLL代码, 资源在多个进程中实现共享
        + 更新库时只要替换相关DLL文件即可
    - 加载DLL的方式有两种
        + 显示链接(Explicit Linking): 程序使用DLL时加载, 使用完后释放
        + 隐式链接(Implicit Linking): 程序开始时一同加载DLL, 终止时再释放
    - IAT提供的机制即与隐式链接有关
* IMAGE_IMPORT_DESCRIPTOR
```
typedef struct _IMAGE_IMPORT_DESCRIPTOR {
    union {
        DWORD   Characteristics;    // 0 for terminating null import descriptor
        DWORD   OriginalFirstThunk; // INT(Import Name Table) address (RVA)
    };
    DWORD       TimeDateStamp;
    DWORD       ForwarderChain;     // -1 if no forwarders
    DWORD       Name;               // library name string address(RVA)
    DWORD       FirstThunk;         // IAT address (RVA)
} IMAGE_IMPORT_DESCRIPTOR;

typedef struct _IMAGE_IMPORT_BY_NAME {
    WORD        Hint;               // ordinal
    BYTE        Name[1];            // function name string 
                                    // In fact it is a variable string ending 
                                    // with 0
} IMAGE_IMPORT_BY_NAME, *PIMAGE_IMPORT_BY_NAME;
```
* IMAGE_IMPORT_DESCRIPTOR中的重要成员:
    - OriginalFirstThunk: INT的地址(RVA)
    - Name: 库名称字符串的地址(RVA)
    - FirstThunk: IAT的地址(RVA)
    - 执行一个程序需要导入多少库, 就存在多少个IMAGE_IMPORT_DESCRIPTOR结构体, 这些结构体形成了数组, 且数组最后以NULL结构体结束
    - PE头中提到的Table即指数组
    - INT与IAT是长整型数组, 以NULL结束
    - INT中各元素值是IMAGE_IMPORT_BY_NAME结构体指针
    - INT与IAT值应相同
* IAT输入顺序:
    - 读取IID(IMAGE_IMPORT_DESCRIPTOR)的Name成员, 获取库名称字符串
    - 装载相应库(LoadLibrary("\*.dll"))
    - 读取IID的OriginalFirstThunk成员, 获取INT地址
    - 逐一读取INT中数组的值, 获取相应的IMAGE_IMPORT_BY_NAME地址(RVA)
    - 使用IMAGE_IMPORT_BY_NAME的Hint(ordinal)或Name项, 获取相应函数的起始地址(GetProcAddress("\*"))
    - 读取IID的FirstThunk(IAT)成员, 获得IAT地址
    - 将上面获得的函数地址输入相应IAT数组值
    - 重复以上步骤, 直到INT结束(遇到NULL时)
* INT与IAT:
    - OriginalFirstThunk指向的数组(INT)在PE加载到内存中时被保留了下来且永远不会被修改
    - 但是Windows加载PE到内存后, 会重写FirstThunk所指向的数组元素(IAT)中的值
    - 使得FirstThunk指向的数组元素不再表示带有函数描述的IMAGE_IMPORT_BY_NAME结构体
    - 而是直接指向了函数地址
    - [参考资料](https://www.cnblogs.com/night-ride-depart/p/5776107.html)

##### EAT
+ EAT使不同的应用程序可以调用库文件中提供的函数
    * 只有通过EAT才能准确求得从库函数中导出函数的起始地址
    * 与IAT一样, PE文件内的IMAGE_EXPORT_DIRECTORY结构体保存着导出信息
    * 且PE文件中仅有一个用来说明库EAT的IMAGE_EXPORT_DIRECTORY
    * 一般PE文件此项值应为0, 代表不存在这个表项, 只有库文件, 才会含有这个表项。
+ IMAGE_EXPORT_DIRECTORY
```
typedef struct _IMAGE_EXPORT_DIRECTORY {
    DWORD   Characteristics;        // 未使用, 总为0 

    DWORD   TimeDateStamp;          // 文件创建时间戳
    WORD    MajorVersion;           // 未使用, 总为0 

    WORD    MinorVersion;           // 未使用, 总为0
    DWORD   Name;                   // 指向一个代表此DLL名字的ASCII字符串的RVA
    DWORD   Base;                   // 函数的起始序号
    DWORD   NumberOfFunctions;      // 导出函数的总数
    DWORD   NumberOfNames;          // 以名称方式导出的函数的总数
    DWORD   AddressOfFunctions;     // 指向导出函数地址数组的RVA
                                    // 有NumberOfFunctions个元素
    DWORD   AddressOfNames;         // 指向导出函数名字数组的RVA
                                    // 有NumberOfNames个元素
    DWORD   AddressOfNameOrdinals;  // 指向导出函数序号数组的RVA
                                    // 有NumberOfNames个元素
} IMAGE_EXPORT_DIRECTORY, *PIMAGE_EXPORT_DIRECTORY;
```
+ 从库中获得函数地址的API为GetProcAddress()函数, 该函数引用EAT来获取指定API的地址: 
    * 利用AddressOfNames成员转到"函数名称数组"
    * "函数名称数组"中存储着字符串地址, 通过字符串比较(strcmp), 查找指定的函数名称(此时数组的索引为name_index)
    * 利用AddressOfNameOrdinals成员, 转到orinal数组
    * 在ordinal数组中通过name_index查找相应的ordinal值
    * 利用AddressOfFuntions成员转到"函数地址数组"(EAT)
    * 在"函数地址数组"中将刚才的ordinal用作索引, 获得指定函数的起始地址

### 运行时压缩

##### 数据压缩
+ 无损压缩: 用来缩减文件(数据)的大小, 压缩后的文件更易保管, 移动
    * 最具代表性的无损压缩算法有Run-Length, Lempel-Ziv, Huffman等
    * 此外还有许多其他压缩算法都是在以上三种压缩算法的基础上改造而成的
+ 有损压缩: 允许压缩文件(数据)时损失一定信息, 以此换取高压缩率
    * 
 