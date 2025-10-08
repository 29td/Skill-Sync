# Design Document

## Overview

Skill Sync is designed as a modern web application using ASP.NET Core Web API with a clean architecture approach. The system follows Domain-Driven Design (DDD) principles with clear separation of concerns across presentation, application, domain, and infrastructure layers. The platform supports role-based access control and provides RESTful APIs that can be consumed by various frontend technologies.

## Architecture

### High-Level Architecture

The system follows a layered architecture pattern:

```
┌─────────────────────────────────────┐
│           Presentation Layer        │
│     (Controllers, SignalR Hubs)    │
├─────────────────────────────────────┤
│          Application Layer          │
│    (Services, DTOs, Validators)     │
├─────────────────────────────────────┤
│            Domain Layer             │
│     (Entities, Interfaces)         │
├─────────────────────────────────────┤
│        Infrastructure Layer         │
│  (EF Core, Repositories, Email)    │
└─────────────────────────────────────┘
```

### Technology Stack

- **Backend Framework**: ASP.NET Core 8.0 Web API
- **Database**: SQL Server with Entity Framework Core (Code First)
- **Authentication**: ASP.NET Core Identity with JWT tokens
- **File Storage**: Local file system (with Azure Blob Storage option)
- **Background Jobs**: Hangfire for notifications and reminders
- **Real-time Communication**: SignalR for live notifications
- **Email**: SMTP with configurable providers

## Components and Interfaces

### Core Domain Entities

#### User Management
```csharp
public class ApplicationUser : IdentityUser
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string? ProfileImagePath { get; set; }
    public string? ResumePath { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? LastLoginAt { get; set; }
    public ICollection<UserSkill> UserSkills { get; set; }
    public ICollection<Enrollment> Enrollments { get; set; }
    public ICollection<PerformanceReview> PerformanceReviews { get; set; }
}

public class UserSkill
{
    public int Id { get; set; }
    public string UserId { get; set; }
    public int SkillId { get; set; }
    public int ProficiencyLevel { get; set; } // 1-5 scale
    public DateTime AssessedAt { get; set; }
    public ApplicationUser User { get; set; }
    public Skill Skill { get; set; }
}
```

#### Learning Management
```csharp
public class Skill
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public string Category { get; set; }
    public bool IsActive { get; set; }
    public ICollection<CourseSkill> CourseSkills { get; set; }
    public ICollection<UserSkill> UserSkills { get; set; }
}

public class Course
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public int DurationHours { get; set; }
    public string DifficultyLevel { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
    public ICollection<CourseSkill> CourseSkills { get; set; }
    public ICollection<Enrollment> Enrollments { get; set; }
}

public class Enrollment
{
    public int Id { get; set; }
    public string UserId { get; set; }
    public int CourseId { get; set; }
    public DateTime EnrolledAt { get; set; }
    public DateTime? CompletedAt { get; set; }
    public int ProgressPercentage { get; set; }
    public string Status { get; set; } // Enrolled, InProgress, Completed, Dropped
    public ApplicationUser User { get; set; }
    public Course Course { get; set; }
    public ICollection<Assignment> Assignments { get; set; }
}
```

#### Performance Management
```csharp
public class PerformanceReview
{
    public int Id { get; set; }
    public string EmployeeId { get; set; }
    public string ManagerId { get; set; }
    public DateTime ReviewPeriodStart { get; set; }
    public DateTime ReviewPeriodEnd { get; set; }
    public int OverallRating { get; set; }
    public string Comments { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? CompletedAt { get; set; }
    public string Status { get; set; }
    public ApplicationUser Employee { get; set; }
    public ApplicationUser Manager { get; set; }
}
```

### Service Interfaces

#### Application Services
```csharp
public interface IUserService
{
    Task<UserProfileDto> GetUserProfileAsync(string userId);
    Task<bool> UpdateUserProfileAsync(string userId, UpdateUserProfileDto dto);
    Task<bool> UploadProfileImageAsync(string userId, IFormFile file);
    Task<bool> UploadResumeAsync(string userId, IFormFile file);
}

public interface ICourseService
{
    Task<IEnumerable<CourseDto>> GetAvailableCoursesAsync(string userId);
    Task<CourseDto> GetCourseDetailsAsync(int courseId);
    Task<bool> EnrollUserAsync(string userId, int courseId);
    Task<bool> UpdateProgressAsync(string userId, int courseId, int progressPercentage);
}

public interface ISkillGapService
{
    Task<SkillGapAnalysisDto> AnalyzeSkillGapsAsync(string userId);
    Task<IEnumerable<CourseRecommendationDto>> GetRecommendationsAsync(string userId);
}
```

### API Controllers Structure

```
/api/auth
  POST /login
  POST /register
  POST /refresh-token
  POST /logout

/api/users
  GET /profile
  PUT /profile
  POST /profile/image
  POST /profile/resume
  GET /{id}/skills

/api/courses
  GET /
  GET /{id}
  POST / (Admin only)
  PUT /{id} (Admin only)
  DELETE /{id} (Admin only)

/api/enrollments
  POST /
  GET /my-courses
  PUT /{id}/progress
  POST /{id}/assignments

/api/skills
  GET /
  POST / (Admin only)
  PUT /{id} (Admin only)
  GET /gap-analysis
  GET /recommendations

/api/reviews
  GET /my-reviews
  POST /
  PUT /{id}
  GET /team-reviews (Manager only)
```

## Data Models

### Database Schema Design

The database uses Entity Framework Core with the following key relationships:

- **Users** have many **UserSkills** (many-to-many through junction table)
- **Users** have many **Enrollments** (one-to-many)
- **Courses** have many **CourseSkills** (many-to-many through junction table)
- **Users** can be **Managers** of other **Users** (self-referencing relationship)
- **PerformanceReviews** link **Employee** and **Manager** (both Users)

### Key Indexes
- UserId on UserSkills, Enrollments, PerformanceReviews
- CourseId on Enrollments, CourseSkills
- SkillId on UserSkills, CourseSkills
- Email on AspNetUsers (unique)
- Status fields for filtering active records

## Error Handling

### Exception Handling Strategy

1. **Global Exception Middleware**: Catches unhandled exceptions and returns consistent error responses
2. **Custom Exceptions**: Domain-specific exceptions for business rule violations
3. **Validation Errors**: FluentValidation for request validation with detailed error messages
4. **Authorization Errors**: Consistent 401/403 responses for authentication/authorization failures

### Error Response Format
```json
{
  "success": false,
  "message": "Error description",
  "errors": [
    {
      "field": "PropertyName",
      "message": "Validation error message"
    }
  ],
  "timestamp": "2024-01-01T00:00:00Z",
  "traceId": "unique-trace-id"
}
```

### Logging Strategy
- **Structured Logging**: Using Serilog with structured data
- **Log Levels**: Debug, Information, Warning, Error, Critical
- **Correlation IDs**: Track requests across service boundaries
- **Security Events**: Authentication failures, authorization violations
- **Performance Metrics**: API response times, database query performance

## Testing Strategy

### Unit Testing
- **Domain Logic**: Test business rules and entity behavior
- **Services**: Mock dependencies and test application logic
- **Controllers**: Test API endpoints with mocked services
- **Validators**: Test validation rules and error messages

### Integration Testing
- **API Tests**: End-to-end API testing with test database
- **Database Tests**: Repository pattern testing with in-memory database
- **Authentication Tests**: JWT token generation and validation
- **File Upload Tests**: Test file handling and storage

### Test Data Management
- **Test Fixtures**: Reusable test data setup
- **Database Seeding**: Consistent test data across environments
- **Mock Services**: External service dependencies (email, file storage)

### Performance Testing
- **Load Testing**: API endpoint performance under load
- **Database Performance**: Query optimization and indexing validation
- **File Upload Performance**: Large file handling capabilities

### Security Testing
- **Authentication Testing**: Token validation and expiration
- **Authorization Testing**: Role-based access control validation
- **Input Validation**: SQL injection and XSS prevention
- **File Upload Security**: Malicious file detection and prevention