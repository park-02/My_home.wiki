목차
======================================
* IoT(사물인터넷) 통신 프로토콜 이해
* IoT(사물인터넷) 통신 프로토콜 유형
* MQTT
* 실습[1]
* 실습[2]
* 실습[3]
* 실습[4]

----------------------------------
# 1. IoT(사물인터넷) 통신 프로토콜 이해

## 1.1 IoT(사물인터넷) 통신 프로토콜정의 
* IoT 통신 프로토콜은 디바이스 간의 원활한 대화를 가능하게 하는 언어 역할을 합니다. 이러한 프로토콜은 IoT 전체의 기반을 이루며 디바이스 간 데이터 교환의 원활한 흐름을 보장합니다.

## 1.2 IoT 생태에서의 중요성 
* 효율적인 통신 프로토콜은 연결성과 상호 운용성을 보장하며, 데이터 수집과 분석을 원활하게 합니다. 또한 보안과 개인 정보 보호를 강화하여 시스템의 안전성을 유지하며, 스마트 시티와 산업 자동화와 같은 응용 분야에서 중요한 역할을 합니다.

# 2 IoT(사물인터넷) 통신 프로토콜 유형

## 2.1 IoT(사물인터넷) 무선 통신 프로토콜

### Zigbee
* 저전력, 저비용, 짧은 거리 통신을 위한 무선 프로토콜로, 주로 스마트 홈 및 산업 자동화 분야에서 사용됩니다.
* Mesh 네트워크 구조를 사용하여 확장성과 안정성을 제공합니다.

### Bluetooth
* 근거리 무선 통신 기술로, 저전력 장치 간의 데이터 전송에 주로 사용됩니다.
* Bluetooth Low Energy(BLE) 버전은 센서 기반 응용 및 웨어러블 디바이스에서 널리 사용됩니다.

### Wi-Fi
* 널리 사용되는 무선 통신 기술로, 고속 데이터 전송이 가능합니다.
* 주로 스마트 홈 및 비즈니스에서 사용되며 데이터 집약적인 애플리케이션에 견고한 연결을 제공합니다.

### LoRaWAN
* 광역 네트워크에서 저전력 디바이스 간의 통신을 지원하는 무선 프로토콜입니다.
* 장거리 통신과 저전력 특성을 가지며, 센서 네트워크 및 스마트 시티와 같은 응용 분야에 널리 사용됩니다.

### Z-Wave
* 주로 스마트 홈 응용 분야에서 사용되는 저전력 무선 통신 기술로, Zigbee와 유사한 특성을 가지고 있습니다.
* Mesh 네트워크를 기반으로 하며, 저전력 소모 및 강력한 보안 기능을 갖추고 있습니다.


## 2.2 IoT(사물인터넷) 유선 통신 프로토콜
## MQTT
* MQTT(Message Queuing Telemetry Transport)는 경량 메시징 프로토콜로, IoT 환경에서 작은 장치들 간의 효율적인 통신을 지원합니다. 주로 Publish-Subscribe 모델을 사용하며, 클라이언트가 특정 주제(topic)에 메시지를 발행(publish)하면, 해당 주제를 구독(subscribe)한 다른 클라이언트가 이를 수신(receive)합니다.

![image](https://github.com/park-02/My_home/assets/163229907/82fd6c06-0023-4619-bf26-5b6950d93c60)

### publish/subscribe
* Pub : 주제(topic)에 발행하는 동작을 나타냅니다.
* Sub : 관심 주제(topic)를 구독(subscribe)하여 해당 주제로 발행된 메시지를 수신하는 동작을 나타냅니다.

### Broker
* 클라이언트들은 브로커에 연결하여 메시지를 발행하고 구독하며, 브로커는 이들 간의 통신을 중재합니다. 이를 통해 효율적인 메시지 전달과 관리가 가능해집니다.

### 다대다(N:N)
* 통신 지원합니다.

### 전송 프로토콜
* TCP, UDP



## CoAP

* CoAP(Constrained Application Protocol)는 제한된 장치와 네트워크 환경에서 동작하는 경량 프로토콜로, 인터넷의 사물인터넷(IoT) 환경에서 효율적인 통신을 위해 설계되었습니다. 주로 장치 간 통신 및 리소스 제어를 위해 사용됩니다.

![image](https://github.com/park-02/My_home/assets/163229907/c786e11a-c9b6-4000-81a1-2287e5f1f8ff)

### UDP 계층
* CoAP는 UDP를 사용하여 데이터를 전송하며, UDP 헤더의 포트 번호를 사용하여 통신을 식별합니다. 

### CoAP Transactions 계층
* 동기식 또는 비동기식으로 처리되며, 각 트랜잭션에 대해 고유한 ID를 할당하여 중복 패킷을 방지합니다. 이를 통해 요청과 응답 간의 상호 작용을 관리하고, 신뢰성 있는 통신을 지원합니다.

### CoAP REST
* REST 데이터 처리에서는 HTTP의 POST, GET, PUT, DELETE와 같은 메서드를 사용하여 각각 데이터 생성, 조회, 업데이트, 삭제를 수행합니다. 클라이언트는 요청 메서드를 이용하여 서버에 데이터 조작을 요청하고, 서버는 해당 동작을 수행한 후 적절한 응답을 반환합니다.

### 전송 프로토콜
* UDP



## MQTT CoAP 비교
![image](https://github.com/park-02/My_home/assets/163229907/f430441d-ed4a-4ffe-ad6e-c39c664ce328)

MQTT와 CoAP는 IoT 환경에 적합한 프로토콜이지만, 통신 모델에서의 근본적인 차이점이 있습니다.   

MQTT는 중앙 브로커를 통해 Publish-Subscribe, Many-To-Many 통신을 지원하며, 메시지를 발행한 클라이언트와 구독한 클라이언트 간의 효율적인 메시지 전달을 제공합니다. 이는 라이브 데이터를 위한 커뮤니케이션 버스에 적합합니다.

CoAP는 Request-Response, One-To-One 통신 모델을 기반으로 하며, 클라이언트와 서버 간의 상태 정보를 주고받는 데 적합합니다. 또한 REST 기반의 서비스 발견 기능을 제공하여, 클라이언트 연결 시 추가 작업을 최소화할 수 있습니다.

따라서 각 프로토콜은 서로 다른 특성을 가지고 있어서, IoT 서비스 개발 시에는 환경 및 요구사항에 맞게 적절한 프로토콜을 선택하여야 합니다.

NeoIDM은 MQTT와 CoAP를 모두 지원하는 IoT 플랫폼으로, 사용자는 각 디바이스 및 서비스의 특징에 맞게 프로토콜을 선택할 수 있으며, IoT 기술에 대한 관리와 운영은 NeoIDM이 담당하여 사용자는 편리하게 서비스를 운영할 수 있습니다.


# MQTT 추가설명

## MQTT
MQTT(Message Queueing Telemetry Transport)는 발행-구독(Publish-Subscribe) 기반의 메시지 송수신 프로토콜으로, 2016년 국제 표준화되었습니다. 이는 IoT와 같은 제한된 환경이나 대규모 트래픽 전송에 적합합니다. TCP/IP 위에서 동작하지만 매우 가벼우며, 통신 제약을 효과적으로 해결해줍니다. 이로 인해 Facebook Messenger와 우아한형제들(배달의 민족 서비스 기업) 등에서도 사용되었습니다. 그러나 가벼운 만큼 메시지 유형이나 서비스 품질(QoS)에는 제약이 있습니다.


## MQTT 특징


## 실습[1]

### 실습 내용

이번 실습에서는 ESP32를 사용하여 초음파 센서를 제어하고 거리를 측정하는 실습입니다.

### 준비물 

ESP32, ESP32 확장 실드, 초음파 센서

<img src="https://github.com/park-02/My_home/assets/163229907/bd28c4e3-1b89-4b0d-985d-176ae33d4fe7" img width="300px" height="150px">
<img src="https://github.com/park-02/My_home/assets/163229907/5f1c7cde-311f-4dee-87d2-738a872fbc41" img width="200px" height="100px">
<img src="https://github.com/park-02/My_home/assets/163229907/7a5e9325-1635-47e8-b5da-4fb233fc5eda" img width="150px" height="100px">


### 회로 연결

ESP32와 초음파 센서를 다음과 같이 연결합니다

초음파 센서 VCC 핀 -> ESP32 5V 핀  
초음파 센서 Trig 핀 -> ESP32 GPIO 핀 (예: GPIO 12)   
초음파 센서 Echo 핀 -> ESP32 GPIO 핀 (예: GPIO 14)   
초음파 센서 GND 핀 -> ESP32 GND 핀   

<img src="https://github.com/park-02/My_home/assets/163229907/44b2ec74-2a95-4f4a-93ab-cce5041da4ef" img width="700px" height="700px">

### 소스코드

<img src="https://github.com/park-02/My_home/assets/163229907/f780b631-e7fd-4681-bde7-9ede0f4d4a6b" img width="700px" height="700px">

* digitalWrite(trigPin, LOW); : 트리거 핀을 LOW로 초기화합니다.   
* delayMicroseconds(2); : 2 마이크로 초 대기합니다.  
* digitalWrite(trigPin, HIGH); : 트리거 핀을 HIGH로 설정하여 초음파를 송신합니다.
* delayMicroseconds(10);: 10 마이크로 초 동안 송신합니다.
* digitalWrite(trigPin, LOW); : 초음파 송신을 종료합니다.
* duration = pulseIn(echoPin, HIGH); : 에코 핀에서 초음파의 왕복 시간을 측정합니다.
* 거리를 계산하고 인치로 변환하여 시리얼 모니터에 출력합니다.






### 실행
  * ESP32 보드를 컴퓨터에 연결합니다.
  * Arduino IDE에 소스코드를 컴파일하고 업로드합니다.
![image](https://github.com/park-02/My_home/assets/163229907/7b749772-c690-4682-b656-d4a3eec9a117)

### 결과
위의 실행 결과는 시리얼 모니터에 표시된 센서로부터의 측정값입니다.
이는 초음파 센서가 성공적으로 거리를 측정하고, ESP32가 이를 시리얼 모니터에 출력합니다.

-----------------------------------
## 실습[2]
----------------------------
## 실습[3]

### 실습 내용

이번 실습에서는 ESP32를 사용하여 초음파 센서를 제어하고 거리를 측정하는 실습입니다.

### 준비물 

ESP32, ESP32 확장 실드, 능동부저


<img src="https://github.com/park-02/My_home/assets/163229907/bd28c4e3-1b89-4b0d-985d-176ae33d4fe7" img width="300px" height="150px">
<img src="https://github.com/park-02/My_home/assets/163229907/15d50b50-294e-411e-9fa7-d3d8c89b3a71" img width="100px" height="200px">
<img src="https://github.com/park-02/My_home/assets/163229907/7a5e9325-1635-47e8-b5da-4fb233fc5eda" img width="150px" height="100px">


### 회로 연결

ESP32와 능동부저를 다음과 같이 연결합니다

능동부저 S 핀 -> D2 S   
능동부저 V(+) 핀 -> D2 V(+)   
능동부저 G(-) 핀 -> D2 G(-)    
  

<img src="https://github.com/park-02/My_home/assets/163229907/76a057a2-a179-4f9c-810d-8519ea76ff70" img width="700px" height="700px">

### 소스코드


![image](https://github.com/park-02/My_home/assets/163229907/35ed32f7-a8e0-4d39-9622-c56e185f0ada)

* digitalWrite(buzzerPin, HIGH); : buzzerPin에 HIGH(전압이 가해진 상태)를 설정하여 부저를 켭니다.   
* delay(500);: 0.5초 동안 기다립니다.   
* digitalWrite(buzzerPin, LOW); : buzzerPin에 LOW(전압이 가해지지 않은 상태)를 설정하여 부저를 끕니다.   
* delay(1000); : 1초 동안 기다립니다.   


### 실행
  * ESP32 보드를 컴퓨터에 연결합니다.
  * Arduino IDE에 소스코드를 컴파일하고 업로드합니다.


https://github.com/park-02/My_home/assets/163229907/dc0a0ea8-e8ab-49d0-8b6d-43b4ec675e0d



### 결과   

ESP32 보드에서 부저 소리가 들릴 것입니다. 부저가 1초 간격으로 켜지고 꺼지는 것을 확인할 수 있습니다.

---------------------------
## 실습[4]

---------------------------
## 후기
