# Add a log screen to a base_app

Use the code from the ```research_and_development/virtual_log``` project to get the freetype-2.10.0 directory, and also to understand how to implement this feature in your own app. Basically add the code inside the "keep above" and "keep below" sections from the HelloArActivity.java, add the jni methods at the end of HelloArActivity.java in your main activity, and use the last mobilevr package. Finally don't forget to add the assets/fonts folder with the font file holding the characters images.

## CMakeLists.txt

I haven't succeeded to use multiple CMakeLists.txt files, with a top level CMakeLists.txt and other CMakeLists.txt for submodules. Thus here's the working approach I propose:

Inside the freetype-2.10.0 directory, add the content of the CMakeLists.txt file for your submodule. 

For example, at the end of the freetype-2.10.0's CMakeLists.txt I added two targets. myTarget uses files inside the freetype-2.10.0 directory, and PlayerExample uses files in another directory binaural_sound. The structure of my cpp files is like this:
/cpp
|_ binaural_sound
|  |_ Superpowered
|_ freetype-2.10.0
|  |_ CMakeLists
|  |_ freetype_utils.cpp
|  |_ native-lib.cpp

```
# My future compiled shared (JNI-Cpp) libraries with the linked libraries are included here :
project(myTarget CXX)

add_library(myTarget SHARED
        # List C/C++ source files with relative paths to this CMakeLists.txt.
        freetype_utils.cpp
        native-lib.cpp
        )

target_link_libraries(myTarget
        PRIVATE
        freetype
        android
        log)


# SUPERPOWERED
# convert SDK path to forward slashes on Windows
set(PATH_TO_SUPERPOWERED "${CMAKE_SOURCE_DIR}/../binaural_sound/Superpowered")

project(PlayerExample CXX)

include_directories(src/main/cpp/binaural_sound)
include_directories(${PATH_TO_SUPERPOWERED})

# compile player example to a native library
add_library (
        PlayerExample
        SHARED
        ${CMAKE_SOURCE_DIR}/../binaural_sound/PlayerExample.cpp
        ${PATH_TO_SUPERPOWERED}/OpenSource/SuperpoweredAndroidAudioIO.cpp
)

# link the native library against the following libraries
target_link_libraries (
        PlayerExample
        log
        android
        OpenSLES
        ${PATH_TO_SUPERPOWERED}/libSuperpoweredAndroid${ANDROID_ABI}.a
)
```

## build.gradle

The build.gradle file is like this:

```
apply plugin: 'com.android.application'

android {
    defaultConfig {
        compileSdkVersion 31
        applicationId "com.baseapp"

        // AR Optional apps must declare minSdkVersion >= 14.
        // AR Required apps must declare minSdkVersion >= 24.
        minSdkVersion 24
        //noinspection ExpiredTargetSdkVersion
        targetSdkVersion 31
        versionCode 1
        versionName '1.0'
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
    namespace 'com.baseapp'
    externalNativeBuild {
        cmake {
            path file('src/main/cpp/freetype-2.10.0/CMakeLists.txt')
            version '3.22.1'
        }
    }
    sourceSets {
        main {
            jniLibs.srcDir "build/intermediates/stripped_native_libs/debug/out/lib"
        }
    }
}

dependencies {
    // ARCore (Google Play Services for AR) library.
    implementation 'com.google.ar:core:1.41.0'

    // Obj - a simple Wavefront OBJ file loader
    // https://github.com/javagl/Obj
    implementation 'de.javagl:obj:0.2.1'

    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'com.google.android.material:material:1.1.0'


    // MediaPipe solution-core is the foundation of any MediaPipe Solutions.
    implementation 'com.google.mediapipe:solution-core:latest.release'
    // Optional: MediaPipe Face Detection Solution.
    implementation 'com.google.mediapipe:facedetection:latest.release'
    // Optional: MediaPipe Face Mesh Solution.
    implementation 'com.google.mediapipe:facemesh:latest.release'
    // Optional: MediaPipe Hands Solution.
    implementation 'com.google.mediapipe:hands:latest.release'

    implementation 'org.apache.commons:commons-math3:3.6.1'

}
```

Notice the:

```
externalNativeBuild {
        cmake {
            path file('src/main/cpp/freetype-2.10.0/CMakeLists.txt')
            version '3.22.1'
        }
    }
sourceSets {
    main {
        jniLibs.srcDir "build/intermediates/stripped_native_libs/debug/out/lib"
    }
}
```

The path of the CMakeLists.txt file is defined in the ```externalNativeBuild{}``` part.

The ```sourceSets{}``` specifies where gradle should look for the created cpp libraries once the compilation is done.

## How to use?

A String variable is displayed on the virtual log screen. To add more String you can use:
```
VirtualLogWindow.add()
```

Or you can access directly the public variable:
```
VirtualLogWindow.stringArrayBuffer
```

Limitations:
- going to the next line or making a tabulation aren't implemented yet. Thus "\n" or "\t" don't work. 
