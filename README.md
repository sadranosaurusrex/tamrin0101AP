# tamrin0101AP

A Java MVC console application for user registration, login, and group expense management (Advanced Programming coursework).

![Java 21+](https://img.shields.io/badge/Java-21+-ED8B00?logo=openjdk&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVC-4A90E2)
![Interface](https://img.shields.io/badge/Interface-CLI-555555)

---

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

Maintained by [@sadranosaurusrex](https://github.com/sadranosaurusrex)
