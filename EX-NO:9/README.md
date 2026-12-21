# EXPERIMENT NO. 13

## NODE-RED INTEGRATION WITH MQTT

### AIM

To build a Node-RED flow that receives MQTT data from an ESP32 microcontroller, processes the received data and displays real-time sensor values on a web-based dashboard.

### COMPONENTS REQUIRED

1. ESP32 Development Board
2. DHT22 Temperature and Humidity Sensor
3. LED
4. 220Ω Resistor
5. Connecting Wires

### SOFTWARE REQUIRED

- Wokwi Simulator
- Node.js
- Node-RED
- HiveMQ Public MQTT Broker
- FlowFuse Dashboard
- MQTT Explorer (Optional)

### THEORY

Node-RED is a flow-based programming tool used for connecting hardware devices, software applications and online services. It provides a graphical programming environment where different nodes are connected to perform specific operations.

MQTT (Message Queuing Telemetry Transport) is a lightweight communication protocol commonly used in Internet of Things (IoT) applications. It enables communication between devices using a publish/subscribe messaging model.

The ESP32 collects temperature and humidity values from the DHT22 sensor and publishes these values to the MQTT broker. Node-RED subscribes to the corresponding MQTT topics and receives the sensor data.

The received data is processed using Function nodes and displayed on a web-based dashboard using gauges and charts. The Debug node is used to verify the received sensor values.

A threshold temperature of 30°C is defined in the program. When the temperature exceeds this threshold, a warning message is displayed on the dashboard. The LED can also be controlled remotely using a dashboard switch.

### PIN CONFIGURATION

| DHT22 Sensor | ESP32         |
| ------------ | ------------- |
| VCC          | 3V3           |
| SDA          | GPIO 18       |
| NC           | Not Connected |
| GND          | GND           |

| Other Components                    | ESP32  |
| ----------------------------------- | ------ |
| LED Anode (+) through 220Ω resistor | GPIO 2 |
| LED Cathode (-)                     | GND    |

### MQTT CONFIGURATION

| Parameter         | Configuration                      |
| ----------------- | ---------------------------------- |
| MQTT Broker       | broker.hivemq.com                  |
| Port Number       | 1883                               |
| QoS               | 0                                  |
| Temperature Topic | saveetha/exp12/b47k92/temperature  |
| Humidity Topic    | saveetha/exp12/b47k92/humidity     |
| LED Control Topic | saveetha/exp12/b47k92/led/cmd      |

### PROCEDURE

1. Open the ESP32 MQTT project developed in Experiment 12 using Wokwi.
2. Start the simulation and establish the MQTT broker connection.
3. Install Node.js and Node-RED on the computer.
4. Start Node-RED and open the editor in a web browser.
5. Install the FlowFuse Dashboard package.
6. Add MQTT Input nodes for temperature and humidity monitoring.
7. Configure the MQTT broker address and port number.
8. Enter the respective temperature and humidity subscription topics.
9. Add Function nodes to process the received sensor values.
10. Connect Debug nodes to verify the received data.
11. Add Gauge and Chart nodes to display the sensor values.
12. Connect the temperature processing node to the alarm Function node and Text widget.
13. Add a dashboard switch for controlling the LED.
14. Connect the switch to the LED control Function node and MQTT Output node.
15. Click the Deploy button to activate the flow.
16. Open the Node-RED dashboard.
17. Change the temperature and humidity values in the Wokwi simulation.
18. Observe the corresponding changes in the dashboard.
19. Verify the temperature alarm and LED operation.

### PROGRAM

The ESP32 MQTT program developed in Experiment 12 is reused for sensor data transmission. The following JavaScript programs are entered into the respective Function nodes in Node-RED.

**1. Temperature Monitoring**

```javascript
let temperature = Number(msg.payload);

if (!Number.isFinite(temperature)) {
  return null;
}

msg.payload = temperature;
msg.topic = "Temperature";
msg.timestamp = new Date().toISOString();

return msg;
```

**2. Humidity Monitoring**

```javascript
let humidity = Number(msg.payload);

if (!Number.isFinite(humidity)) {
  return null;
}

msg.payload = humidity;
msg.topic = "Humidity";
msg.timestamp = new Date().toISOString();

return msg;
```

**3. Temperature Alarm Indication**

```javascript
let temperature = Number(msg.payload);

if (temperature > 30) {
  msg.payload = "HIGH TEMPERATURE";
} else {
  msg.payload = "NORMAL TEMPERATURE";
}

return msg;
```

**4. LED Control**

```javascript
if (msg.payload === true) {
  msg.payload = "ON";
} else {
  msg.payload = "OFF";
}

msg.topic = "saveetha/exp12/b47k92/led/cmd";

return msg;
```



### RESULT
<img width="1920" height="1080" alt="Screenshot 2026-12-21 172404" src="https://github.com/user-attachments/assets/95dd6231-4c26-40e3-8186-b69caa9511b9" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/44b42fa2-3ee3-4514-a6bd-b6f790f8427b" />

<img width="1920" height="1080" alt="Screenshot 2026-12-21 174727" src="https://github.com/user-attachments/assets/efd6d747-251c-4741-893f-ac55aa5fec5c" />



Thus, the integration of Node-RED with MQTT enables real-time monitoring and graphical representation of temperature and humidity values using a web-based dashboard, along with temperature alarm indication and remote LED control.
