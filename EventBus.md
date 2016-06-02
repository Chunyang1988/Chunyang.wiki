# EventBus

## 基本使用

### A、注册
同RxBus一样在onCreate或者onResume注册

    EventBus.getDefault().register(this);


### B、解绑

在onDestroy或者onPause中取消，防止内存泄漏等问题

    EventBus.getDefault().unregister(this);

### C、发送请求

    EventBus.getDefault().post("this post is from Activity");

### D、数据接收

    @Subscribe(threadMode = ThreadMode.MainThread)
    public void onEvent(String mess) {
        mContent.setText(mess);
    }

### PS:

@Subscribe就是“订阅者”

上面的Post类型为Object，而@Subscribe中的方法类型是与其相对应才能接收到


也就是说上文post了，在符合相应类型的@Subscribe中都能够接受到消息。


### 理解

观察者模式主要是讲的发布者与订阅者关系

post(Object object)就是发布信息人，而@Subscribe则是订阅者，接受信息的人。

在观察者模式中，订阅者有可能是多人订阅，以此只要@Subscribe中类型与post(Object object)相同，即可收到信息

更好的理解就是广播

只要注册了相应Action的广播，收到这个Action，所有注册的都能够收到。



# 源码解析


[EventBus 3.0 源码分析](http://www.jianshu.com/p/f057c460c77e)  |  作者  [Skykai521](https://github.com/Skykai521)

