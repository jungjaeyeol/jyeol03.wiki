# 🔥 Firebase 특징 정리

[Firebase](https://firebase.google.com/)는 Google에서 제공하는 **백엔드 서비스 플랫폼**으로, 모바일 및 웹 애플리케이션 개발을 빠르고 쉽게 만들어 줍니다.

## ✅ 주요 특징

### 1. 실시간 데이터베이스 (Realtime Database & Firestore)
- 클라이언트 간 **실시간 데이터 동기화** 지원
- **오프라인 모드** 지원
- Firestore는 더 나은 쿼리 기능과 구조화된 데이터 모델 제공

### 2. 인증(Authentication)
- 이메일/비밀번호, Google, Facebook, Apple 등 다양한 **OAuth 기반 로그인** 제공
- **FirebaseUI**로 빠른 로그인 UI 구축 가능
- **Custom Authentication**도 지원

### 3. 호스팅(Hosting)
- 정적 웹사이트, SPA 배포에 적합
- **무료 SSL 인증서**, **CDN을 통한 빠른 배포**
- `firebase deploy` 명령어로 손쉽게 배포 가능

### 4. 클라우드 함수(Cloud Functions)
- Node.js 기반의 **서버리스 백엔드 코드** 실행
- 이벤트 기반 트리거 (예: DB 변경, 인증 이벤트 등)

### 5. 스토리지(Storage)
- Firebase Storage를 통해 **이미지, 동영상 등의 파일 업로드 및 다운로드** 지원
- Google Cloud Storage 기반, **확장성 뛰어남**

### 6. 애널리틱스(Analytics)
- 사용자의 앱 행동을 분석할 수 있는 **Firebase Analytics** 제공
- BigQuery와 연동해 **고급 분석 가능**

### 7. 푸시 알림(Cloud Messaging)
- **Firebase Cloud Messaging (FCM)**을 이용한 모바일 및 웹 푸시 알림 전송
- 대규모 메시지 브로드캐스트 가능

### 8. A/B 테스트 및 원격 구성(Remote Config)
- 앱 기능을 **실시간으로 조정하거나 테스트** 가능
- 코드 수정 없이 앱 설정 변경 가능

### 9. Crashlytics (크래시 리포팅)
- 실시간 **앱 크래시 추적 및 보고**
- 문제의 **우선순위 파악 및 빠른 대응**

## 🚀 장점 요약
- 서버 없이 앱 개발 가능 (**백엔드리스** 개발 환경)
- Google 인프라를 바탕으로 **확장성과 안정성** 제공
- 다양한 서비스가 **통합된 개발 환경** 제공

## ⚠️ 주의할 점
- 특정 기능(예: 클라우드 함수, 스토리지 등)은 **요금제가 초과될 수 있음**
- 복잡한 백엔드 로직에는 **한계가 있을 수 있음**

---

> Firebase는 MVP 개발, 프로토타입 제작, 소규모 프로젝트, 혹은 빠른 런칭이 필요한 앱에 매우 적합합니다.

# 🕒 NTP(Network Time Protocol) 특징 정리

**NTP(Network Time Protocol)**는 컴퓨터 시스템 간 **시간 동기화**를 위한 네트워크 프로토콜입니다. 인터넷 또는 로컬 네트워크 상에서 서버와 클라이언트의 시간을 정확하게 맞추기 위해 사용됩니다.

## ✅ 기본 개요
- 최초 개발: 1980년대, David L. Mills 박사에 의해 개발
- 현재 버전: **NTPv4**
- **UDP 포트 123번** 사용
- 마이크로초(µs) 단위의 정밀한 시간 동기화 가능

---

## 🔑 주요 특징

### 1. 계층 구조(Hierarchy: Stratum)
- NTP는 **Stratum(계층)** 구조로 서버를 구분함
- `Stratum 0`: GPS, 원자시계 등의 **시간 소스**
- `Stratum 1`: Stratum 0과 직접 연결된 서버
- `Stratum 2+`: 상위 Stratum 서버와 동기화되는 서버
- 계층이 높을수록 시간 정확도가 낮아짐

### 2. 고정밀 시간 동기화
- **수 밀리초(ms) 단위의 정확도**를 보장
- LAN 환경에서는 **<1ms 수준의 오차**도 가능

### 3. 클라이언트-서버 및 피어-투-피어(P2P) 구조 지원
- 클라이언트는 여러 NTP 서버와 동기화 가능
- **Peer 간에도 시간 동기화** 수행 가능

### 4. 네트워크 지연 보정
- **왕복 시간(RTT)**을 계산하여 네트워크 지연 보정
- **오차 보정 알고리즘**으로 정밀도 향상

### 5. 보안 기능 (기본 및 확장)
- 기본 NTP는 보안에 취약할 수 있음
- **NTS(Network Time Security)**: TLS를 이용한 보안 강화 (NTPv4 확장)

### 6. 시간 왜곡 감지 및 보정
- 시스템 클럭이 급격히 바뀌는 것을 감지하여, **점진적 시간 보정** 수행

---

## 📊 장점 요약
- 고정밀의 시간 동기화
- 수평적/계층적 구조로 확장성 우수
- 분산형 설계로 **장애 허용성과 안정성** 제공
- 오픈소스로 자유롭게 사용 가능

---

## ⚠️ 주의할 점
- 보안이 중요한 환경에서는 **기본 NTP 대신 NTS** 사용 권장
- 정확한 동기화를 위해서는 **신뢰성 높은 서버 선택** 필요
- **시스템 시간과의 충돌 또는 드리프트 문제** 발생 가능

---

> NTP는 분산 시스템, 보안 인증, 로그 정렬 등 **정확한 시간 기준이 필요한 시스템 전반에서 필수적인 프로토콜**입니다.

## 실습 1 (내장 LED on/off)

- **코드**

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://smd-4529c-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyCJd8fXprleu5Su34K9J1CE_GXVNyAd9n8"
#define WIFI_SSID "iPhone03"
#define WIFI_PASSWORD "jjy031024"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

- **결과**


https://github.com/user-attachments/assets/998a2177-16ce-44ac-b042-9f90b03ae7e4


## 실습 2 (빛 감지 센서 값)

- 코드

``` cpp
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```

- **결과**


https://github.com/user-attachments/assets/02a0e338-d675-44cb-9e36-2c72e3d145c4

## 실습 3 (빛 센서 값 로딩)

- 코드

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"  //"https://esp32-light-sensor-49d0d-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "your_firebase_auth"  //"AIzaSyDpwhvYS26vq2UowbTusA502vJucotAPMI"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```

- **결과**

<img src="https://github.com/user-attachments/assets/da1c4621-d439-4d0c-a6d8-ba999627eeef" width="700"/>

## 실습 4 (Firebase 데이터 활용)

- 코드

```cpp
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script>
    // 웹 앱의 Firebase 구성
    const firebaseConfig = {
        apiKey: "AIzaSyCJd8fXprleu5Su34K9J1CE_GXVNyAd9n8",
        authDomain: "smd-4529c-default-rtdb.firebaseapp.com",
        databaseURL: "https://smd-4529c-default-rtdb.firebaseio.com/",
        projectId: "esp32-light-sensor-85f51",
        storageBucket: "smd-4529c-default-rtdb.firebasestorage.app",
        messagingSenderId: "721015223837",
        appId: "1:721015223837:web:0c9616a69f289ad9faf8f4"
    };

    // Firebase 초기화
    firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    const auth = firebase.auth();
    const db = firebase.database();
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```

- **결과**

<img src="https://github.com/user-attachments/assets/e5ed4bcb-1c76-4f2d-a7c0-7989c5e44975" width="700"/>

## 실습 5 (html Firebase)

1. " https://firebase.google.com/docs/cli?hl=ko " CLI 바이너리를 설치한다.

- **결과**
<img src="https://github.com/user-attachments/assets/f80d236b-ad0c-4ea5-8dfa-014fa3ae9dac" width="700"/>

## 주의 할 점
- 첫 실습에서 `if (Firebase.RTDB.getInt(&firebaseData, "/ledState"))` 부분을 `if (Firebase.getInt(firebaseData, "/ledState"))` 으로 고쳐줘야 코드가 실행한다.

- 다섯 번째 실습에서 프로젝트 리스트에서 `Hosting : Configure files of...` Enter가 아닌 SpaceBar를 눌러야지 선택된다.
