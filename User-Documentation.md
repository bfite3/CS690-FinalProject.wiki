# Parking Garage Manager — User Guide

## Getting Started
The Parking Garage Manager is a console-based application for managing parking spot check-ins, check-outs, and subscriber account management. When launched, the main screen displays the current status of all parking spots followed by the main menu.

## Main Screen
The main screen displays the parking garage status including all spots and their current status:

**[O]** — Open (available)\
**[T]** — Taken (occupied)\
**[R]** — Reserved (subscriber spot)

A summary at the top shows the total number of open, taken and reserved spots. Taken spots will show the license plate number of the vehicle that occupies that spot. If the garage is full, a **THE GARAGE IS FULL** message will appear.

<img width="2089" height="250" alt="image" src="https://github.com/user-attachments/assets/dde989b3-e0a7-4824-aad6-5214ca278466" />

## Main Menu Options
When prompted, enter the number of the option you want to select:
1. Check-in
2. Check-out
3. Check vehicle status (Non-functional at the moment)
4. Manage subscribers
5. EOD report (Non-functional at the moment)

Press q to quit

<img width="229" height="193" alt="image" src="https://github.com/user-attachments/assets/c30c35ce-d223-4373-a45a-714b5320d9e4" />

## Check-In

1. Select 1 from the main menu
1. Enter the vehicle's license plate number
1. The system will automatically determine if the vehicle belongs to an active subscriber

**If the vehicle belongs to an active subscriber:**

* The system will retrieve their reserved spot automatically
* If they have multiple spots available, you will be prompted to select one from a list
* A confirmation message will display the assigned spot number

**If the vehicle is not a subscriber:**

* You will be asked to choose between:

    1. First open spot — automatically assigns the next available spot
    2. Requested spot — enter a specific spot ID manually

* Enter to go back to the main menu

<img width="446" height="77" alt="image" src="https://github.com/user-attachments/assets/aafbd7ec-8b21-44d1-834b-be3bb07419e4" /> \

<img width="613" height="110" alt="image" src="https://github.com/user-attachments/assets/ba7a39a2-d327-4dff-95f1-ad69c5cd89e1" /> \

<img width="574" height="84" alt="image" src="https://github.com/user-attachments/assets/bd62951e-5731-41d9-9ac9-3713d6417f1c" /> \

<img width="465" height="61" alt="image" src="https://github.com/user-attachments/assets/81dd3239-8e97-4286-a3c4-98106d19dfa6" />


### Common issues:

"_That vehicle is already checked in_" — the license plate is already assigned to a spot. Verify the plate number and try again

"_The garage is full_" — no open spots are available. Ask the driver to come back later

"_Spot is already taken_" — the requested spot is occupied. Ask the driver to choose another spot

"_Spot is reserved_" — the requested spot belongs to a subscriber and cannot be assigned to a non-subscriber


## Check-Out

1. Select 2 from the main menu
1. Enter the vehicle's license plate number

**If the vehicle belongs to an active subscriber:**

* The spot is automatically restored to reserved status

* No payment is required

* The gate is raised

**If the vehicle is not a subscriber:**

* The system calculates the parking fee based on time parked

* Fees are charged at $**5.00 per hour**, rounded up to the nearest hour

* The payment screen will display:

    * Entry time
    * Leave time
    * Total hours parked
    * Amount owed
    * Amount paid
    * Remaining balance


* Enter the amount received from the customer and press enter

* If the customer pays more than the amount owed, the change due will be displayed

* If payment is cancelled by pressing enter, all amounts are refunded and the vehicle remains checked in

* Once payment is complete the gate is raised

<img width="536" height="84" alt="image" src="https://github.com/user-attachments/assets/0f9862c0-8a1d-4242-9909-fc8427b0a949" /> \

<img width="598" height="208" alt="image" src="https://github.com/user-attachments/assets/916e2aa4-25f5-4407-b518-a65872cf2831" /> \

<img width="257" height="122" alt="image" src="https://github.com/user-attachments/assets/395cc900-829f-4949-8ab6-0a510f051a89" />

### Common issues:

"_No spot found for license plate_" — the license plate is not currently checked in. Verify the plate number and try again

"_Payment cancelled_" — the customer did not complete payment. All amounts have been refunded and the vehicle remains checked in


## Check Vehicle Status
1. Select 3 from the main menu
1. Enter the vehicle's license plate number
1. The system will display:

    * Whether the vehicle is currently parked and which spot
    * Current entry time if parked or last entry time if not
    * Last exit time if applicable
    * Any pending payments and the amount owed
    * Whether the vehicle belongs to a subscriber and their name

<img width="391" height="282" alt="image" src="https://github.com/user-attachments/assets/2ca2ff22-fa01-40c5-ac1c-257649010bc0" />

### Common issues:

"_No vehicle found for license plate_" — the license plate has not been seen in the system. Verify the plate number and try again

## Manage Subscribers
Select 4 from the main menu to access subscriber management:
1. Add new subscriber
2. Edit subscriber details
3. Re-activate subscriber
4. Expire subscriber

<img width="422" height="137" alt="image" src="https://github.com/user-attachments/assets/8f989f8e-f96b-4072-9c21-beb295e37316" />

## Adding a New Subscriber

1. Select 1 from the subscriber menu
2. A subscriber details form will appear. Select the number of the field you want to fill in:
* 1. **Name**
* 2. **Email**
* 3. **Driver's License Number**
* 4. **License Plate Number**
* 5. **Spot ID**
* 6. **Save**
3. Enter the value for the selected field and press enter
4. Repeat for each field until all fields show a value
5. Select 6 to save the new subscriber
6. Enter at any point to go back without saving

<img width="550" height="335" alt="image" src="https://github.com/user-attachments/assets/39971d32-755a-442b-876a-6441b9ab4029" />


**Note**: A subscriber may have multiple license plate numbers and multiple spot IDs associated with their account.

### Common issues:

"_A field is empty_" — all fields must have a value before saving

"_A subscriber with that driver_'s license number already exists" — the driver's license number is already registered. Verify and try again

"_A subscriber with an entered license plate already exists_" — the license plate is already associated with another subscriber


## Editing a Subscriber

1. Select 2 from the subscriber menu
1. Enter the subscriber's driver's license number
1. The subscriber details form will appear with their current information (same as Adding a new Subscriber section, see screenshot above)
1. Select the field number you want to edit, make your changes and press enter
1. Select Save to save changes
1. Enter at any point to go back without saving

**Note**: A subscriber may have multiple license plate numbers and multiple spot IDs associated with their account.

## Re-activating a Subscriber
Use this option to restore a previously expired subscriber's account.

1. Select 3 from the subscriber menu
1. Enter the subscriber's driver's license number
1. Their current details will be displayed for confirmation
1. Enter y to confirm reactivation or n to cancel
1. The subscriber's account will be reactivated with a new start date

**Important**: After reactivation, spot IDs must be reassigned through **Manage Subscribers** → **Edit Subscriber Details** since reserved spots are not automatically restored.

<img width="1067" height="386" alt="image" src="https://github.com/user-attachments/assets/9cf8c669-5162-4adf-bf0c-16eb8f93a044" />

### Common issues:

"_That driver's license number is not in the system_" — the driver's license number was not found. Use Add New Subscriber to add them instead

"_Already an active subscriber_" — the subscriber's account is already active and does not need reactivation

## Expiring a Subscriber
Use this option to expire an active subscriber's account.

1. Select 4 from the subscriber menu
1. Enter the subscriber's driver's license number
1. Their current details will be displayed for confirmation
1. Enter y to confirm or n to cancel
1. Their reserved spots will automatically be freed up upon expiry

<img width="697" height="376" alt="image" src="https://github.com/user-attachments/assets/68a43981-fd4c-4022-87d4-3ae2455bf391" />

### Common issues:

"_That driver's license number is not a subscriber_" — the driver's license number was not found. Verify and try again

"_Already an expired subscriber_" — the subscriber's account has already been expired


## EOD Report

Select 5 from the main menu to view the end of day report. The report displays:

### Vehicle Summary

* Total vehicles entered and exited for the day
* Subscribers entered and exited
* Non-subscribers entered and exited

### Spot Summary

* Current count of open, taken and reserved spots

### Revenue Summary

* Revenue collected from subscribers
* Revenue collected from non-subscribers
* Total revenue for the day

### Discrepancies

* Any completed visits with unresolved pending payments
* Any reserved spots used by a vehicle not subscribed to that spot
* Any visits with no associated vehicle record

<img width="1174" height="693" alt="image" src="https://github.com/user-attachments/assets/bce9a20e-7062-4432-8fea-44a0a3e837f1" />

## Quitting the Application
Enter q from the main menu to quit. The system will automatically save all data before closing.