# Employee Leave Management System (SAP ABAP)

A custom SAP ABAP application to manage employee leave requests with an interactive ALV report featuring color-coded statuses, filtering, sorting, and export features.

---

## Features

- Custom database table (`ZLEAVE`) to store leave records
- Leave entry form with input validation
- ALV interactive report with:
  - Filter by Department, Status, Employee ID
  - Color coding: Green (Approved), Red (Rejected), Yellow (Pending)
  - Double-click to Approve / Reject leave requests
  - Default sort by Leave Date (descending)
  - Export to Excel / PDF via ALV toolbar
- OOP ABAP using handler class (`ZCL_LEAVE_HANDLER`)

---

## Technologies

- SAP ABAP
- ALV (`CL_SALV_TABLE`)
- OOP ABAP (Class-based design)
- Custom Z-Table

---

## Project Structure

| File                   | Description                              |
|------------------------|------------------------------------------|
| `ZLEAVE_TABLE.txt`     | Database table definition (create in SE11) |
| `ZCL_LEAVE_HANDLER.txt`| Handler class - add, update, fetch data  |
| `Z_LEAVE.txt`          | Leave entry program (create in SE38)     |
| `Z_LEAVE_ALV.txt`      | ALV report with color coding & actions   |

---

## How to Run

### Step 1: Create the Database Table
1. Go to **SE11** → Database Table → Enter `ZLEAVE` → Create
2. Add all fields as per `ZLEAVE_TABLE.txt`
3. Save → Activate

### Step 2: Create the Handler Class
1. Go to **SE24** → Enter `ZCL_LEAVE_HANDLER` → Create
2. Copy code from `ZCL_LEAVE_HANDLER.txt`
3. Save → Activate

### Step 3: Create Leave Entry Program
1. Go to **SE38** → Enter `Z_LEAVE` → Create → Type: Executable Program
2. Copy code from `Z_LEAVE.txt`
3. Save → Activate → Run (F8)

### Step 4: Create ALV Report
1. Go to **SE38** → Enter `Z_LEAVE_ALV` → Create → Type: Executable Program
2. Copy code from `Z_LEAVE_ALV.txt`
3. Save → Activate → Run (F8)

---

## Usage

- Run **Z_LEAVE** to add new leave requests
- Run **Z_LEAVE_ALV** to view and manage all leave records
- Use selection screen filters to narrow down by Department, Status, or Employee ID
- **Double-click** any PENDING row to Approve or Reject it

---

## Author

Your Name
