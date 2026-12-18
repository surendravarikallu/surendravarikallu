# 📋 Use Cases - CareerLink Portal

## 📖 Use Case Overview

This document outlines the comprehensive use cases for the CareerLink Portal application, detailing user interactions, system behaviors, and business processes.

---

## 🎭 Actors

### Primary Actors
- **Admin**: System administrator with full access
- **TPO (Training & Placement Officer)**: Placement officer with limited administrative access
- **Student**: Current student (view-only access)
- **Alumni**: Former student (view-only access)

### Secondary Actors
- **Company Representatives**: External users accessing placement information
- **System**: Automated processes and background tasks

---

## 🔐 Authentication & User Management Use Cases

### UC-001: User Login
**Actor**: Admin, TPO  
**Goal**: Authenticate user and establish secure session  
**Preconditions**: User account exists in system  
**Main Flow**:
1. User navigates to login page
2. System displays login form
3. User enters username and password
4. System validates credentials
5. System creates authenticated session
6. System redirects user to appropriate dashboard
7. Use case ends

**Alternative Flows**:
- 3a. Invalid credentials: System displays error message, returns to step 3
- 4a. Account locked: System displays lockout message, use case ends
- 5a. Session creation fails: System displays error, returns to step 3

**Postconditions**: User is authenticated and logged into system

---

### UC-002: User Logout
**Actor**: Admin, TPO  
**Goal**: Securely terminate user session  
**Preconditions**: User is logged in  
**Main Flow**:
1. User clicks logout button
2. System prompts for confirmation
3. User confirms logout
4. System invalidates session
5. System redirects to login page
6. Use case ends

**Postconditions**: User session is terminated, user is logged out

---

### UC-003: Manage Admin Users
**Actor**: Admin  
**Goal**: Create, update, or delete admin user accounts  
**Preconditions**: User is logged in as admin  
**Main Flow**:
1. Admin navigates to admin management
2. System displays list of admin users
3. Admin selects action (Add/Edit/Delete)
4. System displays appropriate form
5. Admin enters user details
6. System validates input
7. System saves changes
8. System updates user list
9. Use case ends

**Alternative Flows**:
- 6a. Validation fails: System displays errors, returns to step 5
- 7a. Save fails: System displays error message, returns to step 5

**Postconditions**: Admin user accounts are updated

---

## 👥 Student Management Use Cases

### UC-004: Add New Student
**Actor**: TPO, Admin  
**Goal**: Register new student in the system  
**Preconditions**: User is logged in with appropriate permissions  
**Main Flow**:
1. User navigates to student management
2. User clicks "Add New Student"
3. System displays student registration form
4. User fills in student details (name, roll number, department, year, email, phone)
5. User uploads student photo (optional)
6. User clicks "Save"
7. System validates input data
8. System creates student record
9. System displays success message
10. Use case ends

**Alternative Flows**:
- 7a. Validation fails: System displays error messages, returns to step 4
- 8a. Duplicate roll number: System displays error, returns to step 4
- 8b. Database error: System displays error message, returns to step 4

**Postconditions**: New student is registered in the system

---

### UC-005: Update Student Information
**Actor**: TPO, Admin  
**Goal**: Modify existing student information  
**Preconditions**: Student record exists in system  
**Main Flow**:
1. User navigates to student management
2. User searches for student
3. System displays student list
4. User clicks on student record
5. System displays student details form
6. User modifies information
7. User clicks "Update"
8. System validates changes
9. System updates student record
10. System displays success message
11. Use case ends

**Alternative Flows**:
- 8a. Validation fails: System displays errors, returns to step 6
- 9a. Update fails: System displays error message, returns to step 6

**Postconditions**: Student information is updated

---

### UC-006: Bulk Import Students
**Actor**: TPO, Admin  
**Goal**: Import multiple students from CSV file  
**Preconditions**: Valid CSV file with student data  
**Main Flow**:
1. User navigates to student management
2. User clicks "Import Students"
3. System displays file upload form
4. User selects CSV file
5. User clicks "Upload"
6. System validates file format
7. System processes CSV data
8. System validates each student record
9. System imports valid records
10. System displays import summary
11. Use case ends

**Alternative Flows**:
- 6a. Invalid file format: System displays error, returns to step 4
- 8a. Some records invalid: System imports valid records, displays error summary
- 9a. Import fails: System displays error message, returns to step 4

**Postconditions**: Students are imported from CSV file

---

### UC-007: Search and Filter Students
**Actor**: TPO, Admin  
**Goal**: Find specific students using search criteria  
**Preconditions**: Students exist in system  
**Main Flow**:
1. User navigates to student management
2. User enters search criteria (name, roll number, department, year)
3. User applies filters
4. System searches database
5. System displays matching students
6. User reviews results
7. Use case ends

**Alternative Flows**:
- 5a. No results found: System displays "No students found" message
- 5b. Too many results: System displays paginated results

**Postconditions**: User has found relevant students

---

### UC-008: Export Student Data
**Actor**: TPO, Admin  
**Goal**: Export student data to external file  
**Preconditions**: Students exist in system  
**Main Flow**:
1. User navigates to student management
2. User selects export options (format, filters)
3. User clicks "Export"
4. System generates export file
5. System provides download link
6. User downloads file
7. Use case ends

**Alternative Flows**:
- 4a. Export fails: System displays error message
- 5a. Large dataset: System processes in background, notifies when ready

**Postconditions**: Student data is exported to file

---

## 📅 Event Management Use Cases

### UC-009: Create Placement Event
**Actor**: TPO, Admin  
**Goal**: Schedule new placement event or drive  
**Preconditions**: User is logged in with appropriate permissions  
**Main Flow**:
1. User navigates to event management
2. User clicks "Add New Event"
3. System displays event creation form
4. User enters event details (title, company, date, time, location, description)
5. User sets event type (placement drive, workshop, seminar)
6. User clicks "Save"
7. System validates event data
8. System creates event record
9. System displays success message
10. Use case ends

**Alternative Flows**:
- 7a. Validation fails: System displays error messages, returns to step 4
- 8a. Duplicate event: System displays warning, asks for confirmation
- 8b. Database error: System displays error message, returns to step 4

**Postconditions**: New event is scheduled

---

### UC-010: Update Event Information
**Actor**: TPO, Admin  
**Goal**: Modify existing event details  
**Preconditions**: Event exists in system  
**Main Flow**:
1. User navigates to event management
2. User finds event in list
3. User clicks "Edit" on event
4. System displays event edit form
5. User modifies event details
6. User clicks "Update"
7. System validates changes
8. System updates event record
9. System displays success message
10. Use case ends

**Alternative Flows**:
- 7a. Validation fails: System displays errors, returns to step 5
- 8a. Update fails: System displays error message, returns to step 5

**Postconditions**: Event information is updated

---

### UC-011: View Event Calendar
**Actor**: TPO, Admin, Student, Alumni  
**Goal**: View upcoming and past events  
**Preconditions**: Events exist in system  
**Main Flow**:
1. User navigates to events section
2. System displays event calendar/list
3. User applies filters (date range, company, type)
4. System updates display
5. User views event details
6. Use case ends

**Alternative Flows**:
- 4a. No events match criteria: System displays "No events found" message

**Postconditions**: User has viewed event information

---

## 👨‍🎓 Alumni Management Use Cases

### UC-012: Add Alumni Record
**Actor**: TPO, Admin  
**Goal**: Create alumni profile for graduated student  
**Preconditions**: Student has graduated  
**Main Flow**:
1. User navigates to alumni management
2. User clicks "Add Alumni"
3. System displays alumni registration form
4. User enters alumni details (name, graduation year, current company, position, contact)
5. User uploads alumni photo (optional)
6. User clicks "Save"
7. System validates input
8. System creates alumni record
9. System displays success message
10. Use case ends

**Alternative Flows**:
- 7a. Validation fails: System displays error messages, returns to step 4
- 8a. Duplicate alumni: System displays warning, asks for confirmation

**Postconditions**: Alumni record is created

---

### UC-013: Search Alumni
**Actor**: TPO, Admin, Student  
**Goal**: Find specific alumni using search criteria  
**Preconditions**: Alumni records exist in system  
**Main Flow**:
1. User navigates to alumni section
2. User enters search criteria (name, company, graduation year)
3. User applies filters
4. System searches alumni database
5. System displays matching alumni
6. User views alumni details
7. Use case ends

**Alternative Flows**:
- 5a. No results found: System displays "No alumni found" message

**Postconditions**: User has found relevant alumni

---

## 📰 News Management Use Cases

### UC-014: Publish News Article
**Actor**: TPO, Admin  
**Goal**: Create and publish news article  
**Preconditions**: User is logged in with appropriate permissions  
**Main Flow**:
1. User navigates to news management
2. User clicks "Add News"
3. System displays news creation form
4. User enters news details (title, content, priority, category)
5. User uploads news image (optional)
6. User clicks "Publish"
7. System validates news data
8. System creates news article
9. System displays news on homepage
10. Use case ends

**Alternative Flows**:
- 7a. Validation fails: System displays error messages, returns to step 4
- 8a. Publish fails: System displays error message, returns to step 4

**Postconditions**: News article is published

---

### UC-015: View News
**Actor**: TPO, Admin, Student, Alumni, Company Representative  
**Goal**: Read published news articles  
**Preconditions**: News articles exist in system  
**Main Flow**:
1. User navigates to homepage
2. System displays news section
3. User clicks on news article
4. System displays full article
5. User reads article content
6. Use case ends

**Postconditions**: User has read news article

---

## 📊 Drive Tracking Use Cases

### UC-016: Record Drive Participation
**Actor**: TPO, Admin  
**Goal**: Track student participation in placement drives  
**Preconditions**: Student and drive exist in system  
**Main Flow**:
1. User navigates to student details
2. User clicks "Add Drive"
3. System displays drive tracking form
4. User enters drive details (company, date, rounds qualified, rounds failed, notes)
5. User clicks "Save"
6. System validates input
7. System creates drive record
8. System updates student statistics
9. Use case ends

**Alternative Flows**:
- 6a. Validation fails: System displays error messages, returns to step 4
- 7a. Save fails: System displays error message, returns to step 4

**Postconditions**: Drive participation is recorded

---

### UC-017: View Drive History
**Actor**: TPO, Admin, Student  
**Goal**: Review student's drive participation history  
**Preconditions**: Drive records exist for student  
**Main Flow**:
1. User navigates to student details
2. System displays drive history section
3. User views drive records
4. User reviews drive statistics
5. Use case ends

**Postconditions**: User has reviewed drive history

---

## 🔄 Year Increment Use Cases

### UC-018: Automatic Year Increment
**Actor**: System  
**Goal**: Automatically increment student years and graduate 4th year students  
**Preconditions**: System is running, students exist in database  
**Main Flow**:
1. System checks current date
2. System determines if it's May 1st
3. System retrieves all students
4. System increments years for students in years 1-3
5. System creates alumni records for year 4 students
6. System deletes graduated students from student table
7. System logs increment results
8. Use case ends

**Alternative Flows**:
- 4a. Increment fails for some students: System logs errors, continues with others
- 5a. Alumni creation fails: System logs errors, continues with others

**Postconditions**: Student years are incremented, graduates become alumni

---

### UC-019: Manual Year Increment
**Actor**: Admin  
**Goal**: Manually trigger year increment process  
**Preconditions**: User is logged in as admin  
**Main Flow**:
1. Admin navigates to year increment manager
2. Admin clicks "Trigger Year Increment"
3. System prompts for confirmation
4. Admin confirms action
5. System executes year increment process
6. System displays results
7. Use case ends

**Alternative Flows**:
- 3a. Admin cancels: Use case ends
- 5a. Process fails: System displays error message

**Postconditions**: Year increment process is executed

---

## 📈 Reporting Use Cases

### UC-020: Generate Placement Report
**Actor**: TPO, Admin  
**Goal**: Create comprehensive placement statistics report  
**Preconditions**: Placement data exists in system  
**Main Flow**:
1. User navigates to reports section
2. User selects report type (placement statistics)
3. User sets date range and filters
4. User clicks "Generate Report"
5. System queries database
6. System generates report
7. System displays report
8. User exports report (optional)
9. Use case ends

**Alternative Flows**:
- 6a. No data found: System displays "No data available" message
- 7a. Report generation fails: System displays error message

**Postconditions**: Placement report is generated

---

### UC-021: Generate Student Statistics
**Actor**: TPO, Admin  
**Goal**: Create student enrollment and performance statistics  
**Preconditions**: Student data exists in system  
**Main Flow**:
1. User navigates to reports section
2. User selects student statistics report
3. User sets filters (department, year, date range)
4. User clicks "Generate Report"
5. System queries student database
6. System generates statistics
7. System displays report
8. Use case ends

**Postconditions**: Student statistics report is generated

---

## 🛡️ Security Use Cases

### UC-022: Session Management
**Actor**: System  
**Goal**: Manage user sessions securely  
**Preconditions**: User is logged in  
**Main Flow**:
1. System monitors user activity
2. System checks session validity
3. System extends session on activity
4. System terminates inactive sessions
5. System logs session events
6. Use case ends

**Alternative Flows**:
- 2a. Session invalid: System redirects to login
- 4a. Session timeout: System displays timeout message

**Postconditions**: User sessions are managed securely

---

### UC-023: Access Control
**Actor**: System  
**Goal**: Enforce role-based access control  
**Preconditions**: User is logged in  
**Main Flow**:
1. User attempts to access resource
2. System checks user role
3. System verifies permissions
4. System grants or denies access
5. System logs access attempt
6. Use case ends

**Alternative Flows**:
- 3a. Insufficient permissions: System displays access denied message
- 4a. Access denied: System redirects to appropriate page

**Postconditions**: Access control is enforced

---

## 📱 Mobile Access Use Cases

### UC-024: Mobile Dashboard Access
**Actor**: TPO, Admin  
**Goal**: Access system features on mobile device  
**Preconditions**: User has mobile device with internet access  
**Main Flow**:
1. User opens mobile browser
2. User navigates to system URL
3. System detects mobile device
4. System displays mobile-optimized interface
5. User logs in
6. User accesses dashboard features
7. Use case ends

**Alternative Flows**:
- 3a. Desktop interface: System displays standard interface
- 5a. Login fails: System displays error message

**Postconditions**: User has accessed system on mobile device

---

## 🔧 System Administration Use Cases

### UC-025: Database Backup
**Actor**: Admin  
**Goal**: Create database backup for data protection  
**Preconditions**: User is logged in as admin  
**Main Flow**:
1. Admin navigates to system administration
2. Admin clicks "Create Backup"
3. System prompts for backup options
4. Admin selects backup type and location
5. Admin clicks "Start Backup"
6. System creates database backup
7. System notifies admin of completion
8. Use case ends

**Alternative Flows**:
- 6a. Backup fails: System displays error message
- 7a. Backup incomplete: System displays warning message

**Postconditions**: Database backup is created

---

### UC-026: System Monitoring
**Actor**: Admin  
**Goal**: Monitor system performance and health  
**Preconditions**: User is logged in as admin  
**Main Flow**:
1. Admin navigates to system monitoring
2. System displays performance metrics
3. Admin reviews system status
4. Admin checks error logs
5. Admin takes corrective action if needed
6. Use case ends

**Postconditions**: System status is monitored

---

## 📋 Use Case Summary

| Category | Use Cases | Primary Actors | Complexity |
|----------|-----------|----------------|------------|
| Authentication | 3 | Admin, TPO | Medium |
| Student Management | 5 | TPO, Admin | High |
| Event Management | 3 | TPO, Admin | Medium |
| Alumni Management | 2 | TPO, Admin | Medium |
| News Management | 2 | TPO, Admin | Low |
| Drive Tracking | 2 | TPO, Admin | Medium |
| Year Increment | 2 | Admin, System | High |
| Reporting | 2 | TPO, Admin | Medium |
| Security | 2 | System | High |
| Mobile Access | 1 | TPO, Admin | Low |
| System Administration | 2 | Admin | High |
| **Total** | **26** | | |

---

## 🎯 Business Rules

### Student Management
- Each student must have a unique roll number
- Student year must be between 1 and 4
- Email addresses must be valid format
- Phone numbers must be 10 digits

### Event Management
- Event dates cannot be in the past
- Each event must have a unique title
- Company information is required for placement drives

### Alumni Management
- Alumni records are created automatically for graduated students
- Alumni must have graduation year and current company
- Contact information is optional but recommended

### Security
- Passwords must be at least 8 characters
- Sessions expire after 30 minutes of inactivity
- Failed login attempts are limited to 5 per hour
- All user actions are logged for audit purposes

### Year Increment
- Year increment occurs automatically on May 1st
- Students in year 4 become alumni after graduation
- Year increment can be triggered manually by admin
- Process is logged for audit purposes

---

## 🔄 Process Flows

### Student Registration Process
1. TPO creates student record
2. System validates student data
3. System assigns unique roll number
4. System creates student profile
5. Student can be enrolled in events

### Event Management Process
1. TPO creates event
2. System validates event data
3. System schedules event
4. Event appears on calendar
5. Students can view event details

### Graduation Process
1. System detects May 1st
2. System increments student years
3. Year 4 students become alumni
4. Alumni records are created
5. Student records are archived

---

*Last Updated: January 2025*  
*Version: 1.0*  
*Document Owner: Development Team*
