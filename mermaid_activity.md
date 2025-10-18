# مخطط النشاط - عملية استعلام عن علامات الطالب

## كود Mermaid لمخطط النشاط

```mermaid
flowchart TD
    %% نقطة البداية
    Start([بداية])
    
    %% عملية تسجيل الدخول
    Start --> Login[تسجيل الدخول إلى النظام]
    Login --> CheckAuth{هل تم التصادق بنجاح?}
    
    %% في حالة فشل التصادق
    CheckAuth -->|لا| ShowLoginError[عرض رسالة خطأ في الدخول]
    ShowLoginError --> Login
    
    %% في حالة نجاح التصادق
    CheckAuth -->|نعم| ShowDashboard[عرض لوحة التحكم]
    ShowDashboard --> SelectQuery[اختيار نوع الاستعلام]
    
    %% خيارات الاستعلام
    SelectQuery --> QueryType{نوع الاستعلام?}
    
    %% استعلام عن علامات الطالب
    QueryType -->|علامات الطالب| EnterStudentID[إدخال رقم الطالب]
    EnterStudentID --> ValidateStudent{هل الرقم صحيح?}
    
    %% التحقق من الرقم
    ValidateStudent -->|لا| ShowStudentError[عرض خطأ في رقم الطالب]
    ShowStudentError --> EnterStudentID
    
    ValidateStudent -->|نعم| CheckPermissions{هل لديه صلاحية?}
    
    %% التحقق من الصلاحيات
    CheckPermissions -->|لا| ShowPermissionError[عرض خطأ في الصلاحيات]
    ShowPermissionError --> SelectQuery
    
    CheckPermissions -->|نعم| SelectSemester[اختيار الفصل الدراسي]
    SelectSemester --> SemesterOptions{الفصل الدراسي?}
    
    %% خيارات الفصل الدراسي
    SemesterOptions -->|فصل محدد| SpecificSemester[تحديد الفصل]
    SemesterOptions -->|جميع الفصول| AllSemesters[عرض جميع الفصول]
    SemesterOptions -->|إلغاء| CancelQuery[إلغاء الاستعلام]
    
    SpecificSemester --> ProcessQuery[معالجة الاستعلام]
    AllSemesters --> ProcessQuery
    CancelQuery --> ShowDashboard
    
    %% معالجة الاستعلام
    ProcessQuery --> ConnectDB[الاتصال بقاعدة البيانات]
    ConnectDB --> ExecuteQuery[تنفيذ استعلام SQL]
    
    %% التحقق من نتائج الاستعلام
    ExecuteQuery --> CheckResults{هل توجد نتائج?}
    
    CheckResults -->|لا نتائج| ShowNoResults[عرض رسالة لا توجد نتائج]
    ShowNoResults --> SelectQuery
    
    CheckResults -->|يوجد نتائج| ProcessResults[معالجة النتائج]
    ProcessResults --> CalculateGPA[حساب المعدل التراكمي]
    CalculateGPA --> FormatReport[تنسيق التقرير]
    
    %% عرض التقرير
    FormatReport --> DisplayReport[عرض التقرير]
    DisplayReport --> ReportOptions{خيارات التقرير?}
    
    %% خيارات ما بعد عرض التقرير
    ReportOptions -->|طباعة| PrintReport[طباعة التقرير]
    ReportOptions -->|حفظ PDF| SavePDF[حفظ كملف PDF]
    ReportOptions -->|إرسال بريد| SendEmail[إرسال بالبريد]
    ReportOptions -->|استعلام جديد| NewQuery[استعلام جديد]
    ReportOptions -->|خروج| Logout
    
    PrintReport --> DisplayReport
    SavePDF --> DisplayReport
    SendEmail --> DisplayReport
    NewQuery --> SelectQuery
    
    %% استعلامات أخرى
    QueryType -->|استعلام آخر| OtherQueries[عرض خيارات أخرى]
    OtherQueries --> OtherQueryType{نوع الاستعلام?}
    
    OtherQueryType -->|طلاب القسم| DepartmentStudents[استعلام طلاب القسم]
    OtherQueryType -->|مقررات الفصل| SemesterCourses[استعلام مقررات الفصل]
    OtherQueryType -->|إحصائيات| Statistics[استعلام إحصائيات]
    OtherQueryType -->|رجوع| ShowDashboard
    
    DepartmentStudents --> ProcessQuery
    SemesterCourses --> ProcessQuery
    Statistics --> ProcessQuery
    
    %% معالجة الأخطاء
    ConnectDB -->|خطاء اتصال| ShowDBError[عرض خطأ في الاتصال]
    ShowDBError --> RetryDB[إعادة محاولة الاتصال]
    RetryDBError --> ConnectDB
    
    ExecuteQuery -->|خطأ استعلام| ShowQueryError[عرض خطأ في الاستعلام]
    ShowQueryError --> SelectQuery
    
    %% نقطة النهاية
    Logout --> End([نهاية])
    
    %% تنسيق المخطط
    classDef startEnd fill:#9f9,stroke:#333,stroke-width:2px
    classDef process fill:#bbf,stroke:#333,stroke-width:2px
    classDef decision fill:#ff9,stroke:#333,stroke-width:2px
    classDef error fill:#f99,stroke:#333,stroke-width:2px
    classDef success fill:#9f9,stroke:#333,stroke-width:2px
    
    class Start,End startEnd
    class Login,ShowDashboard,EnterStudentID,SelectSemester,ProcessQuery,ConnectDB,ExecuteQuery,ProcessResults,CalculateGPA,FormatReport,DisplayReport,PrintReport,SavePDF,SendEmail,NewQuery,OtherQueries,DepartmentStudents,SemesterCourses,Statistics,RetryDB process
    class CheckAuth,QueryType,ValidateStudent,CheckPermissions,SemesterOptions,CheckResults,ReportOptions,OtherQueryType decision
    class ShowLoginError,ShowStudentError,ShowPermissionError,ShowNoResults,ShowDBError,ShowQueryError error
```

## شرح مخطط النشاط

### 1. نقطة البداية والدخول

#### عملية تسجيل الدخول
- المستخدم يبدأ بالدخول إلى النظام
- النظام يتحقق من صحة بيانات الدخول
- في حالة الفشل، يتم عرض رسالة خطأ وإعادة المحاولة

### 2. اختيار نوع الاستعلام

#### خيارات متعددة
- **علامات الطالب**: الاستعلام الأكثر شيوعاً
- **طلاب القسم**: استعلام إداري
- **مقررات الفصل**: استعلام أكاديمي
- **إحصائيات**: استعلام تحليلي

### 3. استعلام علامات الطالب (التفصيل)

#### إدخال رقم الطالب
- المستخدم يدخل رقم الطالب المراد الاستعلام عنه
- النظام يتحقق من صحة الرقم (عدد الأرقام، التنسيق)
- في حالة الخطأ، يطلب إعادة الإدخال

#### التحقق من الصلاحيات
- النظام يتحقق إذا كان المستخدم لديه صلاحية لرؤية بيانات هذا الطالب
- الطالب يمكنه رؤية بياناته فقط
- الأستاذ يمكنه رؤية بيانات طلابه فقط
- المسؤول يمكنه رؤية جميع البيانات

#### اختيار الفصل الدراسي
- **فصل محدد**: عرض علامات فصل معين
- **جميع الفصول**: عرض جميع العلامات مع المعدل التراكمي
- **إلغاء**: العودة إلى القائمة الرئيسية

### 4. معالجة الاستعلام

#### الاتصال بقاعدة البيانات
- إنشاء اتصال آمن بقاعدة البيانات
- في حالة فشل الاتصال، إعادة المحاولة (Retry mechanism)
- بعد عدة محاولات فاشلة، عرض رسالة خطأ

#### تنفيذ استعلام SQL
- بناء استعلام SQL ديناميكي حسب المعايير المختارة
- تنفيذ الاستعلام مع معالجة الأخطاء
- التحقق من وجود نتائج

### 5. معالجة النتائج

#### الحسابات
- حساب المعدل الفصلي للفصول المختارة
- حساب المعدل التراكمي لجميع الفصول
- تحويل العلامات إلى أحرف تقديرية

#### تنسيق التقرير
- تنسيق البيانات في جدول منظم
- إضافة معلومات الملخص (المعدلات، عدد الساعات)
- تجهيز التقرير للعرض أو الطباعة

### 6. عرض التقرير وخياراته

#### خيارات متعددة
- **الطباعة**: طباعة التقرير مباشرة
- **حفظ PDF**: حفظ التقرير كملف PDF
- **إرسال بريد**: إرسال التقرير بالبريد الإلكتروني
- **استعلام جديد**: العودة لاستعلام جديد
- **خروج**: إنهاء الجلسة

### 7. معالجة الأخطاء

#### أنواع الأخطاء
- **خطأ في الاتصال بقاعدة البيانات**: إعادة المحاولة أو عرض رسالة
- **خطأ في الاستعلام**: مراجعة المعايير أو عرض رسالة
- **خطأ في الصلاحيات**: عرض رسالة واضحة
- **عدم وجود نتائج**: اقتراح تعديل المعايير

### 8. خيارات الاستعلام الأخرى

#### استعلام طلاب القسم
- عرض جميع الطلاب المسجلين في قسم معين
- معلومات الاتصال والتخصص
- إحصائيات عدد الطلاب

#### استعلام مقررات الفصل
- عرض جميع المقررات المفتوحة في فصل معين
- معلومات الأستاذ وعدد الطلاب المسجلين
- جدول المحاضرات

#### استعلام الإحصائيات
- إحصائيات عامة عن الجامعة
- عدد الطلاب، عدد الأساتذة، عدد المقررات
- معدلات النجاح والرسوب

## مزايا تصميم المخطط

### 1. تسلسل منطقي
- ترتيب منطقي للعمليات
- بديل لكل خطوة في حالة الفشل
- عودة ممكنة إلى الخطوات السابقة

### 2. معالجة شاملة للأخطاء
- جميع احتمالات الأخطاء مدرجة
- رسائل واضحة للمستخدم
- إمكانية الإصلاح والمحاولة

### 3. مرونة في الاستخدام
- خيارات متعددة للاستعلام
- معايير قابلة للتخصيص
- مخرجات متنوعة (عرض، طباعة، PDF)

### 4. أمان وصلاحيات
- التحقق من الصلاحيات في كل خطوة
- حماية بيانات الطلاب
- تسجيل العمليات للمراجعة

## التطبيق العملي

### 1. واجهة المستخدم
- تصميم بديهي وسهل الاستخدام
- رسائل توجيهية واضحة
- أيقونات توضيحية

### 2. الأداء
- استعلامات محسنة لقاعدة البيانات
- تخزين مؤقت للنتائج الشائعة
- معالجة غير متزامنة للعمليات الثقيلة

### 3. الأمان
- تشفير الاتصالات
- حماية ضد حقن SQL
- تسجيل جميع العمليات