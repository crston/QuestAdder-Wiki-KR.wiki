텍스트에 특별한 효과를 주고 싶다면?
이 내용을 참고하세요!


## 색상 지정
![1](https://github.com/toxicity188/QuestAdder/assets/114675706/32aa3c6d-a48c-4a2d-9c51-f3e358219791)
```  
test-dialog-1:
  talk:
    - <color:yellow>Hello world!
```
텍스트에 색상을 지정하고 싶다면 이렇게!! **<color:색상 이름>**
## HEX 색상 지정
![2](https://github.com/toxicity188/QuestAdder/assets/114675706/7f2d2cb3-d831-42ab-82ee-adb448f69818)  
```
test-dialog-1:
  talk:
    - <color:#FFD800>Hello world!
```
텍스트에 HEX 색상을 지정하고 싶다면 이렇게!! **<color:#hex(six char)>**
## 텍스트 효과
![4](https://github.com/toxicity188/QuestAdder/assets/114675706/5a6638c1-a1b7-4017-8aaf-1c81f6e80e9d)  
```
test-dialog-1:
  talk:
    - <decoration:bold,italic>Hello world!

```
텍스트 효과를 변경하고 싶다면 이렇게!! **<<decoration:dec1,dec2>>**

사용 가능한 텍스트 효과는 bold, italic, underline 이(가) 있습니다

## 그라데이션
![3](https://github.com/toxicity188/QuestAdder/assets/114675706/70c3b56c-4ac6-447c-bec9-23adc226c2ae)  
```
test-dialog-1:
  talk:
    - <gradient:yellow-red>Hello world!

```
텍스트에 그라데이션 효과를 주고 싶다면 이렇게!! **<<gradient:color-color>>**
## 공백 효과
![2023-08-25_18 43 34](https://github.com/toxicity188/QuestAdder/assets/114675706/dc0d1da3-d303-44a7-956e-d935f472d8bf)  
```
test-dialog-1:
  talk:
    - Hello <space:100>world!
```
you can use space font by using **<<space:pixel>>** pattern.
## 폰트 지정
you can use your custom font by using **<font:font key>** pattern.
## 아이콘 지정
![13](https://github.com/toxicity188/QuestAdder/assets/114675706/8ff12e6e-69af-454b-b56f-35dd93d3045f)  
First, to use icon, you have to bring your icon.  
![14](https://github.com/toxicity188/QuestAdder/assets/114675706/46bbaae3-c04d-4a09-8136-e2bbf73ffe45)  
Second, put your icon to QuestAdder/resources/fonts folder.
![16](https://github.com/toxicity188/QuestAdder/assets/114675706/69dab51a-d872-40e6-a979-08bebd3a1e0a)  
```
test-dialog-1:
  talk:
    - Hello <image:scroll>world!
```
Third, use **<image:name of file without extension>** pattern.
