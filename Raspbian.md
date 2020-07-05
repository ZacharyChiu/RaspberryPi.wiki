Linux系统`Raspbian`的使用方法。
## 获取root用户
**资料**：[Raspbian获取root用户|CSDN](https://blog.csdn.net/VVVZCS/article/details/102926510)

## 常用命令
### 文件管理
* **列出文件夹内容**:`ls`
* **创建文件夹**:`mkdir`
* **创建文件**：`touch`
* **删除文件**：`rm`
***
  
## 应用程序
### nano
nano是一个字符终端的文本编辑器。  
### mplayer
mplayer是一个媒体播放器。
下载：`sudo apt-get install mplayer`即可。  
使用：`mplayer `+文件路径
***
  
## 设置
### 1、USB初次配置
#### 原理
在linux中，插入U盘，系统识别后，则会自动在`/dev`目录增加一个设备文件，名为 `/dev/sda*` （*是通配符）  
需要新建一个空文件夹，将u盘挂接到该空文件夹，方可实现对U盘的读写。
#### 步骤
1. 插入U盘前，输入`ls /dev/sd*`发现没有文件。
2. 插入U盘并读取后，使用该命令则可以发现该目录下新增文件（夹）。其中的`sda`不是U盘，诸如`sda1`、`sda2`等，才是U盘
3. 新建空文件夹用于挂接：  
进入主目录  `cd ~`  
新建文件夹  `mkdir usbdisk`  
`sudo mount -o uid=pi,gid=pi /dev/sda1 ~/usbdisk`  执行挂载  
> `-o`表示选项，`uid`是用户名（由于不是root用户，所以需报上名来，以获取权限），`gid`是组名。
4. 挂载后`cd usbdisk/`，然后`ls`可发现文件夹中已经有U盘中的文件。
### 拔出U盘前需要卸载U盘
相当于windows端的**安全拔出**。
输入`sudo umount ~/usbdisk`即可卸载U盘
'''
### 2、配置v2Ray
[树莓派4b配置v2Ray](https://linwhitehat.github.io/Blog/2020/03/24/%E7%8E%A9%E8%BD%AC%E6%A0%91%E8%8E%93%E6%B4%BE%EF%BC%88%E4%BA%8C%EF%BC%89.html)  
***
  
## 参考资料
[详解linux中nano命令 | CSDN](https://blog.csdn.net/a4132447/article/details/95531532)  
[Linux简单指令学习 | CSDN](https://blog.csdn.net/qyx635804080/article/details/87625422)  
[树莓派操作目录以及常用命令整理 | CSDN](https://blog.csdn.net/cduan/article/details/52708824?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.nonecase&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-2.nonecase)