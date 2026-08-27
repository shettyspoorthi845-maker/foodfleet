# FoodFleet — Restaurant & Food Delivery Management System

A full-stack food delivery platform (Zomato/Swiggy-style) built with **React + Spring Boot + MySQL**.
Three roles — **Restaurant**, **Customer**, **Delivery Driver** — coordinate through a shared order pipeline:

```
PLACED → CONFIRMED → PREPARING → OUT_FOR_DELIVERY → DELIVERED
```

## Project structure

```
foodfleet/
├── backend/   Spring Boot 3 API (Java 17, Maven, MySQL via JPA/Hibernate)
└── frontend/  React 18 app (Vite, React Router, Axios)
```

## 1. Backend setup

**Requirements:** Java 17+, Maven, MySQL running locally.

1. Create the database (or let Hibernate auto-create it):
   ```sql
   CREATE DATABASE foodfleet;
   ```
2. Edit `backend/src/main/resources/application.properties` — set your MySQL
   `username` / `password`.
3. Run it:
   ```bash
   cd backend
   mvn spring-boot:run
   ```
   The API starts on **http://localhost:8080**. Tables are created automatically
   (`spring.jpa.hibernate.ddl-auto=update`).

## 2. Frontend setup

**Requirements:** Node.js 18+.

```bash
cd frontend
npm install
npm run dev
```

The app runs on **http://localhost:5173** and talks to the backend at
`http://localhost:8080/api` (see `src/api/client.js`).

## How the pieces fit together

- **entity/** — `User`, `MenuItem`, `FoodOrder`, `OrderItem`, `Delivery` — the relational
  data model (a `FoodOrder` has many `OrderItem`s, each pointing at a `MenuItem`;
  a `Delivery` links one `FoodOrder` to one driver `User`).
- **service/** — business rules live here, not in controllers:
  - `OrderService` enforces the status pipeline (`PLACED → CONFIRMED → ... → DELIVERED`),
    computes order totals from menu prices at the time of ordering, and auto-creates
    a `Delivery` record once a restaurant marks an order `OUT_FOR_DELIVERY`.
  - `DeliveryService` enforces the driver-side pipeline (`ASSIGNED → PICKED_UP → ON_THE_WAY → DELIVERED`)
    and marks the parent order `DELIVERED` when the delivery completes.
  - `MenuService` / `UserService` handle menu CRUD and register/login.
- **controller/** — thin REST layer matching the endpoint table below.
- **frontend/src/pages/** — one page per user-facing screen; `App.jsx` routes each
  logged-in role to its home screen and guards role-specific routes.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/user/register` | Register user |
| POST | `/api/user/login` | Login user |
| POST | `/api/restaurant/menu-item` | Add menu item (RESTAURANT) |
| GET | `/api/restaurant/menu?restaurantId=` | View my menu |
| GET | `/api/restaurant/orders?restaurantId=` | View incoming orders |
| PUT | `/api/restaurant/order/{orderId}?status=` | Update order status |
| GET | `/api/customer/restaurants` | Browse restaurants |
| GET | `/api/customer/menu?restaurantId=` | View restaurant menu |
| POST | `/api/customer/order` | Place food order |
| GET | `/api/customer/orders?customerId=` | Track my orders |
| PUT | `/api/customer/order/{orderId}/rating` | Rate a delivered order |
| GET | `/api/driver/deliveries?driverId=` | View assigned deliveries |
| PUT | `/api/driver/delivery/{id}/claim?driverId=` | Claim an unassigned delivery |
| PUT | `/api/driver/delivery/{id}?status=` | Update delivery status |

## Notes for a college submission

- Passwords are stored in plain text and login is compared directly — fine for a
  class project, but call out in your writeup that a real system would hash
  passwords (e.g. with BCrypt) and use proper session/JWT auth instead of just
  returning the user object.
- Status transitions are enforced server-side (`OrderService`/`DeliveryService`)
  so you can't skip steps (e.g. jump straight from `PLACED` to `DELIVERED`) even
  if someone calls the API directly.
- The frontend polls `/customer/orders` every 8 seconds on the tracking page to
  simulate "live" updates without needing WebSockets.
