# COBOL Legacy System Documentation

This documentation covers the legacy COBOL-based Student Account Management System. The system manages student account operations including balance inquiries, credit transactions, and debit transactions.

---

## System Overview

The Student Account Management System is a menu-driven COBOL application that provides core functionality for managing student financial accounts. It follows a modular architecture with three primary components:

1. **Main Program** - User interface and control flow
2. **Operations Module** - Business logic for account transactions
3. **Data Module** - Data persistence and storage management

---

## COBOL Files Documentation

### 1. **main.cob** - Main Program
**Location:** `src/cobol/main.cob`

**Purpose:**
Serves as the entry point and primary user interface for the Student Account Management System. Implements the main menu loop and routes user requests to appropriate operational modules.

**Key Functions:**
- Display interactive menu with four options:
  - Option 1: View current account balance
  - Option 2: Credit an account (deposit funds)
  - Option 3: Debit an account (withdraw funds)
  - Option 4: Exit the program
- Accept user input and validate choices (1-4)
- Route valid selections to the `Operations` module
- Provide user-friendly error messages for invalid entries
- Maintain continuous operation until user selects exit

**Key Variables:**
- `USER-CHOICE` (PIC 9) - Stores menu selection
- `CONTINUE-FLAG` (PIC X(3)) - Controls program loop ('YES' or 'NO')

**Business Rules:**
- Menu loop continues until user explicitly exits
- Only numeric choices 1-4 are valid
- Invalid selections display an error message and re-prompt the user
- Program terminates gracefully with a goodbye message

---

### 2. **operations.cob** - Operations Module
**Location:** `src/cobol/operations.cob`

**Purpose:**
Implements the core business logic for account operations. Handles balance inquiries, credit transactions (deposits), and debit transactions (withdrawals). Acts as an intermediary between the main program and the data storage module.

**Key Functions:**
- **TOTAL (View Balance):** Retrieves current account balance from data storage and displays it
- **CREDIT (Deposit Funds):** 
  - Prompts user for deposit amount
  - Retrieves current balance
  - Adds deposit amount to balance
  - Writes updated balance back to storage
  - Confirms transaction with new balance display
- **DEBIT (Withdraw Funds):**
  - Prompts user for withdrawal amount
  - Retrieves current balance
  - Validates sufficient funds exist (critical business rule)
  - Subtracts withdrawal amount if funds are available
  - Writes updated balance back to storage
  - Displays confirmation or insufficient funds message

**Key Variables:**
- `OPERATION-TYPE` (PIC X(6)) - Identifies which operation to perform ('TOTAL', 'CREDIT', 'DEBIT')
- `AMOUNT` (PIC 9(6)V99) - Stores transaction amount (supports up to 999,999.99)
- `FINAL-BALANCE` (PIC 9(6)V99) - Current account balance with decimal precision
- `PASSED-OPERATION` (PIC X(6)) - Receives operation type from main program

**Business Rules:**
- Balance is stored and retrieved from persistent data module
- Debit operations are only allowed when sufficient funds exist
- Insufficient fund conditions are handled gracefully with user notification
- All monetary amounts support two decimal places (cents)
- Maximum balance/transaction size: 999,999.99
- Credit operations always succeed (no upper limit validation)
- Debit operations fail if requested amount exceeds current balance

---

### 3. **data.cob** - Data Module
**Location:** `src/cobol/data.cob`

**Purpose:**
Manages persistent data storage for the Student Account Management System. Provides a simple but essential data persistence layer that maintains account balance state across operations and program invocations.

**Key Functions:**
- **READ Operation:** Retrieves the current stored balance and passes it to the calling module
- **WRITE Operation:** Stores an updated balance value to persistent storage

**Key Variables:**
- `STORAGE-BALANCE` (PIC 9(6)V99) - The persistent account balance with initial value of 1000.00
- `OPERATION-TYPE` (PIC X(6)) - Identifies operation type ('READ' or 'WRITE')
- `PASSED-OPERATION` (PIC X(6)) - Receives operation command from operations module
- `BALANCE` (PIC 9(6)V99) - Linkage section variable for data exchange

**Business Rules:**
- Initial account balance is set to 1000.00 (represents starting student account credit)
- Balance is maintained in WORKING-STORAGE (in-memory storage for this session)
- Storage-balance persists for the duration of the program execution
- Maximum balance value: 999,999.99 (6 digits before decimal, 2 after)
- Balance cannot be negative (enforced by operations module's debit validation)
- Data is lost when program terminates (no persistent file storage)

---

## Module Interaction Flow

```
┌─────────────────┐
│   main.cob      │
│  (Main Program) │
│  User Interface │
└────────┬────────┘
         │
         │ CALL Operations (operation type)
         │
         ▼
┌──────────────────────┐
│  operations.cob      │
│  (Operations Module) │
│  Business Logic      │
└────────┬─────────────┘
         │
         │ CALL DataProgram (READ/WRITE, balance)
         │
         ▼
┌─────────────────────┐
│   data.cob          │
│  (Data Module)      │
│  Data Persistence   │
└─────────────────────┘
```

---

## Student Account Business Rules Summary

### Account Initialization
- New student accounts start with a balance of 1000.00
- Maximum account balance: 999,999.99
- Accounts support decimal precision to two places (cents)

### Balance Inquiry Rules
- Students can check their account balance at any time
- Balance is retrieved from the system without modification
- Read operations do not incur charges

### Credit Rules (Deposits/Adding Funds)
- Students can deposit any amount (no upper limit per transaction)
- Credits are always processed successfully
- Updated balance is immediately reflected in the system

### Debit Rules (Withdrawals/Removing Funds)
- Students can only withdraw amounts up to their current balance
- Insufficient funds condition prevents the debit transaction
- Students are notified if their account lacks sufficient funds
- Failed debit attempts do not modify the account balance

### Data Integrity Rules
- Each operation (READ/WRITE) completes atomically within the session
- Balance state persists only during active program execution
- Balance is reset to default (1000.00) on program restart

---

## Modernization Considerations

This legacy COBOL system is a candidate for modernization. Key considerations:

1. **Data Persistence:** Current in-memory storage is lost on program termination. Modern implementation should use a database (SQL, NoSQL, etc.)

2. **User Interface:** Menu-driven text interface should be replaced with:
   - REST API endpoints
   - Web-based dashboard
   - Mobile app interface

3. **Architecture:** Consider microservices approach:
   - Separate account service
   - Transaction service
   - User authentication service

4. **Business Logic:** Current debit validation logic could be enhanced:
   - Transaction limits
   - Daily withdrawal caps
   - Hold/freeze account capabilities

5. **Error Handling:** Implement comprehensive error logging and monitoring

6. **Compliance:** Add audit trails for regulatory compliance

---

## Testing the System

### Test Case 1: View Balance
1. Run main.cob
2. Enter choice: 1
3. Expected output: "Current balance: 1000.00"

### Test Case 2: Credit Account
1. Run main.cob
2. Enter choice: 2
3. Enter credit amount: 500.00
4. Expected output: "Amount credited. New balance: 1500.00"

### Test Case 3: Debit Account (Sufficient Funds)
1. Run main.cob
2. Enter choice: 3
3. Enter debit amount: 200.00
4. Expected output: "Amount debited. New balance: 1300.00"

### Test Case 4: Debit Account (Insufficient Funds)
1. Run main.cob
2. Enter choice: 3
3. Enter debit amount: 2000.00
4. Expected output: "Insufficient funds for this debit."

---

## File Structure

```
/workspaces/26-modernize/
├── src/
│   └── cobol/
│       ├── main.cob          # Main program and user interface
│       ├── operations.cob     # Business logic for transactions
│       └── data.cob           # Data storage and persistence
├── docs/
│   └── README.md             # This documentation file
└── README.md                 # Project overview
```

---

**Last Updated:** 2026-12-08  
**System Status:** Legacy - Candidate for Modernization

---

## Application Data Flow - Sequence Diagram

The following Mermaid sequence diagram illustrates the typical data flow through the Student Account Management System:

```mermaid
sequenceDiagram
    actor User
    participant Main as main.cob<br/>(MainProgram)
    participant Ops as operations.cob<br/>(Operations)
    participant Data as data.cob<br/>(DataProgram)

    User->>Main: Start Program
    
    loop Menu Loop (Until Exit)
        Main->>User: Display Menu
        Main->>User: (1. View Balance, 2. Credit,<br/>3. Debit, 4. Exit)
        User->>Main: Enter Choice
        
        alt User Choice = 1 (View Balance)
            Main->>Ops: CALL 'Operations'<br/>USING 'TOTAL'
            Ops->>Data: CALL 'DataProgram'<br/>USING 'READ', FINAL-BALANCE
            Data->>Data: Retrieve STORAGE-BALANCE
            Data->>Ops: Return Current Balance
            Ops->>User: Display "Current balance: X.XX"
            Ops->>Main: GOBACK
            
        else User Choice = 2 (Credit Account)
            Main->>Ops: CALL 'Operations'<br/>USING 'CREDIT'
            Ops->>User: Prompt "Enter credit amount:"
            User->>Ops: Enter Amount
            Ops->>Data: CALL 'DataProgram'<br/>USING 'READ', FINAL-BALANCE
            Data->>Ops: Return Current Balance
            Ops->>Ops: ADD Amount TO FINAL-BALANCE
            Ops->>Data: CALL 'DataProgram'<br/>USING 'WRITE', FINAL-BALANCE
            Data->>Data: Store Updated Balance
            Data->>Ops: Confirm Write
            Ops->>User: Display "Amount credited.<br/>New balance: X.XX"
            Ops->>Main: GOBACK
            
        else User Choice = 3 (Debit Account)
            Main->>Ops: CALL 'Operations'<br/>USING 'DEBIT'
            Ops->>User: Prompt "Enter debit amount:"
            User->>Ops: Enter Amount
            Ops->>Data: CALL 'DataProgram'<br/>USING 'READ', FINAL-BALANCE
            Data->>Ops: Return Current Balance
            
            alt Sufficient Funds (Balance >= Amount)
                Ops->>Ops: SUBTRACT Amount FROM FINAL-BALANCE
                Ops->>Data: CALL 'DataProgram'<br/>USING 'WRITE', FINAL-BALANCE
                Data->>Data: Store Updated Balance
                Data->>Ops: Confirm Write
                Ops->>User: Display "Amount debited.<br/>New balance: X.XX"
                
            else Insufficient Funds (Balance < Amount)
                Ops->>User: Display "Insufficient funds<br/>for this debit."
            end
            
            Ops->>Main: GOBACK
            
        else User Choice = 4 (Exit)
            Main->>Main: MOVE 'NO' TO CONTINUE-FLAG
            Main->>User: Display "Exiting the program.<br/>Goodbye!"
            Main->>Main: STOP RUN
        end
    end
```

### Diagram Legend

- **User** - Student or account holder interacting with the system
- **main.cob (MainProgram)** - Entry point; manages menu loop and user navigation
- **operations.cob (Operations)** - Business logic layer; processes transactions
- **data.cob (DataProgram)** - Data persistence layer; manages account balance storage

### Key Data Flows Illustrated

1. **View Balance Flow:** Menu → Operations → Data (READ) → Display Balance
2. **Credit Flow:** Menu → Operations → Data (READ) → Calculate → Data (WRITE) → Display Confirmation
3. **Debit Flow:** Menu → Operations → Data (READ) → Validate Funds → Conditional Data (WRITE) → Display Result
4. **Exit Flow:** Menu → Termination

---
