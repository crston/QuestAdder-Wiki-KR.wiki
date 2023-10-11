먼저 저장소에 jitpack.io 를 추가해야 합니다

``` groovy
repositories {
    mavenCentral()
    maven {
        url = "https://jitpack.io"
    }
}
```
Second, you have to add this dependency.
``` groovy
dependencies {
    compileOnly "com.github.toxicity188:QuestAdder:master-SNAPSHOT"
}
```

Gradle 를 다시 시작합니다

![111](https://github.com/toxicity188/QuestAdder/assets/114675706/2cefb3c3-a3e7-4f15-b5d4-95b29c6007a7)  

끝!
