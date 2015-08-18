# BLE FOTA Android Library Software

## 0. Revision History

* July. 29th 2015, Initial Draft

## 1. Terms and definitions

> **BLE** Bluetooth Low Energy

> **FOTA** Firmware Over The Air

> **SW** Software 

## 2. References

* [BLE FOTA Android Library API Document] (https://github.com/sevencore/BLEFOTA/wiki/BLE-FOTA-Android-Library-API-Design-Document "BLE FOTA Android Library API Document")
* [How to Use BLE FOTA Android Library] (https://github.com/sevencore/BLEFOTA/wiki/How-to-Use-BLE-FOTA-Android-Library "How to Use BLE FOTA Android Library")

## 3. Introduction

This document describes software design and structure of BLE FOTA Library for Android.
BLE FOTA Android Library is Firmware Download Manager that is a part of BLE FOTA solution. Firmware Download Manager downloads firmware data from the server and executes FOTA with a BLE device.
BLE FOTA Android Library is composed of BLE scan service, firmware data download service and FOTA service. And each service runs as a background service and they are implemented as a independent module.

## 4. Architecture

![BLE FOTA Android Library Architecture Overview](https://lh3.googleusercontent.com/ffa_FDc-UiSqqWEoACB-CTYnUpjPZLhrbSy0urvc9KpGWKvL1pgaLCMCI-ArnwHp9e7Sy33VtSqBuTE=w1079-h847-rw "BLE FOTA Android Library Architecture Overview")

Figure 4.1 BLE FOTA Android Library Architecture Overview

(Figure 4.1) shows structure of BLE FOTA android library.
Library is composed of Device Scanner, Firmware Upgrader and Firmware Downloader.
Each component is implemented as a independent android service.

### 4.1. Device Scanner

* Search advertising devices by using BLE scanning state to confirm BLE device existence.

### 4.2. Firmware Downloader

* Download the newest firmware data of the scanned device by accessing the Firmware Managing Server.

### 4.3. Firmware Uploader

* Execute BLE based FOTA by creating BLE connection with the BLE device.

## 5. Scenario

![BLE FOTA Android Library Scenario Sequence](https://lh6.googleusercontent.com/-I-JLG_4wLI4AbxwuGcP-yBzvFVq-vqA1YwR1pk8-NA33oh6_8-eEDBZ_AT6A7qeqEE3K9HDs1EZTyU=w1079-h847-rw "BLE FOTA Android Library Scenario Sequence")

Figure 5.1 BLE FOTA Android Library Scenario Sequence

(Figure 5.1) shows scenario of each component execution. 

* To prevent huge battery consumption, _Scanning_ service is executed for specific time.
* If BLE device is discovered in scanning, Firmware Upgrader creates BLE connection and decides to do FOTA or not.
* Firmware Downloader accesses Firmware Managing Server and _downloads_ the newest firmware data, if the newest firmware data exists.
* Firmware Upgrader executes FOTA by BLE FOTA (Firmware Upgrade) profile.