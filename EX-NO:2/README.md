# EXPERIMENT NO: 02

# ESP32 DIGITAL/ANALOG I/O AND PWM FUNDAMENTALS USING WOKWI

## 1. AIM

To develop and simulate a basic ESP32 application using GPIO (General Purpose Input/Output), ADC (Analog-to-Digital Converter), PWM (Pulse Width Modulation) and Serial Monitoring using Wokwi Simulator.

## 2. SOFTWARE REQUIRED

1. Wokwi Online Simulator
2. Web Browser

## 3. COMPONENTS REQUIRED

| S. No. | Component Name | Quantity |
|:---:|---|:---:|
| 1 | ESP32 DevKit V1 | 1 |
| 2 | LED | 1 |
| 3 | 220 Ω / 330 Ω Resistor | 1 |
| 4 | Push Button | 1 |
| 5 | 10 kΩ Potentiometer | 1 |
| 6 | Jumper Wires | As required |

## 4. THEORY

**GPIO (General Purpose Input/Output):**

GPIO pins are used to connect external electronic components with the ESP32. They can be configured as digital inputs or outputs. In this experiment, a push button is used as a digital input and an LED is controlled using a digital output.

**ADC (Analog-to-Digital Converter):**

ADC converts an analog voltage signal into a digital value that can be processed by the ESP32. A potentiometer is used to provide variable analog voltage to the ESP32 ADC input pin.

**PWM (Pulse Width Modulation):**

PWM is a technique used to control the average power supplied to an electronic device. By varying the duty cycle of the PWM signal, the brightness of an LED can be controlled.

**Serial Monitoring:**

Serial communication is used to transfer data between the ESP32 and a computer. The Serial Monitor displays the push button state, potentiometer readings and LED brightness values.

## 5. PIN CONFIGURATION

| Component | ESP32 GPIO Pin |
|---|---|
| Push Button | GPIO 18 |
| LED Anode (+) | GPIO 19 through resistor |
| LED Cathode (-) | GND |
| Potentiometer First Terminal | 3.3V |
| Potentiometer Middle Terminal | GPIO 34 |
| Potentiometer Third Terminal | GND |

## 6. CIRCUIT CONNECTIONS

1. Add the ESP32 DevKit V1 to the Wokwi workspace.
2. Add an LED, push button, resistor and potentiometer.
3. Connect one terminal of the push button to GPIO 18 and the opposite terminal to GND.
4. Connect the LED anode (long leg) to GPIO 19 through a 220 Ω resistor.
5. Connect the LED cathode (short leg) to GND.
6. Connect one outer terminal of the potentiometer to 3.3V.
7. Connect the middle terminal of the potentiometer to GPIO 34.
8. Connect the other outer terminal of the potentiometer to GND.

## 7. WORKING PRINCIPLE

The ESP32 reads the digital input from the push button using the digitalRead() function. The internal pull-up resistor is enabled to maintain a stable input signal.

The potentiometer provides a variable analog voltage to GPIO 34. The ESP32 converts this analog voltage into a digital value using the analogRead() function.

The analog reading is converted into a PWM duty-cycle value ranging from 0 to 255. The PWM output controls the brightness of the LED.

When the push button is pressed, the LED turns ON with brightness controlled by the potentiometer. When the button is released, the LED turns OFF.

The Serial Monitor displays the digital input state, analog input value and PWM brightness value.

## 8. PROGRAM

```cpp
#define BUTTON_PIN 18
#define LED_PIN 19
#define POT_PIN 34

void setup() {
  Serial.begin(115200);

  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
}

void loop() {

  // Read push button
  int buttonState = digitalRead(BUTTON_PIN);

  // Read potentiometer
  int potValue = analogRead(POT_PIN);

  // Convert ADC value into PWM brightness
  int brightness = map(potValue, 0, 4095, 0, 255);

  // Control LED
  if (buttonState == LOW) {
    analogWrite(LED_PIN, brightness);
  }
  else {
    analogWrite(LED_PIN, 0);
  }

  // Display values in Serial Monitor
  Serial.print("Button State: ");
  Serial.print(buttonState);

  Serial.print(" | Potentiometer: ");
  Serial.print(potValue);

  Serial.print(" | LED Brightness: ");
  Serial.println(brightness);

  delay(100);
}
```

## 9. PROCEDURE

1. Open the Wokwi website (https://wokwi.com).
2. Select ESP32 from the available project templates.
3. Create a new ESP32 project.
4. Add the LED, push button, resistor and potentiometer to the workspace.
5. Connect the components according to the given pin configuration.
6. Open the main.cpp file in the code editor.
7. Enter the given ESP32 program.
8. Click the Start Simulation button.
9. Press the push button to turn ON the LED.
10. Adjust the potentiometer to vary the LED brightness.
11. Release the push button to turn OFF the LED.
12. Open the Serial Monitor and observe the digital and analog readings.

## 10. APPLICATIONS

1. Smart lighting control systems.
2. IoT-based monitoring systems.
3. LED brightness control systems.
4. Sensor-based automation.
5. Embedded system applications.
6. Electronic control systems.

## 11. RESULT
<img width="1920" height="1080" alt="Screenshot 2026-12-17 200719" src="https://github.com/user-attachments/assets/b347c322-5bb2-4e61-9721-39ba430e723f" />
Thus, a basic ESP32 application was successfully developed and simulated using Wokwi to demonstrate GPIO digital input and output, ADC analog input, PWM-based LED brightness control and serial monitoring.
