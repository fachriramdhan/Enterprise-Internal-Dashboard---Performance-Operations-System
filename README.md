# Enterprise Internal Dashboard / Performance & Operations System

> Sistem manajemen internal berbasis web untuk monitoring KPI, absensi live, administrasi dinas, dan customer relationship management (CRM).

[![.NET Version](https://img.shields.io/badge/.NET-8.0-blue.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-In%20Development-yellow.svg)]()

---

## 📋 Daftar Isi

- [Overview](#-overview)
- [Fitur Utama](#-fitur-utama)
- [Target User](#-target-user)
- [Teknologi Stack](#-teknologi-stack)
- [Arsitektur Sistem](#-arsitektur-sistem)
- [Struktur Database](#-struktur-database)
- [Struktur Proyek](#-struktur-proyek)
- [Modul-Modul](#-modul-modul)
- [Role & Hak Akses](#-role--hak-akses)
- [Installation Guide](#-installation-guide)
- [API Documentation](#-api-documentation)
- [Roadmap Pengembangan](#-roadmap-pengembangan)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**Enterprise Internal Dashboard** adalah sistem manajemen internal yang dirancang untuk meningkatkan efisiensi operasional perusahaan melalui:

- **Monitoring KPI Real-time**: Pelacakan performa karyawan berdasarkan Key Performance Indicators
- **Absensi Live Streaming**: Manajemen jadwal dan monitoring aktivitas live streaming/online
- **Administrasi Dinas**: Pengelolaan perjalanan dinas dan approval workflow
- **Customer Relationship Management**: Pengelolaan data customer dan sales account

Sistem ini dibangun dengan pendekatan **modular** dan **scalable**, memungkinkan penambahan fitur di masa depan tanpa mengubah struktur dasar.

---

## ✨ Fitur Utama

### 1. **KPI Management System**
- ✅ Pencatatan KPI bulanan dengan multiple goals per karyawan
- ✅ Tracking per meeting/mingguan dengan notes
- ✅ Auto-calculation KPI berdasarkan weighted achievement
- ✅ Rekap KPI tahunan dengan visualisasi chart
- ✅ Export report ke Excel/PDF
- ✅ Approval workflow KPI oleh atasan
- ✅ Color-coded status (🔴 Kurang | 🟡 Cukup | 🟢 Baik)

### 2. **Live Attendance Tracking**
- ✅ Scheduling live streaming activities
- ✅ Multi-platform support (TikTok, Instagram, Shopee, YouTube, dll)
- ✅ Auto-status update (Scheduled → Live → Done)
- ✅ Duration tracking otomatis
- ✅ Rekap total live per host per periode

### 3. **Business Trip Management**
- ✅ Pengajuan dinas luar kota
- ✅ Multi-level approval system
- ✅ Auto-calculation total biaya
- ✅ Tracking status (Pending/Approved/Rejected)
- ✅ History perjalanan dinas lengkap

### 4. **Customer & Sales Account (CRM)**
- ✅ Comprehensive customer profiling
- ✅ Multi-address management (Billing, Office, Shipping)
- ✅ Customer categorization & segmentation
- ✅ Industry & sub-industry classification
- ✅ Status tracking (Active/Inactive/Prospect)
- ✅ Contact history & notes

### 5. **Additional Features**
- ✅ Role-based access control (RBAC)
- ✅ Audit trail untuk semua transaksi
- ✅ Dashboard analytics & reporting
- ✅ Responsive design (mobile-friendly)
- ✅ Export data (Excel, PDF, CSV)
- ✅ Real-time notifications
- ✅ Advanced search & filtering

---

## 👥 Target User

| Role | Deskripsi | Akses Utama |
|------|-----------|-------------|
| **Admin** | Full access ke seluruh sistem | All modules + User management |
| **HR** | Human Resources | KPI, Absensi, Dinas Luar Kota |
| **Manager/Supervisor** | Approval & monitoring team | Dashboard, Reports, Approval workflow |
| **Sales** | Tim penjualan | Customer Account Management |
| **Karyawan** | Staff umum | View own KPI & attendance (read-only) |

---

## 🛠 Teknologi Stack

### Backend
- **Framework**: ASP.NET Core 8.0 MVC/Web API
- **ORM**: Entity Framework Core 8.0
- **Database**: MySQL 8.0 (via MAMP)
- **Authentication**: JWT Bearer Token / Cookie-based Auth
- **Authorization**: Role-based Access Control (RBAC)

### Frontend
- **Template Engine**: Razor Pages (.cshtml)
- **CSS Framework**: Tailwind CSS 3.x
- **JavaScript**: Vanilla JS / Alpine.js (lightweight)
- **Charts**: Chart.js / ApexCharts
- **Icons**: Heroicons / Font Awesome

### Development Tools
- **IDE**: Visual Studio 2022 / VS Code
- **Version Control**: Git & GitHub
- **API Testing**: Postman / Swagger
- **Database Management**: phpMyAdmin (MAMP)

### Dependencies (NuGet Packages)
```xml
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.*" />
<PackageReference Include="Pomelo.EntityFrameworkCore.MySql" Version="8.0.*" />
<PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.0.*" />
<PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="8.0.*" />
<PackageReference Include="AutoMapper.Extensions.Microsoft.DependencyInjection" Version="12.0.*" />
<PackageReference Include="Serilog.AspNetCore" Version="8.0.*" />
<PackageReference Include="EPPlus" Version="7.0.*" />
<PackageReference Include="iTextSharp.LGPLv2.Core" Version="3.4.*" />
```

---

## 🏗 Arsitektur Sistem

### Design Pattern
Sistem ini menggunakan **Clean Architecture** dengan pemisahan concern yang jelas:

```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│   (Controllers, Views, ViewModels)      │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Business Logic Layer            │
│          (Services, Helpers)            │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Data Access Layer               │
│  (Models, DbContext, Repositories)      │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│            Database (MySQL)             │
└─────────────────────────────────────────┘
```

### Request Flow
```
User Request → Controller → Service → Repository → Database
                   ↓
              ViewModel ← Service Result
                   ↓
                 View
```

---

## 💾 Struktur Database

### Entity Relationship Diagram (ERD) - Ringkasan

```
┌──────────────┐
│    Users     │ ─┐
│ (Karyawan)   │  │
└──────────────┘  │
                  │ 1:N
      ┌───────────┴────────┬─────────────┬──────────────┐
      │                    │             │              │
      ▼                    ▼             ▼              ▼
┌──────────┐     ┌─────────────┐  ┌──────────┐  ┌─────────────┐
│ KpiGoals │     │LiveAttendance│ │BusinessTrip│ │CustomerAcct │
└─────┬────┘     └─────────────┘  └──────────┘  └─────────────┘
      │ 1:N
      ▼
┌─────────────┐
│ KpiMonthly  │
└──────┬──────┘
       │ 1:N
       ▼
┌─────────────┐
│ KpiMeeting  │
└─────────────┘
```

### 1. Users (Tabel Master Karyawan)

```sql
CREATE TABLE Users (
    UserId INT PRIMARY KEY AUTO_INCREMENT,
    EmpId VARCHAR(20) UNIQUE NOT NULL,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE NOT NULL,
    PasswordHash VARCHAR(255) NOT NULL,
    JobPosition VARCHAR(100),
    Department VARCHAR(100),
    PhoneNumber VARCHAR(20),
    IsActive BOOLEAN DEFAULT TRUE,
    RoleId INT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CreatedBy INT,
    UpdatedBy INT,
    
    FOREIGN KEY (RoleId) REFERENCES Roles(RoleId)
);
```

**Fields Explanation:**
- `UserId`: Primary key, auto-increment
- `EmpId`: Employee ID unik untuk setiap karyawan (contoh: EMP001)
- `FullName`: Nama lengkap karyawan
- `Email`: Email untuk login (unique)
- `PasswordHash`: Password yang sudah di-hash (bcrypt/argon2)
- `JobPosition`: Jabatan (Manager, Staff, Sales, dll)
- `Department`: Departemen/divisi
- `IsActive`: Status aktif/non-aktif karyawan
- `RoleId`: Foreign key ke tabel Roles untuk authorization

---

### 2. Roles (Tabel Role User)

```sql
CREATE TABLE Roles (
    RoleId INT PRIMARY KEY AUTO_INCREMENT,
    RoleName VARCHAR(50) UNIQUE NOT NULL,
    Description VARCHAR(255),
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Data seed
INSERT INTO Roles (RoleName, Description) VALUES
('Admin', 'Full system access'),
('HR', 'Human Resources access'),
('Manager', 'Manager/Supervisor access'),
('Sales', 'Sales team access'),
('Employee', 'Basic employee access');
```

---

### 3. KpiGoals (Tabel Goal KPI)

```sql
CREATE TABLE KpiGoals (
    KpiGoalId INT PRIMARY KEY AUTO_INCREMENT,
    UserId INT NOT NULL,
    GoalName VARCHAR(200) NOT NULL,
    Description TEXT,
    Weight DECIMAL(5,2) NOT NULL, -- Bobot dalam persen (0-100)
    IsActive BOOLEAN DEFAULT TRUE,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CreatedBy INT,
    
    FOREIGN KEY (UserId) REFERENCES Users(UserId) ON DELETE CASCADE
);
```

**Contoh Data:**
```
KpiGoalId | UserId | GoalName              | Weight
----------|--------|-----------------------|-------
1         | 5      | Sales Target          | 40.00
2         | 5      | Customer Satisfaction | 30.00
3         | 5      | Product Knowledge     | 30.00
```

**Constraint:** Total weight untuk satu user harus = 100%

---

### 4. KpiMonthly (Tabel KPI Bulanan)

```sql
CREATE TABLE KpiMonthly (
    KpiMonthlyId INT PRIMARY KEY AUTO_INCREMENT,
    KpiGoalId INT NOT NULL,
    UserId INT NOT NULL,
    Month INT NOT NULL, -- 1-12
    Year INT NOT NULL,
    Target DECIMAL(15,2) NOT NULL,
    Achievement DECIMAL(15,2) DEFAULT 0,
    ResultKpi DECIMAL(5,2) DEFAULT 0, -- Auto-calculated
    Status VARCHAR(20), -- 'Kurang', 'Cukup', 'Baik'
    Notes TEXT,
    ApprovedBy INT,
    ApprovedAt DATETIME,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (KpiGoalId) REFERENCES KpiGoals(KpiGoalId) ON DELETE CASCADE,
    FOREIGN KEY (UserId) REFERENCES Users(UserId) ON DELETE CASCADE,
    FOREIGN KEY (ApprovedBy) REFERENCES Users(UserId),
    
    UNIQUE KEY unique_kpi_monthly (KpiGoalId, Month, Year)
);
```

**Formula Calculation:**
```
ResultKpi = (Achievement / Target) × Weight

Contoh:
- Target: 100 unit
- Achievement: 120 unit
- Weight: 40%
- ResultKpi = (120/100) × 40 = 48%
```

**Status Logic:**
- 🔴 Kurang: ResultKpi < 70%
- 🟡 Cukup: ResultKpi 70% - 89%
- 🟢 Baik: ResultKpi ≥ 90%

---

### 5. KpiMeetings (Tabel KPI per Meeting)

```sql
CREATE TABLE KpiMeetings (
    KpiMeetingId INT PRIMARY KEY AUTO_INCREMENT,
    KpiMonthlyId INT NOT NULL,
    MeetingDate DATE NOT NULL,
    WeekNumber INT, -- Minggu ke-berapa dalam bulan
    Achievement DECIMAL(15,2) NOT NULL,
    Notes TEXT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CreatedBy INT,
    
    FOREIGN KEY (KpiMonthlyId) REFERENCES KpiMonthly(KpiMonthlyId) ON DELETE CASCADE
);
```

**Use Case:** 
- Manager melakukan review KPI mingguan
- Setiap meeting dicatat progress achievement
- Total achievement di KpiMonthly = sum dari KpiMeetings (opsional)

---

### 6. KpiYearlySummary (View - Rekap Tahunan)

```sql
CREATE VIEW KpiYearlySummary AS
SELECT 
    u.UserId,
    u.EmpId,
    u.FullName AS GoalOwner,
    u.JobPosition,
    km.Year,
    MAX(CASE WHEN km.Month = 1 THEN km.ResultKpi END) AS January,
    MAX(CASE WHEN km.Month = 2 THEN km.ResultKpi END) AS February,
    MAX(CASE WHEN km.Month = 3 THEN km.ResultKpi END) AS March,
    MAX(CASE WHEN km.Month = 4 THEN km.ResultKpi END) AS April,
    MAX(CASE WHEN km.Month = 5 THEN km.ResultKpi END) AS May,
    MAX(CASE WHEN km.Month = 6 THEN km.ResultKpi END) AS June,
    MAX(CASE WHEN km.Month = 7 THEN km.ResultKpi END) AS July,
    MAX(CASE WHEN km.Month = 8 THEN km.ResultKpi END) AS August,
    MAX(CASE WHEN km.Month = 9 THEN km.ResultKpi END) AS September,
    MAX(CASE WHEN km.Month = 10 THEN km.ResultKpi END) AS October,
    MAX(CASE WHEN km.Month = 11 THEN km.ResultKpi END) AS November,
    MAX(CASE WHEN km.Month = 12 THEN km.ResultKpi END) AS December,
    AVG(km.ResultKpi) AS AverageKpi
FROM Users u
LEFT JOIN KpiMonthly km ON u.UserId = km.UserId
GROUP BY u.UserId, u.EmpId, u.FullName, u.JobPosition, km.Year;
```

**Keuntungan menggunakan View:**
- Data selalu real-time dari KpiMonthly
- Tidak perlu maintain tabel fisik
- Query lebih efisien

---

### 7. LiveAttendance (Tabel Absen Live Streaming)

```sql
CREATE TABLE LiveAttendance (
    LiveAttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    UserId INT NOT NULL,
    StreamingDate DATE NOT NULL,
    ScheduleStart DATETIME NOT NULL,
    ScheduleEnd DATETIME,
    ActualStart DATETIME,
    ActualEnd DATETIME,
    Platform VARCHAR(50) NOT NULL, -- TikTok, Instagram, Shopee, YouTube
    StreamTitle VARCHAR(200),
    Status VARCHAR(20) DEFAULT 'Scheduled', -- Scheduled, Live, Done, Cancelled
    DurationMinutes INT, -- Auto-calculated
    Notes TEXT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (UserId) REFERENCES Users(UserId) ON DELETE CASCADE
);
```

**Status Auto-Update Logic:**
```
Current Time < ScheduleStart → Scheduled
Current Time between ScheduleStart and ScheduleEnd → Live
Current Time > ScheduleEnd → Done
```

**Duration Calculation:**
```sql
DurationMinutes = TIMESTAMPDIFF(MINUTE, ActualStart, ActualEnd)
```

---

### 8. BusinessTrips (Tabel Dinas Luar Kota)

```sql
CREATE TABLE BusinessTrips (
    BusinessTripId INT PRIMARY KEY AUTO_INCREMENT,
    UserId INT NOT NULL,
    SubmissionDate DATE NOT NULL,
    ApprovalDate DATE,
    StartDate DATE NOT NULL,
    EndDate DATE NOT NULL,
    TotalDays INT NOT NULL,
    DailyAllowance DECIMAL(15,2) NOT NULL,
    TotalAmount DECIMAL(15,2) NOT NULL, -- Auto: TotalDays × DailyAllowance
    Destination VARCHAR(100) NOT NULL,
    Purpose TEXT NOT NULL,
    Status VARCHAR(20) DEFAULT 'Pending', -- Pending, Approved, Rejected
    ApprovedBy INT,
    RejectionReason TEXT,
    TransportationType VARCHAR(50), -- Pesawat, Kereta, Mobil Pribadi
    AccommodationType VARCHAR(50), -- Hotel, Guest House, Tidak Menginap
    Notes TEXT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (UserId) REFERENCES Users(UserId) ON DELETE CASCADE,
    FOREIGN KEY (ApprovedBy) REFERENCES Users(UserId)
);
```

**Calculation:**
```
TotalAmount = TotalDays × DailyAllowance
TotalDays = DATEDIFF(EndDate, StartDate) + 1
```

**Workflow:**
1. Karyawan submit → Status: Pending
2. Manager/HR approve → Status: Approved, set ApprovalDate
3. Manager/HR reject → Status: Rejected, set RejectionReason

---

### 9. CustomerAccounts (Tabel Customer & Sales)

```sql
CREATE TABLE CustomerAccounts (
    CustomerAccountId INT PRIMARY KEY AUTO_INCREMENT,
    AccountOwner INT NOT NULL, -- UserId (Sales)
    AccountName VARCHAR(200) NOT NULL,
    BusinessEntity VARCHAR(100), -- PT, CV, Toko, Koperasi, Perorangan
    CustomerCategory VARCHAR(50), -- Tier 1, Tier 2, Tier 3, VIP
    CustomerType VARCHAR(50), -- Dealer, Direct User, Distributor
    Location VARCHAR(100),
    Region VARCHAR(100),
    PhoneNumber VARCHAR(20),
    Industry VARCHAR(100),
    SubIndustry VARCHAR(100),
    BillingAddress TEXT,
    OfficeAddress TEXT,
    ShippingAddress TEXT,
    Status VARCHAR(20) DEFAULT 'Prospect', -- Prospect, Active, Inactive
    PicName VARCHAR(100), -- Person in Charge
    PicPhone VARCHAR(20),
    PicEmail VARCHAR(100),
    LastContactDate DATE,
    Notes TEXT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CreatedBy INT,
    
    FOREIGN KEY (AccountOwner) REFERENCES Users(UserId) ON DELETE CASCADE
);
```

**Additional Tables (Optional untuk CRM Advanced):**

```sql
-- Tabel untuk log interaksi dengan customer
CREATE TABLE CustomerInteractions (
    InteractionId INT PRIMARY KEY AUTO_INCREMENT,
    CustomerAccountId INT NOT NULL,
    InteractionDate DATETIME NOT NULL,
    InteractionType VARCHAR(50), -- Call, Email, Meeting, Visit
    Subject VARCHAR(200),
    Notes TEXT,
    CreatedBy INT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (CustomerAccountId) REFERENCES CustomerAccounts(CustomerAccountId) ON DELETE CASCADE
);

-- Tabel untuk opportunity/lead
CREATE TABLE SalesOpportunities (
    OpportunityId INT PRIMARY KEY AUTO_INCREMENT,
    CustomerAccountId INT NOT NULL,
    OpportunityName VARCHAR(200) NOT NULL,
    EstimatedValue DECIMAL(15,2),
    Probability DECIMAL(5,2), -- 0-100%
    Stage VARCHAR(50), -- Lead, Qualified, Proposal, Negotiation, Closed Won, Closed Lost
    ExpectedCloseDate DATE,
    ActualCloseDate DATE,
    Notes TEXT,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (CustomerAccountId) REFERENCES CustomerAccounts(CustomerAccountId) ON DELETE CASCADE
);
```

---

### 10. AuditTrail (Tabel Log Aktivitas)

```sql
CREATE TABLE AuditTrails (
    AuditId INT PRIMARY KEY AUTO_INCREMENT,
    UserId INT NOT NULL,
    Action VARCHAR(100) NOT NULL, -- CREATE, UPDATE, DELETE, LOGIN, LOGOUT
    TableName VARCHAR(100),
    RecordId INT,
    OldValue TEXT,
    NewValue TEXT,
    IpAddress VARCHAR(45),
    UserAgent VARCHAR(255),
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (UserId) REFERENCES Users(UserId)
);
```

**Use Case:**
- Security monitoring
- Track changes untuk compliance
- Debugging issues

---

### Database Indexes (Performance Optimization)

```sql
-- Users
CREATE INDEX idx_users_empid ON Users(EmpId);
CREATE INDEX idx_users_email ON Users(Email);
CREATE INDEX idx_users_role ON Users(RoleId);

-- KpiMonthly
CREATE INDEX idx_kpi_monthly_user_year ON KpiMonthly(UserId, Year);
CREATE INDEX idx_kpi_monthly_goal ON KpiMonthly(KpiGoalId);

-- LiveAttendance
CREATE INDEX idx_live_user_date ON LiveAttendance(UserId, StreamingDate);
CREATE INDEX idx_live_status ON LiveAttendance(Status);

-- BusinessTrips
CREATE INDEX idx_trip_user_date ON BusinessTrips(UserId, StartDate);
CREATE INDEX idx_trip_status ON BusinessTrips(Status);

-- CustomerAccounts
CREATE INDEX idx_customer_owner ON CustomerAccounts(AccountOwner);
CREATE INDEX idx_customer_status ON CustomerAccounts(Status);
```

---

## 📁 Struktur Proyek

```
/EnterpriseDashboard
│
├── 📂 Controllers/
│   ├── AuthController.cs
│   ├── DashboardController.cs
│   ├── 📂 KPI/
│   │   ├── KpiController.cs
│   │   ├── KpiGoalController.cs
│   │   ├── KpiMonthlyController.cs
│   │   ├── KpiMeetingController.cs
│   │   └── KpiReportController.cs
│   ├── 📂 Attendance/
│   │   └── LiveAttendanceController.cs
│   ├── 📂 Travel/
│   │   └── BusinessTripController.cs
│   ├── 📂 Sales/
│   │   ├── CustomerAccountController.cs
│   │   ├── CustomerInteractionController.cs
│   │   └── SalesOpportunityController.cs
│   └── 📂 Admin/
│       ├── UserController.cs
│       └── RoleController.cs
│
├── 📂 Models/
│   ├── 📂 Common/
│   │   ├── BaseEntity.cs
│   │   ├── AuditTrail.cs
│   │   └── Result.cs (Response wrapper)
│   ├── 📂 Auth/
│   │   ├── User.cs
│   │   ├── Role.cs
│   │   └── UserRole.cs
│   ├── 📂 KPI/
│   │   ├── KpiGoal.cs
│   │   ├── KpiMonthly.cs
│   │   ├── KpiMeeting.cs
│   │   └── KpiYearlySummary.cs (View model)
│   ├── 📂 Attendance/
│   │   └── LiveAttendance.cs
│   ├── 📂 Travel/
│   │   └── BusinessTrip.cs
│   └── 📂 Sales/
│       ├── CustomerAccount.cs
│       ├── CustomerInteraction.cs
│       └── SalesOpportunity.cs
│
├── 📂 ViewModels/ (DTO for Views)
│   ├── 📂 Auth/
│   │   ├── LoginViewModel.cs
│   │   ├── RegisterViewModel.cs
│   │   └── ChangePasswordViewModel.cs
│   ├── 📂 KPI/
│   │   ├── KpiGoalCreateViewModel.cs
│   │   ├── KpiMonthlyViewModel.cs
│   │   ├── KpiYearlyViewModel.cs
│   │   └── KpiDashboardViewModel.cs
│   ├── 📂 Attendance/
│   │   ├── LiveAttendanceCreateViewModel.cs
│   │   └── LiveAttendanceReportViewModel.cs
│   ├── 📂 Travel/
│   │   ├── BusinessTripCreateViewModel.cs
│   │   └── BusinessTripApprovalViewModel.cs
│   └── 📂 Sales/
│       ├── CustomerAccountCreateViewModel.cs
│       └── CustomerAccountListViewModel.cs
│
├── 📂 Views/
│   ├── 📂 Shared/
│   │   ├── _Layout.cshtml
│   │   ├── _Sidebar.cshtml
│   │   ├── _Navbar.cshtml
│   │   ├── _Footer.cshtml
│   │   ├── _Pagination.cshtml
│   │   ├── _Alert.cshtml
│   │   └── _ValidationScriptsPartial.cshtml
│   ├── 📂 Auth/
│   │   ├── Login.cshtml
│   │   ├── Register.cshtml
│   │   └── ForgotPassword.cshtml
│   ├── 📂 Dashboard/
│   │   └── Index.cshtml
│   ├── 📂 KPI/
│   │   ├── Index.cshtml (List KPI Goals)
│   │   ├── Create.cshtml
│   │   ├── Edit.cshtml
│   │   ├── Details.cshtml
│   │   ├── Monthly.cshtml
│   │   ├── Yearly.cshtml
│   │   └── Report.cshtml
│   ├── 📂 Attendance/
│   │   ├── Index.cshtml
│   │   ├── Create.cshtml
│   │   └── Schedule.cshtml
│   ├── 📂 Travel/
│   │   ├── Index.cshtml
│   │   ├── Create.cshtml
│   │   ├── Approval.cshtml
│   │   └── History.cshtml
│   ├── 📂 Sales/
│   │   ├── CustomerAccount/
│   │   │   ├── Index.cshtml
│   │   │   ├── Create.cshtml
│   │   │   ├── Edit.cshtml
│   │   │   └── Details.cshtml
│   │   └── Opportunity/
│   │       └── Index.cshtml
│   └── 📂 Admin/
│       ├── Users/
│       │   ├── Index.cshtml
│       │   ├── Create.cshtml
│       │   └── Edit.cshtml
│       └── Roles/
│           └── Index.cshtml
│
├── 📂 Data/
│   ├── ApplicationDbContext.cs
│   ├── DbInitializer.cs
│   └── 📂 Migrations/
│       └── (EF Core migrations files)
│
├── 📂 Services/
│   ├── 📂 Interfaces/
│   │   ├── IAuthService.cs
│   │   ├── IKpiService.cs
│   │   ├── IAttendanceService.cs
│   │   ├── IBusinessTripService.cs
│   │   ├── ICustomerAccountService.cs
│   │   ├── IEmailService.cs
│   │   └── INotificationService.cs
│   └── 📂 Implementations/
│       ├── AuthService.cs
│       ├── KpiService.cs
│       ├── AttendanceService.cs
│       ├── BusinessTripService.cs
│       ├── CustomerAccountService.cs
│       ├── EmailService.cs
│       └── NotificationService.cs
│
├── 📂 Repositories/
│   ├── 📂 Interfaces/
│   │   ├── IGenericRepository.cs
│   │   ├── IUserRepository.cs
│   │   ├── IKpiRepository.cs
│   │   └── ... (lainnya)
│   └── 📂 Implementations/
│       ├── GenericRepository.cs
│       ├── UserRepository.cs
│       ├── KpiRepository.cs
│       └── ... (lainnya)
│
├── 📂 Helpers/
│   ├── DateHelper.cs
│   ├── CalculationHelper.cs
│   ├── EnumHelper.cs
│   ├── FileHelper.cs
│   ├── ExportHelper.cs (Excel/PDF)
│   └── SecurityHelper.cs (Password hashing, etc)
│
├── 📂 Middlewares/
│   ├── RoleAuthorizationMiddleware.cs
│   ├── AuditTrailMiddleware.cs
│   ├── ExceptionHandlingMiddleware.cs
│   └── RequestLoggingMiddleware.cs
│
├── 📂 Filters/
│   ├── ValidateModelAttribute.cs
│   └── ApiExceptionFilter.cs
│
├── 📂 Enums/
│   ├── KpiStatus.cs
│   ├── LiveStatus.cs
│   ├── TripStatus.cs
│   ├── CustomerStatus.cs
│   └── UserRole.cs
│
├── 📂 Extensions/
│   ├── ServiceExtensions.cs
│   ├── MiddlewareExtensions.cs
│   └── DateTimeExtensions.cs
│
├── 📂 Configurations/
│   ├── JwtConfiguration.cs
│   ├── EmailConfiguration.cs
│   └── AppSettings.cs
│
├── 📂 wwwroot/
│   ├── 📂 css/
│   │   ├── site.css
│   │   ├── tailwind.output.css
│   │   └── custom.css
│   ├── 📂 js/
│   │   ├── site.js
│   │   ├── kpi-calculator.js
│   │   ├── chart-config.js
│   │   └── validation.js
│   ├── 📂 images/
│   │   ├── logo.png
│   │   └── avatar-placeholder.png
│   ├── 📂 lib/ (Third-party libraries)
│   │   ├── jquery/
│   │   ├── bootstrap/
│   │   ├── chart.js/
│   │   └── datatables/
│   └── 📂 uploads/ (User uploaded files)
│
├── 📂 Tests/ (Unit & Integration Tests)
│   ├── 📂 UnitTests/
│   │   ├── Services/
│   │   └── Helpers/
│   └── 📂 IntegrationTests/
│       └── Controllers/
│
├── 📄 Program.cs
├── 📄 appsettings.json
├── 📄 appsettings.Development.json
├── 📄 tailwind.config.js
├── 📄 .gitignore
├── 📄 README.md
└── 📄 EnterpriseDashboard.csproj
```

---

## 🎨 Modul-Modul

### Module 1: KPI Management (CORE)

#### A. KPI Bulanan (Detail)

**Endpoint:** `/KPI/Monthly`

**Features:**
- Create/Edit KPI Goal dengan multiple goals per karyawan
- Input Target & Achievement per bulan
- Auto-calculation Result KPI berdasarkan formula
- Tracking per meeting/mingguan dengan KpiMeeting
- Color-coded status indicator
- Approval workflow oleh atasan

**Calculation Logic:**
```csharp
public decimal CalculateResultKpi(decimal target, decimal achievement, decimal weight)
{
    if (target == 0) return 0;
    return (achievement / target) * weight;
}

public string GetKpiStatus(decimal resultKpi)
{
    if (resultKpi >= 90) return "Baik"; // 🟢
    if (resultKpi >= 70) return "Cukup"; // 🟡
    return "Kurang"; // 🔴
}
```

**UI Components:**
- Form input KPI dengan validation
- Progress bar untuk visualisasi achievement
- Status badge dengan color coding
- Table dengan sortable columns
- Modal untuk add/edit KPI

---

#### B. Rekap KPI Tahunan

**Endpoint:** `/KPI/Yearly`

**Features:**
- Display 12 bulan KPI dalam satu table
- Average KPI calculation
- Export to Excel/PDF
- Filter by: Employee, Department, Year
- Visualisasi chart (Line/Bar/Radar)

**Chart Types:**
1. **Line Chart**: Trend KPI per bulan
2. **Bar Chart**: Perbandingan antar karyawan
3. **Radar Chart**: Multi-dimensional KPI view

**Sample View:**
```
┌────────────┬───────┬───────┬─────┬─────┬─────────┐
│ Employee   │ Jan   │ Feb   │ ... │ Dec │ Average │
├────────────┼───────┼───────┼─────┼─────┼─────────┤
│ John Doe   │ 95%   │ 88%   │ ... │ 92% │ 90.5%   │
│ Jane Smith │ 87%   │ 91%   │ ... │ 89% │ 88.7%   │
└────────────┴───────┴───────┴─────┴─────┴─────────┘
```

---

### Module 2: Absen Live (Live Streaming Management)

**Endpoint:** `/Attendance/Live`

**Target Users:**
- Marketing team
- Live host/streamer
- Content creator
- Event organizer

**Features:**
- Schedule live streaming activities
- Multi-platform support (TikTok, Instagram, Shopee, YouTube, Facebook)
- Auto status update berdasarkan waktu
- Duration tracking (actual vs scheduled)
- Rekap total live per host/platform/periode
- Notification reminder sebelum live

**Status Flow:**
```
Scheduled → Live → Done
    ↓
Cancelled
```

**Auto Status Logic:**
```csharp
public string GetLiveStatus(DateTime scheduleStart, DateTime scheduleEnd, DateTime now)
{
    if (now < scheduleStart) return "Scheduled";
    if (now >= scheduleStart && now <= scheduleEnd) return "Live";
    if (now > scheduleEnd) return "Done";
    return "Unknown";
}
```

**Dashboard Metrics:**
- Total live hari ini
- Total durasi live (menit/jam)
- Top performer (host dengan live terbanyak)
- Platform paling banyak digunakan

---

### Module 3: Data Rincian Dinas Luar Kota

**Endpoint:** `/Travel/BusinessTrip`

**Workflow:**

```
1. Karyawan Submit Request
        ↓
2. Manager/HR Review
        ↓
   ┌────┴────┐
   ↓         ↓
Approve   Reject
   ↓         ↓
3. Done   End (with reason)
```

**Features:**
- Form pengajuan dinas dengan detail lengkap
- Multi-level approval (optional)
- Auto-calculation total biaya
- Upload supporting documents (tiket, hotel booking)
- History tracking
- Export report per periode
- Notification untuk approver

**Calculation:**
```csharp
public decimal CalculateTotalAmount(DateTime startDate, DateTime endDate, decimal dailyAllowance)
{
    int totalDays = (endDate - startDate).Days + 1;
    return totalDays * dailyAllowance;
}
```

**Approval Levels (Configurable):**
1. **Level 1**: Direct Manager
2. **Level 2**: HR Department
3. **Level 3**: Finance Department (untuk nilai > threshold tertentu)

---

### Module 4: Data Account Customer Sales (CRM)

**Endpoint:** `/Sales/CustomerAccount`

**CRM Features:**

#### A. Customer Management
- Comprehensive customer profiling
- Multi-address management (Billing, Office, Shipping)
- Contact person management
- Industry & sub-industry categorization
- Customer status tracking (Prospect → Active → Inactive)
- Tier/segmentation management

#### B. Customer Interaction Log (Optional)
- Log semua interaksi dengan customer
- Jenis interaksi: Call, Email, Meeting, Visit
- Timeline view untuk history
- Reminder untuk follow-up

#### C. Sales Opportunity (Optional)
- Tracking sales pipeline
- Stage: Lead → Qualified → Proposal → Negotiation → Closed
- Estimated value & probability
- Expected close date

**Customer Segmentation:**
- **Tier 1**: High-value customers (>Rp 1M/bulan)
- **Tier 2**: Medium-value customers (Rp 500K - 1M)
- **Tier 3**: Small-value customers (<Rp 500K)
- **VIP**: Special handling customers

**Dashboard Metrics:**
- Total customers by status
- Total customers by tier
- Conversion rate (Prospect → Active)
- Sales pipeline value
- Top customers by revenue

---

### Module 5: Dashboard & Analytics

**Endpoint:** `/Dashboard`

**Dashboard Sections:**

#### 1. Overview Cards
```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ 🎯 Avg KPI      │  │ 📹 Live Today   │  │ 👥 Total Emp    │
│    88.5%        │  │    12 Sessions  │  │    156          │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

#### 2. Charts
- KPI Trend (Last 6 months)
- Department Performance Comparison
- Top Performers Leaderboard
- Live Streaming Statistics

#### 3. Recent Activities
- Latest KPI submissions
- Pending business trip approvals
- Recent customer additions
- Upcoming live schedules

#### 4. Quick Actions
- Submit KPI
- Schedule Live
- Add Customer
- Request Business Trip

---

### Module 6: User & Role Management

**Endpoint:** `/Admin/Users`

**Features:**
- CRUD Users
- Role assignment
- Department assignment
- Active/Inactive status
- Password reset
- Bulk import users (CSV/Excel)
- Audit log per user

**Security Features:**
- Password hashing (BCrypt/Argon2)
- Password policy enforcement
- Account lockout after failed attempts
- Two-factor authentication (optional)
- Session management

---

## 🔐 Role & Hak Akses

### Role-Based Access Control (RBAC)

| Module | Admin | HR | Manager | Sales | Employee |
|--------|-------|-----|---------|-------|----------|
| **Dashboard** | ✅ Full | ✅ Full | ✅ Team View | ✅ Own View | ✅ Own View |
| **KPI Management** | ✅ Full | ✅ Full | ✅ Approve + View Team | ✅ View Own | ✅ View Own |
| **KPI Reports** | ✅ Export All | ✅ Export All | ✅ Export Team | ❌ | ✅ View Own |
| **Live Attendance** | ✅ Full | ✅ Full | ✅ View Team | ✅ View Own | ✅ View Own |
| **Business Trip** | ✅ Full | ✅ Approve All | ✅ Approve Team | ✅ Submit Own | ✅ Submit Own |
| **Customer Account** | ✅ Full | ❌ | ✅ View Team | ✅ Full (Own) | ❌ |
| **User Management** | ✅ Full | ✅ View Only | ❌ | ❌ | ❌ |
| **System Settings** | ✅ Full | ❌ | ❌ | ❌ | ❌ |

### Permission Matrix Detail

```csharp
public enum Permission
{
    // KPI
    KPI_VIEW_OWN,
    KPI_VIEW_TEAM,
    KPI_VIEW_ALL,
    KPI_CREATE_OWN,
    KPI_EDIT_OWN,
    KPI_DELETE_OWN,
    KPI_APPROVE,
    KPI_EXPORT,
    
    // Attendance
    ATTENDANCE_VIEW_OWN,
    ATTENDANCE_VIEW_TEAM,
    ATTENDANCE_VIEW_ALL,
    ATTENDANCE_CREATE,
    ATTENDANCE_EDIT_OWN,
    ATTENDANCE_DELETE_OWN,
    
    // Business Trip
    TRIP_SUBMIT,
    TRIP_VIEW_OWN,
    TRIP_VIEW_TEAM,
    TRIP_VIEW_ALL,
    TRIP_APPROVE,
    TRIP_REJECT,
    
    // Customer
    CUSTOMER_VIEW_OWN,
    CUSTOMER_VIEW_TEAM,
    CUSTOMER_VIEW_ALL,
    CUSTOMER_CREATE,
    CUSTOMER_EDIT_OWN,
    CUSTOMER_EDIT_ALL,
    CUSTOMER_DELETE,
    
    // Admin
    USER_MANAGE,
    ROLE_MANAGE,
    SYSTEM_SETTINGS
}
```

---

## ⚙️ Installation Guide

### Prerequisites

- **.NET SDK 8.0+** ([Download](https://dotnet.microsoft.com/download))
- **MySQL 8.0+** (via MAMP atau standalone)
- **Node.js** (untuk Tailwind CSS compilation)
- **Git**

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/enterprise-dashboard.git
cd enterprise-dashboard
```

### Step 2: Database Setup

1. **Start MySQL** (via MAMP atau service)

2. **Create Database:**
```sql
CREATE DATABASE enterprise_dashboard CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

3. **Update Connection String** di `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=enterprise_dashboard;User=root;Password=your_password;"
  }
}
```

### Step 3: Install Dependencies

```bash
# Restore NuGet packages
dotnet restore

# Install Node.js packages (untuk Tailwind)
npm install
```

### Step 4: Run Migrations

```bash
# Create initial migration
dotnet ef migrations add InitialCreate

# Update database
dotnet ef database update
```

### Step 5: Seed Initial Data

```bash
dotnet run --seed
```

**Default Admin Account:**
- Email: `admin@company.com`
- Password: `Admin@123`

### Step 6: Build Tailwind CSS

```bash
# Watch mode (development)
npm run tailwind:watch

# Build mode (production)
npm run tailwind:build
```

### Step 7: Run Application

```bash
# Development mode
dotnet run

# Or with watch (hot reload)
dotnet watch run
```

**Access:**
- Web: `https://localhost:5001`
- API: `https://localhost:5001/api`

---

## 📡 API Documentation

### Authentication

#### POST `/api/auth/login`
Login user dan dapatkan JWT token.

**Request:**
```json
{
  "email": "user@company.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "refresh_token_here",
    "user": {
      "userId": 1,
      "empId": "EMP001",
      "fullName": "John Doe",
      "email": "john.doe@company.com",
      "role": "Manager"
    }
  }
}
```

#### POST `/api/auth/refresh`
Refresh JWT token.

---

### KPI Endpoints

#### GET `/api/kpi/monthly`
Get KPI bulanan.

**Query Parameters:**
- `userId`: Filter by user ID
- `month`: Filter by month (1-12)
- `year`: Filter by year
- `page`: Page number (default: 1)
- `pageSize`: Page size (default: 10)

**Response:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "kpiMonthlyId": 1,
        "goalName": "Sales Target",
        "target": 100,
        "achievement": 120,
        "weight": 40,
        "resultKpi": 48.0,
        "status": "Baik",
        "month": 1,
        "year": 2025
      }
    ],
    "totalCount": 50,
    "page": 1,
    "pageSize": 10
  }
}
```

#### POST `/api/kpi/monthly`
Create KPI bulanan baru.

**Request:**
```json
{
  "kpiGoalId": 1,
  "month": 1,
  "year": 2025,
  "target": 100,
  "achievement": 95,
  "notes": "Good performance"
}
```

#### GET `/api/kpi/yearly/{userId}/{year}`
Get rekap KPI tahunan.

**Response:**
```json
{
  "success": true,
  "data": {
    "userId": 1,
    "empId": "EMP001",
    "fullName": "John Doe",
    "year": 2025,
    "monthlyKpis": {
      "january": 95.5,
      "february": 88.3,
      "march": 92.1,
      // ... other months
    },
    "averageKpi": 90.2
  }
}
```

---

### Live Attendance Endpoints

#### GET `/api/attendance/live`
Get jadwal live streaming.

**Query Parameters:**
- `userId`: Filter by user
- `date`: Filter by date (YYYY-MM-DD)
- `status`: Filter by status
- `platform`: Filter by platform

#### POST `/api/attendance/live`
Create jadwal live baru.

**Request:**
```json
{
  "userId": 5,
  "streamingDate": "2025-01-28",
  "scheduleStart": "2025-01-28T19:00:00",
  "scheduleEnd": "2025-01-28T21:00:00",
  "platform": "TikTok",
  "streamTitle": "Flash Sale Malam Ini"
}
```

#### PUT `/api/attendance/live/{id}/status`
Update status live (start/end).

**Request:**
```json
{
  "status": "Live",
  "actualStart": "2025-01-28T19:05:00"
}
```

---

### Business Trip Endpoints

#### GET `/api/travel/trips`
Get daftar perjalanan dinas.

**Query Parameters:**
- `userId`: Filter by user
- `status`: Filter by status
- `startDate`: Filter from date
- `endDate`: Filter to date

#### POST `/api/travel/trips`
Submit perjalanan dinas baru.

**Request:**
```json
{
  "userId": 5,
  "startDate": "2025-02-01",
  "endDate": "2025-02-03",
  "destination": "Jakarta",
  "purpose": "Client meeting",
  "dailyAllowance": 500000,
  "transportationType": "Pesawat",
  "accommodationType": "Hotel"
}
```

#### PUT `/api/travel/trips/{id}/approve`
Approve perjalanan dinas.

**Request:**
```json
{
  "approvedBy": 10,
  "notes": "Approved for client meeting"
}
```

#### PUT `/api/travel/trips/{id}/reject`
Reject perjalanan dinas.

**Request:**
```json
{
  "rejectedBy": 10,
  "rejectionReason": "Budget exceeded"
}
```

---

### Customer Account Endpoints

#### GET `/api/sales/customers`
Get daftar customer accounts.

**Query Parameters:**
- `accountOwner`: Filter by owner
- `status`: Filter by status
- `tier`: Filter by tier
- `search`: Search by name
- `page`: Page number
- `pageSize`: Page size

#### POST `/api/sales/customers`
Create customer account baru.

**Request:**
```json
{
  "accountOwner": 8,
  "accountName": "PT. Maju Jaya",
  "businessEntity": "PT",
  "customerCategory": "Tier 1",
  "customerType": "Dealer",
  "location": "Jakarta",
  "phoneNumber": "021-12345678",
  "industry": "Retail",
  "status": "Active",
  "billingAddress": "Jl. Sudirman No. 123",
  "officeAddress": "Jl. Sudirman No. 123",
  "shippingAddress": "Jl. Gatot Subroto No. 456"
}
```

#### GET `/api/sales/customers/{id}`
Get detail customer account.

---

### Export Endpoints

#### GET `/api/export/kpi/excel`
Export KPI report ke Excel.

**Query Parameters:**
- `userId`: User ID (optional)
- `year`: Year
- `month`: Month (optional)

**Response:** Excel file download

#### GET `/api/export/kpi/pdf`
Export KPI report ke PDF.

---

## 🗺 Roadmap Pengembangan

### Phase 1: MVP (Minimum Viable Product) ✅
**Timeline: Month 1-2**

- [x] Setup project structure
- [x] Database design & ERD
- [x] Authentication & Authorization
- [x] KPI Management (Basic CRUD)
- [x] Dashboard (Basic metrics)
- [x] User Management

### Phase 2: Core Features 🔄
**Timeline: Month 3-4**

- [ ] KPI Yearly Report with Charts
- [ ] Live Attendance Management
- [ ] Business Trip Module with Approval
- [ ] Customer Account Management (Basic CRM)
- [ ] Export to Excel/PDF

### Phase 3: Enhancement 📅
**Timeline: Month 5-6**

- [ ] Advanced KPI Analytics
- [ ] Customer Interaction Log
- [ ] Sales Opportunity Tracking
- [ ] Email Notifications
- [ ] Mobile Responsive Optimization
- [ ] Performance Optimization

### Phase 4: Advanced Features 🚀
**Timeline: Month 7+**

- [ ] Real-time Notifications (SignalR)
- [ ] Advanced Reports & BI
- [ ] Integration with External Systems (API)
- [ ] Mobile App (Flutter/React Native)
- [ ] AI-powered KPI Prediction
- [ ] Multi-language Support
- [ ] Dark Mode

---

## 🧪 Testing

### Run Unit Tests

```bash
dotnet test --filter Category=Unit
```

### Run Integration Tests

```bash
dotnet test --filter Category=Integration
```

### Code Coverage

```bash
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=opencover
```

---

## 🚀 Deployment

### Development Environment

```bash
dotnet run --environment Development
```

### Staging Environment

```bash
dotnet run --environment Staging
```

### Production Environment

1. **Build aplikasi:**
```bash
dotnet publish -c Release -o ./publish
```

2. **Setup web server** (IIS, Nginx, atau Apache)

3. **Configure environment variables:**
```bash
export ASPNETCORE_ENVIRONMENT=Production
export ConnectionStrings__DefaultConnection="your_production_connection_string"
```

4. **Run aplikasi:**
```bash
cd publish
dotnet EnterpriseDashboard.dll
```

### Docker Deployment (Optional)

**Dockerfile:**
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["EnterpriseDashboard.csproj", "./"]
RUN dotnet restore
COPY . .
RUN dotnet build -c Release -o /app/build

FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "EnterpriseDashboard.dll"]
```

**Build & Run:**
```bash
docker build -t enterprise-dashboard .
docker run -d -p 8080:80 --name dashboard enterprise-dashboard
```

---

## 📝 Best Practices

### Code Style
- Follow **C# Coding Conventions**
- Use **meaningful variable names**
- Add **XML documentation** untuk public methods
- Keep methods **small and focused**
- Use **async/await** untuk I/O operations

### Security
- **Never** commit credentials ke repository
- Use **environment variables** untuk sensitive data
- Implement **input validation** di semua forms
- Use **parameterized queries** untuk SQL
- Implement **HTTPS** di production
- Keep dependencies **up-to-date**

### Performance
- Use **caching** untuk frequently accessed data
- Implement **pagination** untuk large datasets
- Use **eager loading** vs **lazy loading** dengan bijak
- Optimize **database queries** (avoid N+1 problem)
- Use **CDN** untuk static assets

### Database
- Always use **migrations** untuk schema changes
- Add proper **indexes** untuk performance
- Use **transactions** untuk multiple related operations
- Implement **soft delete** untuk audit trail
- Regular **backup** database

---

## 🤝 Contributing

Kami menerima kontribusi dari siapa saja! Berikut cara berkontribusi:

### How to Contribute

1. **Fork repository** ini
2. **Create feature branch**: `git checkout -b feature/AmazingFeature`
3. **Commit changes**: `git commit -m 'Add some AmazingFeature'`
4. **Push to branch**: `git push origin feature/AmazingFeature`
5. **Open Pull Request**

### Contribution Guidelines

- Pastikan code **pass all tests**
- Follow **existing code style**
- Update **documentation** jika diperlukan
- Add **unit tests** untuk new features
- Write **clear commit messages**

### Code Review Process

1. Setiap PR akan di-review oleh maintainer
2. Address **review comments** jika ada
3. Setelah approved, PR akan di-merge

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Authors & Contributors

- **Your Name** - *Initial work* - [YourGitHub](https://github.com/yourusername)

See also the list of [contributors](https://github.com/yourusername/enterprise-dashboard/contributors) who participated in this project.

---

## 🙏 Acknowledgments

- Terima kasih kepada tim development yang telah berkontribusi
- Inspiration dari berbagai enterprise dashboard systems
- Open source libraries yang digunakan dalam project ini

---

## 📞 Support

Jika Anda memiliki pertanyaan atau menemukan bug, silakan:

- **Open an issue** di GitHub
- **Email**: support@yourcompany.com
- **Documentation**: [Wiki](https://github.com/yourusername/enterprise-dashboard/wiki)

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/yourusername/enterprise-dashboard)
![GitHub forks](https://img.shields.io/github/forks/yourusername/enterprise-dashboard)
![GitHub issues](https://img.shields.io/github/issues/yourusername/enterprise-dashboard)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/enterprise-dashboard)

---

## 🔮 Future Vision

Kami berkomitmen untuk terus mengembangkan sistem ini menjadi **enterprise-grade solution** yang:

- **Scalable**: Dapat handle ribuan users concurrent
- **Secure**: Memenuhi standar security modern
- **User-friendly**: Intuitive UI/UX
- **Customizable**: Dapat disesuaikan dengan kebutuhan bisnis
- **Integrable**: Mudah diintegrasikan dengan sistem lain

---

<div align="center">

**Made with ❤️ by Your Development Team**

[⬆ Back to Top](#enterprise-internal-dashboard--performance--operations-system)

</div>
