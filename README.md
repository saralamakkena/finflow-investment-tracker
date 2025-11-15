# FinFlow – Investment Tracker

FinFlow is a full-stack investment tracking platform that helps users manage portfolios, transactions, and analytics using a microservices architecture.

## 🔧 Tech Stack

- **Backend:** Java 17, Spring Boot, Spring Cloud, Spring Security, JPA/Hibernate
- **Frontend:** React, React Router, Axios, Context API/Redux
- **Database:** PostgreSQL/MySQL
- **Messaging:** Apache Kafka
- **Auth:** JWT-based authentication
- **DevOps:** Docker, Docker Compose
- **Cloud:** AWS EC2, AWS RDS, AWS S3 (optional)

---

## 🏗 Architecture

- `user-service`: handles user registration, login, JWT issue/validation
- `portfolio-service`: manages portfolios, holdings & allocations
- `transaction-service`: records buy/sell orders & cash flows
- Kafka topics for event-based updates
- React frontend calls an API gateway / backend endpoints

---

## 📂 Project Structure

finflow-investment-tracker/
├── backend/
│   ├── user-service/
│   ├── portfolio-service/
│   ├── transaction-service/
│   ├── api-gateway/ (optional)
│   ├── config-server/ (optional)
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── services/
│   └── package.json
├── infra/
│   ├── docker-compose.yml
│   └── kafka/
└── README.md
