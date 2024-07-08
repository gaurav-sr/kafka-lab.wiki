welcome to gs-kafka lab.

# Overview

# Starting the server
1. KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
2. bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/kraft/server.properties
3. bin/kafka-server-start.sh config/kraft/server.properties

# Writing messages to Kafka

Kafka provides producer objects to write messages to topic
_KafkaProducer_ and _ProducerRecord_ are primary objects that are used to send messages. 

To design a consumer, few design points need to be considered
* Is every message critical ?
* Is the system ready to tolerate loss of messages
* Is duplicate message allowed ?
* What are the latency and throughput requirements ?

The above requirements depend on use cases. For example, in credit card transaction, loss of message cannot be allowed. The transaction should have low latency but latency upto 600ms can be allowed. 

# Common Kafka Commands


