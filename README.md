#   Charity Management System

##   Overview

This project is a database management system for efficiently managing the internal processes of an NGO focused on charity. It facilitates the connection between donors, the NGO, and orphanages, ensuring the smooth flow of donations.

##   Features

* **Donation Management:** Handles collection, storage, and distribution of donations.
* **Employee Management:** Manages information about NGO employees (collectors, sanctioners, distributors).
* **Orphanage Management:** Tracks orphanages, their needs, and donation distribution.
* **Donor Management:** Stores information about donors and their donations.

##   Entity Relationship Diagram

The ER Diagram represents the database structure, showing entities (Donator, NGO Employee, Orphanage) and their relationships.

##   Entity Sets and Cardinality Constraints

Entity sets with attributes and constraints:

* **Donator:** (Donator\_id, Name(Fname, Lname), Pincode, Area, City, Aadhar No., {Phone\_number}).
* **Fund donation:** (Funds, Type, Date).
* **Grain donation:** (Quantity, Type, Date).
* **Collector:** (Collector\_id, Pincode, City, Area).
* **NGO's Employee:** (Employee\_id, Name(first\_name, last\_name), Age, {phone\_number}, Task, Aadhar No., Address(pincode, area, city)).
* **Sanctioner:** (Form\_id, Sanctioner\_id, Status, Pincode, City).
* **Storage Deposits:** (Batch\_No., Pulse, Wheat, Rice, Fund).
* **Warehouse:** (Transaction\_id, Date, Type, Total Funds, Total pulse, Total Wheat, Total Rice).
* **Orphanage Demand:** (Batch\_No, Rice, Wheat, Pulse, Funds).
* **Distributor:** (Distributor\_id, Pincode, city, Area).
* **Orphanage:** (Orphanage\_id, Name, Pincode, city, Area, No. of Children).

Cardinality constraints define relationships between entities.

##   Functional Dependencies and Normalization

Analysis of functional dependencies and normalization to reduce data redundancy.

##   Database

Database schema based on normalization.

##   SQL Queries

SQL queries for various database operations:

* Donor information retrieval.
* Orphanage details.
* Employee data.
* Donators who donated both funds and grains.
* Orphanages with student number above average.
* NGO employees with specific last or first name patterns.
* Employees who are collectors.
* Rejected forms.

##   Relational Algebra Queries

Relational algebra queries for data retrieval:

* Donations greater than 2000 rupees.
* Donators with fund donations greater than 1000 Rs.
* Approved orphanages.
* Orphanages with more than 250 children.
* Donations from pincode 221340.

##   Database Implementation

SQL is used for database implementation.

##   Tables

* **NGO\_Employee:** Employee details.
* **Employee\_phone\_number:** Employee phone numbers.
* **Collector:** Collector details.
* **Donator:** Donor details.
* **Donator\_phone\_no:** Donor phone numbers.
* **Fund\_donation:** Fund donation details.
* **Grain\_donation:** Grain donation details.
* **Sanctioner:** Sanctioner details.
* **Orphanage:** Orphanage details.
* **Distributor:** Distributor details.

##   Queries

SQL queries for data retrieval and manipulation.

* Find approved orphanages.
* Orphanages with number of students greater than average.
* NGO employees with last name ending in 'a' or first name with five letters.
* Donators who donated both funds and grains.
* Distributor employee ages in Lashkar.