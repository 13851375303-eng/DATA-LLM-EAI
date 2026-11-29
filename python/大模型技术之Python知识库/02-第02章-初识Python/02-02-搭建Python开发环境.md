---
tags:
  - Python
  - 初识Python
created: 2026-11-29
chapter: 2.2
---

# 搭建Python开发环境

📢本小节涉及很多设置和操作，建议各位参考视频，来完成配置。

## 安装 Python 解释器

<details>
<summary>1️⃣进入官网，点击 Downloads，选择对应的操作系统。</summary>

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760833595586-a7a7e511-a513-4079-96eb-ee32890310e9.png)

</details>

<details>
<summary>2️⃣选择版本，点击链接下载，我们这里的版本是 3.13.4。</summary>

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760833639051-d17a9093-29c8-4875-aaf6-ea6f29ed78e0.png)

</details>

<details>
<summary>3️⃣双击下载好的文件，开始安装（强烈建议以管理员身份运行）。</summary>

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742541858770-9815b1cd-5129-4b55-808e-91beecd24c6c.png)

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760833710377-d7adccb7-9064-456f-be82-5a2b3ef90de6.png)

</details>

<details>
<summary>4️⃣保持默认，点击 Next。</summary>

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742540099784-55de0374-aee9-4d9a-a15e-bfc14b3d844a.png)

</details>

<details>
<summary>5️⃣修改安装路径，其他保持默认，点击 Install 开始安装。</summary>

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742541721115-082f6187-47db-4526-a362-9b053ce71dbf.png)

</details>

<details>
<summary>6️⃣禁用系统路径长度限制</summary>

建议点击 Disable path length limit，这样可以禁用系统的路径长度限制，以避免因路径过长而导致的错误，随后点击 Close，完成安装。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742277727299-8937b744-f807-444a-bb6b-c4ee9e056f83.png)

</details>

<details>
<summary>7️⃣检查是否安装成功，同时按下 Win 键和 R ，输入 cmd ，点击确定，进入命令提示符。</summary>

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742277743809-5e9eeef2-244e-4761-9685-4b85bd88aea1.png)

</details>

<details>
<summary>8️⃣输入 python --version，若能打印出 Python 版本，则表示安装成功。</summary>

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760833556271-5894aaaf-347e-4919-9a21-3b01f69cea45.png)

</details>

## 一个简单的打印效果

**①**在终端中输入`python`并回车

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760672944490-8c843101-e6e8-4114-b6cb-ed1be3c65cdb.png)

**②**随后输入：`print(100)`，随后回车，终端中呈现`100`

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760673790705-62a5fc7c-ceb4-491b-af3a-0dce34d5bc77.png)

> **📋备注：**作为初学者，各位暂时不用纠结上述代码的含义，先跟着操作就可以，后面会仔细讲解。

## **安装 PyCharm**

> 集成开发环境（简称：IDE；英文名：Integrated Development Environment ）是用于提供程序开发环境的应用程序，一般包括代码编辑器、编译器、调试器和图形用户界面等工具。集成了代码编写功能、分析功能、编译功能、调试功能等多种功能，本课程中 Python 的 IDE 我们使用主流的工具： PyCharm。

> PyCharm 官方地址：[https://www.jetbrains.com/pycharm/download](https://www.jetbrains.com/pycharm/download)

**具体安装步骤如下：**

1️⃣进入官网，点击左下角 Download 下载 PyCharm 安装包（此处下载的是完整版安装包）。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760673132249-c8981f8f-00b3-4cd0-9f50-004e21b81f94.png)

> **📋备注：**Pycharm 已经没有专业版了，现在的叫：完整版（也叫：统一版），完整版中包含：付费功能+ 免费功能，付费功能可以免费试用 30 天，到期不付费的话，软件依然可以打开，并且免费的功能也都能正常使用，所以此处推荐各位下载完整版。如果不想使用完整版，也可以下载社区版，具体下载方式，请参考视频教程。

2️⃣以管理员身份运行安装包文件，点击下一步进行安装

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742542228520-a9798475-aa93-4062-af5e-d0436552a89f.png)

3️⃣修改安装目录，点击下一步。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760833980187-a3a54548-c0c7-44f1-b7f1-ee9f5dde4fa7.png)

4️⃣勾选对应的安装选项，之后点击下一步。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760834150340-9d15e6da-8b3d-4302-8cda-fceb343affb7.png)

5️⃣点击安装。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742277950805-35ef46b5-7f39-4920-8190-272c33cbda72.png)

6️⃣安装完成。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742277967701-231b0b0b-084c-4dfb-a4ba-04b0b2e01534.png)

## 设置 PyCharm

### 一、设置中文UI

初次运行会弹出语言选择框，选择中文语言包即可

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760834246129-371d9d41-5754-450f-85b9-822c05ee84de.png)

提示是否共享数据，若共享就会将部分使用数据发送给 `Jetbrains`公司优化产品，我这里选择不共享。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1760834270696-b1d3e2fc-12b8-486a-b560-e896130ea204.png)

### **二、创建项目**

1️⃣点击新建项目

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742543151230-e8c9b732-bebc-4c65-a4a7-77937c915291.png)

2️⃣设置项目名称，项目路径，解释器类型，Python版本。

> **📢注意**：不同的 pycharm 版本，这里看到的界面可能会略有不同。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742543322562-c43add7a-ec8d-4ca7-b8b8-b6347109803b.png)

3️⃣一个 Python 项目创建成功。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742278061716-b337a9dd-9f5b-489d-895c-05cef6f3f04d.png)

4️⃣若出现如下提示，点击【排除文件夹】即可

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742545188878-51b057f4-8ef4-4914-afa1-cf13b96719a4.png)

### **三、字体设置**

1️⃣参考下图调整编辑器字体

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742546578242-f8ea39b4-53c8-4b34-b63c-4a431ffa130f.png)

2️⃣若出现如下提示，则表示当前字体遵循主题设置，需要点击蓝色文字，跳转到配色方案中进行调整。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742546820219-3b00444f-557b-4eef-a8b7-55cbba268819.png)

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742547062405-40e8b087-85e7-4a5f-b038-6a6d30e864af.png)

### **四、主题设置**

1️⃣打开设置面板。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742545378455-633dfa41-893d-454f-8844-acdb2790962a.png)

2️⃣依次选择：外观 → 主题。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742545456161-36373959-89ac-4f58-9e8b-d11bc5cff6b6.png)

3️⃣滑动到最后，点击获取更多主题，可以从主题商店中安装新主题。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742545537081-ea92559d-f362-4429-a1e6-67e79986368c.png)

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742545567773-a94c7130-0ad8-49da-bfde-2d102935338b.png)

### **五、默认快捷键**

PyCharm 中常用的默认快捷键如下：

- ****快捷键****　**对应操作**
- ****Ctrl + /****　行注释（可选中多行）
- ****Ctrl + Alt + L****　代码格式化
- ****Ctrl + C****　复制当前行 / 复制选定的代码
- ****Ctrl + D****　重复当前行 / 重复选定的代码
- ****Ctrl + Z****　撤销
- ****Ctrl + Y****　删除当前行 / 反撤销(重做)
- ****Ctrl + X****　复制当前行 / 剪切选定的代码
- ****Shift + Enter****　换行（光标不在结尾处也可换行）

### **六、自定义快捷键**

除了默认的快捷键，我们还可以配置自己喜欢的快捷键，例如：我们可以设置`ctrl`+ 鼠标滚轮，来快速调整字体大小，具体设置步骤如下：

1️⃣按照图示方式，找到对应设置：

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742548047638-4d6d9f37-ccc0-4a66-9fb4-3f51eda182da.png)

2️⃣选择：添加鼠标快捷方式

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742548078593-311c9c31-2589-405a-b7cb-9c68b7a69699.png)

3️⃣弹出如下窗口后，按住`ctrl`键的同时，将鼠标滚轮向下滚动（当然向上也可以，根据个人习惯来）

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742548212088-c80778eb-9f50-44cb-9e92-e2502676b7aa.png)

4️⃣随后窗口中会自动识别当前按下的按键和鼠标动作，随后点击确定即可。

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742548327461-8de42853-3a2a-47bc-b4ec-c0d6830bdacb.png)

5️⃣再以同样的方式，设置让字体变大的快捷键

![](https://cdn.nlark.com/yuque/0/2025/png/35780599/1742548409297-06292bc5-4a17-4039-adc6-8bd7ee3521c3.png)

> **📋备注：**大家可以根据自己的喜好，设置其他功能的快捷键，具体设置方式和注意点，请看视频教程。
