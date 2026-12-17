# EXPERIMENT NO. 6

## GAS SENSOR MONITORING AND THRESHOLD INDICATION

### AIM
To interface an MQ-2 gas sensor with an ESP32 microcontroller and monitor gas levels. To activate an LED and buzzer when the detected gas level exceeds a predefined threshold value.

### COMPONENTS REQUIRED
1. ESP32 Development Board
2. MQ-2 Gas Sensor
3. LED
4. 220Ω Resistor
5. Buzzer
6. Connecting Wires

### SOFTWARE REQUIRED
- Wokwi Simulator
- Arduino IDE (for physical implementation)

### THEORY
The MQ-2 gas sensor is used to detect combustible gases and smoke in the surrounding environment. It is commonly used in gas leakage detection and safety monitoring systems.

The sensor provides an analog output corresponding to the detected gas concentration. The ESP32 reads this analog value using its ADC (Analog-to-Digital Converter).

A threshold value is defined in the program. When the sensor reading exceeds this threshold, the ESP32 activates an LED and buzzer to indicate a possible gas leakage. When the reading is below the threshold, the system remains in normal condition.

### PIN CONFIGURATION

| MQ-2 Sensor | ESP32 |
|---|---|
| VCC | VIN |
| GND | GND |
| AO | GPIO 34 |

| Other Components | ESP32 |
|---|---|
| LED Anode (+) through 220Ω resistor | GPIO 2 |
| LED Cathode (-) | GND |
| Buzzer (+) | GPIO 4 |
| Buzzer (-) | GND |

### PROCEDURE
1. Connect the MQ-2 gas sensor to the ESP32.
2. Connect the analog output pin of the sensor to GPIO 34.
3. Connect the LED to GPIO 2 through a 220Ω resistor.
4. Connect the buzzer to GPIO 4.
5. Upload the program to the ESP32.
6. Open the Serial Monitor and set the baud rate to 115200.
7. Observe the gas sensor readings.
8. Increase the gas sensor reading in the simulation.
9. When the reading exceeds the threshold value, the LED and buzzer turn ON.
10. When the reading falls below the threshold value, the LED and buzzer turn OFF.

### PROGRAM

```cpp
const int GAS_PIN = 34;
const int LED_PIN = 2;
const int BUZZER_PIN = 4;
const int GAS_LIMIT = 1800;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  Serial.begin(115200);
}

void loop() {
  int value = analogRead(GAS_PIN);

  bool alarm = value >= GAS_LIMIT;

  digitalWrite(LED_PIN, alarm ? HIGH : LOW);
  digitalWrite(BUZZER_PIN, alarm ? HIGH : LOW);

  Serial.print("Gas Sensor Raw Value = ");
  Serial.println(value);

  if (alarm) {
    Serial.println("WARNING: GAS DETECTED!");
  } else {
    Serial.println("Normal Condition");
  }

  delay(500);
}
```


### RESULT
<img width="1920" height="1080" alt="Screenshot 2026-12-17 205218" src="https://github.com/user-attachments/assets/05dc4b86-438a-428c-a8a2-d415dbd0ec93" />

Thus, the MQ-2 gas sensor was successfully interfaced with the ESP32 to monitor gas levels and provide an alert through an LED and buzzer when the predefined threshold value was exceeded.
