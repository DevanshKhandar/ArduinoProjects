# Arduino & Embedded IoT Hardware Sketches

A collection of **11 foundational Embedded C/C++ hardware prototypes** interfacing environmental sensors, relays, servos, and Wi-Fi/Bluetooth modules—developed alongside hands-on robotics and IoT workshop modules delivered to 300+ students.

---

## Included Sketches

| Sketch | Sensors / Modules | Functionality |
| :--- | :--- | :--- |
| `WiFi_controlled_Servo_Motor.ino` | Wi-Fi MCU + PWM Servo | Wireless angular actuation over local Wi-Fi |
| `Home_automation_using_WiFi.ino` | Wi-Fi MCU + Relay Module | Browser/network-triggered appliance switching |
| `Home_automation_using_arduino_and_HC-05.ino` | Arduino + HC-05 Bluetooth | Serial Bluetooth relay control from mobile terminal |
| `Automatic_hand_sanitizer_machine.ino` | Ultrasonic / Proximity + Servo/Pump | Contactless proximity-triggered dispensing |
| `Gas_detection_using_MQsensor.ino` | MQ-Series Gas Sensor + Buzzer | Analog threshold gas-leak alarm |
| `Motion_detection_using_PIRsensor.ino` | HC-SR501 PIR Sensor | Digital Pyroelectric IR motion-triggered alert |
| `Temperature_and_Humidity.ino` | DHT11 / DHT22 Sensor | Real-time ambient temperature & relative humidity serial monitor |
| `Soil_moisture_sensor.ino` | Capacitive/Resistive Soil Probe | Automated irrigation threshold monitoring |
| `Rain_detector_using_RainSensor.ino` | Raindrop Sensor Board | Precipitation detection and trigger logic |
| `LED_control_using_Arduino_and_LDRsensor.ino` | Photoresistor (LDR) | Ambient-light-dependent automatic lighting control |
| `Sound_detector_using_SoundSensor.ino` | Electret Microphone Module | Acoustic clap/threshold event detection |

---

## Getting Started

1. Open any `.ino` file in **Arduino IDE** or **PlatformIO**.
2. Select your target board (`Arduino Uno` or `ESP8266`/`ESP32` for Wi-Fi sketches) and serial COM port.
3. Verify pin assignments at the top of the sketch to match your breadboard/PCB wiring, then click **Upload**.

---

## Author

**Devansh Khandar**  
B.Tech in Electronics & Telecommunication (Honors in AI/ML), DJ Sanghvi College of Engineering  
[Portfolio](https://devanshkhandar-portfolio.vercel.app/) | [LinkedIn](https://www.linkedin.com/in/devansh-khandar-9573a521a/)
