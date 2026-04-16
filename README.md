# Courier Management System (Django + DRF)

## Project Overview

The Courier Management System is a backend application built using Django and Django REST Framework (DRF) to manage shipment operations, user roles, and tracking functionality.

The system implements role-based access control (Admin, Customer, Delivery Agent) and provides RESTful APIs for creating shipments, updating delivery status, and tracking shipment history.

This project follows a modular architecture to ensure scalability, maintainability, and real-world applicability.

---

## Features

### Authentication and Authorization

* JWT-based authentication
* Custom User model with roles:

  * Admin
  * Customer
  * Delivery Agent
* Role-based access control

---

### Shipment Management

* Create new shipments
* Auto-generate unique tracking ID (UUID)
* Update shipment status:

  * Created → In Transit → Out for Delivery → Delivered
* Enforced state transition validation to prevent invalid updates

---

### Tracking System

* Track shipment using tracking ID
* Maintain complete shipment history
* Store location-based tracking updates

---

### Additional Functionalities

* Filter shipments by status
* View shipment history logs
* Secure API endpoints with permissions
* Modular and scalable architecture

---

## Tech Stack

* Backend: Django, Django REST Framework
* Authentication: JWT (SimpleJWT)
* Database: SQLite (can be switched to PostgreSQL)
* Language: Python

---

## Project Structure

```id="g2p9lm"
courier_system/
│
├── apps/
│   ├── accounts/      # User authentication and roles
│   ├── shipments/     # Shipment creation and management
│   ├── tracking/      # Shipment tracking history
│   ├── common/        # Shared utilities
│
├── config/            # Project settings and routing
│
├── manage.py
├── requirements.txt
├── .env
```

---

## API Endpoints

### Authentication

* POST /api/auth/register/ → Register new user
* POST /api/auth/login/ → Login and receive JWT token

---

### Shipments

* POST /api/shipments/ → Create shipment
* GET /api/shipments/ → List all shipments
* GET /api/shipments/<id>/ → Retrieve shipment details
* PATCH /api/shipments/<id>/ → Update shipment status

---

### Tracking

* GET /api/track/<tracking_id>/ → Track shipment

---

## System Workflow

1. User logs in and receives a JWT token
2. Customer creates a shipment
3. System generates a unique tracking ID
4. Admin or Agent updates shipment status
5. Each update creates a tracking event
6. User tracks shipment using the tracking ID

---

## Setup Instructions

### 1. Clone the repository

```id="bxyh5u"
git clone https://github.com/your-username/courier-management-system.git
cd courier-management-system
```

---

### 2. Create a virtual environment

```id="8qj2pj"
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3. Install dependencies

```id="1e6c3j"
pip install -r requirements.txt
```

---

### 4. Configure environment variables

Create a .env file in the root directory:

```id="g98o7h"
SECRET_KEY=your_secret_key
DEBUG=True
```

---

### 5. Apply migrations


python manage.py makemigrations
python manage.py migrate




### 6. Run the development server
python manage.py runserver
### 7. Access the API

http://127.0.0.1:8000/api/
## Key Design Decisions

* Custom User Model for flexible role-based system
* Modular app structure for scalability and maintainability
* State transition validation to enforce business rules
* Separate tracking model for normalized and scalable data handling

---

## Future Improvements

* Docker-based deployment
* Redis caching for tracking APIs
* Celery for background task processing
* PostgreSQL integration
* API documentation using Swagger or Redoc


## Author

G.Satish


## Summary

This project demonstrates backend system design, REST API development, authentication and authorization, and real-world business logic implementation.
