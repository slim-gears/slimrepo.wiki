Installation for Android project
---
**Step 1.** Enable annotation processing for your project (if not enabled yet)
```groovy
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.neenbedankt.gradle.plugins:android-apt:1.4'
    }
}

apply plugin: 'com.neenbedankt.android-apt'

configurations {
    apt
}
```
**Step 2.** Add jCenter repository (if not added yet)
```groovy
repositories {
	jcenter()
}
```
**Step 3.** Add dependencies
```groovy
dependencies {
    compile 'com.slimgears.slimrepo:slimrepo-android:0.7.0'
    apt 'com.slimgears.slimrepo:slimrepo-apt:0.7.0'
}

```
