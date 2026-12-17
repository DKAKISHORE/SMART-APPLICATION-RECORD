# EXPERIMENT: DIGITAL INPUT, LED CONTROL, ANALOG INPUT AND PWM-BASED LED BRIGHTNESS CONTROL USING TINKERCAD

## 1. AIM

To read a digital push button, control an LED, read an analog potentiometer value and generate a variable LED brightness signal using Pulse Width Modulation (PWM) with Arduino Uno in Tinkercad.

## 2. SOFTWARE REQUIRED

1. Tinkercad Circuits
2. Arduino Uno R3 Simulation

## 3. COMPONENTS REQUIRED

| S. No. | Component Name | Quantity |
|:---:|---|:---:|
| 1 | Arduino Uno R3 | 1 |
| 2 | Push Button | 1 |
| 3 | LED | 1 |
| 4 | 220 Ω Resistor | 1 |
| 5 | 10 kΩ Potentiometer | 1 |
| 6 | Breadboard | 1 |
| 7 | Jumper Wires | As required |

## 4. THEORY

**Digital Input:**

A digital input is used to read two states, HIGH (1) and LOW (0). In this experiment, a push button is connected to the Arduino to provide digital input.

**LED Control:**

An LED (Light Emitting Diode) is an electronic component that produces light when electric current flows through it. The Arduino controls the LED using a digital output pin.

**Analog Input:**

An analog input is used to read continuously varying voltage levels. A potentiometer acts as a variable voltage divider and provides different voltage values to the Arduino analog input pin.

**Pulse Width Modulation (PWM):**

PWM is a technique used to control the average power supplied to an electronic device. By changing the duty cycle of the signal, the brightness of an LED can be varied.

## 5. PIN CONFIGURATION

| Component | Arduino Pin |
|---|---|
| Push Button | Digital Pin 2 |
| LED Anode (+) | Digital Pin 9 through 220 Ω resistor |
| LED Cathode (-) | GND |
| Potentiometer First Terminal | 5V |
| Potentiometer Middle Terminal | A0 |
| Potentiometer Third Terminal | GND |

## 6. WORKING PRINCIPLE

The push button is connected to digital pin 2 of the Arduino. The internal pull-up resistor is enabled using the INPUT_PULLUP command.

When the push button is pressed, the digital input becomes LOW. When released, it remains HIGH.

The potentiometer provides a variable analog voltage to pin A0. The Arduino reads this voltage using the analogRead() function, which produces values ranging from 0 to 1023.

The analog value is converted into a PWM value ranging from 0 to 255 using the map() function.

The analogWrite() function generates a PWM signal at pin 9 to control the brightness of the LED.

The LED turns ON only when the push button is pressed. Its brightness depends on the position of the potentiometer.

## 7. CIRCUIT CONNECTIONS

1. Connect one terminal of the push button to digital pin 2 and the opposite terminal to GND.
2. Connect the LED anode (long leg) to digital pin 9 through a 220 Ω resistor.
3. Connect the LED cathode (short leg) to GND.
4. Connect the first outer terminal of the potentiometer to 5V.
5. Connect the middle terminal of the potentiometer to analog pin A0.
6. Connect the other outer terminal of the potentiometer to GND.

## 8. PROGRAM

```cpp
int buttonPin = 2;
int ledPin = 9;
int potPin = A0;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);

  Serial.begin(9600);
}

void loop() {

  // Read push button
  int buttonState = digitalRead(buttonPin);

  // Read potentiometer
  int potValue = analogRead(potPin);

  // Convert analog value into PWM value
  int brightness = map(potValue, 0, 1023, 0, 255);

  // Control LED
  if (buttonState == LOW) {
    analogWrite(ledPin, brightness);
  }
  else {
    analogWrite(ledPin, 0);
  }

  // Display output
  Serial.print("Button: ");
  Serial.print(buttonState);

  Serial.print(" Potentiometer: ");
  Serial.print(potValue);

  Serial.print(" Brightness: ");
  Serial.println(brightness);

  delay(100);
}
```

## 9. PROCEDURE

1. Open the Tinkercad website and select Circuits.
2. Create a new circuit.
3. Place the Arduino Uno R3 on the workspace.
4. Add a push button, LED, resistor, potentiometer and breadboard.
5. Connect all the components according to the given pin configuration.
6. Open the Code section and select Text mode.
7. Enter the Arduino program.
8. Click on Start Simulation to execute the program.
9. Press the push button to turn ON the LED.
10. Rotate the potentiometer to vary the LED brightness.
11. Release the push button to turn OFF the LED.
12. Open the Serial Monitor and observe the digital and analog readings.


## 10. APPLICATIONS

1. LED brightness control systems.
2. Automatic lighting systems.
3. Electronic dimmer circuits.
4. User-controlled electronic devices.
5. Embedded system applications.


## 11. RESULT
<img width="1920" height="1020" alt="Screenshot 2026-12-15 111537" src="https://github.com/user-attachments/assets/e0b51aeb-c178-4afe-89e1-a8ad9f831eed" />
Thus, the digital push button was successfully interfaced with the Arduino Uno to control an LED. The analog potentiometer values were read successfully, and variable LED brightness was generated using Pulse Width Modulation (PWM) in the Tinkercad simulation.
