# Quiz Microservices Application

A microservices-based **Quiz Application** built with **Spring Boot**, **PostgreSQL**, **Eureka Service Registry**, and an **API Gateway**.  
This project demonstrates a modular and scalable distributed system using **Spring Cloud Netflix**.

---

## 🚀 Features

- **Quiz Service (`quiz-service`)**
  - Create a quiz from a category and number of questions
  - Retrieve quiz questions by quiz ID
  - Submit quiz responses and get the score

- **Question Service (`question-service`)**
  - Manage quiz questions (CRUD operations)
  - Fetch questions by category
  - Generate random questions for a quiz
  - Evaluate answers and calculate score

- **Service Registry (`service-registry`)**
  - Eureka server for service discovery

- **API Gateway (`api-gateway`)**
  - Routes client requests to the appropriate microservice
  - Acts as a single entry point

---

## 🛠️ Tech Stack

- **Java 17**  
- **Spring Boot 3.x**  
- **Spring Cloud Netflix (Eureka, Gateway, Feign)**  
- **PostgreSQL**  
- **Maven**  

---

## 📂 Project Structure
quiz-app/
├── api-gateway/ # API Gateway for routing
├── quiz-service/ # Manages quizzes
├── question-service/ # Manages questions
└── service-registry/ # Eureka service registry
