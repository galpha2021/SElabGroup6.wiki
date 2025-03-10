
## Use Case Diagrams for User Classes <br />
**Buyer User Case Diagram: <br />**
![](https://private-user-images.githubusercontent.com/116605877/420457855-e5e13c82-fbb1-4bf3-a42d-d0c3dfc1bb51.PNG?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDEzNzMzNzUsIm5iZiI6MTc0MTM3MzA3NSwicGF0aCI6Ii8xMTY2MDU4NzcvNDIwNDU3ODU1LWU1ZTEzYzgyLWZiYjEtNGJmMy1hNDJkLWQwYzNkZmMxYmI1MS5QTkc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMzA3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDMwN1QxODQ0MzVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wNmZhZGJiNTJjNDUwZmFhNGYzNmRmMzI4NGVkZjcxOWE0YjFiNmVhNWMwYTc3OWNkZTk4ZjU3NDAyOWRjMTI3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.P5sqPj4h6xV3dmKZ396kDkmjCqkdEQ9v6-uPglEFNIM)

This use case diagram depicts the standard usage of the Buyer class. In particular, it follows the buyer class from accessing the system to completing a purchase. Relations with external databases/services, including the item database, shopping cart database, and buyer user database are included. <br />

**Seller User Case Diagram: <br />**
<img width="587" alt="Seller_Use_Case_Diagram_Pic" src="https://github.com/user-attachments/assets/328adf75-a2da-426d-8ca5-eae79cd4ebe8" />

This Use Case Diagram shows how a Seller manages products, inventory, transactions, and account details on an e-commerce platform. The Database stores seller-related actions, while the Payment Service handles revenue payouts.

**Admin User Case Diagram: <br />**
![Screenshot 2025-03-07 145924](https://github.com/user-attachments/assets/312768d1-1d08-4fd2-960c-78d583cd1dfa)

This use case diagram illustrates the admin's responsibilities within the system. The admin can manage users by approving, deleting, or updating their accounts, manage products by adding, updating, or deleting product listings, and manage transactions by approving accounts, payment orders, and updating order statuses.

## Class Diagrams <br />
<img width="452" alt="Screenshot 2025-03-09 225418" src="https://github.com/user-attachments/assets/257b4e65-ca75-4f6f-8473-ea44045b8e07" />

This diagram shows the classes that will be used in the E-commerce stroe. This shows what assets will be grouped together and the functions associated with them.

## Activity functional diagrams <br />
**Buyer Activity Functional Diagram - User Story 2: <br />**
![Activity diagram](https://github.com/user-attachments/assets/28f6b142-724c-483f-bff8-3197b3b0ea40)
The activity diagram represents the "Add to Cart" process in an e-commerce system, where a buyer selects a product, and the system checks its availability. If the item is in stock, it is added to the cart and the summary is updated; otherwise, an out-of-stock message is displayed before the process ends.

**Buyer Activity Functional Diagram - User Story 3: <br />**
![image](https://github.com/user-attachments/assets/135205de-33d1-454c-a19e-0933c08e9263)

This diagram illistrates the scenerio described in User Story 3 (ID: US 3). User Story 3 describes the checkout process and this show the fuctionality of the process will work when the Buyer checksout.<br />

**Buyer Track Order Activity Functional Diagram - User Story 4: <br />**
![User Story 4 Activity Functional Diagram](https://github.com/user-attachments/assets/a0a15468-d3a7-421b-8a4f-f94a88ad5403)

This diagram capture the actions that would occur in the case that a buyer wanted to check their order history. The diagram shows how a user must be logged in to view their previous orders. 

**Admin Activity Functional Diagram - User Story 8: <br />**
![Screenshot 2025-03-07 152922](https://github.com/user-attachments/assets/dfa9a629-3db3-4b0e-b579-a7f669e833e1)

This Activity Functional Diagram represents the process of approving sellers and products by an admin. The admin logs into the system, receives a notification about a new seller or product request, reviews the application, and either approves or rejects it. If approved, the system notifies the seller and activates their account or product; otherwise, the system notifies the seller of the rejection.

## Sequence Diagrams + Activity/swimlane diagrams<br />
 
**Buyer Sequence Diagram - User Story 2: <br/>**
![Sequence diagram](https://github.com/user-attachments/assets/d2b6c8fa-75e2-42d0-bd02-dbe382190284)

This is a sequence diagram that illustrates the process of adding items to a cart in an e-commerce system. It shows interactions between the buyer, user interface, system, and database, detailing actions like checking inventory, updating the cart, and displaying the cart summary.

**Buyer Sequence Diagram - User Story 3: <br/>**
<img width="392" alt="UserStory3_Sequence_Diagram" src="https://github.com/user-attachments/assets/e1c24b3c-8d40-467d-a68f-a27bc1cc10c7" />

This diagram shows the process for Buyers to checkout on the E-commerece store. The diagram walks 2 theoredical scenerios, one where the Buyer does not have a saved shipping address or payment information. The other scenerio shows the process when the Buyer does have a valid Payment method and a shipping address saved.


**Buyer Track Order Activity/Swimlane Diagram - User Story 4: <br />**

![User Story 4 Swimlane Diagram](https://github.com/user-attachments/assets/80d99c4d-deca-4072-b7ed-f5fc86cec35c)

This diagram displays which systems/user classes have control during the steps of a buyer attempting to track their order and view their order history. The diagram differentiates between three user classes/systems: the web page, and the user database (which stores information about the user). 


**Buyer Track Order State Diagram - User Story 4: <br />**
![User Story 4 State Diagram](https://github.com/user-attachments/assets/54273c32-c72f-4097-b282-9667ce916bf2)

This diagram shows the both the different states the system is in and the transfer between states that occur when a buyer attempts to track their order or view their previous orders. 

**Admin Sequence Diagram - User Story 8: <br />**
![Screenshot 2025-03-07 161327](https://github.com/user-attachments/assets/9309ab26-ad09-41af-8186-87b317cb9bc1)

This represents the approval process for sellers and product listings in User Story 8. It shows how the admin interacts with the system to review and either approve or reject seller registration applications and product listings, with the system notifying the seller of the decision at the end of each scenario.

## Architectural design diagram <br />
![image](https://github.com/user-attachments/assets/a5a0ae83-5de7-4bcd-874a-2fda03424f01)

This Architecture diagram illistrates the flow of operation of the E-commerce store by showing how the infastructure will be laid out.

## Component-level design diagram <br />
![Component](https://github.com/user-attachments/assets/5845766e-0f5a-4dca-b319-d45f99a17ece)

This component diagram represents the architecture of the e-commerce system, dividing it into frontend, backend, and database components. The frontend handles user interactions, the backend processes requests and manages product listings, while the database stores user, product, and cart data for efficient transaction management.
