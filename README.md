# Hospital Patient Record System

A simple console-based Hospital Patient Record System written in Python. It is built using Object-Oriented Programming (OOP) concepts and saves all patient records in a CSV file.

## What the project does

This project helps a hospital manage its patient records. A user can register new patients, search for patients, update a patient's record, delete a record, and view all patients. All records are saved in `patients.csv`, so the data is not lost when the program is closed.

**Note:** Only sample (fake) data is used in this project. No real patient information is stored.

## How the project works

1. When the program starts, it loads the saved records from `patients.csv`. If the file does not exist, it starts with an empty record book.
2. A menu is shown and the user selects an option (1 to 6).
3. Each patient has a unique ID (starting from 1001), a name, an age, a disease or problem, a patient type, and one extra detail.
4. There are two types of patients:
   - **In-Patient:** a patient admitted to the hospital. The extra detail is the **room number**.
   - **Out-Patient:** a patient who only visits for a check-up. The extra detail is the **consulting doctor**.
5. The program checks the input: the name, disease, and room or doctor cannot be empty, and the age must be between 1 and 120.
6. While updating a record, the user can press Enter to keep the old value of the age, disease, or room/doctor.
7. Before a record is deleted, the program asks for confirmation.
8. After every change (register, update, delete), the records are saved to `patients.csv` automatically.
9. Invalid input (wrong patient ID, invalid age, empty fields, file errors) is handled with exception handling, so the program does not crash.

## How to run the project

**Requirements:** Python 3.8 or above. No extra libraries are needed.

**On your computer:**

```
python hospital_patient_system.py
```

**On Google Colab:**

1. Paste the code into a cell and run it.
2. Use the menu by typing a number and pressing Enter.
3. Choose option 6 to exit and save. The `patients.csv` file will be created in the Colab files panel.

## Classes used

| Class | Type | Purpose |
|---|---|---|
| `HospitalError` | Custom exception | Raised when an action cannot be completed (patient not found, invalid patient type, etc.) |
| `Patient` | Abstract base class (`abc`) | Defines the common structure for all patients, with private attributes and abstract methods `patient_type()` and `detail_label()` |
| `InPatient` | Derived class | Inherits from `Patient`. The extra detail is the room number |
| `OutPatient` | Derived class | Inherits from `Patient`. The extra detail is the consulting doctor |
| `Hospital` | Manager class | Stores all patient records and handles registering, searching, updating, deleting, and saving records |

## Main features implemented

- **Register patients:** adds an In-Patient or Out-Patient with an automatic ID
- **Search patients:** finds patients by name, disease, or ID (not case-sensitive)
- **Update patient records:** changes the age, disease, or room/doctor
- **Delete patient records:** removes a record after confirmation
- **Display all patients:** lists every patient in the system
- **Save records:** reads and writes data using a CSV file (`patients.csv`)

## OOP concepts demonstrated

| Concept | Where it is used |
|---|---|
| Classes & Objects | `Patient`, `InPatient`, `OutPatient`, `Hospital` |
| Encapsulation | Private attributes (`__name`, `__age`, `__disease`, `__detail`) with getters and setters using `@property` |
| Inheritance | `InPatient` and `OutPatient` inherit from `Patient` |
| Abstraction | `Patient` is an abstract class using the `abc` module |
| File Handling | Records are read from and written to `patients.csv` |
| Exception Handling | `HospitalError`, `FileNotFoundError`, `ValueError`, and `OSError` are handled |

## Program output (Screenshots)

### 1. Main menu
The program shows the menu and asks the user to enter a choice.

![Main Menu](https://github.com/Rollybuilds/Hospital_Management_System/blob/d5c2d28a22947d889537f6eacf115acbe8108f8b/Main%20menu.png)

### 2. Register patient (Choice 1)
The user enters the name, age, disease, patient type, and room or doctor. A patient ID is generated.

![Register Patient](https://github.com/Rollybuilds/Hospital_Management_System/blob/d5c2d28a22947d889537f6eacf115acbe8108f8b/Register%20Patient.png)

### 3. Search patients (Choice 2)
The user searches by name, disease, or ID, and the matching patients are displayed.

![Search Patients](https://github.com/Rollybuilds/Hospital_Management_System/blob/d5c2d28a22947d889537f6eacf115acbe8108f8b/Search%20Patient.png)

### 4. Update patient record (Choice 3)
The user changes the age, disease, or room/doctor. Pressing Enter keeps the old value.

![Update Patient](https://github.com/Rollybuilds/Hospital_Management_System/blob/d5c2d28a22947d889537f6eacf115acbe8108f8b/Update.png)

### 5. Delete patient record (Choice 4)
The program asks for confirmation and then removes the record.

![Delete Patient](https://github.com/Rollybuilds/Hospital_Management_System/blob/d5c2d28a22947d889537f6eacf115acbe8108f8b/Delete%20your%20patients.png)

### 6. Display all patients (Choice 5)
All patient records are listed in a table.

![Display All Patients](https://github.com/Rollybuilds/Hospital_Management_System/blob/d5c2d28a22947d889537f6eacf115acbe8108f8b/Display%20your%20patients.png)

### 7. Exit and save records (Choice 6)
The records are saved and the program closes.

![Exit and Save](https://github.com/Rollybuilds/Hospital_Management_System/blob/d5c2d28a22947d889537f6eacf115acbe8108f8b/Exit%20-%20Good%20bye.png)

## Project files

```
hospital_patient_system/
├── hospital_patient_system.py   # main program
├── patients.csv                 # saved patient records
├── screenshots/                 # output screenshots
└── README.md                    # project documentation
```
