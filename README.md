# ATM Simulator with NFC Card Authentication

A Java-based ATM simulator that uses an Android phone as an NFC reader. When a card is tapped against the phone, the Android NFC listener reads the card's unique identifier (UID) and sends it to the ATM application for identification.

## Screenshots

### ATM application

![ATM simulator interface](screenshots/atm-simulator.png)

### NFC card authentication

![NFC card authentication](screenshots/nfc-authentication.png)

> Add your two images to a `screenshots` folder in this repository using the filenames shown above, or replace these paths with your actual screenshot filenames.

## How it works

1. Run the ATM simulator on your computer.
2. Install and open the NFC listener on an NFC-enabled Android phone.
3. Configure the listener to connect to your computer's IP address on port **`YOUR_NFC_LISTENER_PORT`**.
4. Tap an NFC card against the phone.
5. The phone reads the card's UID and sends it to the ATM simulator.
6. The ATM application uses the UID to identify the card.

## Android NFC listener

The companion Android application is required to read NFC cards and send their UIDs to the ATM simulator:

**[Open the Android NFC Reader repository](https://github.com/Ibrahim-Amro/APK_NFC_Reader/tree/main)**

Clone it with:

```bash
git clone https://github.com/Ibrahim-Amro/APK_NFC_Reader.git
```

Open the Android project in Android Studio, build it, and install it on a phone with NFC enabled.

### NFC listener port

The Android listener and the ATM simulator must use the same port:

```text
Computer IP address: YOUR_COMPUTER_IP
NFC listener port:   YOUR_NFC_LISTENER_PORT
```

Replace `YOUR_NFC_LISTENER_PORT` with the port configured in the ATM application and the Android NFC listener. If the devices connect over your local network, make sure they are on the same network and that your firewall allows connections to that port.

## iPhone support

iPhones have NFC hardware, so reading NFC cards may be possible at the hardware level. However, this project currently has no iOS implementation, and the software needed to read the UID and forward it to the ATM simulator has not been developed or verified. An NFC-enabled Android phone is therefore required for the current setup.

## Database credentials

The database credentials are intentionally hardcoded in the project. We are aware that hardcoding credentials is not appropriate for a production application, but this is a small demonstration project using a database with very limited storage, so keeping the setup simple was a deliberate trade-off.

Do not reuse these credentials elsewhere or store real banking details, sensitive personal information, or production data in the database.

## Requirements

- A computer capable of running the Java ATM application.
- An Android phone with NFC support enabled.
- The companion [Android NFC Reader](https://github.com/Ibrahim-Amro/APK_NFC_Reader/tree/main) application.
- An NFC card or tag.
- A network connection between the phone and the computer, where required by the listener configuration.

## Disclaimer

This project is an educational ATM simulation. It is not intended for real banking, payment processing, or production authentication.
