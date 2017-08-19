<!-- MarkdownTOC -->

- [逆向分析"Hello World"](#%E9%80%86%E5%90%91%E5%88%86%E6%9E%90hello-world)

<!-- /MarkdownTOC -->

### 逆向分析"Hello World"

```
#include "windows.h"
#include <tchar.h>

int main(){
    MessageBoxExW(NULL, (LPCWSTR)L"Hello World\n", (LPCWSTR)L"WinMain", MB_OK, 0x04);
    return 0;
}
```

+ 调试器命令

    > 快捷键        含义
    > Ctrl+G        移动到指定位置, 用来查看代码或内存
    > F4            执行到光标位置
    > ;             添加注释
    > :             添加标签
    > F2            设置或取消断点
    > F9            运行(若设置了断点, 则停到断点处)
    > \*            显示当前eip(命令指针)位置
    > \-            显示上一个光标位置
    > Enter         若光标处有call/jmp等指令, 则跟踪并显示相关地址