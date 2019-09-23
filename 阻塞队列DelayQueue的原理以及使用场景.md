## 问题
	 1:DelayQueue是如何实现排序的
	 2:简述一下DelayQueue延迟队列的使用场景
	 3:使用DelayQueue有何弊端
## 解答：
### 1:排序实现
	Delayed接口定义：
	public interface Delayed extends Comparable<Delayed> {
	    long getDelay(TimeUnit unit);
	}
	Delayed接口是用来标记那些应该在给定延迟时间之后执行的对象，它定义了一个long getDelay(TimeUnit unit)方法，该方法返回与此对象相关的的剩余时间。同时实现该接口的对象必须定义一个compareTo 方法，该方法提供与此接口的 getDelay 方法一致的排序。
	然后DelayQueue的内部维护一个优先级队列：
	private final PriorityQueue<E> q = new PriorityQueue<E>();
	以支持优先级无界队列的PriorityQueue作为一个容器，容器里面的元素都应该实现Delayed接口，在每次往优先级队列中添加元素时以元素的过期时间作为排序条件，最先过期的元素放在优先级最高。
### 2: 使用场景
	缓存：清掉缓存中超时的缓存数据
	任务超时处理
### 3:弊端
	 延迟队列中的数据存储在内存中，对于需要存储大量的数据很不合适，而且一旦服务器重启，存储的数据就会丢失。