---
목차
*
---

# 기본 세팅
![image](https://github.com/user-attachments/assets/30376e9c-ff02-4ce2-9c7c-4f3e47ea3d6e)   
위 그림을 참고하여, 온습도 센서의 VCC를 2번 핀, DAT를 7번 핀, 그리고 GND를 9번 핀에 연결해주자. 연결은 실습 교재에 있는 암암 케이블을 이용해주자.   

또한, 실습에 앞서 라이브러리 설치를 위해 다음 두 명령어를 실행시켜주자.
```
pip3 install adafruit-circuitpython-dht
sudo apt-get install libgpiod2
```

설치가 완료되었다면 다음 단계로 가보자.

# 온습도 센서 값 읽어오기
모듈 연결은 위에서 했고, 이제 VNC Viewer를 열어서 Thonny에 다음 코드를 입력해주자.
```python
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)

while True:
    try:
        temperature_c = dhtDevice.temperature
        temperature_f = dhtDevice.temperature * (9/5) + 32
        humidity = dhtDevice.humidity
        print(
            "Temp: {:.1f} F / {:.1f} C     humidity: {}% ".format(
                temperature_f, temperature_c, humidity
                )
            )
    except RuntimeError as error:
        print(error.args[0])
        time.sleep(2.0)
        continue
    except Exception as error:
        dhtDevice.exit()
        raise error
        
    time.sleep(2.0)
```
별 거 없는 평범한 코드이다. 작동 방식은 DHT-11 센서에서 온도 및 습도 값을 읽어와 2초마다 출력해주는 방식이다. 한가지 주목해볼 점은, DHT-11이 반환하는 값은 섭씨 온도 기준이라서 temperature_f 변수에 9/5를 곱해준 후 32를 더해서 화씨 온도 또한 구현했다.
실행 결과는 다음과 같다.

https://github.com/user-attachments/assets/207ecfb9-6c8f-41dc-a691-91005628cecd

온습도 센서의 값을 잘 표시해 주는 것을 볼 수 있다.

# NodeRed로 읽어온 값 확인하기
우선 NodeRed를 설치하기 위해 터미널에 다음 명령어를 입력해주자. 만일 뭐가 잘 안된다 싶으면 'sudo apt update'를 입력해 라즈베리파이를 최신화 해주자.
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```
입력 후 나오는 질문에 모두 Y를 입력해주자. 설치에는 시간이 좀 걸릴 수도 있다.
설치가 완료되었다면 라즈베리파이 터미널에 "node-red"를 입력해서 실행시켜주고, 메인PC 브라우저에 "http://라즈베리파이IP:1880"을 입력하여 접속해주자.   
![image](https://github.com/user-attachments/assets/2e05dc55-0797-44f5-a160-e6cf082c117a)   
(처음 설치할 때 설정을 해두었다면 로그인 화면이 먼저 나온다.)
![image](https://github.com/user-attachments/assets/853653b1-c946-4e2f-bcd2-6deba2b6def2)   
그리고 우측 상단 메뉴에서 팔레트 관리를 들어가 설치 가능한 팔레트 탭에서 "node-red-contrib-dht-sensor"를 검색해 설치해준다.
![image](https://github.com/user-attachments/assets/c7b7ce86-7530-4a2d-92a5-9f9e6ced05df)   
(여기서 설치 에러가 발생한다면 "sudo npm install -g npm" 및 "sudo apt-get install build-essential"을 입력하여 npm 버전 확인 및 node-gyp를 설치해주자.)   

