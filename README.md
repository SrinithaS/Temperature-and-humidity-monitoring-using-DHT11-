# DHT11 Temperature and Humidity Monitoring

## Aim
To interface a DHT11 sensor with Arduino/ESP32 and display temperature and humidity values.

## Learning Objectives
- Understand sensor data acquisition.
- Read temperature and relative humidity.
- Apply a threshold for high-temperature indication.

## Required Components
- Arduino Uno or ESP32
- DHT11 Module
- 10kΩ Pull-up Resistor (if required by bare sensor)
- LED
- Buzzer (optional)
- Breadboard

## Theory
DHT11 is a digital temperature/humidity sensor that sends measured values through a digital communication sequence. It is convenient for teaching data acquisition but is comparatively slow and should not be polled excessively.

The same experiment can be extended to DHT22 for a wider measurement range.

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
|---|---|---|
| VCC | DHT11 VCC → 3.3V or 5V according to module/sensor specification | Power |
| DATA | DHT11 DATA → Arduino D7 / ESP32 GPIO 18 | Digital signal |
| GND | DHT11 GND → GND | Common reference |
| Alarm LED | D8 → Resistor → LED → GND | High-temperature indication |

## Procedure
1. Install the DHT sensor library supported by the lab environment.
2. Wire the DHT11 and LED.
3. Upload the program.
4. Open Serial Monitor at 115200 baud.
5. Verify stable readings.
6. Change the temperature threshold and observe the alarm output.

## Program / Logic

```cpp
#include <DHT.h>

#define DHTPIN 18
#define DHTTYPE DHT22
#define LED_PIN 19
#define TEMP_LIMIT 30.0

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  dht.begin();
}

void loop() {
  float h = dht.readHumidity();
  float t = dht.readTemperature();

  if (isnan(h) || isnan(t)) {
    Serial.println("Sensor read failed");
    delay(2000);
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.println(" C");

  Serial.print("Humidity: ");
  Serial.print(h);
  Serial.println(" %");

  digitalWrite(LED_PIN, t >= TEMP_LIMIT ? HIGH : LOW);

  delay(2500);
}
```

## Expected Output
- Temperature and humidity appear in Serial Monitor.
- LED turns ON when temperature is at or above the programmed limit.
## Output
- Setup
  <img width="936" height="767" alt="04f42535-f80d-42ea-aa3c-30e7c9393c0b" src="https://github.com/user-attachments/assets/40929eb1-6c67-42f9-92bb-760e2d24aa57" />

- Output
  <img width="1563" height="817" alt="Screenshot 2026-12-09 085842" src="https://github.com/user-attachments/assets/837b7f5e-8e74-4eb5-abfd-771dad140cb0" />



## Result
The DHT11 values are acquired successfully and the threshold alarm responds correctly.
