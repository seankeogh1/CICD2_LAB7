# CICD2_LAB7
What is the difference between a producer, a queue and a consumer? 
 - The producer is the the fastapi app that sends orders to RabbitMQ. then the queue holds    the orders until they can be delivered. The consumer is worker.py that processes the items in the queue.

 When the worker was stopped, why did the Ready count increase? 
 - Orders could still be published by fast api but the worker wasnt able to revieve them so they stacked up.

 What changed in RabbitMQ Management while the worker was processing a message? 
 - The ready went down and the unacknowledged went up while it was being processed.

 What does HTTP 202 Accepted tell the client, and what does it not guarantee? 
 -it tells the client that the order was accepted and added to the queue but it does not guarantee that it might not fail processing later.

 Why is await useful when a FastAPI endpoint communicates with RabbitMQ?
 - Fast api can process other requests while waiting for RabbitMQ to respond. 

 What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time? 
 - RabbitMQ could deliver 2 orders before being acknowledged , it still processed one order at a time 

 -With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show? 
 -Consumers showed 2 and Unackowwledged could reach 2 in total

 What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice? 
 -The order can be put back in the queue and be delivered to another worker . its just the same order id can appear because the initial order never recieved acknowldegment.

 In your own words, what does an event loop do while an async function is awaiting a network operation?
 - it runs other work while the function waits fot a certain response.


 ***********************Lab8******************************

   •  What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange? 
   With a shared queue the workers share the workload so each message would be delivered to one worker. with fanout each get their own copy of the same event.

   •  When Analytics was stopped, what happened to its Ready count and to Notification processing?
   When i published 203 Notification processed it ibut the analytics copy waited in lab8.analytics then its ready count increased to 1. When I restarted analytics it processed and acknowledged the message.

•  What is the difference between order.* and order.#? Give an example that matches one but not the other. 
* means only one dot seperated word where # is more than one , for example order.created is order.* and order.created.online is order.#

•  Why did the event_listener.py program work for different queues without new Python code?

The script takes the queue name as its command line argument that means the same code can subscribe to any queue i specify.

•  What is a poison message, and why does dead lettering require a configured route?

A poison message fails processing. dead lettering needs a configured route so it knows where to send a rejected message without re queuing

![alt text](image-1.png)
![alt text](image-2.png)
