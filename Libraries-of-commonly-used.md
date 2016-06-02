##Android常用库




## 在Android开发中必用库

网络：

a.Square出品

1.[retrofit](http://square.github.io/retrofit/)

2.[OkHttp](http://square.github.io/okhttp/)


异步：

1.[RxAndroid](https://github.com/ReactiveX/RxAndroid)|[RxJava](https://github.com/ReactiveX/RxJava)

2.Rx**例如RxPermissions、RxBinding


通信：

1.如果你用RxJava建议直接使用RxBus(不能算作库，只有简单几行代码）

2.[EventBus](https://github.com/greenrobot/EventBus)

3.[Otto](http://square.github.io/otto/)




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
