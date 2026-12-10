![Contactless ATM Simulator banner](assets/readme/banner.png)

# Contactless ATM Simulator

![Language: Java 21](https://img.shields.io/badge/Language-Java_21-5A3214?style=flat-square) ![Platform: Desktop](https://img.shields.io/badge/Platform-Desktop-5A3214?style=flat-square) ![Context: Group project](https://img.shields.io/badge/Context-Group_project-5A3214?style=flat-square) ![Status: Complete](https://img.shields.io/badge/Status-Complete-5A3214?style=flat-square)

A desktop cash machine that signs customers in when they tap an NFC card on an Android phone. It supports deposits, withdrawals, transfers, statements and four account types, with every balance held in a MySQL database.

[Companion Android app](https://github.com/Ibrahim-Amro/APK_NFC_Reader)

## Overview

The project simulates the full journey at a cash machine: identification, menu, transaction and receipt of the result. Its distinguishing feature is contactless sign-in. A phone acts as the card reader, sends the card's unique identifier (UID) to the desktop application, and the matching account opens without any typing.

The system has two parts. This repository contains the JavaFX desktop application. The [Android companion app](https://github.com/Ibrahim-Amro/APK_NFC_Reader) reads the card.

> [!IMPORTANT]
> This is an educational simulation. It is not suitable for real banking, payments or production authentication.

## Features

- **Two ways to sign in:** tap an NFC card, or enter an account number and PIN on the on-screen keypad.
- **Everyday transactions:** deposit, withdraw with quick amounts, transfer, check the balance and view the last five transactions.
- **Four account types,** each with its own rules:

| Account | Rule |
| --- | --- |
| Standard | Withdrawals cannot exceed the balance |
| Student | Withdrawals are capped at £500 |
| Prime | Overdraft of up to £500 |
| Saving | 3% interest added to every deposit |

- **Account safeguards:** three incorrect PIN attempts lock the account, PIN entry is masked, and a warning appears when the balance falls below £50.
- **Account creation:** a guided three-step form for the account number, PIN and account type.
- **Supporting tools:** generated sound effects with a mute button, an in-app FAQ, and a database inspector for development.

## Screenshots

| Welcome screen | Main menu after a card tap |
| --- | --- |
| ![Welcome screen inviting the customer to tap an NFC card](assets/readme/welcome.png) | ![Main menu with deposit, withdraw, balance, transfer, statement and change PIN](assets/readme/main-menu.png) |

| Quick withdrawal | Database inspector (development tool) |
| --- | --- |
| ![Withdrawal screen with preset amounts](assets/readme/quick-withdraw.png) | ![Database inspector showing sample accounts](assets/readme/database-inspector.png) |

*All accounts shown are sample data in a local database.*

## How it works

```mermaid
sequenceDiagram
    actor C as Customer
    participant P as Android phone
    participant N as NFCServer
    participant U as UIModel
    participant B as Bank
    participant D as MySQL
    C->>P: Taps card
    P->>N: POST /nfc with card UID
    N-->>P: 200 OK
    N->>U: processNFCLogin(uid)
    U->>B: loginByUID(uid)
    B->>D: Look up nfc_uid
    alt Card is registered
        D-->>B: Account record
        B-->>U: Signed in
        U-->>C: Greeting, then main menu
    else Card is unknown
        D-->>B: No match
        U-->>C: Card not recognised
    end
```

1. On launch, the application runs `adb reverse tcp:8080 tcp:8080`. This creates a tunnel over the USB cable, so the phone can reach the computer through its own `localhost` address.
2. A small server listens on port 8080 for card UIDs.
3. When a UID arrives, the application searches for the matching account and opens the main menu.
4. Each transaction reads the current balance, applies the rules of the account type, saves the new balance and records a transaction.

## Code walkthrough

The application follows the Model-View-Controller pattern. Each class has one responsibility, which keeps the interface, the rules and the database separate.

```mermaid
flowchart LR
    V[View<br/>screens and buttons] -->|button name| C[Controller]
    C -->|calls the matching action| U[UIModel<br/>current state]
    U -->|updates the screen| V
    U --> B[Bank<br/>transactions]
    N[NFCServer] -->|card UID| U
    B --> A[BankAccount and<br/>three subclasses]
    B --> DB[(MySQL)]
    T[TransactionLogger] --> DB
    B --> T
```

| File | Responsibility |
| --- | --- |
| `Main.java`, `Launcher.java` | Start the application, connect the components and open the NFC server |
| `View.java`, `atm.css` | Draw every screen, animation and button |
| `Controller.java` | Translate each button name into an action |
| `UIModel.java` | Track the current step, such as "waiting for PIN", and decide what Enter does |
| `Bank.java` | Sign-in, deposits, withdrawals, transfers and PIN changes |
| `BankAccount.java` and subclasses | Rules for each account type |
| `NFCServer.java` | Receive card UIDs from the phone |
| `DBConnection.java` | Open database connections and provide the inspector window |
| `TransactionLogger.java` | Save transactions and load the mini statement |
| `SoundPlayer.java` | Generate tones in code, without audio files |

**A state machine controls the keypad.** The same Enter key confirms an account number, a PIN or an amount. `UIModel` stores the current state and selects the correct action:

```java
switch (state) {
    case STATE_ACCOUNT_NO -> confirmLoginAccountNumber();
    case STATE_PASSWORD   -> confirmLoginPassword();
    case STATE_DEPOSIT_AMT -> confirmDeposit();
    // further states follow
}
```

**Inheritance expresses the account rules.** `Bank` calls `withdraw()` without knowing the account type. Each subclass supplies its own version. A Prime account, for example, permits a negative balance down to its overdraft limit:

```java
if (balance - amount < -OVERDRAFT_LIMIT) return false;
balance -= amount;
```

**Queries are parameterised.** Account operations use `PreparedStatement`, so typed input is treated as data and never as SQL.

## Getting started

### Requirements

- JDK 21 and an IDE with Maven support, such as IntelliJ IDEA
- A MySQL database
- For contactless sign-in: an Android phone with NFC, a USB cable, and [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) (`adb`) on the system path

### Set up the database

```sql
CREATE TABLE bank_accounts (
    acc_number   VARCHAR(20) PRIMARY KEY,
    acc_password VARCHAR(50) NOT NULL,
    balance      INT NOT NULL DEFAULT 0,
    account_type VARCHAR(20) DEFAULT 'standard',
    nfc_uid      VARCHAR(32) NOT NULL UNIQUE
);

CREATE TABLE transactions (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    acc_number    VARCHAR(50) NOT NULL,
    type          VARCHAR(20) NOT NULL,
    amount        INT NOT NULL,
    balance_after INT NOT NULL,
    created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Enter the address, user name and password of your own database in `DBConnection.java`. Do not commit real credentials.

### Run the application

1. Clone the repository and open `pom.xml` as a project in the IDE.
2. Allow Maven to download the dependencies.
3. Run the `Launcher` class.
4. Press <kbd>Esc</kbd> to leave or return to full screen.

### Register a card

Tap the card once. The console prints its UID, which can then be linked to an account:

```sql
UPDATE bank_accounts SET nfc_uid = 'A1B2C3D4' WHERE acc_number = '1001';
```

## Testing

The repository does not include automated tests. The sign-in path can be checked without a phone by sending the same request that the Android app sends:

```bash
curl -X POST -H "Content-Type: text/plain" -d "A1B2C3D4" http://localhost:8080/nfc
```

A registered UID opens the main menu. An unregistered UID shows "Card Not Recognised".

## Limitations

- **Card sign-in relies on the UID alone.** UIDs can be copied, and no PIN is requested after a tap.
- **PINs are stored as plain text,** and the server accepts requests without authentication. Use sample data on a trusted network only.
- **Lockouts and the student cap are held in memory.** A lockout clears when the application restarts, and the cap resets at each sign-in.
- **Refunds reuse the deposit rule.** When a transfer from a Saving account fails, the returned amount also earns 3% interest.
- **Command-line launch is not configured.** The Maven wrapper files are incomplete and the `javafx:run` goal refers to a class that does not exist, so the application should be started from an IDE.
- **The database inspector opens by default** and can run any SQL statement. Set `DB_INSPECTOR_ENABLED` to `false` for demonstrations.
- **There is no iPhone version** of the card reader.

## Credits and licence

Developed as a university group project. All contributors are listed in the [contribution history](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project/graphs/contributors). "Horizon Bank" is a fictional name. This repository does not currently include an open-source licence.

## More projects

| Project | Summary | Technology |
| --- | --- | --- |
| [ArduLab 3D](https://ia582.brighton.domains/ardulab/) (live site) | Virtual Arduino laboratory that runs in the browser | JavaScript, three.js |
| [Observatory](https://github.com/Ibrahim-Amro/Observatory-Browser-Privacy-Lab) | Interactive lesson on what websites can observe | JavaScript, PHP |
| [Pre-Shipment](https://github.com/Ibrahim-Amro/pre-shipment-prototype) | Workspace for user acceptance testing | JavaScript, Node.js |
| [Auto Reject Cookies](https://github.com/Ibrahim-Amro/Additional-Cookies-Auto-Reject) | Browser extension that declines optional cookies | JavaScript |
| [Contactless ATM Simulator](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project) | Desktop ATM with NFC card sign-in | Java, JavaFX, MySQL |
| [NFC Card Reader](https://github.com/Ibrahim-Amro/APK_NFC_Reader) | Android companion app for the ATM | Java, Android |
| [AI Gmail](https://github.com/Ibrahim-Amro/AI-Integrated-in-Gmail-Pfizer-Hackathon-2026) | Inbox triage and follow-up dashboard | Python, Streamlit |
| [Driving Test Slot Checker](https://github.com/Ibrahim-Amro/UK-Driving-Test-Finder) | Archived study in browser automation | JavaScript |
| [Employee Time Tracker](https://github.com/Ibrahim-Amro/Hours-counting-Sample) | Clock-in application with printed receipts | Python, Tkinter |
| [Store Inventory](https://github.com/Ibrahim-Amro/Store-Inventory) | Stock management application | Java, JavaFX, MySQL |

---

**Ibrahim Amro** · BSc (Hons) Computer Science with Artificial Intelligence, University of Brighton · [GitHub](https://github.com/Ibrahim-Amro) · [LinkedIn](https://www.linkedin.com/in/ibrahimamro/)
