# 🍽️ Recipe API - Spring Boot Application

A RESTful API built using Spring Boot that provides recipe data from a JSON file.

## 📌 Project Description

This project is a Spring Boot backend application that:

- Loads recipes from a JSON file
- Exposes REST endpoints to fetch recipe data
- Handles global exceptions properly
- Follows layered architecture (Controller, Service, etc.)

## 🛠️ Technologies Used

- Java 17
- Spring Boot 3.x
- Maven
- JSON
- IntelliJ IDEA

## 📂 Project Structure

```
recipeapi/
│── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com.example.recipeapi/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── exception/
│   │   │       └── RecipeapiApplication.java
│   │   └── resources/
│   │       ├── recipes.json
│   │       └── application.properties
│
│── pom.xml
│── README.md
```
## 🚀 How to Run the Application
- Open project
- Run `RecipeapiApplication.java`

## 🌐 API Endpoints

### 🔹 Get All Recipes
GET /recipes

### 🔹 Get Recipe by ID
GET /recipes/{id}

## 📄 JSON Data Source

Recipes are loaded from:
src/main/resources/recipes.json
``
## ❗ Exception Handling

The project uses a `GlobalExceptionHandler` to handle:

- Recipe not found
- Invalid input
- General server errors

## 🧪 Testing

You can test endpoints using:

- Postman
- Browser
