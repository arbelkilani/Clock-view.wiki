In order to set up this library in your own project, you can use Gradle to able it.

## Gradle 
Add it in your root <b>build.gradle</b> project-level file at the end of repositories section :

```xml
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```
Add the dependency in <b>build.gradle</b> app level file

```xml
dependencies {
    implementation 'com.github.arbelkilani:Clock-view:2.1.0'
}
```

## Maven 

Add the JitPack repository to your build file

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
Add the dependency

```xml
<dependency>
    <groupId>com.github.arbelkilani</groupId>
         <artifactId>Clock-view</artifactId>
	 <version>2.1.0</version>
    </dependency>
```