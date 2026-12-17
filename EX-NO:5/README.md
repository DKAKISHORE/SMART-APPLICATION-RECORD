
# EXPERIMENT 5: RELAY, SERVO AND STEPPER MOTOR CONTROL

## AIM
To control common automation actuators safely using a microcontroller.

## COMPONENTS REQUIRED
1. ESP32 Development Board
2. LED (Relay Status Indicator)
3. 220 Ω Resistor
4. SG90 Servo Motor
5. Bipolar Stepper Motor
6. A4988 Stepper Motor Driver
7. Push Button
8. Jumper Wires

## SOFTWARE REQUIRED
1. Wokwi Simulator
2. Arduino IDE

## THEORY
Actuators are devices that convert electrical signals into physical actions. They are widely used in industrial automation and control systems.

A relay is an electrically operated switch used to control electrical devices. In this simulation, an LED is used to represent the relay ON and OFF status.

A servo motor is controlled using PWM signals and can rotate to a specific angular position. A stepper motor rotates in fixed angular steps and is controlled using a suitable motor driver.

The ESP32 generates control signals for the LED indicator, servo motor and stepper motor. The A4988 driver provides the necessary interface for controlling the bipolar stepper motor.

## CONNECTION TABLE

| COMPONENT | ESP32 CONNECTION |
|---|---|
| LED Anode (+) through 220 Ω resistor | GPIO 16 |
| LED Cathode (-) | GND |
| Servo Signal | GPIO 18 |
| Servo VCC | VIN / 5V |
| Servo GND | GND |
| Push Button | GPIO 17 and GND |
| A4988 STEP | GPIO 25 |
| A4988 DIR | GPIO 26 |
| A4988 ENABLE | GPIO 27 |
| A4988 VDD | 3.3V |
| A4988 GND | GND |
| A4988 VMOT | Motor supply |
| A4988 Motor Outputs | Bipolar stepper motor |

## PROCEDURE
1. Connect the LED to GPIO 16 of the ESP32 through a 220 Ω resistor.
2. Connect the servo motor signal wire to GPIO 18.
3. Connect the servo power and ground terminals.
4. Connect the bipolar stepper motor to the A4988 driver.
5. Connect the STEP, DIR and ENABLE pins of the A4988 driver to the ESP32.
6. Connect the push button to GPIO 17 and GND.
7. Open the Arduino IDE and enter the actuator control program.
8. Include the required ESP32 servo library.
9. Compile and run the program.
10. Press the push button to start the actuator sequence.
11. Observe the LED turning ON to indicate relay activation.
12. Observe the servo motor rotating to 90 degrees.
13. Observe the stepper motor rotating clockwise and counter-clockwise.
14. Verify that the LED and servo return to their initial states.

## PROGRAM

```cpp
#include <ESP32Servo.h>

const int RELAY_LED = 16;
const int BUTTON = 17;
const int SERVO_PIN = 18;

const int STEP_PIN = 25;
const int DIR_PIN = 26;
const int ENABLE_PIN = 27;

Servo gate;

void rotateStepper(bool clockwise) {
  digitalWrite(DIR_PIN, clockwise ? HIGH : LOW);

  for (int i = 0; i < 256; i++) {
    digitalWrite(STEP_PIN, HIGH);
    delayMicroseconds(1000);
    digitalWrite(STEP_PIN, LOW);
    delayMicroseconds(1000);
  }
}

void setup() {
  pinMode(RELAY_LED, OUTPUT);
  pinMode(BUTTON, INPUT_PULLUP);

  pinMode(STEP_PIN, OUTPUT);
  pinMode(DIR_PIN, OUTPUT);
  pinMode(ENABLE_PIN, OUTPUT);

  digitalWrite(ENABLE_PIN, LOW);
  digitalWrite(RELAY_LED, LOW);

  gate.attach(SERVO_PIN);
  gate.write(0);

  Serial.begin(115200);
}

void loop() {
  if (digitalRead(BUTTON) == LOW) {

    digitalWrite(RELAY_LED, HIGH);
    Serial.println("Relay ON - LED ON");

    gate.write(90);
    Serial.println("Servo at 90 degrees");

    rotateStepper(true);
    Serial.println("Stepper clockwise");

    delay(1000);

    rotateStepper(false);
    Serial.println("Stepper counter-clockwise");

    gate.write(0);
    digitalWrite(RELAY_LED, LOW);

    Serial.println("Actuators returned to initial state");

    delay(500);
  }
}
```



## RESULT

<img width="1920" height="1080" alt="Screenshot 2026-12-17 213012" src="https://github.com/user-attachments/assets/fddf8e05-8f2a-4649-84d2-6946cef20193" />
The LED-based relay indication, servo motor and bipolar stepper motor were successfully controlled using the ESP32 microcontroller and suitable driver interface.

