# RxJava


## 基础

RxJava究竟是什么呢，其实说简单的就是处理异步的，但是又很灵活，后续讲解就会明白了，他是一种观察者模式的异步处理，一说到观察者模式就会用到Observable、Subscriber。

Observable发送消息，而Subscriber则用于消费消息。

上文讲解的观察者模式，就说到了“发布”--“订阅”--“通知”--“更新”，你就可以理解Observable是用户“发布”消息的，而Subscriber用户“通知”消息的。

## 讲解

### 1.创建Observable

准备发布消息

        Observable.create(new Observable.OnSubscribe<String>() {

            @Override
            public void call(Subscriber<? super String> subscriber) {
                subscriber.onNext("onNext1");
                subscriber.onNext("onNext2");
                subscriber.onCompleted();
            }
        });

上面代码就是基本的创建方法，而Observable还提供了几个常用方式，例如：

        Observable.just("onNext1", "onNext2");
与

        Observable.from(new String[]{"onNext1", "onNext2"});

上面代码都是一个效果，返回都是Observable<String>



### 2.订阅Subscribe 

这里面就可以理解成上文所说的关注公众号的例子，发生订阅关系

        observables.subscribe(Subscriber|Observer);


### 3.Subscriber与Observer创建与区别

Subscriber与Observer基本没有区别，Subscriber其实就是实现Observer的抽象类。

### 主要区别在与：

1.onStart():

这是 Subscriber 增加的方法。它会在 subscribe 刚开始，而事件还未发送之前被调用，可以用于做一些准备工作

2.unsubscribe(): 

这是 Subscriber 所实现的另一个接口 Subscription 的方法，用于取消订阅。在这个方法被调用后，Subscriber 将不再接收事件。一般在这个方法调用前，可以使用 isUnsubscribed() 先判断一下状态。


### 4.线程调度器


	  Observable.create(new Observable.OnSubscribe<String>() {
				@Override
				public void call(Subscriber<? super String> subscriber) {
					Log.e("TAG", Thread.currentThread().getName() + " call "
							+ Thread.currentThread().getId());
					subscriber.onNext("onNext1、onNext2、onNext3,onNext4、onNext5、onNext6,onNext7、onNext8、onNext9");
					subscriber.onCompleted();
				}
			}).subscribeOn(Schedulers.computation())
					.doOnSubscribe(new Action0() {
						@Override
						public void call() {
							Log.e("TAG", Thread.currentThread().getName()
									+ " doOnSubscribe "
									+ Thread.currentThread().getId());
						}
					})
					.subscribeOn(AndroidSchedulers.mainThread())
					.observeOn(Schedulers.io())
					.flatMap(new Func1<String, Observable<String>>() {
						@Override
						public Observable<String> call(String t) {
							Log.e("TAG", Thread.currentThread().getName()
									+ " flatMap1 " + Thread.currentThread().getId());
							return Observable.from(t.split(","));
						}
					})
					.observeOn(Schedulers.newThread())
					.flatMap(new Func1<String, Observable<String>>() {
						@Override
						public Observable<String> call(String t) {
							Log.e("TAG", Thread.currentThread().getName()
									+ " flatMap2 " + Thread.currentThread().getId());
							return Observable.from(t.split("、"));
						}
					}).observeOn(AndroidSchedulers.mainThread())
					.subscribe(new Subscriber<String>() {
						@Override
						public void onCompleted() {

						}

						@Override
						public void onError(Throwable e) {

						}

						@Override
						public void onNext(String s) {
							Log.e("TAG", s + " " + Thread.currentThread().getName()
									+ " onNext " + Thread.currentThread().getId());
						}
					});


subscribeOn(): 

指定 subscribe() 所发生的线程，即 Observable.OnSubscribe 被激活时所处的线程。或者叫做事件产生的线程。 

observeOn():

指定 Subscriber 所运行在的线程。或者叫做事件消费的线程

其实可以理解成observeOn(...) 指定的是它之后的操作所在的线程 Observable 所对应的  Subscriber ，而subscribeOn(...)指定的是Observable （被观察者）或者 OnSubscribe 当 Observable而注意doOnSubscribe也是遵循上面规律，但是doOnSubscribe会首先执行。
















