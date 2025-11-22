<center>

# **SMART HELMET PROTOTYPE**

</center>

**Project Title:** Smart Helmet using Arduino  
**Student Name/Roll:** Divyanshu V (UI22EC23), Aman Kumar(UI22EC06), Harsh Kumar (UI22EC26)
**Subject:** IoT
**Instructor:** Dr. Kaustubh Dhondge, Ms. Sejal Rathod  
**Submission Date:** 26 November 2025

# **Table of Contents**

- [**SMART HELMET PROTOTYPE**](#smart-helmet-prototype)
- [**Table of Contents**](#table-of-contents)
- [**Introduction**](#introduction)
- [**Objectives**](#objectives)
- [**Components Used**](#components-used)
- [**Circuit Diagram / Explanation**](#circuit-diagram--explanation)
- [**Transmitter (Helmet Module)**](#transmitter-helmet-module)
    - [**1. MQ-3 Alcohol Sensor → A0 (Analog Input)**](#1-mq-3-alcohol-sensor--a0-analog-input)
    - [**2. Wear Sensor → A1 (Digital / Analog Input)**](#2-wear-sensor--a1-digital--analog-input)
    - [**3. Sleep/Drowsiness Sensor → A2**](#3-sleepdrowsiness-sensor--a2)
    - [**4. RF Transmitter Module → D12 (Data Pin)**](#4-rf-transmitter-module--d12-data-pin)
    - [**5. Buzzer → D7 (Output)**](#5-buzzer--d7-output)
    - [**6. Power Supply**](#6-power-supply)
- [**Receiver (Vehicle Module)**](#receiver-vehicle-module)
    - [**1. RF Receiver → D11 (Data Output Pin)**](#1-rf-receiver--d11-data-output-pin)
    - [**2. LCD Display (16×2) Connections**](#2-lcd-display-162-connections)
    - [**3. Ignition Relay → D4 (Output)**](#3-ignition-relay--d4-output)
    - [**4. Vehicle Buzzer → D5 (Output)**](#4-vehicle-buzzer--d5-output)
    - [**5. LED Indicator → D12 (Output)**](#5-led-indicator--d12-output)
- [**Software \& Code Overview**](#software--code-overview)
    - [**How Data is Sent**](#how-data-is-sent)
    - [**Receiver Functions**](#receiver-functions)
    - [**Relay Activation Formula**](#relay-activation-formula)
- [**Screenshots / Hardware Photos**](#screenshots--hardware-photos)
  - [**1. Transmitter (Helmet Unit) – Hardware Setup**](#1-transmitter-helmet-unit--hardware-setup)
  - [**2. Receiver (Vehicle Unit) – Hardware Setup**](#2-receiver-vehicle-unit--hardware-setup)
  - [**3. LCD Output – Page 1 (Helmet \& Alcohol Status)**](#3-lcd-output--page-1-helmet--alcohol-status)
  - [**4. LCD Output – Page 2 (Sleep \& Engine Status)**](#4-lcd-output--page-2-sleep--engine-status)
- [**Demo Video**](#demo-video)
- [**Testing \& Results**](#testing--results)
    - [**Sensor Observations**](#sensor-observations)
    - [**RF Range Tests**](#rf-range-tests)
    - [**System Behavior**](#system-behavior)
- [**Calibration, Safety \& Best Practices**](#calibration-safety--best-practices)
- [**Troubleshooting \& Common Issues**](#troubleshooting--common-issues)
- [**Conclusion \& Future Work**](#conclusion--future-work)
    - [**Future scope**](#future-scope)
- [**References \& Acknowledgements**](#references--acknowledgements)
- [**Appendix A — Receiver Wiring Table**](#appendix-a--receiver-wiring-table)
- [**Appendix B — Transmitter Wiring Table**](#appendix-b--transmitter-wiring-table)
- [**Appendix C — RF Module Connections**](#appendix-c--rf-module-connections)
- [**Appendix D — Media Insert Template**](#appendix-d--media-insert-template)
- [**Appendix E — Full Code (Transmitter + Receiver)**](#appendix-e--full-code-transmitter--receiver)
  - [**Transmitter Code (Helmet Unit)**](#transmitter-code-helmet-unit)
  - [**Receiver Code (Vehicle Unit)**](#receiver-code-vehicle-unit)

# **Introduction**

The Smart Helmet system is an IoT-based safety solution designed to reduce road accidents caused by drunk driving, not wearing helmets, and drowsiness. Sensors embedded inside the helmet continuously monitor helmet usage, alcohol levels, and eye-blink activity. This data is transmitted wirelessly to the vehicle’s receiver unit, which controls the ignition relay and displays real-time information on a 16×2 LCD.

This project strengthens road safety by ensuring a rider cannot start the vehicle unless the helmet is worn and no alcohol is detected. It also warns the rider if signs of drowsiness appear.

# **Objectives**

- Detect whether the rider is wearing the helmet.
- Detect alcohol levels using MQ-3 gas sensor.
- Detect drowsiness using an IR-based eye blink sensor.
- Transmit sensor data wirelessly via 433 MHz ASK RF modules.
- Display the rider's safety status on a 16×2 LCD.
- Disable vehicle ignition in unsafe conditions.
- Provide alerting mechanisms using buzzer & LCD.

# **Components Used**

| **Component**             | **Quantity** | **Notes**                        |
| ------------------------- | ------------ | -------------------------------- |
| Arduino Uno (Transmitter) | 1            | Helmet module                    |
| Arduino Uno (Receiver)    | 1            | Vehicle module                   |
| MQ-3 Alcohol Sensor       | 1            | A0 analog read                   |
| IR/Sleep Sensor           | 1            | Drowsiness detection             |
| Wear/IR Sensor            | 1            | Helmet detection                 |
| RF 433 MHz Transmitter    | 1            | Helmet side                      |
| RF 433 MHz Receiver       | 1            | Vehicle side                     |
| 16×2 LCD (parallel mode)  | 1            | Operated in 4-bit mode           |
| Potentiometer (10k)       | 1            | LCD contrast adjustment          |
| Buzzer + LED (Tx/Rx)      | 2            | Alerts & indicators              |
| Relay Module              | 1            | Vehicle ignition control         |
| LED Indicator             | 1            | Shows RF data reception activity |
| Breadboard, Wires         | —            | Electrical connections           |

# **Circuit Diagram / Explanation**

This system consists of **two main hardware modules**:

1. **Transmitter Unit (Helmet)** – reads the rider’s safety conditions and sends data wirelessly.
2. **Receiver Unit (Vehicle)** – receives the data, displays status, and controls the ignition & alerts.

# **Transmitter (Helmet Module)**

The transmitter reads three safety sensors and sends data over RF to the vehicle.  
Below is the pin-wise explanation:

### **1. MQ-3 Alcohol Sensor → A0 (Analog Input)**

- MQ-3 produces an **analog voltage** proportional to alcohol vapors.
- A0 reads this value (0–1023).
- Threshold is applied in code to determine alcohol presence.

### **2. Wear Sensor → A1 (Digital / Analog Input)**

- This sensor detects if the helmet is worn.
- Typically implemented using:
  - IR pair
  - Magnetic reed switch
  - Push switch
- A1 reads:
  - **LOW** when helmet is worn
  - **HIGH** when not worn  
    (inversion applied in code using `!digitalRead()`)

### **3. Sleep/Drowsiness Sensor → A2**

- IR blink / eye-closure detection sensor.
- Outputs:
  - **Pulse LOW** when eye is closed → indicates drowsiness event.
- A2 is read as digital in code (`!digitalRead()`).

### **4. RF Transmitter Module → D12 (Data Pin)**

- Sends ASK-modulated data at 433 MHz.
- DATA pin connects to Arduino **Digital Pin 12**.
- VCC → 5V
- GND → GND
- Requires **17 cm antenna wire** for proper range.

### **5. Buzzer → D7 (Output)**

- Helmet buzzer alerts rider on drowsiness detection.
- D7 is set **HIGH** → buzzer ON
- D7 is set **LOW** → buzzer OFF

### **6. Power Supply**

- Helmet module can be powered using:
  - Power bank
  - 5V battery pack
- All grounds must be connected properly for stable RF performance.

# **Receiver (Vehicle Module)**

The receiver displays data on LCD, controls ignition relay, and alerts with a buzzer.

### **1. RF Receiver → D11 (Data Output Pin)**

- Receives ASK RF data from transmitter.
- DATA pin → **Digital Pin 11** (as required by RadioHead ASK library)
- VCC → 5V
- GND → GND
- Add a **17 cm antenna** to increase range.

### **2. LCD Display (16×2) Connections**

The LCD is operated in **4-bit mode**, saving pins while retaining full functionality.

| **LCD Pin** | **Function**    | **Arduino Pin** | **Purpose**               |
| ----------- | --------------- | --------------- | ------------------------- |
| 1 (VSS)     | GND             | GND             | Ground reference          |
| 2 (VDD)     | +5V             | +5V             | Power supply              |
| 3 (VO)      | Contrast        | 10k pot → GND   | Adjust LCD contrast       |
| 4 (RS)      | Register Select | D8              | Selects Data/Command mode |
| 5 (RW)      | Read/Write      | GND             | Always kept in write mode |
| 6 (EN)      | Enable          | D9              | LCD enable pulse          |
| 11 (D4)     | Data            | D10             | Upper 4 data bits (bit 4) |
| 12 (D5)     | Data            | D6              | Upper 4 data bits (bit 5) |
| 13 (D6)     | Data            | D7              | Upper 4 data bits (bit 6) |
| 14 (D7)     | Data            | D2              | Upper 4 data bits (bit 7) |
| 15 (LED+)   | Backlight +     | +5V             | LCD backlight power       |
| 16 (LED–)   | Backlight –     | GND             | LCD backlight ground      |

### **3. Ignition Relay → D4 (Output)**

- Controls vehicle ignition cutoff.
- D4 HIGH → Relay ON → Engine allowed
- D4 LOW → Relay OFF → Engine blocked

Conditions for engine ON:

```
helmetStatus == 1 AND alcoholLevel == 0
```

### **4. Vehicle Buzzer → D5 (Output)**

- Alerts if:
  - Alcohol detected
  - Drowsiness detected

D5 HIGH → buzzer ON

### **5. LED Indicator → D12 (Output)**

- Blinks whenever a **valid RF packet** is received.
- Helps visualize communication quality.

# **Software & Code Overview**

### **How Data is Sent**

The transmitter sends a simple CSV-formatted string like:

```
"helmet,alcohol,drowsy"
```

Example:

```
1,0,1
```

Meaning:

- Helmet worn = YES
- Alcohol detected = NO
- Drowsy = YES

### **Receiver Functions**

1. Receives packet via RF.
2. Cleans data (invalid bytes removed).
3. Validates packet must contain **two commas**.
4. Splits string into:
   - `helmetStatus`
   - `alcoholLevel`
   - `sleepStatus`
5. Updates LCD.
6. Updates ignition relay.
7. Activates buzzer if required.
8. Blinks LED as packet indicator.

### **Relay Activation Formula**

```cpp
engineState = (helmetStatus == 1 && alcoholLevel == 0);
```

LCD Page Switching:

- Page 1 → Helmet & Alcohol
- Page 2 → Sleep & Engine Status

Page switches every 3 seconds.

# **Screenshots / Hardware Photos**

All images are centered for clean presentation in the final PDF.

## <p align="center">**1. Transmitter (Helmet Unit) – Hardware Setup**</p>

<p align="center">
  <img src="transmitter_image.png" width="70%">
</p>

<p align="center"><b>Figure 1:</b> Helmet-side transmitter module including MQ-3 alcohol sensor, wear sensor, sleep sensor, RF transmitter, and buzzer.</p>

## <p align="center">**2. Receiver (Vehicle Unit) – Hardware Setup**</p>

<p align="center">
  <img src="receiver_image.png" width="70%">
</p>

<p align="center"><b>Figure 2:</b> Vehicle-side receiver module with 433 MHz RF unit, LCD, relay module, buzzer, and data indicator LED.</p>

## <p align="center">**3. LCD Output – Page 1 (Helmet & Alcohol Status)**</p>

<p align="center">
  <img src="lcd_output1.png" width="60%">
</p>

<p align="center"><b>Figure 3:</b> LCD displaying helmet wearing status and alcohol detection state.</p>

## <p align="center">**4. LCD Output – Page 2 (Sleep & Engine Status)**</p>

<p align="center">
  <img src="lcd_output2.png" width="60%">
</p>

<p align="center"><b>Figure 4:</b> LCD showing drowsiness detection and engine ON/OFF condition.</p>

# **Demo Video**

👉 **Demo Video:** [Click here to watch](https://drive.google.com/file/d/1_vZjs1wsp1HFw_URuOTKDHLsPSENgHQw/view?usp=sharing)

# **Testing & Results**

### **Sensor Observations**

- MQ-3 Baseline (No alcohol): ~147
- MQ-3 Trigger Level: > 350
- Eye Blink Sensor: Detects 5 blinks in 10 seconds (drowsy trigger)

### **RF Range Tests**

- Indoor: 5–10 meters
- Outdoor: 20+ meters with antenna attached

### **System Behavior**

| Test                | Result                    |
| ------------------- | ------------------------- |
| Helmet ON           | Engine allowed            |
| Alcohol Detected    | Engine locked + buzzer ON |
| Drowsiness Detected | Buzzer ON                 |
| Helmet OFF          | Engine disabled           |

# **Calibration, Safety & Best Practices**

- MQ-3 requires 10–20 min warm-up for stable readings.
- Always use a **potentiometer** for LCD contrast.
- Do not supply >5V to sensors.
- Use proper insulation inside the helmet for sensor mounting.
- Avoid testing MQ-3 with open flame / high alcohol exposure.

# **Troubleshooting & Common Issues**

| **Issue**                   | **Cause**             | **Fix**                                   |
| --------------------------- | --------------------- | ----------------------------------------- |
| LCD shows blocks            | Contrast/Wiring issue | Adjust VO pin & check RS/EN/D4–D7 wiring  |
| LCD shows random characters | Corrupted RF packets  | Sanitize packets + validate commas        |
| MQ-3 always HIGH            | Using `digitalRead()` | Switch to **analogRead**                  |
| No RF communication         | No antenna            | Add 17 cm wire                            |
| Relay not working           | Output not HIGH       | Check driver pin, relay wiring, and power |

# **Conclusion & Future Work**

The Smart Helmet system successfully ensures essential safety checks before riding a motorcycle. Through alcohol, helmet, and drowsiness detection combined with wireless communication, the system offers real-time monitoring and alerting.

### **Future scope**

- Add Bluetooth for mobile app notifications.
- Integrate GPS + accelerometer for crash detection.
- Add cloud logging for fleet management.

# **References & Acknowledgements**

- RadioHead RH_ASK Documentation
- Arduino Official Documentation
- HD44780 LCD Controller Datasheet

# **Appendix A — Receiver Wiring Table**

| **LCD Pin** | **Function**       | **Arduino Pin** |
| ----------- | ------------------ | --------------- |
| RS          | Register Select    | 8               |
| EN          | Enable             | 9               |
| D4          | LCD Data (Bit 4)   | 10              |
| D5          | LCD Data (Bit 5)   | 6               |
| D6          | LCD Data (Bit 6)   | 7               |
| D7          | LCD Data (Bit 7)   | 2               |
| VO          | Contrast (via pot) | 10k pot         |
| VSS         | Ground             | GND             |
| VDD         | Power +5V          | +5V             |

# **Appendix B — Transmitter Wiring Table**

| Sensor        | Arduino Pin |
| ------------- | ----------- |
| MQ-3 A0       | A0          |
| Wear Sensor   | A1          |
| Sleep Sensor  | A2          |
| RF TX Data    | D12         |
| Helmet Buzzer | D7          |

# **Appendix C — RF Module Connections**

| **Module**  | **VCC** | **GND** | **DATA Pin** |
| ----------- | ------- | ------- | ------------ |
| Transmitter | 5V      | GND     | D12          |
| Receiver    | 5V      | GND     | D11          |

# **Appendix D — Media Insert Template**

<center>

![Final Prototype](final_image.png)

<center>

# **Appendix E — Full Code (Transmitter + Receiver)**

## **Transmitter Code (Helmet Unit)**

```cpp
#define DEBUG_MODE 1

#include <RH_ASK.h>
#include <SPI.h>

const int alcoholSensorPin = A0;
const int wearSensorPin    = A1;
const int sleepSensorPin   = A2;
const int buzzerPin        = 7;

const int drowsinessThreshold     = 5;
const unsigned long drowsinessTimeWindow = 10000UL;
const unsigned long resetTime           = 5000UL;
const unsigned long sendInterval        = 50UL;

RH_ASK rf_driver(2000, 11, 12, 0);

unsigned long sleepTimestamps[drowsinessThreshold];
int sleepIndex = 0;
bool isDrowsy = false;
unsigned long lastSleepDetectionTime = 0;
unsigned long lastSendTime = 0;

void setup() {
#if DEBUG_MODE
  Serial.begin(9600);
  Serial.println("Smart Helmet Transmitter Starting...");
#endif

  rf_driver.init();

  pinMode(wearSensorPin, INPUT);
  pinMode(alcoholSensorPin, INPUT);
  pinMode(sleepSensorPin, INPUT);
  pinMode(buzzerPin, OUTPUT);

  for (int i = 0; i < drowsinessThreshold; i++)
    sleepTimestamps[i] = 0;
}

void loop() {
  unsigned long now = millis();

  int alcoholLevel = analogRead(alcoholSensorPin) > 350 ? 1 : 0;
  int sleepSignal  = !digitalRead(sleepSensorPin);
  int helmetStatus = !digitalRead(wearSensorPin);

  if (sleepSignal) {
    lastSleepDetectionTime = now;
    sleepTimestamps[sleepIndex] = now;
    sleepIndex = (sleepIndex + 1) % drowsinessThreshold;

    int count = 0;
    for (int i = 0; i < drowsinessThreshold; i++)
      if (now - sleepTimestamps[i] <= drowsinessTimeWindow)
        count++;

    isDrowsy = (count >= drowsinessThreshold);
  }

  if (now - lastSleepDetectionTime > resetTime)
    isDrowsy = false;

  digitalWrite(buzzerPin, isDrowsy ? HIGH : LOW);

  if (now - lastSendTime >= sendInterval) {
    lastSendTime = now;

    String data = String(helmetStatus) + "," + String(alcoholLevel) + "," + String(isDrowsy ? 1 : 0);
    char msg[data.length() + 1];
    data.toCharArray(msg, data.length() + 1);

    rf_driver.send((uint8_t *)msg, strlen(msg));
    rf_driver.waitPacketSent();
  }
}
```

## **Receiver Code (Vehicle Unit)**

```cpp
#include <RH_ASK.h>
#include <SPI.h>
#include <LiquidCrystal.h>

const int ignitionRelay = 4;
const int buzzerPin = 5;
const int rfRxPin = 11;
const int ledPin = 12;

LiquidCrystal lcd(8, 9, 10, 6, 7, 2);
RH_ASK rf_driver(2000, rfRxPin, 12, 0);

unsigned long lastReceivedTime = 0;
const unsigned long timeout = 5000;
int page = 0;
unsigned long lastPageSwitch = 0;
const unsigned long pageInterval = 3000;

int helmetStatus = 0;
int alcoholLevel = 0;
int sleepStatus = 0;
bool engineState = false;

void setup() {
  Serial.begin(115200);
  rf_driver.init();

  lcd.begin(16, 2);
  lcd.print("Smart Helmet");
  delay(1000);
  lcd.clear();

  pinMode(ledPin, OUTPUT);
  pinMode(ignitionRelay, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  uint8_t buf[33];
  uint8_t buflen = sizeof(buf);

  if (rf_driver.recv(buf, &buflen)) {
    digitalWrite(ledPin, HIGH);
    lastReceivedTime = millis();

    if (buflen >= sizeof(buf)) buflen = sizeof(buf)-1;
    buf[buflen] = '\0';

    for (uint8_t i = 0; i < buflen; i++)
      if (buf[i] < 32 || buf[i] > 126) buf[i] = '\0';

    String s = String((char*)buf);

    int c1 = s.indexOf(',');
    int c2 = s.lastIndexOf(',');
    if (c1 > 0 && c2 > c1) {
      helmetStatus = s.substring(0, c1).toInt();
      alcoholLevel = s.substring(c1 + 1, c2).toInt();
      sleepStatus  = s.substring(c2 + 1).toInt();

      engineState = (helmetStatus == 1 && alcoholLevel == 0);
      digitalWrite(ignitionRelay, engineState ? HIGH : LOW);

      digitalWrite(buzzerPin, (sleepStatus == 1 || alcoholLevel == 1) ? HIGH : LOW);
    }
  }

  if (millis() - lastReceivedTime > 300)
    digitalWrite(ledPin, LOW);

  if (millis() - lastReceivedTime > timeout) {
    if (page != 99) {
      lcd.clear();
      lcd.print("No Data Received");
      lcd.setCursor(0, 1);
      lcd.print("System Offline");
      digitalWrite(buzzerPin, HIGH);
      page = 99;
    }
    return;
  }

  if (millis() - lastPageSwitch >= pageInterval) {
    lastPageSwitch = millis();
    page = (page + 1) % 2;
    lcd.clear();
  }

  if (page == 0) {
    lcd.setCursor(0, 0);
    lcd.print("Helmet: ");
    lcd.print(helmetStatus ? "Yes" : "No ");

    lcd.setCursor(0, 1);
    lcd.print("Alcohol: ");
    lcd.print(alcoholLevel ? "Yes" : "No ");
  }
  else {
    lcd.setCursor(0, 0);
    lcd.print("Sleep: ");
    lcd.print(sleepStatus ? "Yes" : "No ");

    lcd.setCursor(0, 1);
    lcd.print("Engine: ");
    lcd.print(engineState ? "ON " : "OFF");
  }
}
```
