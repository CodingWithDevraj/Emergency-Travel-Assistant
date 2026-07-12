````markdown
<div align="center">

# 🌍 Emergency Travel Assistant

### Intelligent Travel Planning Platform Powered by Spring Boot & Real-Time APIs

![Java](https://img.shields.io/badge/Java-21-red)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen)
![React](https://img.shields.io/badge/React-18-61DAFB)
![MySQL](https://img.shields.io/badge/MySQL-8-blue)
![JWT](https://img.shields.io/badge/Security-JWT-success)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED)
![REST API](https://img.shields.io/badge/API-REST-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

### **One Platform. Multiple Travel Services. Smarter Decisions.**

*A production-grade full-stack travel intelligence platform that aggregates multiple third-party APIs into a unified experience, enabling travelers to make safer, faster, and more informed travel decisions.*

</div>

---

# 📖 Overview

Planning a trip often requires switching between multiple applications:

- Google Maps for navigation
- Weather applications for forecasts
- Currency converter websites
- Emergency service search
- Local travel information

This fragmented workflow wastes time and increases the chances of missing critical travel information.

**Emergency Travel Assistant** solves this problem by integrating multiple external REST APIs into a single intelligent platform.

Users simply enter their destination, and the application automatically retrieves:

- 🗺 Best travel route
- 🌤 Current weather conditions
- 🌧 Weather forecast
- 💱 Live currency exchange rates
- 🚑 Nearby emergency services
- 📍 Destination insights
- 💰 Estimated travel budget

Instead of opening multiple apps, travelers receive everything they need from one dashboard.

---

# 🎯 Problem Statement

Modern travelers depend on several applications to plan a journey.

For example, someone traveling from **Delhi to Kathmandu** typically needs to:

- Open Google Maps
- Check weather
- Search exchange rates
- Find nearby hospitals
- Estimate expenses

Switching between these applications is inconvenient, time-consuming, and inefficient during emergencies.

Emergency Travel Assistant centralizes this information into one seamless platform.

---

# ✨ Key Features

## 🌍 Destination Search

- Search any destination worldwide
- City autocomplete
- Country information
- Time zone
- Coordinates

---

## 🗺 Route Planning

- Source & destination
- Distance calculation
- Estimated travel time
- Alternative routes
- Driving directions

---

## 🌤 Weather Intelligence

- Current weather
- Hourly forecast
- 7-Day forecast
- Humidity
- Wind speed
- UV Index
- Air pressure
- Sunrise/Sunset
- Weather alerts

---

## 💱 Currency Converter

- Live exchange rates
- Multiple currencies
- Travel expense estimation
- Currency history
- Favorite currencies

---

## 🚑 Emergency Services

Locate nearby:

- Hospitals
- Police Stations
- Pharmacies
- Petrol Pumps
- Hotels
- ATMs

---

## 📊 Smart Travel Dashboard

A single dashboard displaying:

- Weather
- Route
- Distance
- Currency
- Budget
- Emergency locations
- Travel summary

---

## ❤️ Favorite Trips

- Save destinations
- Travel history
- Recently searched locations
- Favorite routes

---

## 🔔 Smart Notifications

Receive alerts for:

- Heavy rain
- Storms
- Currency fluctuations
- Travel reminders

---

# 🏗 System Architecture

```
                    React Frontend
                           │
                           │ REST API
                           ▼
                Spring Boot Backend
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
 Google Maps API    OpenWeather API   Exchange Rate API
        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
                 Travel Aggregation Service
                           │
                           ▼
                       MySQL Database
```

---

# 🚀 Tech Stack

## Backend

- Java 21
- Spring Boot 3
- Spring Security
- Spring Data JPA
- Hibernate
- JWT Authentication
- Maven
- Lombok
- Bean Validation
- Swagger / OpenAPI

---

## Frontend

- React.js
- React Router
- Axios
- Material UI

---

## Database

- MySQL

---

## External APIs

| API | Purpose |
|------|----------|
| Google Maps API | Navigation & Distance |
| OpenWeather API | Live Weather & Forecast |
| ExchangeRate API | Currency Conversion |

---

## DevOps

- Docker
- Docker Compose
- GitHub Actions

---

# 📂 Project Structure

```
Emergency-Travel-Assistant/

├── backend
│   ├── controller
│   ├── service
│   ├── repository
│   ├── security
│   ├── dto
│   ├── entity
│   ├── config
│   ├── exception
│   ├── external
│   │      ├── maps
│   │      ├── weather
│   │      └── currency
│   └── util
│
├── frontend
│
├── docker
│
├── docs
│
└── README.md
```

---

# 🔄 Application Workflow

```
User enters destination

        │

        ▼

Spring Boot receives request

        │

        ▼

Parallel API Calls

 ├── Google Maps API
 ├── OpenWeather API
 └── Exchange Rate API

        │

        ▼

Aggregate Responses

        │

        ▼

Generate Travel Dashboard

        │

        ▼

Return Unified JSON Response
```

---

# 🔐 Authentication

- JWT Authentication
- Refresh Token
- Role-Based Authorization
- BCrypt Password Encryption
- Spring Security
- Secure REST APIs

---

# 📡 REST API Endpoints

## Authentication

```
POST /api/v1/auth/register

POST /api/v1/auth/login

POST /api/v1/auth/refresh
```

---

## Travel

```
GET /api/v1/travel/search

GET /api/v1/travel/route

GET /api/v1/travel/weather

GET /api/v1/travel/currency

GET /api/v1/travel/dashboard
```

---

## User

```
GET /api/v1/users/profile

PUT /api/v1/users/profile
```

---

## Favorites

```
POST /api/v1/favorites

GET /api/v1/favorites

DELETE /api/v1/favorites/{id}
```

---

# 📊 Database Design

```
Users

Trips

FavoriteDestinations

SearchHistory

CurrencyHistory

WeatherCache
```

---

# ⚡ Performance Optimizations

- Response caching using Redis
- Parallel API calls with CompletableFuture
- Connection pooling
- Global exception handling
- API timeout handling
- Rate limiting
- DTO-based responses

---

# 🛡 Security Features

- JWT Authentication
- Refresh Tokens
- BCrypt Password Encryption
- Input Validation
- Global Exception Handler
- CORS Configuration
- SQL Injection Protection
- XSS Protection

---

# 🌟 Future Enhancements

- AI Travel Recommendations
- Hotel Booking Integration
- Flight Search Integration
- Visa Requirement Checker
- Offline Maps
- SOS Emergency Sharing
- Public Transport API
- AI Chatbot
- Travel Expense Analytics
- Multi-language Support

---

# 📚 What You'll Learn

- Enterprise Spring Boot Development
- REST API Design
- Third-Party API Integration
- JWT Authentication
- Layered Architecture
- Exception Handling
- DTO Mapping
- API Aggregation Pattern
- Docker Deployment
- Secure Backend Development
- Clean Code Practices
- Production-Level Project Structure

---

# 💡 Why This Project?

Unlike traditional travel applications that focus on a single service, **Emergency Travel Assistant** acts as an **API Aggregation Platform**, combining navigation, weather intelligence, and currency conversion into a unified travel experience.

The project demonstrates real-world backend engineering concepts such as:

- External REST API orchestration
- Service aggregation
- Secure authentication
- Layered architecture
- Scalable Spring Boot design
- Production-ready coding practices

It is specifically designed to showcase the skills expected from Java Backend Engineers in product-based companies and serves as an excellent portfolio project for fresh graduates and software engineering interviews.

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

**Built with ❤️ using Java, Spring Boot, React & Real-Time REST APIs**

</div>
````

**One suggestion:** To make this project truly **FAANG-level and unique**, don't stop at just three APIs. Add:

* Google Maps API (routing)
* OpenWeather API (weather)
* ExchangeRate API (currency)
* Google Places API (nearby hospitals, ATMs, fuel stations)
* Travel Advisory API (government travel advisories)
* Time Zone API

Using **5–6 external APIs** with asynchronous calls (`CompletableFuture` or `WebClient`) and response aggregation will make the project significantly stronger and more impressive than a standard CRUD application.
