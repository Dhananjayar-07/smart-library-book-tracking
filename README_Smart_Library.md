# IoT Smart Library Book Tracking System

An IoT-based library book tracking prototype using an ESP8266 NodeMCU, RFID reader, LCD display, and Firebase Realtime Database.

## Project overview

The system is designed to identify RFID-tagged library books and record scan activity in Firebase. A web dashboard can use the same Firebase database to manage book records and display scan results.

## Hardware

- NodeMCU ESP8266 (ESP-12E)
- MFRC522 RFID reader
- I2C 16x2 LCD
- RFID cards/tags
- Breadboard and jumper wires

## Software and services

- Arduino IDE
- ESP8266 Arduino core
- Firebase Realtime Database
- HTML, CSS, and JavaScript for the web dashboard

## Firebase data structure observed in this project

The existing Realtime Database contains these top-level nodes:

- `books` — registered book records
- `deviceStatus` — ESP8266 connection and device information
- `rfidResponses` — latest response shown to the hardware/dashboard
- `rfidScanEvents` — RFID scan event history

The device identifier observed in the database is `esp8266_desk_01`.

Example book fields observed:
- `author`
- `bookId`
- `issueDate`
- `rfidUid`
- `status`
- `title`
- `updatedAt`

Example device-status fields observed:
- `deviceId`
- `firmwareVersion`
- `ipAddress`
- `lastSeen`
- `online`
- `wifiRssi`

Example scan-event fields observed:
- `bookId`
- `bookTitle`
- `deviceId`
- `message`
- `processed`
- `result`
- `rfidUid`
- `source`
- `timestamp`

## System workflow

1. The RFID reader scans a book tag.
2. The ESP8266 reads the tag UID.
3. The system checks the UID against registered book records in Firebase.
4. The scan result is recorded in `rfidScanEvents`.
5. The latest hardware response is made available through `rfidResponses`.
6. Device connectivity information is maintained in `deviceStatus`.
7. The web dashboard can display book information and scan activity.

## Important source-code note

The original Arduino sketch and original website source files were not saved. This repository README documents the project and the Firebase structure that was inspected in the existing project. It does not claim to contain the exact previously uploaded firmware or dashboard source code.

Before publishing source code, add the recreated and tested files:
- `ESP8266_Code.ino`
- `index.html`
- `style.css`
- `script.js`

Do not commit Wi-Fi passwords, Firebase authentication passwords, private keys, or other secrets. Use placeholders or a separate local configuration file excluded from Git.

## Project status

Project documentation and existing Firebase database structure have been recorded. Firmware and dashboard source files must be added after they are recreated and tested.
