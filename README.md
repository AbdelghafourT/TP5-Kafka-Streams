# 🚀 Big Data : Stream Processing with Kafka Streams

## 📋 Project Overview

This project is part of a Big Data practical work focused on **real-time stream processing using Apache Kafka Streams**.

The objective is to process continuous data streams, apply transformations on events, and build real-time processing workflows using the Kafka ecosystem.

Kafka Streams allows applications to consume, process, and produce data streams directly from Kafka topics. :contentReference[oaicite:1]{index=1}

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Apache Kafka | Distributed event streaming platform |
| Kafka Streams | Real-time stream processing |
| Java / Python | Application development |
| Docker | Environment deployment |
| Kafka Topics | Data exchange |

---

# 🎯 Objectives

This project demonstrates:

- Real-time data stream processing
- Kafka producer and consumer concepts
- Stream transformations
- Event processing workflows
- Data flow management

---

# ✅ Prerequisites

Required tools:

- Java
- Apache Kafka
- Docker
- Docker Compose

Check installation:

```bash
java -version
kafka-topics.sh --version
docker --version
⚙️ Installation

Clone repository:

git clone https://github.com/M0iem/TP5-Kafka-Streams.git

Move into project:

cd TP5-Kafka-Streams
▶️ Start Kafka Environment

Start services:

docker compose up -d

Check containers:

docker ps
🔄 Kafka Stream Workflow

Architecture:

Producer
    |
    v
Kafka Topic
    |
    v
Kafka Streams Application
    |
    v
Processed Output Topic
▶️ Execute Application

Run the streaming application:

python application.py

or:

java -jar application.jar
📊 Stream Processing Operations

The application performs:

Reading events from Kafka topics
Processing incoming messages
Applying transformations
Sending processed results
🛑 Stop Environment

Stop Kafka services:

docker compose down
📚 Concepts Covered

✅ Event streaming
✅ Kafka Topics
✅ Producers and Consumers
✅ Stream processing
✅ Real-time data pipelines

👤 Author

Meriem