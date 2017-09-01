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
    - [运行时压缩器](#%E8%BF%90%E8%A1%8C%E6%97%B6%E5%8E%8B%E7%BC%A9%E5%99%A8)
    - [跟踪UPX文件](#%E8%B7%9F%E8%B8%AAupx%E6%96%87%E4%BB%B6)
- [基址重定位表](#%E5%9F%BA%E5%9D%80%E9%87%8D%E5%AE%9A%E4%BD%8D%E8%A1%A8)
    - [PE重定位](#pe%E9%87%8D%E5%AE%9A%E4%BD%8D)
- [从可执行文件中删除.reloc节区](#%E4%BB%8E%E5%8F%AF%E6%89%A7%E8%A1%8C%E6%96%87%E4%BB%B6%E4%B8%AD%E5%88%A0%E9%99%A4reloc%E8%8A%82%E5%8C%BA)
    - [.reloc节区](#reloc%E8%8A%82%E5%8C%BA)
    - [删除.reloc节区的操作](#%E5%88%A0%E9%99%A4reloc%E8%8A%82%E5%8C%BA%E7%9A%84%E6%93%8D%E4%BD%9C)
- [UPack PE文件头详细分析](#upack-pe%E6%96%87%E4%BB%B6%E5%A4%B4%E8%AF%A6%E7%BB%86%E5%88%86%E6%9E%90)
    - [UPack](#upack)
    - [分析UPack的PE文件头](#%E5%88%86%E6%9E%90upack%E7%9A%84pe%E6%96%87%E4%BB%B6%E5%A4%B4)
- [内嵌补丁](#%E5%86%85%E5%B5%8C%E8%A1%A5%E4%B8%81)
- [Windows消息钩取](#windows%E6%B6%88%E6%81%AF%E9%92%A9%E5%8F%96)
    - [钩子](#%E9%92%A9%E5%AD%90)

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
     Ctrl+F7       反复执行Step Into(画面显示)
     Ctrl+F8       反复执行Step Over(画面显示)
     Ctrl+F11      反复执行Step Into(画面不显示)
     Ctrl+F12      反复执行Step Over(画面不显示)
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
    * 压缩多媒体文件(jpg, mp3, mp4)时, 大部分都是有这种有损压缩方式
    * 有损压缩的数据解压后不能完全恢复原始数据
    * 以mp3为例, 其核心算法通过删除超越人类听觉范围(20~20000Hz)的波长区段来缩减数据大小

##### 运行时压缩器
+ 针对可执行文件(PE文件)而言的
    * 运行时压缩文件也是PE文件
    * 内部含有原PE文件与解码程序
    * 在EP代码中执行解码程序
    * 普通压缩与运行时压缩的比较:
    ```
    项目           普通压缩                      运行时压缩
    对象文件       所有文件                      PE文件(exe, dll, sys)
    压缩结果       压缩文件(zip, rar)            PE文件(exe, dll, sys)
    解压缩方式     使用专门解压缩程序            内部含有解码程序
    文件是否可执行 本身不可执行                  本身可执行
    优点           可以对所有文件以高压缩率压缩  无需专门解压缩程序便可直接运行
    缺点           需要专门解压缩软件            每次运行调用解码程序, 耗时过长
    ```
    * 把普通PE文件创建成运行时压缩文件的程序称为"压缩器(Packer)"
    * 经反逆项(Anti-Reversing)技术特别处理的压缩器称为保护器(Protector)
+ 压缩器
    * PE压缩器是指可执行文件的压缩器, 它是PE文件的专用压缩器
    * 使用目的: 
        - 缩减PE文件的大小
        - 隐藏PE文件内部代码与资源
    * 使用现状: 现状的实用程序, "打补丁"文件, 普通程序等都广泛应用运行时压缩
    * 压缩器种类: 大致分为两类--一类单纯用于压缩普通PE文件的压缩器(UPX, ASPack等); 一类对源文件进行较大变形, 严重破坏PE头, 意图稍显不纯(用于恶意程序)的压缩器(UPack, PESpin, NSAnti等)
+ 保护器
    * PE保护器是一类保护PE文件免受代码逆向分析的应用程序, 它们应用了多种防止代码逆向分析的技术(反调试, 反模拟, 代码混乱, 多态代码, 垃圾代码, 调试器监视等), 这类保护器使压缩后的PE文件尺寸反而比源文件要大一些
    * 使用目的:
        - 防止破解
        - 保护代码与资源
    * 使用现状: 大量应用于对破解很敏感的安全程序; 另一方面, 恶性代码(Trojan, Worm)中也大量使用保护器来防止(或降低)杀毒软件的检测
    * 保护器种类: 有公用程序(UltraProtect, Morphine等), 商业程序(ASProtect, Themida, SVKP等), 还有专门供恶意代码使用的保护器等

##### 跟踪UPX文件
+ 对于普通的运行时压缩文件, 源文件代码, 数据, 资源解压缩之后, 先设置好IAT再跳转到OEP(源文件的EP: Original Entry Point)
+ 快速查找UPX OEP方法:
    * 在POPAD指令后的JMP指令处设置断点
        - UPX压缩器的特征之一是, 其EP代码被包含在PUSHAD/POPAD指令之间
        - 跳转到OEP的JMP指令紧接着出现在POPAD指令之后
    * 在栈中设置硬件断点 
        + 该方法也利用UPX的PUSHAD/POPAD指令的特点
        + EAX到EDI寄存器依次入栈后, 从Dump窗口追踪当前栈顶地址, 右键设置硬件断点
        + 硬件断点是CPU支持的断点, 最多可以设置4个. 与普通断点不同的是, 设置断点的指令执行完成后才暂停调试. 程序在执行POPAD的瞬间访问设有硬件断点的地址, 然后暂停调试, 其下方即是跳转到OEP的JMP指令


### 基址重定位表

##### PE重定位
+ PE重定位是指PE文件无法加载到ImageBase所指的位置, 而是被加载到其他地址时发生的一系列处理行为
+ 使用SDK(Software Development Kit)或Visual C++创建PE文件时, exe默认的ImageBase为00400000, dll默认的ImageBase为10000000; 使用DDK(Driver Development Kit)创建的sys文件默认的ImageBase为10000
+ 创建好进程后, exe文件会首先加载到内存, 所以在exe中无须考虑重定位问题
+ Visata之后的版本引入了ASLR安全机制, 每次运行PE文件都会被加载到随机位置
+ 系统dll都有自身固有的ImageBase, 所以系统的dll实际不会发生重定位问题
+ PE重定位时执行的操作
    * 生成(构建)exe文件时, 由于无法预测程序实际被加载到哪个地址, 所以记录硬编码地址时以ImageBase为基准
    * 在运行瞬间, 经过PE重定位后, 这些地址全部以加载地址为基准变换
+ PE重定位操作原理
    * 在应用程序中查找硬编码的地址位置
    * 读取值后, 减去ImageBase(VA->RVA)
    * 加上实际加载地址(RVA->VA)
    * 其关键是查找硬编码地址的位置
    * 查找过程中会用到PE内部的Relocation Table(重定位表), 它记录硬编码地址偏移, 在PE文件构建过程中被提供
+ 基址重定位表
    * 基址重定位表的地址位于PE头的DataDirectory数组的第六个元素
    ```
    //
    // Based relocation format.
    //

    typedef struct _IMAGE_BASE_RELOCATION {
        DWORD   VirtualAddress;
        DWORD   SizeOfBlock;
    //  WORD    TypeOffset[];
    } IMAGE_BASE_RELOCATION; 
    typedef IMAGE_BASE_RELOCATION UNALIGNED * PIMAGE_BASE_RELOCATION;

    //
    // Based relocation types.
    //

    #define IMAGE_REL_BASED_ABSOLUTE        0
    #define IMAGE_REL_BASED_HIGH            1
    #define IMAGE_REL_BASED_LOW             2
    #define IMAGE_REL_BASED_HIGHLOW         3   // 常见于PE文件
    #define IMAGE_REL_BASED_HIGHDJ          4
    #define IMAGE_REL_BASED_MIPS_JMPADDR    5
    #define IMAGE_REL_BASED_MIPS_JMPADDR16  9
    #define IMAGE_REL_BASED_IA64_IMM64      9
    #define IMAGE_REL_BASED_DIR64           10  // 常见于PE+文件
    ```
    * IMAGE_BASE_RELOCATION结构体的第一个成员为VirtualAddress, 它是一个基准地址, 实际是RVA值
    * 第二个成员为SizeOfBlock, 指重定位块的大小
    * 最后一项以注释形式存在的TypeOffset表示该结构体之下会出现WORD型的数组, 并且该数组元素的值就是硬编码在程序中的地址偏移
    * TypeOffset的值为16位, 由4位的Type与12位的Offset合成, 高4位用作Type, 低12位和VirtualAddress合成真正的RVA
    * 恶意代码中正常修改文件代码后, 有时要修改指向相应区域的重定位表, 常常把Type的值改为0
    * TypeOffset项中指向位移的12位最大拥有的地址值为1000, 为了表示更大的地址, 要添加1个与其对应的块, 由于这些块以数字形式罗列, 故称为重定位表
    * 若TypeOffset的值为0, 则表明一个IMAGE_BASE_RELOCATION结构体结束
    * 重定位表以NULL结构体结束(即IMAGE_BASE_RELOCATION结构体成员的值全为NULL)


### 从可执行文件中删除.reloc节区

##### .reloc节区
+ 一般的exe文件中, "基址重定位表"项对运行没什么影响(exe中无须考虑重定位问题)
+ VC++中生成的PE文件的重定位节区名为.reloc, 删除该节区后文件照常运行, 且大小将缩减.
+ .reloc节区一般位于所有节区的最后

##### 删除.reloc节区的操作
+ 整理.reloc节区头
+ 删除.reloc节区
+ 修改IMAGE_FILE_HEADER
+ 修改IMAGE_OPTIONAL_HEADER


### UPack PE文件头详细分析

##### UPack
+ UPack(Ultimate PE压缩器)是一款PE文件的运行时压缩器, 其特点是用一种非常独特的方式对PE头进行变形
+ UPack对PE头的读条处理使大多数PE实用程序(调试器, PE View等)无法正常运行; 使用Stud_PE工具进行分析

##### 分析UPack的PE文件头
+ 重叠文件头
    * 重叠文件头也是其他压缩器常用的技法, 借助该方法可以把MZ(IMAGE_DOS_HEADERH)文件头与PE文件头(IMAGE_NT_HEADERS)巧妙的重叠
    * 根据PE文件规范, IMAGE_NT_HEADERS的起始位置是可变的, 由e_lfanew的值决定, 一般在一个正常的程序中, e_lfanew拥有如下值: `e_lfanew = MZ文件头大小(40) + DOS存根大小(可变: VC++下为A0) = E0`
    * UPack中, e_lfanew的值为10, 这样就把MZ文件头和PE文件头重叠在一起
+ IMAGE_FILE_HEADER.SizeOfOptionalHeader
    * 修改IMAGE_FILE_HEADER.SizeOfOptionalHeader的值, 可以向文件头插入解码代码
    * SizeOfOptionalHeader表示PE文件头中紧接在IMAGE_FILE_HEADER下的IMAGE_OPTIONAL_HEADER结构体的长度(0xe0), UPack将该值更改为148
    * 设计SizeOfOptionalHeader的原因是IMAGE_OPTIONAL_HEADER的种类很多, 所以需要另外输入结构体的大小(比如, 64位的PE+文件中该值为0xf0), 通过该值, 能确定节区头的起始偏移
    * 修改SizeOfOptionalHeader的值之后, 就在IMAGE_OPTIONAL_HEADER与IMAGE_SECTION_HEADER之间添加了额外空间, UPack就向这个区域添加解码代码
    * 这段代码并不是PE文件头中的信息, 而是UPack中使用的代码, 若PE相关实用工具将其识别为PE文件头信息, 就会引发错误, 导致程序无法运行
+ IMAGE_OPTIONAL_HEADER.NumberOfRvaAndSizes
    * NumberOfRvaAndSizes值用来指出紧接在后面的IMAGE_DATA_DIRECTORY结构体数组的元素个数
    * 正常文件中IMAGE_DATA_DIRECTORY该值被确定为0x10, 但在UPack中将其修改为0x0a, 这样IMAGE_DATA_DIRECTORY结构体数组的后6个元素被忽略
    * 修改后, UPakc就在这块被忽视的区域中覆写自己的代码
+ IMAGE_SECTION_HEADER
    * IMAGE_SECTION_HEADER结构体中, UPack会把自身数据记录到程序运行不需要的项目
    * 如节区头中的: PointToRelocations, PointerToLinenumbers, NumberOfRelocations, NumberOfLinenumbers成员都被覆写
+ 重叠节区
    * UPack的主要特征之一就是随意重叠PE节区与文件头
    * 以notepad.exe为例(详见教材18.5.5):
        - UPack将文件的第一节区和第三节区的RawOffset设置为0x10, 且RawSize设置为0x1f0, 但是节区的内存起始RVA(VirtualOffset)与内存大小(VirtualSize)项彼此不同, 这样就将PE文件头, 第一节区, 第三节区进行重叠
        - 根据节区头中定义的值, PE装载器会将文件偏移0-0x1ff的区域分别映射到3个不同的内存位置(文件头, 第一节区, 第三节区), 也就是说, 用相同的文件映像可以分别创建出不同位置的, 大小不同的内存映像
        - 这里, 文件头(第一/三节区)区域的大小为200, 这是非常小的, 相反, 第二节区尺寸非常大, 原文件(notepad.exe)即压缩于此
        - 内存中第一节区区域的尺寸为14000, 与原文件的SizeOfImage具有相同的值, 也就是说, 压缩在第二个节区中的文件映像会被原样解压缩到第一节区(notepad的内存映像), 另外, 原notepad.exe拥有3个节区, 它们被解压到一个节区
        - 压缩的notepad在内存的第二节区, 解压缩的同时被记录到第一节区, 重要的是, notepad.exe的内存映像会被整体解压, 所以程序能正常运行(地址一致)
+ RVA to RAW (仍以notepad.exe为例, 教材18.5.6)
    * 一般来说, 指向节区开始的文件偏移的PointerToRawData值应该是FileAlignment的整数倍
    * UPack的FileAlignment为200
    * PE装载器发现第一个节区的PointerToRawData(10)不是FileAlignment(200)的整数倍时, 会强制将其识别为整数倍(该情况下为0)
    * 这是UPack文件能正常运行, 但许多PE相关实用程序会发生错误的原因, 这也是上面为什么映射0-0x1ff而不是0x10-0x1ff的原因
+ 导入表(IMAGE_IMPORT_DESCRIPTOR array)
    * 根据PE规范, 导入表是由一系列IMAGE_IMPORT_DESCRIPTOR结构体组成的数组, 最后以一个内容为NULL的结构体结束
    * UPack把最后一个IMAGE_IMPORT_DESCRIPTOR从中截断
    * 前一部分和PE头重叠被映射到内存, 后一部分通过内存自动补全的NULL结尾
    * 详见教材18.5.7
+ 导入地址表
    * 详见教材18.5.8


### 内嵌补丁
+ "内嵌补丁"是"内嵌代码补丁"(Inline Code Patch)的简称
    * 常用于对象程序经过运行时压缩(或加密处理)而难以直接修改的情况
    * 典型的运行时压缩代码结构: [EP] jmp→ [OEP]
    * 在文件中另外设置被称为"洞穴代码"的"补丁代码"后: [EP] jmp→ [Patch] jmp→ [OEP]
    * EP代码解密后通过修改jmp指令, 运行洞穴代码
+ 补丁代码设置位置:
    * 设置到文件的空白区域
    * 扩展最后节区后设置
    * 添加新的节区后设置
    * 补丁代码较少时, 使用第一种方法, 其他情况使用方法2或3

### Windows消息钩取

##### 钩子
+ 