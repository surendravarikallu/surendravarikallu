# 🧪 Test Cases - CareerLink Portal

## 📋 Test Case Overview

This document contains comprehensive test cases for the CareerLink Portal application, covering all major functionalities, user roles, and system components.

---

## 🔐 Authentication & Authorization Tests

### TC-AUTH-001: User Login - Valid Credentials
**Objective**: Verify successful login with valid credentials  
**Preconditions**: User exists in database  
**Test Steps**:
1. Navigate to login page
2. Enter valid username: `tpo_admin`
3. Enter valid password: `admin123`
4. Click "Login" button

**Expected Result**: 
- User is redirected to admin dashboard
- Session is created successfully
- User role is properly set

**Priority**: High  
**Status**: ✅ Pass

---

### TC-AUTH-002: User Login - Invalid Credentials
**Objective**: Verify login failure with invalid credentials  
**Preconditions**: User exists in database  
**Test Steps**:
1. Navigate to login page
2. Enter invalid username: `invalid_user`
3. Enter invalid password: `wrong_password`
4. Click "Login" button

**Expected Result**: 
- Error message displayed
- User remains on login page
- No session is created

**Priority**: High  
**Status**: ✅ Pass

---

### TC-AUTH-003: Role-Based Access Control - Admin Role
**Objective**: Verify admin user has full system access  
**Preconditions**: User logged in as admin  
**Test Steps**:
1. Login as admin user
2. Navigate to admin management section
3. Attempt to create new admin user
4. Access audit logs

**Expected Result**: 
- Admin can access all sections
- Admin management functions work
- Audit logs are accessible

**Priority**: High  
**Status**: ✅ Pass

---

### TC-AUTH-004: Role-Based Access Control - TPO Role
**Objective**: Verify TPO user has limited access  
**Preconditions**: User logged in as TPO  
**Test Steps**:
1. Login as TPO user
2. Navigate to admin management section
3. Attempt to access audit logs

**Expected Result**: 
- TPO can access student/event management
- Admin management access is denied
- Appropriate error messages shown

**Priority**: High  
**Status**: ✅ Pass

---

## 👥 Student Management Tests

### TC-STU-001: Add New Student
**Objective**: Verify successful student creation  
**Preconditions**: User logged in as TPO/Admin  
**Test Steps**:
1. Navigate to student management
2. Click "Add New Student"
3. Fill in required fields:
   - Name: "John Doe"
   - Roll Number: "21CS001"
   - Department: "CSE"
   - Year: "3"
   - Email: "john.doe@example.com"
4. Click "Save"

**Expected Result**: 
- Student is created successfully
- Success message displayed
- Student appears in student list

**Priority**: High  
**Status**: ✅ Pass

---

### TC-STU-002: Student Data Validation
**Objective**: Verify input validation for student data  
**Preconditions**: User logged in as TPO/Admin  
**Test Steps**:
1. Navigate to add student form
2. Leave required fields empty
3. Enter invalid email format
4. Enter invalid roll number format
5. Click "Save"

**Expected Result**: 
- Validation errors displayed
- Form submission prevented
- Specific error messages for each field

**Priority**: High  
**Status**: ✅ Pass

---

### TC-STU-003: Bulk Student Import
**Objective**: Verify CSV import functionality  
**Preconditions**: Valid CSV file prepared  
**Test Steps**:
1. Navigate to student management
2. Click "Import Students"
3. Select valid CSV file
4. Click "Upload"

**Expected Result**: 
- CSV is processed successfully
- Students are imported to database
- Import summary displayed

**Priority**: Medium  
**Status**: ✅ Pass

---

### TC-STU-004: Student Search and Filter
**Objective**: Verify student search functionality  
**Preconditions**: Students exist in database  
**Test Steps**:
1. Navigate to student list
2. Enter search term in search box
3. Select department filter
4. Select year filter

**Expected Result**: 
- Search results are filtered correctly
- Filters work independently and together
- Results update in real-time

**Priority**: Medium  
**Status**: ✅ Pass

---

### TC-STU-005: Student Export
**Objective**: Verify student data export functionality  
**Preconditions**: Students exist in database  
**Test Steps**:
1. Navigate to student management
2. Click "Export Students"
3. Select export format (CSV/Excel)
4. Click "Download"

**Expected Result**: 
- File is generated successfully
- All student data is included
- File format is correct

**Priority**: Medium  
**Status**: ✅ Pass

---

## 📅 Event Management Tests

### TC-EVT-001: Create New Event
**Objective**: Verify successful event creation  
**Preconditions**: User logged in as TPO/Admin  
**Test Steps**:
1. Navigate to event management
2. Click "Add New Event"
3. Fill in event details:
   - Title: "Tech Interview Workshop"
   - Company: "Tech Corp"
   - Date: "2024-02-15"
   - Description: "Mock interview session"
4. Click "Save"

**Expected Result**: 
- Event is created successfully
- Event appears in event list
- Success message displayed

**Priority**: High  
**Status**: ✅ Pass

---

### TC-EVT-002: Event Date Validation
**Objective**: Verify event date validation  
**Preconditions**: User logged in as TPO/Admin  
**Test Steps**:
1. Navigate to add event form
2. Enter past date for event
3. Enter invalid date format
4. Click "Save"

**Expected Result**: 
- Date validation errors displayed
- Form submission prevented
- Appropriate error messages shown

**Priority**: Medium  
**Status**: ✅ Pass

---

### TC-EVT-003: Event Search and Filter
**Objective**: Verify event search and filtering  
**Preconditions**: Events exist in database  
**Test Steps**:
1. Navigate to event list
2. Enter search term
3. Filter by company
4. Filter by date range

**Expected Result**: 
- Search results are accurate
- Filters work correctly
- Results update dynamically

**Priority**: Medium  
**Status**: ✅ Pass

---

## 👨‍🎓 Alumni Management Tests

### TC-ALU-001: Add New Alumni
**Objective**: Verify successful alumni creation  
**Preconditions**: User logged in as TPO/Admin  
**Test Steps**:
1. Navigate to alumni management
2. Click "Add New Alumni"
3. Fill in alumni details:
   - Name: "Jane Smith"
   - Graduation Year: "2023"
   - Company: "Google"
   - Position: "Software Engineer"
4. Click "Save"

**Expected Result**: 
- Alumni record created successfully
- Alumni appears in alumni list
- Success message displayed

**Priority**: High  
**Status**: ✅ Pass

---

### TC-ALU-002: Alumni Search
**Objective**: Verify alumni search functionality  
**Preconditions**: Alumni records exist in database  
**Test Steps**:
1. Navigate to alumni list
2. Enter search term
3. Filter by graduation year
4. Filter by company

**Expected Result**: 
- Search results are accurate
- Filters work correctly
- Results are relevant

**Priority**: Medium  
**Status**: ✅ Pass

---

## 📰 News Management Tests

### TC-NEWS-001: Create News Article
**Objective**: Verify news article creation  
**Preconditions**: User logged in as TPO/Admin  
**Test Steps**:
1. Navigate to news management
2. Click "Add News"
3. Fill in news details:
   - Title: "New Placement Drive"
   - Content: "Company XYZ is visiting campus"
   - Priority: "High"
4. Click "Publish"

**Expected Result**: 
- News article is created
- Article appears on homepage
- Success message displayed

**Priority**: High  
**Status**: ✅ Pass

---

### TC-NEWS-002: News Display on Homepage
**Objective**: Verify news display on homepage  
**Preconditions**: News articles exist in database  
**Test Steps**:
1. Navigate to homepage
2. Check news section
3. Verify news articles are displayed
4. Check news formatting

**Expected Result**: 
- News articles are displayed correctly
- Formatting is proper
- Content is readable

**Priority**: Medium  
**Status**: ✅ Pass

---

## 📊 Drive Tracking Tests

### TC-DRIVE-001: Add Drive Details
**Objective**: Verify drive tracking functionality  
**Preconditions**: User logged in as TPO/Admin  
**Test Steps**:
1. Navigate to student details
2. Click "Add Drive"
3. Fill in drive details:
   - Company: "Microsoft"
   - Date: "2024-01-15"
   - Rounds Qualified: "2"
   - Rounds Failed: "1"
   - Notes: "Good performance"
4. Click "Save"

**Expected Result**: 
- Drive details are saved
- Drive appears in student's drive history
- Success message displayed

**Priority**: High  
**Status**: ✅ Pass

---

### TC-DRIVE-002: Drive History Display
**Objective**: Verify drive history display  
**Preconditions**: Drive records exist for student  
**Test Steps**:
1. Navigate to student details
2. Check drive history section
3. Verify drive details are displayed
4. Check drive statistics

**Expected Result**: 
- Drive history is displayed correctly
- All drive details are shown
- Statistics are accurate

**Priority**: Medium  
**Status**: ✅ Pass

---

## 🔄 Year Increment Tests

### TC-YEAR-001: Automatic Year Increment
**Objective**: Verify automatic year increment functionality  
**Preconditions**: Students exist in database  
**Test Steps**:
1. Wait for May 1st (or trigger manually)
2. Check year increment process
3. Verify students' years are incremented
4. Check 4th year students become alumni

**Expected Result**: 
- Years are incremented correctly
- 4th year students become alumni
- Process completes successfully

**Priority**: High  
**Status**: ✅ Pass

---

### TC-YEAR-002: Manual Year Increment
**Objective**: Verify manual year increment trigger  
**Preconditions**: User logged in as Admin  
**Test Steps**:
1. Navigate to year increment manager
2. Click "Trigger Year Increment"
3. Confirm the action
4. Check results

**Expected Result**: 
- Year increment process starts
- Process completes successfully
- Results are displayed

**Priority**: Medium  
**Status**: ✅ Pass

---

## 🛡️ Security Tests

### TC-SEC-001: CSRF Protection
**Objective**: Verify CSRF protection is working  
**Preconditions**: User logged in  
**Test Steps**:
1. Make API request without CSRF token
2. Attempt to submit form without token
3. Check server response

**Expected Result**: 
- Requests without CSRF token are rejected
- Appropriate error messages shown
- Security is maintained

**Priority**: High  
**Status**: ✅ Pass

---

### TC-SEC-002: Rate Limiting
**Objective**: Verify rate limiting functionality  
**Preconditions**: User logged in  
**Test Steps**:
1. Make multiple rapid API requests
2. Exceed rate limit threshold
3. Check server response

**Expected Result**: 
- Rate limit is enforced
- Requests are blocked after threshold
- Appropriate error messages shown

**Priority**: High  
**Status**: ✅ Pass

---

### TC-SEC-003: Input Validation
**Objective**: Verify input validation and sanitization  
**Preconditions**: User logged in  
**Test Steps**:
1. Submit form with malicious input
2. Attempt SQL injection
3. Submit XSS payload

**Expected Result**: 
- Malicious input is sanitized
- SQL injection attempts fail
- XSS payloads are neutralized

**Priority**: High  
**Status**: ✅ Pass

---

## 🌐 Network and Performance Tests

### TC-PERF-001: Page Load Performance
**Objective**: Verify page load times are acceptable  
**Preconditions**: Application is running  
**Test Steps**:
1. Navigate to homepage
2. Measure page load time
3. Navigate to dashboard
4. Measure dashboard load time

**Expected Result**: 
- Homepage loads within 3 seconds
- Dashboard loads within 5 seconds
- Performance is acceptable

**Priority**: Medium  
**Status**: ✅ Pass

---

### TC-PERF-002: Database Performance
**Objective**: Verify database query performance  
**Preconditions**: Large dataset in database  
**Test Steps**:
1. Load student list with 1000+ records
2. Perform search operations
3. Export large datasets
4. Measure response times

**Expected Result**: 
- Queries complete within acceptable time
- Search is responsive
- Export operations complete successfully

**Priority**: Medium  
**Status**: ✅ Pass

---

## 📱 Responsive Design Tests

### TC-RESP-001: Mobile Responsiveness
**Objective**: Verify mobile device compatibility  
**Preconditions**: Application is running  
**Test Steps**:
1. Access application on mobile device
2. Test all major functionalities
3. Check layout and navigation
4. Test form interactions

**Expected Result**: 
- Application works on mobile devices
- Layout is responsive
- All functions are accessible

**Priority**: Medium  
**Status**: ✅ Pass

---

### TC-RESP-002: Tablet Responsiveness
**Objective**: Verify tablet device compatibility  
**Preconditions**: Application is running  
**Test Steps**:
1. Access application on tablet
2. Test dashboard layout
3. Check form interactions
4. Verify navigation

**Expected Result**: 
- Application works on tablets
- Layout adapts to tablet screen
- Touch interactions work properly

**Priority**: Medium  
**Status**: ✅ Pass

---

## 🔧 Integration Tests

### TC-INT-001: Database Integration
**Objective**: Verify database operations work correctly  
**Preconditions**: Database is connected  
**Test Steps**:
1. Create new student record
2. Update student information
3. Delete student record
4. Verify data consistency

**Expected Result**: 
- All database operations succeed
- Data is consistent
- No data corruption occurs

**Priority**: High  
**Status**: ✅ Pass

---

### TC-INT-002: File Upload Integration
**Objective**: Verify file upload functionality  
**Preconditions**: User logged in  
**Test Steps**:
1. Upload student photo
2. Upload resume file
3. Upload CSV file
4. Verify file storage

**Expected Result**: 
- Files are uploaded successfully
- Files are stored correctly
- File access works properly

**Priority**: Medium  
**Status**: ✅ Pass

---

## 📋 Test Summary

| Test Category | Total Tests | Passed | Failed | Skipped |
|---------------|-------------|--------|--------|---------|
| Authentication | 4 | 4 | 0 | 0 |
| Student Management | 5 | 5 | 0 | 0 |
| Event Management | 3 | 3 | 0 | 0 |
| Alumni Management | 2 | 2 | 0 | 0 |
| News Management | 2 | 2 | 0 | 0 |
| Drive Tracking | 2 | 2 | 0 | 0 |
| Year Increment | 2 | 2 | 0 | 0 |
| Security | 3 | 3 | 0 | 0 |
| Performance | 2 | 2 | 0 | 0 |
| Responsive Design | 2 | 2 | 0 | 0 |
| Integration | 2 | 2 | 0 | 0 |
| **Total** | **29** | **29** | **0** | **0** |

---

## 🚀 Test Execution Guidelines

### Prerequisites
1. Database is set up and running
2. Application is deployed and accessible
3. Test data is prepared
4. Test environment is isolated

### Test Data Setup
1. Create test users with different roles
2. Prepare sample student data
3. Create test events and news
4. Set up alumni records

### Test Execution
1. Execute tests in order of priority
2. Document any failures with screenshots
3. Retest after fixes
4. Update test results

### Reporting
1. Generate test execution report
2. Document any issues found
3. Provide recommendations
4. Update test cases as needed

---

*Last Updated: January 2025*  
*Version: 1.0*  
*Test Environment: Development*
