---
목차
* 라즈베리5 Pin Map
* LED에 대한 간단한 이해
* LED 점등
* 풀업 저항과 풀다운 저항
* 풀업 저항을 사용하여 버튼을 눌러 LED 점등하기
* 풀다운 저항을 사용하여 버튼을 눌러 LED 점등하기
---
# 라즈베리5 Pin Map
라즈베리 파이에는 수많은 핀이 존재하는데, 아래 사진은 그 핀을 정리해둔 Map이다.   
![image](https://github.com/user-attachments/assets/fcd6a381-71f5-4870-a513-f742d848ce7d)   
# LED에 대한 간단한 이해
LED 소자는 다음과 같이 생겼는데,
![image](https://github.com/user-attachments/assets/e8dbda35-2917-4550-9e5c-f5b00b1febef)   
위 사진처럼 긴쪽이 +, 짧은 쪽이 - 극성을 가진다. 다른 종류의 LED도 있는데, 아래 사진을 참고하자.
![image](https://github.com/user-attachments/assets/f370eccf-fe41-40bd-b46f-843daae01969)   
   
추가로, LED 직렬 저항 계산식은 다음과 같다.
![image](https://github.com/user-attachments/assets/a3fa3b3b-7e61-4153-a772-6b084871df5f)   
# 브레드 보드에 대한 간단한 이해
브레드 보드는 다음과 같이 생긴 보드이다. 빵을 닮아서 빵판이라고도 한다.
![image](https://github.com/user-attachments/assets/894e019e-40ff-4cca-b3ae-161ec79fe21f)   
위 사진에서 같은 색의 줄끼리 같은 전류가 흐른다. 이를 염두에 두고 회로 연결을 하도록 하자.
# LED 점등
우선, 회로도는 다음과 같다.
![image](https://github.com/user-attachments/assets/70c82d67-162e-4c16-9b70-a0fd3050f57a)   
그리고 예제코드는 다음과 같다. (라즈베리 파이에서 Thonny를 열어서 작성해주자.)
```python
from gpiozero import LED

led=LED(12) # LED 핀 OUTPUT 지정: GPIO 12

# 무한반복
while True:
  number_input=int(input("Enter 0 or 1:")) # 코드 실행 시 Enter 0 or 1: 출력

  if number_input==1: # 1입력시 LED ON
    led.on()
    print("P1 on -> led1 on")
  if number_input==0: # 0입력시 LED OFF
    led.off()
    print("P1 off -> led1 off")
```
실행 결과는 다음 영상과 같다.

https://github.com/user-attachments/assets/03243c24-f8c6-47e1-8d13-0e1a5ed9e568

(1을 입력 시 LED가 켜지고, 0을 입력시 LED가 꺼지는 모습)

# 풀업 저항과 풀다운 저항
다음은, 풀업, 풀다운 저항에 대해 알아보자.   
우선 GPT의 요약 설명은 다음과 같다.   

>  풀업(pull-up) 저항과 풀다운(pull-down) 저항은 전자 회로에서 디지털 입력의 상태를 안정적으로 결정하기 위해 사용됩니다. 주로 로직 회로나 마이크로컨트롤러와 같은 디지털 장치에서 입력 신호가 "확실한" 상태를 유지하도록 돕는 역할을 합니다. 두 개념 모두 전압 레벨을 제어하는 데 도움을 줍니다.
>
>  1. 풀업 저항 (Pull-up Resistor)
>  풀업 저항은 디지털 입력을 기본적으로 높은 상태(High, 논리 1)로 유지하기 위해 사용됩니다. 만약 외부에서 신호가 입력되지 않거나 스위치가 열려 있을 때, 입력이 떠 있는 상태(floating)가 되어 불안정하게 변할 수 있습니다. 풀업 저항은 이를 방지하기 위해 입력을 전원(Vcc)에 연결해주어 기본적으로 논리 1을 나타내도록 만듭니다.
>
>  작동 원리: 입력이 풀업 저항에 의해 Vcc에 연결되고, 외부에서 신호가 있을 때만 0V(GND)로 떨어집니다.
>  용도: 버튼, 스위치 등에서 신호가 없을 때 논리 1로 유지하고, 신호가 들어올 때 논리 0으로 변하는 경우에 자주 사용됩니다.   
> 
>  2. 풀다운 저항 (Pull-down Resistor)
>  풀다운 저항은 디지털 입력을 기본적으로 낮은 상태(Low, 논리 0)로 유지하기 위해 사용됩니다. 풀업 저항과 비슷하게, 외부 신호가 없을 때 입력이 떠서 불안정해지는 것을 방지하고, 기본적으로 GND에 연결되어 입력을 논리 0으로 만듭니다. 외부 신호가 입력되면 논리 1로 변할 수 있게 해줍니다.
>
>  작동 원리: 입력이 풀다운 저항에 의해 GND에 연결되고, 외부에서 신호가 있을 때만 전원(Vcc)으로 상승합니다.   
>  용도: 버튼이나 스위치가 눌리지 않았을 때 논리 0으로 유지하고, 눌렸을 때만 논리 1로 변하는 회로에 자주 사용됩니다.  
>  
>  요약   
>  풀업 저항: 디지털 입력을 기본적으로 High(1)로 유지.   
>  풀다운 저항: 디지털 입력을 기본적으로 Low(0)로 유지.   
>  이들은 모두 입력이 떠(floating) 있는 상태를 방지하기 위해 사용되며, 안정적인 동작을 보장하는 역할을 합니다.   

교재에서 설명하는 풀업, 풀다운 저항은 다음과 같은 그림으로 요약된다.   
![image](https://github.com/user-attachments/assets/186857ce-4ab1-4437-b9b9-f5869c24ae46)
![image](https://github.com/user-attachments/assets/c3c5feb0-9720-4692-8c68-81657bbb7247)

본 실습에서는 스위치 사용 시 플로팅 현상이 발생할 수 있어서 풀업, 풀다운 저항을 사용한다.
# 풀업 저항을 사용하여 버튼을 눌러 LED 점등하기
이번에는 풀업 저항을 이용해 LED를 점등해보자. 회로도는 다음과 같다.   
![image](https://github.com/user-attachments/assets/d7c6cac6-60c6-4fda-8c5c-e3df9f25dcdb)   
다음으로 소스코드
```python
from gpiozero import LED
from gpiozero import Button
from time import sleep

led=LED(21)
switch=Button(20)
pullup=LED(16)

while True:
    pullup.on()
    
    if switch.is_pressed:
        led.on()
    else:
        led.off()
```

https://github.com/user-attachments/assets/95103a9e-3e36-419d-817a-b8e1aae5f5ca

실행 결과는 다음과 같다. 버튼을 누르면 켜지고 손을 떼면 꺼지는 것을 확인할 수 있다.
# 풀다운 저항을 사용하여 버튼을 눌러 LED 점등하기
작동 방식은 위와 같다. 회로도, 소스코드 및 실행 결과이다.   
![image](https://github.com/user-attachments/assets/996f501c-ff93-434d-8f1e-1121bf40f1c8)

```python
from gpiozero import LED
from gpiozero import Button
from time import sleep

led=LED(21)
switch=Button(20)
pulldown=LED(16)

while True:
    pulldown.off()
    
    if switch.is_pressed:
        led.off()
    else:
        led.on()
```

https://github.com/user-attachments/assets/3cf3fca5-e99d-4fe1-9c5b-ac9c211be9a7

풀업 저항을 이용했을 때와 크게 다르진 않다.
