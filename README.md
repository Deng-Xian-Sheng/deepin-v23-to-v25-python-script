# deepin-v23-to-v25-python-script

它可以将 Deepin V23 的**软件**、**用户家目录**迁移到 Deepin V25。因为不支持无缝升级，所以写了这个东西。

**如果帮助到你，请给我0.99元帮我渡过经济难关，留下这句话的日期是：2025-08-17**

## 快速开始

### 一、确定需求

定义，我们把旧系统Deepin V23定义为：源系统

我们把新系统Deepin V25定义为：目标系统

类似的：

- 源路径、目标路径

- 源家目录、目标家目录

- 源用户名、目标用户名

规范的描述有助于防止混淆。

---

它需要在目标系统中运行，也就是新系统，而不是旧系统，也不是其他的Ubuntu或者live。

它可以，扫描到你，旧系统中，安装的以下软件：

- 通过应用商店、星火应用商店、apt命令、ll-cli命令，安装的**deb软件包**和**玲珑应用**
- 通过`.deb`文件安装的deb软件包

它可以帮你迁移以下用户文件：

- 用户家目录里面的文件

而其他的，例如`/opt`下的文件，你自行编译安装到其他位置的软件，它做不到。

### 二、切换到root用户并进入工作目录

```bash
sudo su -
git clone https://gitee.com/deng_wenyi/deepin-v23-to-v25-python-script
mv deepin-v23-to-v25-python-script/migrate_workdir /root/
cd migrate_workdir
```

### 三、扫描软件包

```bash
python3 scan_soft.py <源系统的根目录，可能是/media/likewendy/c5b68963-7f31-453f-8a33-11d45badf8cc/home/likewendy这样的>
```

它会创建两个文本文件，里面记载了软件包名

>apt_installed.txt 对应：通过应用商店、星火应用商店、apt命令、ll-cli命令，安装的**deb软件包**和**玲珑应用**

>deb_installed.txt 对应：通过`.deb`文件安装的deb软件包

![输入图片说明](%E6%88%AA%E5%9B%BE_deepin-terminal_20250806222618.png)

文件里面的内容是这样的：

![输入图片说明](%E6%88%AA%E5%9B%BE_deepin-terminal_20250806222655.png)

![输入图片说明](%E6%88%AA%E5%9B%BE_deepin-terminal_20250806222703.png)

**下一步你需要根据软件包名，手动安装它们。**

一些指引：

- 对于通过`.deb`文件安装的软件包，你需要去那个软件发布的地方，例如github、官网，去下载新的`.deb`并安装。

- 对于（通过应用商店、星火应用商店、apt命令、ll-cli命令，安装的**deb软件包**和**玲珑应用**），命令行软件优先通过apt命令安装，玲珑应用和常见的deb软件包优先通过应用商店安装，其次考虑星火应用商店，遇到玲珑应用安装错误再使用ll-cli。

### 四、迁移用户家目录

当你安装好软件包之后，就可以开始迁移用户家目录了。

你可以使用`python migrate_home.py -h`来查看命令行参数，如图所示：

![输入图片说明](image.png)