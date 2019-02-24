# 东华大学DHU抢课助手使用说明（2019）
## 学校好像加了一个验证码，之前的不能用了诶

## 更新后的下载链接
>[东华大学DHU抢课2019](https://github.com/DHUer/forceCourse/releases)
**选哪个forceCourse.zip(39MB)**
## 压缩包说明
压缩包内有三个文件，一个是exe文件，还有一个是图片文件和txt文件。下载完成后解压缩，每一个文件都是有用的，不要自己删除。

## 使用前说明（要是之前用过以前学长的，步骤都是一样的）
**在使用前一定要连上学校vpn，或者校园网。要不然运行程序会报超时错误。客户端的vpn每过大约八小时就会自动断掉。。。，最好能先在vpn客户端设置一下断线重连**

## 信息输入说明 （划重点）
个人信息只需要在**input.txt**这个文件中输入。需要**输入**的信息有以下四个：
>* 学号
>* 登陆教务处的密码
>* 课程代号
>* 选课序号

其中要注意的是：**课程代号**和**选课序号**，代表的信息不一样。
如下例子所示：

**课程代号**
> ![courseID](https://raw.githubusercontent.com/DHUer/forceCourse/master/%E9%80%89%E8%AF%BE%E5%BA%8F%E5%8F%B7.jpg)
> ![courID_2](https://raw.githubusercontent.com/DHUer/forceCourse/master/%E9%80%89%E8%AF%BE%E5%BA%8F%E5%8F%B7sample.jpg)

**选课序号**
>![selectID](https://raw.githubusercontent.com/DHUer/forceCourse/master/%E9%80%89%E8%AF%BE%E7%BC%96%E5%8F%B7.jpg)

input.txt文件的的**样例输入**如下所示：


***
**190400166**

**123456Password**

**120061**

**227192**
***
注意一个信息各占一行，**中间不要空行，或者少输入信息**

信息完全输入正确之后，双击运行forceCourse.exe即可。

## 选课成功开始标志
在输入正确信息后，会程序会成功登陆教务处，之后根据输入的课程编号和课程序号进行查找课程。如果**该课程信息输入正确**会在终端将选课的信息打印出来。如同下面所示：
![success](https://raw.githubusercontent.com/DHUer/forceCourse/master/success.png)

如果一直出现：

`Trying to decipher the captcha code!`

`The captcha code is a little complex, let me try again! The process may take a little time`

那么出现问题最大的可能在于：**用户名或者密码错误**

因为学校验证码噪声并不大，理论上crack验证码的程序只需要尝试不超过十次就可以成功。

最后如果程序抢到课了，会出现这样的标志：
![allSelected](https://raw.githubusercontent.com/DHUer/forceCourse/master/allSelected.png)

**抢课是毅力活，希望大家都能选到自己心仪已久的课**
## 已知的BUG
程序的启动时间为10s左右。。。（我也很无奈）

## 最后说明
还要感谢学长助我一臂之力，帮我解决了一些问题。

如果你有任何的问题，issue me~~反正我也不会~~ 我的微信：wanglun1999 qq: 961759850
