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

![aar file location](https://lh4.googleusercontent.com/9UXOp4mUmj_0G94YOrXuem01mAG4Sx50VFLpgAtLukGOozvH7Nva7DTyhbmGOujxBOPNoK0AWx9Lm58=w1097-h847)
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

Xj9qn0qw_s=w889-h847)
![select_import_module](https://lh5.googleusercontent.com/Oe_7rcnqgnP8Ftdiq0tobmkb-MhalRCDI7IcjVxBXC1rUEwNno5EzzqYhTI6hmvskBuE9Xj9qn0qw_s=w889-h847)

![import_dialog](https://lh4.googleusercontent.com/eFFMT0eq7InupSEsr5fzyUxyAwFwD64hZPdRowLHANS8Oos0-a5SctLcLGrGIGYD0KK8d4tT2b2ZLGQ=w889-h847-rw)

![android_studio_browser](https://lh3.googleusercontent.com/IbLGJScrs6j-dTIT79a8f84Mzxr09ry0_6RFxS0Cq-Xmm7NamapGTm3nbPGtZjjE53C7bpUs5bxtZww=w889-h847)

![open_module_setting](https://lh6.googleusercontent.com/UGy1KxN7vU9ZbIgjlWeoA6gN1wH5vY-OEZ5rY0XhOEOCRNEycq4T0HXtSYbUAFzSgHOeGOCl7964Kw8=w889-h847)

![project_structure](https://lh3.googleusercontent.com/m7LdQs8a1kJALJyWyJprbtPZeemHb6JYbI84Qdeu9Q4F0_o36dsXpgC5tx8S6qem2TcqWiXuvTNuhdY=w889-h847-rw)

![Choose_Module](https://lh6.googleusercontent.com/iP-8NOvdMw3cLD8zceLr9nr_5xQYeu5aU6lN75i3STXeQxWlHsFBXRCBMCNP9OL7uXsyX6Q8ur9EgbM=w889-h847)

![lib_dependencies](https://lh3.googleusercontent.com/8nEHh7sf7AfBZzbFs0HCV_6KM0FF6YyOEYlUBOovD3ABacP3Xvp3w1mcfk1dbQE2naSt_md-iWgGkSc=w889-h847-rw)

### 7.2. Build Script

### 7.3. AAR Library