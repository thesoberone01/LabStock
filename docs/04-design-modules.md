<div dir="rtl" align="right">

# طراحی ماژول‌ها و مفاهیم طراحی — سامانه مدیریت انبار آزمایشگاه تشخیصی بیمارستان (LabStock)
> این مستند، نیازمندی‌های فنی استخراج‌شده در جلسه ۲ را به ساختارهای ماژولار و مفاهیم طراحی نرم‌افزار تبدیل می‌کند.

## ۱. اصول راهنمای طراحی (Design Principles)
در طراحی LabStock، اصول زیر به عنوان پایه اصلی رعایت شده‌اند:
- **انتزاع (Abstraction):** تفکیک منطق تجاری (مانند قوانین FEFO و سقف درخواست) از جزئیات زیرساختی (داده‌بان یا رابط کاربری).
- **پنهان‌سازی اطلاعات (Information Hiding):** هر ماژول تنها از طریق اینترفیس‌های تعریف‌شده با دیگران در تعامل است.
- **جداسازی مسئولیت‌ها (Separation of Concerns):** هر ماژول مسئول یک وظیفه مشخص در دامنه انبار است (مثلاً مدیریت کاتالوگ از مدیریت حسابرسی جداسازی شده است).
- **SOLID Principles:**
  - *Single Responsibility:* هر مدل داده و سرویس تنها یک مسئولیت دارد.
  - *Open/Closed:* ماژول‌ها برای گسترش (مانند افزودن نوع جدید انبار) قابل توسعه اما برای تغییر در رفتار پایه، بسته هستند.
  - *Liskov Substitution:* کلاس‌های زیرمجموعه جایگزین‌های معتبر برای کلاس‌های پایه هستند.
  - *Interface Segregation:* اینترفیس‌های کوچک و هدفمند به جای اینترفیس‌های بزرگ و عمومی.
  - *Dependency Inversion:* ماژول‌های سطح بالا به اینترفیس‌ها وابسته هستند، نه به جزئیات پیاده‌سازی ماژول‌های پایین‌دستی.

## ۲. تفکیک ماژول‌ها (Module Decomposition)
سیستم به ۱۰ ماژول اصلی تقسیم شده است تا قابلیت نگهداری و توسعه مستقل افزایش یابد:

| ماژول | مسئولیت اصلی | موجودیت‌های مالک | وابستگی‌ها |
|---|---|---|---|
| M1: کاتالوگ | مدیریت اقلام، دسته‌بندی و MSDS | Item, Category | هیچ |
| M2: موجودی | ثبت ورود/خروج، شمارش و منطق FEFO | StockMovement, Batch, Location | M1, M4 |
| M3: درخواست | چرخه تأیید و سقف درخواست | Request, RequestLine | M1, M2, M4 |
| M4: انقضا/برچسب | مدیریت وضعیت بچ و هشدارها | Batch, ExpiryRule | M1, M2 |
| M5: تجهیزات | سوابق کالیبراسیون و وضعیت دستگاه | Equipment, CalibrationRecord | M1 |
| M6: تأمین/خرید | استعلام قیمت و سفارشات | Supplier, PurchaseOrder | M1, M2 |
| M7: هشدارها | موتور اعلان‌ها و پیام‌های سیستم | Alert, NotificationLog | M2, M3, M4 |
| M8: گزارش‌ها | تولید خروجی‌های تحلیل و ممیزی | Report, AuditLog | M1..M7 |
| M9: هویت/دسترسی | مدیریت کاربران و نقش‌ها | User, Role, Permission | هیچ |
| M10: یکپارچگی | API مالی، بارکد و لاگ‌های سیستم | IntegrationLog, SyncState | M1, M2, M3, M8 |

**نمودار وابستگی ماژول‌ها:** ساختار درختی است که از M1 و M9 به عنوان زیرساخت شروع شده و به سمت ماژول‌های بیزینسی (M2-M5) گسترش می‌یابد. ماژول M8 به عنوان لایه‌ی خروجی، به تمام ماژول‌های پیشین وابسته‌ است.

## ۳. تحلیل Cohesion (انسجام)
هر ماژول بر اساس نوع انسجام تحلیل شده است:

| ماژول | نوع انسجام | امتیاز (۱-۷) | دلیل و تحلیل | اقدام بهبود |
|---|---|---|---|---|
| M1 | Functional | ۷ | تمام متدهای آن حول مدیریت کاتالوگ است | - |
| M2 | Sequential | ۶ | فرآیند ورود و خروج به صورت خطی انجام می‌شود | تفکیک منطق FEFO به یک سرویس مستقل |
| M3 | Communicational | ۵ | مدیریت درخواست‌ها با چندین ذینفع تعامل دارد | استفاده از Event-driven برای اعلان‌ها |
| M4 | Functional | ۷ | مدیریت وضعیت انقضا و قرنطینه | - |
| M5 | Functional | ۷ | مدیریت تجهیزات و سوابق کالیبراسیون | - |
| M6 | Procedural | ۵ | فرآیند خرید شامل مراحل متعددی است | جداسازی منطق استعلام قیمت |
| M7 | Logical | ۶ | هشدارها بر اساس چندین شرط منطقی صادر می‌شوند | - |
| M8 | Logical | ۵ | جمع‌آوری داده از ماژول‌های مختلف برای گزارش | استفاده از CQRS |
| M9 | Functional | ۷ | مدیریت هویت و دسترسی | - |
| M10 | Procedural | ۴ | عملیات‌های هم‌زمان برای همگامی با سیستم‌های خارجی | تفکیک خط لوله همگامی از منطق اصلی |

## ۴. تحلیل Coupling (کوپلاژ)
ارتباط بین ماژول‌ها به منظور کاهش وابستگی‌های مستقیم به حداقل رسیده است:

| جفت ماژول | نوع کوپلاژ | توصیف و منطق | اقدام کاهش |
|---|---|---|---|
| M3 $\rightarrow$ M2 | Data | درخواست مصرف به موجودی فعلی نیاز دارد | استفاده از DTO |
| M2 $\rightarrow$ M1 | Content | موجودی به اطلاعات کاتالوگ وابسته است | استفاده از IDهای کاتالوگ |
| M3 $\rightarrow$ M4 | Stamp | درخواست‌ها وضعیت انقضا را چک می‌کنند | استفاده از Event |
| M8 $\rightarrow$ M1..M7 | Common | گزارش‌ها به داده‌های تمام ماژول‌ها نیاز دارند | استفاده از Read Model |
| M10 $\rightarrow$ M8 | Data | گزارش‌های یکپارچگی از خروجی ممیزی استفاده می‌کنند | استفاده از API |

**ماتریس وابستگی:** (ماتریس درمانی - در نمودار وابستگی نمایش داده شده است)

## ۵. نمودار کلاس‌های هسته (Core Domain Class Diagram)
نمودار زیر کلاس‌های اصلی مدل LabStock و روابط میان آن‌ها را نشان می‌دهد:

```mermaid
classDiagram
    class Item {
        +String id
        +String name
        +Category category
        +Double unitPrice
        +MSDS details
    }
    class Category {
        +String id
        +String name
        +String description
    }
    class Batch {
        +String id
        +Item item
        +LocalDate expiryDate
        +Integer quantity
        +Status status
    }
    class StockMovement {
        +String id
        +Batch batch
        +Integer amount
        +MovementType type
        +LocalDateTime timestamp
    }
    class StockRequest {
        +String id
        +User requester
        +RequestStatus status
        +DateTime submittedAt
    }
    class RequestLine {
        +Batch batch
        +Integer quantity
        +String reason
    }
    class Approval {
        +String id
        +Request request
        +User approver
        +Boolean isApproved
        +LocalDateTime timestamp
    }
    class Equipment {
        +String id
        +String model
        +CalibrationRecord record
        +Boolean isActive
    }
    class CalibrationRecord {
        +String id
        +LocalDate lastCalibrated
        +LocalDate nextDueDate
        +String result
    }
    class Supplier {
        +String id
        +String name
        +String contactInfo
    }
    class PurchaseOrder {
        +String id
        +Supplier supplier
        +List<RequestLine> lines
        +OrderStatus status
    }
    class Alert {
        +String id
        +AlertType type
        +Integer severity
        +LocalDateTime triggerTime
    }
    class User {
        +String id
        +String name
        +Role role
    }
    class AuditLog {
        +String id
        +String action
        +String oldValue
        +String newValue
        +User actor
        +LocalDateTime timestamp
    }

    Item "1" *-- "many" Batch
    Category "1" *-- "many" Item
    Batch "1" *-- "many" StockMovement
    StockRequest "1" *-- "many" RequestLine
    RequestLine "many" *-- "1" Batch
    Request "1" *-- "many" Approval
    Equipment "1" *-- "many" CalibrationRecord
    PurchaseOrder "1" *-- "many" RequestLine
    PurchaseOrder "many" -- "1" Supplier
    AuditLog "many" -- "1" User
    User "1" -- "many" Request
    Alert "many" -- "1" Item
    Alert "many" -- "1" User
    Equipment "many" -- "1" User
```

## ۶. طراحی واسط‌ها (Service Interfaces)
واسطه‌های زیر در سطح ماژولار برای ارتباط بین ماژول‌ها و لایه‌های بالاتر تعریف شده‌اند:

| واسط | متد | مسیر (Endpoint) | ورودی (DTO) | خروجی | شرح |
|---|---|---|---|---|---|
| **M2: StockService** | POST | `/api/v1/stock/issue` | `IssueRequest` | `IssueResponse` | خروج کالا با منطق FEFO |
| | GET | `/api/v1/stock/{id}` | - | `StockDetails` | دریافت جزئیات موجودی |
| **M3: RequestService** | POST | `/api/v1/request` | `RequestDTO` | `RequestID` | ثبت درخواست مصرف |
| | GET | `/api/v1/request/{id}` | - | `RequestStatus` | پیگیری وضعیت درخواست |
| **M4: BatchService** | POST | `/api/v1/batch/quarantine` | `BatchID` | `Status` | قرنطینه فوری یک بچ |
| | GET | `/api/v1/batch/expiry` | `Filter` | `List<Batch>` | لیست بچ‌های نزدیک انقضا |
| **M5: EquipmentService** | POST | `/api/v1/equipment/calibrate` | `CalibrationData` | `Status` | ثبت کالیبراسیون |
| | GET | `/api/v1/equipment/status` | - | `List<Status>` | وضعیت سلامت تجهیزات |
| **M7: AlertService** | POST | `/api/v1/alerts` | `AlertPayload` | `Status` | ارسال هشدار به کاربران |
| | GET | `/api/v1/alerts/active` | `UserID` | `List<Alert>` | لیست هشدارهای فعال |
| **M8: ReportService** | GET | `/api/v1/reports/consumption` | `Filter` | `ReportData` | گزارش مصرف به تفکیک |
| | GET | `/api/v1/reports/audit` | `Range` | `AuditList` | لاگ‌های ممیزی |

## ۷. تصمیمات معماری (ADRs)

**ADR-01: Modular Monolith Architecture**
- **Context:** تیم ۴ نفره و محدودیت زمان ۱۲ هفته.
- **Decision:** استفاده از معماری ماژولار (Modular Monolith) در قالب یک پروژه Django/FastAPI واحد با تقسیمات ماژولی واضح.
- **Reason:** کاهش پیچیدگی عملیاتی نسبت به Microservices و حفظ قابلیت جداسازی در آینده.

**ADR-02: FEFO Enforcement in Domain Service**
- **Context:** منطق خروج کالا بر پایه انقضا (FEFO) باید بدون خطا اجرا شود.
- **Decision:** منطق FEFO در لایه Domain Service پیاده‌سازی می‌شود و نه در UI یا Controller.
- **Reason:** تضمین یکپارچگی قوانین تجاری در تمام نقاط دسترسی (وب، اپلیکیشن موبایل، API).

**ADR-03: Audit Log - Append-Only Table**
- **Context:** نیاز به لاگ ممیزی غیرقابل تغییر برای بخش‌های حساس (موجودی، قیمت).
- **Decision:** لاگ‌ها در جدولی جداگانه که فقط قابلیت `INSERT` دارد ذخیره می‌شوند.
- **Reason:** جلوگیری از دستکاری تاریخچه توسط کاربران با دسترسی‌های مدیریتی.

## ۸. ریسک‌های طراحی و تصمیمات جبرانی
- **ریسک ۱:** اشتراک موجودیت `Batch` بین M2 و M4.
  * *تصمیم:* استفاده از مدل مشترک در Domain Layer و دسترسی هر دو ماژول به آن از طریق سرویس‌های واسط.
- **ریسک ۲:** تراکنش‌های چند-ماژولی در خروج کالا (M3 و M2).
  * *تصمیم:* استفاده از Transactional Outbox و رویدادهای داخلی برای اطمینان از بروزرسانی همزمان موجودی و لاگ ممیزی.
- **ریسک ۳:** پیچیدگی منطق تایید دو نفره (BR-05).
  * *تصمیم:* استفاده از یک Finite State Machine (FSM) برای مدیریت وضعیت‌های درخواست (Request Status).

## ۹. چک‌لیست تحویل
- [x] اصول SOLID و تفکیک ماژول‌ها در متن ذکر شده‌اند؟
- [x] ماژول‌ها (M1..M10) با وظایف صحیح شناسایی شده‌اند؟
- [x] نمودار وابستگی ماژول‌ها (Dependency Graph) درستی دارد؟
- [x] تحلیل Cohesion و Coupling برای هر ماژول انجام شده است؟
- [x] نمودار کلاس‌های هسته (Class Diagram) روابط صحیح را نشان می‌دهد؟
- [x] قراردادهای واسط (Service Interfaces) برای ماژول‌های کلیدی تعریف شده‌اند؟
- [x] تصمیمات معماری (ADR-01..03) مستند شده‌اند؟
- [x] متون فارسی در کادر درست قرار گرفته‌اند؟

</div>
