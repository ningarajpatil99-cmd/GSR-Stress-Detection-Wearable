# GSR-Stress-Detection-Wearable

#include <Wire.h>
#include <WiFi.h>
#include <HTTPClient.h>
#include <WiFiClientSecure.h>

#include <Adafruit_MLX90614.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#include "MAX30105.h"
#include "heartRate.h"

#include <ThingSpeak.h>
#include <UniversalTelegramBot.h>

// ------------ PIN CONFIGURATION ------------

#define GSR_PIN 34

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1

// ------------ WIFI DETAILS ------------

const char* WIFI_SSID = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

// ------------ THINGSPEAK DETAILS ------------

unsigned long channelID = 1234567;
const char* writeAPIKey = "YOUR_WRITE_API_KEY";

// ------------ TELEGRAM DETAILS ------------

#define ENABLE_TELEGRAM false

const char* BOT_TOKEN = "YOUR_BOT_TOKEN";
const char* CHAT_ID = "YOUR_CHAT_ID";

WiFiClient thingspeakClient;
WiFiClientSecure telegramClient;
UniversalTelegramBot bot(BOT_TOKEN, telegramClient);

// ------------ SENSOR OBJECTS ------------

MAX30105 particleSensor;
Adafruit_MLX90614 mlx = Adafruit_MLX90614();

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  OLED_RESET
);

// ------------ VARIABLES ------------

float bodyTemperature = 0;
float heartRate = 0;

int gsrValue = 0;
int gsrBaseline = 0;
int gsrDifference = 0;

bool max30105Ready = false;
bool mlxReady = false;

String stressStatus = "Starting";

const int HR_WARNING = 100;
const int HR_HIGH = 120;

const int GSR_WARNING = 100;
const int GSR_HIGH = 250;

unsigned long lastCloudUpdate = 0;
unsigned long lastDisplayUpdate = 0;
unsigned long lastAlertTime = 0;

const unsigned long CLOUD_INTERVAL = 20000;
const unsigned long DISPLAY_INTERVAL = 1000;
const unsigned long ALERT_INTERVAL = 60000;

// ------------ HEART RATE VARIABLES ------------

const byte RATE_SIZE = 4;
byte rates[RATE_SIZE];
byte rateSpot = 0;

long lastBeat = 0;
float beatsPerMinute = 0;
int beatAvg = 0;

// ------------ GSR CALIBRATION ------------

void calibrateGSR() {

  Serial.println("GSR calibration started...");
  Serial.println("Keep your fingers relaxed.");

  long total = 0;

  for (int i = 0; i < 100; i++) {
    total += analogRead(GSR_PIN);
    delay(100);
  }

  gsrBaseline = total / 100;

  Serial.print("GSR Baseline: ");
  Serial.println(gsrBaseline);
}

// ------------ WIFI CONNECTION ------------

void connectWiFi() {

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.print("Connecting to WiFi");

  unsigned long startTime = millis();

  while (WiFi.status() != WL_CONNECTED &&
         millis() - startTime < 20000) {

    delay(500);
    Serial.print(".");
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\nWiFi Connected!");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("\nWiFi connection failed.");
  }
}

// ------------ HEART RATE READING ------------

void readHeartRate() {

  if (!max30105Ready) return;

  long irValue = particleSensor.getIR();

  // Check whether a finger is detected
  if (irValue > 50000) {

    if (checkForBeat(irValue)) {

      long delta = millis() - lastBeat;
      lastBeat = millis();

      beatsPerMinute = 60.0 / (delta / 1000.0);

      if (beatsPerMinute > 40 &&
          beatsPerMinute < 200) {

        rates[rateSpot++] = (byte)beatsPerMinute;
        rateSpot %= RATE_SIZE;

        int sum = 0;

        for (byte i = 0; i < RATE_SIZE; i++) {
          sum += rates[i];
        }

        beatAvg = sum / RATE_SIZE;
        heartRate = beatAvg;
      }
    }

  } else {
    heartRate = 0;
    beatAvg = 0;
  }
}

// ------------ GSR READING ------------

void readGSR() {

  gsrValue = analogRead(GSR_PIN);

  gsrDifference = abs(gsrValue - gsrBaseline);
}

// ------------ TEMPERATURE READING ------------

void readTemperature() {

  if (!mlxReady) return;

  bodyTemperature = mlx.readObjectTempC();

  if (isnan(bodyTemperature)) {
    bodyTemperature = 0;
  }
}

// ------------ STRESS CLASSIFICATION ------------

void classifyStress() {

  bool gsrWarning = gsrDifference >= GSR_WARNING;
  bool gsrHigh = gsrDifference >= GSR_HIGH;

  bool hrWarning = heartRate >= HR_WARNING;
  bool hrHigh = heartRate >= HR_HIGH;

  if (gsrHigh || hrHigh) {

    stressStatus = "High Stress";

  } else if (gsrWarning || hrWarning) {

    stressStatus = "Stress";

  } else {

    stressStatus = "Normal";
  }
}

// ------------ OLED DISPLAY ------------

void updateDisplay() {

  display.clearDisplay();

  display.setTextColor(SSD1306_WHITE);

  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println("GSR STRESS MONITOR");

  display.drawLine(0, 11, 127, 11, SSD1306_WHITE);

  display.setCursor(0, 17);
  display.print("HR: ");

  if (heartRate > 0) {
    display.print(heartRate, 0);
    display.println(" BPM");
  } else {
    display.println("-- BPM");
  }

  display.setCursor(0, 29);
  display.print("GSR: ");
  display.println(gsrValue);

  display.setCursor(0, 41);
  display.print("Temp: ");
  display.print(bodyTemperature, 1);
  display.println(" C");

  display.setCursor(0, 54);
  display.print("Status: ");
  display.println(stressStatus);

  display.display();
}

// ------------ SERIAL MONITOR ------------

void printReadings() {

  Serial.println("--------------------------");

  Serial.print("GSR Value: ");
  Serial.println(gsrValue);

  Serial.print("GSR Difference: ");
  Serial.println(gsrDifference);

  Serial.print("Heart Rate: ");
  Serial.println(heartRate);

  Serial.print("Temperature: ");
  Serial.println(bodyTemperature);

  Serial.print("Stress Status: ");
  Serial.println(stressStatus);

  Serial.println("--------------------------");
}

// ------------ THINGSPEAK CLOUD ------------

void uploadThingSpeak() {

  if (WiFi.status() != WL_CONNECTED) return;

  ThingSpeak.setField(1, gsrValue);
  ThingSpeak.setField(2, heartRate);
  ThingSpeak.setField(3, bodyTemperature);
  ThingSpeak.setField(4, gsrDifference);

  ThingSpeak.setStatus(stressStatus);

  int response = ThingSpeak.writeFields(
    channelID,
    writeAPIKey
  );

  if (response == 200) {
    Serial.println("ThingSpeak upload successful.");
  } else {
    Serial.print("ThingSpeak error: ");
    Serial.println(response);
  }
}

// ------------ TELEGRAM ALERT ------------

void sendTelegramAlert() {

  if (!ENABLE_TELEGRAM) return;

  if (WiFi.status() != WL_CONNECTED) return;

  if (millis() - lastAlertTime < ALERT_INTERVAL) return;

  if (stressStatus == "High Stress") {

    String message =
      "GSR Wearable Alert\n"
      "Status: High Stress\n"
      "Heart Rate: " + String(heartRate, 0) +
      " BPM\nTemperature: " +
      String(bodyTemperature, 1) + " C";

    bot.sendMessage(CHAT_ID, message, "");

    lastAlertTime = millis();
  }
}

// ------------ SETUP ------------

void setup() {

  Serial.begin(115200);

  Wire.begin(21, 22);

  analogReadResolution(12);

  pinMode(GSR_PIN, INPUT);

  // OLED initialization

  if (!display.begin(
        SSD1306_SWITCHCAPVCC,
        0x3C)) {

    Serial.println("OLED initialization failed.");
  } else {

    display.clearDisplay();
    display.setTextColor(SSD1306_WHITE);
    display.setCursor(0, 20);
    display.println("GSR SYSTEM STARTING");
    display.display();
  }

  // MLX90614 initialization

  mlxReady = mlx.begin();

  if (mlxReady) {
    Serial.println("MLX90614 detected.");
  } else {
    Serial.println("MLX90614 not detected.");
  }

  // MAX30105 initialization

  max30105Ready = particleSensor.begin(
    Wire,
    I2C_SPEED_FAST
  );

  if (max30105Ready) {

    Serial.println("MAX30105 detected.");

    particleSensor.setup();

    particleSensor.setPulseAmplitudeRed(0x0A);
    particleSensor.setPulseAmplitudeGreen(0);
  } else {

    Serial.println("MAX30105 not detected.");
  }

  // Connect WiFi

  connectWiFi();

  ThingSpeak.begin(thingspeakClient);

  if (ENABLE_TELEGRAM) {
    telegramClient.setInsecure();
  }

  // Calibrate GSR

  calibrateGSR();

  Serial.println("GSR Stress Monitoring Started!");
}

// ------------ MAIN LOOP ------------

void loop() {

  readGSR();

  readHeartRate();

  readTemperature();

  classifyStress();

  printReadings();

  // Update OLED every second

  if (millis() - lastDisplayUpdate >= DISPLAY_INTERVAL) {

    updateDisplay();

    lastDisplayUpdate = millis();
  }

  // Upload data every 20 seconds

  if (millis() - lastCloudUpdate >= CLOUD_INTERVAL) {

    uploadThingSpeak();

    lastCloudUpdate = millis();
  }

  // Telegram alert

  sendTelegramAlert();

  delay(20);
}
