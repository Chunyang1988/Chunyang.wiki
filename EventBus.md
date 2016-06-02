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

