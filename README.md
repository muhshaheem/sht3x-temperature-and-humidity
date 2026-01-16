#include <Wire.h>
#include <Adafruit_SHT31.h>

Adafruit_SHT31 sht31 = Adafruit_SHT31();

void setup() {
  Serial.begin(115200);
  while (!Serial);

  Serial.println("SHT3x Temperature & Humidity Test");

  if (!sht31.begin(0x44)) {  // Change to 0x45 if needed
    Serial.println("Could not find SHT3x sensor!");
    while (1);
  }

  Serial.println("SHT3x initialized successfully");
}

void loop() {
  float temperature = sht31.readTemperature();
  float humidity = sht31.readHumidity();

  if (!isnan(temperature) && !isnan(humidity)) {
    Serial.print("Temperature: ");
    Serial.print(temperature);
    Serial.println(" °C");

    Serial.print("Humidity: ");
    Serial.print(humidity);
    Serial.println(" %RH");
  } else {
    Serial.println("Failed to read from SHT3x sensor!");
  }

  Serial.println("--------------------------");
  delay(2000);
}
