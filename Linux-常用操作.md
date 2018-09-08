* groups: 看出当前用户所属用户组
* su <用户名>: 切换用户
* ps: 用户报告当前系统的进程状态
* ps -a: 显示终端机下所有执行的程序
* pgrep: 以名称为依据从运行进程队列中查找进程
* pgrep: 根据进程名称找id
* userdel -r 删除用户帐号及相关档案


创建用户组及用户
```
sudo addgroup <用户组名称>
sudo useradd -d /home/<用户名称> -s /bin/bash -m <用户名称>
sudo passwd <用户名称>
sudo usermod -a -G <用户组名称> <用户名称>
sudo visudo 
// 设置sudo的权限
// root ALL=(ALL:ALL) ALL 下添加 <用户名称> ALL=(ALL) NOPASSWD: ALL
```