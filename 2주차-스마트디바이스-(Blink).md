# 1. Arduino IDE 2.3.4 

### 1. Arduino IDE란?
- 아두이노 IDE(Arduino Integrated Development Environment)는 아두이노 보드를 프로그래밍할 수 있도록 도와주는 통합 개발 환경입니다. 아두이노 IDE는 코드 작성, 컴파일, 업로드 기능을 제공하여 쉽게 아두이노를 제어할 수 있도록 합니다.

### 2. Arduino IDE 2.3.4 설치
- Windows, Mac, Linux 버전을 다운로드하여 설치할 수 있습니다.
- Link: [아두이노 홈페이지](https://www.arduino.cc/en/software)

### 3. 아두이노 사용법
- 아두이노 IDE를 실행합니다.
- 새로운 스케치(Sketch) 파일을 생성합니다.
- 코드를 작성한 후 "검증(Verify)" 버튼을 눌러 오류를 확인합니다.
- 아두이노 보드를 USB로 연결한 후 "업로드(Upload)" 버튼을 눌러 코드를 업로드합니다.
- 시리얼 모니터(Serial Monitor)를 활용해 실행 결과를 확인할 수 있습니다.
- 아두이노 IDE File > Preferences (설정) > URLs 에 아래 코드를 붙여넣습니다. 
> https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
### 4. ESP32 다운로드
- 아두이노 화면 사이드에 Boards Manager 클릭 후 esp32 by Espressif Systems 검색 후 > 설치
- 도구에서 Board 선택후 "DOIT ESP32 DEVKIT V1" 선택하기

### 5. CP210x 다운로드
- [CP210x 홈페이지](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers) 
- 장치 관리자에서 연결되어 있는지 확인하기.

### 6. 실습 예제 실행하기 (Blink)

```cpp
void setup() {
  pinMode(13, OUTPUT); // Set pin 13 as an output
}

void loop() {
  digitalWrite(13, HIGH); // Turn the LED on
  delay(1000); // Wait for a second
  digitalWrite(13, LOW); // Turn the LED off
  delay(1000); // Wait for a second
}
```
- 위 코드를 실행하면 파란불이 깜빡거리며 실행된다.