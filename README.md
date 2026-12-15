# Java Railway Management System

A console-based Railway Reservation & Management System built with Core Java. This application simulates everyday railway ticketing workflows—allowing passengers to search trains, book or cancel tickets, and check seat availability through a clean menu-driven terminal interface.

## Features

- **Train Schedule & Search:** Browse available trains by route, train number, and departure timings.
- **Ticket Booking:** Reserve seats across coach classes (e.g., Sleeper, AC 3-Tier, AC 2-Tier) with automatic fare calculation and unique PNR generation.
- **Ticket Cancellation:** Cancel existing bookings using a PNR number and automatically release seats back into the available pool.
- **PNR Status & Booking History:** Look up passenger details, coach/seat assignments, and current ticket status (`Confirmed` / `Waiting`).
- **Admin Controls (Optional):** Add new trains, update seat capacities, and view full passenger manifests.

## Tech Stack & Concepts Used

- **Language:** Java (JDK 17 or higher recommended)
- **Core Concepts:** Object-Oriented Programming (Encapsulation, Inheritance, Polymorphism, Abstraction)
- **Data Structures:** Java Collections Framework (`ArrayList`, `HashMap`) for managing trains, passengers, and bookings
- **Storage:** In-memory storage *(update to File I/O or JDBC/MySQL if applicable)*

## Project Structure

```text
Java-Railway-Management/
├── src/
│   ├── Main.java          # Entry point and interactive console menu
│   ├── Train.java         # Train model (train number, route, seats, fare)
│   ├── Passenger.java     # Passenger details model
│   └── RailwaySystem.java # Core booking, cancellation, and search logic
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- **Java Development Kit (JDK):** Version 17 or above installed on your system.
- Verify your installation by running:
  ```bash
  java -version
  ```

### Installation & Running Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/srisanthoshvj/Java-Railway-Management.git](https://github.com/srisanthoshvj/Java-Railway-Management.git)
   ```

2. **Navigate to the source directory:**
   ```bash
   cd Java-Railway-Management/src
   ```

3. **Compile the Java files:**
   ```bash
   javac *.java
   ```

4. **Run the application:**
   ```bash
   java Main
   ```
   *(Note: Replace `Main` with the exact name of your main class if different.)*

## Sample Console Output

```text
=========================================
   WELCOME TO RAILWAY MANAGEMENT SYSTEM
=========================================
1. View Available Trains
2. Book a Ticket
3. Check PNR Status
4. Cancel Ticket
5. Exit
-----------------------------------------
Enter your choice: 2

Enter Train Number: 12675
Enter Passenger Name: Arun Kumar
Enter Age: 26
Select Class (1. Sleeper | 2. AC): 2

-----------------------------------------
Booking Confirmed!
PNR Number : PNR849201
Train      : 12675 - Kovai Express
Passenger  : Arun Kumar (26)
Class      : AC | Seat: B2-14
Total Fare : ₹650.00
-----------------------------------------
```

## Future Enhancements

- [ ] Persist booking and train records using MySQL (JDBC) or file serialization.
- [ ] Add role-based login authentication for Admin and Passenger accounts.
- [ ] Export booked tickets as formatted `.txt` or `.pdf` receipts.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
