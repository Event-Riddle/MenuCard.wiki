# Main-Unit (Arduino Mega 2560)

'''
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
'''