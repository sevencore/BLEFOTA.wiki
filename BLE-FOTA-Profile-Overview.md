# BLE FOTA Profile Overview

## 0. Revision History

* July. 31th 2015, Initial Draft

## 1. References

* [SIG Bluetooth Specification] (https://www.bluetooth.org/en-us/specification/adopted-specifications?_ga=1.245722759.2084951869.1438565507 "Bluetooth Core Specification Documents")

## 2. Introduction

BLE FOTA (Firmware Upgrade) profile is used to perform FOTA(Firmware Over The Air) of the device using BLE(Bluetooth Low Energy) such as beacon.
This document describes overview of BLE FOTA profile.

### 2.1. Profile Dependencies

BLE FOTA (Firmware Upgrade) profile requires Generic Attribute Profile(GATT).

## 3. Overview

### 3.1. Each State Overview

![state machine](https://lh6.googleusercontent.com/6yPdr64aGXn2zWbLx2li-y7PQoovubkaR-x6nCZSXHVaEqFLiTwsMGPf0ZqxtKPRXlbIxHXjoQg13Eo=w1301-h847-rw)

Figure 3.1. State Machine

===

### 3.2. Flow Chart

![Flow Chart on The Side of BLE Client](https://lh3.googleusercontent.com/nTx2jVcnMUjYk7LVzPF1DHW0h0AmhHLgtyK3xxKUwte6aTehZURJUltlHDJhOMgZ3elX423tgAdCAEc=w1301-h847)

Figure 3.2. Flow Chart on The Side of BLE Client

===

### 3.3. Overview of Services and Characteristics

![Overview of BLE FOTA Services And Characteristics](https://lh5.googleusercontent.com/-QL_1pnkiRuA5bpFG8WSRUkqK8ll0OwgLPuqu8OYLJTMWJq4D5QTq8eiiO0P4P5Dl6AEcUrJL2e2Slo=w1301-h847-rw)

Figure 3.3. Overview of BLE FOTA (Firmware Upgrade) Services And Characteristics

===

## 4. Configuration

### 4.1. Roles

* BLE FOTA (Firmware Upgrade) profile is defined as a two roles, Firmware Upgrader and FOTA Target.

    * Firmware Upgrader is a GATT Client.
    * FOTA Target is a GATT Server.

### 4.2. Server & Client Attributes

_Table 1. FOTA Target Server Attributes_

Attribute Handle | UUID | Attribute Type | Attribute Value 
---|---|---|---
0x0001	| 0x2800	| \<\<Primary Service>>	| \<\<GAP Service>>
0x0002	| 0x2803	| \<\<Characteristic>>	| {0x02, 0x0003, \<\<Device Name>>}
0x0003	| 0x2A00	| \<\<Device Name>>	| “FOTA Target”
0x0004	| 0x2803	| \<\<Characteristic>>	| {0x02, 0x0005, \<\<Appearance>>}
0x0005	| 0x2A01	| \<\<Appearance>>	| \<\<Generic Computer>>
0x0006	| 0x2803	| \<\<Characteristic>>	| {0x02, 0x0007, \<\<Peripheral Preferred Connection Parameter>>}
0x0007	| 0x2A04	| \<\<Peripheral Preferred Connection Parameter>>	| {0x0fff, 0x0fff, 0x0000, 0x80}
0x0010	| 0x2800	| \<\<Primary Service>>	| \<\<GATT Service>>
0x0011	| 0x2803	| \<\<Characteristic>>	| {0x026, 0x0012, \<\<Service Changed>>}
0x0012	| 0x2A05	| \<\<Service Changed>>	| 0x0000, 0x0000
0x0100	| 0x2800	| \<\<Primary Service>>	| \<\<Firmware Upgrade>>
0x0101	| 0x2802	| \<\<Include>>	| {0x0500, 0x0510, \<\< Device Information Service >>}
0x0102	| 0x2803	| \<\<Characteristic>>	| {0x02, 0x0103, \<\<Firmware Version>>}
0x0103	| 0x2AF0	| \<\<Firmware Version>>	| “01-00-00”
0x0104	| 0x2803	| \<\<Characteristic>>	| {0x0a, 0x0105, \<\<Firmware New Version>>}
0x0105	| 0x2AF1	| \<\<Firmware New Version>>	| “00-00-00”
0x0106	| 0x2803	| \<\<Characteristic>>	| {0x04, 0x0107, \<\<Firmware Data>>}
0x0107	| 0x2AF2	| \<\<Firmware Data>>	| binary
0x0108	| 0x2803	| \<\<Characteristic>>	| {0x0a, 0x0109, \<\<Sequence Number>>}
0x0109	| 0x2AF3	| \<\<Sequence Number>>	| uint8_t
0x010a	| 0x2803	| \<\<Characteristic>>	| {0x08, 0x010b, \<\<Checksum Data>>}
0x010b	| 0x2AF4	| \<\<Checksum Data>>	| binary
0x010c	| 0x2803	| \<\<Characteristic>>	| {0x12, 0x010d, \<\<Firmware Data Check>>}
0x010d	| 0x2AF5	| \<\<Firmware Data Check>>	| uint8_t
0x010e	| 0x2902	| \<\<Client Characteristic Config>>	| {0x0001}
0x010f	| 0x2803	| \<\<Characteristic>>	| {0x08 0x0110, \<\<Firmware Upgrade Type>>}
0x0110	| 0x2AF6	| \<\<Firmware Upgrade Type>>	| boolean
0x0111	| 0x2803	| \<\<Characteristic>>	| {0x12, 0x0112, \<\<Firmware Status>>}
0x0112	| 0x2AF7	| \<\<Firmware Status>>	| Uint8_t
0x0113	| 0x2902	| \<\<Client Characteristic Config>>	| {0x0001}
0x0114	| 0x2803	| \<\<Characteristic>>	| {0x08, 0x0115, \<\<Reset>>}
0x0115	| 0x2AF8	| \<\<Reset>>	| byte
0x0500	| 0x2801	| \<\<Secondary Service>>	| \<\<Device Information Service>>
0x0501	| 0x2083	| \<\<Characteristic>>	| {0x02, 0x0502, \<\<Manufacturer Name>>}
0x0502	| 0x2A29	| \<\<Manufacturer Name>>	| “Sevencore
0x0503	| 0x2083	| \<\<Characteristic>>	| {0x02, 0x0504, \<\<Model Number>>}
0x0504	| 0x2A24	| \<\<Model Number>>	| “SC-BF-EXT”
0x0505	| 0x2083	| \<\<Characteristic>>	| {0x02, 0x0506, \<\<Serial Number>>}
0x0506	| 0x2A25	| \<\<Serial Number>>	| “0000-0000-0000-0000” 