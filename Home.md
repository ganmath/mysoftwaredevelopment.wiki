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

