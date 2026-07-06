# 💰 Midas Core – JPMorgan Chase Software Engineering Virtual Experience

![Java](https://img.shields.io/badge/Java-17-red)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen)
![Apache Kafka](https://img.shields.io/badge/Apache-Kafka-black)
![H2 Database](https://img.shields.io/badge/Database-H2-blue)
![Maven](https://img.shields.io/badge/Build-Maven-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## 📖 Overview

**Midas Core** is a backend banking application developed as part of the **JPMorgan Chase Software Engineering Virtual Experience Program** on **Forage**.

The project demonstrates enterprise backend development concepts using **Spring Boot**, **Apache Kafka**, **Spring Data JPA**, and **H2 Database**. It simulates processing financial transactions between users while following business validation rules and persisting data reliably.

---

## 🚀 Features

- ✅ Spring Boot backend application
- ✅ Apache Kafka message integration
- ✅ Asynchronous transaction processing
- ✅ JSON serialization/deserialization
- ✅ H2 in-memory database integration
- ✅ Spring Data JPA
- ✅ User balance validation
- ✅ Transaction persistence
- ✅ Maven project structure
- ✅ Automated JUnit testing
- ✅ Enterprise-style architecture

---

## 🛠️ Tech Stack

| Technology | Version |
|------------|----------|
| Java | 17 |
| Spring Boot | 3.2.5 |
| Apache Kafka | Spring Kafka |
| Spring Data JPA | Latest |
| H2 Database | In-Memory |
| Maven | Latest |
| JUnit | 5 |

---

## 📂 Project Structure

```
src
├── main
│   ├── java
│   │   └── com.jpmc.midascore
│   │       ├── component
│   │       ├── config
│   │       ├── entity
│   │       ├── foundation
│   │       ├── repository
│   │       └── MidasCoreApplication.java
│   └── resources
│
└── test
    ├── java
    └── resources
```

---

## 📋 Tasks Completed

### ✅ Task 1 – Project Setup

- Configured local development environment
- Built project successfully
- Executed project setup verification

---

### ✅ Task 2 – Kafka Integration

- Implemented Kafka Listener
- Consumed messages from configured Kafka topic
- Deserialized JSON messages into Transaction objects
- Verified integration using embedded Kafka

---

### ✅ Task 3 – H2 Database Integration

- Integrated H2 Database
- Created JPA entities
- Persisted transactions
- Implemented transaction validation
- Updated sender and receiver balances

---

### ✅ Task 4

- Implemented additional business logic as part of the simulation.

---

### ✅ Task 5

- Completed the final integration and verification tests.
- Successfully executed all required automated tests.

---

## ⚙️ Getting Started

### Clone Repository

```bash
git clone https://github.com/lekhajreddy/forage-jpmc-midas.git
```

### Navigate

```bash
cd forage-jpmc-midas
```

### Build

```bash
mvn clean install
```

### Run

```bash
mvn spring-boot:run
```

---

## 🧪 Running Tests

Run all tests

```bash
mvn test
```

Run a specific task

```bash
mvn -Dtest=TaskOneTests test
```

```bash
mvn -Dtest=TaskTwoTests test
```

```bash
mvn -Dtest=TaskThreeTests test
```

```bash
mvn -Dtest=TaskFourTests test
```

```bash
mvn -Dtest=TaskFiveTests test
```

---

## 🎯 Learning Outcomes

This project demonstrates practical experience with:

- Spring Boot
- Apache Kafka
- Event-driven architecture
- Message Queues
- Spring Data JPA
- RESTful Backend Development
- H2 Database
- Enterprise Software Development
- Maven Build System
- Unit Testing
- Financial Transaction Processing

---

## 📸 Screenshots

You can add screenshots of:

- Project Structure
- Successful Build
- Kafka Listener
- Test Execution
- GitHub Repository

---

## 👨‍💻 Author

**Lekhaj Reddy**

- GitHub: https://github.com/lekhajreddy

---

## 🙏 Acknowledgements

- JPMorgan Chase & Co.
- Forage
- Spring Boot
- Apache Kafka
- Spring Data JPA

---

## ⭐ Repository Support

If you found this project useful, consider giving it a ⭐ on GitHub.