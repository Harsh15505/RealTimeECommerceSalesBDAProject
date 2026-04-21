# Big Data Analytics Project: Viva Study Guide

This document is your **ultimate cheat sheet** for your viva tomorrow. It explains exactly what your project is, the deep theory behind the technologies you used, the model testing phase, and how to answer the questions your professor is likely to ask.

---

## 1. The "Elevator Pitch" (What is this project?)

**If the professor asks "Explain your project", say:**
> *"My project is a Real-Time E-Commerce Sales Forecasting pipeline. Instead of training a machine learning model on static historical data, I built a Big Data streaming architecture. It simulates live orders coming into an e-commerce platform using **Apache Kafka**, instantly processes those orders in real-time using **Apache Spark Streaming**, and continuously trains a **Linear Regression** model on the fly to predict the expected sales revenue per customer."*

---

## 2. Core Technologies & Theoretical Background

The core concept of your project is moving data smoothly from point A (a csv file acting as an e-commerce backend), through a message broker (Kafka), into a processor (Spark), and generating visual output.

### A. Apache Kafka (Data Ingestion)
**Theory:** Kafka is a distributed event-streaming platform. It is designed to handle trillions of events a day. In traditional databases, if you flood them with thousands of random requests per second, they crash. Kafka solves this by acting as an ultra-fast, fault-tolerant shock absorber. 
**Key Kafka Concepts to know:**
- **Producer:** The script generating data (`kafka_producer.py`).
- **Consumer:** The script reading the data (`spark_consumer_v3.py`).
- **Broker:** The actual Kafka server holding the data (your `localhost:9092`).
- **Topic:** A category or folder where messages are stored (in your case, the topic is named `deneme2`).

**Your Implementation:** Your producer reads `data.csv` row-by-row and sends each row as a JSON message to your Kafka topic, perfectly simulating live e-commerce orders hitting a server.

### B. Apache Spark (Stream Processing)
**Theory:** Apache Spark is a unified engine for large-scale distributed data processing. It is famously almost **100x faster than Hadoop MapReduce** because Spark performs computations *in-memory* (RAM) rather than constantly reading/writing to hard drives. 
**Key Spark Concepts to know:**
- **Structured Streaming:** Spark's engine that handles infinite streams of continuous data.
- **Micro-batching:** Instead of processing one single row at a time (too slow), Spark waits a fraction of a second, scoops up all the rows that just arrived into a mini-dataset ("micro-batch"), and processes them simultaneously.

**Your Implementation:** Spark connects to the Kafka topic, scoops up the JSON orders, structures them, and runs Machine Learning analysis on them in real-time.

---

## 3. Offline Model Testing (Why Linear Regression?)

Before finalizing the streaming pipeline, you didn't just guess which Machine Learning model to use; you did scientific testing!

**The `Model_Test.py` Phase:**
You wrote an offline Python script using `scikit-learn` to test multiple regression algorithms against a sample of your dataset to see which performed best for your scenario.

The algorithms tested were:
1. **Linear Regression**
2. **Decision Tree Regressor**
3. **Random Forest Regressor**
4. **Gradient Boosting Regressor** (which you even hyper-parameter tuned using `GridSearchCV`)

**The Conclusion:**
In a real-time streaming Big Data environment, memory efficiency and computation speed are critical. Complex ensemble models (like Random Forests) take a long time to train and are very heavy to update continuously on the fly. 
**Linear Regression** was ultimately chosen because:
1. It is incredibly computationally lightweight, making it perfect for rapid re-training every few seconds.
2. It provided a highly predictable and balanced Mean Squared Error (MSE) during your offline testing without taking astronomical amounts of time to calculate.

---

## 4. The Streaming Machine Learning Pipeline

**What is the model predicting? (The Target Variable)**
It is predicting `Sales_per_customer` (how much money a given transaction will generate).

**What data does it use to predict this? (The Features)**
Your `VectorAssembler` takes 6 specific columns to guess the sales:
1. `Days_for_shipping_real`
2. `Days_for_shipment_scheduled`
3. `Benefit_per_order`
4. `Order_Item_Quantity`
5. `Order_Item_Discount`
6. `Product_Price`

**How is the model evaluated?**
Every time a prediction is made, your code calculates the percentage error between Spark's prediction and the actual sale amount. If the error is less than **15%**, it colors the point Orange on your output graphs. If it's worse, it colors it Blue. Over time, as Spark "retrains" the model every 10 batches on live data, you see more Orange points and fewer Blue points (indicating the model is getting smarter).

---

## 5. Potential Viva Questions & Answers

**Q: Why did you use Kafka instead of just reading the CSV directly into Spark?**
**A:** "In a real-world Big Data production environment, massive datasets don't sit in static, local CSV files. Data streams in randomly from thousands of web servers and microservices. I built a pipeline using Kafka to properly simulate this real-world, decoupled architecture where data flows continuously."

**Q: Why is Spark primarily run in-memory?**
**A:** "Because disk I/O (reading and writing to hard drives) is incredibly slow. By keeping the working data in RAM (in-memory), Spark can perform iterative machine learning computations orders of magnitude faster than older frameworks like Hadoop MapReduce."

**Q: What is a "Micro-batch", and why use it?**
**A:** "A micro-batch is how Spark Streaming achieves near-real-time processing. Instead of inefficiently processing one single row at a time, Spark waits a tiny fraction of a second, scoops up whatever rows arrived in the Kafka queue, and processes them as a mini-dataset block."

**Q: How did you select Linear Regression?**
**A:** "I conducted offline A/B testing using Scikit-Learn (`Model_Test.py`). I evaluated Linear Regression, Random Forests, Decision Trees, and Gradient Boosting using Mean Squared Error metrics. Linear Regression was selected because streaming data requires rapid, lightweight continuous retraining, and complex tree-based models are often too heavy for instant real-time streaming updates without massive server clusters."

**Q: What is the `VectorAssembler` doing in your PySpark code?**
**A:** "Machine Learning algorithms in PySpark cannot accept 6 different standard columns of data as input. They require a single column that contains an Array (or Vector) of all the numeric features. `VectorAssembler` simply squashes my 6 metrics into a single column called `features` so the ML model can digest them."
