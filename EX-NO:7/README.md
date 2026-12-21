# EXPERIMENT NO. 11
## UART, I2C AND SPI COMMUNICATION USING ESP32

### 1. AIM

To study and implement different serial communication protocols such as UART, I2C and SPI using the ESP32 microcontroller and understand the data transmission between electronic devices.

### 2. COMPONENTS REQUIRED

1. ESP32 Development Board
2. USB Cable
3. Jumper Wires
4. Breadboard

### 3. SOFTWARE REQUIRED

 Wokwi Online Simulator
   

### 4. THEORY

Serial communication is a method of transferring data between two electronic devices one bit at a time. It is widely used in embedded systems to establish communication between microcontrollers, sensors and other peripheral devices.

The ESP32 microcontroller supports different serial communication protocols, including UART, I2C and SPI. These protocols are commonly used for interfacing sensors, displays and other electronic devices.

**4.1 UART (Universal Asynchronous Receiver Transmitter)**

UART is an asynchronous serial communication protocol used to transmit and receive data between two devices. It uses two communication lines called TX (Transmit) and RX (Receive). UART does not require a separate clock signal. Both communicating devices must operate at the same baud rate for successful data transmission.

**4.2 I2C (Inter-Integrated Circuit)**

I2C is a synchronous serial communication protocol that allows multiple devices to communicate using two communication lines. These lines are SDA (Serial Data) and SCL (Serial Clock). Each connected device has a unique address that helps identify it during communication.

**4.3 SPI (Serial Peripheral Interface)**

SPI is a synchronous serial communication protocol used for high-speed data transfer between microcontrollers and peripheral devices. It generally uses four communication lines: MOSI, MISO, SCLK and CS. SPI supports full-duplex communication, allowing data to be transmitted and received simultaneously.

### 5. PIN CONFIGURATION

**5.1 UART Communication**

| ESP32 Pin | Function |
|---|---|
| GPIO 17 | TX – Transmit |
| GPIO 16 | RX – Receive |

**5.2 I2C Communication**

| ESP32 Pin | Function |
|---|---|
| GPIO 21 | SDA – Serial Data |
| GPIO 22 | SCL – Serial Clock |

**5.3 SPI Communication**

| ESP32 Pin | Function |
|---|---|
| GPIO 23 | MOSI |
| GPIO 19 | MISO |
| GPIO 18 | SCLK |
| GPIO 5 | CS |

### 6. WORKING PRINCIPLE

The ESP32 microcontroller uses different communication protocols to exchange data with external devices.

In UART communication, data is transmitted through the TX pin and received through the RX pin without requiring a separate clock signal.

In I2C communication, data is transferred through the SDA line, while the SCL line provides the clock signal to synchronise the communication between devices.

In SPI communication, data is transmitted through the MOSI line and received through the MISO line. The SCLK line provides the clock signal, and the CS line selects the required peripheral device.

### 7. PROGRAM

```cpp
#include <Wire.h>
#include <SPI.h>

void setup()
{
  Serial.begin(115200);

  // UART Initialisation
  Serial2.begin(9600, SERIAL_8N1, 16, 17);

  // I2C Initialisation
  Wire.begin(21, 22);

  // SPI Initialisation
  pinMode(5, OUTPUT);
  SPI.begin(18, 19, 23, 5);

  Serial.println("UART Communication Started");
  Serial.println("I2C Communication Started");
  Serial.println("SPI Communication Started");
}

void loop()
{
  // UART Communication
  Serial2.println("Hello through UART");

  // I2C Communication
  Serial.println("I2C Communication Active");

  // SPI Communication
  digitalWrite(5, LOW);
  SPI.transfer(0x55);
  digitalWrite(5, HIGH);

  Serial.println("SPI Data Transmitted");

  delay(2000);
}
```

### 8. PROCEDURE

1. Open the Wokwi website in a web browser.
2. Create a new ESP32 project.
3. Select the ESP32 development board.
4. Configure the UART communication pins.
5. Initialise UART communication using the TX and RX pins.
6. Initialise I2C communication using the SDA and SCL pins.
7. Initialise SPI communication using the MOSI, MISO, SCLK and CS pins.
8. Open the Arduino IDE and write the required program.
9. Verify and compile the program.
10. Copy the program into the Wokwi code editor.
11. Start the simulation.
12. Open the Serial Monitor and observe the output.
13. Verify the initialisation of the communication protocols.


### 9. APPLICATIONS

1. UART is used in GPS modules, Bluetooth modules and serial communication devices.
2. I2C is used in temperature sensors, RTC modules and LCD displays.
3. SPI is used in memory cards, display modules and high-speed sensors.
4. These communication protocols are widely used in embedded systems and IoT applications.

### 10. RESULT
<img width="1920" height="1080" alt="Screenshot 2026-12-21 133205" src="https://github.com/user-attachments/assets/1dabfdbf-8091-40aa-bdad-6bc05c29ae63" />

Thus, the UART, I2C and SPI communication protocols were studied using the ESP32 microcontroller. The communication interfaces were initialised and the data transmission process was demonstrated using the Wokwi simulator and Arduino programming environment.
