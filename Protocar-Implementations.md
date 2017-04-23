[< back](https://github.com/Event-Riddle/MenuCard/wiki)

1. [Main-Unit (Arduino Mega 2560)](#main-unit)
2. [RPM-Unit (Arduino Uno)](#rpm-unit)
3. [Triggering-Unit (Arduino Uno)](#triggering-unit)
4. [IoT-Client (RPi Device A)](#iot-client)
5. [Stabilization-Unit (RPi Device B)](#stabilization-unit)

# Main Unit 
(on Arduino Mega 2560)

### protocar/main_unit_v3_final.ino

This sketch was also tested on arduino uno v3 clone. The data-read-rate und processing-rate was not efficient enough. The serial-commucation at 57600 baud results information-gaps in messages => RPi Device A received fragments and throws exceptions. The Phyton-code waits for a key-value-pair to parsed it into python-dictionary-datatype (ast).

```
//Main-Measurement-Unit V3
//by Oeznur Oener (2017-04-17)
String date = "2017-04-17";
String mkName = "Protocar Series 2  Mk.I";

//###########################################################################################################
//  Library-Including-Section
//###########################################################################################################
#include <Adafruit_GFX.h>    // Core graphics library
#include <Adafruit_TFTLCD.h> // Hardware-specific library
#include <DallasTemperature.h> //for B18D20-Temp-Chip
#include <OneWire.h> //for B18D20-Temp-Chip
#include <SimpleDHT.h> //for DHT-Temp and Humidity-Sensor
#include <TimedAction.h> //use if you want approach Software-Multithreading
#include <Wire.h> //Accelerator
#define accel_module (0x53) //Accelerator-Modul
#define LCD_CS A3 // Chip Select goes to Analog 3
#define LCD_CD A2 // Also named: LCD_RS Command/Data goes to Analog 2
#define LCD_WR A1 // LCD Write goes to Analog 1
#define LCD_RD A0 // LCD Read goes to Analog 0
#define LCD_RESET A4 // Can alternately just connect to Arduino's reset pin
#define ONE_WIRE_BUS 22 //TempSensor1 Pin
#define ONE_WIRE_BUS2 23 //TempSensor1 Pin
#define DHT A14 // DHT Pin
// Assign human-readable names to some common 16-bit color values
#define BLACK   0x0000
#define BLUE    0x001F
#define RED     0xF800
#define GREEN   0x07E0
#define CYAN    0x07FF
#define MAGENTA 0xF81F
#define YELLOW  0xFFE0
#define WHITE   0xFFFF
#define IBM_GREY 0x8493
#define IBM_GREEN 0x0530
#define IBM_BLUE 0x04F9

//###########################################################################################################
//  DeclarationAndInitialization-Section
//###########################################################################################################
OneWire oneWire(ONE_WIRE_BUS);
OneWire oneWire2(ONE_WIRE_BUS2);
DallasTemperature sensors(&oneWire);
DallasTemperature sensors2(&oneWire2);
SimpleDHT11 dht11;
Adafruit_TFTLCD tft(LCD_CS, LCD_CD, LCD_WR, LCD_RD, LCD_RESET);
//Init-Parameters of Accelerometer
byte values[6] ;
char output[512];
int xyzregister = 0x32;
int x, y, z;
//Positioncorrection for Accelerometer
int xCorrect = 11;
int yCorrect = -16;
int zCorrect = -272;
int tolerance = 1;//if needed
//Global-Variables
int sendSpeed = 75; //Comm-Delay
int counter = 0;
int counterComp = 0;
int pressMax = 511;
int start = millis() / 1000;
int startPosX = 40;
int startPosY = 20;
float sen;
float sen2;
float sen3;
float sen4;
int gx;
int gy;
int gz;
byte temperature = 0;
byte humidity = 0;
byte data[40] = {0};
//String bufferPrint; //obsolete
String bufferPrint[20]; //obsolete

String msgName = "\"name\"";
String msgValue = "\"value\"";
String msgUnit = "\"unit\"";
String msgComma = " , ";
String msgColon = ":";
String msgQuota = "\"";
String msgEngTemp = "\"filter-engTemp\"";
String msgIrTemp = "\"filter-irTemp\"";
String msgEcuTemp = "\"filter-ecuTemp\"";
String msgHum = "\"filter-humidity\"";
String msgXPos = "\"filter-xPos\"";
String msgYPos = "\"filter-yPos\"";
String msgZPos = "\"filter-zPos\"";
String msgTempUnit = "\"Celsius\"";
String msgPosUnit = "\"Vector\"";
String msgHumUnit = "\"Percent\"";

//###########################################################################################################
//  State-Section (Enums)
//###########################################################################################################
enum BaseState {OFF, ON};
BaseState airlock = OFF;
BaseState compressor = OFF;
BaseState fan = OFF;

//###########################################################################################################
//  UI-Section
//###########################################################################################################
void initTFT() {
  mon(F("LOG: TFT LCD test"));
  // Start up the library
#ifdef USE_ADAFRUIT_SHIELD_PINOUT
  mon(F("LOG: Using Adafruit 2.4\" TFT Arduino Shield Pinout"));
#else
  mon(F("LOG: Using Adafruit 2.4\" TFT Breakout Board Pinout"));
#endif
  mon("LOG: TFT size is " + String(tft.width()) + "x" + String(tft.height()));
  tft.reset();
  uint16_t identifier = tft.readID();
  if (identifier == 0x9325) {
    mon(F("LOG: Found ILI9325 LCD driver"));
  } else if (identifier == 0x9328) {
    mon(F("LOG: Found ILI9328 LCD driver"));
  } else if (identifier == 0x4535) {
    mon(F("LOG: Found LGDP4535 LCD driver"));
  } else if (identifier == 0x7575) {
    mon(F("LOG: Found HX8347G LCD driver"));
  } else if (identifier == 0x9341) {
    mon(F("LOG: Found ILI9341 LCD driver"));
  } else if (identifier == 0x8357) {
    mon(F("LOG: Found HX8357D LCD driver"));
  } else if (identifier == 0x0101)
  {
    identifier = 0x9341;
    mon(F("LOG: Found 0x9341 LCD driver"));
  }
  else if (identifier == 0x1111)
  {
    identifier = 0x9328;
    mon(F("LOG: Found 0x9328 LCD driver"));
  }
  else {
    mon(F("LOG: Unknown LCD driver chip: "));
    mon("LOG: " + String(identifier, HEX));
    mon(F("If using the Adafruit 2.8\" TFT Arduino shield, the line:"));
    mon(F("  #define USE_ADAFRUIT_SHIELD_PINOUT"));
    mon(F("should appear in the library header (Adafruit_TFT.h)."));
    mon(F("If using the breakout board, it should NOT be #defined!"));
    mon(F("Also if using the breakout, double-check that all wiring"));
    mon(F("matches the tutorial."));
    identifier = 0x9328;
  }
  //Note: You can skip the LCD-Device-Detecting when you know your device! identifier = byte for device above
  tft.begin(identifier);
  screenSplash();
  screenInit();
}

unsigned long screenSplash(void) {
  unsigned long start = micros();
  tft.fillScreen(WHITE);
  tft.fillScreen(IBM_GREY);
  tft.fillScreen(IBM_BLUE);
  tft.fillScreen(IBM_GREEN);
  tft.fillScreen(BLACK);
  tft.fillScreen(IBM_GREY);
  tft.fillScreen(IBM_BLUE);
  tft.fillScreen(IBM_GREEN);
  tft.fillScreen(BLACK);
  return micros() - start;
}

unsigned long screenInit() {
  unsigned long start = micros();
  int a = 39;
  int x = -40 + a * 2;
  int y = 130 - a * 2;
  int sis = 40;
  tft.setRotation(3);
  tft.setTextSize(5);
  tft.print("\n\nBOOTING \nSYSTEM");
  delay(500);
  for (int i = 0; i <= 8; i++) {
    tft.fillRect(0 * i, 200, 40 * i, 200, RED);
    delay(50 * i);
  }
  delay(500);
  tft.fillScreen(BLACK);
  for (int i; i < 40; i++) {
    ibm(-40 + i * 2, 130 - i * 2, 40);
    i++;
  }
  hexa(x, y, sis, IBM_GREY);
  hexa(x + 70, y - 44, sis, IBM_GREEN);
  hexa(x + 70, y + 44, sis, IBM_BLUE);
  screenIntro();
  delay(3000);
  return micros() - start;
}

unsigned long screenIntro() {
  unsigned long start = micros();
  txtDisplay(WHITE, 4, 180, 70, "IBM");
  txtDisplay(WHITE, 3, 180, 100, "Bluemix");
  txtDisplay(IBM_GREEN, 2, 0, 190, "OpenWhisk Project");
  txtDisplay(IBM_GREEN, 2, 0, 210, mkName);
  txtDisplay(IBM_GREEN, 1, 0, 230, "Low-Res-UI by Oezi on Arduino with C++ " + date);
  return micros() - start;
}

unsigned long hexa(uint16_t x, uint16_t y, uint16_t sis, uint16_t col) {
  unsigned long start = micros();
  int x1 = x;
  int y1 = y;
  int siz = sis;
  float fac = 1.6;
  tft.drawLine(x1, y1, x1 + siz, y1, col);
  tft.drawLine(x1 + siz, y1, x1 + siz * fac, y1 + siz, col);
  tft.drawLine(x1 + siz * fac, y1 + siz, x1 + siz, y1 + siz * 2, col);
  tft.drawLine(x1 + siz, y1 + siz * 2, x1, y1 + siz * 2, col);
  tft.drawLine(x1, y1 + siz * 2, x1 - siz / fac, y1 + siz, col);
  tft.drawLine(x1 - siz / fac, y1 + siz, x1, y1, col);
  return micros() - start;
}

unsigned long ibm(uint16_t x, uint16_t y, uint16_t sis) {
  unsigned long start = micros();
  hexa(x, y, sis, IBM_GREY);
  hexa(x + 70, y - 44, sis, IBM_GREEN);
  hexa(x + 70, y + 44, sis, IBM_BLUE);
  hexa(x, y, sis, BLACK);
  hexa(x + 70, y - 44, sis, BLACK);
  hexa(x + 70, y + 44, sis, BLACK);
  return micros() - start;
}

unsigned long ibm_cls(uint16_t x, uint16_t y, uint16_t sis) {
  unsigned long start = micros();
  hexa(x, y, sis, BLACK);
  hexa(x + 70, y - 44, sis, BLACK);
  hexa(x + 70, y + 44, sis, BLACK);
  return micros() - start;
}

void txtDisplay(int color, int txtSize, int posX, int posY, String text) {
  tft.setTextColor(color);
  tft.setTextSize(txtSize);
  tft.setCursor(posX, posY);
  tft.println(text);
}

void ui() {
  //Header
  //parameters: color,size,x,y,text
  txtDisplay(WHITE, 2, 0, 2, "CORE-UNIT");
  tft.drawLine(0, 25, 320, 25, WHITE);
  tft.drawLine(262, 25, 262, 320, WHITE);
  //Boxes
  tft.drawRect(30, 30, 70, 20, BLUE);
  tft.drawRect(110, 30, 70, 20, BLUE);
  tft.drawRect(190, 30, 70, 20, BLUE);
  tft.drawRect(30, 100, 70, 20, BLUE);
  tft.drawRect(110, 100, 70, 20, BLUE);
  tft.drawRect(190, 100, 70, 20, BLUE);
  //Box-Text
  //parameters: color,size,x,y,text
  txtDisplay(WHITE, 2, 36, 32, " ENG");
  txtDisplay(WHITE, 2, 115, 32, "IR-RC");
  txtDisplay(WHITE, 2, 195, 32, " ECU");
  txtDisplay(WHITE, 2, 36, 102, "POS-X");
  txtDisplay(WHITE, 2, 115, 102, "POS-Y");
  txtDisplay(WHITE, 2, 195, 102, "POS-Z");
  txtDisplay(GREEN, 1, 0, 35, "Unit");
  txtDisplay(GREEN, 1, 0, 65, "Temp");
  txtDisplay(GREEN, 1, 0, 105, "Gyro");
  txtDisplay(GREEN, 1, 0, 135, "ValU");
  txtDisplay(GREEN, 1, 0, 155, "Max");
  txtDisplay(GREEN, 1, 0, 195, "Norm");
  txtDisplay(GREEN, 1, 0, 230, "Min");
  txtDisplay(GREEN, 1, 265, 30, "RPi-Comm");
  if (Serial.available() == 0) {
    txtDisplay(GREEN, 1, 265, 40, "RX0TX ON");
  } else {
    txtDisplay(RED, 1, 265, 40, "RX0TX OFF");
  };

  //  txtDisplay(GREEN, 1, 265, 52, "MCU-Comm");
  //  if (Serial2.available() == true) {
  //    txtDisplay(GREEN, 1, 265, 62, "RX2TX ON");
  //  } else {
  //    txtDisplay(RED, 1, 265, 62, "RX2TX OFF");
  //  };
  txtDisplay(YELLOW, 1, 265, 72, "Iteration");
  txtDisplay(MAGENTA, 1, 265, 92, "Humidity");
}
void gyroUI(int gy) {
  tft.drawRect(30, 160, 211, 80, IBM_BLUE);
  tft.drawRect(85, 180, 100, 40, IBM_GREY);
  tft.drawLine(135, 160, 135, 240, IBM_GREEN);
  tft.drawLine(30, 200, 240, 200, IBM_GREEN);
  tft.drawLine(30, 200 - gy / 3, 240, 200 + gy / 3, WHITE);
}

//###########################################################################################################
//  Modul-Initialize-Section
//###########################################################################################################
void initModules() {
  mon("LOG: MODUL-INIT started");
  //B18D20
  sensors.begin();
  sensors2.begin();
  mon("LOG: B18D20 ok");
  //Init Accelerometer
  Wire.begin();
  Wire.beginTransmission(accel_module);
  Wire.write(0x2D);
  Wire.write(0);
  Wire.endTransmission();
  Wire.beginTransmission(accel_module);
  Wire.write(0x2D);
  Wire.write(16);
  Wire.endTransmission();
  Wire.beginTransmission(accel_module);
  Wire.write(0x2D);
  Wire.write(8);
  Wire.endTransmission();
  initCorrection();
  mon("LOG: GYRO ok");
  mon("LOG: MODUL-INIT done!");
}

//###########################################################################################################
//  Accelerometer- / Gyro-Section
//###########################################################################################################
void initWire() {
  Wire.beginTransmission(accel_module);
  Wire.write(xyzregister);
  Wire.endTransmission();
  Wire.beginTransmission(accel_module);
  Wire.requestFrom(accel_module, 6);
}


int wirexPure() {
  initWire();
  int i = 0;
  while (Wire.available()) {
    values[i] = Wire.read();
    i++;
  }
  Wire.endTransmission();
  x = (((int)values[1]) << 8) | values[0]; //bitwise shifting left
  //Serial.write(10);
  return x;
}

int wireyPure() {
  initWire();
  int i = 0;
  while (Wire.available()) {
    values[i] = Wire.read();
    i++;
  }
  Wire.endTransmission();
  y = (((int)values[3]) << 8) | values[2];
  return y;
}

int wirezPure() {
  initWire();
  int i = 0;
  while (Wire.available()) {
    values[i] = Wire.read();
    i++;
  }
  Wire.endTransmission();
  z = (((int)values[5]) << 8) | values[4];
  return z;
}

int wirex() {
  return wirexPure() + xCorrect;
}

int wirey() {
  return wireyPure() + yCorrect;
}

int wirez() {
  return wirezPure() + zCorrect;
}

void initCorrection() {
  //Function to initialize init-Pos (0,0,0) in any startposition
  xCorrect = wirexPure() * -1;
  yCorrect = wireyPure() * -1;
  zCorrect = wirezPure() * -1;
}

void mon(String text) {
  //These function is only for monitoring; dont use it if arduino is linked to serial-communication via USB!!!
  //Serial.println(text);
}

void getSensors() {
  tft.fillRect(265, 82, 50, 10, BLACK);
  tft.fillRect(265, 102, 50, 10, BLACK);
  //Right-Panel
  txtDisplay(YELLOW, 1, 265, 82, String(++counter));
  txtDisplay(WHITE, 1, 265, 102, String(sen4));
  //Main-Panel
  tft.fillRect(startPosX, startPosY * 3, 221, startPosY, BLACK);
  tft.fillRect(startPosX - 10, startPosY * 6.5, 221 + 10, startPosY * 10, BLACK);
  txtDisplay(WHITE, 2, startPosX, startPosY * 3, String(sen));
  txtDisplay(WHITE, 2, startPosX * 3, startPosY * 3, String(sen2));
  txtDisplay(WHITE, 2, startPosX * 5, startPosY * 3, String(sen3));
  //xPos Display
  if (gx > -tolerance & gx < tolerance) {
    gx = 0;
    txtDisplay(WHITE, 2, startPosX + 20, startPosY * 6.5, String(gx));
  } else {
    if (gx >= 0) {
      txtDisplay(GREEN, 2, startPosX, startPosY * 6.5 , String(gx));
    } else {
      txtDisplay(RED, 2, startPosX, startPosY * 6.5 , String(gx));
    }
  };
  //yPos Display
  if (gy > -tolerance & gy < tolerance) {
    gy = 0;
    txtDisplay(WHITE, 2, startPosX * 3 + 20, startPosY * 6.5, String(gy));
  } else {
    if (gy >= 0) {
      txtDisplay(GREEN, 2, startPosX * 3, startPosY * 6.5, String(gy));
    } else {
      txtDisplay(RED, 2, startPosX * 3, startPosY * 6.5, String(gy));
    }
  };
  //zPos Display
  if (gz > -tolerance & gz < tolerance) {
    gz = 0;
    txtDisplay(WHITE, 2, startPosX * 5 + 20, startPosY * 6.5, String(gz));
  } else {
    if (gz >= 0) {
      txtDisplay(GREEN, 2, startPosX * 5, startPosY * 6.5, String(gz));
    } else {
      txtDisplay(GREEN, 2, startPosX * 5, startPosY * 6.5, String(gz));
    }
  };
  gyroUI(gy); //Display y-angle on TFT
  //  Serial.println("\"filter-engTemp\" : \"" + String(sen) + "\"");
  //  delay(sendSpeed);
  //  Serial.println("\"filter-irTemp\" : \"" + String(sen2) + "\"");
  //  delay(sendSpeed);
  //  Serial.println("\"filter-ecuTemp\" : \"" + String(sen3) + "\"");
  //  delay(sendSpeed);
  //  Serial.println("\"filter-humidity\" : \"" + String(sen4) + "\"");
  //  delay(sendSpeed);
  //  Serial.println("\"filter-xPos\" : \"" + String(gx) + "\"");
  //  delay(sendSpeed);
  //  Serial.println("\"filter-yPos\" : \"" + String(gy) + "\"");
  //  delay(sendSpeed);
  //  Serial.println("\"filter-zPos\" : \"" + String(gz) + "\"");
  //  delay(sendSpeed);

  //  Serial.println(msgName + msgColon + msgEngTemp + msgComma + msgValue + msgColon + msgQuota + String(sen) + msgQuota + msgComma + msgUnit + msgColon + msgTempUnit);
  //  delay(sendSpeed);
  //  Serial.println(msgName + msgColon + msgIrTemp + msgComma + msgValue + msgColon + msgQuota + String(sen2) + msgQuota + msgComma + msgUnit + msgColon + msgTempUnit);
  //  delay(sendSpeed);
  //  Serial.println(msgName + msgColon + msgEcuTemp + msgComma + msgValue + msgColon + msgQuota + String(sen3) + msgQuota + msgComma + msgUnit + msgColon + msgTempUnit);
  //  delay(sendSpeed);
  //  Serial.println(msgName + msgColon + msgHum + msgComma + msgValue + msgColon + msgQuota + String(sen4) + msgQuota + msgComma + msgUnit + msgColon + msgHumUnit);
  //  delay(sendSpeed);
  //  Serial.println(msgName + msgColon + msgXPos + msgComma + msgValue + msgColon + msgQuota + String(gx) + msgQuota + msgComma + msgUnit + msgColon + msgPosUnit);
  //  delay(sendSpeed);
  //  Serial.println(msgName + msgColon + msgYPos + msgComma + msgValue + msgColon + msgQuota + String(gy) + msgQuota + msgComma + msgUnit + msgColon + msgPosUnit);
  //  delay(sendSpeed);
  //  Serial.println(msgName + msgColon + msgZPos + msgComma + msgValue + msgColon + msgQuota + String(gz) + msgQuota + msgComma + msgUnit + msgColon + msgPosUnit);
  //  delay(sendSpeed);
  Serial.println(String(sen) + msgComma + String(sen2) + msgComma + String(sen3) + msgComma + String(sen4) + msgComma + String(gx) + msgComma + String(gy) + msgComma + String(gz));
  //Serial1.println(bufferPrint);
  //Serial.println("'filter-engTemp' : '" + String(sen) + "' , 'filter-irTemp' : '" + String(sen2) + "' , 'filter-ecuTemp' : '" + String(sen3) + "' , 'filter-humidity' : '" + String(sen4) + "' , 'filter-xPos' : '" + String(gx) + "' , 'filter-yPos' : '" + String(gy) + "' , 'filter-zPos' : '" + String(gz) + "'");
}

//###########################################################################################################
//  Sensor-Section
//###########################################################################################################
unsigned long sens(void) {
  unsigned long start = micros();
  temperature = 0;
  humidity = 0;
  data[40] = {0};
  if (dht11.read(DHT, &temperature, &humidity, data)) {
    //Serial.print("Read DHT11 failed");
    mon("0");
    return;
  };
  sensors.requestTemperatures(); // Send cmd to get temperatures
  sensors2.requestTemperatures(); // Send cmd to get temperatures
  sen = sensors.getTempCByIndex(0); //Get Temp1
  sen2 = sensors2.getTempCByIndex(0); //Get Temp2
  sen3 = (int)temperature; //Get Tep3
  sen4 = (int)humidity; //Get Humidity
  gx = wirex(); //Get xPos
  gy = wirey(); //Get yPos
  gz = wirez(); //Get yPos
  getSensors();
  delay(100);
  return micros() - start;
}

//#############################################################################################################
//  Sketch-Main (You can place setup-function at the sketch beginning if there is no iterativly changes needed
//#############################################################################################################
void setup(void) {
  delay(1000);
  Serial.begin(57600); //Monitoring/Debugging
  mon("LOG: ############STARTING SKETCH#############");
  initModules();
  initTFT();
}

TimedAction sensAction = TimedAction(1000, sens); //function-name without braces ()
void loop(void) {
  tft.fillScreen(BLACK);
  ui();
  while (true) {
    sensAction.check();
  }
}
```

# RPM-Unit 
(on Arduino Uno)

Arduino Uno was expanded by multifunction-shield (MFS). If MFS is not available for you, delete all MFS-Calls in the folling Sketch! The 1602-LCD was entended with i2c-Controller with was connected to Arduino Uno via i2c (SDA/SCL)

### protocar/rpm_unit_v3_final.ino

```
//RPM-Measurement-Unit V3
//by Oeznur Oener (2017-04-17)
#include <TimedAction.h>
#include <MultiFuncShield.h>
int sensorValue =  0;  // variable to  store  the value  coming  from  the sensor
int LASER = 9; //pin of laser
int SENSOR  =  A5; //pin of photoresistor
int start; //Time-Value
int stepper = 0; //Counter

void setup() {
  Timer1.initialize();
  MFS.initialize(&Timer1);    // initialize multi-function shield library
  MFS.write("init");
  delay(5000);
  Serial.begin(57600);
  pinMode(SENSOR, INPUT);
  digitalWrite(LASER,  LOW);
  MFS.write("LAS1");
  delay(2000);
  pinMode(LASER, OUTPUT); //init laser
  MFS.writeLeds(LED_2, ON);
  MFS.write("OUT1");
  delay(2000);
  //MFS.beep();
  MFS.write("3---");
  delay(1000);
  //MFS.beep();
  MFS.write("2--");
  delay(1000);
  //MFS.beep();
  MFS.write("1-");
  delay(1000);
  //MFS.beep();
  MFS.write("0");
  delay(1000);
  //MFS.beep();
  delay(500);
  //MFS.beep();
  delay(200);
  //MFS.beep();
  delay(200);
  MFS.beep();
  delay(100);
  MFS.write(" 0");
  delay(100);
  MFS.write("  0");
  delay(100);
  start = millis() / 1000;
}
TimedAction counterAction = TimedAction(1, counter);
void counter(int sensorValue) {
  //Serial.println(sensorValue);
  if (sensorValue < 200) {
    MFS.writeLeds(LED_3, ON);
    stepper += 1;
    delay(10);
    MFS.writeLeds(LED_3, OFF);
  }
}
void loop() {
  counter(analogRead(SENSOR));
  if (millis() / 1000 - start == 2) {
    start = millis() / 1000; //set new starttime
    stepper = stepper * 30;
    if (stepper <= 9999) {
      MFS.write((int)stepper);
    } else {
      MFS.write("9999");
    }
    //Serial.println(analogRead(SENSOR));
    Serial.println(stepper);
    //Serial.println("\"filter-speed\" : \"" + String(stepper) + "\"");
    stepper = 0; //reset counter
  }
}
```

# Triggering-Unit
(on Arduino Uno)

The NAIS Pressure Sensor ADP42A23 have to wired correctly. Otherwise you will get negative signed value!
In some cases the measuring of pressure will fail an causes an infinite-loop or a to high pressure-max-value!
Make sure that your air-system is fused by an airtank and a valve to avoid explosion of airbag by overpressure.

### protocar/triggering_unit_v1_final.ino

```
//Tigger-Unit V1
//by Oeznur Oener (2017-04-17)
#include <SPI.h>
#include <MFRC522.h>

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

#define PRESSURECHIP A0//Airbag-System
#define COMPRESS1 5
#define COMPRESS2 4
#define MOTOR1 3
//#define MOTOR2
#define AIRLOCK 2//Airbag-System
#define SS_PIN 10
#define RST_PIN 9
MFRC522 mfrc522(SS_PIN, RST_PIN);
LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE);  // Set the LCD I2C address

void mon(String text) {
  /*trivial function to code faster
    These function is only for monitoring
  */
  Serial.println(text);
}

//###########################################################################################################
//  State-Section (Enums)
//###########################################################################################################
enum BaseState {OFF, ON};
BaseState airlock = OFF;
BaseState compressor = OFF;
BaseState fan = OFF;

int counterComp = 0;
int current;
int pressMax = 0;
int iteration = 5;

//###########################################################################################################
//  Modul-Initialize-Section
//###########################################################################################################
int measurePressureMax() {
  digitalWrite(AIRLOCK, HIGH);
  current = millis() / 1000;
  
  while (millis() / 1000 - current < 30) {
    led(6);
    mon((String)analogRead(PRESSURECHIP));
    lcd.setCursor(0, 0); //Start at character 4 on line 0
    lcd.print(analogRead(PRESSURECHIP));
    pressMax = (pressMax + analogRead(PRESSURECHIP)) / 2;
    digitalWrite(COMPRESS1, HIGH);
  }

  digitalWrite(COMPRESS1, LOW);
  digitalWrite(AIRLOCK, LOW);
  Serial.println("AVR-Pressure:");
  Serial.print(pressMax);
  Serial.println("\nCurrent-Pressure:");
  Serial.print(analogRead(PRESSURECHIP));
  lcd.setCursor(0, 1); //Start at character 4 on line 0
  lcd.print("PressMax:"+(int)pressMax);
  delay(5000);
}

void lcdInit() {
  for (int i = 0; i < 3; i++)
  {
    lcd.backlight();
    delay(250);
    lcd.noBacklight();
    delay(250);
  }
  lcd.backlight(); // finish with backlight on
  lcd.setCursor(0, 0); //Start at character 4 on line 0
  lcd.print("Initializing...");
  lcd.setCursor(0, 1);
  lcd.print("Trigger-System");
  delay(1000);
  lcd.clear();
}
void initModules() {
  //Inputs
  lcd.begin(16, 2);
  lcdInit();
  pinMode(PRESSURECHIP, INPUT);
  mon("LOG: INPUTS ok");
  //Outputs
  pinMode(AIRLOCK, OUTPUT);
  pinMode(MOTOR1, OUTPUT);
  //pinMode(MOTOR2, OUTPUT);
  pinMode(COMPRESS1, OUTPUT);
  pinMode(COMPRESS2, OUTPUT);
  digitalWrite(COMPRESS1, LOW); //Toggle 1.Compressor off
  digitalWrite(COMPRESS2, LOW); //Toggle 1.Compressor off
  digitalWrite(AIRLOCK, LOW); //Toggle AIRLOCK off
  digitalWrite(MOTOR1, HIGH); //Toggle 1.Compressor off
  measurePressureMax();

  mon("LOG: OUTPUTS ok");
  mon("LOG: MODUL-INIT done!");
}

//###########################################################################################################
//  Compressor-Section
//###########################################################################################################
void initCompressor() {
  lcd.clear();
  lcd.write("StartComp");
  mon("LOG: COMPRESSOR-INIT started");
  digitalWrite(AIRLOCK, HIGH);
  while (analogRead(PRESSURECHIP) <= pressMax) {
    lcd.setCursor(0, 1); //Start at character 4 on line 0
    lcd.print(analogRead(PRESSURECHIP));
    mon(String(analogRead(PRESSURECHIP))); //debug
    digitalWrite(COMPRESS1, HIGH);
    led(8);
  }
  mon("LOG: COMPRESSOR off");
  digitalWrite(COMPRESS1, LOW);
  delay(2000);
  mon("LOG: AIRLOCK off");
  //digitalWrite(AIRLOCK, LOW);
  mon("LOG: COMPRESSOR-INIT done");
  lcd.clear();
}
void releaseLock() {
  lcd.clear();
  lcd.write("Airlock off");
  led(7);
  airlock = OFF;
  compressor = OFF;
  digitalWrite(AIRLOCK, LOW);
  counterComp = 0;
  mon("LOG: AIRLOCK released");
  delay(1000);
  lcd.clear();
}

void startCompressor() {
  lcd.clear();
  lcd.write("StartComp");
  mon("LOG: COMPRESSOR started");
  digitalWrite(AIRLOCK, HIGH);
  airlock = ON;
  compressor = ON;
  do {
    mon(String(analogRead(PRESSURECHIP)));
    led(8);
    digitalWrite(AIRLOCK, HIGH);
    digitalWrite(COMPRESS1, HIGH);
  } while (analogRead(PRESSURECHIP) <= pressMax);
  digitalWrite(COMPRESS1, LOW);
  //counterComp++;
  mon("LOG: COMPRESSOR flip-flop / AIRLOCK on");
  lcd.clear();
}

void setup() {
  Serial.begin(9600);
  SPI.begin();
  mfrc522.PCD_Init();
  pinMode (6, OUTPUT); // Der Pin 2 ist jetzt ein Ausgang (Hier wird eine LED angeschlossen)
  pinMode (7, OUTPUT); // Der Pin 2 ist jetzt ein Ausgang (Hier wird eine LED angeschlossen)
  pinMode (8, OUTPUT); // Der Pin 2 ist jetzt ein Ausgang (Hier wird eine LED angeschlossen)
  initModules();
}
#include <TimedAction.h> //use if you want approach Software-Multithreading

TimedAction compressorAction = TimedAction(1000, startCompressor);
TimedAction releaseLockAction = TimedAction(1000, releaseLock);
void led(int led) {
  digitalWrite (led, HIGH);
  delay (50);
  digitalWrite (led, LOW);
  delay (50);
}

void led(int led, int sleep) {
  digitalWrite (led, HIGH);
  delay (sleep);
  digitalWrite (led, LOW);
}

void startFan() {
  led(8);
  digitalWrite(MOTOR1, LOW);
  delay(3000);
  led(8);
  digitalWrite(MOTOR1, HIGH);
}

void lcdIdle() {
  lcd.setCursor(0, 0); //Start at character 4 on line 0
  lcd.print("idle...");
}
void loop() {
  if ( ! mfrc522.PICC_IsNewCardPresent()) {
    lcdIdle();
    return;
  }
  if ( ! mfrc522.PICC_ReadCardSerial()) {
    lcdIdle();
    return;
  }
  long code = 0;
  for (byte i = 0; i < mfrc522.uid.size; i++)
  {
    code = ((code + mfrc522.uid.uidByte[i]) * 10);
  }
  mon("Die RPID lautet:");

  mon((String)code);
  switch (code) {
    case 108940680: initCompressor(); break; //black gear
    case 61941590: releaseLock(); break; //grey gear
    case 192939580: compressorAction.check();  break; //white gear
    case 265798580:  startFan(); break; //yellow gear
    default: break;
  }
  //  while (counterComp < iteration ) {
  //    //startCompressor();
  //    counterComp++;
  //
  //  };
  //  releaseLock();
}
```

# IoT-Client 
(on RaspberryPi 3 - Device A)

The last exception-handling is obsolete for our protocar. Its only recommended when there is no TFT or input-peripherial.

### protocar/ioT_client_full_s1mk1_final.py

```
#IoT-Client Series1 Mk.I
#by Oeznur Oener (2017-04-17)
import RPi.GPIO as GPIO
import time
import serial
import thread
import os, json
import ibmiotf.application
import uuid
import ast #for casting String into dictionary-datatype
import sys
import random
import datetime
GPIO.setmode(GPIO.BCM)
RED = 26
BLUE = 21
GREEN = 20

GPIO.setup(RED, GPIO.OUT)
GPIO.setup(GREEN, GPIO.OUT)
GPIO.setup(BLUE, GPIO.OUT)

################GLOBAL ATTRIBUTES################################
counter = 0 #value of impules
client = None #IoT
myData =None #payload

# Define Serial-Devices
baud = 57600
print "Starting app...(15 seconds delay)"
ser0 = serial.Serial('/dev/ttyACM0',baud) #right-down
ser1 = serial.Serial('/dev/ttyACM1',baud) #right-down

time.sleep(15)

payload1 = None
payload0 = None
payloadFinal = None
delay = 0.005
def bled(duration):
    GPIO.output(RED,0)
    GPIO.output(GREEN,0)
    GPIO.output(BLUE,1)
    time.sleep(duration)
    GPIO.output(RED,0)
    GPIO.output(GREEN,1)
    GPIO.output(BLUE,0)
    time.sleep(duration)
    GPIO.output(RED,1)
    GPIO.output(GREEN,0)
    GPIO.output(BLUE,0)
    time.sleep(duration)
    GPIO.output(RED,0)
    GPIO.output(GREEN,0)
    GPIO.output(BLUE,0)
    
def led():
    GPIO.output(GREEN,1)
    time.sleep(delay)
    GPIO.output(GREEN,0)
    
def myCommandCallback(cmd): #LED-Activator
    if cmd.event == "light":
        print "regIn"
        payload = json.loads(cmd.payload)
        print "regOut"

def iotConnection():
    print "\nConneting to IBM IoT..."
    options = ibmiotf.application.ParseConfigFile("/home/pi/Desktop/PiProjekte/device.cfg")
    options["deviceId"] = options["id"]
    options["id"] = "aaa" + options["id"]
    client = ibmiotf.application.Client(options)
    client.connect()
    client.deviceEventCallback = myCommandCallback
    client.subscribeToDeviceEvents(event="light")
    print "Connection ok"

def flushSerial():
    print "\nFlushing Serial..."
    ser0.flushInput()
    ser1.flushInput()
    print "Serial flushed"

def getSer0():
    #flushSerial()
    print "\nReading Serial0..."
    read_serial0=ser0.readline()
    temp0 = str(read_serial0)
    leng0 = len(temp0)-2
    data0 = temp0[:leng0]
    print "Serial0 readed"
    return data0

def getSer1():
    #flushSerial()
    print "\nReading Serial1..."
    read_serial1=ser1.readline()
    temp1 = str(read_serial1)
    leng1 = len(temp1)-2
    data1 = temp1[:leng1]
    print "Serial1 readed"
    return data1
    
if __name__ == '__main__':
    try:
        flushSerial()
        #iotConnection()

        print "\nConneting to IBM IoT..."
        options = ibmiotf.application.ParseConfigFile("/home/pi/Desktop/PiProjekte/device.cfg")
        options["deviceId"] = options["id"]
        options["id"] = "aaa" + options["id"]
        client = ibmiotf.application.Client(options)
        client.connect()
        client.deviceEventCallback = myCommandCallback
        client.subscribeToDeviceEvents(event="light")
        print "Connection ok"

        print "Starting loop in 5 Seconds..."
        time.sleep(5)

        while True:
            print "\n--------------------------------------------------------------------------"
            print "Beginn Transaction "+datetime.datetime.now().isoformat()
            print "--------------------------------------------------------------------------"
            time.sleep(delay)
            data0 = getSer0()
            data1 = getSer1()
            led()
            if (data0 != None and len(data0) >30):
                print "Data0:"
                print len(data0)
                print data0
                babis = data0.split(' , ', 6)
                #print babis[0]
                #print babis[1]
                #print babis[2]
                #print babis[3]
                #print babis[4]
                #print babis[5]
                #print babis[6]
                led()
                print "Data1:"
                print len(data1)
                print data1
                led()
                #payload0=ast.literal_eval("{"+data0+"}")
                #print payload0
                #if(payload0["filter-speed"]=='filter-speed'):
                 #   myData0 = "\"filter-speed\" : \""+payload0["filter-speed"]+"\" , \"unit\" : \"rpm\" , \"active\" : \"true\", \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""

                myData = "\"filter-engTemp\" : \""+ str(babis[0]) +  "\" , \"name\" : \"filter-engTemp\" , \"value\" : \""+ str(babis[0]) +  "\" , \"unit\" : \"Celsius\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                myData1 = "\"filter-irTemp\" : \""+ str(babis[1]) +  "\" , \"name\" : \"filter-irTemp\" , \"value\" : \""+ str(babis[1]) +  "\" , \"unit\" : \"Celsius\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                myData2 = "\"filter-ecuTemp\" : \""+ str(babis[2]) +  "\" , \"name\" : \"filter-ecuTemp\" , \"value\" : \""+ str(babis[2]) +  "\" , \"unit\" : \"Celsius\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                myData3 = "\"filter-humidity\" : \""+ str(babis[3]) +  "\" , \"name\" : \"filter-humidity\" , \"value\" : \""+ str(babis[3]) +  "\" , \"unit\" : \"Percent\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                myData4 = "\"filter-xPos\" : \""+ str(babis[4]) +  "\" , \"name\" : \"filter-xPos\" , \"value\" : \""+ str(babis[4]) +  "\" , \"unit\" : \"Vector\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                myData5 = "\"filter-yPos\" : \""+ str(babis[5]) +  "\" , \"name\" : \"filter-yPos\" , \"value\" : \""+ str(babis[5]) +  "\" , \"unit\" : \"Vector\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                myData6 = "\"filter-zPos\" : \""+ str(babis[6]) +  "\" , \"name\" : \"filter-zPos\" , \"value\" : \""+ str(babis[6]) +  "\" , \"unit\" : \"Vector\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                myData7 = "\"filter-speed\" : \""+ str(data1) +  "\" , \"name\" : \"filter-speed\" , \"value\" : \""+ str(data1) +  "\" , \"unit\" : \"RPM\" , \"timestamp\" : \""+datetime.datetime.now().isoformat()+"\""
                led()
                print "Checkpoint1...data-preperation"
                #print myData
                #print myData1
                #print myData2
                #print myData3
                #print myData4
                #print myData5
                #print myData6
                #print myData7
                led()
                myDataFinal = ast.literal_eval("{"+myData+"}")
                myDataFinal1 = ast.literal_eval("{"+myData1+"}")
                myDataFinal2 = ast.literal_eval("{"+myData2+"}")
                myDataFinal3 = ast.literal_eval("{"+myData3+"}")
                myDataFinal4 = ast.literal_eval("{"+myData4+"}")
                myDataFinal5 = ast.literal_eval("{"+myData5+"}")
                myDataFinal6 = ast.literal_eval("{"+myData6+"}")
                myDataFinal7 = ast.literal_eval("{"+myData7+"}")
                led()
                #print myDataFinal
                #print myDataFinal1
                #print myDataFinal2
                #print myDataFinal3
                #print myDataFinal4
                #print myDataFinal5
                #print myDataFinal6
                #print myDataFinal7
                led()
                print "Checkpoint2...sending 1/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal)
                time.sleep(delay)
                print "Checkpoint3...sending 2/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal1)
                time.sleep(delay)
                print "Checkpoint4...sending 3/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal2)
                time.sleep(delay)
                print "Checkpoint5...sending 4/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal3)
                time.sleep(delay)
                print "Checkpoint6...sending 5/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal4)
                time.sleep(delay)
                print "Checkpoint7...sending 6/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal5)
                time.sleep(delay)
                print "Checkpoint8...sending 7/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal6)
                time.sleep(delay)
                print "Checkpoint9...sending 8/8"
                client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myDataFinal7)
                time.sleep(delay)
                print "Checkpoint10...complete"
                
                led()
                #else:
                 #   myData0 = "no match"
                  #  break
                #print payload0["filter-speed"]
                #print myData0

                counter = counter+1
                #myData0Final = ast.literal_eval("{"+myData0+"}")
                print "\n--------------------------------------------------------------------------"
                print "End Transaction "+datetime.datetime.now().isoformat()
                print "--------------------------------------------------------------------------"
                print "\nCounter at " + str(counter)
                bled(delay)
                
                #print "\nPayload is " + str(myData0)
                #Client.publishEvent("raspberrypi", options["deviceId"], "input", "json", myData0Final)  
    except ibmiotf.ConnectionException as e:
        print e

    except KeyboardInterrupt:
        print "PRG finished"

    #except:
     #   print "Undefined Exception"
      #  time.sleep(2)
       # python = sys.executable
        #os.execl(python, python, * sys.argv)
```

# Stabilization-Unit 
(on RaspberryPi 3 - Device B)

The logic can be transfered into a py-Files. In this case the permissions must be setted in py-file and for pi/www-data-user! See below "Manual-Stablization-System"
 
### protocar/rangehood.php (default-path: /var/www/html)

```
<?php
//Stablisation-API-V1
//by Oeznur Oener (2017-04-17)
$initPos = 0;
//Pin als Ausgang definieren
//RED-LED
$val = trim(@shell_exec("gpio mode 25 out"));
//GREEN-LED
$val = trim(@shell_exec("gpio mode 28 out"));
//BLUE-LED
$val = trim(@shell_exec("gpio mode 29 out"));
//Switcher
$val = trim(@shell_exec("gpio mode 21 out"));
//MOTOR
$val = trim(@shell_exec("gpio mode 22 out"));
$val = trim(@shell_exec("gpio write 22 1"));

$val = trim(@shell_exec("gpio write 28 1"));

if(isset($_GET['mode'])) {

   //level-up
   if($_GET['mode'] == 'on') {
     if($initPos==0){
      $val = trim(@shell_exec("gpio write 29 0"));
      $val = trim(@shell_exec("gpio write 25 1"));
      for($i=0;$i<6;$i++){
       echo 'up';
       $val = trim(@shell_exec("gpio write 22 0"));
       $val = trim(@shell_exec("gpio write 21 0"));
       sleep(1); 
      }
      $initPos = 1;
      $val = trim(@shell_exec("gpio write 21 1"));
      $val = trim(@shell_exec("gpio write 22 1"));
      $val = trim(@shell_exec("gpio write 25 0"));
      }else{
        $val = trim(@shell_exec("gpio write 25 1"));
        sleep(0.2);
        $val = trim(@shell_exec("gpio write 25 0"));
        sleep(0.2);
        $val = trim(@shell_exec("gpio write 25 1"));
        sleep(0.2);
        $val = trim(@shell_exec("gpio write 25 0"));
        sleep(0.2);
      }
      
   //level-down
   }elseif($_GET['mode'] == 'off') {
      $val = trim(@shell_exec("gpio write 29 0"));
      $val = trim(@shell_exec("gpio write 28 1"));
      for($i=0;$i<6;$i++){
       echo 'down';
       $val = trim(@shell_exec("gpio write 22 0"));
       $val = trim(@shell_exec("gpio write 21 1"));
       sleep(1);
      }
      $val = trim(@shell_exec("gpio write 21 1"));
      $val = trim(@shell_exec("gpio write 22 1"));
      $val = trim(@shell_exec("gpio write 28 0"));
    
    //init
    }elseif($_GET['mode'] == 'hucum'){
      //echo shell_exec("sudo python /var/www/html/blub.py");
      $val = trim(@shell_exec("gpio write 29 1"));
            
      for($i=0;$i<6;$i++){
       echo 'up';
       $val = trim(@shell_exec("gpio write 22 0"));
       $val = trim(@shell_exec("gpio write 21 0"));
       sleep(1);
      }
      for($i=0;$i<6;$i++){
       echo 'down';
       $val = trim(@shell_exec("gpio write 22 0"));
       $val = trim(@shell_exec("gpio write 21 1"));
       sleep(1);
      }
      $val = trim(@shell_exec("gpio write 21 1"));
      $val = trim(@shell_exec("gpio write 22 1"));
   }
   $initPos = 0; 
   $val = trim(@shell_exec("gpio write 29 1")); 
}
?>

<span style="font-size:2.0em">
  <h3>Protocar<br> Stabilization-Unit V0.1</h3>
  <br>
  ready...
  <br>

  <br>
  <a href="<?php print($_SERVER['PHP_SELF']); ?>?mode=on">Stabiliation-Mode on</a>
  <br>
  <a href="<?php print($_SERVER['PHP_SELF']); ?>?mode=off">Stablization-Mode off</a>
  <br>
  <a href="<?php $loc = print($_SERVER['PHP_SELF']); echo $loc+'\?mode=init\&state='+$initPos; ?>">Init</a>	
</span>
``` 

## Optional: Manual-Stablization-System

### protocar/stab_unit_v1.py

```
#Manual-Stabilization-System V1
#by Oeznur Oener (2017-04-17)
import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO.BCM)
GPIO.setup(5, GPIO.OUT)
GPIO.setup(6, GPIO.OUT)
time.sleep(1)

try:
    while True:
        #down
        #GPIO.output(5, 1)
        #GPIO.output(6, 0)
        #time.sleep(5)
        #up
        GPIO.output(5, 1)
        GPIO.output(6, 0)
        #time.sleep(5)

except KeyboardInterrupt:
    GPIO.cleanup()
```



***
_Author: Öznur Öner (Technical Lead @ Center for Personalized Medicine / UKT-University Hospital Tübingen)_
