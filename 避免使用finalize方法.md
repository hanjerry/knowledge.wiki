## 问题
	在finalize中释放资源会有什么坑?
	除了try-resource-finally的方式, 还有什么方式也能达到释放资源的目的?
## 解答
	finalize()方法的缺点
	1 性能差. 
			如果一个类实现了finalize()方法，每次创建这个对象A的时候都会创建一个Finalizer
		对象指向它。在进行对象回收的时候，需要先回收掉该Finalizer对象,然后才能回收对象A。
		这样导致对象A的回收速度很慢
	2 不及时. 
			finalize()方法是在gc时候调用的, 而gc不是在对象需要回收时立即触发的, 而且终结线程
		的优先级很低, 这两点导致在finalize()中释放资源会有延时. 对于注重时间的资源不适合. 如果
		程序依赖finalize()释放资源, 这个程序在各个平台上的表现可能大相庭径, 甚至一边是好的, 另
		一边会OOM
	3 不可靠. 
			jvm不保证finalize()一定会执行, 也不会保证finalize()一定执行成功或者执行完.
		finalize()方法中的任何报错都会终止方法. 重要的资源释放不能依赖这种不可靠的方法.
		
		不过finalize()方法也不是一无是处, 可以把这个方法作为资源释放的最后一道防线. 如果这么做, 
	建议在finalize()方法中打印一条日志, 用来提醒程序员资源在这里才释放, 因为在这里释放说明前面
	应该释放的地方操作失败, 有bug的味道.

### 用PhantomReference替代finalize()做资源回收
	可以参考下面这段代码, 写了个demo
	/**
	 * 用完需要被释放的资源
	 */
	class Resource {
	    public void close() {
	        System.out.println("release resource...");
	    }
	}
	
	/**
	 * 这是个大对象, 占了很多资源
	 */
	class LargeObject {
	    private Resource resource;
	
	    LargeObject(Resource resource) {
	        this.resource = resource;
	    }
	
	    public Resource getResource() {
	        return resource;
	    }
	}
	
	
	/**
	 * 用虚引用替代finalize回收资源
	 */
	public class LargeObjectFinalizer extends PhantomReference<LargeObject> {

	    private Runnable closeMethod;
	
	    /**
	     * 父类同款构造器
	     * @param referent
	     * @param q
	     */
	    public LargeObjectFinalizer(LargeObject referent, ReferenceQueue<LargeObject> q) {
	        super(referent, q);
	
	        // 这里不能直接引用LargeObject对象, 这样就会在这里存在一个强引用, 永远无法被回收
	        // 这里也可以保存资源对象的引用
	        closeMethod = referent.getResource()::close;
	    }
	
	    /**
	     * 释放资源
	     */
	    public void finalizeResources() {
	        // 释放资源
	        closeMethod.run();
	    }
	
	    public static void main(String[] args) throws InterruptedException {
	        ReferenceQueue<LargeObject> referenceQueue = new ReferenceQueue<>();
	        List<LargeObjectFinalizer> references = new ArrayList<>();
	
	        List<LargeObject> largeObjects = new ArrayList<>();
	        for (int i = 0; i < 10; i++) {
	            LargeObject largeObject = new LargeObject(new Resource());
	            largeObjects.add(largeObject);
	            references.add(new LargeObjectFinalizer(largeObject, referenceQueue));
	        }
	
	        // 清楚对象, 触发gc
	        largeObjects = null;
	        System.gc();
	
	        // 给gc和放对象进队列的操作一点时间, 实验证明不给也可以
	        // Thread.sleep(200);
	
	        // 判断虚引用是否都进引用队列了
	
	        for (LargeObjectFinalizer reference : references) {
	            System.out.println(reference.isEnqueued());
	            // output: true
	        }
	
	        // 手动释放资源, 然后释放引用
	        Reference<?> referenceFromQueue;
	        while ((referenceFromQueue = referenceQueue.poll()) != null) {
	            // 释放资源
	            ((LargeObjectFinalizer)referenceFromQueue).finalizeResources();
	            // output: clearing...
	
	            // 清除引用
	            referenceFromQueue.clear();
	        }
	
	        // 结论:
	        //     先创建一批大对象, 给每个大对象包一个虚引用
	        //     清除大对象, 触发gc, 让虚引用进引用队列
	        //     释放资源, 清除引用
	    }
	}
	
	实际项目中也有用到, DirectBuffer中用PhantomReference做垃圾回收的例子:
	https://zhuanlan.zhihu.com/p/29454205
	
## 参考
	Effective java 第七条
	https://www.baeldung.com/java-phantom-reference
	http://www.enyo.de/fw/notes/java-finalization-revisited.html