# Software Design Document (SDD)
## Smart Hostel Maintenance & Work Order Ticketing System: e-HostelFix

---

## 5.3 Authentication & Resident Verification (PDL)

**Subsystem 1.0.** Classes: `AuthService`, `Student`, `Room`
Credential checking (student ID + password) is done by the login screen *before* `verifyResident` is called.

### Function Index

| Class | Function | Section |
|-------|----------|---------|
| AuthService | verifyResident(studentID) | 5.3.1 |
| AuthService | checkOnCampus(location) | 5.3.2 |
| Student | verifyResident(studentID) | 5.3.3 |
| Student | checkOnCampus(location) | 5.3.4 |
| Student | submitTicket(category, description, photo) | 5.3.5 |
| Student | viewTicketStatus(ticketID) | 5.3.6 |
| Room | getRoomDetails(roomID) | 5.3.7 |

---

### 5.3.1 AuthService.verifyResident(studentID)

**Purpose:** Confirm the student is a registered hostel resident and return details used to pre-fill tickets.
**Input:** studentID (varchar)
**Output:** SUCCESS (name, roomID, block, roomNo) or FAILURE (message)

```
PROCEDURE AuthService.verifyResident(studentID)
  SET student = Repository.getStudent(studentID)
  IF student IS NULL THEN
    RETURN FAILURE("This system is for UTHM residents only")
  END IF

  SET room = Room.getRoomDetails(student.roomID)
  IF room IS NULL THEN
    RETURN FAILURE("This system is for UTHM residents only")
  END IF

  RETURN SUCCESS(student.name, student.roomID, room.block, room.roomNo)
END PROCEDURE
```

---

### 5.3.2 AuthService.checkOnCampus(location)

**Purpose:** Decide whether the student is on campus (campus network or device GPS, per Section 2.7).
**Input:** location (networkAddress, optional coordinates)
**Output:** TRUE or FALSE

```
PROCEDURE AuthService.checkOnCampus(location)
  IF location.networkAddress IS WITHIN CAMPUS_NETWORK_RANGES THEN
    RETURN TRUE
  END IF

  IF location.coordinates ARE AVAILABLE THEN
    SET distance = DISTANCE(location.coordinates, CAMPUS_CENTRE)
    IF distance <= CAMPUS_RADIUS THEN
      RETURN TRUE
    END IF
  END IF

  RETURN FALSE
END PROCEDURE
```

---

### 5.3.3 Student.verifyResident(studentID)

**Purpose:** Entity-side entry point for the login screen. Delegates to AuthService and starts the student session.
**Input:** studentID
**Output:** TRUE (session opened) or FALSE (access denied)

```
PROCEDURE Student.verifyResident(studentID)
  SET result = CALL AuthService.verifyResident(studentID)

  IF result IS FAILURE THEN
    DISPLAY result.message
    RETURN FALSE
  END IF

  SET this.name   = result.name
  SET this.roomID = result.roomID
  RETURN TRUE
END PROCEDURE
```

---

### 5.3.4 Student.checkOnCampus(location)

**Purpose:** Block student functions when the student is off campus.
**Input:** location
**Output:** TRUE or FALSE

```
PROCEDURE Student.checkOnCampus(location)
  SET onCampus = CALL AuthService.checkOnCampus(location)

  IF onCampus = FALSE THEN
    DISPLAY "Student functions are available on campus only"
  END IF

  RETURN onCampus
END PROCEDURE
```

---

### 5.3.5 Student.submitTicket(category, description, photo)

**Purpose:** Student-side entry point for submitting a complaint. Student details come from the registration record.
**Input:** category, description, photo
**Output:** ticketID or error message

```
PROCEDURE Student.submitTicket(category, description, photo)
  IF this.verifyResident(this.studentID) = FALSE
     OR this.checkOnCampus(currentLocation) = FALSE THEN
    RETURN ERROR("Access denied")
  END IF

  SET details = (this.studentID, this.roomID, category, description, photo)
  RETURN CALL TicketService.submitTicket(details)
END PROCEDURE
```

---

### 5.3.6 Student.viewTicketStatus(ticketID)

**Purpose:** Show status and timeline of one of the student's *own* tickets.
**Input:** ticketID
**Output:** status, timestamps, assigned contractor name

```
PROCEDURE Student.viewTicketStatus(ticketID)
  SET ticket = Repository.getTicket(ticketID)
  IF ticket IS NULL OR ticket.studentID <> this.studentID THEN
    RETURN ERROR("Ticket not found")
  END IF

  SET workOrder = Repository.getWorkOrderByTicket(ticketID)
  IF workOrder IS NOT NULL THEN
    SET contractorName = Repository.getContractor(workOrder.contractorID).companyName
  END IF

  RETURN (ticket.status, ticket.createdAt,
          workOrder.scheduledAt, workOrder.completedAt, contractorName)
END PROCEDURE
```

---

### 5.3.7 Room.getRoomDetails(roomID)

**Purpose:** Return the block and room number of a room.
**Input:** roomID
**Output:** Room record or NULL

```
PROCEDURE Room.getRoomDetails(roomID)
  SET room = Repository.getRoom(roomID)
  IF room IS NULL THEN
    RETURN NULL
  END IF

  RETURN (room.roomID, room.block, room.roomNo)
END PROCEDURE
```

---

### Design Parameters Used (from configuration file)

| Parameter | Used by |
|-----------|---------|
| CAMPUS_NETWORK_RANGES | checkOnCampus |
| CAMPUS_CENTRE | checkOnCampus |
| CAMPUS_RADIUS | checkOnCampus |
