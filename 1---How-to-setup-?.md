In order to setup this library in your own project you can use Gradle to able it.<br/><br/>
### Gradle 
Add it in your root <b>build.gradle</b> project level file at the end of repositories section :

```xml
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```
Add the dependency in <b>build.gradle</b> app level file

```xml
dependencies {
    implementation 'com.github.arbelkilani:Clock-view:1.1.5'
}
```