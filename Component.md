# Component
This docs will teach you how to write the text of dialog, quest, and etc.
## Color
```
test-dialog-1:
  talk:
    - <color:yellow>Hello world!
```
![1](https://github.com/toxicity188/QuestAdder/assets/114675706/32aa3c6d-a48c-4a2d-9c51-f3e358219791)  
you can use named text color by using **<color:name of color>** pattern.   
```
test-dialog-1:
  talk:
    - <color:#FFD800>Hello world!
```
![2](https://github.com/toxicity188/QuestAdder/assets/114675706/7f2d2cb3-d831-42ab-82ee-adb448f69818)  
you also can use hex color by using **<color:#hex(six char)>** pattern.
```
test-dialog-1:
  talk:
    - <gradient:#FFD800-#FF0000>Hello world!
```
## Decoration
```
test-dialog-1:
  talk:
    - <decoration:bold,italic>Hello world!
```
![4](https://github.com/toxicity188/QuestAdder/assets/114675706/5a6638c1-a1b7-4017-8aaf-1c81f6e80e9d)  
you can decorate your text like bold, italic, underline, and etc by using **<<decoration:dec1,dec2>>** pattern.
## Gradient
![3](https://github.com/toxicity188/QuestAdder/assets/114675706/70c3b56c-4ac6-447c-bec9-23adc226c2ae)  
you can use gradient color by using **<<gradient:color-color>>** pattern.
## Space
```
test-dialog-1:
  talk:
    - Hello <space:100>world!
```
![2023-08-25_18 43 34](https://github.com/toxicity188/QuestAdder/assets/114675706/dc0d1da3-d303-44a7-956e-d935f472d8bf)  
you can use space font by using **<<space:pixel>>** pattern.
## Font
you can use your custom font by using **<font:font key>** pattern.
## Icon
![13](https://github.com/toxicity188/QuestAdder/assets/114675706/8ff12e6e-69af-454b-b56f-35dd93d3045f)  
First, to use icon, you have to bring your icon.  
![14](https://github.com/toxicity188/QuestAdder/assets/114675706/46bbaae3-c04d-4a09-8136-e2bbf73ffe45)  
Second, put your icon to QuestAdder/resources/fonts folder.
```
test-dialog-1:
  talk:
    - Hello <image:scroll>world!
```
![16](https://github.com/toxicity188/QuestAdder/assets/114675706/69dab51a-d872-40e6-a979-08bebd3a1e0a)  
Third, use **<image:name of file without extension>** pattern.
