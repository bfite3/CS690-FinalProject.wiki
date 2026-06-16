# Parking Garage Manager — Development Guide

## Overview
Parking Garage Manager is a console-based application built with .NET for managing parking garage operations including check-ins, check-outs, and subscriber account management.

## ## Prerequisites

[.NET SDK 8.0 or later](https://dotnet.microsoft.com/download)

A code editor such as [Visual Studio](https://visualstudio.microsoft.com/) or [Visual Studio Code](https://code.visualstudio.com/)


## Getting Started
Clone the repository:

`git clone https://github.com/bfite3/CS690-FinalProject.git`

`cd CS690-FinalProject/ParkingGarageManager/ParkingGarageManager`

Build the project:

`dotnet build`

Run the project:

`dotnet run`

## Project Structure

```
CS690-FinalProject/
│
├── ParkingGarageManager/
│   │
│   ├── CoreManager/
│   │   ├── CheckInManager.cs     — Check-in logic and visit creation
│   │   ├── CheckOutManager.cs    — Check-out logic and visit processing
│   │   ├── DataLoader.cs         — Loads all data from files on startup
│   │   ├── DataSaver.cs          — Saves all data to files on shutdown
│   │   ├── PaymentManager.cs     — Payment processing and refunds
│   │   ├── SpotManager.cs        — Spot state management
│   │   ├── SubscriberManager.cs  — Subscriber account management
│   │   └── VehicleManager.cs     — Vehicle and spot lookup
│   │
│   ├── ConsoleUIManager/
│   │   ├── CheckInUI.cs          — Check-in user interface
│   │   ├── CheckOutUI.cs         — Check-out and payment user interface
│   │   ├── SubscriberUI.cs       — Subscriber management user interface
│   │   └── VehicleStatusUI.cs    — Vehicle status user interface
│   │
│   ├── Spots/
│   │   ├── Spot.cs               — Abstract base class for parking spots
│   │   ├── OpenSpot.cs           — Available parking spot
│   │   ├── TakenSpot.cs          — Occupied parking spot
│   │   └── ReservedSpot.cs       — Subscriber reserved parking spot
│   │
│   ├── Subscribers/
│   │   ├── Subscriber.cs         — Abstract base class for subscribers
│   │   ├── ActiveSubscriber.cs   — Active subscriber account
│   │   └── ExpiredSubscriber.cs  — Expired subscriber account
│   │
│   ├── Payment/
│   │   ├── Payment.cs            — Abstract base class for payments
│   │   ├── PendingPayment.cs     — Unpaid payment awaiting collection
│   │   └── CompletedPayment.cs   — Successfully processed payment
│   │
│   ├── Data/
│   │   ├── spot-data.txt         — Parking spot state
│   │   ├── vehicle-data.txt      — Vehicle records and visit history
│   │   ├── visit-data.txt        — Visit records
│   │   ├── payment-data.txt      — Payment records
│   │   └── subscriber-data.txt   — Subscriber records
│   │
│   ├── Core.cs                   — Coordinator holding shared state and managers
│   ├── ConsoleUI.cs              — Main UI coordinator and display
│   ├── ParkingGarage.cs          — Parking garage and spot dictionary
│   ├── Vehicle.cs                — Vehicle data and visit history
│   ├── Visit.cs                  — Visit tracking and fee calculation
│   ├── PaymentResult.cs          — Payment operation result wrapper
│   ├── ReportManager.cs          — EOD report generation
│   ├── FileManager.cs            — File read and write coordination
│   ├── FileReader.cs             — File reading
│   └── FileSaver.cs              — File saving
│
└── ParkingGarageManager.Tests/
    └── ParkingGarageTests.cs     — xUnit tests
```

## Architecture
The application follows a layered architecture with clear separation of responsibilities:

`ConsoleUI` — main UI coordinator. Runs the main loop, routes menu selections to UI manager classes and handles the save on exit.

**UI Manager Classes** (`CheckInUI`, `CheckOutUI`, `SubscriberUI`, `VehicleStatusUI`) — handle all console input and output for their respective features. Call `Core` managers directly and catch exceptions to display error messages.

`Core` — holds shared state (`Vehicles`, `Subscribers`, `ParkingGarage`) and initializes all business logic manager classes. Acts as a coordinator so managers can access each other through it.

**Business Logic Manager Classes** (`CheckInManager`, `CheckOutManager`, `SubscriberManager`, `VehicleManager`, `SpotManager`, `PaymentManager`) — contain all business logic. Never write to the console. Throw exceptions when something goes wrong.

`DataLoader` / `DataSaver` — handle all file I/O on startup and shutdown respectively. Load data in the correct order and add objects with their related data.

`ReportManager` — generates the EOD report by querying `Core` data directly.

The call flow is:

```
ConsoleUI
  → UI Manager (e.g. CheckInUI)
    → Core.ManagerClass (e.g. Core.CheckInManager)
      → Business logic executes
        → Exceptions bubble back up to UI Manager for display
```

## Data Files
Data is stored in plain text files and loaded on startup and saved on shutdown.

The load order is important:

`LoadPayments` — loads payments into a temporary dictionary

`LoadVisits` — loads visits and adds associated payment data

`InitializeSpotData` — creates default spots if file is empty

`LoadVehicles` — loads vehicles and adds associated visit data

`LoadSpots` — loads spot statuses

`LoadSubscribers` — loads subscriber accounts

***

**spot-data.txt**

`A01,O,null`

`A02,T,NY-K592`

`A03,R,1`

Fields: `SpotID, Status (O/T/R), Detail (null / license plate / subscriber ID)`

**vehicle-data.txt**

`NY-K592`

`NJ-X114`

Fields: `LicensePlateNumber`

**visit-data.txt**

`1,2026-01-01 09:00:00,2026-01-01 11:00:00,2,5.00,1`

`2,2026-01-01 14:00:00,null,null,5.00,null`

Fields: `VisitID, EntryTime, LeaveTime (null if still parked), TotalHours, HourlyRate(null if not checked-out yet), PaymentID (null if no payment)`

**payment-data.txt**

`1,2026-01-01 11:00:00,2026-01-01 11:05:00,10.00,10.00,Completed`

`2,2026-01-01 14:00:00,null,5.00,0.00,Pending`

Fields: `PaymentID, ChargedDate, PaidDate (null if pending), AmountOwed, AmountPaid, Status`

**subscriber-data.txt**

`1,2025-01-01,null,1,[A01],[NY-K592],AAA123,John Smith,jsmith@email.com`

`2,2025-01-01,2025-06-01,0,[],[NJ-X114],BBB456,Jane Doe,jdoe@email.com`

Fields: `ID, StartDate, EndDate, IsSubscribed (1/0), SpotIDs, LicensePlateNumbers, DriversLicenseNumber, Name, Email`

## Key Classes

`Core`

Coordinator class holding shared state and all manager instances. Initializes managers before `DataLoader` runs so managers are available during loading.

***

`CheckInManager`

Handles spot validation, vehicle creation, visit creation and spot status update on check-in. Key methods: `CheckInSpot`, `FirstOpenSpotCheckIn`, `CreateVisit`, `VehicleAlreadyCheckedIn`.

***

`CheckOutManager`

Handles visit processing and payment creation on check-out. Returns pending payments and visits to the UI for payment collection. Key methods: `CheckOutSpot`, `ProcessVisit`.

***

`PaymentManager`

Handles payment processing and refunds. Converts `PendingPayment` to `CompletedPayment` on successful payment. Key methods: `ProcessPayment`, `RefundPayments`.

***

`SpotManager`
Manages spot state transitions. Key methods: `SetSpotOpen`, `SetSpotReserved`, `SetSpotTaken`, `RestoreSpot`, `IsGarageFull`, `FirstOpenSpotID`.

***


`SubscriberManager`

Manages subscriber accounts including adding, updating, expiring and reactivating. Key methods: `AddSubscriber`, `UpdateSubscriber`, `ExpireSubscriber`, `ReactivateSubscriber`, `FindSubscriber`.

***

`VehicleManager`

Handles vehicle lookup and spot association. Key methods: `AddVehicle`, `FindVehicle`, `FindSpotByVehicle`.

***

`Spot` (abstract)

Base class for parking spots. Subclasses: `OpenSpot`, `TakenSpot`, `ReservedSpot`. Each implements `StatusChar` and `Status` properties and a `ToFileString` method for serialization.

***

`Subscriber` (abstract)

Base class for subscribers. Subclasses: `ActiveSubscriber`, `ExpiredSubscriber`. `ActiveSubscriber` holds `SpotIDs` while `ExpiredSubscriber` holds a `SubscribeEndDate`.

***

`Payment` (abstract)
Base class for payments. Subclasses: `PendingPayment`, `CompletedPayment`.

* `PendingPayment` — holds `AmountOwed` and `AmountPaid`, exposes `ProcessPayment` and `Refund` methods

* `CompletedPayment` — holds `PaidDate` and the final amounts

***

`Visit`

Tracks a single parking session. Holds `EntryTime`, `LeaveTime`, `Rate` and an associated `Payment`. The `EndVisit` method sets the leave time, calculates the fee and creates a `PendingPayment` for non-subscribers or a `CompletedPayment` for subscribers.

***

`PaymentResult`

A simple wrapper returned by `PendingPayment.ProcessPayment` containing `IsSuccess`, `Message` and `ChangeDue`.

***

`ReportManager`

Generates the EOD report by querying vehicle visits, spot statuses and subscriber data. Identifies discrepancies including unresolved payments and reserved spot mismatches.

***

## Fee Calculation
Fees are calculated in `Visit.EndVisit`:

* Rate is set at **$5.00 per hour** via `Core.HourlyRate`
* Time is calculated in seconds then converted to hours
* Hours are rounded up to the nearest whole hour using `Math.Ceiling`
* A minimum of one hour is always charged
* Subscribers are not charged — a `CompletedPayment` with **$0.00** is created automatically

## Testing

Tests are located in `ParkingGarageManager.Tests` and use xUnit. The `Core` class accepts a `skipLoad` parameter in its constructor to bypass file I/O during testing.

`cd ParkingGarageManager.Tests`

`dotnet test`

Test coverage includes:

* Spot status changes on check-in and check-out
* Subscriber creation and validation
* Fee calculation for standard stays, partial hours and subscriber stays

## Adding a New Feature

1. Fork and clone the repository

2. Create a new branch:

    `git checkout -b feature/your-feature-name`

3. Make your changes following the existing patterns:

* Business logic goes in Core
* Display and user interaction goes in ConsoleUI
* Throw meaningful exceptions in Core and catch them in ConsoleUI


4. Build and test your changes:

    `dotnet build`

    `dotnet run`

5. Commit and push your changes:

    `git add .`

    `git commit -m "Add your feature description"`

    `git push origin feature/your-feature-name`


6. Open a pull request


## Common Issues

**Data not saving** — ensure the application is exited via q from the main menu or the data files may not be updated

**Subscriber not loading** — check `subscriber-data.txt` for formatting issues, particularly the date format and bracket notation for lists

**Spot not found** — verify the spot ID exists in `spot-data.txt` and matches exactly including capitalisation

**Spot data not loading** — if `spot-data.txt` is empty or missing the application will automatically populate it with 12 default open spots on next run