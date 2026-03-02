# Database Schema, UML Diagram, and Sequence Flow Diagram

## 1. Database Schema

The project uses a metro simulation system with the following main entities:

- **User**: Stores user information and authentication details.
- **Station**: Represents metro stations (Green and Purple lines).
- **TrainStatus**: Tracks train arrivals, directions, and crowd levels at stations.
- **Bike**: Represents available bikes for rental at stations.
- **BikeRental**: Tracks bike rental transactions.

### Example Schema (MongoDB)

- **User**
  - _id
  - username
  - password
  - email
  - ...

- **Station**
  - _id
  - name
  - line (Green/Purple)
  - ...

- **TrainStatus**
  - _id
  - station
  - line
  - arrivalTime
  - direction
  - crowdLevel
  - ...

- **Bike**
  - _id
  - station
  - available
  - ...

- **BikeRental**
  - _id
  - userId
  - bikeId
  - startTime
  - endTime
  - ...

## 2. UML Diagram

### Class Diagram (Textual)

```
+----------------+      +----------------+      +----------------+
|     User       |      |   Station      |      |  TrainStatus   |
+----------------+      +----------------+      +----------------+
| _id            |      | _id            |      | _id            |
| username       |      | name           |      | station        |
| password       |      | line           |      | line           |
| email          |      | ...            |      | arrivalTime    |
| ...            |      |                |      | direction      |
+----------------+      +----------------+      | crowdLevel     |
                                         | ...            |
                                         +----------------+

+----------------+      +----------------+
|     Bike       |      |   BikeRental   |
+----------------+      +----------------+
| _id            |      | _id            |
| station        |      | userId         |
| available      |      | bikeId         |
| ...            |      | startTime      |
+----------------+      | endTime        |
                       | ...            |
                       +----------------+
```

## 3. Sequence Flow Diagram

### Example: Train Status Query

```
User → Client App → Server (trainStatusController)
    → [getTrainStatus]
        → Match station & line
        → Simulate arrivals
        → Return upcoming trains
Client App ← Server
User ← Client App
```

### Example: Bike Rental

```
User → Client App → Server (bikeController)
    → [rentBike]
        → Check bike availability
        → Create BikeRental record
        → Update Bike status
        → Return confirmation
Client App ← Server
User ← Client App
```

## 4. Mermaid Diagrams (for visualization)

### Sequence Diagram (Train Status)

```
sequenceDiagram
    participant User
    participant Client
    participant Server
    User->>Client: Request train status
    Client->>Server: API call (getTrainStatus)
    Server->>Server: Find station & line
    Server->>Server: Simulate arrivals
    Server-->>Client: Return train info
    Client-->>User: Display results
```

### Sequence Diagram (Bike Rental)

```
sequenceDiagram
    participant User
    participant Client
    participant Server
    User->>Client: Request bike rental
    Client->>Server: API call (rentBike)
    Server->>Server: Check bike availability
    Server->>Server: Create BikeRental
    Server->>Server: Update Bike status
    Server-->>Client: Return confirmation
    Client-->>User: Show rental status
```

---

This file summarizes the database schema, UML class diagram, and sequence flow diagrams for the metro simulation project.
