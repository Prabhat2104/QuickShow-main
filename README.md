## Event Seat Booking System (MERN)

Full‑stack MERN app for booking seats for events with safe concurrency.

### Features
- List events with availability (available = totalSeats - bookedSeats)
- Book seats atomically with Mongo transactions
- Cancel bookings and free seats atomically
- View user booking history

### Tech
- Backend: Node.js, Express, Mongoose (MongoDB)
- Frontend: React 18, React Router, Axios

### Prerequisites
- Node 18+
- MongoDB 4.4+ with a replica set (for transactions)

Replica set quick start (adjust paths; Windows use elevated shell):
```bash
mongod --replSet rs0 --dbpath /path/to/db
mongo --eval "rs.initiate()"
```

### Environment
Copy `backend/.env.example` to `backend/.env` and edit as needed.

### Install & Run
```bash
npm install
cd frontend && npm install && cd ..
npm run dev
```
Backend: http://localhost:4000
Frontend: http://localhost:3000

### API
- GET `/api/events`
- POST `/api/bookings/book` body: `{ userId, eventId, seatsToBook }`
- DELETE `/api/bookings/:bookingId`
- GET `/api/bookings/user/:userId`

### Concurrency Model
Bookings and cancellations run in Mongo transactions. Booking flow:
1) Read `Event` in session
2) Ensure `bookedSeats + seatsToBook <= totalSeats`
3) `$inc` `bookedSeats` and create `Booking`
4) Commit; on conflict/insufficient seats, return 409

If transactions unavailable, you can adapt to a conditional `findOneAndUpdate` with `$expr` and `$inc`, but replica set is recommended.


