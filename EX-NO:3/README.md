## 1. AIM

To interface a DHT11 temperature and humidity sensor with an ESP32 development board and display the measured temperature and humidity values using the Serial Monitor in Wokwi Simulator.

## 2. SOFTWARE REQUIRED

1. Wokwi Online Simulator
2. Web Browser

## 3. COMPONENTS REQUIRED

| S. No. | Component Name | Quantity |
|:---:|---|:---:|
| 1 | ESP32 DevKit V1 | 1 |
| 2 | DHT11 Temperature and Humidity Sensor | 1 |
| 3 | 10 kΩ Resistor (if required) | 1 |
| 4 | LED | 1 |
| 5 | Buzzer (Optional) | 1 |
| 6 | Jumper Wires | As required |

## 4. THEORY

**DHT11 Sensor:**

DHT11 is a digital sensor used to measure temperature and relative humidity. It contains a temperature sensing element and a humidity sensing element. It provides digital output that can be read by a microcontroller.

**Temperature Measurement:**

Temperature is the measure of the degree of hotness or coldness of the surrounding environment. DHT11 measures temperature in degrees Celsius.

**Humidity Measurement:**

Humidity refers to the amount of water vapour present in the air. The DHT11 sensor measures relative humidity and provides the output as a percentage (%).

**Serial Monitoring:**

Serial communication is used to transfer the sensor readings from the ESP32 to a computer. The Serial Monitor displays the measured temperature and humidity values.

## 5. PIN CONFIGURATION

| DHT11 Pin | ESP32 Connection |
|---|---|
| VCC | 3.3V |
| DATA | GPIO 4 |
| GND | GND |

## 6. CIRCUIT CONNECTIONS

1. Add the ESP32 DevKit V1 and DHT11 sensor to the Wokwi workspace.
2. Connect the VCC pin of DHT11 to the 3.3V pin of ESP32.
3. Connect the DATA pin of DHT11 to GPIO 4.
4. Connect the GND pin of DHT11 to the GND pin of ESP32.
5. If using a bare DHT11 sensor, connect a 10 kΩ pull-up resistor between DATA and VCC.
6. Connect the ESP32 to the computer through the USB interface for programming and simulation.

## 7. WORKING PRINCIPLE

The DHT11 sensor senses the surrounding temperature and humidity and converts the measured values into digital signals.

The ESP32 communicates with the DHT11 sensor through a single digital data pin. The sensor readings are obtained using the DHT library.

The temperature is measured in degrees Celsius (°C), while relative humidity is measured in percentage (%).

The ESP32 processes the received data and sends the temperature and humidity readings to the Serial Monitor using serial communication.

## 8. PROGRAM

```cpp
#include "DHT.h"

#define DHTPIN 4
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);

  dht.begin();

  Serial.println("DHT11 Temperature and Humidity Monitoring");
}

void loop() {

  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();

  if (isnan(humidity) || isnan(temperature)) {
    Serial.println("Sensor reading failed!");
    delay(2000);
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.println(" °C");

  Serial.print("Humidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  Serial.println("----------------------");

  delay(2000);
}
```

## 9. PROCEDURE

1. Open the Wokwi website (https://wokwi.com).
2. Select ESP32 DevKit V1 and create a new project.
3. Add a DHT11 sensor to the workspace.
4. Connect the VCC, DATA and GND pins of the DHT11 sensor to the ESP32.
5. Open the Library Manager in the code editor.
6. Search for and add the DHT sensor library by Adafruit.
7. Enter the given program in the code editor.
8. Click on Start Simulation.
9. Open the Serial Monitor.
10. Observe the temperature and humidity readings.
11. Adjust the DHT11 sensor's virtual temperature and humidity controls to observe changes in the output.



## 10. APPLICATIONS

1. Weather monitoring systems.
2. Smart home automation.
3. Greenhouse monitoring.
4. Industrial environmental monitoring.
5. Agricultural monitoring systems.
6. Indoor climate monitoring.

## 11. RESULT
<img width="1920" height="1080" alt="Screenshot 2026-12-17 203049" src="https://github.com/user-attachments/assets/5ce1087c-af81-4561-ae06-ac6b561631d7" />

Thus, the DHT11 temperature and humidity sensor was successfully interfaced with the ESP32 using Wokwi Simulator. Temperature and relative humidity values were measured and displayed on the Serial Monitor.
