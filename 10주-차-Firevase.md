목차
=============================
* 실습[1]
* 실습[2]
* 실습[3]
* 실습[4]
------------------------
## 실습[1]

### Firebase 프로젝트 만들기
* 1 Firebase 콘솔(https://console.firebase.google.com/) 에 Google 계정을 사용하여 회원가입합니다.

![123123](https://github.com/park-02/My_home/assets/163229907/c63c96f3-1dfa-41bb-92e7-8589a2c74a13)

* 2 위에 화면에 시작하기를 누르고 "프로젝트 만들기"를 선택합니다.

![123123](https://github.com/park-02/My_home/assets/163229907/6d411823-fd5a-4837-a870-3de5e7ee33de)

* 3 프로젝트 이름을 입력한 후, 계속 진행합니다.

<img src="https://github.com/park-02/My_home/assets/163229907/4218a965-1c0c-4f06-81f5-0bc02b88f746" img width="400px" height="450px">
<img src="https://github.com/park-02/My_home/assets/163229907/5a2ff63a-14db-402a-b0eb-e76641e05eb6" img width="400px" height="450px">

### Realtime Database 설정

* 1 Firebase 콘솔에서 "빌드 > Realtime Database" 섹션으로 이동한 후 "데이터베이스 만들기"를 클릭하면 Firebase 프로젝트에 Realtime Database가 만들어집니다. 

![123123](https://github.com/park-02/My_home/assets/163229907/1a1f8c10-94f4-41bf-9ec1-040a1fab3029)
![123123](https://github.com/park-02/My_home/assets/163229907/649ce9d3-0f56-4aff-9cbb-d37821598302)

* 2 Firebase 콘솔에서 Realtime Database를 만든 후, 데이터베이스의 위치를 설정하고 테스트 모드로 사용 설정해야 합니다.

![123123](https://github.com/park-02/My_home/assets/163229907/f747f9f4-cb89-4647-8e3f-30bdda4ce697)
![123123](https://github.com/park-02/My_home/assets/163229907/d08a5396-5177-4672-b433-678c1152a5bb)

* 3 데이터베이스 URL 확인 및 복사: Firebase 콘솔에서 "프로젝트 개요" 페이지로 이동하여 Realtime Database 섹션을 찾습니다. 거기에서 데이터베이스 URL을 확인하고 복사합니다.

![123123](https://github.com/park-02/My_home/assets/163229907/a704c2bf-81f6-4d2a-94a6-3a6c0209655a)


* 3-1 읽기 및 쓰기 규칙 설정: Firebase 콘솔에서 "규칙" 탭으로 이동하여 데이터베이스 보안 규칙을 설정합니다. 예를 들어, 다음과 같이 읽기 및 쓰기 규칙을 설정할 수 있습니다.   
{   
  "rules": {   
    ".read": true,   
    ".write": true   
  }   
}   
   
![123123](https://github.com/park-02/My_home/assets/163229907/c1377993-700f-45cc-8249-dc2e42d99f3b)

### Firebase 인증 등록

* 1 Firebase 콘솔의 "빌드 → Authentication" 섹션으로 이동하여 시작하기를 클릭합니다.

![123123](https://github.com/park-02/My_home/assets/163229907/b162b743-72a7-476f-983d-7868976f62d6)
![123123](https://github.com/park-02/My_home/assets/163229907/1d738976-e201-46cb-992e-3526fba8e2f4)

* 2 익명(Anonymous) 방식을 선택하고 사용 설정을 On하여 줍니다.

![123123](https://github.com/park-02/My_home/assets/163229907/f7d1b8ee-21f5-4438-b51e-9c5da7dfac9a)
![123123](https://github.com/park-02/My_home/assets/163229907/8e577e52-0dc7-46e6-a3fd-b51b7390fd65)

### WEB API KEY 받기

* 1 "프로젝트 설정"으로 이동합니다. 탭에서 웹 API 키를 확인하고 복사해 둡니다.

![123123](https://github.com/park-02/My_home/assets/163229907/04c86513-8879-443a-84b8-8692a875b255)
![123123](https://github.com/park-02/My_home/assets/163229907/e0730509-d088-49de-bdd6-03dba2ad808c)

### 라이브러리 설치

* 1 “Firebase ESP32 Client by Mobizt”를 검색하고 설치합니다.

![123123](https://github.com/park-02/My_home/assets/163229907/4a9adf46-1535-4dd9-8072-dd241d559774)


## 준비물

* ESP32, ESP32 확장 실드

<img src="https://github.com/park-02/My_home/assets/163229907/bd28c4e3-1b89-4b0d-985d-176ae33d4fe7" img width="300px" height="150px">

## 소스코드

![123123](https://github.com/park-02/My_home/assets/163229907/21ebb74b-569f-4d50-a61d-526ab7c8aede)

![123123](https://github.com/park-02/My_home/assets/163229907/b0c0e904-c468-42bf-8df7-440ac9152580)

![123123](https://github.com/park-02/My_home/assets/163229907/2c1f4174-50f3-480f-9509-bbaa501b1141)




## 실행

* ESP32 보드를 컴퓨터에 연결합니다.
* Arduino IDE에 소스코드를 컴파일하고 업로드합니다.


## 결과
