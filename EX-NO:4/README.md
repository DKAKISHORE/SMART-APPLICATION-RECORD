# EXPERIMENT NO. 4
# ULTRASONIC DISTANCE AND PROXIMITY/OBJECT DETECTION

### AIM
To measure distance using an HC-SR04 ultrasonic sensor and use a threshold for object detection using ESP32.

### COMPONENTS REQUIRED
1. ESP32 Development Board
2. HC-SR04 Ultrasonic Sensor
3. LED
4. 220 Ω Resistor
5. Jumper Wires

### SOFTWARE REQUIRED
1. Wokwi Simulator
2. Arduino IDE

### THEORY
An ultrasonic sensor is used to measure the distance between the sensor and an object. It works by transmitting ultrasonic waves and receiving the reflected waves from the object.

The HC-SR04 sensor consists of a transmitter and a receiver. The transmitter sends ultrasonic waves, and the receiver detects the reflected waves.

The distance is calculated by measuring the time taken by the ultrasonic waves to travel to the object and return to the sensor.

**Distance Formula:**

Distance = (Time × Speed of Sound) / 2

The speed of sound in air is approximately 0.0343 cm/µs.

The ESP32 receives the echo signal and calculates the distance. When an object is detected within the predefined threshold of 20 cm, the LED turns ON. Otherwise, the LED remains OFF.

### CIRCUIT CONNECTIONS

| COMPONENT PIN | ESP32 CONNECTION |
|---|---|
| HC-SR04 VCC | VIN / 5V |
| HC-SR04 GND | GND |
| HC-SR04 TRIG | GPIO 5 |
| HC-SR04 ECHO | GPIO 18 |
| LED Anode (+) | GPIO 19 through 220 Ω resistor |
| LED Cathode (-) | GND |

### PROCEDURE
1. Connect the HC-SR04 ultrasonic sensor to the ESP32.
2. Connect the LED to the ESP32 through a 220 Ω resistor.
3. Generate a 10-microsecond trigger pulse from the ESP32.
4. Measure the echo signal duration using the `pulseIn()` function.
5. Calculate the distance using the measured time.
6. Set an object detection threshold of 20 cm.
7. Move an object towards and away from the sensor.
8. Observe the distance readings and LED response in the Serial Monitor.

### PROGRAM

```cpp
const int TRIG_PIN = 5;
const int ECHO_PIN = 18;
const int LED_PIN = 19;

const float THRESHOLD_CM = 20.0;

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);

  Serial.begin(115200);
}

void loop() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration > 0) {
    float distance = (duration * 0.0343) / 2.0;

    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

    if (distance <= THRESHOLD_CM) {
      digitalWrite(LED_PIN, HIGH);
      Serial.println("Object Detected");
    } else {
      digitalWrite(LED_PIN, LOW);
      Serial.println("No Object Detected");
    }
  } else {
    digitalWrite(LED_PIN, LOW);
    Serial.println("No Echo Received");
  }

  delay(500);
}
```




### RESULT
<img width="1920" height="1080" alt="Screenshot 2026-12-17 214506" src="https://github.com/user-attachments/assets/662e538f-ec87-44c0-9708-528245a80207" />


The distance was successfully measured using the HC-SR04 ultrasonic sensor, and object detection was implemented using a threshold-based LED indication with ESP32.
