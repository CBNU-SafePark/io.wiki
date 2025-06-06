```c
#include <Wire.h>

const uint8_t ledPins[] = {3, 4, 5, 6, 7, 8, 9, 10, 11, 12};  // LED 연결 핀
const uint8_t ledCount = sizeof(ledPins) / sizeof(ledPins[0]);

void setup() {
  // LED 핀 출력으로 설정
  for (uint8_t i = 0; i < ledCount; i++) {
    pinMode(ledPins[i], OUTPUT);
    digitalWrite(ledPins[i], LOW);  // 초기 상태는 꺼짐
  }

  Wire.begin(0x08);  // I2C slave address 0x08
  Wire.onReceive(receiveEvent);

  Serial.begin(9600);
  Serial.println("Arduino I2C LED Controller Ready");
}

void loop() {
  // 메인 루프는 I2C 이벤트만 처리
}

// Raspberry Pi에서 데이터 수신 이벤트
void receiveEvent(int howMany) {
  while (Wire.available() >= 2) {
    uint8_t ledIndex = Wire.read();
    uint8_t onOff = Wire.read();

    if (ledIndex >= ledCount) {
      Serial.print("Invalid LED index: ");
      Serial.println(ledIndex);
      continue;  // 다음 데이터 확인
    }

    Serial.print("LED ");
    Serial.print(ledIndex);
    Serial.print(" -> ");
    Serial.println(onOff ? "ON" : "OFF");

    digitalWrite(ledPins[ledIndex], onOff ? HIGH : LOW);
  }
}
```