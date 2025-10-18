# مخطط الأصناف - Classes Diagram

```mermaid
classDiagram
    %% الأصناف الرئيسية
    class User {
        -int UserID
        -string Username
        -string Password
        -string Email
        -string Role
        -string Status
        -datetime LastLogin
        -datetime CreatedDate
        +login()
        +logout()
        +changePassword()
        +updateProfile()
    }
    
    class Student {
        -int StudentID
        -string FirstName
        -string LastName
        -string MiddleName
        -string Gender
        -date DateOfBirth
        -string NationalID
        -string Phone
        -string Address
        -int MajorID
        -date EnrollmentDate
        -string Status
        +registerCourse()
        +viewGrades()
        +updateInfo()
        +requestDocument()
    }
    
    class Professor {
        -int ProfessorID
        -string FirstName
        -string LastName
        -string Email
        -string Phone
        -int DepartmentID
        -date HireDate
        -string Rank
        -string Specialization
        +createCourse()
        +enterGrades()
        +viewStudents()
        +sendAnnouncement()
    }
    
    class Course {
        -int CourseID
        -string CourseCode
        -string CourseName
        -int Credits
        -int DepartmentID
        -string Prerequisites
        -string Description
        -string Status
        +getCourseInfo()
        +updateCourse()
        +getPrerequisites()
        +getEnrolledStudents()
    }
    
    class Enrollment {
        -int EnrollmentID
        -int StudentID
        -int CourseID
        -string Semester
        -string AcademicYear
        -decimal Grade
        -string Status
        -date EnrollmentDate
        +enrollStudent()
        +dropCourse()
        +updateGrade()
        +getEnrollmentHistory()
    }
    
    class Grade {
        -int GradeID
        -int StudentID
        -int CourseID
        -int ProfessorID
        -decimal MidtermGrade
        -decimal FinalGrade
        -decimal TotalGrade
        -date GradeDate
        +calculateTotal()
        +getGradeLetter()
        +getGradePoints()
        +validateGrade()
    }
    
    class Department {
        -int DepartmentID
        -string DepartmentName
        -string DepartmentCode
        -string Description
        -int HeadID
        +getDepartmentInfo()
        +updateDepartment()
        +getProfessors()
        +getCourses()
    }
    
    class Major {
        -int MajorID
        -string MajorName
        -string MajorCode
        -int DepartmentID
        -string Description
        -int RequiredCredits
        +getMajorInfo()
        +getRequirements()
        +getStudents()
    }
    
    class Announcement {
        -int AnnouncementID
        -string Title
        -string Content
        -int PublisherID
        -datetime PublishDate
        -datetime ExpiryDate
        -string TargetAudience
        -string Priority
        +publish()
        +update()
        +archive()
        +getTargetAudience()
    }
    
    class FinancialRecord {
        -int RecordID
        -int StudentID
        -string RecordType
        -decimal Amount
        -date RecordDate
        -string Description
        -string Status
        +createRecord()
        +updateStatus()
        +getBalance()
        +generateReport()
    }
    
    class Schedule {
        -int ScheduleID
        -int CourseID
        -int ProfessorID
        -string DayOfWeek
        -time StartTime
        -time EndTime
        -string Room
        -string Semester
        -string AcademicYear
        +getSchedule()
        +checkConflict()
        +updateSchedule()
        +getAvailableRooms()
    }
    
    class Report {
        -int ReportID
        -string ReportType
        -int GeneratedBy
        -datetime GeneratedDate
        -string Parameters
        -string FilePath
        +generate()
        +export()
        +email()
        +archive()
    }
    
    %% العلاقات بين الأصناف
    User "1" -- "0..1" Student : has
    User "1" -- "0..1" Professor : has
    Student "1" -- "0..*" Enrollment : registers
    Professor "1" -- "0..*" Course : teaches
    Course "1" -- "0..*" Enrollment : has
    Course "1" -- "0..*" Grade : has
    Course "1" -- "0..*" Schedule : scheduled
    Student "1" -- "0..*" Grade : receives
    Professor "1" -- "0..*" Grade : enters
    Department "1" -- "0..*" Professor : employs
    Department "1" -- "0..*" Course : offers
    Department "1" -- "0..*" Major : has
    Major "1" -- "0..*" Student : belongs to
    User "1" -- "0..*" Announcement : publishes
    Student "1" -- "0..*" FinancialRecord : has
    Student "1" -- "0..*" Report : generates
    Professor "1" -- "0..*" Report : generates
    
    %% التركيب (Composition)
    Student "1" -- "1" User : inherits
    Professor "1" -- "1" User : inherits
```