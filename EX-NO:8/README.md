# EXPERIMENT NO. 08

## MQTT BROKER SETUP AND ESP32 PUBLISH/SUBSCRIBE

**AIM:**

To configure an MQTT broker and demonstrate publish/subscribe communication between an ESP32 microcontroller and an MQTT client.

**SOFTWARE REQUIRED:**

1. Wokwi Online Simulator
2. MQTT Broker
3. MQTT Explorer

**VIRTUAL COMPONENTS REQUIRED:**

1. ESP32 Development Board
2. DHT22 Temperature and Humidity Sensor
3. LED
4. 220 Ω Resistor
5. Virtual Jumper Wires

**THEORY:**

MQTT (Message Queuing Telemetry Transport) is a lightweight communication protocol widely used in Internet of Things (IoT) and industrial automation applications. It enables communication between devices using the publish/subscribe messaging model.

MQTT operates through a central server called a broker. The broker receives messages from publishers and forwards them to subscribers based on the subscribed topics.

The ESP32 microcontroller contains built-in Wi-Fi capabilities, which allow it to connect to an MQTT broker and exchange information over a network.

The main elements of MQTT communication are:

**1. MQTT Broker:**

The MQTT broker acts as an intermediary between publishers and subscribers. It receives, manages and distributes messages to the appropriate clients.

**2. Publisher:**

A publisher is a device that sends data to the MQTT broker through a specific topic. In this experiment, the ESP32 publishes temperature and humidity values.

**3. Subscriber:**

A subscriber is a device or application that receives messages from the MQTT broker by subscribing to a particular topic.

**4. Topic:**

A topic is a named communication channel used to organise and exchange messages between MQTT clients.

**5. Quality of Service (QoS):**

Quality of Service determines the delivery assurance of MQTT messages.

- QoS 0 – At most once delivery.
- QoS 1 – At least once delivery.
- QoS 2 – Exactly once delivery.

**PIN CONFIGURATION:**

| Component | Component Pin | ESP32 Pin |
|---|---|---|
| DHT22 | VCC | 3V3 |
| DHT22 | DATA | GPIO 18 |
| DHT22 | GND | GND |
| LED | Anode | GPIO 2 through 220 Ω resistor |
| LED | Cathode | GND |

**MQTT TOPIC CONFIGURATION:**

| Topic | Purpose |
|---|---|
| lab/esp32/temperature | Temperature monitoring |
| lab/esp32/humidity | Humidity monitoring |
| lab/esp32/led/cmd | LED ON/OFF control |

**WORKING PRINCIPLE:**

The ESP32 microcontroller connects to a virtual Wi-Fi network and establishes communication with an MQTT broker.

The DHT22 sensor measures temperature and humidity values. The ESP32 reads these values and publishes them to their respective MQTT topics at regular intervals.

The MQTT client subscribes to these topics and displays the received sensor values.

The ESP32 also subscribes to an LED command topic. When the MQTT client publishes an ON command, the ESP32 switches ON the LED. When an OFF command is received, the LED is switched OFF.

This demonstrates bidirectional communication between an ESP32 and an MQTT client.

**PROCEDURE:**

1. Open the Wokwi online simulator.
2. Create a new ESP32 project.
3. Add a DHT22 sensor, LED and resistor to the simulation workspace.
4. Connect the virtual components according to the pin configuration.
5. Open the Wokwi Library Manager.
6. Add the PubSubClient and DHT sensor libraries.
7. Configure an accessible MQTT broker.
8. Open the MQTT Explorer application.
9. Enter the MQTT broker address and port number.
10. Establish a connection with the MQTT broker.
11. Write the program for ESP32 MQTT communication.
12. Configure the virtual Wi-Fi network and MQTT broker details.
13. Start the Wokwi simulation.
14. Observe the Wi-Fi and MQTT connection status in the Serial Monitor.
15. Subscribe to the temperature and humidity topics using MQTT Explorer.
16. Change the temperature and humidity values of the virtual DHT22 sensor.
17. Observe the updated sensor values in MQTT Explorer.
18. Publish ON and OFF commands to the LED command topic.
19. Observe the LED operation in the Wokwi simulation.
20. Verify the publish/subscribe communication.

**PROGRAM:**

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>

#define DHTPIN 18
#define DHTTYPE DHT22
#define LED_PIN 2

const char* ssid = "Wokwi-GUEST";
const char* password = "";
const char* broker = "broker.hivemq.com";

DHT dht(DHTPIN, DHTTYPE);

WiFiClient espClient;
PubSubClient mqtt(espClient);

unsigned long lastPublish = 0;

void callback(char* topic, byte* payload,
              unsigned int length)
{
  String message = "";

  for (unsigned int i = 0; i < length; i++)
  {
    message += (char)payload[i];
  }

  Serial.print("Received Command: ");
  Serial.println(message);

  if (String(topic) == "lab/esp32/led/cmd")
  {
    if (message == "ON")
    {
      digitalWrite(LED_PIN, HIGH);
      Serial.println("LED ON");
    }
    else if (message == "OFF")
    {
      digitalWrite(LED_PIN, LOW);
      Serial.println("LED OFF");
    }
  }
}

void connectWiFi()
{
  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED)
  {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected");
}

void connectMQTT()
{
  while (!mqtt.connected())
  {
    String clientID = "ESP32-" +
      String((uint32_t)ESP.getEfuseMac(), HEX);

    if (mqtt.connect(clientID.c_str()))
    {
      Serial.println("MQTT Broker Connected");

      mqtt.subscribe("lab/esp32/led/cmd");
    }
    else
    {
      Serial.println("MQTT Connection Failed");
      delay(2000);
    }
  }
}

void setup()
{
  Serial.begin(115200);

  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  dht.begin();

  connectWiFi();

  mqtt.setServer(broker, 1883);
  mqtt.setCallback(callback);
}

void loop()
{
  if (WiFi.status() != WL_CONNECTED)
  {
    connectWiFi();
  }

  if (!mqtt.connected())
  {
    connectMQTT();
  }

  mqtt.loop();

  if (millis() - lastPublish >= 5000)
  {
    lastPublish = millis();

    float temperature = dht.readTemperature();
    float humidity = dht.readHumidity();

    if (isnan(temperature) || isnan(humidity))
    {
      Serial.println("Sensor Reading Failed");
      return;
    }

    char tempValue[16];
    char humValue[16];

    snprintf(tempValue, sizeof(tempValue),
             "%.2f", temperature);

    snprintf(humValue, sizeof(humValue),
             "%.2f", humidity);

    mqtt.publish("lab/esp32/temperature",
                 tempValue);

    mqtt.publish("lab/esp32/humidity",
                 humValue);

    Serial.print("Temperature: ");
    Serial.print(temperature);
    Serial.println(" C");

    Serial.print("Humidity: ");
    Serial.print(humidity);
    Serial.println(" %");

    Serial.println("Sensor Data Published");
  }
}
```


**APPLICATIONS:**

1. Industrial automation and monitoring.
2. Smart manufacturing systems.
3. Remote machine control.
4. Environmental monitoring.
5. Smart home automation.
6. Real-time IoT dashboard development.
7. Predictive maintenance systems.

**ADVANTAGES:**

1. Low network bandwidth consumption.
2. Lightweight communication protocol.
3. Supports remote monitoring and control.
4. Enables bidirectional communication.
5. Supports multiple connected devices.
6. Suitable for IoT and industrial automation applications.

**RESULT:**
<img width="1920" height="1080" alt="Screenshot 2026-12-21 161907" src="https://github.com/user-attachments/assets/3a03a433-4466-4523-a867-545983ddde80" />

<img width="1920" height="1080" alt="Screenshot 2026-12-21 160034" src="https://github.com/user-attachments/assets/4db1a2b1-c472-4c26-a531-e4b2bde38246" />

<img width="1920" height="1080" alt="Screenshot 2026-12-21 161939" src="https://github.com/user-attachments/assets/004fb9e3-22f7-4d3a-afde-f27b35bb982a" />


Thus, MQTT broker configuration and publish/subscribe communication between the ESP32 microcontroller and MQTT client were studied. Temperature and humidity monitoring and remote LED control are demonstrated through software-based simulation.
