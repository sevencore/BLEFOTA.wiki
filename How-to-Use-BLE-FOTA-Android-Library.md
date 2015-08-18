# How to Use BLE FOTA Android Library

## 0. Revision History

* July. 30th 2015, Initial Draft

## 1. Module Repository Information

[BLE FOTA Android Library Repository] (https://github.com/sevencore/BLEFOTA "GIT HUB Repository")

## 2. Introduction

* This document explains how to include BLE FOTA Library in the main application as a library.

## 3. Module Description

* Firmware download manager module of android side to be used for BLE FOTA Library of AAR format.

## 4. Release Information

* __Version Name__ 1.0
* __Version Code__ 1
* __Minimum Android SDK Version Requirement__ 18
* __Target Android SDK Version__ 21
* __Compile Android SDK Version__ 21
* __Build Tools Version__ 21.1.1

## 5. Development Environment

* __IDE__ Android Studio 1.2.2, Gradle 1.0.0
* __Java__ JDK 1.8.0_25

## 6. How to Use The Library

* This section explain how to include BLE FOTA Library of AAR file format in the main app project.

### 6.1. Module Import

* ARR file is located at "app/libs" of the main project directory (e.g. Figure 6.1).

![aar file location](https://lh3.googleusercontent.com/tVijSUpXt2f49Alw1k9JfhEwBwqP_ilKxDd-Kg9XG3jcbTXwcF78diWr5btD3byyBVmJbaJbkxrsD6E=w1079-h847)

Figure 6.1 AAR File Location

### 6.2. Build Script

* Modify build.gradle (Module: app) in the Gradle Scripts by using android studio.

<pre><code class="java">
apply plugin: 'com.android.application'

android {
    compileSdkVersion 20
    buildToolsVersion "21.1.1"
    defaultConfig {
        applicationId "kr.co.sevencore.blefota" // Sample Project Package
        minSdkVersion 18
        targetSdkVersion 20
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
    productFlavors {
    }
}

repositories {
    mavenCentral()
    flatDir {
        dirs "libs"
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:support-v4:21.0.3'
    compile "kr.co.sevencore.blefotalib:blefotalib-release:1.0@aar" // Package Name:Library File Name:Version@aar
}
</pre></code>

## 7. Appendix. How to Use The Library as A Project

* This section describes how to include library module as BLE FOTA Library project (get from GIT repository).

### 7.1. Module Import

![select_import_module](https://lh5.googleusercontent.com/boEYxhwSBg8kpWOa9i2mdC1Fo38nq78ehH9ZQnbyxve5XNOY6-GRG9iKZUfaeAgTPstENKqoC6F4vO8=w1834-h875)

Figure 7.1 Import Module Selection

* To import library project, BLE FOTA Library project directory is located in the root directory of the main application project.
* (Figure 7.1) shows how to import module by selecting File - New - Import Module on the menu tab of android studio.

![import_dialog](https://lh3.googleusercontent.com/XVmAjEqML4m0gxkdQLhhFxTch9-BEdU7XFzPv3Remr9iGzD0gYwjFVl8e3FFNunOq90C04m9zjWkWxk=w1097-h567-rw)

Figure 7.2 New Module Dialog Box

* Type the directory path of **BLE FOTA Android Library** project and module name(Figure 7.2).

![android_studio_browser](https://lh3.googleusercontent.com/E7v2F-PUKXbWiZgmTeyIeQ8EPH1UzesrHOatwzys6bjF4dDYAv8TMH88Oax0_gNZKrcxmDT476y5E1Q=w889-h847)

Figure 7.3 Android studio project explorer

* _blefotalib_ is shown on the project explorer of android studio(Figure 7.3).

![open_module_setting](https://lh3.googleusercontent.com/95tiJGgwOFQoCDSRez2gK9Kzpkfzv4UN6aOgnFZY-XqusknoGTNxuws6b0YHBOJLO5VZPcWEDdFmHAI=w889-h847)

Figure 7.4 Open Module Settings Selection

* Selet _Open Module Settings_ by mouse right click of main application directory _app_ on the project explorer of android studio(Figure 7.4).

![project_structure](https://lh6.googleusercontent.com/7umn5ajkc3qo0iWh_76kvvQebBT3IclfyXuQsDKuXAJJolMujzkvEFlUaIpUZY7X4BZyKq7eJwwarzA=w889-h847-rw)

Figure 7.5 Project Structure Dialog Box

* Select _Modules_ at the left side of Project Structure dialog box and click _Dpendencies_ tab at the right side(Figure 7.5).

![Choose_Module](https://lh5.googleusercontent.com/SeB09RuX5JsbMjrLtQEYtC8HksF1-RyCHL8VL2YRyADvatbNbxXL9Ex8x9cgUXlEbMhRas1YqOr8Tv8=w889-h847-rw)

Figure 7.6 Module Dependency Selection

* Select + button at the right side to select _Module dependency_ (Figure 7.6).

![choose_module](https://lh4.googleusercontent.com/awnntRbT8LK4LGsQ90ygG62jGNwSEsgtb5AH8uDwJ33RtBDfgTYyDgl1q5HW8BNVLgTPyQL7ZZWngNc=w920-h847)

Figure 7.7 Choose Modules Dialog Box

* Select _blefotalib_ in the Choose Modules dialog box(Figure 7.7).

![lib_dependencies](https://lh3.googleusercontent.com/8nEHh7sf7AfBZzbFs0HCV_6KM0FF6YyOEYlUBOovD3ABacP3Xvp3w1mcfk1dbQE2naSt_md-iWgGkSc=w889-h847-rw)

Figure 7.8 Library Dependencies Check

* _blefotalib_ is included in dependencies tab of the Project Structure dialog box(Figure 7.8).

### 7.2. Build Script

To use library in build process, ***build.gradle (Module:blefotalib)*** content in Gradle Scripts has to be modified.

<pre><code class="java">
apply plugin: 'com.android.library'

android {
    compileSdkVersion 21
    buildToolsVersion "21.1.1"

    defaultConfig {
        minSdkVersion 18
        targetSdkVersion 21
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
}
</pre></code>

* Modify ***settings.gradle*** to build library module with main project. Because android library can be built by write _apply plugin: 'com.android.library'_ in build.gradle file.

<pre><code class="java">
include ':app', ':blefotalib'
</pre></code>

* Insert _':blefotalib'_ and build the project. Then, AAR file is available from ***blefotalib/build/outputs/aar/*** directory.
* AAR file can be used by following _6. How to Use The Library_ guide.

* Modify ***build.gradle (Module:app)*** to be able to reference _blefotalib_ project by main application.
* Build and run project to check the library imported well.

<pre><code class="java">
apply plugin: 'com.android.application'

android {
    compileSdkVersion 20
    buildToolsVersion "21.1.1"
    defaultConfig {
        applicationId "kr.co.sevencore.blefota" // Sample project package
        minSdkVersion 18
        targetSdkVersion 20
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
    productFlavors {
    }
}

repositories {
    mavenCentral()
    flatDir {
        dirs "libs"
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:support-v4:21.0.3' // Another library example in sample project
    compile project(':blefotalib')
}
</pre></code>

### 7.3. AAR Library

* To generate AAR library file from BLE FOTA Android Library, execute ***gradlew*** by selecting terminal tab in android studio.
* ***gradlew*** is located in the root directory of the android project.
* Execute next commands.

<pre><code class="java">
gradlew clean
gradlew aR
</pre></code>

* ARR file is generated in ***app project directory/build/outputs/aar/***.