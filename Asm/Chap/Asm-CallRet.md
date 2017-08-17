### Call和Ret指令

+ ret和retf
    * ret指令利用栈中的数据修改ip，实现近转移
    * 实现:
        ```
        (ip) = ((ss) * 16 + sp)
        (sp) = (sp) + 2
        ```
+ call
+ call和ret配合使用