## Use Case Diagrams for User Classes <br />
**Buyer User Case Diagram: <br />**
![](https://private-user-images.githubusercontent.com/116605877/420457855-e5e13c82-fbb1-4bf3-a42d-d0c3dfc1bb51.PNG?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDEzNzMzNzUsIm5iZiI6MTc0MTM3MzA3NSwicGF0aCI6Ii8xMTY2MDU4NzcvNDIwNDU3ODU1LWU1ZTEzYzgyLWZiYjEtNGJmMy1hNDJkLWQwYzNkZmMxYmI1MS5QTkc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMzA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDMwN1QxODQ0MzVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wNmZhZGJiNTJjNDUwZmFhNGYzNmRmMzI4NGVkZjcxOWE0YjFiNmVhNWMwYTc3OWNkZTk4ZjU3NDAyOWRjMTI3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.P5sqPj4h6xV3dmKZ396kDkmjCqkdEQ9v6-uPglEFNIM)

This use case diagram depicts the standard usage of the Buyer class. In particular, it follows the buyer class from accessing the system to completing a purchase. Relations with external databases/services, including the item database, shopping cart database, and buyer user database are included. < br />

**Seller User Case Diagram: <br />**

**Admin User Case Diagram: <br />**
![Screenshot 2025-03-07 145924](https://github.com/user-attachments/assets/312768d1-1d08-4fd2-960c-78d583cd1dfa)

This use case diagram illustrates the admin's responsibilities within the system. The admin can manage users by approving, deleting, or updating their accounts, manage products by adding, updating, or deleting product listings, and manage transactions by approving accounts, payment orders, and updating order statuses.

## Class Diagrams <br />

##Activity functional diagrams <br />
**Buyer Activity Functional Diagram: <br />**

**Seller Activity Functional Diagram: <br />**


**Admin Activity Functional Diagram: <br />**
![Screenshot 2025-03-07 152922](https://github.com/user-attachments/assets/dfa9a629-3db3-4b0e-b579-a7f669e833e1)

This Activity Functional Diagram represents the process of approving sellers and products by an admin. The admin logs into the system, receives a notification about a new seller or product request, reviews the application, and either approves or rejects it. If approved, the system notifies the seller and activates their account or product; otherwise, the system notifies the seller of the rejection.

##Activity/swimlane diagrams <br />

##Sequence Diagrams <br />

**Buyer Sequence Diagram: <br />**

**Seller Sequence Diagram: <br />**

**Admin Sequence Diagram: <br />**
![Screenshot 2025-03-07 161327](https://github.com/user-attachments/assets/9309ab26-ad09-41af-8186-87b317cb9bc1)

This represents the approval process for sellers and product listings in User Story 8. It shows how the admin interacts with the system to review and either approve or reject seller registration applications and product listings, with the system notifying the seller of the decision at the end of each scenario.

##Architectural design diagram <br />
