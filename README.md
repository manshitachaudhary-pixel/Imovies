# IMovies

An online cinema ticket-booking platform built with **Express.js** and **MongoDB** that lets users browse movies, select showtimes, and reserve seats with real-time availability tracking.

## Features

- **Movie Catalog & Showtimes:** Browse active releases, filter by genre or format, and view upcoming showtimes.
- **Real-Time Seat Availability:** Track open, temporarily held, and booked seats per showtime to prevent double bookings.
- **Secure Authentication:** User registration, login, and role-based access control (customer vs. admin).
- **Booking Management:** Reserve seats, view booking history, and cancel eligible tickets.
- **Personalized Experience:** Save preferences and manage watchlists or recent activity.

## Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Authentication:** JWT / secure cookies with password hashing (`bcrypt` or `argon2`)

## Getting Started

### Prerequisites

- Node.js (LTS)
- MongoDB (local instance or MongoDB Atlas)
- npm

### Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/imovies.git
   cd imovies
