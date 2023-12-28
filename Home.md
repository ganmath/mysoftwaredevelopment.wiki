# Event-Driven Applications with AMQ Streams API and Java Code

## Step 1: Set Up a Kubernetes Cluster

If you don't have a Kubernetes cluster set up, you can use tools like Minikube, Kind, or Docker Desktop with Kubernetes enabled.

## Step 2: Install Strimzi Operator

```bash
kubectl apply -f https://github.com/strimzi/strimzi-kafka-operator/releases/download/0.26.0/strimzi-cluster-operator-0.26.0-kafka-2.8.0.yaml
kubectl apply -f https://github.com/strimzi/strimzi-kafka-operator/releases/download/0.26.0/strimzi-cluster-operator-0.26.0.yaml
```

## Step 3: Create a Kafka Cluster
Create a Kafka cluster definition (e.g., my-kafka-cluster.yaml):

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: my-kafka-cluster
spec:
  kafka:
    version: 2.8.0
    replicas: 3
    listeners:
      - name: plain
        port: 9092
        type: internal
        tls: true
      - name: tls
        port: 9093
        type: internal
        tls: true
    config:
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
    storage:
      type: ephemeral
  zookeeper:
    replicas: 3
    storage:
      type: ephemeral
```
Apply the Kafka cluster definition:

```bash
kubectl apply -f my-kafka-cluster.yaml
```

## Step 4: Create Kafka Topics

Create Kafka topics for your application. For example:

```bash
kubectl apply -f - <<EOF
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: my-topic
  labels:
    strimzi.io/cluster: my-kafka-cluster
spec:
  partitions: 3
  replicas: 3
  config:
    retention.ms: 7200000
EOF

```

## Step 5: Build Java Producer and Consumer Applications

Kafka Producer (Java)

```java

// Producer.java
import org.apache.kafka.clients.producer.*;
import java.util.Properties;

public class Producer {
    public static void main(String[] args) {
        Properties properties = new Properties();
        properties.put("bootstrap.servers", "my-kafka-cluster-kafka-bootstrap:9092");
        properties.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
        properties.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");

        Producer<String, String> producer = new KafkaProducer<>(properties);

        ProducerRecord<String, String> record = new ProducerRecord<>("my-topic", "key", "Hello, Kafka!");

        producer.send(record, (metadata, exception) -> {
            if (exception == null) {
                System.out.println("Produced record to topic " + metadata.topic());
            } else {
                exception.printStackTrace();
            }
        });

        producer.close();
    }
}

```

Kafka Consumer (Java)

```java

// Consumer.java
import org.apache.kafka.clients.consumer.*;
import org.apache.kafka.common.serialization.StringDeserializer;
import java.time.Duration;
import java.util.Collections;
import java.util.Properties;

public class Consumer {
    public static void main(String[] args) {
        Properties properties = new Properties();
        properties.put("bootstrap.servers", "my-kafka-cluster-kafka-bootstrap:9092");
        properties.put("group.id", "my-group");
        properties.put("key.deserializer", StringDeserializer.class.getName());
        properties.put("value.deserializer", StringDeserializer.class.getName());

        KafkaConsumer<String, String> consumer = new KafkaConsumer<>(properties);
        consumer.subscribe(Collections.singletonList("my-topic"));

        while (true) {
            ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
            records.forEach(record -> {
                System.out.println("Received record: " + record.value());
            });
        }
    }
}

```

## Step 6: Build Docker Images

Create Docker images for your Java applications. Create a Dockerfile for each application.

Producer Dockerfile

```Dockerfile

FROM openjdk:11-jre-slim
WORKDIR /app
COPY Producer.java /app
RUN javac Producer.java
CMD ["java", "Producer"]

```

```Dockerfile

FROM openjdk:11-jre-slim
WORKDIR /app
COPY Consumer.java /app
RUN javac Consumer.java
CMD ["java", "Consumer"]

```

Build the Docker images:

```bash 

docker build -t my-kafka-producer producer-directory
docker build -t my-kafka-consumer consumer-directory

```

## Step 7: Deploy Java Applications

Deploy the Java applications to Kubernetes. Create producer-deployment.yaml and consumer-deployment.yaml files for the Kubernetes Deployments.

producer-deployment.yaml

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-kafka-producer
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-kafka-producer
  template:
    metadata:
      labels:
        app: my-kafka-producer
    spec:
      containers:
      - name: my-kafka-producer
        image: my-kafka-producer

```

consumer-deployment.yaml

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-kafka-consumer
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-kafka-consumer
  template:
    metadata:
      labels:
        app: my-kafka-consumer
    spec:
      containers:
      - name: my-kafka-consumer

```





