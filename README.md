# Hotel Reservation System

A simple **Hotel Reservation System** developed with Python using Object-Oriented Programming (OOP) principles. The application allows users to check hotel availability, validate credit card information, authenticate payments, and complete hotel reservations.

## ✨ Features

- **Hotel Availability:** Check whether a hotel is available for reservation.
- **Hotel Booking:** Update hotel availability after a successful reservation.
- **Credit Card Validation:** Verify credit card details using stored card information.
- **Secure Authentication:** Authenticate credit card transactions using a password.
- **Reservation Ticket:** Generate a reservation confirmation containing the customer's name and hotel details.
- **CSV Data Management:** Store and manage hotel and credit card information using CSV files.

## 🛠️ Technologies Used

- Python 3
- Pandas
- CSV File Handling
- Object-Oriented Programming (OOP)

## 📂 Project Structure

```text
Hotel-Reservation-System/
│
├── main.py
├── hotels.csv
├── cards.csv
├── card_security.csv
└── README.md
```

| File | Description |
|---|---|
| `main.py` | Main application and class definitions |
| `hotels.csv` | Hotel information and availability |
| `cards.csv` | Credit card validation data |
| `card_security.csv` | Credit card authentication data |
| `README.md` | Project documentation |

## 🧩 OOP Concepts

This project demonstrates several fundamental Object-Oriented Programming concepts:

### 1. Classes and Objects
- `Hotel`: Manages hotel information, availability, and booking operations.
- `ReservationTicket`: Generates reservation confirmation messages.
- `CreditCard`: Validates credit card information.
- `SecureCreditCard`: Extends the CreditCard class with an additional authentication method.

### 2. Inheritance

The `SecureCreditCard` class inherits from `CreditCard`, reusing its validation functionality while introducing an additional security authentication method.

### 3. Encapsulation

The application organizes related data and operations into separate classes, making the code easier to understand and maintain.

## ⚙️ Installation and Usage

### Prerequisites

Make sure Python 3 is installed on your computer.

Install the required library:

```bash
pip install pandas
```

### Run the Application

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd Hotel-Reservation-System
```

3. Run the application:

```bash
python main.py
```

4. Enter the hotel ID when prompted.

5. If the hotel is available, the application will validate the payment information and authenticate the transaction.

6. After successful authentication, enter your name to generate your reservation ticket.

## 🔄 Reservation Workflow

1. User enters a hotel ID.
2. The system checks hotel availability.
3. Credit card information is validated.
4. The cardholder is authenticated using a password.
5. Hotel availability is updated.
6. A reservation confirmation ticket is generated.

## 📚 Learning Objectives

This project was developed to practice and strengthen my understanding of:

- Object-Oriented Programming in Python
- Class inheritance and object creation
- Data manipulation with Pandas
- Reading and writing CSV files
- Conditional statements and application logic
- Basic payment validation and authentication workflows

## 🚀 Future Improvements

- Add a graphical user interface (GUI).
- Implement a database instead of CSV files.
- Add customer registration and login functionality.
- Improve payment security.
- Allow users to cancel or modify reservations.
- Add hotel search and filtering functionality.

