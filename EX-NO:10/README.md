# EXPERIMENT NO. 14

## WEB-BASED HMI FOR SMART AUTOMATION

### AIM

To design and develop a web-based Human-Machine Interface (HMI) using Node-RED and MQTT for monitoring process parameters, displaying machine status and controlling machine operations remotely.

### COMPONENTS REQUIRED

1. ESP32 Development Board (Virtual)
2. DHT22 Temperature and Humidity Sensor (Virtual)
3. LED (Virtual)
4. 220Ω Resistor (Virtual)
5. Connecting Wires (Virtual)

### SOFTWARE REQUIRED

- Wokwi Simulator
- Node-RED
- Node.js
- FlowFuse Dashboard 2.0
- HiveMQ Public MQTT Broker
- Web Browser

### THEORY

Human-Machine Interface (HMI) is a graphical interface that enables operators to monitor and control machines and industrial processes.

A web-based HMI allows users to access machine information through a web browser. It displays real-time process parameters, machine operating conditions, production counts and alarm notifications.

The ESP32 acts as a simulated machine controller and communicates with the MQTT broker through Wi-Fi. MQTT is a lightweight communication protocol that uses a publish-subscribe mechanism for exchanging information between devices.

Node-RED is a flow-based programming platform used to receive, process and display MQTT data. The dashboard provides graphical elements such as gauges, status indicators, numerical displays and control buttons.

The START, STOP and RESET commands are transmitted from the dashboard to the ESP32 through the MQTT broker. When the temperature exceeds the predefined threshold, the simulated machine enters a fault condition and an alarm is generated.

### PIN CONFIGURATION

| DHT22 Sensor | ESP32   |
|--------------|---------|
| VCC          | 3.3V    |
| SDA          | GPIO 18 |
| NC           | Unused  |
| GND          | GND     |

| Other Components                    | ESP32  |
|-------------------------------------|--------|
| LED Anode (+) through 220Ω resistor  | GPIO 2 |
| LED Cathode (-)                     | GND    |

### MQTT TOPIC CONFIGURATION

| MQTT Topic                         | Purpose             |
|------------------------------------|---------------------|
| saveetha/exp14/b47k92/machine/run   | Machine Status      |
| saveetha/exp14/b47k92/machine/count | Production Count    |
| saveetha/exp14/b47k92/machine/temp  | Machine Temperature |
| saveetha/exp14/b47k92/machine/cmd   | Machine Commands    |
| saveetha/exp14/b47k92/machine/alarm | Alarm Status        |

### HMI DASHBOARD CONFIGURATION

| Dashboard Component | Function                     |
|---------------------|------------------------------|
| Temperature Gauge   | Displays machine temperature |
| Production Counter  | Displays production count    |
| Status Indicator    | Displays RUN, STOP or FAULT  |
| START Button        | Starts machine operation     |
| STOP Button         | Stops machine operation      |
| RESET Button        | Resets the production count  |
| Alarm Notification  | Displays fault messages      |

### PROCEDURE

1. Open the Wokwi simulator and create a new ESP32 project.
2. Add a DHT22 sensor, LED and 220Ω resistor.
3. Connect the components according to the pin configuration.
4. Program the ESP32 to connect to the Wokwi Wi-Fi network.
5. Establish communication with the HiveMQ MQTT broker.
6. Configure MQTT topics for temperature, production count, machine status, commands and alarms.
7. Start Node-RED using the Command Prompt.
8. Open the Node-RED editor in a web browser.
9. Create a new flow for machine monitoring and control.
10. Create a dashboard page named Smart Machine HMI.
11. Add MQTT input nodes to receive machine parameters.
12. Add a gauge to display machine temperature.
13. Add a numerical display to indicate production count.
14. Add a status indicator to display RUN, STOP and FAULT conditions.
15. Add START, STOP and RESET buttons to the dashboard.
16. Configure a Function node to validate machine commands.
17. Connect the Function node to an MQTT output node.
18. Configure an alarm notification for excessive temperature.
19. Deploy the Node-RED flow.
20. Open the dashboard and verify machine monitoring and control operations.

### PROGRAM

#### ESP32 PROGRAM

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>

#define DHTPIN 18
#define DHTTYPE DHT22
#define LED_PIN 2

DHT dht(DHTPIN, DHTTYPE);

WiFiClient espClient;
PubSubClient mqtt(espClient);

const char* broker = "broker.hivemq.com";

const char* runTopic =
"saveetha/exp14/b47k92/machine/run";

const char* countTopic =
"saveetha/exp14/b47k92/machine/count";

const char* tempTopic =
"saveetha/exp14/b47k92/machine/temp";

const char* cmdTopic =
"saveetha/exp14/b47k92/machine/cmd";

const char* alarmTopic =
"saveetha/exp14/b47k92/machine/alarm";

bool running = false;
bool fault = true;

unsigned long count = 0;
unsigned long lastUpdate = 0;
unsigned long lastRetry = 0;

float temperature = NAN;

void publishStatus() {
  mqtt.publish(runTopic,
    fault ? "FAULT" : (running ? "RUN" : "STOP"));

  mqtt.publish(countTopic, String(count).c_str());

  mqtt.publish(alarmTopic,
    isnan(temperature) ? "SENSOR ERROR" :
    (fault ? "HIGH TEMPERATURE" : "NORMAL"));
}

void callback(char* topic, byte* payload,
              unsigned int length) {

  String command = "";

  for (unsigned int i = 0; i < length; i++) {
    command += (char)payload[i];
  }

  command.trim();
  command.toUpperCase();

  if (command == "START" && !fault) {
    running = true;
  }
  else if (command == "STOP") {
    running = false;
  }
  else if (command == "RESET") {
    running = false;
    count = 0;
  }

  digitalWrite(LED_PIN, running ? HIGH : LOW);

  Serial.print("Command Received: ");
  Serial.println(command);

  publishStatus();
}

void setup() {
  Serial.begin(115200);

  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  dht.begin();

  WiFi.mode(WIFI_STA);
  WiFi.setAutoReconnect(true);
  WiFi.begin("Wokwi-GUEST", "", 6);

  mqtt.setServer(broker, 1883);
  mqtt.setCallback(callback);
}

void loop() {

  unsigned long now = millis();

  if (WiFi.status() != WL_CONNECTED) {
    running = false;
    digitalWrite(LED_PIN, LOW);

    if (now - lastRetry >= 15000) {
      lastRetry = now;
      WiFi.reconnect();
    }

    delay(50);
    return;
  }

  if (!mqtt.connected()) {
    running = false;
    digitalWrite(LED_PIN, LOW);

    if (now - lastRetry >= 5000) {
      lastRetry = now;

      String clientID =
        "ESP32-EXP14-" + String(esp_random(), HEX);

      if (mqtt.connect(clientID.c_str())) {
        mqtt.subscribe(cmdTopic);
        Serial.println("MQTT Connected");
      }
    }

    return;
  }

  if (now - lastUpdate >= 2000) {
    lastUpdate = now;

    temperature = dht.readTemperature();

    fault = isnan(temperature) || temperature > 40;

    if (fault) {
      running = false;
    }

    if (running) {
      count++;
    }

    digitalWrite(LED_PIN, running ? HIGH : LOW);

    if (!isnan(temperature)) {
      mqtt.publish(tempTopic,
                   String(temperature, 1).c_str());
    }

    publishStatus();

    Serial.print("Temperature: ");
    Serial.println(temperature);

    Serial.print("Production Count: ");
    Serial.println(count);

    Serial.print("Machine Status: ");
    Serial.println(fault ? "FAULT" :
                   (running ? "RUN" : "STOP"));
  }

  mqtt.loop();
  delay(10);
}
```

#### NODE-RED FUNCTION PROGRAM

```javascript
const cmd = String(msg.payload).trim().toUpperCase();

if (!["START", "STOP", "RESET"].includes(cmd)) {
    return null;
}

msg.topic = "saveetha/exp14/b47k92/machine/cmd";
msg.payload = cmd;

return msg;
```


### RESULT
<img width="1920" height="1080" alt="Screenshot 2026-12-22 145544" src="https://github.com/user-attachments/assets/e05300dc-ba11-42fd-8d7a-67a1af7f5e26" />

<img width="1920" height="1080" alt="Screenshot 2026-12-22 150052" src="https://github.com/user-attachments/assets/dc9ff010-f5e0-4683-abba-2a72c3a65041" />

<img width="1920" height="1080" alt="Screenshot 2026-12-22 145525" src="https://github.com/user-attachments/assets/bd6ba89f-a207-48e6-9092-1e24bc33da30" />

<img width="1920" height="1080" alt="Screenshot 2026-12-22 145511" src="https://github.com/user-attachments/assets/1acb3978-8204-4cd8-8dc6-2267ae6fd0fc" />

The web-based Human-Machine Interface is designed using ESP32, MQTT and Node-RED to monitor machine temperature, production count and operating status, with remote START, STOP and RESET controls and automatic fault indication.
