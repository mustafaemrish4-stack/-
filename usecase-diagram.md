# مخطط حالات الاستخدام - Use Cases Diagram

```mermaid
graph TB
    %% المتفاعلين الرئيسيون
    Student((الطالب))
    Professor((الأستاذ))
    Admin((المسؤول))
    Registration((قسم التسجيل))
    Finance((قسم المالية))
    StudentAffairs((شؤون الطلبة))
    HR((الموارد البشرية))
    Editor((المحرر))
    Reader((القارئ))
    
    %% حالات الاستخدام
    UC01[تسجيل الدخول]
    UC02[تسجيل المقررات]
    UC03[الاطلاع على العلامات]
    UC04[تحديث المعلومات]
    UC05[إدخال العلامات]
    UC06[إضافة مقرر جديد]
    UC07[التواصل مع الطلاب]
    UC08[إدارة المستخدمين]
    UC09[إدارة النظام]
    UC10[فتح التسجيل]
    UC11[قبول طالب]
    UC12[إصدار فاتورة]
    UC13[تسجيل الدفعة]
    UC14[إضافة إعلان]
    UC15[تعديل محتوى]
    UC16[قراءة الإعلانات]
    UC17[البحث عن معلومات]
    UC18[إدارة الموظفين]
    UC19[إدارة المنح المالية]
    UC20[طباعة التقارير]
    
    %% العلاقات بين المتفاعلين وحالات الاستخدام
    Student --> UC01
    Student --> UC02
    Student --> UC03
    Student --> UC04
    Student --> UC16
    Student --> UC17
    
    Professor --> UC01
    Professor --> UC05
    Professor --> UC06
    Professor --> UC07
    Professor --> UC03
    
    Admin --> UC01
    Admin --> UC08
    Admin --> UC09
    Admin --> UC20
    
    Registration --> UC10
    Registration --> UC11
    Registration --> UC02
    Registration --> UC03
    
    Finance --> UC12
    Finance --> UC13
    Finance --> UC19
    
    StudentAffairs --> UC04
    StudentAffairs --> UC11
    StudentAffairs --> UC18
    
    HR --> UC18
    HR --> UC08
    
    Editor --> UC14
    Editor --> UC15
    Editor --> UC16
    
    Reader --> UC16
    Reader --> UC17
    
    %% العلاقات Include
    UC02 -.->|<<include>>| UC01
    UC03 -.->|<<include>>| UC01
    UC04 -.->|<<include>>| UC01
    UC05 -.->|<<include>>| UC01
    UC06 -.->|<<include>>| UC01
    UC07 -.->|<<include>>| UC01
    UC08 -.->|<<include>>| UC01
    UC10 -.->|<<include>>| UC01
    UC11 -.->|<<include>>| UC01
    UC12 -.->|<<include>>| UC01
    UC14 -.->|<<include>>| UC01
    UC15 -.->|<<include>>| UC01
    
    %% العلاقات Extend
    UC04 -.->|<<extend>>| UC03
    UC07 -.->|<<extend>>| UC05
    UC20 -.->|<<extend>>| UC03
    UC19 -.->|<<extend>>| UC12
    UC18 -.->|<<extend>>| UC08
```