Welcome to the SimpleEventBus wiki!

SimpleEventBus特点
1.使用WeakReference，不干扰对象释放；
2.使用注解；
3.事件使用字符串标识，更加灵活；
4.支持延时post；
5.EventBusTask，增加异步任务执行功能，通过指定回调线程（UI和非UI线程），可以有效避免在非UI线程操作UI。
