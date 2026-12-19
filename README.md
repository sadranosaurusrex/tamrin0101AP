# tamrin0101AP

A Java MVC console application for user registration, login, and group expense management (Advanced Programming coursework).

یک برنامه کنسولی جاوا با معماری MVC برای ثبت‌نام، ورود و مدیریت گروه‌ها و هزینه‌ها (تمرین درس برنامه‌سازی پیشرفته).

![Java 21+](https://img.shields.io/badge/Java-21+-ED8B00?logo=openjdk&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVC-4A90E2)
![Interface](https://img.shields.io/badge/Interface-CLI-555555)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

## English

### Overview

`tamrin0101AP` is a plain Java console application organized around the **Model–View–Controller (MVC)** pattern. It models a multi-menu CLI workflow for signing up, logging in, managing groups, and tracking expenses with regex-based command and input validation.

### Features & Highlights

- **Menu-Driven CLI Loop** — Entry point `Main.java` invokes `new AppView().run()`, navigating between `SignupMenu`, `LoginMenu`, `Dashboard`, `ProfileMenu`, and `ExitMenu` via the `Menu` enum.
- **Sign-Up Validation (`SignUpMenuController`)** — Regex validation for usernames (`4–10` chars), passwords (`6–12` chars with upper/lower/digit/symbol), emails (`.com`/`.org`/`.net`/`.edu`), and hyphenated names, plus uniqueness checks against `App.users`.
- **Authentication (`LoginMenuController`)** — User login, transition to signup menu, and a password-recovery handler stub.
- **Groups & Expenses (`DashboardController`, `models/`)** — In-memory storage in `App` (`users`, `groups`, `expenses`), group creation with name/type checks (`Home`, `Trip`, `Zan-o-Bache`, `Other `), listing user groups, and `Expense` / `Currency` / `GroupType` models.
- **Structured Responses** — Controllers return `models.Result(boolean, String)` objects rather than performing console I/O directly.

> **Known Limitations in Current Code**:
> - `ProfileMenuController` is currently an empty class stub.
> - `LoginMenuController.ForgetPassword` compares `user.getPassword().equals(email)` instead of checking the user's email address.
> - `DashboardController.validGroupType` checks `"Other "` (with a trailing space), and `DashboardController.addUser` validates user/group presence without actually appending the user to the group.

### Project Structure

```text
tamrin0101AP/
├── Main.java
├── AP.iml
├── controllers/
│   ├── DashboardController.java
│   ├── LoginMenuController.java
│   ├── ProfileMenuController.java    # Currently empty stub
│   └── SignUpMenuController.java
├── models/
│   ├── App.java
│   ├── Expense.java
│   ├── Group.java
│   ├── Result.java
│   ├── User.java
│   └── enums/
│       ├── Command.java
│       ├── Currency.java
│       ├── DashboardCommands.java
│       ├── GroupType.java
│       ├── LoginMenuCommands.java
│       ├── Menu.java
│       ├── ProfileMenuCommands.java
│       └── SignUpMenuCommands.java
└── views/
    ├── AppMenu.java
    ├── AppView.java
    ├── Dashboard.java
    ├── ExitMenu.java
    ├── LoginMenu.java
    ├── ProfileMenu.java
    └── SignUpMenu.java
```

### Prerequisites & Build / Run

- **JDK 21+** (`DashboardController.addUser` uses `List.getLast()` from Java 21's `SequencedCollection` API)
- No Gradle or Maven build file; configured as an IntelliJ IDEA module (`AP.iml`).

```bash
# Compile all sources into out/
javac -d out Main.java controllers/*.java models/*.java models/enums/*.java views/*.java

# Run the console app
java -cp out Main
```

### Credits

- Created by [@sadranosaurusrex](https://github.com/sadranosaurusrex) as an Advanced Programming assignment.

---

<a id="persian"></a>
<div dir="rtl">

## فارسی

### معرفی

`tamrin0101AP` یک برنامه کنسولی جاوا بر پایه الگوی **Model–View–Controller (MVC)** است که گردش‌کار چندمنویی برای ثبت‌نام، ورود، مدیریت گروه‌ها و ثبت هزینه‌ها را با اعتبارسنجی دستورات و ورودی‌ها از طریق Regex پیاده‌سازی می‌کند.

### ویژگی‌ها و قابلیت‌ها

- **چرخه منوهای خط فرمان** — نقطه ورود `Main.java` با فراخوانی `new AppView().run()` جابه‌جایی بین `SignupMenu`، `LoginMenu`، `Dashboard`، `ProfileMenu` و `ExitMenu` را بر اساس Enum `Menu` مدیریت می‌کند.
- **اعتبارسنجی ثبت‌نام (`SignUpMenuController`)** — بررسی Regex برای نام کاربری (۴ تا ۱۰ کاراکتر)، رمز عبور (۶ تا ۱۲ کاراکتر شامل حرف کوچک، بزرگ، عدد و کاراکتر ویژه)، ایمیل (`.com`/`.org`/`.net`/`.edu`)، نام و یکتا بودن نام کاربری در `App.users`.
- **احراز هویت (`LoginMenuController`)** — ورود کاربر، انتقال به منوی ثبت‌نام و متد بازیابی رمز عبور.
- **گروه‌ها و هزینه‌ها (`DashboardController` و `models/`)** — نگهداری داده‌ها در حافظه داخل `App` (`users`، `groups`، `expenses`)، ساخت گروه با نوع‌های `Home`، `Trip`، `Zan-o-Bache` و `Other `، نمایش گروه‌های کاربر و مدل‌های `Expense`، `Currency` و `GroupType`.
- **خروجی ساختاریافته کنترلرها** — کنترلرها به‌جای ورودی/خروجی مستقیم در کنسول، شیء `models.Result(boolean, String)` برمی‌گردانند.

> **محدودیت‌های شناخته‌شده در کد فعلی**:
> - کلاس `ProfileMenuController` در حال حاضر یک اسکلت خالی است.
> - در متد `LoginMenuController.ForgetPassword` به‌اشتباه `user.getPassword().equals(email)` به‌جای مقایسه ایمیل بررسی می‌شود.
> - در `DashboardController.validGroupType` رشته `"Other "` با فاصله انتهایی چک می‌شود و متد `addUser` پس از بررسی، کاربر را واقعاً به لیست گروه اضافه نمی‌کند.

### ساختار پروژه

<div dir="ltr">

```text
tamrin0101AP/
├── Main.java
├── AP.iml
├── controllers/
│   ├── DashboardController.java
│   ├── LoginMenuController.java
│   ├── ProfileMenuController.java    # اسکلت خالی
│   └── SignUpMenuController.java
├── models/
│   ├── App.java
│   ├── Expense.java
│   ├── Group.java
│   ├── Result.java
│   ├── User.java
│   └── enums/
│       ├── Command.java
│       ├── Currency.java
│       ├── DashboardCommands.java
│       ├── GroupType.java
│       ├── LoginMenuCommands.java
│       ├── Menu.java
│       ├── ProfileMenuCommands.java
│       └── SignUpMenuCommands.java
└── views/
    ├── AppMenu.java
    ├── AppView.java
    ├── Dashboard.java
    ├── ExitMenu.java
    ├── LoginMenu.java
    ├── ProfileMenu.java
    └── SignUpMenu.java
```

</div>

### پیش‌نیازها و اجرا

- **JDK 21+** (متد `DashboardController.addUser` از `List.getLast()` در جاوا ۲۱ استفاده می‌کند)
- بدون Gradle یا Maven؛ پیکربندی‌شده به‌عنوان ماژول IntelliJ IDEA (`AP.iml`).

<div dir="ltr">

```bash
# کامپایل همه فایل‌های جاوا در پوشه out/
javac -d out Main.java controllers/*.java models/*.java models/enums/*.java views/*.java

# اجرای برنامه کنسولی
java -cp out Main
```

</div>

### سازندگان

- ساخته‌شده توسط [@sadranosaurusrex](https://github.com/sadranosaurusrex) به‌عنوان تمرین درس برنامه‌سازی پیشرفته.

</div>

---

Maintained by [@sadranosaurusrex](https://github.com/sadranosaurusrex)
