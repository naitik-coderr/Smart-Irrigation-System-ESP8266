/*
 * Smart Irrigation System - ESP8266 (NodeMCU) + 16x2 I2C LCD (no-water demo build)
 * Inputs : capacitive soil moisture sensor, DHT22, OpenWeatherMap forecast, crop profile
 * Output : relay -> LED / small fan (fake pump), 16x2 I2C LCD, web dashboard, Blynk dashboard
 * Also    : rain sensor plate (2 legs) - stops/blocks watering while it is raining
 *
 * Blynk datastreams (create these in your Blynk template):
 *   V0 soil moisture % (Integer 0-100)   V1 temperature (Double)   V2 humidity (Double)
 *   V3 pump (Integer 0/1, Switch)        V4 mode (Integer 0/1, Switch: 1 = Auto, 0 = Manual)
 *   V5 rain sensor (Integer 0/1, optional - see SEND_RAIN_TO_BLYNK below)
 *
 * Libraries (Library Manager):
 *   "DHT sensor library" (Adafruit), "Adafruit Unified Sensor",
 *   "ArduinoJson" (v7.x), "LiquidCrystal I2C" (Frank de Brabander),
 *   "Blynk" (Volodymyr Shymanskyy)
 * Board package: "esp8266 by ESP8266 Community" (Boards Manager)
 *   Boards Manager URL: http://arduino.esp8266.com/stable/package_esp8266com_index.json
 * Board: "NodeMCU 1.0 (ESP-12E Module)"
 *
 * Wiring (NodeMCU labels):
 *   Soil sensor : VCC 3V3, GND, AOUT -> A0
 *   DHT22       : VCC 3V3, GND, DATA -> D5 (+10k resistor DATA to 3V3)
 *   LCD (I2C)   : VCC -> VIN (5V), GND, SDA -> D2, SCL -> D1
 *   Relay       : VCC -> VIN (5V), GND, IN -> D6
 *   Rain plate  : leg 1 -> D7, leg 2 -> GND (either way round). No other power wire needed.
 *   Fake pump   : 5V -> relay COM, relay NO -> 220 ohm -> LED (or fan +), LED/fan - -> GND
 */

// ---------- BLYNK SETTINGS (copy from Blynk Console > your device > Device Info) ----------
// These three lines must stay above every #include
#define BLYNK_TEMPLATE_ID   ""
#define BLYNK_TEMPLATE_NAME ""
#define BLYNK_AUTH_TOKEN    ""

#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>
#include <ESP8266HTTPClient.h>
#include <WiFiClient.h>
#include <BlynkSimpleEsp8266.h>
#include <ArduinoJson.h>
#include <DHT.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>


const char* WIFI_SSID = "";
const char* WIFI_PASS = "";
const char* OWM_KEY   = "YOUR_OPENWEATHERMAP_API_KEY";
const char* LAT       = "31.10";
const char* LON       = "77.17";

#define SEND_RAIN_TO_BLYNK true

#define DEMO_MODE true

// ---------- PINS ----------
#define SOIL_PIN   A0       
#define DHT_PIN    D5       
#define DHT_TYPE   DHT22
#define RELAY_PIN  D6       
#define RELAY_ON   LOW      
#define RELAY_OFF  HIGH
#define RAIN_PIN   D7       
#define RAIN_WET   LOW      
#define RAIN_EXTERNAL_PULLUP false
#define SDA_PIN    D2       
#define SCL_PIN    D1       

#define LCD_ADDR 0x27       
LiquidCrystal_I2C lcd(LCD_ADDR, 16, 2);

// ---------- SOIL SENSOR CALIBRATION ----------
int AIR_VALUE   = 780;
int WATER_VALUE = 330;

// ---------- CROP PROFILES ----------
struct Crop {
  const char* name;     
  int startBelow;       
  int stopAbove;        
};
Crop crops[] = {
  {"Wheat", 35, 55},    
  {"Rice",  70, 90}     
};
const int CROP_COUNT = sizeof(crops) / sizeof(crops[0]);
int cropIndex = 0;      

// ---------- SAFETY / TIMING ----------
const unsigned long SENSOR_INTERVAL   = 2000UL;          
const unsigned long FORECAST_INTERVAL = 30UL * 60000UL;    
const unsigned long LCD_PAGE_TIME     = 3000UL;            
const unsigned long MAX_PUMP_RUN      = 5UL * 60000UL;     
#if DEMO_MODE
const unsigned long MIN_REST          = 10000UL;           
#else
const unsigned long MIN_REST          = 10UL * 60000UL;    
#endif
const int   RAIN_SKIP_PERCENT = 60;     
const float HOT_TEMP          = 35.0;   

// ---------- STATE ----------
DHT dht(DHT_PIN, DHT_TYPE);
ESP8266WebServer server(80);

int   soilPercent = 0, soilRaw = 0;
float temperature = 0, humidity = 0;
int   rainChance  = 0;
bool  forecastOK  = false;
bool  rainNow     = false;   
bool  pumpOn      = false;
bool  autoMode    = true;
String lastReason = "Starting";
unsigned long pumpStart = 0, pumpStop = 0;
unsigned long lastSensor = 0, lastForecast = 0, lastPage = 0;
int lcdPage = 0;


void setPump(bool on, const String& reason) {
  pumpOn = on;
  digitalWrite(RELAY_PIN, on ? RELAY_ON : RELAY_OFF);
  lastReason = reason;
  if (on) pumpStart = millis(); else pumpStop = millis();
  Serial.printf("PUMP %s - %s\n", on ? "ON" : "OFF", reason.c_str());
}

int readSoilPercent() {
  long sum = 0;
  for (int i = 0; i < 10; i++) { sum += analogRead(SOIL_PIN); delay(5); }
  soilRaw = sum / 10;
  int pct = map(soilRaw, AIR_VALUE, WATER_VALUE, 0, 100);
  return constrain(pct, 0, 100);
}

void readSensors() {
  soilPercent = readSoilPercent();
  float t = dht.readTemperature();
  float h = dht.readHumidity();
  if (!isnan(t)) temperature = t;
  if (!isnan(h)) humidity = h;
  rainNow = (digitalRead(RAIN_PIN) == RAIN_WET);
}

void fetchForecast() {
  if (WiFi.status() != WL_CONNECTED) { forecastOK = false; return; }
  WiFiClient client;
  HTTPClient http;
  String url = String("http://api.openweathermap.org/data/2.5/forecast?lat=") + LAT +
               "&lon=" + LON + "&cnt=3&units=metric&appid=" + OWM_KEY;   // next 3 x 3 h slots
  http.begin(client, url);
  int code = http.GET();
  if (code == 200) {
    JsonDocument doc;
    if (!deserializeJson(doc, http.getString())) {
      float maxPop = 0;
      for (JsonObject item : doc["list"].as<JsonArray>()) {
        float pop = item["pop"] | 0.0;
        if (pop > maxPop) maxPop = pop;
      }
      rainChance = (int)(maxPop * 100);
      forecastOK = true;
      Serial.printf("Forecast: rain chance %d%%\n", rainChance);
    }
  } else {
    forecastOK = false;
    Serial.printf("Forecast error: %d\n", code);
  }
  http.end();
}

// ---------- BLYNK ----------
void sendToBlynk() {
  if (!Blynk.connected()) return;
  Blynk.virtualWrite(V0, soilPercent);
  Blynk.virtualWrite(V1, temperature);
  Blynk.virtualWrite(V2, humidity);
  Blynk.virtualWrite(V3, pumpOn ? 1 : 0);
  Blynk.virtualWrite(V4, autoMode ? 1 : 0);
#if SEND_RAIN_TO_BLYNK
  Blynk.virtualWrite(V5, rainNow ? 1 : 0);
#endif
}

BLYNK_CONNECTED() {                       
  sendToBlynk();
}

BLYNK_WRITE(V3) {                         
  bool want = param.asInt() == 1;
  if (autoMode) {                         
    Blynk.virtualWrite(V3, pumpOn ? 1 : 0);
    return;
  }
  setPump(want, "Manual control (Blynk)");
}

BLYNK_WRITE(V4) {                         
  autoMode = param.asInt() == 1;
}

// ---------- LCD ----------

void lcdLine(int row, const char* text) {
  char buf[17];
  snprintf(buf, sizeof(buf), "%-16s", text);
  lcd.setCursor(0, row);
  lcd.print(buf);
}

void drawLCD() {
  Crop& c = crops[cropIndex];
  char l1[24], l2[24];

  if (lcdPage == 0) {
    
    snprintf(l1, sizeof(l1), "%-6s Soil%3d%%", c.name, soilPercent);
    char rain[6];
    if (rainNow)         snprintf(rain, sizeof(rain), "NOW");
    else if (forecastOK) snprintf(rain, sizeof(rain), "%d%%", rainChance);
    else            snprintf(rain, sizeof(rain), "--");
    snprintf(l2, sizeof(l2), "Pump:%-3s R:%s", pumpOn ? "ON" : "OFF", rain);
  } else {
    // Page 2: temperature, humidity, mode, thresholds
    snprintf(l1, sizeof(l1), "T:%4.1fC H:%2.0f%%", temperature, humidity);
    snprintf(l2, sizeof(l2), "%s S<%d E>%d", autoMode ? "AUTO" : "MANUAL", c.startBelow, c.stopAbove);
  }
  lcdLine(0, l1);
  lcdLine(1, l2);
}

// ---------- IRRIGATION LOGIC ----------
void controlLogic() {
  if (!autoMode) return;
  Crop& c = crops[cropIndex];
  int startBelow = c.startBelow;
  if (temperature > HOT_TEMP) startBelow += 5;

  if (pumpOn) {
    if (rainNow)                                  setPump(false, "Rain detected by sensor");
    else if (soilPercent >= c.stopAbove)          setPump(false, "Target moisture reached");
    else if (millis() - pumpStart > MAX_PUMP_RUN) setPump(false, "Max run time (safety)");
    else if (forecastOK && rainChance >= 90)      setPump(false, "Heavy rain expected");
    return;
  }

  if (soilPercent < startBelow) {
    if (rainNow) { lastReason = "Soil dry but raining now - skipping"; return; }
    if (pumpStop != 0 && millis() - pumpStop < MIN_REST) { lastReason = "Soil dry, resting between cycles"; return; }
    if (forecastOK && rainChance >= RAIN_SKIP_PERCENT)   { lastReason = "Soil dry but rain expected - skipping"; return; }
    setPump(true, "Soil below threshold for " + String(c.name));
  } else {
    lastReason = "Soil moisture OK";
  }
}

// ---------- WEB DASHBOARD ----------
String page() {
  Crop& c = crops[cropIndex];
  String h = "<!DOCTYPE html><html><head><meta name='viewport' content='width=device-width,initial-scale=1'>"
             "<meta http-equiv='refresh' content='5'><title>Smart Irrigation</title>"
             "<style>body{font-family:sans-serif;max-width:420px;margin:20px auto;padding:0 12px}"
             ".card{border:1px solid #ccc;border-radius:10px;padding:12px;margin:10px 0}"
             "a.b{display:inline-block;margin:3px;padding:6px 10px;border:1px solid #888;border-radius:6px;text-decoration:none}"
             "</style></head><body><h2>Smart Irrigation</h2>";
  h += "<div class='card'><b>Crop:</b> " + String(c.name) + " (water below " + c.startBelow + "%, stop at " + c.stopAbove + "%)</div>";
  h += "<div class='card'>Soil moisture: <b>" + String(soilPercent) + "%</b> (raw " + String(soilRaw) + ")<br>Temperature: " +
       String(temperature, 1) + " &deg;C<br>Humidity: " + String(humidity, 0) + "%<br>Rain sensor: <b>" + String(rainNow ? "Raining" : "Dry") + "</b><br>Rain chance (9h): " +
       (forecastOK ? String(rainChance) + "%" : String("n/a")) + "</div>";
  h += "<div class='card'>Pump: <b>" + String(pumpOn ? "ON" : "OFF") + "</b> | Mode: <b>" + (autoMode ? "AUTO" : "MANUAL") +
       "</b><br><small>" + lastReason + "</small><br>"
       "<a class='b' href='/mode?auto=1'>Auto</a><a class='b' href='/mode?auto=0'>Manual</a>"
       "<a class='b' href='/pump?on=1'>Pump ON</a><a class='b' href='/pump?on=0'>Pump OFF</a></div>";
  h += "<div class='card'>Select crop:<br>";
  for (int i = 0; i < CROP_COUNT; i++) h += "<a class='b' href='/crop?id=" + String(i) + "'>" + crops[i].name + "</a>";
  h += "</div></body></html>";
  return h;
}

void redirectHome() { server.sendHeader("Location", "/"); server.send(302); }

void setupServer() {
  server.on("/", []() { server.send(200, "text/html", page()); });
  server.on("/crop", []() {
    int id = server.arg("id").toInt();
    if (id >= 0 && id < CROP_COUNT) cropIndex = id;
    redirectHome();
  });
  server.on("/mode", []() { autoMode = server.arg("auto") == "1"; redirectHome(); });
  server.on("/pump", []() {
    if (!autoMode) setPump(server.arg("on") == "1", "Manual control");
    redirectHome();
  });
  server.begin();
}

// ---------- SETUP / LOOP ----------
void setup() {
  Serial.begin(115200);
  digitalWrite(RELAY_PIN, RELAY_OFF);  
  pinMode(RELAY_PIN, OUTPUT);
#if RAIN_EXTERNAL_PULLUP
  pinMode(RAIN_PIN, INPUT);
#else
  pinMode(RAIN_PIN, INPUT_PULLUP);
#endif
  dht.begin();

  Wire.begin(SDA_PIN, SCL_PIN);
  lcd.init();
  lcd.backlight();
  lcdLine(0, "Smart Irrigation");
  lcdLine(1, "Connecting WiFi");

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Connecting WiFi");
  unsigned long t0 = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - t0 < 20000) { delay(500); Serial.print("."); }
  Serial.println();

  if (WiFi.status() == WL_CONNECTED) {
    String ip = WiFi.localIP().toString();
    Serial.println("Dashboard: http://" + ip);
    lcdLine(0, "WiFi connected");
    lcdLine(1, ip.c_str());
    delay(3000);                       
  } else {
    lcdLine(0, "WiFi failed");
    lcdLine(1, "Running offline");
    delay(2000);
  }

  setupServer();
  Blynk.config(BLYNK_AUTH_TOKEN);       
  readSensors();
  fetchForecast();
  drawLCD();
}

void loop() {
  server.handleClient();
  Blynk.run();

  if (millis() - lastSensor >= SENSOR_INTERVAL) {
    lastSensor = millis();
    readSensors();
    controlLogic();
    drawLCD();
    sendToBlynk();
    Serial.printf("Soil raw %d (%d%%) | %.1fC | %.0f%% RH | Rain %d%% | Pump %s\n",
                  soilRaw, soilPercent, temperature, humidity, rainChance, pumpOn ? "ON" : "OFF");
  }

  if (millis() - lastPage >= LCD_PAGE_TIME) {
    lastPage = millis();
    lcdPage = (lcdPage + 1) % 2;
    drawLCD();
  }

  if (millis() - lastForecast >= FORECAST_INTERVAL) {
    lastForecast = millis();
    fetchForecast();
  }
}
