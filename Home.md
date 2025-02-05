# **Healthcare Appointment Management System - Wiki**

## **Overview**
The **Healthcare Appointment Management System** is an open-source application built with **Spring Boot, Thymeleaf, Docker, and Kubernetes**. It allows patients to schedule appointments with doctors, receive notifications, and manage user authentication through role-based access control.

## **Features**
- **Appointment Scheduling**: Patients can book, reschedule, or cancel appointments with doctors.
- **Role-Based Authentication**: Secure access with roles like **Admin, Doctor, and Patient**.
- **Notifications & Reminders**: Automated notifications for upcoming appointments.
- **REST API & Documentation**: Well-documented APIs for easy integration.
- **Spring Boot Actuator**: Provides monitoring and system health checks.
- **Docker & Kubernetes Deployment**: Containerized and scalable infrastructure.

## **Technology Stack**
- **Backend**: Spring Boot, Spring Security, Spring Data JPA
- **Frontend**: Thymeleaf, Bootstrap
- **Database**: MySQL
- **Build Tool**: Gradle
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **Monitoring**: Spring Boot Actuator, Prometheus, Grafana

## **Installation Guide**

### **1. Prerequisites**
- **Java 17+**
- **Gradle**
- **MySQL**
- **Docker & Kubernetes (Optional)**

### **2. Clone the Repository**
```sh
 git clone https://github.com/cloudnativeplayground/healthcare-appointment-management-system.git
 cd healthcare-appointment-management-system
```

### **3. Configure Database**
Edit `src/main/resources/application.yml`:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/healthcare
    username: root
    password: yourpassword
  jpa:
    hibernate:
      ddl-auto: update
```

### **4. Build and Run the Application**
```sh
./gradlew clean build
java -jar build/libs/healthcare-appointment-system.jar
```

### **5. Running with Docker**
```sh
docker build -t healthcare-app .
docker run -p 8080:8080 healthcare-app
```

### **6. Deploying on Kubernetes**
```sh
kubectl apply -f deployment/k8s/
```

## **API Documentation**
The REST APIs are documented in **[[REST_API_Documentation.md](https://chatgpt.com/docs/REST_API_Documentation.md)](../docs/REST_API_Documentation.md)**.

## **Actuator Endpoints**
For system monitoring and diagnostics, refer to **[[Actuator_Endpoints.md](https://chatgpt.com/docs/Actuator_Endpoints.md)](../docs/Actuator_Endpoints.md)**.

## **Contributing**
We welcome contributions! Follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Commit your changes (`git commit -m "Add new feature"`).
4. Push the branch (`git push origin feature-branch`).
5. Submit a pull request.

## **License**
This project is licensed under the **GNU General Public License v3.0**. See **[[LICENSE](https://chatgpt.com/LICENSE)](../LICENSE)** for details.

## **Maintainer**
This project is maintained by **Aditya Pratap Bhuyan** ([[LinkedIn](https://linkedin.com/in/adityabhuyan)](https://linkedin.com/in/adityabhuyan)).