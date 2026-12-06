# ER Diagram Workshop – Submission


## NAME:HEMAVARSHINI A

## REG NO: 21225040127

## DATE: 6/12/2026

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

---

# Scenario A: City Fitness Club Management
<img width="1152" height="317" alt="Screenshot 2026-12-06 111338" src="https://github.com/user-attachments/assets/6216d89b-ce38-483e-b06b-c6827fa08652" />

## Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| MEMBER | Member_ID (PK), Name, Membership_Type, Start_Date | Stores member details |
| TRAINER | Trainer_ID (PK), Trainer_Name, Specialization, Phone | Stores trainer details |
| PROGRAM | Program_ID (PK), Program_Name, Description, Duration | Stores fitness program details |
| SESSION | Session_ID (PK), Member_ID (FK), Trainer_ID (FK), Session_Date, Session_Time | Stores personal training sessions |
| ATTENDANCE | Attendance_ID (PK), Session_ID (FK), Member_ID (FK), Attendance_Status | Records attendance |
| PAYMENT | Payment_ID (PK), Member_ID (FK), Session_ID (FK), Amount, Payment_Date, Payment_Type | Tracks payments |
| MEMBER_PROGRAM | Member_ID (PK, FK), Program_ID (PK, FK), Join_Date | Connects members and programs |
| PROGRAM_TRAINER | Program_ID (PK, FK), Trainer_ID (PK, FK) | Connects programs and trainers |

## Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| MEMBER – MEMBER_PROGRAM | 1:M | MEMBER_PROGRAM – Total | A member can join multiple programs |
| PROGRAM – MEMBER_PROGRAM | 1:M | MEMBER_PROGRAM – Total | A program can have multiple members |
| PROGRAM – PROGRAM_TRAINER | 1:M | PROGRAM_TRAINER – Total | A program can have multiple trainers |
| TRAINER – PROGRAM_TRAINER | 1:M | PROGRAM_TRAINER – Total | A trainer can handle multiple programs |
| MEMBER – SESSION | 1:M | SESSION – Total | A member can book multiple sessions |
| TRAINER – SESSION | 1:M | SESSION – Total | A trainer can conduct multiple sessions |
| SESSION – ATTENDANCE | 1:1 | ATTENDANCE – Total | Attendance is recorded for sessions |
| MEMBER – PAYMENT | 1:M | PAYMENT – Total | A member can make multiple payments |

## Assumptions

1. Every member has a unique Member_ID.
2. A member can join multiple fitness programs.
3. Each personal training session is booked by one member and assigned to one trainer.
4. Payments can be made for memberships or personal training sessions.
5. Attendance is recorded for every scheduled session.

## ER Diagram

Add your Scenario A ER diagram image here.

---

# Scenario B: City Library Event & Book Lending System
<img width="1157" height="317" alt="Screenshot 2026-12-06 111406" src="https://github.com/user-attachments/assets/30326892-8909-40c9-ac69-19ee4ff8e93b" />

## Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| MEMBER | Member_ID (PK), Member_Name, Email, Phone | Stores library member details |
| BOOK | Book_ID (PK), Title, Author, Category | Stores book information |
| LOAN | Loan_ID (PK), Member_ID (FK), Book_ID (FK), Loan_Date, Return_Date, Due_Date | Tracks book borrowing |
| EVENT | Event_ID (PK), Event_Name, Event_Date, Description | Stores library event details |
| SPEAKER | Speaker_ID (PK), Speaker_Name, Expertise, Contact | Stores speaker details |
| EVENT_SPEAKER | Event_ID (PK, FK), Speaker_ID (PK, FK) | Connects events and speakers |
| REGISTRATION | Registration_ID (PK), Member_ID (FK), Event_ID (FK), Registration_Date | Stores event registrations |
| ROOM | Room_ID (PK), Room_Name, Capacity, Location | Stores room details |
| ROOM_BOOKING | Booking_ID (PK), Room_ID (FK), Event_ID (FK), Booking_Date, Purpose | Tracks 

# Scenario C: Restaurant Table Reservation & Ordering

<img width="1157" height="317" alt="Screenshot 2026-12-06 111406" src="https://github.com/user-attachments/assets/bad2ebf0-7a44-4572-8035-2b38c8e074b4" />

## Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| CUSTOMER | Customer_ID (PK), Customer_Name, Phone, Email | Stores customer details |
| RESTAURANT_TABLE | Table_ID (PK), Table_Number, Capacity, Status | Stores restaurant table details |
| RESERVATION | Reservation_ID (PK), Customer_ID (FK), Table_ID (FK), Reservation_Date, Reservation_Time, Guest_Count | Stores reservation details |
| WAITER | Waiter_ID (PK), Waiter_Name, Phone | Stores waiter details |
| DISH | Dish_ID (PK), Dish_Name, Price, Category_ID (FK) | Stores food details |
| CATEGORY | Category_ID (PK), Category_Name | Stores food categories |
| FOOD_ORDER | Order_ID (PK), Reservation_ID (FK), Order_Date, Total_Amount | Stores food orders |
| ORDER_ITEM | Order_ID (PK, FK), Dish_ID (PK, FK), Quantity, Unit_Price | Stores ordered dishes |
| BILL | Bill_ID (PK), Reservation_ID (FK), Food_Amount, Service_Charge, Total_Amount, Payment_Status | Stores billing details |
| RESERVATION_WAITER | Reservation_ID (PK, FK), Waiter_ID (PK, FK) | Connects reservations and waiters |

## Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| CUSTOMER – RESERVATION | 1:M | RESERVATION – Total | A customer can make multiple reservations |
| RESTAURANT_TABLE – RESERVATION | 1:M | RESERVATION – Total | A table can have multiple reservations at different times |
| RESERVATION – FOOD_ORDER | 1:M | FOOD_ORDER – Total | A reservation can have multiple food orders |
| FOOD_ORDER – ORDER_ITEM | 1:M | ORDER_ITEM – Total | Each order contains multiple dishes |
| DISH – ORDER_ITEM | 1:M | ORDER_ITEM – Total | A dish can appear in multiple orders |
| CATEGORY – DISH | 1:M | DISH – Total | A category contains multiple dishes |
| RESERVATION – BILL | 1:1 | BILL – Total | Each reservation generates one bill |
| WAITER – RESERVATION_WAITER | 1:M | RESERVATION_WAITER – Total | A waiter can serve multiple reservations |
| RESERVATION – RESERVATION_WAITER | 1:M | RESERVATION_WAITER – Total | A reservation can have multiple waiters |

## Assumptions

1. Every customer has a unique Customer_ID.
2. A customer can make multiple reservations.
3. Each reservation is assigned one restaurant table.
4. Walk-in customers are registered and a reservation record is created when they arrive.
5. Each food order contains one or more dishes.
6. Every dish belongs to one category.
7. One bill is generated for each reservation, including food and service charges.

## Conclusion

Thus, the entities, attributes, relationships, cardinality and participation constraints for the Restaurant Table Reservation and Ordering System have been identified using ER modeling concepts.
