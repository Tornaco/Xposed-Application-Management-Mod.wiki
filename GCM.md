## ~~应用管理（APM）支持对GCM进行协助性的增强~~ 推荐使用[GCM代收](https://github.com/Tornaco/X-APM/wiki/GCM%E6%B6%88%E6%81%AF%E4%BB%A3%E6%94%B6)。

以微信为例，实现增强GCM的用户操作方案如下：

1. 添加关联启动规则 ```ALLOW GCM com.tencent.mm```。（允许接收GCM事件）。
2. 添加关联启动规则 ```ALLOW GCMENHANCE com.tencent.mm```。（允许系统帮助启动（唤醒）该App，注意：此时App可能会被启动各种服务）。

此时用户依然可以将微信加入 划卡强退，自启动/关联启动限制，锁屏清理，而不影响GCM消息推送接收。


CR：https://github.com/Tornaco/X-APM/issues/55
