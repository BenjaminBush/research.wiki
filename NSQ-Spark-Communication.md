We need a way for our NSQ Publisher to send data to an NSQ Consumer, and import that data into Spark. There are two feasible design choices:

1. Run an NSQ Consumer on the Spark VM, and store the data into HDFS, where spark can query and access it. This is easy to implement, but I have concerns about how "real-time" it will be. Spark would somehow need to be notified of new inputs/data points. 
2. Implement an NSQ Consumer in the form of a Custom Spark Streaming Receiver. This will take some work to do, but I think it is the better option for the following reasons: 

\ta. Real-time

\tb. Industry standard

 c. Cleaner overall design

 d. Experience developing Scala application (spark standard)

Update: I actually found a GitHub repository that does something similar to option number 2. I'm going to try to implement it and report back.

https://github.com/snowplow-incubator/nsq-spark-example-project


Update 3/23:

It works! See corresponding information here:

Repo: https://github.com/BenjaminBush/nsq-spark-receiver

Documentation: https://github.com/BenjaminBush/nsq-spark-receiver/wiki/Local-Testing 

This could still use a little bit of cleanup. They're using an older version of Scala and from digging around, it seems like their style and code choices and no longer best practices. Maybe this is something to revisit if we have more time. Ask Dr. Lu on his thoughts. 