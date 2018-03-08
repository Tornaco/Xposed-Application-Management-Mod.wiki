## 介绍
应用管理支持Shell命令，你可以通过命令来执行某些操作，例如，锁屏，清理等。

## 帮助
你可以通过查看帮助信息，来了解目前支持的命令，执行该命令，查看帮助：

Android N以及以下：```dumpsys user.tor_ash --help```

Android O以及以上：```dumpsys tv_input --help```

## 举例：
Android N 一键清理：

``` dumpsys user.tor_ash clear-progress```
