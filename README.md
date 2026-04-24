# SMART-HOME-LIGHT
this source code to switch ON\OFF LAMP using RFID card 
#include <SPI.h>
#include <MFRC522.h>

#define SS_PIN 10
#define RST_PIN 9
#define RELAY_PIN 7

MFRC522 mfrc522(SS_PIN, RST_PIN);

byte allowedUID[4] = {0x73, 0x01, 0x06, 0x80};

bool lampState = false;
bool cardLocked = false;   // KEY FIX

void setup() {
  Serial.begin(9600);

  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, HIGH); // relay OFF (active LOW)

  pinMode(10, OUTPUT);
  digitalWrite(10, HIGH);

  SPI.begin();
  mfrc522.PCD_Init();

  Serial.println("Stable RFID Toggle System Ready...");
}

void loop() {

  // If no card in field → unlock system
  if (!mfrc522.PICC_IsNewCardPresent()) {
    cardLocked = false;
    return;
  }

  if (!mfrc522.PICC_ReadCardSerial()) return;

  bool match = true;

  Serial.print("UID: ");

  for (byte i = 0; i < mfrc522.uid.size; i++) {
    Serial.print(mfrc522.uid.uidByte[i], HEX);
    Serial.print(" ");

    if (mfrc522.uid.uidByte[i] != allowedUID[i]) {
      match = false;
    }
  }

  Serial.println();

  // Only trigger ONCE per card tap
  if (match && !cardLocked) {

    lampState = !lampState;

    if (lampState) {
      digitalWrite(RELAY_PIN, LOW);  // ON
      Serial.println("LAMP ON");
    } else {
      digitalWrite(RELAY_PIN, HIGH); // OFF
      Serial.println("LAMP OFF");
    }

    cardLocked = true; // lock until card removed
  }

  mfrc522.PICC_HaltA();
  mfrc522.PCD_StopCrypto1();
}
