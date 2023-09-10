First, you have to add jitpack.io in your repo.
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
And reload your Gradle.  
![111](https://github.com/toxicity188/QuestAdder/assets/114675706/2cefb3c3-a3e7-4f15-b5d4-95b29c6007a7)  
Done!
