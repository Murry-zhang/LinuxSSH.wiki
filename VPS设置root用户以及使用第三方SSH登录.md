**VPS设置root用户以及使用第三方SSH登录**

    虽然市面上大部分VPS都提供了root密码可使用第三方SSH工具登录但是部分VPS并没有提供root密码
比如谷歌云 教程开始：

**设置root密码**

切换到root账号，输入命令

`sudo -i`

设置root密码，输入命令

`passwd`

然后会要求输入新密码，然后再重复一次密码，**输入密码的时候不会显示出来**，所以直接输入密码，然后回车，再然后重复输入密码回车

**开启SSH权限**

CentOS和Debian通用，输入以下两条命令

`sed -i 's/PermitRootLogin no/PermitRootLogin yes/g' /etc/ssh/sshd_config`

`sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config`

Ubuntu系统，输入以下两条命令

`sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/g' /etc/ssh/sshd_config`

`sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config`

重启服务器，输入以下命令

`reboot`