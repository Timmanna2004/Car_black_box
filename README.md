# 🚗 Car Black Box System

## 📌 Project Description

The **Car Black Box System** is an embedded automotive monitoring and event logging project developed using the **PIC18F4580 microcontroller**.

The system monitors vehicle parameters such as speed and gear status, records important driving events along with real-time information, and stores the collected data in an external EEPROM.

It also provides password-protected access to event logs, allowing users to view, download, clear recorded events, and change the password.

## 🎯 Objectives

- Monitor vehicle speed and gear status.
- Record important vehicle events.
- Store event details with real-time clock information.
- Provide secure access to stored event logs.
- Retrieve and download recorded event information.
- Understand peripheral interfacing and embedded system development.

## ✨ Features

### 🖥️ 1. Vehicle Dashboard
- Displays real-time clock information.
- Displays vehicle gear status.
- Displays vehicle speed using ADC input.
- Shows the current vehicle event on the CLCD.

### ⚙️ 2. Vehicle Event Monitoring
- Monitors gear changes using a matrix keypad.
- Supports gear indications: Neutral, Gear 1 to Gear 5, Reverse, and Collision.
- Records vehicle events along with time and speed information.

### ⏰ 3. Real-Time Clock (RTC)
- Uses the DS1307 RTC module.
- Maintains real-time information.
- Records the time associated with each vehicle event.

### 💾 4. Event Data Storage
- Uses external EEPROM for storing vehicle event information.
- Stores time, event type, and vehicle speed.
- Supports storing up to 10 events.
- Overwrites older event records when the storage limit is reached.

### 🔐 5. Password Protection
- Provides password-protected access to event logs.
- Uses a 4-digit password stored in external EEPROM.
- Displays masked password characters.
- Allows three password attempts.
- Implements a 60-second waiting period after unsuccessful attempts.
- Supports changing the existing password.

### 📋 6. Event Log Management

Provides the following log menu options:

- **View Log:** Displays previously recorded vehicle events.
- **Download Log:** Transfers stored event information to a laptop through UART communication.
- **Clear Log:** Clears the event records.
- **Change Password:** Allows the user to update the access password.

### 📡 7. UART Communication
- Uses UART serial communication.
- Transfers stored event information to a laptop.
- Uses serial communication for downloading event logs.

### ⏱️ 8. Timer and Interrupt Handling
- Uses Timer2 for periodic timing operations.
- Implements interrupt-based timing.
- Supports blinking cursor functionality and password retry delay.

## 🔌 Hardware Components Used

- PIC18F4580 Microcontroller
- 16×2 Character LCD (CLCD)
- DS1307 Real-Time Clock (RTC)
- External EEPROM
- Matrix Keypad
- Potentiometer (ADC input)
- UART Serial Communication Interface

## 💻 Software and Technologies Used

- **Programming Language:** Embedded C
- **IDE:** MPLAB X IDE
- **Compiler:** MPLAB XC8
- **Microcontroller:** PIC18F4580
- **Communication Protocols:** I2C and UART
- **Peripherals:** ADC, Timer2, Interrupts, GPIO

## 📚 Concepts Implemented

- Embedded C Programming
- Microcontroller Interfacing
- Analog-to-Digital Conversion (ADC)
- I2C Communication
- UART Communication
- External EEPROM Read and Write Operations
- Real-Time Clock Interfacing
- Timer and Interrupt Handling
- Matrix Keypad Interfacing
- LCD Interfacing

## 🚀 Project Setup and Execution

**1️⃣ Clone the repository**
```bash
git clone <repository-url>
```

**2️⃣ Open the project**

Open `car_black_box.X` in MPLAB X IDE.

**3️⃣ Configure the project**

Select the PIC18F4580 microcontroller and configure the XC8 compiler.

**4️⃣ Build the project**

Click **Build Project** in MPLAB X IDE.

**5️⃣ Program the microcontroller**

Connect the PIC18F4580 development board and upload the generated HEX file using a compatible programmer.

## 🎓 Learning Outcomes

- Gained practical experience in embedded C programming.
- Understood interfacing of different microcontroller peripherals.
- Implemented I2C and UART communication protocols.
- Learned real-time event monitoring and data logging.
- Developed an understanding of EEPROM data storage and retrieval.
- Improved debugging and embedded system development skills.

## 👨‍💻 Author

**Timmanna Kulagod**

🎓 Graduate Trainee – Embedded Systems

🏢 Emertxe Information Technology, Bengaluru

---
