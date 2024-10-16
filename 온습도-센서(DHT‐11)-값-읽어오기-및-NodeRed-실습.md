---
목차
* [기본 세팅](#기본-세팅)
* [온습도 센서 값 읽어오기](#온습도-센서-값-읽어오기)
* [NodeRed로 읽어온 값 확인하기](#nodered로-읽어온-값-확인하기)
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

그 다음 노드들을 다음사진과 같이 배치해주자. 왼쪽부터 각각 inject노드, exec노드, debug노드이다.   
![image](https://github.com/user-attachments/assets/d7582169-7a77-4d21-95b3-ce3380856e9b)   
각 노드들의 설정은 다음과 같다. 우선 inject노드는 2초마다 반복되도록 한다.   
![image](https://github.com/user-attachments/assets/8557b622-caad-4ad8-8778-31d268cc5cb0)   
다음으로 exec 노드는 { 커맨드: python3, 추가 인수: (자신이 설정한 경로)/(파이썬 파일), 출력: 상관없음 }으로 설정해주자.   
![image](https://github.com/user-attachments/assets/2619e678-8613-4582-a39b-44d63ef18ec3)   
마지막으로 debug 노드는 사진과 같이 설정해주자.   
![image](https://github.com/user-attachments/assets/10c0d00e-e240-42a2-85ae-97c7a7e4a5f3)   

다음은 소스코드다.
```python
import time
import board
import adafruit_dht
import json

def read_sensor():
    try:
        dhtDevice = adafruit_dht.DHT11(board.D4)
        temperature_c = dhtDevice.temperature
        temperature_f = temperature_c * (9 / 5) + 32
        humidity = dhtDevice.humidity
        
        return json.dumps({
            "temperature_c": round(temperature_c, 1),
            "temperature_f": round(temperature_f, 1),
            "humidity": humidity
        })
    except RuntimeError as error:
        return json.dumps({"error": str(error)})
    except Exception as error:
        return json.dumps({"error": f"Unexpected error: {str(error)}"})
    finally:
        dhtDevice.exit()

print(read_sensor())
```
(이 코드를 짜주신 김선영 학생께 감사드립니다.)   

이 코드를 실행시킬 파이썬 코드에 입력후 저장해준 다음, 터미널에서 node-red를 실행하면 다음과 같은 실행결과를 얻을 수 있다.   
![image](https://github.com/user-attachments/assets/800406b0-0dae-4f3d-870a-7cbb2b507c0e)   
![image](https://github.com/user-attachments/assets/675f0fa7-3045-478a-8cdc-95c513a544ec)   
터미널과 node-red의 디버그창에 잘 뜨는 것을 알 수 있다.

