# 添加swap 分区

> 添加swap文件
>> * 添加文件类型的
```
dd if=/dev/zero of=./swapfile count=2048 bs=1M
```
>> * 添加分区类型的
```
fdisk /dev/sda  #新建一个分区

```

> 格式化为swap文件
```
mkswap swapfile
```
> 挂载
```
swapon swapfile
```

> 开启激动挂载
```
vim /etc/fstab
/swapfile		swap	swap	defaults	0	0

swapon -a
```