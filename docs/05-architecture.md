<div dir="rtl" align="right">

# معماری سیستم و طراحی لایه‌ای — سامانه مدیریت انبار آزمایشگاه تشخیصی بیمارستان (LabStock)
> این مستند، ساختار فنی، لایه‌های نرم‌افزاری و استراتژی‌های زیرساختی سیستم را شرح می‌دهد.

## ۱. سبک معماری انتخابی و منطق آن
برای پروژه LabStock، از سبک **Modular Monolith** با طراحی **Layered Architecture** استفاده می‌شود.
- **دلیل انتخاب:** با توجه به محدودیت زمان (۱۱ هفته) و تعداد تیم (۴ نفر)، Microservices پیچیدگی عملیاتی و هزینه‌ی ارتباطات شبکه را بیش از حد افزایش می‌دهد. در مقابل، Modular Monolith اجازه می‌دهد ماژول‌ها (M1..M10) در سطح منطق تجاری (Domain) از هم جدا باشند و در زمان نیاز، به راحتی به سرویس‌های مجزا تبدیل شوند.
- **پایه‌سازی:** از رویکرد **API-First** برای طراحی واسط‌های بین ماژول‌ها استفاده می‌شود تا اطمینان حاصل شود که هر ماژول به عنوان یک سرویس مستقل عمل می‌کند.

## ۲. نمودار معماری لایه‌ای
معماری سیستم در چهار لایه اصلی سازماندهی شده است:

```mermaid
flowchart TD
    subgraph "Presentation Layer (React 18 + TypeScript)"
        UI[User Interfaces]
        RTL[Persian RTL Engine]
    end

    subgraph "Gateway Layer (Nginx & JWT)"
        NGX[Nginx Reverse Proxy]
        AUTH[JWT Auth Filter]
    end

    subgraph "Application/Domain Layer (Django/FastAPI)"
        M1[Module M1-M10]
        DOMAIN[Domain Logic & Models]
        REPOS[Repository Pattern]
    end

    subgraph "Data & Infrastructure Layer"
        DB[(PostgreSQL 16)]
        CACHE[(Redis)]
        LOG[Audit Log & Tasks]
    end

    UI --> NGX
    NGX --> AUTH
    AUTH --> M1
    M1 --- DOMAIN
    DOMAIN --- REPOS
    REPOS --- DB
    REPOS --- CACHE
    REPOS --- LOG
```

## ۳. مسئولیت‌ها و قواعد عبور لایه
هر لایه دارای وظایف مشخصی است و برای حفظ سلامت سیستم، محدودیت‌های عبور (Allowed Direction) اعمال می‌شود:

| لایه | مسئولیت اصلی | مجاز به فراخوانی | ممنوع |
|---|---|---|---|
| **Presentation** | نمایش داده، مدیریت وضعیت UI، ورودی کاربران | Gateway | مستقیم به Domain یا Data |
| **Gateway** | مسیریابی، امنیت (Auth)، فشرده‌سازی | Application | مستقیم به Presentation |
| **Application** | منطق تجاری، پردازش درخواست‌ها، مدیریت تراکنش‌ها | Data | مستقیم به Presentation |
| **Data** | پرس‌وجوهای پایگاه‌داده، کش، ذخیره‌سازی فایل | هیچ‌کدام | هیچ‌کدام |

## ۴. نگاشت ماژول‌ها بر روی لایه‌ها
ماژول‌های سیستم (M1..M10) در لایه‌ی **Application** مستقر می‌شوند، اما هر کدام بخش‌های خاصی در لایه‌های دیگر دارند:

- **Core Modules (M1, M2, M3, M4, M5, M6):** در لایه‌ی Application قرار دارند. منطق‌های تجاری (مثل FEFO) در این ماژول‌ها پیاده می‌شوند.
- **Cross-cutting Modules (M7, M8, M9, M10):** بخشی از منطق در Application و بخش‌های مربوط به مانیتورینگ و گزارش‌دهی در لایه‌ی Data و Infrastructure مدیریت می‌شوند.
- **Shared Services:** هندلرهای کالیبراسیون و هشدارها در لایه‌ی Domain به عنوان سرویس‌های مشترک تعریف می‌شوند.

## ۵. اینترفیس‌های کلیدی (REST Contracts)
برای برقراری ارتباط بین ماژول‌ها و لایه‌های خارجی، واسط‌های زیر تعریف شده‌اند:

| ماژول | متد | مسیر (Endpoint) | ورودی (DTO) | خروجی | شرح |
|---|---|---|---|---|---|
| **M2: Stock** | POST | `/api/v1/stock/issue` | `IssueRequest` | `IssueResponse` | خروج کالا با منطق FEFO |
| **M2: Stock** | GET | `/api/v1/stock/{id}` | - | `StockDetails` | دریافت جزئیات موجودی |
| **M3: Request** | POST | `/api/v1/request` | `RequestDTO` | `RequestID` | ثبت درخواست مصرف |
| **M3: Request** | GET | `/api/v1/request/{id}` | - | `RequestStatus` | پیگیری وضعیت درخواست |
| **M4: Batch** | POST | `/api/v1/batch/quarantine` | `BatchID` | `Status` | قرنطینه فوری یک بچ |
| **M4: Batch** | GET | `/api/v1/batch/expiry` | `Filter` | `List<Batch>` | لیست بچ‌های نزدیک انقضا |
| **M7: Alert** | POST | `/api/v1/alerts` | `AlertPayload` | `Status` | ارسال هشدار به کاربران |
| **M8: Report** | GET | `/api/v1/reports/consumption` | `Filter` | `ReportData` | گزارش مصرف به تفکیک آزمایشگاه |

**نمونه JSON برای خروج کالا (M2):**
- **Request:** `{"batch_id": "B-2023-01", "quantity": 5, "reason": "Routine consumption"}`
- **Response (Success):** `{"status": "success", "issued_at": "2023-11-30T10:00:00Z", "audit_id": "LOG-998"}`
- **Response (Error - Insufficient Stock):** `{"error": "INSUFFICIENT_STOCK", "available": 2, "requested": 5}`

## ۶. قرارداد رویدادهای داخلی (Domain Events)
سیستم از رویدادهای غیرهم‌زمان برای کاهش کوپلاژ استفاده می‌کند:

| نام رویداد | فرستنده (Publisher) | شنوندگان (Subscribers) | داده‌های محمول | تضمین تحویل |
|---|---|---|---|---|
| `InventoryChanged` | M2 | M7, M8 | BatchID, NewQty, Type | At least once |
| `ExpiryWarningRaised` | M4 | M7, M9 | BatchID, DaysToExpiry | At least once |
| `CalibrationDue` | M5 | M7, M8 | EquipmentID, DueDate | At least once |
| `RequestApproved` | M3 | M2, M10 | RequestID, ApproverID | Exactly once |

## ۷. دیدگاه استقرار (Deployment View)
سیستم بر پایه کانتینرها در محیط لینوکسی مستقر می‌شود:

```mermaid
flowchart LR
    User((User/Browser)) --> Nginx[Nginx Proxy]
    subgraph "App Cluster"
        Nginx --> Gateway[JWT Filter]
        Gateway --> App[Django/FastAPI App]
        App --> Workers[Task Workers]
    end
    subgraph "Storage"
        App --- DB[(PostgreSQL)]
        App --- Cache[(Redis)]
        App --- Logs[(Audit Logs)]
    end
    Workers --- Logs
```

- **Nginx:** مدیریت درخواست‌های HTTP، SSL و Rate Limiting.
- **Django/FastAPI:** مدیریت منطق ماژولار و REST APIها.
- **Redis:** مدیریت کش و صف‌های پیام برای هشدارها و وظایف پس‌زمینه.
- **PostgreSQL:** پایگاه داده اصلی با پشتیبانی از تراکنش‌های ACID.

## ۸. تاکتیک‌های معماری برای NFRها
| NFR | تاکتیک معماری | محل پیاده‌سازی |
|---|---|---|
| **NFR-01 (Performance)** | Caching & Read Replicas | Redis & PostgreSQL Indexing |
| **NFR-02 (Availability)** | Container Orchestration | Docker & Health Checks |
| **NFR-03 (Security)** | JWT & RBAC | Gateway & Domain Layer |
| **NFR-04 (Auditability)** | Append-only Audit Table | Data Layer |
| **NFR-05 (Usability)** | RTL-First UI Framework | Presentation Layer |
| **NFR-06 (Maintainability)** | Modular Monolith | Application Layer |
| **NFR-07 (Reliability)** | Transactional Integrity | Application Layer |
| **NFR-08 (Scalability)** | Stateless App Design | Application Layer |
| **NFR-09 (Compliance)** | Data Masking & Role Isolation | Domain & Data Layer |
| **NFR-10 (Backup)** | WAL & Point-in-time Recovery | Data Layer |

## ۹. تصمیمات معماری (ADRs)

**ADR-01: Modular Monolith**
- **Context:** تیم ۴ نفره و محدودیت زمان ۱۲ هفته.
- **Decision:** استفاده از معماری ماژولار (Modular Monolith) در قالب یک پروژه Django/FastAPI واحد با تقسیمات ماژولی واضح.
- **Reason:** کاهش پیچیدگی عملیاتی و هزینه‌ی ارتباطات شبکه نسبت به Microservices در این ابعاد پروژه.

**ADR-02: FEFO Enforcement in Domain Service**
- **Context:** منطق خروج کالا بر پایه انقضا (FEFO) باید بدون خطا اجرا شود.
- **Decision:** منطق FEFO در لایه Domain Service پیاده‌سازی می‌شود و نه در UI یا Controller.
- **Reason:** تضمین یکپارچگی قوانین تجاری در تمام نقاط دسترسی (وب، اپلیکیشن موبایل، API).

**ADR-03: Audit Log Append-Only Table**
- **Context:** نیاز به لاگ ممیزی غیرقابل تغییر برای بخش‌های حساس (موجودی، قیمت).
- **Decision:** لاگ‌ها در جدولی جداگانه که فقط قابلیت `INSERT` دارد ذخیره می‌شوند.
- **Reason:** جلوگیری از دستکاری تاریخچه توسط کاربران با دسترسی‌های مدیریتی.

## ۱۰. چک‌لیست تحویل
- [x] معماری لایه‌ای و ماژولار به درستی تعریف و مستند شده است؟
- [x] نمودار Deployment و لایه‌ها در متن آمده است؟
- [x] قراردادهای واسط (M2, M3, M4) به طور کامل با نمونه JSON ثبت شده‌اند؟
- [x] رویدادهای داخلی (Domain Events) و نقشه آن‌ها ذکر شده است؟
- [x] تاکتیک‌های معماری برای تمام NFRها در جدول مشخص شده‌اند؟
- [x] متون فارسی با ساختار RTL در کادر div قرار گرفته‌اند؟

</div>
