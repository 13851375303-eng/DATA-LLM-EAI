---
tags:
  - Python
  - 初识Python
created: 2026-11-29
chapter: 2.3
---

# 运行Python程序的几种方式总结

运行 Python 程序，有常见的以下三种方式：

- 第一种方式：命令行（终端）模式
- 第二种方式：脚本模式
- 第三种方式：集成开发环境（IDE）模式

> 备注：第三种方式，其实是第二种方式的图形化操作，本质上算是一种模式。

## **命令行模式**

1. 同时按下 Win 键和 R ，随后输入 `cmd` ，打开终端（命令行）。
2. 在终端（命令行）中输入 `python` ，进入 Python 交互模式。
3. 输入 `print(100)` ，按下回车，控制台会打印： `100` 。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760673838371-46429e51-9272-4248-be18-6ae99e14271c.png)

## **脚本模式**

1. 在桌面上新建一个 `code` 文件夹，随后新建一个文本档，将其重命名为 `test.py`

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760673889230-c02eb559-04a1-4131-a3bd-cbddb21ae12e.png)![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760673904937-a78ad76b-e624-43a7-a089-11678fdd32cb.png)

2. 使用记事本打开 `test.py` ，在其中写好代码并保存。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760673951056-a4fee5a7-ae4a-4e44-98a4-5f56130baf07.png)

3. 找到 `test.py` 所在的文件夹

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760674012698-8f1970c9-be45-423d-9322-dc4ce773a844.png)

4. 在资源管理器上方输入 `cmd` 并回车，就会打开命令提示符并进入当前路径。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1743992947226-ccaf1cb2-65c0-4b72-8732-14e315b21845.png)

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760674047849-6057e947-edd4-41d9-8eac-5888f8036d45.png)

5. 在命令提示符中输入 `python test.py` 执行程序，就会看到打印的内容。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760674060718-92780452-da6f-4f35-a1f7-59070bbc958c.png)

## **IDE模式**

1. 鼠标右键工程文件夹，选择新建 python 文件。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742610007397-53f7c6cf-a757-45c4-b78c-1200c36db0f3.png)

2. 输入文件名，确认后按下回车

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760674327271-426b784d-8264-4325-a7d7-8a4e130bb694.png)

3. 输入 `print(100)` ，随后在文件空白处点击鼠标右键，选择： `运行test` 。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760674349158-06fa6a55-3214-4542-bc9d-03fafbf53696.png)
