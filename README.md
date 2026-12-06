# Smart Fire Detection & Temperature Monitoring System

An IoT-based early fire warning system using the ESP8266 NodeMCU. It monitors temperature and humidity, detects flames, sounds a local alarm, and sends live data and alerts to a smartphone through Blynk IoT.

## Components Used

| S.No | Component | Quantity | Purpose |
|---|---|---|---|
| 1 | ESP8266 NodeMCU | 1 | Main controller with built-in Wi-Fi |
| 2 | DHT11 Temperature & Humidity Sensor | 1 | Measures temperature and humidity |
| 3 | Flame Sensor Module | 1 | Detects flame (infrared light) |
| 4 | Buzzer | 1 | Audible alarm |
| 5 | LED | 1 | Visual alert indicator |
| 6 | Resistor (220 ohm) | 1 | Limits current through the LED |
| 7 | Breadboard | 1 | Platform for building the circuit |
| 8 | Jumper Wires | As required | Connections between components |
| 9 | USB Cable | 1 | Power and code upload |
| 10 | Smartphone with Blynk IoT app | 1 | Remote monitoring and notifications |

## Team ElectroNex

| S.No | Name | Roll No. |
|---|---|---|
| 1 | Aarna Vashist | 2601730401 |
| 2 | Saumyata Shree | 2601730370 |
| 3 | Monisha Shasmal | 2601730399 |
| 4 | Prachi Kumari | 2601730392 |
| 5 | Astha Bhatt | 2601730374 |
| 6 | Chaitanya Verma | 2601730362 |

## How It Works

1. **Sensing:** The DHT11 reads temperature and humidity, and the flame sensor checks for a flame.
2. **Decision:** The NodeMCU compares the temperature with a preset threshold and checks the flame sensor output.
3. **Local alert:** If a flame is detected or the temperature is too high, the buzzer and LED turn on.
4. **IoT update:** The NodeMCU sends temperature, humidity and flame status to the Blynk cloud over Wi-Fi, and they appear on the phone dashboard in real time.
5. **Notification:** Blynk sends an alert to the user's phone. When the condition clears, the buzzer and LED turn off and the system returns to normal.

## Software and Tools Used

| Software / Tool | Purpose |
|---|---|
| Arduino IDE | Writing and uploading the program |
| ESP8266 Board Package | Adds NodeMCU board support to the Arduino IDE |
| DHT Sensor Library | Reads data from the DHT11 sensor |
| Blynk Library | Connects the NodeMCU to the Blynk cloud |
| Blynk IoT (app and cloud) | Dashboard, live monitoring and notifications |
| Breadboard and jumper wires | Circuit assembly |
| GitHub | Version control and project hosting |
