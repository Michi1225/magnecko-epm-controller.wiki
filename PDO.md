# EtherCAT PDO Mapping

This document describes the **Process Data Objects (PDOs)** defined in the EtherCAT object dictionary for this device.  
It summarizes both **TxPDOs** (device → master) and **RxPDOs** (master → device), as well as their **object mappings**.

---

## Overview

| PDO Type | Index Range  | Description                                              |
|---------:|:-------------|:---------------------------------------------------------|
| **RxPDO** | `0x1600–0x1602` | Control and command data received from the EtherCAT master |
| **TxPDO** | `0x1A00–0x1A05` | Status and sensor data transmitted to the EtherCAT master  |

---

## RxPDOs (Master → Slave)

These objects define the data received from the EtherCAT master.

### 0x1600 – Input Mapping

| SubIdx | Mapped Object | Type       | Bits | Description       |
|------:|:---------------|:-----------|-----:|:------------------|
| 0x00  | —              | UNSIGNED8  |    8 | Max Subindex (**3**) |
| 0x01  | 0x6040:00      | UNSIGNED16 |   16 | **Control Word**   |
| 0x02  | 0x6060:00      | UNSIGNED8  |    8 | **Operation Mode** |
| 0x03  | 0x6080:00      | UNSIGNED8  |    8 | **Magnet Command** |

---

### 0x1601 – Operation Mode

| SubIdx | Mapped Object | Type      | Bits | Description       |
|------:|:---------------|:----------|----:|:------------------|
| 0x00  | —              | UNSIGNED8 |   8 | Max Subindex (**1**) |
| 0x01  | 0x6060:00      | UNSIGNED8 |   8 | **Operation Mode** |

---

### 0x1602 – Magnet Command

| SubIdx | Mapped Object | Type      | Bits | Description        |
|------:|:---------------|:----------|----:|:-------------------|
| 0x00  | —              | UNSIGNED8 |   8 | Max Subindex (**1**) |
| 0x01  | 0x6080:00      | UNSIGNED8 |   8 | **Magnet Command** |

---

## TxPDOs (Slave → Master)

These objects define the data transmitted from the device to the EtherCAT master.

### 0x1A00 – Output Mapping

| SubIdx | Mapped Object | Type       | Bits | Description                                  |
|------:|:---------------|:-----------|-----:|:---------------------------------------------|
| 0x00  | —              | UNSIGNED8  |    8 | Max Subindex (**30**)                    |
| 0x01  | 0x6041:00      | UNSIGNED16 |   16 | **Status Word**                               |
| 0x02  | 0x6061:00      | UNSIGNED8  |    8 | **Operation Mode Display**                    |
| 0x03  | 0x6081:00      | UNSIGNED8  |    8 | **Magnet Status**                             |
| 0x04  | 0x6090:01      | REAL32     |   32 | IMU – **Gyro X**                              |
| 0x05  | 0x6090:02      | REAL32     |   32 | IMU – **Gyro Y**                              |
| 0x06  | 0x6090:03      | REAL32     |   32 | IMU – **Gyro Z**                              |
| 0x07  | 0x6090:04      | REAL32     |   32 | IMU – **Acc X**                               |
| 0x08  | 0x6090:05      | REAL32     |   32 | IMU – **Acc Y**                               |
| 0x09  | 0x6090:06      | REAL32     |   32 | IMU – **Acc Z**                               |
| 0x0A  | 0x6090:07      | REAL32     |   32 | IMU – **Quat R**                              |
| 0x0B  | 0x6090:08      | REAL32     |   32 | IMU – **Quat I**                              |
| 0x0C  | 0x6090:09      | REAL32     |   32 | IMU – **Quat J**                              |
| 0x0D  | 0x6090:0A      | REAL32     |   32 | IMU – **Quat K**                              |
| 0x0E  | 0x6091:01      | INTEGER16  |   16 | ToF – cell **0,0**                            |
| 0x0F  | 0x6091:02      | INTEGER16  |   16 | ToF – cell **0,1**                            |
| 0x10  | 0x6091:03      | INTEGER16  |   16 | ToF – cell **0,2**                            |
| 0x11  | 0x6091:04      | INTEGER16  |   16 | ToF – cell **0,3**                            |
| 0x12  | 0x6091:05      | INTEGER16  |   16 | ToF – cell **1,0**                            |
| 0x13  | 0x6091:06      | INTEGER16  |   16 | ToF – cell **1,1**                            |
| 0x14  | 0x6091:07      | INTEGER16  |   16 | ToF – cell **1,2**                            |
| 0x15  | 0x6091:08      | INTEGER16  |   16 | ToF – cell **1,3**                            |
| 0x16  | 0x6091:09      | INTEGER16  |   16 | ToF – cell **2,0**                            |
| 0x17  | 0x6091:0A      | INTEGER16  |   16 | ToF – cell **2,1**                            |
| 0x18  | 0x6091:0B      | INTEGER16  |   16 | ToF – cell **2,2**                            |
| 0x19  | 0x6091:0C      | INTEGER16  |   16 | ToF – cell **2,3**                            |
| 0x1A  | 0x6091:0D      | INTEGER16  |   16 | ToF – cell **3,0**                            |
| 0x1B  | 0x6091:0E      | INTEGER16  |   16 | ToF – cell **3,1**                            |
| 0x1C  | 0x6091:0F      | INTEGER16  |   16 | ToF – cell **3,2**                            |
| 0x1D  | 0x6091:10      | INTEGER16  |   16 | ToF – cell **3,3**                            |
| 0x1E  | 0x6092:00      | REAL32     |   32 | **Force Estimate**                             |

---

### 0x1A01 – Operation Mode Display

| SubIdx | Mapped Object | Type      | Bits | Description                |
|------:|:---------------|:----------|----:|:---------------------------|
| 0x00  | —              | UNSIGNED8 |   8 | Max Subindex (**1**)  |
| 0x01  | 0x6061:00      | UNSIGNED8 |   8 | **Operation Mode Display** |

---

### 0x1A02 – Magnet Status

| SubIdx | Mapped Object | Type      | Bits | Description               |
|------:|:---------------|:----------|----:|:--------------------------|
| 0x00  | —              | UNSIGNED8 |   8 | Max Subindex (**1**) |
| 0x01  | 0x6081:00      | UNSIGNED8 |   8 | **Magnet Status**         |

---

### 0x1A03 – IMU Data

| SubIdx | Mapped Object | Type   | Bits | Description |
|------:|:---------------|:-------|----:|:------------|
| 0x00  | —              | U8     |   8 | Max Subindex (**10**) |
| 0x01  | 0x6090:01      | REAL32 |  32 | Gyro X |
| 0x02  | 0x6090:02      | REAL32 |  32 | Gyro Y |
| 0x03  | 0x6090:03      | REAL32 |  32 | Gyro Z |
| 0x04  | 0x6090:04      | REAL32 |  32 | Acc X  |
| 0x05  | 0x6090:05      | REAL32 |  32 | Acc Y  |
| 0x06  | 0x6090:06      | REAL32 |  32 | Acc Z  |
| 0x07  | 0x6090:07      | REAL32 |  32 | Quat R |
| 0x08  | 0x6090:08      | REAL32 |  32 | Quat I |
| 0x09  | 0x6090:09      | REAL32 |  32 | Quat J |
| 0x0A  | 0x6090:0A      | REAL32 |  32 | Quat K |

---

### 0x1A04 – ToF Data

| SubIdx | Mapped Object | Type      | Bits | Description |
|------:|:---------------|:----------|----:|:------------|
| 0x00  | —              | UNSIGNED8 |   8 | Max Subindex (**16**) |
| 0x01–0x10 | 0x6091:01–0x6091:10 | INTEGER16 | 16 each | 4×4 ToF matrix values |

---

### 0x1A05 – Force Estimate

| SubIdx | Mapped Object | Type   | Bits | Description              |
|------:|:---------------|:-------|----:|:-------------------------|
| 0x00  | —              | U8     |   8 | Max Subindex (**1**) |
| 0x01  | 0x6092:00      | REAL32 |  32 | **Force Estimate**        |

---

## PDO Assignment

| Object  | Description                       | Assigned PDOs |
|:--------|:----------------------------------|:--------------|
| **0x1C12** | Sync Manager 2 PDO Assignment     | `0x1600`      |
| **0x1C13** | Sync Manager 3 PDO Assignment     | `0x1A00`      |

> **Note:** SM2 is used for **RxPDOs**, SM3 for **TxPDOs**.

---

## I/O Summary

### Inputs (Device → Master)

| Object | Description              | Type       |
|:------:|:-------------------------|:-----------|
| 0x6041 | Status Word              | UINT16     |
| 0x6061 | Operation Mode Display   | UINT8      |
| 0x6081 | Magnet Status            | UINT8      |
| 0x6090 | IMU Data (Gyro/Acc/Quat) | REAL32×10  |
| 0x6091 | ToF Data (4×4)           | INT16×16   |
| 0x6092 | Force Estimate           | REAL32     |

### Outputs (Master → Device)

| Object | Description      | Type     |
|:------:|:-----------------|:---------|
| 0x6040 | Control Word     | UINT16   |
| 0x6060 | Operation Mode   | UINT8    |
| 0x6080 | Magnet Command   | UINT8    |

---

### Parameters (Non-Cyclic Configuration Data)

| Object | Description                | Type      | Notes |
|:------:|:---------------------------|:----------|:------|
| 0x2000 | Pulse Time                 | UINT16    | Timing parameter for pulse generation |
| 0x2001 | EPM Number                 | UINT8     | EPM (Electromagnet) configuration index |
| 0x2002:01 | Force Estimate Offset   | REAL32    | Calibration offset for force estimation |
| 0x2002:02 | Force Estimate Slope    | REAL32    | Scaling factor for force estimation |
| 0x603F | Error Code                 | UINT16    | Diagnostic / fault code |
| 0x1018:04 | Serial Number           | UINT32    | Device identity field |
---

