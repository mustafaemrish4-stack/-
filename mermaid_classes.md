# مخطط الأصناف - Classes Diagram

## كود Mermaid لمخطط الأصناف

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
    
    %% خصائص إضافية للعلاقات
    Enrollment "0..*" -- "1" Student : requires
    Enrollment "0..*" -- "1" Course : requires
    Grade "0..*" -- "1" Student : belongs to
    Grade "0..*" -- "1" Course : belongs to
    Grade "0..*" -- "1" Professor : entered by
    
    %% تنسيق المخطط
    classDef userClass fill:#f9f,stroke:#333,stroke-width:2px
    classDef academicClass fill:#bbf,stroke:#333,stroke-width:2px
    classDef adminClass fill:#bfb,stroke:#333,stroke-width:2px
    classDef reportClass fill:#fbb,stroke:#333,stroke-width:2px
    
    class User,Student,Professor userClass
    class Course,Enrollment,Grade,Department,Major academicClass
    class Announcement,FinancialRecord,Schedule adminClass
    class Report reportClass
```

## شرح الأصناف (Classes)

### 1. الأصناف الأساسية للمستخدمين

#### User (المستخدم)
الصنف الأب لجميع المستخدمين في النظام، يحتوي على الخصائص والوظائف المشتركة:
- **الخصائص**: UserID, Username, Password, Email, Role, Status
- **الوظائف**: login(), logout(), changePassword(), updateProfile()

#### Student (الطالب)
يرث من User ويضيف خصائص الطالب:
- **الخصائص**: StudentID, PersonalInfo, MajorID, EnrollmentDate
- **الوظائف**: registerCourse(), viewGrades(), updateInfo(), requestDocument()

#### Professor (الأستاذ)
يرث من User ويضيف خصائص الأستاذ:
- **الخصائص**: ProfessorID, DepartmentID, HireDate, Rank, Specialization
- **الوظائف**: createCourse(), enterGrades(), viewStudents(), sendAnnouncement()

### 2. الأصناف الأكاديمية

#### Course (المقرر)
يمثل المقررات الدراسية في الجامعة:
- **الخصائص**: CourseID, CourseCode, CourseName, Credits, Prerequisites
- **الوظائف**: getCourseInfo(), updateCourse(), getPrerequisites(), getEnrolledStudents()

#### Enrollment (التسجيل)
يربط بين الطلاب والمقررات:
- **الخصائص**: EnrollmentID, StudentID, CourseID, Semester, AcademicYear, Grade
- **الوظائف**: enrollStudent(), dropCourse(), updateGrade(), getEnrollmentHistory()

#### Grade (العلامة)
يخزن علامات الطلاب:
- **الخصائص**: GradeID, StudentID, CourseID, ProfessorID, MidtermGrade, FinalGrade, TotalGrade
- **الوظائف**: calculateTotal(), getGradeLetter(), getGradePoints(), validateGrade()

#### Department (القسم)
يمثل الأقسام الأكاديمية:
- **الخصائص**: DepartmentID, DepartmentName, DepartmentCode, HeadID
- **الوظائف**: getDepartmentInfo(), updateDepartment(), getProfessors(), getCourses()

#### Major (التخصص)
يمثل التخصصات الدراسية:
- **الخصائص**: MajorID, MajorName, MajorCode, DepartmentID, RequiredCredits
- **الوظائف**: getMajorInfo(), getRequirements(), getStudents()

### 3. الأصناف الإدارية

#### Announcement (الإعلان)
لإدارة الإعلانات والأخبار:
- **الخصائص**: AnnouncementID, Title, Content, PublisherID, PublishDate, ExpiryDate
- **الوظائف**: publish(), update(), archive(), getTargetAudience()

#### FinancialRecord (السجل المالي)
لإدارة المعاملات المالية:
- **الخصائص**: RecordID, StudentID, RecordType, Amount, RecordDate, Description
- **الوظائف**: createRecord(), updateStatus(), getBalance(), generateReport()

#### Schedule (الجدول)
لجدولة المحاضرات:
- **الخصائص**: ScheduleID, CourseID, ProfessorID, DayOfWeek, StartTime, EndTime, Room
- **الوظائف**: getSchedule(), checkConflict(), updateSchedule(), getAvailableRooms()

### 4. الأصناف التقارير

#### Report (التقرير)
لإدارة التقارير:
- **الخصائص**: ReportID, ReportType, GeneratedBy, GeneratedDate, Parameters, FilePath
- **الوظائف**: generate(), export(), email(), archive()

## العلاقات بين الأصناف

### 1. العلاقات التركيب (Composition)
- **Student inherits User**: الطالب يرث من المستخدم
- **Professor inherits User**: الأستاذ يرث من المستخدم

### 2. العلاقات التجميع (Aggregation)
- **User has Student**: المستخدم قد يكون طالباً
- **User has Professor**: المستخدم قد يكون أستاذاً

### 3. العلاقات العادية
- **Student registers Enrollment**: الطالب يسجل في المقررات
- **Professor teaches Course**: الأستاذ يدرس المقررات
- **Course has Enrollment**: المقرر يحتوي على تسجيلات
- **Student receives Grade**: الطالب يتلقى العلامات
- **Professor enters Grade**: الأستاذ يدخل العلامات

### 4. القيود على العلاقات
- طالب واحد يمكنه التسجيل في عدة مقررات
- مقرر واحد يمكن أن يدرسه عدة أساتذة في فصول مختلفة
- أستاذ واحد يمكنه تدريس عدة مقررات
- كل طالب له تخصص واحد فقط
- كل مقرر ينتمي إلى قسم واحد فقط

## مزايا التصميم

### 1. إعادة الاستخدام
- إرث الأصناف يقلل من تكرار الكود
- الأصناف المشتركة في مكان واحد

### 2. المرونة
- سهولة إضافة صفات ووظائف جديدة
- تعديل الأصناف بشكل مستقل

### 3. الصيانة
- تغييرات مركزة في أماكن محددة
- تقليل تأثير التعديلات على باقي النظام

### 4. التوسع
- إمكانية إضافة أصناف جديدة بسهولة
- دعم التخصصات المستقبلية