#include <Adafruit_GFX.h>    
#include <Adafruit_ST7735.h> 
#include <Wire.h>             
#include <TEA5767Radio.h>     
#include <SPI.h>

// Hardwired Controller Pin Assignments
#define TFT_CS       10
#define TFT_RST       9
#define TFT_DC        8
#define DIGIPOT_CS    7  
#define MODE_BTN      2  
#define BT_MUTE_PIN   5   
#define VOL_POT_PIN  A0 
#define TUNE_POT_PIN A2   // Clean Pin A2 hardware line with Pin A1 air gap buffer

Adafruit_ST7735 tft = Adafruit_ST7735(TFT_CS, TFT_DC, TFT_RST);
TEA5767Radio radio = TEA5767Radio(); 

// --- ULTIMATE COLOR CORRECTION FOR BGR 1.8" GREENTAB PANEL ---
#define COLOR_GMC_RED    0x001F  // FORCED RED FOR BGR HARDWARE PANEL
#define COLOR_CHROME_LT  0xFFFF  // Pure crisp White/Silver highlight
#define COLOR_CHROME_DK  0x7BEF  // True Dark Charcoal Gray drop shadow
#define COLOR_BG         0x0000  // Solid Pitch Black background

bool isRadioMode = false;       
bool lastModeBtnState = HIGH;
float lastFrequency = -1.0; 
int lastVolumeLevel = -1;  
unsigned long lastDebounceTime = 0;
unsigned long debounceDelay = 250; 

float smoothedKnobValue = -1.0;

// Forward Declarations
void playTheatricalBoot();
void drawLogoRowPiece(int currentY);
void drawGMCLogo();
float readManualFrequency();
void updateAudioDisplay(float activeFreq, bool forceRedraw);
void drawVolumeBar(int vol);
void setDigitalVolume(int value);

void setup() {
  Wire.begin(); 
  Wire.setWireTimeout(3000, true); 
  
  pinMode(MODE_BTN, INPUT_PULLUP); 
  pinMode(BT_MUTE_PIN, OUTPUT);
  pinMode(DIGIPOT_CS, OUTPUT);
  digitalWrite(DIGIPOT_CS, HIGH); 
  
  digitalWrite(BT_MUTE_PIN, LOW); 
  
  tft.initR(INITR_GREENTAB); 
  tft.invertDisplay(false); 
  tft.setRotation(1); 
  tft.fillScreen(COLOR_BG);
  
  // 1. RUN THE 3-SECOND THEATRICAL STARTUP SCREEN
  playTheatricalBoot();
  
  // 2. Initialize tracking variables matching your safe 2k pot
  smoothedKnobValue = analogRead(TUNE_POT_PIN);
  float startingFreq = readManualFrequency();
  lastFrequency = startingFreq;
  lastVolumeLevel = map(analogRead(VOL_POT_PIN), 0, 1023, 0, 100);
  
  // 3. Render base system layout under the permanently locked GMC emblem
  updateAudioDisplay(startingFreq, true); 
  drawVolumeBar(lastVolumeLevel);
  
  digitalWrite(TFT_CS, HIGH); 
  radio.setFrequency(startingFreq); 
}

void loop() {
  // 1. Interface Mode Switching Engine
  bool currentModeBtn = digitalRead(MODE_BTN);
  if (currentModeBtn == LOW && lastModeBtnState == HIGH) {
    if ((millis() - lastDebounceTime) > debounceDelay) {
      isRadioMode = !isRadioMode; 
      
      if (isRadioMode) {
        digitalWrite(BT_MUTE_PIN, HIGH); 
      } else {
        digitalWrite(BT_MUTE_PIN, LOW);  
      }
      
      tft.fillRect(0, 52, 160, 40, COLOR_BG);
      float currentFreq = readManualFrequency();
      updateAudioDisplay(currentFreq, true); 
      lastDebounceTime = millis();
    }
  }
  lastModeBtnState = currentModeBtn; 

  // 2. Continuous HIGH-SPEED Manual Tuner Scan Dial on Pin A2
  float currentFreq = readManualFrequency();
  if (isRadioMode && (abs(currentFreq - lastFrequency) >= 0.19)) {
    digitalWrite(TFT_CS, HIGH); 
    radio.setFrequency(currentFreq); 
    
    updateAudioDisplay(currentFreq, false); 
    lastFrequency = currentFreq;
  }

  // 3. Smooth Volume Control Processing Block
  int currentVolumeLevel = map(analogRead(VOL_POT_PIN), 0, 1023, 0, 100); 
  if (abs(currentVolumeLevel - lastVolumeLevel) >= 3) { 
    drawVolumeBar(currentVolumeLevel);
    int digiPotVal = map(currentVolumeLevel, 0, 100, 0, 255);
    setDigitalVolume(digiPotVal);
    lastVolumeLevel = currentVolumeLevel;
  }
  delay(15); 
}

// --- OPTIMIZED HIGH-SPEED 2K POTENTIOMETER MATRIX ---
float readManualFrequency() {
  int rawRead = analogRead(TUNE_POT_PIN);
  if (smoothedKnobValue < 0) smoothedKnobValue = rawRead;
  smoothedKnobValue = (smoothedKnobValue * 0.6) + (rawRead * 0.4);
  int steps = map((int)smoothedKnobValue, 0, 1023, 0, 102);
  float targetFreq = 87.5 + (steps * 0.2); 
  return targetFreq;
}

void setDigitalVolume(int value) {
  digitalWrite(TFT_CS, HIGH);     
  digitalWrite(DIGIPOT_CS, LOW);  
  SPI.transfer(0x11);             
  SPI.transfer(value);            
  digitalWrite(DIGIPOT_CS, HIGH); 
}

void updateAudioDisplay(float activeFreq, bool forceRedraw) {
  if (forceRedraw) {
    tft.fillRect(0, 52, 160, 40, COLOR_BG);
  }
  
  tft.setTextSize(1);
  tft.setTextColor(ST7735_WHITE);
  
  if (!isRadioMode) {
    if (forceRedraw) {
      tft.setCursor(34, 58);
      tft.print("MODE: BLUETOOTH");
      tft.setCursor(44, 75);
      tft.setTextColor(COLOR_CHROME_DK);
      tft.print("Audio Active");
    }
  } else {
    if (forceRedraw) {
      tft.setCursor(40, 58);
      tft.print("MODE: FM RADIO");
    }
    
    tft.fillRect(30, 70, 100, 18, COLOR_BG);
    tft.setCursor(34, 72);
    tft.setTextSize(2); 
    
    if (activeFreq < 100.0) {
      tft.setTextColor(COLOR_BG); 
      tft.print("0"); 
    }
    
    tft.setTextColor(COLOR_GMC_RED);
    tft.print(activeFreq, 1); 
    
    tft.setTextSize(1);
    tft.setTextColor(ST7735_WHITE);
    tft.print(" MHz");
    
    tft.setCursor(135, 58);
    tft.setTextColor(COLOR_CHROME_DK);
    tft.print("A2"); 
  }
}

void drawVolumeBar(int vol) {
  int barWidth = map(vol, 0, 100, 0, 136); 
  tft.fillRect(11, 106, 138, 16, COLOR_BG);        
  tft.drawRect(10, 105, 140, 18, COLOR_CHROME_DK);  
  tft.fillRect(12, 107, barWidth, 14, COLOR_GMC_RED); 
}

void playTheatricalBoot() {
  int centerX = 80; 
  int centerY = 28; 
  for (int w = 0; w <= centerX; w += 2) { 
    tft.drawFastHLine(centerX - w, centerY, w * 2, COLOR_CHROME_LT);
    delay(12); 
  }
  delay(400); 
  tft.fillRect(0, centerY - 1, 160, 3, COLOR_BG);
  delay(80); 
  for (int h = 0; h <= 19; h++) {
    int topY = centerY - h;
    int bottomY = centerY + h;
    drawLogoRowPiece(topY);
    if (bottomY != topY) {
      drawLogoRowPiece(bottomY);
    }
    delay(70); 
  }
  drawGMCLogo(); 
  delay(500); 
}

void drawLogoRowPiece(int currentY) {
  if (currentY >= 10 && currentY <= 48) {
    if (currentY >= 10 && currentY <= 17) tft.fillRect(12, currentY, 36, 1, COLOR_CHROME_LT); 
    if (currentY >= 12 && currentY <= 15) tft.fillRect(14, currentY, 32, 1, COLOR_GMC_RED);    
    if (currentY >= 24 && currentY <= 31) tft.fillRect(24, currentY, 24, 1, COLOR_CHROME_LT); 
    if (currentY >= 26 && currentY <= 29) tft.fillRect(26, currentY, 18, 1, COLOR_GMC_RED);    
    if (currentY >= 38 && currentY <= 45) tft.fillRect(12, currentY, 36, 1, COLOR_CHROME_LT); 
    if (currentY >= 40 && currentY <= 43) tft.fillRect(14, currentY, 32, 1, COLOR_GMC_RED);    
    
    if (currentY >= 10 && currentY <= 45) tft.fillRect(12, currentY, 8, 1, COLOR_CHROME_LT);  
    if (currentY >= 12 && currentY <= 43) tft.fillRect(14, currentY, 4, 1, COLOR_GMC_RED);   
    if (currentY >= 24 && currentY <= 43) tft.fillRect(40, currentY, 8, 1, COLOR_CHROME_LT);  
    if (currentY >= 26 && currentY <= 43) tft.fillRect(42, currentY, 4, 1, COLOR_GMC_RED);   
    if (currentY >= 18 && currentY <= 37) tft.fillRect(20, currentY, 2, 1, COLOR_CHROME_LT);  
    if (currentY >= 32 && currentY <= 37) tft.fillRect(40, currentY, 2, 1, COLOR_CHROME_LT);  

    if (currentY >= 10 && currentY <= 45) {
      tft.fillRect(56, currentY, 46, 1, COLOR_CHROME_LT);
      tft.fillRect(58, currentY, 42, 1, COLOR_GMC_RED);
    }
    if (currentY >= 20 && currentY <= 45) tft.fillRect(68, currentY, 22, 1, COLOR_CHROME_LT);
    if (currentY >= 22 && currentY <= 45) tft.fillRect(70, currentY, 18, 1, COLOR_BG);
    if (currentY >= 10 && currentY <= 25) {
      int trimW = map(currentY, 10, 25, 13, 0);
      if (trimW > 0) tft.fillRect(79 - trimW, currentY, trimW * 2, 1, COLOR_CHROME_LT);
    }
    if (currentY >= 10 && currentY <= 22) {
      int trimW = map(currentY, 10, 22, 10, 0);
      if (trimW > 0) tft.fillRect(79 - trimW, currentY, trimW * 2, 1, COLOR_BG);
    }

    if (currentY >= 10 && currentY <= 45) {
      tft.fillRect(112, currentY, 36, 1, COLOR_CHROME_LT);
      tft.fillRect(114, currentY, 32, 1, COLOR_GMC_RED);
    }
    if (currentY >= 18 && currentY <= 37) {
      tft.fillRect(122, currentY, 26, 1, COLOR_CHROME_LT);
      tft.fillRect(124, currentY, 24, 1, COLOR_BG);
    }
    
    if (currentY == 47) {
      tft.drawFastHLine(13, 47, 35, COLOR_CHROME_DK);
      tft.drawFastHLine(57, 47, 45, COLOR_CHROME_DK);
      tft.drawFastHLine(113, 47, 35, COLOR_CHROME_DK);
    }
  }
}

void drawGMCLogo() {
  tft.fillRect(12, 10, 38, 38, COLOR_BG);
  tft.fillRect(12, 10, 36, 8,  COLOR_CHROME_LT); 
  tft.fillRect(12, 10, 8,  36, COLOR_CHROME_LT); 
  tft.fillRect(12, 38, 36, 8,  COLOR_CHROME_LT); 
  tft.fillRect(40, 24, 8,  20, COLOR_CHROME_LT); 
  tft.fillRect(24, 24, 24, 8,  COLOR_CHROME_LT); 
  tft.fillRect(14, 12, 32, 4,  COLOR_GMC_RED);    
  tft.fillRect(14, 12, 4,  32, COLOR_GMC_RED);    
  tft.fillRect(14, 40, 32, 4,  COLOR_GMC_RED);    
  tft.fillRect(42, 26, 4,  16, COLOR_GMC_RED);    
  tft.fillRect(26, 26, 18, 4,  COLOR_GMC_RED);    
  tft.fillRect(20, 18, 28, 6,  COLOR_BG);         
  tft.fillRect(20, 32, 20, 6,  COLOR_BG);         
  tft.fillRect(20, 18, 2,  20, COLOR_CHROME_LT); 
  tft.fillRect(40, 32, 2,  6,  COLOR_CHROME_LT); 
  
  tft.fillRect(56, 10, 46, 36, COLOR_CHROME_LT);
  tft.fillRect(58, 12, 42, 32, COLOR_GMC_RED);
  tft.fillRect(68, 20, 22, 26, COLOR_CHROME_LT);
  tft.fillRect(70, 22, 18, 24, COLOR_BG);
  tft.fillTriangle(66, 10, 92, 10, 79, 26, COLOR_CHROME_LT);
  tft.fillTriangle(69, 10, 89, 10, 79, 23, COLOR_BG);

  tft.fillRect(112, 10, 36, 36, COLOR_CHROME_LT);
  tft.fillRect(114, 12, 32, 32, COLOR_GMC_RED);
  tft.fillRect(122, 18, 26, 20, COLOR_CHROME_LT);
  tft.fillRect(124, 20, 24, 16, COLOR_BG);
  
  tft.drawFastHLine(13, 47, 35, COLOR_CHROME_DK);
  tft.drawFastHLine(57, 47, 45, COLOR_CHROME_DK);
  tft.drawFastHLine(113, 47, 35, COLOR_CHROME_DK);
}

