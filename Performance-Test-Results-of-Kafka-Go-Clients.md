# Performance Test Results of Kafka Go Clients

## Kafka Go Clients

官方推荐的Go Cliens：[Kafka Go Clients](https://cwiki.apache.org/confluence/display/KAFKA/Clients#Clients-Go(AKAgolang))

> [go_kafka_client](https://github.com/elodina/go_kafka_client)是基于Sarama封装了一层。

## 整体比较

主要比较两种Kafka Go Clients: [optiopay/kafka](https://github.com/optiopay/kafka)和[Shopify/sarama](https://github.com/Shopify/sarama).

|   特点   |   optiopay/kafka   |   Shopify/sarama   |   备注   |
|---------|--------------------|--------------------|----------|
| 开始时间  |   2015/2    |   2013/6   |
|Github Stars|   70   |   1448   |
|partition选择策略|   四种都支持   |   四种都支持   |   四种策略见备注   |
|难易程度   |   容易   |   不容易   |
|代码复杂度   |   简单   |   复杂   |
|Offset顺序   |   两种都支持   |   两种都支持   |   两种顺序见备注   |
|可配置性   |   常见配置都支持   |   常见配置都支持   |
|数据压缩格式   |   None/Gzip/Snappy   |   None/Gzip/Snappy/LZ4   |

四种Partition策略:

- **Round Robin**：
- **Random**：
- **Hash**：通过对message key hash来获得partition。optiopay的message key必须非nil；sarama在message为nil时，等价于random。
- **Manually**：指定partition

Offset顺序:

- **Oldest**：可以消费consumer连接之前message
- **Newest**：只消费consumer连接之后产生的message

## 性能对比

实验环境：
- Kafka Cluster：VM（1物理CPU，8核，8G内存）上跑基于容器的3个broker，1个zookeeper，Kafka版本使用0.10.0.0。
- 测试程序运行环境：VM（1物理CPU，8核，8G内存）

实验测试源码：[Kafka Performance Test Tool](https://github.com/supereagle/kafka-goclient-perf-test)

### 不同Partition策略

2个topic：distribution-test-random和distribution-test-roundrobin，每个topic 3个partition，2个replication

Message：每个message 400个字节

数据统计：每次发送5W个record，测试每秒发送records数量，5组数据取平均值。


|   策略   |   optiopay/kafka   |   Shopify/sarama   |   备注   |
|---------|--------------------|--------------------|----------|
|roundrobin|   720.2   |   730.6   |
|random|   631.4   |   649.2   |

> hash策略需要message非空，否则optiopay中会报错，sarama中会使用random。实际应用中，没有必要指定某个message到某个固定partition，因此没有测试hash策略。

### Producer性能

5个topic：size-test-{size}，size分别为100,200,400,800,1000，分别表示每个topic message的大小。每个topic 3个partition，2个replication。

Partition策略：roundrobin

数据统计：每次发送5W个record，测试每秒发送records数量，5组数据取平均值。

![drawing](./producer-results.png)

Producer性能比较结论：
- optiopay/kafka的性能比较稳定，发送速率随Message size的变化影响较小。
- optiopay/kafka的平均性能略优于Shopify/sarama。
- 对于大的message（1000字节），optiopay/kafka的性能明显优于Shopify/sarama。

### Consumer性能

5个topic：size-test-{size}，size分别为100,200,400,800,1000，分别表示每个topic message的大小。每个topic 3个partition，2个replication。

数据统计：每次consumer接收3秒钟，测试每秒接收records数量，5组数据取平均值。

数据准备：

|   Topics   |   Records   |
|------------|-------------|
|size-test-100 | 1650000 |
|size-test-200 | 1450000 |
|size-test-400 | 1250000 |
|size-test-800 | 850000 |
|size-test-1000 | 850000 |

实验结果：

![drawing](./consumer-results.png)

Consumer性能比较结论：
- 随着message size增大，consumer速率会下降
- 对于Consumer性能，optiopay明显优于Sarama

### 总结

1. Partition策略，roundrobin比random优14.1%。
2. 生产上推荐的配置：
   - Topic：3个partition，2个replication
   - Kafka Cluster：3个broker，1个zookeeper。容器中部署，需要挂载/kafka/目录。
3. Kafka Cluster搭建在容器中，性能不会有明显损失。
4. 两个client的功能差不多，但是Sarama比optiopay复杂，使用起来稍微麻烦一些。
5. 对于Producer性能，optiopay略优于Sarama
6. 对于Consumer性能，optiopay明显优于Sarama

## Reference
- [Kafka深度解析](http://www.jasongj.com/2015/01/02/Kafka%E6%B7%B1%E5%BA%A6%E8%A7%A3%E6%9E%90/)