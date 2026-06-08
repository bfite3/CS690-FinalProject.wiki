# Parking Garage Manager — Deployment Guide

## Overview

This guide covers how to deploy and run the Parking Garage Manager on a new machine. The application is a self-contained .NET console application that reads and writes data to local text files.

## Prerequisites

* [.NET Runtime 8.0 or later](https://dotnet.microsoft.com/download)
* Windows, macOS, or Linux operating system
* Read and write access to the deployment directory


## Deployment Steps
Run from Source

1. Install the .NET SDK:

    Download and install the .NET SDK 8.0 or later from https://dotnet.microsoft.com/download

2. Clone the repository:

    `git clone https://github.com/bfite3/CS690-FinalProject.git`

    `cd ParkingGarageManager/ParkingGarageManager`

3. Run the application:

    `dotnet run`

## Data Files

The application requires three data files to be present in the data directory in the same directory as the executable:

`spot-data.txt        — Stores the current state of all parking spots`

`vehicle-data.txt     — Stores vehicle records`

`subscriber-data.txt  — Stores subscriber account records`

`visit-data.txt       — Stores visit data`

`payment-data.txt     — Stores payment data`

If these files do not exist the application will create them automatically on first run, but a Data directory is required. There are already testing data files in the Data directory to test the application. Delete these if you want the application to start fresh with no data in the system.

`spot-data.txt` will be populated with the following 12 default open spots if empty:

A01,O,null

A02,O,null

A03,O,null

B01,O,null

B02,O,null

B03,O,null

C01,O,null

C02,O,null

C03,O,null

D01,O,null

D02,O,null

D03,O,null

All other files can be left empty on first run.

If deploying with existing data, copy the data files into the same directory as the executable before running.

## Verifying the Deployment
Once the application is running you should see the parking garage status display followed by the main menu:

<img width="2081" height="98" alt="image" src="https://github.com/user-attachments/assets/91d6a7af-bf0e-43f2-b9ab-9c4d0cba5678" />

If this screen appears the deployment was successful.

## Rollback

If an issue occurs after deployment:
1. **Stop the application** by pressing q to ensure data is saved correctly before closing.
2. **Restore the previous version** by replacing the executable with the previous build.
3. **Restore data files** if needed by replacing the data files with backed up copies.

## Backup Recommendations

Since all data is stored in plain text files, backing up is straightforward:

* Copy `spot-data.txt`, `vehicle-data.txt`, `subscriber-data.txt`, `visit-data.txt`, `payment-data.txt` to a backup location regularly
* Always back up data files before deploying a new version
* Consider keeping dated copies of data files for easy rollback:

```
backups/
├── 2026-01-01/
│   ├── spot-data.txt
│   ├── vehicle-data.txt
│   └── subscriber-data.txt
│   └── visit-data.txt
│   └── payment-data.txt
└── 2026-02-01/
    ├── spot-data.txt
    ├── vehicle-data.txt
    └── subscriber-data.txt
    └── visit-data.txt
    └── payment-data.txt
```

## Common Issues

* **Application won't start** — verify that .NET Runtime 8.0 or later is installed by running `dotnet --version` in the terminal
* **Data not loading** — ensure the data files are in the data directory and are correctly formatted. Refer to the Development Guide for file format details
* **Permission errors** — ensure the user running the application has read and write access to the directory containing the data files
* **Executable not found on macOS/Linux** — run chmod +x ParkingGarageManager to make the file executable before running it