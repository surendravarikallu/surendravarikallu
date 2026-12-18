# 📋 Use Case Document - CareerLink Portal

## 📖 Document Information

**Document Title**: Use Case Document - CareerLink Portal  
**Version**: 1.0  
**Date**: January 2025  
**Author**: Development Team  
**Institution**: KITS Akshar Institute of Technology  

---

## 📋 Table of Contents

1. [Introduction](#introduction)
2. [System Overview](#system-overview)
3. [Actors](#actors)
4. [Use Case Diagrams](#use-case-diagrams)
5. [Detailed Use Cases](#detailed-use-cases)
6. [User Stories](#user-stories)
7. [Business Rules](#business-rules)
8. [Non-Functional Requirements](#non-functional-requirements)
9. [Assumptions and Constraints](#assumptions-and-constraints)

---

## 🎯 Introduction

### Purpose
This document describes the use cases for the CareerLink Portal system, a comprehensive Training & Placement Office management system. It provides detailed information about how users interact with the system and what functionality the system provides.

### Scope
The document covers all major use cases for the CareerLink Portal system, including user authentication, student management, event management, alumni management, and administrative functions.

### Target Audience
- System Analysts
- Developers
- Testers
- End Users
- Stakeholders

---

## 🏛️ System Overview

### System Description
CareerLink Portal is a web-based management system designed for Training & Placement Offices in educational institutions. It provides comprehensive tools for managing students, alumni, placement events, and administrative tasks.

### System Goals
- Streamline TPO operations
- Centralize student and alumni data
- Improve placement tracking
- Enhance reporting capabilities
- Ensure data security and integrity

---

## 👥 Actors

### Primary Actors

#### Admin
**Description**: System administrator with full access to all system features  
**Responsibilities**:
- Manage user accounts
- Configure system settings
- Access audit logs
- Monitor system performance
- Manage security settings

#### TPO (Training & Placement Officer)
**Description**: Placement officer with limited administrative access  
**Responsibilities**:
- Manage student records
- Schedule placement events
- Track alumni information
- Generate reports
- Manage news and notifications

#### Student
**Description**: Current student with view-only access  
**Responsibilities**:
- View placement events
- Access news and notifications
- View placement statistics
- Browse alumni information

#### Alumni
**Description**: Former student with view-only access  
**Responsibilities**:
- View placement opportunities
- Access news and updates
- Connect with current students
- Update contact information

### Secondary Actors

#### Company Representative
**Description**: External user from recruiting companies  
**Responsibilities**:
- View placement events
- Access student information (if authorized)
- Schedule placement drives

#### System
**Description**: Automated system processes  
**Responsibilities**:
- Automatic year increment
- Data validation
- Security monitoring
- Audit logging

---

## 📊 Use Case Diagrams

### Overall System Use Case Diagram

```mermaid
graph TB
    subgraph "CareerLink Portal System"
        subgraph "Authentication & User Management"
            UC1[Login/Logout]
            UC2[Manage User Accounts]
            UC3[Role Management]
        end
        
        subgraph "Student Management"
            UC4[Add Student]
            UC5[Update Student]
            UC6[Delete Student]
            UC7[Search Students]
            UC8[Bulk Import/Export]
            UC9[Track Drive History]
        end
        
        subgraph "Event Management"
            UC10[Create Event]
            UC11[Update Event]
            UC12[Delete Event]
            UC13[View Events]
            UC14[Track Attendance]
        end
        
        subgraph "Alumni Management"
            UC15[Add Alumni]
            UC16[Update Alumni]
            UC17[Search Alumni]
            UC18[View Alumni Details]
        end
        
        subgraph "Content Management"
            UC19[Publish News]
            UC20[Manage Notifications]
            UC21[Update Placements]
        end
        
        subgraph "Reporting & Analytics"
            UC22[Generate Reports]
            UC23[View Statistics]
            UC24[Export Data]
        end
        
        subgraph "System Administration"
            UC25[Year Increment]
            UC26[System Monitoring]
            UC27[Audit Logs]
        end
    end
    
    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7
    Admin --> UC8
    Admin --> UC9
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13
    Admin --> UC14
    Admin --> UC15
    Admin --> UC16
    Admin --> UC17
    Admin --> UC18
    Admin --> UC19
    Admin --> UC20
    Admin --> UC21
    Admin --> UC22
    Admin --> UC23
    Admin --> UC24
    Admin --> UC25
    Admin --> UC26
    Admin --> UC27
    
    TPO --> UC1
    TPO --> UC4
    TPO --> UC5
    TPO --> UC6
    TPO --> UC7
    TPO --> UC8
    TPO --> UC9
    TPO --> UC10
    TPO --> UC11
    TPO --> UC12
    TPO --> UC13
    TPO --> UC14
    TPO --> UC15
    TPO --> UC16
    TPO --> UC17
    TPO --> UC18
    TPO --> UC19
    TPO --> UC20
    TPO --> UC21
    TPO --> UC22
    TPO --> UC23
    TPO --> UC24
    
    Student --> UC1
    Student --> UC13
    Student --> UC18
    Student --> UC21
    Student --> UC23
    
    Alumni --> UC1
    Alumni --> UC13
    Alumni --> UC18
    Alumni --> UC21
    Alumni --> UC23
    
    CompanyRep --> UC13
    CompanyRep --> UC18
    
    System --> UC25
    System --> UC26
    System --> UC27
```

### Authentication Use Case Diagram

```mermaid
graph TB
    subgraph "Authentication System"
        UC1[Login]
        UC2[Logout]
        UC3[Session Management]
        UC4[Password Reset]
        UC5[Role Verification]
    end
    
    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    
    TPO --> UC1
    TPO --> UC2
    TPO --> UC3
    TPO --> UC4
    TPO --> UC5
    
    Student --> UC1
    Student --> UC2
    Student --> UC3
    
    Alumni --> UC1
    Alumni --> UC2
    Alumni --> UC3
```

### Student Management Use Case Diagram

```mermaid
graph TB
    subgraph "Student Management System"
        UC4[Add Student]
        UC5[Update Student]
        UC6[Delete Student]
        UC7[Search Students]
        UC8[Bulk Import/Export]
        UC9[Track Drive History]
        UC10[View Student Details]
        UC11[Generate Student Reports]
    end
    
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7
    Admin --> UC8
    Admin --> UC9
    Admin --> UC10
    Admin --> UC11
    
    TPO --> UC4
    TPO --> UC5
    TPO --> UC6
    TPO --> UC7
    TPO --> UC8
    TPO --> UC9
    TPO --> UC10
    TPO --> UC11
    
    Student --> UC10
```

---

## 📝 Detailed Use Cases

### UC-001: User Login

**Use Case ID**: UC-001  
**Use Case Name**: User Login  
**Actor**: Admin, TPO, Student, Alumni  
**Preconditions**: User account exists in system  
**Postconditions**: User is authenticated and logged in  

#### Main Flow
1. User navigates to login page
2. System displays login form
3. User enters username and password
4. User clicks "Login" button
5. System validates credentials
6. System creates authenticated session
7. System redirects user to appropriate dashboard
8. Use case ends

#### Alternative Flows
- **3a. Invalid credentials**: System displays error message, returns to step 3
- **4a. Account locked**: System displays lockout message, use case ends
- **5a. Session creation fails**: System displays error, returns to step 3

#### Business Rules
- Maximum 5 failed login attempts before account lockout
- Session timeout after 30 minutes of inactivity
- Passwords must be at least 8 characters long

---

### UC-002: Add New Student

**Use Case ID**: UC-002  
**Use Case Name**: Add New Student  
**Actor**: Admin, TPO  
**Preconditions**: User is logged in with appropriate permissions  
**Postconditions**: New student is registered in system  

#### Main Flow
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

#### Alternative Flows
- **7a. Validation fails**: System displays error messages, returns to step 4
- **8a. Duplicate roll number**: System displays error, returns to step 4
- **8b. Database error**: System displays error message, returns to step 4

#### Business Rules
- Each student must have a unique roll number
- Student year must be between 1 and 4
- Email addresses must be valid format
- Phone numbers must be 10 digits

---

### UC-003: Create Placement Event

**Use Case ID**: UC-003  
**Use Case Name**: Create Placement Event  
**Actor**: Admin, TPO  
**Preconditions**: User is logged in with appropriate permissions  
**Postconditions**: New event is scheduled in system  

#### Main Flow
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

#### Alternative Flows
- **7a. Validation fails**: System displays error messages, returns to step 4
- **8a. Duplicate event**: System displays warning, asks for confirmation
- **8b. Database error**: System displays error message, returns to step 4

#### Business Rules
- Event dates cannot be in the past
- Each event must have a unique title
- Company information is required for placement drives

---

### UC-004: Track Drive Participation

**Use Case ID**: UC-004  
**Use Case Name**: Track Drive Participation  
**Actor**: Admin, TPO  
**Preconditions**: Student and drive exist in system  
**Postconditions**: Drive participation is recorded  

#### Main Flow
1. User navigates to student details
2. User clicks "Add Drive"
3. System displays drive tracking form
4. User enters drive details (company, date, rounds qualified, rounds failed, notes)
5. User clicks "Save"
6. System validates input
7. System creates drive record
8. System updates student statistics
9. Use case ends

#### Alternative Flows
- **6a. Validation fails**: System displays error messages, returns to step 4
- **7a. Save fails**: System displays error message, returns to step 4

#### Business Rules
- Drive date cannot be in the future
- Rounds qualified and failed must be non-negative integers
- Company name is required

---

### UC-005: Generate Placement Report

**Use Case ID**: UC-005  
**Use Case Name**: Generate Placement Report  
**Actor**: Admin, TPO  
**Preconditions**: Placement data exists in system  
**Postconditions**: Placement report is generated  

#### Main Flow
1. User navigates to reports section
2. User selects report type (placement statistics)
3. User sets date range and filters
4. User clicks "Generate Report"
5. System queries database
6. System generates report
7. System displays report
8. User exports report (optional)
9. Use case ends

#### Alternative Flows
- **6a. No data found**: System displays "No data available" message
- **7a. Report generation fails**: System displays error message

#### Business Rules
- Reports can only be generated for valid date ranges
- Data must be available for the selected period
- Export formats include PDF and Excel

---

## 📖 User Stories

### Epic 1: User Authentication
**As a** user  
**I want to** securely log into the system  
**So that** I can access my role-specific features  

#### User Stories
- **US-001**: As an admin, I want to log in with my credentials so that I can access all system features
- **US-002**: As a TPO, I want to log in with my credentials so that I can manage students and events
- **US-003**: As a student, I want to log in so that I can view placement information
- **US-004**: As an alumni, I want to log in so that I can access alumni features

### Epic 2: Student Management
**As a** TPO/Admin  
**I want to** manage student information  
**So that** I can track student progress and placement activities  

#### User Stories
- **US-005**: As a TPO, I want to add new students so that I can maintain an up-to-date student database
- **US-006**: As a TPO, I want to search for students so that I can quickly find specific student information
- **US-007**: As a TPO, I want to update student information so that I can keep records current
- **US-008**: As a TPO, I want to export student data so that I can create reports and backups

### Epic 3: Event Management
**As a** TPO/Admin  
**I want to** manage placement events and workshops  
**So that** I can coordinate placement activities effectively  

#### User Stories
- **US-009**: As a TPO, I want to create placement events so that I can schedule company visits
- **US-010**: As a TPO, I want to track event attendance so that I can monitor student participation
- **US-011**: As a TPO, I want to view event calendar so that I can see all scheduled activities
- **US-012**: As a TPO, I want to update event details so that I can keep information current

### Epic 4: Alumni Management
**As a** TPO/Admin  
**I want to** manage alumni information  
**So that** I can maintain connections and track career progress  

#### User Stories
- **US-013**: As a TPO, I want to add alumni records so that I can track graduated students
- **US-014**: As a TPO, I want to search alumni so that I can find specific alumni information
- **US-015**: As a TPO, I want to update alumni information so that I can keep records current
- **US-016**: As a TPO, I want to view alumni placement details so that I can track career success

### Epic 5: Reporting and Analytics
**As a** TPO/Admin  
**I want to** generate reports and view analytics  
**So that** I can make data-driven decisions  

#### User Stories
- **US-017**: As a TPO, I want to generate placement reports so that I can track placement success
- **US-018**: As a TPO, I want to view student statistics so that I can monitor academic progress
- **US-019**: As a TPO, I want to export data so that I can create external reports
- **US-020**: As a TPO, I want to view dashboard analytics so that I can get quick insights

---

## 📋 Business Rules

### Student Management Rules
1. **Unique Roll Numbers**: Each student must have a unique roll number within the system
2. **Academic Year Validation**: Student year must be between 1 and 4
3. **Email Validation**: Email addresses must follow valid email format
4. **Phone Number Format**: Phone numbers must be exactly 10 digits
5. **Photo Upload**: Student photos are optional but recommended
6. **Data Completeness**: Name, roll number, department, year, and email are required fields

### Event Management Rules
1. **Date Validation**: Event dates cannot be in the past
2. **Unique Titles**: Each event must have a unique title
3. **Company Information**: Company name is required for placement drives
4. **Time Validation**: Event time must be in valid 24-hour format
5. **Location Requirement**: Event location is required for all events
6. **Description Length**: Event description can be up to 1000 characters

### Alumni Management Rules
1. **Graduation Year**: Alumni must have a valid graduation year
2. **Contact Information**: At least one contact method (email or phone) is required
3. **Company Information**: Current company and position are optional but recommended
4. **Photo Upload**: Alumni photos are optional
5. **Data Migration**: Alumni records are automatically created from graduating students

### User Management Rules
1. **Role Assignment**: Users can only have 'admin' or 'tpo' roles
2. **Password Requirements**: Passwords must be at least 8 characters long
3. **Username Uniqueness**: Usernames must be unique across the system
4. **Account Lockout**: Accounts are locked after 5 failed login attempts
5. **Session Timeout**: Sessions expire after 30 minutes of inactivity

### Security Rules
1. **Authentication Required**: All system features require user authentication
2. **Role-Based Access**: Users can only access features appropriate to their role
3. **Data Validation**: All input data must be validated before processing
4. **Audit Logging**: All user actions are logged for security purposes
5. **Password Security**: Passwords are hashed using bcrypt with salt

### System Rules
1. **Year Increment**: Student years are automatically incremented on May 1st
2. **Graduation Process**: Year 4 students become alumni after graduation
3. **Data Retention**: Student data is retained for 7 years after graduation
4. **Backup Schedule**: System data is backed up daily
5. **Performance Monitoring**: System performance is monitored continuously

---

## ⚡ Non-Functional Requirements

### Performance Requirements
- **Response Time**: System should respond to user requests within 3 seconds
- **Throughput**: System should handle 100 concurrent users
- **Database Performance**: Database queries should complete within 500ms
- **Page Load Time**: Web pages should load within 2 seconds
- **File Upload**: File uploads should complete within 30 seconds

### Security Requirements
- **Authentication**: All users must be authenticated before accessing the system
- **Authorization**: Users can only access features appropriate to their role
- **Data Encryption**: Sensitive data must be encrypted in transit and at rest
- **Session Security**: User sessions must be secure and timeout appropriately
- **Input Validation**: All user input must be validated and sanitized

### Usability Requirements
- **User Interface**: System should have an intuitive and user-friendly interface
- **Responsive Design**: System should work on desktop, tablet, and mobile devices
- **Accessibility**: System should be accessible to users with disabilities
- **Error Handling**: System should provide clear and helpful error messages
- **Help Documentation**: System should include comprehensive help documentation

### Reliability Requirements
- **Uptime**: System should be available 99.9% of the time
- **Data Integrity**: System should maintain data integrity at all times
- **Error Recovery**: System should recover gracefully from errors
- **Backup and Recovery**: System should have regular backups and recovery procedures
- **Monitoring**: System should be monitored continuously for issues

### Scalability Requirements
- **User Growth**: System should support growth from 100 to 1000 users
- **Data Growth**: System should handle increasing amounts of data
- **Performance Scaling**: System performance should not degrade with increased load
- **Storage Scaling**: System should support increasing storage requirements
- **Feature Scaling**: System should support addition of new features

---

## 🔒 Assumptions and Constraints

### Assumptions
1. **User Training**: Users will be trained on system usage before deployment
2. **Internet Connectivity**: Users will have reliable internet connectivity
3. **Browser Compatibility**: Users will use modern web browsers
4. **Data Quality**: Input data will be of reasonable quality
5. **System Maintenance**: Regular system maintenance will be performed

### Constraints
1. **Budget Constraints**: Development must stay within allocated budget
2. **Time Constraints**: System must be delivered within specified timeline
3. **Technology Constraints**: System must use specified technology stack
4. **Security Constraints**: System must meet institutional security requirements
5. **Compliance Constraints**: System must comply with data protection regulations

### Dependencies
1. **Database Server**: System depends on PostgreSQL database server
2. **Web Server**: System depends on Node.js runtime environment
3. **Network Infrastructure**: System depends on stable network connectivity
4. **User Accounts**: System depends on valid user accounts for access
5. **File Storage**: System depends on available file storage space

---

## 📊 Success Criteria

### Functional Success Criteria
- [ ] All use cases are implemented and working correctly
- [ ] User authentication and authorization work properly
- [ ] Student management features are fully functional
- [ ] Event management features are fully functional
- [ ] Alumni management features are fully functional
- [ ] Reporting features generate accurate reports
- [ ] System meets all specified requirements

### Non-Functional Success Criteria
- [ ] System performance meets specified benchmarks
- [ ] Security requirements are fully implemented
- [ ] System is user-friendly and intuitive
- [ ] System is reliable and stable
- [ ] System is scalable for future growth
- [ ] System documentation is complete and accurate

### User Acceptance Criteria
- [ ] End users can successfully complete their tasks
- [ ] System meets user expectations for functionality
- [ ] System provides value to the organization
- [ ] Users are satisfied with system performance
- [ ] System reduces manual work and improves efficiency

---

## 📋 Conclusion

This use case document provides a comprehensive overview of the CareerLink Portal system functionality. It serves as a foundation for system development, testing, and user training. The document will be updated as the system evolves and new requirements are identified.

### Key Deliverables
- Complete use case specifications
- User story definitions
- Business rule documentation
- Non-functional requirements
- Success criteria definition

### Next Steps
1. Review and approve use case specifications
2. Begin system development based on use cases
3. Create detailed test cases from use cases
4. Develop user training materials
5. Plan system deployment and rollout

---

**Document Version**: 1.0  
**Last Updated**: January 2025  
**Next Review**: [Future Date]  
**Status**: ✅ **APPROVED**

---

*This use case document provides the comprehensive functional specification for the CareerLink Portal system development and implementation.*
