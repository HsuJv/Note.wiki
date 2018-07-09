### 第二章

##### 进入C++
+ 注释
    + C风格: `/* */`
    + C++风格: `//`
    + 尽可能使用C++风格, 避免结束符与起始符的匹配问题
+ cout输出
    + `cout << "Hello world";`
    + c++中, 输出是一个流, 即从程序流出的一系列字符, cout对象表示这种流
    + 插入操作符 `<<` 表示将右侧的信息插入到流中
+ 源代码风格
    + 每行一条语句
    + 每个函数都有一个开始花括号和一个结束花括号, 各占一行
    + 函数中的语句相对于花括号进行缩进
    + 与函数名称相关的圆括号周围没有空白


##### 函数
+ using
    + 将 `using namespace std;` 放在函数定义之前, 让文件中的所有函数都能使用名称空间std
    + 将 `using namespace std;` 放在特定的函数定义中, 让该函数能使用名称空间std
    + 使用 `using std::cout;` , 让该函数能使用指定的元素, 如cout
    + 完全不用编译指令using, 使用前缀显示指明名称空间, 如 `std::cout << "Hello, world";`
+ 命名约定: 一般而言, 有以下几种选择
    + Myfunction()
    + myfunciton()
    + myFunction()
    + my_function()
    + my_funct()


### 第三章: 处理数据

###### 简单变量
+ 变量名
    + 同C
    + 以两个下划线, 下划线和大写字母打头, 一个下划线开头的名称被保留
    + 长度无限制
+ short, int, long, long long
    + short >= 16 bits
    + int >= short
    + long >= 32 bits && long >= int
    + long long >= 64 bits && long long >= long
+ 位域
    + `struct demo{unsigned a:1; unsigned b:0; char c; unsigned d:4};`
    + 位域a占1位(+0至+0)
    + 空位域b强制使下一个成员对齐到下一字节, 所以b占7位(+1至+7)
    + 字符c占8位(+8至+15)
    + 位域d占4位(+16至+19)
    + 位域中数值的负数实现未定义.
+ 初始化
    + `int a = 5;`
    + `int a(5);`
    + 如果变量未初始化, 则根据其类型分为:
        + 全局变量: 存储在bss段, 将在程序使用时被初始化为0
        + 静态变量: bss, 0
        + 局部变量: 函数栈帧, 值不确定
+ 整形常量
    + 如果没有显示声明, 默认为int类型存储, 除非值太大
    + 后缀U表示unsigned int, 后缀L表示long, 后缀UL表示unsigned long
+ cout.put()
   ``` demo:
    #include <iostream>
    using namespace std;

    int main(){
        int i;
        char ch = 'M';

        i = ch;
        cout << "char :" << ch << "\tint: "  << i << endl;
        cout << "cout.put :";
        cout.put(ch);
        cout.put('\t');
        cout.put(i);
        cout.put('\n');
        return 0;
    }
    ```
    + 输出:
    ```
    char :M	int: 77
    cout.put :M	M
    ```
+ 通用字符名:
    + \\u + 8个十六进制位, 或者\\U + 16个十六进制位, 表示Unicode编码
+ 宽字符wchar_t
    + 使用wcout, wcin进行输出输入
    + 使用前缀L, 如 `L"123"` 或 `L'1'`
+ bool类型
    + 非零值被解释为true, 零解释为false
    + 任意数值或指针都可以被隐式转换为bool
    + true可以被隐式转换为(int)1, false为(int)0

##### const限定符
+ 尽量使用const定义常量而不是#define定义符号常量
+ const常量一般用全大写字母命名
+ const常量应在声明时被初始化, 否则无法编译

##### 浮点数
+ float, double, long double
    + float >= 32 bits
    + double >= 48 bits && double >= float
    + long double >= 64 bits && long double >= float


### 第四章: 复合类型

##### string类简介
+ c++库扩展了string类, 因此可以使用string类而不是字符数组来存储字符串
+ string类在很多方面与字符数组相同:
    + 可以使用C风格字符串来初始化string对象
    + 可以使用cin, cout
    + 可以使用数组表示法来访问string
+ 赋值, 拼接和附加
    + 可以将string对象赋值给另一个string对象(深拷贝)
    + 可以直接使用 `+, +=`, 符号进行string的拼接
    + 相比较而言, 使用strcpy以及strcat等函数容易造成越界访问

##### 结构简介
+ C++允许在声明结构变量时省略关键字struct (作用域内必须不包含与该结构体名同名的结构体变量)
+ C++不提倡使用外部变量, 但提倡使用外部结构声明
+ 初始化: `struct demo a = { value1, value2, ...};`

###### 指针和自由存储空间
+ 使用new
    + malloc仍然可以使用
    + `new typeName` 将返回合适类型的地址值
    + `new typeName [num]` 申请数组
    + 内存被耗尽时返回0
+ 使用delete
    + free仍然可以使用
    + 一个new对应一个delete
    + 重复释放已经释放的内存块是未定义的
    + delete\[\]指明释放数组
+ 使用new和delete时:
    + 不要使用delete来释放不是new分配的内存
    + 不要使用delete释放同一内存块两次
    + 使用new\[\]为数组分配内存, 使用delete\[\]释放
    + 使用new为实体分配内存, 使用delete释放
    + 对空指针使用delete是安全的


### 注释

##### 面向过程与面向对象
+ 面向对象编程与传统的过程性编程的区别在于, OOP强调在运行阶段进行决策, 而不是编译阶段
