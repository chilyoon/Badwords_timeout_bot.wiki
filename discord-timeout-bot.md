# 1. 디스코드 비속어 필터링 타임아웃 봇
디스코드내에 채팅창에서 비속어를 사용하게 된다면 봇이 비속어를 탐지하여 비속어를 사용한 유저에게 타임아웃을 적용하는 기능이다.
## 1.1 타임아웃의 기능
서버에 있는 관리자가 유저에게 타임아웃을 적용하게 된다면 다음과 같은 상태가 적용된다.
```
1. 채팅창에 채팅을 치거나 채팅에 반응할 수 없음
2. 음성 채널에 접속 불가
3. 기존에 음성 채널에 참가 중이었다면 자동으로 연결 해제
```
* 서버에 있는 유저를 우클릭하면 타임아웃을 할 수 있는 버튼이 있다.

![timeout](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/image/discord%20timeout.png)
* 타임아웃 시간 설정 화면

![duration](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/image/timeout%20duration.png)
* 타임아웃이 적용된 화면

![status1](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/image/timeout%20status1.PNG)
![status2](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/image/timeout%20status2.PNG)
## 1.2 비속어 필터링 기능
[word_decection.py](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/word_detection.py)에서 실행되며
```
korean_one = ['ㄱ','ㄲ','ㄴ','ㄷ','ㄸ','ㄹ','ㅁ','ㅂ','ㅃ','ㅅ',
              'ㅆ','ㅇ','ㅈ','ㅉ','ㅊ','ㅋ','ㅌ','ㅍ','ㅎ']
korean_two = ['ㅏ','ㅐ','ㅑ','ㅒ','ㅓ','ㅔ','ㅕ','ㅖ','ㅗ','ㅘ',
              'ㅙ','ㅚ','ㅛ','ㅜ','ㅝ','ㅞ','ㅟ','ㅠ','ㅡ','ㅢ','ㅣ']
korean_three = ['','ㄱ','ㄲ','ㄳ','ㄴ','ㄵ','ㄶ','ㄷ','ㄹ','ㄺ',
                'ㄻ','ㄼ','ㄽ','ㄾ','ㄿ','ㅀ','ㅁ','ㅂ','ㅄ','ㅅ',
                'ㅆ','ㅇ','ㅈ','ㅊ','ㅋ','ㅌ','ㅍ','ㅎ']
```
[WDLD.txt](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/WDLD.txt)에있는 비속어 리스트에 해당되는 비속어를 입력하게 되면 필터링에 걸쳐지게 된다.   
입력 받은 문자들을 위와 같이 단어를 하나씩 분해하여 탐색하기 때문에 우회적인 단어 입력들도 탐지가 가능하다.
* 우회적인 단어 입력 탐지 
  
![image](https://user-images.githubusercontent.com/102271634/169301684-dc2e6d9b-b9ae-4c58-8b72-06bbd5dc6591.png)


# 2. 프로그램 실행 방법
## 2.1 디스코드 봇 생성 방법
* [링크](https://discord.com/developers/applications)로 접속하여 New Application 버튼을 누른 뒤 원하는 이름을 설정하면 된다.
* New Application을 생성 완료 했다면 SETTINGS에 Bot으로 들어가서 Add Bot을 눌러 봇을 생성한다.
## 2.2 token 생성 파일
* Bot에 있는 TOKEN 번호를 생성하여 Copy 버튼을 눌러 복사 후 token.txt 파일을 생성하고 붙여넣으면 된다.

![token](https://github.com/chilyoon/timeout/blob/main/image/discord%20token.PNG)
## 2.3 실행하기
* 2.1과 2.2 모두 생성 완료 후 [timeout.py](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/timeout.py)를 실행하면 된다.

# 3. 추가 설정 기능
## 3.1 타임아웃 시간 변경 방법
* **$duration** 만 입력하게 되면 현재 duration의 값을 알 수 있다.

![duration default](https://user-images.githubusercontent.com/102271634/169523732-90812aab-8d63-42af-9c69-cc820aa53a78.png)
* **$duration s** 에서 **s**에 원하는 시간 초를 입력하게되면 원하는 시간으로 변경 가능하다.

![change duration](https://user-images.githubusercontent.com/102271634/169524556-7eb821b8-9121-451a-9673-b59a2f87a12f.png)

## 3.2 비속어 리스트 추가/제거 방법
[Badwords.txt](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/Badwords.txt)에 텍스트파일 내에 자세한 설명이 있으니 참고할 것.   
초성 비속어를 입력할 땐 $를 반드시 앞에 붙혀야 하며 비속어는 우회되는 단어를 적을 필요없이 기본형만 파일내에 추가하여 저장하면 된다.

# 4. 프로그램 실행 화면
* 총 3번의 카운트가 있으며 3번 이상 탐지될 시 타임아웃을 적용한다.

![count](https://user-images.githubusercontent.com/102271634/169525598-46310556-f1e2-4ed4-a173-db4f7ab1e6f4.png)
* 3번 이상 탐지 후 타임아웃 적용 장면

![timeout](https://user-images.githubusercontent.com/102271634/169525840-bb58ee22-339f-49a7-a54b-935dd08d4b08.png)
* 타임아웃 해제 후 타임아웃 해제 출력 메시지

![timeout remove](https://user-images.githubusercontent.com/102271634/169525897-a89b8130-0f41-40ac-8867-76a969f1df84.png)


# 5. 주의할 점
```
1. 디스코드 서버 관리자는 비속어 필터링이 되어도 타임아웃이 적용되지 않는다.
2. token.txt 파일이 없으면 실행이 안되니 반드시 생성해야 한다.
3. token 번호를 외부에 노출하게되면 다른 사람들도 봇을 수정할 수 있으니 주의할 것.
```

# 6. 사용 소스
 * [timeout](https://github.com/Junyoung-Shin-22/timeout)
 * [KoreanBadwordDetection](https://github.com/Seol7523/KoreanBadwordDetection)

# 7. 라이센스
[MIT LICENCE](https://github.com/chilyoon/Badwords_timeout_bot/blob/main/MITLicense.txt)