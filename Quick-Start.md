已经发布到jcenter仓库：


`dependencies {`
`……`
    `compile 'org.sx.framework:SEventBus:1.0.2'`
`}`

首先你需要一个地方集中管理所有的事件类型：

`
    
    public class MyEvents{
        public static final String EVENT_ONE="EventOne";
        public static final String EVENT_TWO="EventTwo";
    }

   // 现在生成一个EventBus实例

    EventBus eventBus=EventBus.Default.get();//这里使用的是一个单例，推荐使用这种方式
    EventBus eventBus=new EventBus();//也可以直接new一个，但是一个app最好只使用同一个实例
    eventBus.post(null,MyEvents.EVENT_ONE);//post a null object and a string as event type.
    eventBus.postStick(null,MyEvents.EVENT_TWO);//post a stick event

    public class A{
        public A(){
            eventBus.register(this);//unRegister不是必须的，不会影响内存回收
        }

        @OnEvent(threadMode= ThreadMode.MainThread,eventType= MyEvents.EVENT_ONE)
        public void onEventOccur(Object e){
            //e was null,because you post a null above
            //e was exactly things the post actions passed
        }
    }

    //Using EventBusTask：

            eventBus.executeTaskAsync(task);
    public EventBusTask task =new EventBusTask() {

        @Override
        public void doTask() {
            try{
                Thread.sleep(2000);
            }catch (Exception e){

            }
        }

        @Override
        public ThreadMode getFinishThreadMode(){
            return ThreadMode.MainThread;//means the finish() or finishWithError() will call in UI Thread
        }

        @Override
        public void finish() {
            tvTask.setText("Task finished without error");
        }

        @Override
        public void finishWithError(Exception e) {
            tvTask.setText("Task finished without error:"+e.getMessage());
        }
    };
`
