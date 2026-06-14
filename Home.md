Welcome to the CS690-FinalProject wiki!

# **SCENARIO**

A Day in the Life of Daniel

Morning
- Daniel opens the downtown parking garage he manages. A car enters, but he’s not sure if the garage is already full. “We’ve had issues before with letting too many cars in,” he says. Without a clear count of available spots, it’s easy to overfill the garage.

Late Morning
- A monthly subscriber calls saying their reserved spot was taken. Daniel frowns. “That shouldn’t happen,” he says, realizing there’s no clear way to distinguish reserved spaces from general ones when the garage gets busy.

Lunch
- While reviewing payments, Daniel notices some cars have stayed longer than expected without paying extra. “We should be charging based on time,” he thinks, realizing there’s no consistent way to calculate fees when someone exceeds their allowed duration.

Afternoon
- A car tries to exit, but the driver claims they already paid. Daniel checks manually but can’t find a clear record. “There should be a way to confirm payment before letting cars out,” he says, worried about mistakes going unnoticed.

Evening
- Before closing, Daniel reviews the day. Some spots were empty while others were double-used. “If I could see which spots are occupied, reserved, or available in real time, this would be much easier,” he thinks. Right now, everything depends on guesswork.

# **Business Requirement**
To build a software application that improves parking garage revenue by reducing management errors and providing real-time visibility into spot availability, reservations, and payment status.


## **Use Cases**
### UC1: Track real-time spot availability
  * FR1: The system shall display the status of a parking spot (OPEN, TAKEN, RESERVED) using a text-based grid with each spot having its own unique identifier
    * [Display parking spot statuses (OPEN, TAKEN, RESERVED) using a text-based grid with unique identifiers](https://github.com/bfite3/CS690-FinalProject/issues/1)
  * FR2: The system shall automatically update the grid once a vehicle enters or exits the parking garage
    * [Automatically update the grid when a vehicle enters or exits the garage](https://github.com/bfite3/CS690-FinalProject/issues/2)
  * FR3: The system shall print an alert message to the console once the garage has reached full capacity
    * [Print a full capacity alert message to the console](https://github.com/bfite3/CS690-FinalProject/issues/3)
### UC2: Manage reserved parking subscriptions
  * FR4: The system shall store subscriber information in the system including their license plate number, drivers license, and reserved spot number
    * [Store subscriber license plate number, reserved spot number, and reserved ID in the system](https://github.com/bfite3/CS690-FinalProject/issues/4)
  * FR5: The system shall print an error message to the console when an attempt is made to check in the wrong vehicle to a reserved spot
    * [Print an error message when an attempt is made to check in the wrong vehicle to a reserved spot](https://github.com/bfite3/CS690-FinalProject/issues/5)
### UC3: Calculate & apply parking fees
  * FR6: The system shall record the entry date & time of each vehicle when checked in via the console, storing the vehicle license plate number and spot ID
    * [Record entry date, time, license plate number, and spot ID for each vehicle on check-in](https://github.com/bfite3/CS690-FinalProject/issues/6)
  * FR7: The system shall calculate and print the total fee owed based on the elapsed time, using the stored check-in time, and predefined rate when a vehicle checks out
    * [Calculate and print total fee owed using stored check-in time and predefined rate on check-out](https://github.com/bfite3/CS690-FinalProject/issues/7)
### UC4: Validate payment before exit
  * FR8: The system shall prompt the user to enter a vehicle's license plate number during check-out, then display the spot ID it occupied and payment status
    * [Prompt for license plate number on check-out and display occupied spot ID and payment status](https://github.com/bfite3/CS690-FinalProject/issues/8)
  * FR9: The system shall process payment, if necessary, during check-out and update the spot status to OPEN upon successful check-out
    * [Process payment during check-out and update spot status to OPEN upon success](https://github.com/bfite3/CS690-FinalProject/issues/9)
  * FR10: The system shall keep the exit arm lowered until the vehicle's payment status has been confirmed as cleared
    * [Verify payment status is cleared before raising the exit arm, and keep the arm lowered if payment is unresolved](https://github.com/bfite3/CS690-FinalProject/issues/10)
  * FR11: The system shall allow a user to search for a license plate number and display its current spot and payment status in the console
    * [Allow user to search a license plate number and display its current spot and payment status](https://github.com/bfite3/CS690-FinalProject/issues/11)
### UC5: Generate end-of-day garage report
  * FR12: The system shall print a formatted summary to the console displaying total vehicles entered, exited, and currently marked as TAKEN or RESERVED
    * [Print formatted summary of total vehicles entered, exited, and currently marked as OPEN, TAKEN or RESERVED](https://github.com/bfite3/CS690-FinalProject/issues/12)
  * FR13: The system shall calculate and display the total revenue collected for the day, broken down by subscribed and non-subscribed vehicles
    * [Calculate and display total revenue for the day broken down by subscribed and non-subscribed vehicles](https://github.com/bfite3/CS690-FinalProject/issues/13)
  * FR14: The system shall print a discrepancy list to the console highlighting any spots where payment was unresolved or a RESERVED spot was taken by the incorrect vehicle
    * [Print discrepancy list highlighting unresolved payments and RESERVED spots taken by incorrect vehicles](https://github.com/bfite3/CS690-FinalProject/issues/14)

***

### **Non-Functional Requirements**
1. The system shall manage and handle all invalid inputs, displaying a clear error message and returning the user to the previous menu without crashing or losing any existing session data.
    * [Handle all invalid inputs with a clear error message and return to previous menu without crashing or losing session data](https://github.com/bfite3/CS690-FinalProject/issues/15)

***


### **Constraints**
  * The UI will be console-based.
  * You have to use dotnet latest version (10 currently).

***

### [**Getting Started - User Guide**](https://github.com/bfite3/CS690-FinalProject/wiki/User-Documentation)

***

### [**Getting Started - Development Guide**](https://github.com/bfite3/CS690-FinalProject/wiki/Development-Documentation)

***

### [**Getting Started - Deployment Guide**](https://github.com/bfite3/CS690-FinalProject/wiki/Deployment-Documentation)

***

### [**Prototype**](https://github.com/bfite3/CS690-FinalProject/wiki/Prototype)

***


### [**Domain Model**](https://github.com/bfite3/CS690-FinalProject/wiki/Domain-Model)

***

### [**Activity Diagrams**](https://github.com/bfite3/CS690-FinalProject/wiki/Activity-Diagrams)

***

### [**Architecture**](https://github.com/bfite3/CS690-FinalProject/wiki/Architecture)

***

### **Prioritization**
  * FR1: The system shall display the status of a parking spot (OPEN, TAKEN, RESERVED) using a text-based grid with each spot having its own unique identifier
    * **HIGH**
    * This is the foundation of the whole system. Without the grid displaying spot statuses, there will be no visibility to the garage's status
  * FR2: The system shall automatically update the grid once a vehicle enters or exits the parking garage
    * **HIGH**
    * The grid will become immediately inaccurate and unreliable without it updating on check-in and check-out
  * FR3: The system shall print an alert message to the console once the garage has reached full capacity
    * **MEDIUM**
    * While this is a useful alert, the garage can still be operated by reading the grid manually to derive if the garage is full
  * FR4: The system shall store subscriber information in the system including their license plate number, reserved spot number, and reserved ID
    * **HIGH**
    * Everything in UC2 depends on this to function. All reserved spot logic runs off of this.
  * FR5: The system shall print an error message to the console when an attempt is made to check in the wrong vehicle to a reserved spot
    * **MEDIUM**
    * This helps protect reserved spots, but the system can still function and check-in vehicles without this validation
  * FR6: The system shall record the entry date & time of each vehicle when checked in via the console, storing the vehicle license plate number and spot ID
    * **HIGH**
    * Recording the entry time is pivotal to all fee calculations. Without it, FR2 cannot work.
  * FR7: The system shall calculate and print the total fee owed based on the elapsed time, using the stored check-in time, and predefined rate when a vehicle checks out
    * **HIGH**
    * The only way to make revenue is by calculating and printing fees, without this there is no way to charge vehicles to exit. This is the #1 priority for the business requirement
  * FR8: The system shall prompt the user to enter a vehicle's license plate number during check-out, then display the spot ID it occupied and payment status
    * **HIGH**
    * The entire exit process depends on this requirement to work.
  * FR9: The system shall process payment, if necessary, during check-out and update the spot status to OPEN upon successful check-out
    * **HIGH**
    * Processing payment and updating the spot to OPEN is the final and most critical step of the check-out flow. Without this, spots never free up.
  * FR10: The system shall keep the exit arm lowered until the vehicle's payment status has been confirmed as cleared
    * **HIGH**
    * This is central to the exit validation process as it is a direct safeguard against revenue loss, once again directly affecting the main business requirement
  * FR11: The system shall allow a user to search for a license plate number and display its current spot and payment status in the console
    * **MEDIUM**
    * This is a helpful tool but not required for the core check-in and check-out flow
  * FR12: The system shall print a formatted summary to the console displaying total vehicles entered, exited, and currently marked as TAKEN or RESERVED
    * **MEDIUM**
    * A useful summary to drive insights, but the garage can still operate without it
  * FR13: The system shall calculate and display the total revenue collected for the day, broken down by subscribed and non-subscribed vehicles
    * **MEDIUM**
    * Revenue reporting is valuable and helps track progress of the business requirement, but the garage can operate without it
  * FR14: The system shall print a discrepancy list to the console highlighting any spots where payment was unresolved or a RESERVED spot was taken by the incorrect vehicle
    * **LOW**
    * This is handy audit tool, but, if the rest of the system works correctly, will not be necessary

  * NFR1: The system shall manage and handle all invalid inputs, displaying a clear error message and returning the user to the previous menu without crashing or losing any existing session data. This ensures that a bad input does not wipe out a full day of parking records.
    * **HIGH**
    * If a single bad input can crash the system and wipe out an entire day's worth of parking records then there will be revenue loss which directly affects the main business requirement
