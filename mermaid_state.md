# مخطط الحالة - مراحل عملية تسجيل الطالب في المقررات

## كود Mermaid لمخطط الحالة

```mermaid
stateDiagram-v2
    %% الحالات الرئيسية
    [*] --> Idle : بداية
    Idle --> LoginRequired : تسجيل الدخول المطلوب
    
    %% عملية تسجيل الدخول
    LoginRequired --> Authenticating : محاولة تسجيل دخول
    Authenticating --> Authenticated : نجاح المصادقة
    Authenticating --> LoginFailed : فشل المصادقة
    LoginFailed --> LoginRequired : إعادة المحاولة
    
    %% بعد تسجيل الدخول
    Authenticated --> StudentDashboard : عرض لوحة التحكم
    StudentDashboard --> ViewingCourses : عرض المقررات المتاحة
    StudentDashboard --> ViewingSchedule : عرض الجدول الدراسي
    StudentDashboard --> ViewingGrades : عرض العلامات
    
    %% عملية التسجيل
    ViewingCourses --> CourseSelection : اختيار المقررات
    CourseSelection --> CheckingPrerequisites : التحقق من المتطلبات
    
    %% التحقق من المتطلبات
    CheckingPrerequisites --> PrerequisitesMet : استيفاء المتطلبات
    CheckingPrerequisites --> PrerequisitesNotMet : عدم استيفاء المتطلبات
    PrerequisitesNotMet --> CourseSelection : إعادة الاختيار
    
    %% التحقق من الصراعات
    PrerequisitesMet --> CheckingConflicts : التحقق من تعارض الجدول
    CheckingConflicts --> NoConflicts : لا توجد تعارضات
    CheckingConflicts --> HasConflicts : توجد تعارضات
    HasConflicts --> CourseSelection : إعادة الاختيار
    
    %% التحقق من السعة
    NoConflicts --> CheckingCapacity : التحقق من سعة المقرر
    CheckingCapacity --> CapacityAvailable : سعة متاحة
    CheckingCapacity --> CapacityFull : سعة ممتلئة
    CapacityFull --> CourseSelection : اختيار مقرر بديل
    
    %% التحقق من الرسوم
    CapacityAvailable --> CheckingFees : التحقق من الرسوم
    CheckingFees --> FeesPaid : الرسوم مدفوعة
    CheckingFees --> FeesOutstanding : توجد رسوم متأخرة
    FeesOutstanding --> PaymentRequired : مطلوب سداد الرسوم
    PaymentRequired --> PaymentProcessing : معالجة الدفع
    PaymentProcessing --> PaymentSuccess : نجاح الدفع
    PaymentProcessing --> PaymentFailed : فشل الدفع
    PaymentFailed --> PaymentRequired : إعادة المحاولة
    PaymentSuccess --> FeesPaid
    
    %% تأكيد التسجيل
    FeesPaid --> ConfirmingRegistration : تأكيد التسجيل
    ConfirmingRegistration --> RegistrationConfirmed : تسجيل مؤكد
    ConfirmingRegistration --> RegistrationCancelled : إلغاء التسجيل
    RegistrationCancelled --> CourseSelection : إعادة الاختيار
    
    %% بعد التأكيد
    RegistrationConfirmed --> GeneratingReceipt : إيصال التسجيل
    GeneratingReceipt --> ReceiptGenerated : تم إنشاء الإيصال
    ReceiptGenerated --> UpdatingRecords : تحديث السجلات
    UpdatingRecords --> RecordsUpdated : تم تحديث السجلات
    
    %% الإشعارات
    RecordsUpdated --> SendingNotifications : إرسال الإشعارات
    SendingNotifications --> StudentNotified : إشعار الطالب
    StudentNotified --> ProfessorNotified : إشعار الأستاذ
    ProfessorNotified --> RegistrationComplete : اكتمال التسجيل
    
    %% الحالات النهائية
    RegistrationComplete --> StudentDashboard : العودة للوحة التحكم
    StudentDashboard --> LoggedOut : تسجيل الخروج
    LoggedOut --> Idle : في الانتظار
    Idle --> [*] : نهاية
    
    %% حالات الخطأ والاستثناءات
    StudentDashboard --> SystemError : خطأ في النظام
    SystemError --> ErrorHandling : معالجة الخطأ
    ErrorHandling --> StudentDashboard : استعادة الخدمة
    
    CourseSelection --> SessionTimeout : انتهاء الجلسة
    SessionTimeout --> LoginRequired : إعادة تسجيل الدخول
    
    %% حالات الإلغاء
    CourseSelection --> CancelledByUser : إلغاء من المستخدم
    CancelledByUser --> StudentDashboard : العودة للوحة التحكم
    
    %% الحالات المؤقتة
    state CheckingPrerequisites {
        [*] --> ValidateCourses
        ValidateCourses --> CheckCompleted
        CheckCompleted --> CheckGrades
        CheckGrades --> [*]
    }
    
    state CheckingConflicts {
        [*] --> CompareSchedules
        CompareSchedules --> CheckTimeOverlap
        CheckTimeOverlap --> CheckExamSchedule
        CheckExamSchedule --> [*]
    }
    
    state PaymentProcessing {
        [*] --> ValidatePayment
        ValidatePayment --> ProcessTransaction
        ProcessTransaction --> UpdateFinancialRecord
        UpdateFinancialRecord --> [*]
    }
    
    %% تنسيق الحالات
    classDef startEnd fill:#9f9,stroke:#333,stroke-width:2px
    classDef process fill:#bbf,stroke:#333,stroke-width:2px
    classDef error fill:#f99,stroke:#333,stroke-width:2px
    classDef success fill:#9f9,stroke:#333,stroke-width:2px
    classDef warning fill:#ff9,stroke:#333,stroke-width:2px
    
    class Idle,StudentDashboard,RegistrationComplete success
    class LoginRequired,Authenticating,CourseSelection,CheckingPrerequisites,CheckingConflicts,CheckingCapacity,CheckingFees,ConfirmingRegistration,GeneratingReceipt,UpdatingRecords,SendingNotifications process
    class LoginFailed,PrerequisitesNotMet,HasConflicts,CapacityFull,PaymentFailed,RegistrationCancelled,SystemError,SessionTimeout,CancelledByUser error
    class PaymentRequired warning
    class [*] startEnd
```

## شرح مخطط الحالة

### 1. الحالات الأساسية

#### الحالة البدائية: Idle
- النظام في حالة انتظار
- جاهز لاستقبال طلبات المستخدمين
- لا توجد عمليات نشطة

#### حالة تسجيل الدخول: LoginRequired
- مطلوب مصادقة المستخدم
- عرض نموذج تسجيل الدخول
- التحقق من بيانات الدخول

#### الحالة المصدق: Authenticated
- المستخدم تمت مصادقته بنجاح
- تم منح الصلاحيات المناسبة
- الانتقال إلى لوحة التحكم

### 2. مراحل عملية التسجيل

#### مرحلة الاختيار: CourseSelection
- عرض قائمة المقررات المتاحة
- إمكانية عرض تفاصيل كل مقرر
- اختيار المقررات المراد التسجيل فيها
- حساب عدد الساعات المختارة

#### مرحلة التحقق من المتطلبات: CheckingPrerequisites
- التحقق من المتطلبات المسبقة للمقررات
- التحقق من المقررات الجاهزة المكتملة
- التحقق من العلامات المطلوبة
- رفض المقررات التي لا تستوفي المتطلبات

#### مرحلة التحقق من التعارضات: CheckingConflicts
- مقارنة الجدول الزمني للمقررات المختارة
- التحقق من تداخل أوقات المحاضرات
- التحقق من تعارض أوقات الاختبارات
- إشعار المستخدم بالتعارضات

#### مرحلة التحقق من السعة: CheckingCapacity
- التحقق من عدد المقاعد المتاحة
- التحقق من الحد الأقصى للطلاب
- إذا كانت السعة ممتلئة، اقتراح مقررات بديلة

#### مرحلة التحقق من الرسوم: CheckingFees
- حساب الرسوم المطلوبة
- التحقق من حالة الحساب المالي
- إذا كانت هناك رسوم متأخرة، مطالبة بالسداد

### 3. عملية الدفع

#### حالة الدفع المطلوب: PaymentRequired
- عرض تفاصيل المبلغ المطلوب
- تقديم خيارات الدفع
- التحقق من صحة معلومات الدفع

#### معالجة الدفع: PaymentProcessing
- التحقق من معلومات البطاقة
- معالجة المعاملة مع البنك
- تحديث السجلات المالية

#### نتائج الدفع
- **PaymentSuccess**: الدفع تم بنجاح
- **PaymentFailed**: فشل الدفع، إعادة المحاولة

### 4. مرحلة التأكيد

#### تأكيد التسجيل: ConfirmingRegistration
- عرض ملخص المقررات المختارة
- عرض الرسوم المدفوعة
- طلب تأكيد نهائي من الطالب

#### النتائج الممكنة
- **RegistrationConfirmed**: التسجيل مؤكد
- **RegistrationCancelled**: تم إلغاء التسجيل

### 5. مرحلة ما بعد التأكيد

#### إنشاء الإيصال: GeneratingReceipt
- إنشاء إيصال رسمي بالتسجيل
- تضمين تفاصيل المقررات والرسوم
- رقم إيصال فريد للمرجعية

#### تحديث السجلات: UpdatingRecords
- تحديث سجل التسجيل في قاعدة البيانات
- تحديث عدد المسجلين في المقررات
- تحديث السجل المالي للطالب

#### الإشعارات: SendingNotifications
- إرسال إشعار للطالب بتأكيد التسجيل
- إرسال إشعار للأستاذ بقائمة الطلاب الجدد
- تحديث لوحة الإعلانات

### 6. الحالات النهائية

#### اكتمال التسجيل: RegistrationComplete
- جميع العمليات تمت بنجاح
- العودة إلى لوحة التحكم
- استعداد لعمليات جديدة

#### تسجيل الخروج: LoggedOut
- إنهاء الجلسة بشكل آمن
- مسح البيانات المؤقتة
- العودة إلى حالة الانتظار

### 7. الحالات الاستثنائية

#### أخطاء النظام: SystemError
- أخطاء غير متوقعة في النظام
- فقدان الاتصال بقاعدة البيانات
- مشاكل في الخادم

#### انتهاء الجلسة: SessionTimeout
- انتهاء وقت الجلسة بدون نشاط
- الحفاظ على الأمان
- مطالبة بإعادة تسجيل الدخول

#### إلغاء المستخدم: CancelledByUser
- الطالب يقرر إلغاء العملية
- الحفاظ على البيانات الحالية
- العودة إلى النقطة السابقة

## الحالات المدمجة (Sub-states)

### 1. CheckingPrerequisites (التحقق من المتطلبات)
- **ValidateCourses**: التحقق من صحة المقررات المختارة
- **CheckCompleted**: التحقق من المقررات المكتملة
- **CheckGrades**: التحقق من العلامات المطلوبة

### 2. CheckingConflicts (التحقق من التعارضات)
- **CompareSchedules**: مقارنة الجداول الزمنية
- **CheckTimeOverlap**: التحقق من تداخل الأوقات
- **CheckExamSchedule**: التحقق من جدول الاختبارات

### 3. PaymentProcessing (معالجة الدفع)
- **ValidatePayment**: التحقق من صحة معلومات الدفع
- **ProcessTransaction**: معالجة المعاملة
- **UpdateFinancialRecord**: تحديث السجلات المالية

## أهمية مخطط الحالة

### 1. فهم العملية
- توضيح جميع مراحل التسجيل
- إظهار التسلسل المنطقي للعمليات
- تحديد نقاط اتخاذ القرار

### 2. تصميم النظام
- توجيه تصميم واجهة المستخدم
- تحديد الوظائف المطلوبة
- ترتيب العمليات المنطقية

### 3. معالجة الأخطاء
- تحديد الحالات الاستثنائية
- تصميم آليات الاسترداد
- تحسين تجربة المستخدم

### 4. التوثيق
- توثيق العملية للمطورين
- شرح العملية للمستخدمين
- تدريب الموظفين الجدد