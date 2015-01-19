## Use the library with Android Application project
### Add these lines to the project's `build.gradle` file.

```groovy
repositories {
    maven {
        url 'https://github.com/kshoji/BLE-MIDI-for-Android/raw/master/library/repository'
        // if you need the latest library, uncomment the line below and comment the line above.
        // url 'https://github.com/kshoji/BLE-MIDI-for-Android/raw/develop/library/repository'
    }
    mavenCentral()
}

dependencies {
    // if you need the latest library, specify `0.0.4-SNAPSHOT` instead of `0.0.3`
    compile 'jp.kshoji:midi-driver:0.0.3:@aar'
}
```
