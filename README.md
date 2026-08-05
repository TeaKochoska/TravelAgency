# Travel Agency Management System

A full-stack Travel Agency Management System that allows users to browse travel destinations, create bookings, and manage their reservations through a modern web interface. The project consists of a Vue.js frontend and a Django REST backend that communicate through REST APIs.


# Project Overview

The Travel Agency Management System is designed to simplify the process of exploring travel destinations and making reservations online.

Users can:

- Browse available travel destinations
- View detailed destination information
- Book trips
- Register and log into their accounts
- View their booking history
- Manage their reservations

The application follows a client-server architecture where the frontend communicates with the backend through RESTful APIs.


# Project Structure

```
TravelAgency/
│
├── travel-agency-frontend/      # Vue.js Frontend
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── router/
│   │   ├── stores/
│   │   ├── views/
│   │   └── main.ts
│   └── package.json
│
├── travel-agency-backend/       # Django Backend
│   ├── bookings/
│   ├── destinations/
│   ├── users/
│   ├── config/
│   ├── manage.py
│   └── requirements.txt
│
└── README.md
```


# Technologies Used

## Frontend

- Vue 3
- TypeScript
- Vite
- Vue Router
- Pinia
- Tailwind CSS
- Vue I18n
- Vue Datepicker

## Backend

- Python
- Django
- Django REST Framework
- SQLite (development database)
- REST API


# Features

### Authentication

- User Registration
- User Login
- User Authentication

### Destinations

- Browse all travel destinations
- View destination details
- Destination information

### Booking System

- Book a travel destination
- Select departure date
- Select return date
- Store booking information
- View personal bookings

### User Dashboard

- My Bookings page
- Booking history
- Reservation management

### Contact

- Contact page
- Agency information


# Installation

## Clone the repository

```bash
git clone <repository-url>
```

## Backend

```bash
cd travel-agency-backend

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

python manage.py migrate

python manage.py runserver
```

Backend runs on:

```
http://127.0.0.1:8000/
```

## Frontend

```bash
cd travel-agency-frontend

npm install

npm run dev
```

Frontend runs on:

```
http://localhost:5173/
```
