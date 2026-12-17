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

**End of Ticket Management PDL (Subsystem 2.0).**

---

## 5.7 Payment & SLA Scoring (PDL)

**Subsystem 5.0 (Upgrade 2).** Classes: `PaymentService`, `Payment`, `ScoringService`, `SLAScore`

The payment gateway is a sandbox, so it is called only through `PaymentService` and `Payment`.

### Function Index

| Class | Function | Section |
|-------|----------|---------|
| PaymentService | calculatePayment(workOrderID) | 5.7.1 |
| Payment | calculateTotal(workOrderID) | 5.7.2 |
| PaymentService | processPayment(workOrderID) | 5.7.3 |
| Payment | processPayment(workOrderID) | 5.7.4 |
| Payment | updatePaymentStatus(paymentID, status) | 5.7.5 |
| ScoringService | calculateScore(workOrderID) | 5.7.6 |
| SLAScore | calculateScore(workOrderID) | 5.7.7 |
| SLAScore | getContractorScore(contractorID) | 5.7.8 |

---

### 5.7.1 PaymentService.calculatePayment(workOrderID)

**Purpose:** Prepare the payment for a verified work order.

**Input:** workOrderID  
**Output:** Payment record (Pending) or error message

```text
PROCEDURE PaymentService.calculatePayment(workOrderID)

    SET workOrder = Repository.getWorkOrder(workOrderID)

    IF workOrder.status <> "Verified" THEN
        RETURN ERROR("Work order is not verified")
    END IF

    SET existing = Repository.getPaymentByWorkOrder(workOrderID)

    IF existing IS NOT NULL AND existing.paymentStatus = "Paid" THEN
        RETURN ERROR("Already paid")
    END IF

    // Refresh the amount of every work item line
    FOR EACH line IN Repository.getWorkItemLines(workOrderID)
        CALL WorkItemLine.calculateLineAmount(line.lineID)
    END FOR

    RETURN CALL Payment.calculateTotal(workOrderID)

END PROCEDURE
```

---

### 5.7.2 Payment.calculateTotal(workOrderID)

**Purpose:** Add up all line amounts (quantity × fixed rate) and create the Pending payment.

**Input:** workOrderID  
**Output:** Payment record

```text
PROCEDURE Payment.calculateTotal(workOrderID)

    SET total = 0

    FOR EACH line IN Repository.getWorkItemLines(workOrderID)
        SET total = total + line.lineAmount
    END FOR

    IF total <= 0 THEN
        RETURN ERROR("Nothing to pay")
    END IF

    // Reuse the existing payment record (e.g. after a failed attempt)
    SET payment = Repository.getPaymentByWorkOrder(workOrderID)

    IF payment IS NULL THEN
        SET payment = NEW Payment(workOrderID)
    END IF

    SET payment.totalAmount = ROUND(total, 2)
    SET payment.paymentStatus = "Pending"

    Repository.save(payment)

    RETURN payment

END PROCEDURE
```

---

### 5.7.3 PaymentService.processPayment(workOrderID)

**Purpose:** Release the payment through the gateway. The admin can call it again to retry a Failed payment.

**Input:** workOrderID  
**Output:** Payment status

```text
PROCEDURE PaymentService.processPayment(workOrderID)

    SET payment = Repository.getPaymentByWorkOrder(workOrderID)

    IF payment IS NULL OR payment.paymentStatus = "Paid" THEN
        RETURN ERROR("No payment to process")
    END IF

    // Admin retry of a failed payment
    IF payment.paymentStatus = "Failed" THEN
        CALL Payment.updatePaymentStatus(payment.paymentID, "Pending")
    END IF

    SET status = CALL Payment.processPayment(workOrderID)
    SET contractorID = Repository.getWorkOrder(workOrderID).contractorID

    IF status = "Paid" THEN
        CALL NotificationService.notify(contractorID, "PAYMENT_ADVICE", payment.totalAmount)
    ELSE
        CALL NotificationService.notify(ADMIN, "PAYMENT_FAILED", workOrderID)
    END IF

    RETURN status

END PROCEDURE
```

---

### 5.7.4 Payment.processPayment(workOrderID)

**Purpose:** Send the payment request to the gateway and record the result.

**Input:** workOrderID  
**Output:** Paid or Failed

```text
PROCEDURE Payment.processPayment(workOrderID)

    SET payment = Repository.getPaymentByWorkOrder(workOrderID)
    SET contractorID = Repository.getWorkOrder(workOrderID).contractorID
    SET request = (payment.paymentID, payment.totalAmount, contractorID)

    TRY
        SET response = PaymentGateway.pay(request) WITH TIMEOUT 30 seconds
    CATCH timeout OR gateway error
        CALL Payment.updatePaymentStatus(payment.paymentID, "Failed")
        RETURN "Failed"
    END TRY

    IF response.confirmed = TRUE THEN
        SET payment.gatewayRef = response.reference
        CALL Payment.updatePaymentStatus(payment.paymentID, "Paid")
        RETURN "Paid"
    END IF

    CALL Payment.updatePaymentStatus(payment.paymentID, "Failed")

    RETURN "Failed"

END PROCEDURE
```

---

### 5.7.5 Payment.updatePaymentStatus(paymentID, status)

**Purpose:** Change the payment status along the transitions of Figure 3.11.

**Input:** paymentID, status  
**Output:** TRUE or error message

```text
PROCEDURE Payment.updatePaymentStatus(paymentID, status)

    SET payment = Repository.getPayment(paymentID)

    // Allowed: Pending -> Paid, Pending -> Failed, Failed -> Pending
    IF NOT (payment.paymentStatus, status) IN ALLOWED_PAYMENT_TRANSITIONS THEN
        RETURN ERROR("Invalid payment status change")
    END IF

    SET payment.paymentStatus = status

    IF status = "Paid" THEN
        SET payment.paidAt = CURRENT_DATETIME
    END IF

    Repository.update(payment)

    RETURN TRUE

END PROCEDURE
```

---

### 5.7.6 ScoringService.calculateScore(workOrderID)

**Purpose:** Check that the work order can be scored, then calculate and save the score. It is called after verification and again after student feedback.

**Input:** workOrderID  
**Output:** SLAScore record

```text
PROCEDURE ScoringService.calculateScore(workOrderID)

    SET workOrder = Repository.getWorkOrder(workOrderID)

    IF workOrder.status <> "Verified" THEN
        RETURN ERROR("Only verified work orders are scored")
    END IF

    SET score = CALL SLAScore.calculateScore(workOrderID)

    RETURN score

END PROCEDURE
```

---

### 5.7.7 SLAScore.calculateScore(workOrderID)

**Purpose:** Calculate the weighted contractor score for one work order. Each component is 0 to 100.

**Input:** workOrderID  
**Output:** SLAScore record (totalScore 0 to 100)

```text
PROCEDURE SLAScore.calculateScore(workOrderID)

    SET workOrder = Repository.getWorkOrder(workOrderID)
    SET ticket = Repository.getTicket(workOrder.ticketID)

    // 1. Resolution time against SLA target
    SET hours = CALL WorkOrder.calculateResolutionTime(workOrderID)
    SET target = SLA_TARGET_HOURS[ticket.suggestedPriority]

    IF hours <= target THEN
        SET resolutionScore = 100
    ELSE
        SET resolutionScore = MAX(0, 100 - 100 * (hours - target) / target)
    END IF

    // 2. Student rating
    SET feedback = Repository.getFeedbackByTicket(ticket.ticketID)

    IF feedback IS NULL THEN
        // Neutral score until the student rates
        SET ratingScore = NEUTRAL_RATING_SCORE
    ELSE
        SET ratingScore = feedback.rating * 20
    END IF

    // 3. Rework
    SET reworkScore = MAX(0, 100 - REWORK_PENALTY * workOrder.reworkCount)

    // 4. Proof of purchase compliance
    SET proofs = Repository.getProofs(workOrderID)

    IF proofs IS EMPTY THEN
        SET complianceScore = 100
    ELSE
        SET complianceScore = 100 * COUNT(proofs WHERE checkStatus = "Valid") / COUNT(proofs)
    END IF

    // Weighted total
    SET totalScore = W_RES * resolutionScore
                   + W_RATING * ratingScore
                   + W_REWORK * reworkScore
                   + W_COMP * complianceScore

    // Update the record if it already exists
    SET record = Repository.getScoreByWorkOrder(workOrderID)

    IF record IS NULL THEN
        SET record = NEW SLAScore(workOrder.contractorID, workOrderID)
    END IF

    SET record.resolutionScore = resolutionScore
    SET record.ratingScore = ratingScore
    SET record.reworkScore = reworkScore
    SET record.complianceScore = complianceScore
    SET record.totalScore = ROUND(totalScore, 2)

    Repository.save(record)

    RETURN record

END PROCEDURE
```

---

### 5.7.8 SLAScore.getContractorScore(contractorID)

**Purpose:** Return the average score of a contractor over all scored work orders.

**Input:** contractorID  
**Output:** Average totalScore and number of jobs, or NULL

```text
PROCEDURE SLAScore.getContractorScore(contractorID)

    SET scores = Repository.getScoresByContractor(contractorID)

    IF scores IS EMPTY THEN
        RETURN NULL
    END IF

    SET sum = 0

    FOR EACH s IN scores
        SET sum = sum + s.totalScore
    END FOR

    RETURN (ROUND(sum / COUNT(scores), 2), COUNT(scores))

END PROCEDURE
```

---

### Design Parameters Used (from configuration file)

| Parameter | Used by |
|-----------|---------|
| ALLOWED_PAYMENT_TRANSITIONS | updatePaymentStatus |
| SLA_TARGET_HOURS | SLAScore.calculateScore |
| NEUTRAL_RATING_SCORE | SLAScore.calculateScore |
| REWORK_PENALTY | SLAScore.calculateScore |
| W_RES, W_RATING, W_REWORK, W_COMP | SLAScore.calculateScore |

**End of Payment & SLA Scoring PDL (Subsystem 5.0).**
