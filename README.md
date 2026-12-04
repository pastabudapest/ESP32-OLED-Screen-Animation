# ESP32-OLED-Screen-Animation

component 
-ESP32DEVKIT V1
-0.96 OLED I2C

link on youtube
https://youtube.com/shorts/AvLXsyVu78I?si=M_7NbHO88a8naREw

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <U8g2lib.h>

// ===================== OLED DISPLAY CONFIG =====================
#define SCREEN_WIDTH   128
#define SCREEN_HEIGHT  64
#define OLED_SDA       21
#define OLED_SCL       22

U8G2_SSD1306_128X64_NONAME_F_HW_I2C u8g2(U8G2_R0, U8X8_PIN_NONE);

// ===================== ANIMATION SETTINGS =====================
const float     EASING        = 0.25;
const float     ROUNDNESS     = 0.45;
const unsigned long FRAME_MS  = 33;

const float EYE_CY    = 26;
const float MOUTH_CY  = 55;

bool isBlinking = false;

// ===================== SHAPE STRUCT (EYE / MOUTH) =====================
struct Eye {
  float x, y, w, h;
  float tx, ty, tw, th;
  float ox, oy;

  bool blinks = true;

  void snap() {
    x = tx + ox;
    y = ty + oy;
    w = tw;
    h = th;
  }

  void update() {
    float targetHeight = (blinks && isBlinking) ? 2 : th;

    x += (tx + ox - x) * EASING;
    y += (ty + oy - y) * EASING;
    w += (tw - w) * EASING;
    h += (targetHeight - h) * EASING;
  }

  void draw() {
    int ww = max(2, (int)roundf(w));
    int hh = max(2, (int)roundf(h));

    int left = (int)roundf(x - w / 2.0f);
    int top  = (int)roundf(y - h / 2.0f);

    left = constrain(left, 0, SCREEN_WIDTH  - ww);
    top  = constrain(top,  0, SCREEN_HEIGHT - hh);

    int minSide = min(ww, hh);
    int r = (int)(minSide * ROUNDNESS);
    r = min(r, minSide / 2 - 1);
    if (r < 0) r = 0;

    u8g2.drawRBox(left, top, ww, hh, r);
  }
};

// ===================== FACE PARTS =====================
Eye leftEye, rightEye, mouth;

// ===================== EMOTION TYPE =====================
enum Emotion {
  NEUTRAL,
  HAPPY,
  SAD,
  SURPRISED,
  SLEEPY,
  ANGRY
};
Emotion currentEmotion = NEUTRAL;

// ===================== TIMER VARIABLES =====================
unsigned long lastActionTime  = 0;
unsigned long actionInterval   = 2000;

unsigned long lastBlinkTime   = 0;
unsigned long blinkInterval    = 3000;

unsigned long lastFrameTime   = 0;

// ===================== FUNCTION PROTOTYPES =====================
void setEmotion(Emotion emo);
void setEyeTargets(float lx, float ly, float lw, float lh,
                   float rx, float ry, float rw, float rh);
void setMouthTargets(float x, float y, float w, float h);
void saccade();

// ===================== SETUP =====================
void setup() {
  Serial.begin(115200);
  delay(250);

  Wire.begin(OLED_SDA, OLED_SCL);
  Wire.setClock(400000);

  u8g2.begin();
  randomSeed(esp_random());

  mouth.blinks = false;
  setEmotion(NEUTRAL);

  leftEye.snap();
  rightEye.snap();
  mouth.snap();

  Serial.println("ESP32 Robot Face Started!");
}

// ===================== MAIN LOOP =====================
void loop() {
  unsigned long currentMillis = millis();

  // Auto blink
  if (!isBlinking && currentMillis - lastBlinkTime > blinkInterval) {
    isBlinking = true;
    lastBlinkTime = currentMillis;
    blinkInterval = random(2000, 6000);
  }
  else if (isBlinking && currentMillis - lastBlinkTime > 150) {
    isBlinking = false;
    lastBlinkTime = currentMillis;
  }

  // Random eye movement / change emotion
  if (currentMillis - lastActionTime > actionInterval) {
    lastActionTime = currentMillis;
    actionInterval = random(1500, 4000);

    int action = random(100);
    if (action < 40) {
      saccade();
    }
    else {
      int nextEmotion = random(0, 6);
      setEmotion((Emotion)nextEmotion);
    }
  }

  // Render animation frame
  if (currentMillis - lastFrameTime >= FRAME_MS) {
    lastFrameTime = currentMillis;

    leftEye.update();
    rightEye.update();
    mouth.update();

    u8g2.clearBuffer();
    leftEye.draw();
    rightEye.draw();
    mouth.draw();
    u8g2.sendBuffer();
  }
}

// ===================== SET FACE EMOTION =====================
void setEmotion(Emotion emo) {
  currentEmotion = emo;

  float cy = EYE_CY;
  float lx = (SCREEN_WIDTH / 2) - 24;
  float rx = (SCREEN_WIDTH / 2) + 24;
  float mx = SCREEN_WIDTH / 2;
  float my = MOUTH_CY;

  leftEye.ox = leftEye.oy = 0;
  rightEye.ox = rightEye.oy = 0;
  mouth.ox = mouth.oy = 0;

  switch (emo) {
    case NEUTRAL:
      setEyeTargets(lx, cy, 24, 40, rx, cy, 24, 40);
      setMouthTargets(mx, my, 16, 4);
      break;

    case HAPPY:
      setEyeTargets(lx, cy - 6, 28, 20, rx, cy - 6, 28, 20);
      setMouthTargets(mx, my, 30, 9);
      break;

    case SAD:
      setEyeTargets(lx + 4, cy + 8, 20, 24, rx - 4, cy + 8, 20, 24);
      setMouthTargets(mx, my + 1, 12, 4);
      break;

    case SURPRISED:
      setEyeTargets(lx, cy - 6, 20, 44, rx, cy - 6, 20, 44);
      setMouthTargets(mx, my + 1, 10, 11);
      break;

    case SLEEPY:
      setEyeTargets(lx, cy + 12, 24, 8, rx, cy + 12, 24, 8);
      setMouthTargets(mx, my + 1, 8, 3);
      break;

    case ANGRY:
      setEyeTargets(lx + 8, cy + 4, 22, 22, rx - 8, cy + 4, 22, 22);
      setMouthTargets(mx, my, 22, 3);
      break;
  }
}

// ===================== RANDOM EYE JUMP =====================
void saccade() {
  float offsetX = random(-12, 13);
  float offsetY = random(-8, 9);

  leftEye.ox  = rightEye.ox = offsetX;
  leftEye.oy  = rightEye.oy = offsetY;
  mouth.ox    = offsetX * 0.5f;
  mouth.oy    = 0;
}

// ===================== SET EYE POSITION & SIZE =====================
void setEyeTargets(float lx, float ly, float lw, float lh,
                   float rx, float ry, float rw, float rh) {
  leftEye.tx  = lx;
  leftEye.ty  = ly;
  leftEye.tw  = lw;
  leftEye.th  = lh;

  rightEye.tx = rx;
  rightEye.ty = ry;
  rightEye.tw = rw;
  rightEye.th = rh;
}

// ===================== SET MOUTH POSITION & SIZE =====================
void setMouthTargets(float x, float y, float w, float h) {
  mouth.tx = x;
  mouth.ty = y;
  mouth.tw = w;
  mouth.th = h;
}
