#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET    -1
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

#define TOUCH_PIN  D3  // Pin Sensor Sentuh
#define BUZZER_PIN D5  // Pin Buzzer

// Variabel Waktu & Deteksi Sentuhan
unsigned long touchStartTime = 0;
unsigned long lastTapTime = 0;
int tapCount = 0;
bool isTouching = false;
bool wasTouching = false;

// Mode Tampilan: 0 = Idle, 1 = Marah, 2 = Senang, 3 = Jam Digital
int currentMode = 0;
unsigned long modeTimer = 0;

// Variabel Simulasi Jam Digital
int hours = 10;
int minutes = 0;
int seconds = 0;
unsigned long lastClockTick = 0;

void setup() {
  pinMode(TOUCH_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    for(;;); // Berhenti jika OLED gagal terdeteksi
  }

  display.clearDisplay();
  drawIdleFace();
  display.display();
}

void loop() {
  updateClock();
  handleTouch();

  // Kembalikan ke wajah normal setelah 5 detik jika di mode ekspresi
  if ((currentMode == 1 || currentMode == 2) && (millis() - modeTimer > 5000)) {
    currentMode = 0;
    display.clearDisplay();
    drawIdleFace();
    display.display();
  } 
  else if (currentMode == 3) {
    drawDigitalClock();
  }
}

// ----------------------------------------------------
// Logika Deteksi Sentuhan (Tap 1x, Tap 3x, & Elus/Hold)
// ----------------------------------------------------
void handleTouch() {
  int touchState = digitalRead(TOUCH_PIN);

  // Saat pertama kali disentuh
  if (touchState == HIGH && !wasTouching) {
    touchStartTime = millis();
    isTouching = true;
    wasTouching = true;
  }

  // Saat sentuhan dilepas
  if (touchState == LOW && wasTouching) {
    unsigned long touchDuration = millis() - touchStartTime;
    wasTouching = false;
    isTouching = false;

    // Jika disentuh/dielus lama (> 700 ms) -> Ekspresi SENANG
    if (touchDuration >= 700) {
      triggerHappy();
      tapCount = 0;
      return;
    } 
    // Jika sentuhan singkat (Tap)
    else {
      tapCount++;
      lastTapTime = millis();
    }
  }

  // Evaluasi jumlah tap setelah jeda 350 ms dari tap terakhir
  if (tapCount > 0 && (millis() - lastTapTime > 350) && !isTouching) {
    if (tapCount == 1) {
      triggerAngry();      // 1 Tap -> MARAH
    } else if (tapCount >= 3) {
      triggerClock();      // 3 Tap -> JAM DIGITAL
    }
    tapCount = 0;
  }
}

// ----------------------------------------------------
// Aksi Ekspresi & Suara
// ----------------------------------------------------
void triggerAngry() {
  currentMode = 1;
  modeTimer = millis();
  display.clearDisplay();
  drawAngryFace();
  display.display();
  
  // Suara Buzzer Marah (Nada Rendah & Cepat)
  tone(BUZZER_PIN, 150, 150);
  delay(180);
  tone(BUZZER_PIN, 100, 300);
}

void triggerHappy() {
  currentMode = 2;
  modeTimer = millis();
  display.clearDisplay();
  drawHappyFace();
  display.display();

  // Suara Buzzer Senang (Nada Ceria)
  tone(BUZZER_PIN, 523, 100); // C5
  delay(120);
  tone(BUZZER_PIN, 659, 100); // E5
  delay(120);
  tone(BUZZER_PIN, 784, 150); // G5
}

void triggerClock() {
  currentMode = 3;
  // Suara Notifikasi Jam
  tone(BUZZER_PIN, 880, 100);
}

// ----------------------------------------------------
// Gambar Ekspresi & Jam pada OLED
// ----------------------------------------------------
void drawIdleFace() {
  // Mata Normal
  display.fillCircle(38, 32, 12, SSD1306_WHITE);
  display.fillCircle(90, 32, 12, SSD1306_WHITE);
  // Mulut Datar
  display.fillRect(54, 48, 20, 4, SSD1306_WHITE);
}

void drawAngryFace() {
  // Mata Marah
  display.fillCircle(38, 36, 10, SSD1306_WHITE);
  display.fillCircle(90, 36, 10, SSD1306_WHITE);
  
  // Alis Miring (Marah)
  display.drawLine(20, 20, 48, 30, SSD1306_WHITE);
  display.drawLine(20, 21, 48, 31, SSD1306_WHITE);
  display.drawLine(108, 20, 80, 30, SSD1306_WHITE);
  display.drawLine(108, 21, 80, 31, SSD1306_WHITE);
  
  // Mulut Cemberut
  display.drawTriangle(54, 52, 74, 52, 64, 44, SSD1306_WHITE);
}

void drawHappyFace() {
  // Mata Lengkung Senang (^ ^)
  display.drawCircle(38, 32, 12, SSD1306_WHITE);
  display.fillRect(24, 32, 28, 14, SSD1306_BLACK);
  
  display.drawCircle(90, 32, 12, SSD1306_WHITE);
  display.fillRect(76, 32, 28, 14, SSD1306_BLACK);

  // Mulut Senyum
  display.drawCircle(64, 42, 10, SSD1306_WHITE);
  display.fillRect(52, 32, 24, 11, SSD1306_BLACK);
}

void drawDigitalClock() {
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(30, 10);
  display.print("JAM DIGITAL");

  display.setTextSize(2);
  display.setCursor(16, 32);
  
  char timeStr[10];
  sprintf(timeStr, "%02d:%02d:%02d", hours, minutes, seconds);
  display.print(timeStr);
  display.display();
}

void updateClock() {
  if (millis() - lastClockTick >= 1000) {
    lastClockTick = millis();
    seconds++;
    if (seconds >= 60) {
      seconds = 0;
      minutes++;
      if (minutes >= 60) {
        minutes = 0;
        hours = (hours + 1) % 24;
      }
    }
  }
}
