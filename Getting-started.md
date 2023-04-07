# Maven
1. Add the JitPack repository to your build file.
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

2. Add the dependency.
```xml
<dependency>
    <groupId>com.github.luisBazanDev</groupId>
    <artifactId>KitsAPI</artifactId>
    <version>VERSION</version>
</dependency>
```

# Gradle
1. Add the JitPack repository to your build file.
```
allprojects {
  repositories {
    maven { url 'https://jitpack.io' }
  }
}
```
2. Add the dependency.
```
dependencies {
  implementation 'com.github.luisBazanDev:KitsAPI:VERSION'
}
```