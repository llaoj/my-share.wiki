### 第一步, 找到box的下载路径
执行 vagrant box add xxx/xx 命令, 观察执行日志, 拷贝box的下载路径.如下:
```
$ vagrant box add centos/7
==> box: Loading metadata for box 'centos/7'
    box: URL: https://vagrantcloud.com/centos/7
This box can work with multiple providers! The providers that it
can work with are listed below. Please review the list and choose
the provider you will be working with.

1) hyperv
2) libvirt
3) virtualbox
4) vmware_desktop

Enter your choice: 3
==> box: Adding box 'centos/7' (v2004.01) for provider: virtualbox
    box: Downloading: https://vagrantcloud.com/centos/boxes/7/versions/2004.01/providers/virtualbox.box
...
```
应该可以看到, 日志中已经打印出box的下载地址.拷贝到浏览器或其他下载软件进行下载.

### 第二步, 添加本地box文件
执行 `vagrant box add --name box/name /path/to/box/file.box`
按照上述命令添加本地的box文件, 然后执行`vagrant box list` 就有了