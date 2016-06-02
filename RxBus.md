# RxBus

## 基本使用

### A、注册
一般使用都向Android广播使用一样，在onCreate或者onResume注册

        rxBusString = RxBus.getDefault().toObserverable(String.class).subscribe(new Subscriber<String>() {
            @Override
            public void onCompleted() {

            }

            @Override
            public void onError(Throwable e) {

            }

            @Override
            public void onNext(String s) {
                mContent.setText(s);
            }
        });

### B、解绑

在onDestroy或者onPause中取消，防止内存泄漏等问题

        if (!rxBusString.isUnsubscribed())
            rxBusString.unsubscribe();



### C、发送请求

post中参数是object类型，也就是你注册时候toObserverable()中的类型，只要是符合这种类型（可以理解成符合广播的Action),后注册这个“广播”的都会收到。

PS：其实说广播是方便大家理解，真正的按照观察者模式应该理解成，“发布”给所有符合条件的“订阅者”。

	  RxBus.getDefault().post("this post is from Activity");




###  D、结束

RxBus不是库，只是如下几行代码而已



	public class RxBus {
		private static volatile RxBus defaultInstance;
		// 主题
		private final Subject bus;

		// PublishSubject只会把在订阅发生的时间点之后来自原始Observable的数据发射给观察者
		public RxBus() {
			bus = new SerializedSubject<>(PublishSubject.create());
		}

		// 单例RxBus
		public static RxBus getDefault() {
			RxBus rxBus = defaultInstance;
			if (defaultInstance == null) {
				synchronized (RxBus.class) {
					rxBus = defaultInstance;
					if (defaultInstance == null) {
						rxBus = new RxBus();
						defaultInstance = rxBus;
					}
				}
			}
			return rxBus;
		}

		// 提供了一个新的事件
		public void post(Object o) {
			bus.onNext(o);
		}

		// 根据传递的 eventType 类型返回特定类型(eventType)的 被观察者
		public <T> Observable<T> toObserverable(Class<T> eventType) {
			return bus.ofType(eventType).subscribeOn(Schedulers.io()).observeOn(AndroidSchedulers.mainThread());
	//        这里感谢小鄧子的提醒: ofType = filter + cast
	//        return bus.filter(new Func1<Object, Boolean>() {
	//            @Override
	//            public Boolean call(Object o) {
	//                return eventType.isInstance(o);
	//            }
	//        }) .cast(eventType);
		}


		public <T> Observable<T> toObserverable(Class<T> eventType, Scheduler scheduler, Scheduler observe) {
			return bus.ofType(eventType).subscribeOn(scheduler).observeOn(observe);
		}

	}