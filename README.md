SAP ABAP Event-Driven Sales Order Reporting (OO ABAP)
📌 Overview

This project is an Object-Oriented ABAP (OO ABAP) report that fetches Sales Order Header data from VBAK and displays it using ALV Grid.
It demonstrates the use of ABAP Events and Event Handlers to handle invalid user input in a clean and modular way.

❓ What This Project Does

Accepts Customer Number (KUNNR) as input

Retrieves related Sales Orders from table VBAK

Raises an event if no data is found

Handles the event using an event handler class

Displays valid data in ALV Grid

🎯 Why This Project

To practice Object-Oriented ABAP

To understand Events & Event Handling in ABAP

To build a real-world SAP reporting program

To improve clean code & modular design

⚙️ How It Works

User enters Customer Number on selection screen

Program selects data from VBAK

If no records exist:

An event is raised

Event handler displays an error message

If records exist:

Data is displayed using REUSE_ALV_GRID_DISPLAY

🧠 Concepts Used

Object-Oriented ABAP

Events & Event Handlers

ALV Grid Reporting

Global Structures (SE11)

SELECT-OPTIONS

SAP Standard Table: VBAK

🏗️ Project Structure

ZEVENT_OOABAP_VBAK – Main Report

SALES_DATA Class – Business logic & event trigger

EVENT_HANDLER Class – Handles raised events

ZSTR_VBAK – Global structure for ALV output

📊 Output

Interactive ALV Grid

Error message displayed when wrong input is provided

📈 Project Level

Intermediate – Object-Oriented ABAP

🚀 Future Enhancements

Include Sales Order Items (VBAP)

Switch to OO ALV / SALV

Add authorization checks

Performance optimization using indexes
