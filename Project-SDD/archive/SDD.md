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

```text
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

```text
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

```text
PROCEDURE Student.verifyResident(studentID)

    SET result = CALL AuthService.verifyResident(studentID)

    IF result IS FAILURE THEN
        DISPLAY result.message
        RETURN FALSE
    END IF

    SET this.name = result.name
    SET this.roomID = result.roomID

    RETURN TRUE

END PROCEDURE
```

---

### 5.3.4 Student.checkOnCampus(location)

**Purpose:** Block student functions when the student is off campus.

**Input:** location  
**Output:** TRUE or FALSE

```text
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

```text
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

```text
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

```text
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

---

## 5.4 Ticket Management (PDL)

**Subsystem 2.0 (Upgrade 1).** Classes: `TicketService`, `TriageEngine`, `Ticket`, `TriageRule` and `Feedback`, plus `Admin.approveTicket`.

The admin decision is passed as a record:

`decision = (outcome, overrideCategory, overridePriority)`

Where `outcome` is Approved, Rejected or Duplicate, and the two overrides are optional.

### Function Index

| Class | Function | Section |
|-------|----------|---------|
| TicketService | submitTicket(details) | 5.4.1 |
| Ticket | createTicket(studentID, roomID, category, description, photo) | 5.4.2 |
| Ticket | applyTriageRules(description) | 5.4.3 |
| TriageEngine | applyTriageRules(description) | 5.4.4 |
| TriageRule | matchKeywords(description) | 5.4.5 |
| TriageRule | addRule(keyword, category, severity) | 5.4.6 |
| TriageEngine | calculatePriority(ticketID) | 5.4.7 |
| Ticket | calculatePriority(ticketID) | 5.4.8 |
| TicketService | approveTicket(ticketID, adminID, decision, remarks) | 5.4.9 |
| Admin | approveTicket(ticketID, decision, remarks) | 5.4.10 |
| TicketService | updateStatus(ticketID, newStatus) | 5.4.11 |
| Ticket | updateStatus(ticketID, status) | 5.4.12 |
| Feedback | submitFeedback(ticketID, rating, comments) | 5.4.13 |

---

### 5.4.1 TicketService.submitTicket(details)

**Purpose:** Validate a complaint, run triage, save the ticket as Pending Approval and notify the admin.

**Input:** details = (studentID, roomID, category, description, photo)  
**Output:** ticketID or error message

```text
PROCEDURE TicketService.submitTicket(details)

    IF details.category IS EMPTY OR details.description IS EMPTY THEN
        RETURN ERROR("Category and description are required")
    END IF

    IF details.photo IS NOT NULL THEN

        IF details.photo.size > MAX_PHOTO_SIZE OR
           details.photo.format NOT IN ALLOWED_FORMATS THEN

            RETURN ERROR("Photo must be JPG or PNG, up to 5 MB")

        END IF

    END IF

    // Prevent more than one open ticket for the same fault
    SET openTickets = Repository.findOpenTickets(
        details.studentID,
        details.roomID,
        details.category
    )

    IF openTickets IS NOT EMPTY THEN
        RETURN ERROR("A ticket for this fault is already open")
    END IF

    SET ticketID = CALL Ticket.createTicket(
        details.studentID,
        details.roomID,
        details.category,
        details.description,
        details.photo
    )

    CALL NotificationService.notify(ADMIN, "NEW_TICKET", ticketID)

    RETURN ticketID

END PROCEDURE
```

---

### 5.4.2 Ticket.createTicket(studentID, roomID, category, description, photo)

**Purpose:** Create the ticket record with the triage suggestion.

**Input:** studentID, roomID, category, description, photo  
**Output:** ticketID

```text
PROCEDURE Ticket.createTicket(studentID, roomID, category, description, photo)

    SET ticket = NEW Ticket

    SET ticket.studentID = studentID
    SET ticket.roomID = roomID
    SET ticket.faultCategory = category
    SET ticket.description = description
    SET ticket.photo = SAVE_FILE(photo)
    SET ticket.status = "Pending Approval"
    SET ticket.createdAt = CURRENT_DATETIME

    // Generate suggested category and priority
    CALL ticket.applyTriageRules(description)

    SET ticket.priorityScore = CALL TriageEngine.calculatePriority(ticket.ticketID)

    SET ticketID = Repository.save(ticket)

    RETURN ticketID

END PROCEDURE
```

---

### 5.4.3 Ticket.applyTriageRules(description)

**Purpose:** Store the suggested category and priority on the ticket (Upgrade 1).

**Input:** description  
**Output:** suggestedCategory and suggestedPriority set on the ticket

```text
PROCEDURE Ticket.applyTriageRules(description)

    SET result = CALL TriageEngine.applyTriageRules(description)

    SET this.suggestedCategory = result.category
    SET this.suggestedPriority = result.priority

END PROCEDURE
```

---

### 5.4.4 TriageEngine.applyTriageRules(description)

**Purpose:** Match the description against the keyword rules and pick the rule with the highest priority score.

**Input:** description  
**Output:** (category, priority), where priority is High, Medium or Low

```text
PROCEDURE TriageEngine.applyTriageRules(description)

    SET matches = CALL TriageRule.matchKeywords(description)

    IF matches IS EMPTY THEN
        RETURN ("General", "Low")
    END IF

    SET best = matches[0]
    SET index = 1

    // Find the rule with the highest priority score
    WHILE index < LENGTH(matches) DO

        SET rule = matches[index]

        IF rule.priorityScore > best.priorityScore THEN
            SET best = rule
        END IF

        SET index = index + 1

    END WHILE

    // Determine priority level
    IF best.priorityScore >= HIGH_THRESHOLD THEN

        SET priority = "High"

    ELSE IF best.priorityScore >= MEDIUM_THRESHOLD THEN

        SET priority = "Medium"

    ELSE

        SET priority = "Low"

    END IF

    RETURN (best.faultCategory, priority)

END PROCEDURE
```

---

### 5.4.5 TriageRule.matchKeywords(description)

**Purpose:** Return every rule whose keyword appears in the description.

**Input:** description  
**Output:** List of matching TriageRule records (may be empty)

```text
PROCEDURE TriageRule.matchKeywords(description)

    SET text = LOWERCASE(description)
    SET matches = EMPTY LIST
    SET rules = Repository.getAllTriageRules()
    SET index = 0

    // Check each available triage rule
    WHILE index < LENGTH(rules) DO

        SET rule = rules[index]

        IF text CONTAINS rule.keyword AS A WHOLE WORD THEN
            ADD rule TO matches
        END IF

        SET index = index + 1

    END WHILE

    RETURN matches

END PROCEDURE
```

---

### 5.4.6 TriageRule.addRule(keyword, category, severity)

**Purpose:** Add a new keyword rule to the lookup table (admin maintenance).

**Input:** keyword, category, severity  
**Output:** ruleID or error message

```text
PROCEDURE TriageRule.addRule(keyword, category, severity)

    SET keyword = LOWERCASE(TRIM(keyword))

    IF keyword IS EMPTY OR category IS EMPTY THEN
        RETURN ERROR("Keyword and category are required")
    END IF

    IF severity NOT IN ("High", "Medium", "Low") THEN
        RETURN ERROR("Invalid severity")
    END IF

    // Prevent duplicate keyword rules
    IF Repository.findTriageRule(keyword, category) IS NOT NULL THEN
        RETURN ERROR("Rule already exists")
    END IF

    SET rule = NEW TriageRule(keyword, category, severity)
    SET rule.priorityScore = SEVERITY_SCORE[severity]

    SET ruleID = Repository.save(rule)

    RETURN ruleID

END PROCEDURE
```

---

### 5.4.7 TriageEngine.calculatePriority(ticketID)

**Purpose:** Calculate the final priority score used to rank approved tickets. If the admin overrides the suggestion, the override is used.

**Input:** ticketID  
**Output:** priorityScore (integer) or error message

```text
PROCEDURE TriageEngine.calculatePriority(ticketID)

    SET ticket = Repository.getTicket(ticketID)

    IF ticket IS NULL THEN
        RETURN ERROR("Ticket not found")
    END IF

    // suggestedPriority already holds the admin override, if any
    SET score = SEVERITY_SCORE[ticket.suggestedPriority]

    SET ticket.priorityScore = score

    Repository.update(ticket)

    RETURN score

END PROCEDURE
```

---

### 5.4.8 Ticket.calculatePriority(ticketID)

**Purpose:** Entity-side call that refreshes the stored priority score.

**Input:** ticketID  
**Output:** priorityScore

```text
PROCEDURE Ticket.calculatePriority(ticketID)

    RETURN CALL TriageEngine.calculatePriority(ticketID)

END PROCEDURE
```

---

### 5.4.9 TicketService.approveTicket(ticketID, adminID, decision, remarks)

**Purpose:** Apply the admin's decision. Only a ticket that is Pending Approval can be decided.

**Input:** ticketID, adminID, decision, remarks  
**Output:** Updated status or error message

```text
PROCEDURE TicketService.approveTicket(ticketID, adminID, decision, remarks)

    SET ticket = Repository.getTicket(ticketID)

    IF ticket IS NULL OR ticket.status <> "Pending Approval" THEN
        RETURN ERROR("Ticket is not waiting for approval")
    END IF

    // Process approval decision
    IF decision.outcome = "Approved" THEN

        IF decision.overrideCategory IS NOT NULL THEN
            SET ticket.faultCategory = decision.overrideCategory
        END IF

        IF decision.overridePriority IS NOT NULL THEN
            SET ticket.suggestedPriority = decision.overridePriority
        END IF

        SET ticket.approvedBy = adminID

        CALL TriageEngine.calculatePriority(ticketID)

        CALL TicketService.updateStatus(ticketID, "Approved")

        SET ticket.status = "Approved"

    ELSE IF decision.outcome = "Rejected" OR
            decision.outcome = "Duplicate" THEN

        IF remarks IS EMPTY THEN
            RETURN ERROR("Remarks are required")
        END IF

        SET ticket.approvedBy = adminID
        SET ticket.status = decision.outcome

        CALL TicketService.updateStatus(ticketID, decision.outcome)

    ELSE

        RETURN ERROR("Invalid decision")

    END IF

    Repository.update(ticket)

    CALL NotificationService.notify(
        ticket.studentID,
        "TICKET_DECISION",
        decision.outcome
    )

    RETURN ticket.status

END PROCEDURE
```

---

### 5.4.10 Admin.approveTicket(ticketID, decision, remarks)

**Purpose:** Admin-side entry point from the approval queue.

**Input:** ticketID, decision, remarks  
**Output:** Updated status or error message

```text
PROCEDURE Admin.approveTicket(ticketID, decision, remarks)

    RETURN CALL TicketService.approveTicket(
        ticketID,
        this.adminID,
        decision,
        remarks
    )

END PROCEDURE
```

---

### 5.4.11 TicketService.updateStatus(ticketID, newStatus)

**Purpose:** Change the ticket status only along the transitions of the statechart (Figure 3.10).

**Input:** ticketID, newStatus  
**Output:** TRUE or error message

```text
PROCEDURE TicketService.updateStatus(ticketID, newStatus)

    SET ticket = Repository.getTicket(ticketID)

    IF ticket IS NULL THEN
        RETURN ERROR("Ticket not found")
    END IF

    SET allowed = TRANSITIONS[ticket.status]

    // Validate permitted status transitions
    IF newStatus NOT IN allowed THEN
        RETURN ERROR("Invalid status change")
    END IF

    SET ticket.status = newStatus

    Repository.update(ticket)

    RETURN TRUE

END PROCEDURE
```

---

### 5.4.12 Ticket.updateStatus(ticketID, status)

**Purpose:** Entity-side call used by other services.

**Input:** ticketID, status  
**Output:** TRUE or error message

```text
PROCEDURE Ticket.updateStatus(ticketID, status)

    RETURN CALL TicketService.updateStatus(ticketID, status)

END PROCEDURE
```

---

### 5.4.13 Feedback.submitFeedback(ticketID, rating, comments)

**Purpose:** Record the student's rating after the repair is verified, then refresh the contractor score.

**Input:** ticketID, rating, comments  
**Output:** feedbackID or error message

```text
PROCEDURE Feedback.submitFeedback(ticketID, rating, comments)

    SET ticket = Repository.getTicket(ticketID)

    // Validate ticket ownership
    IF ticket IS NULL OR ticket.studentID <> currentStudentID THEN
        RETURN ERROR("Ticket not found")
    END IF

    // Feedback is allowed only after verification
    IF ticket.status <> "Verified" THEN
        RETURN ERROR("Feedback is allowed after the repair is verified")
    END IF

    // Validate rating
    IF rating < 1 OR rating > 5 THEN
        RETURN ERROR("Rating must be from 1 to 5")
    END IF

    // Prevent duplicate feedback
    IF Repository.getFeedbackByTicket(ticketID) IS NOT NULL THEN
        RETURN ERROR("Feedback already submitted")
    END IF

    SET feedback = NEW Feedback(
        ticketID,
        currentStudentID,
        rating,
        comments,
        CURRENT_DATETIME
    )

    SET feedbackID = Repository.save(feedback)

    SET workOrder = Repository.getWorkOrderByTicket(ticketID)

    CALL ScoringService.calculateScore(workOrder.workOrderID)

    RETURN feedbackID

END PROCEDURE
```

---

### Design Parameters Used (from configuration file)

| Parameter | Value | Used by |
|-----------|-------|---------|
| MAX_PHOTO_SIZE | 5 MB | submitTicket |
| ALLOWED_FORMATS | JPG, PNG | submitTicket |
| SEVERITY_SCORE | High = 9, Medium = 5, Low = 2 | addRule, calculatePriority |
| HIGH_THRESHOLD | 8 | applyTriageRules |
| MEDIUM_THRESHOLD | 4 | applyTriageRules |

---
## 5.5 Work Order Management (PDL) — Aideed Iqmal (CI250014)

**Module:** Work Order Management | **Branch:** `aideed-pdl`

### 5.5.1 assignContractor(ticketID, contractorID, adminID, scheduledAt)
**Input:** ticketID, contractorID, adminID, scheduledAt  **Output:** workOrderID or error

```
PROCEDURE assignContractor(ticketID, contractorID, adminID, scheduledAt)
  SET ticket = Repository.getTicket(ticketID)
  IF ticket IS NULL OR ticket.status <> "Approved" THEN
    RETURN ERROR("Ticket is not approved")
  END IF
  IF Contract.checkValidity(contractorID, CURRENT_DATE) = FALSE THEN
    RETURN ERROR("Contractor has no valid contract")
  END IF
  SET workOrderID = WorkOrder.createWorkOrder(ticketID)
  SET workOrder = Repository.getWorkOrder(workOrderID)
  SET workOrder.contractorID = contractorID
  SET workOrder.assignedBy = adminID
  SET workOrder.scheduledAt = scheduledAt
  Repository.update(workOrder)
  CALL TicketService.updateStatus(ticketID, "Assigned")
  NotificationService.notify(contractorID, "JOB_ASSIGNED", workOrderID)
  RETURN workOrderID
END PROCEDURE
```

### 5.5.2 acceptJob(reference, contractorID, agreesToRates)
**Input:** reference (workOrderID or ticketID), contractorID, agreesToRates  **Output:** workOrderID or error

```
PROCEDURE acceptJob(reference, contractorID, agreesToRates)
  IF agreesToRates = FALSE THEN
    RETURN ERROR("The rate schedule must be accepted")
  END IF
  IF Contract.checkValidity(contractorID, CURRENT_DATE) = FALSE THEN
    RETURN ERROR("Contractor has no valid contract")
  END IF
  BEGIN ATOMIC                      // stops two contractors taking the same job
    IF reference IS A workOrderID THEN
      SET workOrder = Repository.getWorkOrder(reference)
      IF workOrder.contractorID <> contractorID OR workOrder.status <> "Assigned" THEN
        RETURN ERROR("Job is not available")
      END IF
    ELSE                            // open job list
      SET ticket = Repository.getTicket(reference)
      IF ticket.status <> "Approved" THEN
        RETURN ERROR("Job is no longer available")
      END IF
      SET workOrder = Repository.getWorkOrder(WorkOrder.createWorkOrder(reference))
      CALL TicketService.updateStatus(reference, "Assigned")
    END IF
    SET workOrder.contractorID = contractorID
    SET workOrder.status = "In Progress"
    Repository.update(workOrder)
    CALL TicketService.updateStatus(workOrder.ticketID, "In Progress")
  END ATOMIC
  RETURN workOrder.workOrderID
END PROCEDURE
```

### 5.5.3 submitCompletion(workOrderID, contractorID, photo, items, proofs)
**Input:** workOrderID, contractorID, photo, items, proofs  **Output:** "Resolved" or error

```
PROCEDURE submitCompletion(workOrderID, contractorID, photo, items, proofs)
  SET workOrder = Repository.getWorkOrder(workOrderID)
  IF workOrder.contractorID <> contractorID THEN
    RETURN ERROR("Not your job")
  END IF
  IF workOrder.status = "Rework" THEN
    SET workOrder.status = "In Progress"
    Repository.update(workOrder)
  END IF
  IF workOrder.status <> "In Progress" THEN
    RETURN ERROR("Job is not in progress")
  END IF
  IF photo IS NULL OR items IS EMPTY THEN
    RETURN ERROR("After-repair photo and at least one work item are required")
  END IF
  FOR EACH item IN items
    IF RateSchedule.getRate(item.itemCode) IS NULL OR item.quantity <= 0 THEN
      RETURN ERROR("Invalid work item: " + item.itemCode)
    END IF
  END FOR
  FOR EACH item IN items
    CALL WorkItemLine.addLine(workOrderID, item.itemCode, item.quantity)
  END FOR
  FOR EACH proof IN proofs
    IF proof.photo IS NULL OR proof.amount <= 0 THEN
      RETURN ERROR("Invalid proof of purchase")
    END IF
    CALL ProofOfPurchase.uploadProof(workOrderID, proof.photo, proof.amount)  // status = "Pending"
  END FOR
  SET workOrder.afterPhoto = SAVE_FILE(photo)
  SET workOrder.completedAt = CURRENT_DATETIME
  SET workOrder.status = "Resolved"
  Repository.update(workOrder)
  CALL TicketService.updateStatus(workOrder.ticketID, "Resolved")
  NotificationService.notify(ADMIN, "READY_FOR_VERIFICATION", workOrderID)
  RETURN "Resolved"
END PROCEDURE
```

### 5.5.4 verifyWork(workOrderID, adminID, decision, remarks)
**Input:** workOrderID, adminID, decision ("Verified" or "Rework"), remarks  **Output:** new status or error

```
PROCEDURE verifyWork(workOrderID, adminID, decision, remarks)
  SET workOrder = Repository.getWorkOrder(workOrderID)
  IF workOrder.status <> "Resolved" THEN
    RETURN ERROR("Work order is not waiting for verification")
  END IF
  IF decision = "Verified" THEN
    FOR EACH proof IN Repository.getProofs(workOrderID)
      IF proof.checkStatus <> "Valid" THEN
        RETURN ERROR("All proofs of purchase must be checked and valid")
      END IF
    END FOR
    SET workOrder.status = "Verified"
    SET workOrder.verifiedBy = adminID
    Repository.update(workOrder)
    CALL TicketService.updateStatus(workOrder.ticketID, "Verified")
    CALL PaymentService.calculatePayment(workOrderID)
    CALL ScoringService.calculateScore(workOrderID)
    CALL PaymentService.processPayment(workOrderID)
  ELSE IF decision = "Rework" THEN
    IF remarks IS EMPTY THEN
      RETURN ERROR("Remarks are required for rework")
    END IF
    SET workOrder.remarks = remarks
    SET workOrder.reworkCount = workOrder.reworkCount + 1
    SET workOrder.status = "Rework"
    Repository.update(workOrder)
    CALL TicketService.updateStatus(workOrder.ticketID, "Rework")
    NotificationService.notify(workOrder.contractorID, "REWORK_REQUESTED", workOrderID)
  ELSE
    RETURN ERROR("Invalid decision")
  END IF
  RETURN workOrder.status
END PROCEDURE
```

**End of Ticket Management PDL (Subsystem 2.0).**