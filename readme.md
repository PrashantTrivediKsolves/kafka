# Kafka Local Setup with Node.js

## **Prerequisites**

- [Node.js](https://nodejs.org/) (v14 or later)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Kafka & Zookeeper running locally using Docker or Docker Compose

---

## **1. Start Kafka and Zookeeper**

### **Option 1: Using Docker Commands**

```powershell
# Start Zookeeper
docker run -d --name zookeeper `
-p 2181:2181 `
zookeeper

# Start Kafka
docker run -d --name kafka `
-p 9092:9092 `
-e KAFKA_ZOOKEEPER_CONNECT=localhost:2181 `
-e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 `
-e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 `
confluentinc/cp-kafka




```

## Option 2: Using Docker Compose (Recommended)

## Create a docker-compose.yml file:

version: '3'
services:
zookeeper:
image: zookeeper
ports: - "2181:2181"
kafka:
image: confluentinc/cp-kafka
ports: - "9092:9092"
environment:
KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

Then run:

docker-compose up -d

2. ## Install Dependencies

Install required Node.js packages:

npm install

3. ## Run Consumers

You can run multiple consumers in different groups:

## node consumer.js <GROUP_NAME>

node consumer.js group1
node consumer.js group2

4. ### Run Producer

### Start the producer:

Enter messages in the terminal:

> tony south
> tony north
