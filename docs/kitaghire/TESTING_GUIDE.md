# 🧪 Testing Guide - CareerLink Portal

## 📋 Overview

This guide provides comprehensive instructions for testing the CareerLink Portal application, including test setup, execution procedures, and reporting guidelines.

---

## 🚀 Test Environment Setup

### Prerequisites
- Node.js (v18 or higher)
- PostgreSQL (v12 or higher)
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Git (for version control)

### Environment Configuration

#### 1. Database Setup
```bash
# Create test database
createdb careerlink_test

# Set environment variables
export DATABASE_URL="postgres://username:password@localhost:5432/careerlink_test"
export NODE_ENV="test"
export SESSION_SECRET="test-secret-key"
```

#### 2. Application Setup
```bash
# Clone repository
git clone <repository-url>
cd TP_CELL_PORTAL

# Install dependencies
npm install

# Run database migrations
npm run db:migrate

# Start application
npm run dev
```

#### 3. Test Data Setup
```sql
-- Insert test users
INSERT INTO users (username, password, role, name) VALUES
('test_admin', '$2b$10$...', 'admin', 'Test Admin'),
('test_tpo', '$2b$10$...', 'tpo', 'Test TPO');

-- Insert test students
INSERT INTO students (name, roll_number, department, year, email, phone) VALUES
('John Doe', '21CS001', 'CSE', 3, 'john.doe@example.com', '9876543210'),
('Jane Smith', '21IT002', 'IT', 2, 'jane.smith@example.com', '9876543211');
```

---

## 🔧 Test Execution Framework

### Test Categories

#### 1. Unit Tests
- **Purpose**: Test individual components in isolation
- **Tools**: Jest, React Testing Library
- **Coverage**: Functions, components, utilities

#### 2. Integration Tests
- **Purpose**: Test component interactions
- **Tools**: Jest, Supertest
- **Coverage**: API endpoints, database operations

#### 3. End-to-End Tests
- **Purpose**: Test complete user workflows
- **Tools**: Playwright, Cypress
- **Coverage**: User journeys, cross-browser compatibility

#### 4. Performance Tests
- **Purpose**: Test system performance under load
- **Tools**: Artillery, K6
- **Coverage**: Response times, throughput, resource usage

---

## 📝 Test Execution Procedures

### Phase 1: Smoke Testing
**Duration**: 30 minutes  
**Objective**: Verify basic functionality

#### Test Steps
1. **Application Startup**
   - [ ] Application starts without errors
   - [ ] Database connection established
   - [ ] All services running

2. **Login Functionality**
   - [ ] Login page loads correctly
   - [ ] Valid credentials work
   - [ ] Invalid credentials rejected

3. **Dashboard Access**
   - [ ] Dashboard loads after login
   - [ ] Navigation menu visible
   - [ ] User role displayed correctly

#### Expected Results
- All smoke tests pass
- No critical errors
- Basic functionality working

---

### Phase 2: Functional Testing
**Duration**: 4 hours  
**Objective**: Test all features and functionalities

#### Student Management Tests
1. **Add Student**
   ```bash
   # Test data
   Name: "Test Student"
   Roll Number: "TEST001"
   Department: "CSE"
   Year: "3"
   Email: "test@example.com"
   ```

2. **Search Students**
   - Search by name
   - Search by roll number
   - Filter by department
   - Filter by year

3. **Update Student**
   - Modify student information
   - Update contact details
   - Change academic year

4. **Delete Student**
   - Remove student record
   - Confirm deletion
   - Verify removal

#### Event Management Tests
1. **Create Event**
   ```bash
   # Test data
   Title: "Test Placement Drive"
   Company: "Test Corp"
   Date: "2024-12-31"
   Time: "10:00 AM"
   ```

2. **Event Operations**
   - Edit event details
   - Delete event
   - View event calendar

#### Alumni Management Tests
1. **Add Alumni**
   ```bash
   # Test data
   Name: "Test Alumni"
   Graduation Year: "2023"
   Company: "Tech Corp"
   Position: "Software Engineer"
   ```

2. **Alumni Operations**
   - Search alumni
   - Update alumni information
   - View alumni profiles

---

### Phase 3: Security Testing
**Duration**: 2 hours  
**Objective**: Verify security measures

#### Authentication Tests
1. **Login Security**
   - Test password requirements
   - Test account lockout
   - Test session timeout

2. **Authorization Tests**
   - Test role-based access
   - Test permission boundaries
   - Test unauthorized access attempts

#### Input Validation Tests
1. **SQL Injection**
   ```sql
   -- Test payloads
   ' OR '1'='1
   '; DROP TABLE students; --
   ```

2. **XSS Prevention**
   ```html
   <!-- Test payloads -->
   <script>alert('XSS')</script>
   <img src="x" onerror="alert('XSS')">
   ```

3. **File Upload Security**
   - Test malicious file uploads
   - Test file type validation
   - Test file size limits

---

### Phase 4: Performance Testing
**Duration**: 1 hour  
**Objective**: Verify system performance

#### Load Testing
```bash
# Using Artillery
artillery run load-test.yml

# Test scenarios
- 100 concurrent users
- 1000 requests per minute
- 5-minute duration
```

#### Response Time Testing
1. **Page Load Times**
   - Homepage: < 3 seconds
   - Dashboard: < 5 seconds
   - Student list: < 4 seconds

2. **API Response Times**
   - GET requests: < 500ms
   - POST requests: < 1 second
   - File uploads: < 5 seconds

---

### Phase 5: Compatibility Testing
**Duration**: 1 hour  
**Objective**: Test cross-browser and device compatibility

#### Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)

#### Device Testing
- [ ] Desktop (1920x1080)
- [ ] Tablet (768x1024)
- [ ] Mobile (375x667)

---

## 📊 Test Data Management

### Test Data Categories

#### 1. User Data
```json
{
  "admin": {
    "username": "test_admin",
    "password": "admin123",
    "role": "admin",
    "name": "Test Admin"
  },
  "tpo": {
    "username": "test_tpo",
    "password": "tpo123",
    "role": "tpo",
    "name": "Test TPO"
  }
}
```

#### 2. Student Data
```json
{
  "students": [
    {
      "name": "John Doe",
      "roll_number": "21CS001",
      "department": "CSE",
      "year": 3,
      "email": "john.doe@example.com",
      "phone": "9876543210"
    },
    {
      "name": "Jane Smith",
      "roll_number": "21IT002",
      "department": "IT",
      "year": 2,
      "email": "jane.smith@example.com",
      "phone": "9876543211"
    }
  ]
}
```

#### 3. Event Data
```json
{
  "events": [
    {
      "title": "Tech Interview Workshop",
      "company": "Tech Corp",
      "date": "2024-12-31",
      "time": "10:00 AM",
      "location": "Main Auditorium",
      "description": "Mock interview session"
    }
  ]
}
```

### Data Cleanup
```sql
-- Clean up test data after testing
DELETE FROM students WHERE roll_number LIKE 'TEST%';
DELETE FROM events WHERE title LIKE 'Test%';
DELETE FROM users WHERE username LIKE 'test_%';
```

---

## 🐛 Bug Reporting

### Bug Report Template

#### Bug ID: BUG-001
**Title**: Login fails with valid credentials  
**Severity**: High  
**Priority**: High  
**Environment**: Test  
**Browser**: Chrome 120.0  
**OS**: Windows 11  

#### Description
Login functionality fails when entering valid credentials for admin user.

#### Steps to Reproduce
1. Navigate to login page
2. Enter username: `test_admin`
3. Enter password: `admin123`
4. Click "Login" button
5. Observe error message

#### Expected Result
User should be logged in and redirected to dashboard.

#### Actual Result
Error message "Invalid credentials" is displayed.

#### Screenshots
[Attach relevant screenshots]

#### Additional Information
- Error occurs consistently
- No console errors
- Database connection is working

---

## 📈 Test Metrics

### Coverage Metrics
- **Code Coverage**: Target 80%
- **Function Coverage**: Target 85%
- **Line Coverage**: Target 80%
- **Branch Coverage**: Target 75%

### Performance Metrics
- **Page Load Time**: < 3 seconds
- **API Response Time**: < 500ms
- **Database Query Time**: < 100ms
- **Memory Usage**: < 512MB

### Quality Metrics
- **Bug Density**: < 5 bugs per 1000 lines
- **Test Pass Rate**: > 95%
- **Defect Escape Rate**: < 2%

---

## 🔄 Test Automation

### Automated Test Suite

#### 1. Unit Tests
```bash
# Run unit tests
npm run test:unit

# Run with coverage
npm run test:coverage
```

#### 2. Integration Tests
```bash
# Run integration tests
npm run test:integration

# Run API tests
npm run test:api
```

#### 3. E2E Tests
```bash
# Run E2E tests
npm run test:e2e

# Run specific test suite
npm run test:e2e -- --grep "Student Management"
```

### CI/CD Integration
```yaml
# GitHub Actions example
name: Test Suite
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm install
      - run: npm run test:unit
      - run: npm run test:integration
      - run: npm run test:e2e
```

---

## 📋 Test Checklist

### Pre-Test Checklist
- [ ] Test environment is set up
- [ ] Test data is prepared
- [ ] Test cases are reviewed
- [ ] Test tools are installed
- [ ] Test team is briefed

### During Test Checklist
- [ ] Test cases are executed in order
- [ ] Results are documented
- [ ] Bugs are reported immediately
- [ ] Test data is maintained
- [ ] Environment is stable

### Post-Test Checklist
- [ ] All test results are documented
- [ ] Bug reports are created
- [ ] Test data is cleaned up
- [ ] Test environment is reset
- [ ] Test report is generated

---

## 📊 Test Reporting

### Test Execution Report Template

#### Executive Summary
- Total test cases: 29
- Passed: 27
- Failed: 2
- Blocked: 0
- Pass rate: 93%

#### Test Results by Category
| Category | Total | Passed | Failed | Pass Rate |
|----------|-------|--------|--------|-----------|
| Authentication | 4 | 4 | 0 | 100% |
| Student Management | 5 | 4 | 1 | 80% |
| Event Management | 3 | 3 | 0 | 100% |
| Alumni Management | 2 | 2 | 0 | 100% |
| Security | 3 | 2 | 1 | 67% |

#### Critical Issues Found
1. **BUG-001**: Login fails with valid credentials (High)
2. **BUG-002**: Student search returns incorrect results (Medium)

#### Recommendations
1. Fix critical login issue before release
2. Improve student search algorithm
3. Add more input validation
4. Enhance error handling

---

## 🎯 Best Practices

### Test Design
- Write clear, concise test cases
- Use descriptive test names
- Include positive and negative scenarios
- Test edge cases and boundary conditions

### Test Execution
- Execute tests in logical order
- Document all results immediately
- Report bugs as soon as they're found
- Maintain test data consistency

### Test Maintenance
- Update test cases when requirements change
- Remove obsolete test cases
- Refactor test code regularly
- Keep test documentation current

---

*Last Updated: January 2025*  
*Version: 1.0*  
*Maintained by: QA Team*
