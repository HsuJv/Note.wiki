<!-- MarkdownTOC -->

- [abex' crackme#1](#abex-crackme1)
- [abex' cm#2](#abex-cm2)

<!-- /MarkdownTOC -->

### abex' crackme#1

1. 弹出一个MessageBox("Make me think your HD is a CD-ROM")
1. 点击确定, 弹出另一个MessageBox("Nah... This is not a CD-ROM Drive!")
1. 使用OllyDbg载入程序
1. 分析汇编代码得知程序企图比较当前驱动器是否是CD-ROM类型
1. 将比较代码JE转换成无条件跳转JMP即可

### abex' cm#2

