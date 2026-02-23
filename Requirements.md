The **functional** and **non-functional** requirements for the Cloud-based Ticket Reservation App.

# Requirements Finalization

## Functional Requirements

### 1. User Account Management

- Users shall be able to register using an email address or phone number.
- The system shall validate user input and prevent duplicate accounts.
- Registered users shall be able to log in securely.

### 2. Event Browsing

- Users shall be able to view a list of available events.
- Each event shall display name, date, location, category, price, and available seats.

### 3. Search and Filtering

- Users shall be able to search events by keyword.
- Users shall be able to filter events by:
  - Date
  - Location
  - Category

### 4. Ticket Reservation

- Users shall be able to select an event and reserve one or more tickets.
- The system shall verify seat availability before confirming a reservation.
- A unique reservation ID shall be generated upon successful booking.
- The system shall update ticket availability accordingly.

### 5. Reservation Cancellation

- Users shall be able to cancel an existing reservation.
- The system shall restore ticket availability after cancellation.

### 6. Confirmation Notifications

- The system shall send booking confirmations via email or SMS.
- Confirmation shall include reservation ID and event details.

### 7. Administrator Functions

- Administrators shall be able to add new events.
- Administrators shall be able to edit existing events.
- Administrators shall be able to cancel events.

## Non-functional requirements

- The system should support concurrent users without performance degradation.

- The system should be cloud-based and ensure high availability.  
  The backend will be deployed using Render, and MongoDB will be used as the cloud database.

- The UI should be simple and user-friendly.
