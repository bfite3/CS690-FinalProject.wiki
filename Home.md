Welcome to the CS690-FinalProject wiki!

# ****Business Requirement****
To build a software application that improves parking garage revenue by reducing management errors and providing real-time visibility into spot availability, reservations, and payment status.


## ****Use Cases****
### UC1: Track real-time spot availability
  * FR1: The system shall display the status of a parking spot (OPEN, TAKEN, RESERVED) using a text-based grid with each spot having its own unique identifier
  * FR2: The system shall automatically update the grid once a vehicle enters or exits the parking garage
  * FR3: The system shall print an alert message to the console once the garage has reached full capacity
### UC2: Manage reserved parking subscriptions
  * FR4: The system shall store subscriber information in the system including their license plate number, reserved spot number, and reserved ID
  * FR5: The system shall print an error message to the console when an attempt is made to check in the wrong vehicle to a reserved spot
### UC3: Calculate & apply parking fees
  * FR6: The system shall record the entry date & time of each vehicle when checked in via the console, storing the vehicle license plate number and spot ID
  * FR7: The system shall calculate and print the total fee owed based on the elapsed time, by using the stored check-in time, and predefined rate when a vehicle checks out
### UC4: Validate payment before exit
  * FR8: The system shall prompt the user to enter a vehicle's license plate number during check-out, then display the spot ID it occupied and payment status
  * FR9: The system shall process payment, if necessary, during check-out and update the spot status to OPEN upon successful check-out
  * FR10: The system shall allow a user to search for a license plate number and display its current spot and payment status in the console
### UC5: Generate end-of-day garage report
  * FR11: The system shall print a formatted summary to the console displaying total vehicles entered, exited, and currently marked as TAKEN or RESERVED
  * FR12: The system shall calculate and display the total revenue collected for the day, broken down by subscribed and non-subscribed vehicles
  * FR13: The system shall print a discrepancy list to the console highlighting any spots where payment was unresolved or a RESERVED spot was taken by the incorrect vehicle

**Non-Functional Requirements**
1. The system shall manage and handle all invalid inputs, displaying a clear error message and returning the user to the previous menu without crashing or losing any existing session data
