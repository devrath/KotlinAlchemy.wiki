## `What are kotlin channels`
* Channels are used for asynchronous communication between the coroutines.
* Channel can be imagined as a pipe where you can add the data from one end and get the data from another end.
* Channels are lower level to flows and flows are built on top of channels.

## `Why channels?`
* 

## `How data are sent and received`
* Elements in the channel are processed in the same order as they arrive in.
* There can be multiple `producers` that send the data to the channel and there can be multiple `consumers` that receive the data from the channel but on the receiving side among all the data received one of the consumers will receive it meaning the messages sent in channels are handled only once on the receiving side.

## `Channels are hot` 🔥
* Say, there is a `producer` sending emissions and there is a `consumer` who is consuming emissions. 
* If the consumer has already consumed emissions and a new consumer joins the consumption process, Earlier emissions that are already sent to the earlier consumer are not sent again to the new consumer, Meaning some emissions are lost for the new consumer.

## `Good use case to use Channels`
* If there is a single subscriber and you want the events to be processed only once, the channels can be a good example