## Layered Architecture design for the Springboot application 

```
Client (Swagger for Frontend testing)
        ↓
Controller Layer 
        ↓
Service Layer
        ↓
Repository Layer
        ↓
NoSQL Database (MongoDB)

Model (Domain Entities)
↕ Used by Controller, Service, and Repository
```



## Domain Model: 

<img width="761" height="563" alt="Soen345 drawio (3)" src="https://github.com/user-attachments/assets/1e0d71e7-c096-4151-af97-73fa0fd3e19c" />




## Class Diagram:

<img width="1161" height="785" alt="soen345_classDiagram drawio (2)" src="https://github.com/user-attachments/assets/27bd37fc-04fc-4084-9277-c578dabb3ed1" />



# Interaction Diagrams

## Admin Flow Sequence Diagrams:


<img width="905" height="687" alt="345_admin_sequence_diagrams-1  Add New Event drawio-2" src="https://github.com/user-attachments/assets/56eec7c3-11d6-4e39-9c1e-cf7f99447c64" />
<img width="1361" height="1037" alt="345_admin_sequence_diagrams-2  Edit Event drawio-2" src="https://github.com/user-attachments/assets/2fc451d2-41be-4740-b2d1-f73ac33a4189" />
<img width="1386" height="1087" alt="345_admin_sequence_diagrams-3  Cancel Event drawio-2" src="https://github.com/user-attachments/assets/0b31354b-c1d0-4a75-9aaf-26acb7a847f5" />




## User Flow Sequence Diagrams:

<img width="1000" height="800" alt="SD1-User_Flow_Reservation Confirmation" src="https://github.com/user-attachments/assets/b7e37dbb-6b33-438b-bb6c-3c17700eaba1" />
<img width="1000" height="800" alt="SD2-Cancellation Notification" src="https://github.com/user-attachments/assets/5e59d6f2-e0a0-4962-bb5c-bc5a7bc4b08b" />




