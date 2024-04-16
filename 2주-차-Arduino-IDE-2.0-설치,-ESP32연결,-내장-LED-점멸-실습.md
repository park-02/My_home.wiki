목차
====================================
* Arduino IDE 설치방법
* ESP32연결 방법
* LED 점멸 실습
  * 실습내용
  * 소스코드
  * 실행
  * 결과
* 번외-시간을 바꾸면 어떻게 될까?
* 후기

Arduino IDE 2.0 설치방법
=============================
**1. 사이트에 들어가 줍니다.**

<https://www.arduino.cc/en/software>


<img src="https://github.com/park-02/My_home/assets/163229907/6d0a4770-a9ba-46b9-8555-1ee8c8177420.png" img width="500px" height="300px">

----------------------------------------
**2. JUST DOWNLOAD 눌러줍니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/2648d847-6ae8-4ba0-b8d3-e09f4d81b579.png" img width="500px" height="300px">

-----------------------------


**3. JUST DOWNLOAD 누르면 자동으로 다운로드 됩니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/7545c3f8-9afc-422f-967b-952954e04c8d.png" img width="500px" height="300px">

---------------------------------
**4. 다운로드가 완료되면 동의함을 눌러줍니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/0255d698-da5e-437e-b8d5-dac30f7717ad.png" img width="400px" height="300px">

-------------------------------------

**5. 전용에서 모든 사용자로 변경 후 다음 버튼을 눌러줍니다**

<img src="https://github.com/park-02/My_home/assets/163229907/7f4eef83-0ec9-4554-9dc3-d84819d11b9c.png" img width="400px" height="300px">

--------------------------------------

**5. 동의함을 눌러줍니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/29f844a7-bd58-4078-a24e-9c1d5c5de294.png" img width="400px" height="300px">

----------------------------------------

**6. 설치를 눌러줍니다**

<img src="https://github.com/park-02/My_home/assets/163229907/6ae641d4-4b28-4e22-b5dd-4b7bfe448a3c.png" img width="400px" height="300px">

-----------------------------------

**7. 설치가 끝나고 마침을 누르면 설치하기 4번이 더 뜨고 다 설치를 누르면 Arduino IDE가 자동으로 실행이 됩니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/63c73f9a-f140-4df0-8fc4-67beda3418a6.png" img width="400px" height="300px">


ESP32 연결
====================================

**1. 파일 -> 기본 설정을 들어갑니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/2a1f64be-13c0-4a7e-a0c5-73aa36d01f23.png" img width="300px" height="400px">

-------------------------------
**2. 에디터 빠른 제안 체크 후 추가 보드 관리자 URL에 "https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json" 입력해 줍니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/aa4d0cca-b439-47d5-8345-9aab833b9f3f.png" img width="600px" height="500px">

--------------------------

**3. 사이드 탭에서 보드 매니저 선택.**

<img src="https://github.com/park-02/My_home/assets/163229907/34371c48-b9ea-4cf1-b3d7-b2776fe1b53e.png" img width="400px" height="300px">

-------------------------------

**4. 필더 검색에 "esp32 검색 후 꼭 "esp32 by Espressif" 설치하기.**

<img src="https://github.com/park-02/My_home/assets/163229907/a71e6660-6096-4fc7-8e2a-e3132fbdac1b.png" img width="300px" height="500px">

----------------------------------------
**5. 아래 사이트에 들어가서 CP210x 드라이버 다운로드하고 압축을 풀어 줍니다.**

<https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads>

<img src="https://github.com/park-02/My_home/assets/163229907/34a2d610-6e85-43ef-9669-d0c3f6035477.png" img width="400px" height="300px">

--------------------------------

**6. 장치 관리자에 들어가 기타 장치 (CP2102 USB to UART Bridge Controller) 우클릭 후 드라이버 업데이트를 눌러 줍니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/d287459f-8755-41d1-978d-fec598b51748.png" img width="400px" height="300px">

-----------------------------------
**7. 내 컴퓨터에서 드라이버 찾아보기 .**

<img src="https://github.com/park-02/My_home/assets/163229907/3946d645-9a3a-476a-bd97-60f1fec7750c.png" img width="400px" height="300px">

-----------------------------------------------
**8. CP210x 드라이버 다운로드하고 압축 푼 파일을 찾아서 확인을 눌러 줍니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/c651dcd1-0a15-4bd7-9733-1728cffa41f3.png" img width="400px" height="300px">

---------------------------------------
**9. 다음을 눌러 주면 설치가 끝납니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/5e4c044a-2c26-4084-8164-b40440fa6ece" img width="400px" height="300px">

-----------------------------------------

**10. 보드 및 포트 선택에 들어갑니다.**

<img src="https://github.com/park-02/My_home/assets/163229907/90ea5312-c152-4c8c-b90c-8a4642f74d51" img width="400px" height="300px">

---------------------------------------
**11. 검색에 doit 검색 후 DOIT ESP32 DEVKIT V1 -> COM3 Serial Port(USB) -> 확인.**

<img src="https://github.com/park-02/My_home/assets/163229907/1146c2ea-4f9a-4d6a-b1a5-1269d0717190" img width="400px" height="300px">

--------------------------------

내장 LED 점멸 실습
==========================
### 실습내용

오늘 해볼 실습은 Arduino IDE를 활용하여 소스 코드를 작성하고 ESP32의 내장 LED가 일정 시간 동안 켜지고 꺼지는 것을 반복하는 것입니다.

### 소스코드

<pre><code>int LED_BLUE = 2; // LED가 연결된 핀 번호는 2입니다.   
   
void setup() {   
     
  pinMode(LED_BLUE, OUTPUT);   
}   


void loop() { // 반복 실행합니다.   
  digitalWrite(LED_BLUE, HIGH);  // LED를 켭니다.   
  delay(1000);    // 1초 동안 대기합니다.                  
  digitalWrite(LED_BLUE, LOW);   // LED를 끕니다.   
  delay(1000);    // 1초 동안 대기합니다.                     
}</pre></code>

* 이 코드는 setup() 함수에서 LED_BLUE 핀을 출력으로 설정하고, loop() 함수에서 LED를 1초 간격으로 깜박입니다. 처음에 LED가 켜지고 1초 후에 LED가 꺼지며, 다시 1초 후에 LED가 켜지고 이를 반복합니다.

### 실행
  * ESP32 보드를 컴퓨터에 연결합니다.
  * Arduino IDE에 소스코드를 컴파일하고 업로드합니다.
  * LED가 1초 간격으로 켜지고 꺼지는 것을 반복합니다.


https://github.com/park-02/My_home/assets/163229907/d5b75809-374b-4e0a-bc83-50d40909fe13

### 결과
  * LED가 1초 간격으로 켜지고 꺼지는 것을 확인합니다.
----------------------------------
번외-시간을 바꾸면 어떻게 될까?
===================================
1초가 아닌 3초와 0.5초도 해봤습니다.

소스코드

<pre><code>int LED_BLUE = 2; // LED가 연결된 핀 번호는 2입니다.   
   
void setup() {   
     
  pinMode(LED_BLUE, OUTPUT);   
}   


void loop() { // 반복 실행합니다.   
  digitalWrite(LED_BLUE, HIGH);  // LED를 켭니다.   
  delay(3000);    // 3초 동안 대기합니다.                  
  digitalWrite(LED_BLUE, LOW);   // LED를 끕니다.   
  delay(3000);    // 3초 동안 대기합니다.                     
}</pre></code>

https://github.com/park-02/My_home/assets/163229907/72fdfd71-add0-4bdc-810b-4ff309dd03f3

결과
  * LED가 3초 간격으로 켜지고 꺼지는 것을 확인합니다.
------------------------------------------
소스코드

<pre><code>int LED_BLUE = 2; // LED가 연결된 핀 번호는 2입니다.   
   
void setup() {   
     
  pinMode(LED_BLUE, OUTPUT);   
}   


void loop() { // 반복 실행합니다.   
  digitalWrite(LED_BLUE, HIGH);  // LED를 켭니다.   
  delay(500);    // 0.5초 동안 대기합니다.                  
  digitalWrite(LED_BLUE, LOW);   // LED를 끕니다.   
  delay(500);    // 0.5초 동안 대기합니다.                     
}</pre></code>



https://github.com/park-02/My_home/assets/163229907/b68b603b-7c9d-49e9-be6c-2247f89817de

결과
  * LED가 0.5초 간격으로 켜지고 꺼지는 것을 확인합니다.



후기
==============================

ESP32를 활용하여 내장 LED가 켜지고 꺼지는 동작을 확인하면서 LED 점멸 실습을 통해 기초적인 하드웨어와 소프트웨어 개념을 익히고, 하드웨어를 제어하는 것을 체험할 수 있었습니다. 이러한 실습을 통해 하드웨어 프로그래밍에 대한 지식을 습득하고, 앞으로 더 복잡하고 심화적인 내용에 도전해 보고 싶습니다.






