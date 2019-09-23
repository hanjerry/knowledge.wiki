## 问题
	延迟队列是一种特殊的定时任务场景应用，基于不同的工具或编程语言拥有不同的实现方式。  
	请描述一下 RabbitMQ 中关于延迟队列的实现方式，以及与其他延迟队列相比有什么优势或者不足。
	提示: 其他延迟队列如：定期轮询、Redis Zset、DelayQueue、Timer、kafka 时间轮、Quartz 等
## 解答
	RabbitMQ针对队列中的消息过期时间有两种方法可以设置
	通过队列属性设置，队列中所有消息都有相同的过期时间。
	对消息进行单独设置，每条消息TTL可以不同。
	如果同时使用，则消息的过期时间以两者之间TTL较小的那个数值为准。消息在队列的生存时间一旦超过设置的TTL值，就成为dead letter。
	RabbitMQ的Queue可以配置x-dead-letter-exchange 和x-dead-letter-routing-key（可选）两个参数，如果队列内出现了dead letter，则按照这两个参数重新路由转发到指定的队列。
	x-dead-letter-exchange：出现dead letter之后将dead letter重新发送到指定exchange
	x-dead-letter-routing-key：出现dead letter之后将dead letter重新按照指定的routing-key发送
	队列出现dead letter的情况有：
	消息或者队列的TTL过期
	队列达到最大长度
	消息被消费端拒绝（basic.reject or basic.nack）并且requeue=false
	设置了TTL规则之后当消息在一个队列中变成死信时，利用DLX特性它能被重新转发到另一个Exchange或者Routing Key，这时候消息就可以重新被消费了。
	补充kafka时间轮：
	时间格：环形结构中用于存放延迟任务的区块；
	指针（CurrentTime）：指向当前操作的时间格，代表当前时间
	格数（ticksPerWheel）：为时间轮中时间格的个数
	间隔（tickDuration）：每个时间格之间的间隔
	总间隔（interval）：当前时间轮总间隔，也就是等于ticksPerWheel*tickDuration
	
	根据每个TimerTaskEntry的过期时间和当前时间轮的时间，选择一个合适的bucket(实际上就是TimerTaskList),把这个TimerTaskEntry对象放进去，同时如果bucket的过期时间有更新，就将这个bucket推进DelayQueue，重新排序。
	Kafka实现了基于时间轮的定时任务组件，该时间轮定时任务实现的插入与删除（开始定时器与暂停定时器）的时间复杂度都为常数阶O(1)
## 参考答案
	Rabbit 中延迟队列一般分为两种：基于消息的延迟和基于队列的延迟。
	基于消息的延迟是指为每条消息设置不同的延迟时间，每当队列中有新消息进入时，就会重新根据延迟时间排序，效率不是很高。
	基于队列的延迟中，队列中的消息延迟时间都是相同的，省去了对消息排序的工作，实际应用中大多使用的是这中方式。
	Rabbit 本身没有直接支持延迟队列，但是它的两个重要特性可以模拟实现延迟队列：Time To Live Extensions（TTL）、Dead Letter Exchanges（DLX）。
	Time To Live Extensions（TTL）可以在 Rabbit 中通过 x-message-ttl 参数为消息或队列设置过期时间（TTL，单位毫秒）。当消息进入队列中（消息自身被设置了TTL，或进入了设置TTL的队列中），在到达过期时间后，消息会变成死信（Dead Letter）。Dead Letter Exchange（DLX）会给队列设置一个 x-dead-letter-exchange 参数，指明队列中出现死信时，消息将被转移到哪里。然后将达到过期时间的消息转到其他队列中进行处理。由此实现了延迟队列。
	
	比较
	定期轮询：定期轮询往往依赖于数据库，实现简单，但是数据量很大时消耗过多的IO资源，性能不高。
	DelayQueue：存放的对象需要实现 compareTo() 方法和 getDelay() 方法，不具有高可用性。
	Timer：每次都要进行排序，性能不高。
	Redis Zset：实现方便，但是 ZRANGEBYSCORE 和 ZREM 不是原子操作，存在竞争性。