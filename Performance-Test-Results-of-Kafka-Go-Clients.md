# Performance Test Results of Kafka Go Clients

## Kafka Go Clients

官方推荐的Go Cliens：[Kafka Go Clients](https://cwiki.apache.org/confluence/display/KAFKA/Clients#Clients-Go(AKAgolang))

## 整体比较

四种Partition策略:

- **Round Robin**：
- **Random**：
- **Hash**：通过对message key hash来获得partition。optiopay的message key必须非nil；sarama在message为nil时，等价于random。
- **Manually**：指定partition

Offset顺序:

- **Oldest**：可以消费consumer连接之前message
- **newest**：只消费consumer连接之后产生的message