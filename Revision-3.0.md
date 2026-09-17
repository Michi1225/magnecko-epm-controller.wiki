# Power Electronics

# Sensors
Besides switching the magnets, the second main role of the foot electronics is to provide the robot controller with sensor data, giving insight into the magnets state, potentially even enabling a full state estimation. The following sensors were implemented in Revision 3.0:

## 9-Axis Inertial Measurement Unit (IMU)
From the IMU, three separate measurements are read, namely linear acceleration (acceleration without gravity), gyroscope readings, and quaternion readings. All readings are sent as 15-Bit fixed point values, which can be converted into a floating point value with the following formula:\

$x_{float} =  \dfrac{x_{q15}}{2^q}$
\
where q is the corresponding q-point, which is 8 for acceleration, 9 for gyroscope and 12 for rotation readings.

## Coil Temperature Sensor
On each EPM, a thermisor is placed on one of the four module coils. In order to avoid overheating of the coils and possible melting and deforming of the module Brackets, it is important to keep this temperature at a reasonable level. A first warning is reported at 65°C. If the temperature rises above 80°C, a fault is reported, which clears itself once the temperature drops below 50°C.

## Magnetic Field Sensor
Placed on each of the four modules of the EPM, there is a 3D-magnetic field density sensor, measuring the B-Field in x,y and z directions.

### Force estimation
Through experiments, an empirical force estimation was derived, based on the measured total amplitudes of the four units. While the data for this empirical model was only gathered from one EPM, it was shown, that the estimation can give a good estimation on the force magnitude under most conditions. However, as this method only takes into account the leakage field, the estimation breaks down under some conditions, most notable after slip-off and re-attach, the estimation reports higher values than actually present.

## Inductive Sensor
Underneath each of the four modules of each EPM, there is a small inductive sensor element, which measures the resonant frequency as well as the attenuation of a sensing LC element. Each of those four sensors report a value that is proportional to the tanks equivalent inductance and one value that is proportional to the sensor element referred parallel resistance, as can be seen in the figure below:

<img width="1215" height="459" alt="image" src="https://github.com/user-attachments/assets/2454a63a-f312-4b72-9ac7-dba6fe20f020" />


As this sensing method is very sensitive to very small relative changes in surface distance and/or conductivity/permeability, it can be used to detect the presence of a surface, however it is most likely not possible to get an absolute force estimation from these sensors themselves. The main use should be surface and slip-off detection, as seen in the figure below:

<img width="1200" height="811" alt="image" src="https://github.com/user-attachments/assets/f1ba5241-c99e-4ee3-b3f9-2ac2f0056c04" />


### Force estimation
This slip off detection can be used to improve the Hall-Effect sensor based force estimate, for example by setting the force to zero (or to a set reduced value) after a slip off was detected until another magnetizing cycle is performed. It might also be possible to delay any magnetization command until a surface is detected, in order to maximize the holding force.


## Multi-zone Time of Flight (ToF) Sensor


# EtherCAT mappings
## SM3 (0x1C13) – TxPDO Assignment (Slave --> Master)

| SubIndex | Value | Name | Data Type | Description |
|:--------:|:-----:|:---------|:---------:|:------------|
| 00 | 0x0007 | Max SubIndex | UINT8 | Number of assigned TxPDOs. |
| 01 | 0x1A00 | General Status TxPDO | UINT16 | General device status information. |
| 02 | 0x1A01 | IMU TxPDO | UINT16 | Inertial measurement unit data. |
| 03 | 0x1A02 | ToF Distance TxPDO | UINT16 | Time-of-flight distance measurements. |
| 04 | 0x1A03 | ToF SNR TxPDO | UINT16 | Time-of-flight signal-to-noise ratios. |
| 05 | 0x1A04 | LDC TxPDO | UINT16 | Inductive sensing data. |
| 06 | 0x1A05 | Hall TxPDO | UINT16 | Hall sensor measurements. |
| 07 | 0x1A06 | Capacitor Voltage TxPDO | UINT16 | Capacitor voltage measurement. |

---

### 0x1A00 – General Status

| SubIndex | Name | Data Type | Description |
|:--------:|:-----|:---------:|:------------|
| 00 | Max SubIndex | UINT8 | Number of mapped objects. |
| 01 | Status Word | UINT16 | CiA-402 status word. |
| 02 | Operation Modes Display | UINT8 | Current operation mode. |
| 03 | Magnet Status | UINT8 | Magnet status flags. |
| 04 | Force Estimate | REAL32 | Estimated magnetic force. |
| 05 | Temperature | INT16 | Device temperature. |

---

### 0x1A01 – IMU Readings

| SubIndex | Name | Data Type | Description |
|:--------:|:-----|:---------:|:------------|
| 00 | Max SubIndex | UINT8 | Number of mapped objects. |
| 01 | Gyro X | INT16 | Angular velocity about X-axis. |
| 02 | Gyro Y | INT16 | Angular velocity about Y-axis. |
| 03 | Gyro Z | INT16 | Angular velocity about Z-axis. |
| 04 | Acc X | INT16 | Acceleration along X-axis. |
| 05 | Acc Y | INT16 | Acceleration along Y-axis. |
| 06 | Acc Z | INT16 | Acceleration along Z-axis. |
| 07 | Quat R | INT16 | Quaternion real component. |
| 08 | Quat I | INT16 | Quaternion i component. |
| 09 | Quat J | INT16 | Quaternion j component. |
| 0A | Quat K | INT16 | Quaternion k component. |

---

### 0x1A02 – ToF Distance Readings

| SubIndex | Name | Data Type | Description |
|:--------:|:-----|:---------:|:------------|
| 00 | Max SubIndex | UINT8 | Number of mapped objects. |
| 01–40 | ToF Distance[0..63] | INT16 | Distance measurements for all 64 ToF zones. |

---

### 0x1A03 – ToF SNR Readings

| SubIndex | Name | Data Type | Description |
|:--------:|:-----|:---------:|:------------|
| 00 | Max SubIndex | UINT8 | Number of mapped objects. |
| 01–40 | ToF SNR[0..63] | UINT8 | Signal-to-noise ratio for all 64 ToF zones. |

---

### 0x1A04 – LDC Readings

| SubIndex | Name | Data Type | Description |
|:--------:|:-----|:---------:|:------------|
| 00 | Max SubIndex | UINT8 | Number of mapped objects. |
| 01–04 | LDC Frequency[0..3] | UINT16 | Measured resonant frequency for each LDC channel. |
| 05–08 | LDC RP[0..3] | UINT16 | LDC RP value for each channel. |

---

### 0x1A05 – Hall-Effect Sensor Readings

| SubIndex | Name | Data Type | Description |
|:--------:|:-----|:---------:|:------------|
| 00 | Max SubIndex | UINT8 | Number of mapped objects. |
| 01–04 | Hall X[0..3] | INT16 | Hall sensor X-axis measurements. |
| 05–08 | Hall Y[0..3] | INT16 | Hall sensor Y-axis measurements. |
| 09–0C | Hall Z[0..3] | INT16 | Hall sensor Z-axis measurements. |

---

### 0x1A06 – Capacitor Voltage Reading

| SubIndex | Name | Data Type | Description |
|:--------:|:-----|:---------:|:------------|
| 00 | Max SubIndex | UINT8 | Number of mapped objects. |
| 01 | Capacitor Voltage | UINT16 | Measured capacitor supply voltage. |


## SM2 (0x1C12) – RxPDO Assignment (Master --> Slave)

| SubIndex | Index | Name | Data Type | Description |
|:--------:|:-----:|:-----|:---------:|:------------|
| 00 | — | Max SubIndex | `UNSIGNED8` | Number of assigned RxPDOs. |
| 01 | `0x1600` | Command RxPDO | `UNSIGNED16` | PDO mapping assigned to Sync Manager 2. |

---

## 0x1600 – Command RxPDO

| SubIndex | Object | Name | Data Type | Description |
|:--------:|:------:|:-----|:---------:|:------------|
| 00 | 0x0003 | Max SubIndex | `UNSIGNED8` | Number of mapped objects. |
| 01 | `0x6040` | Control Word | `UNSIGNED16` | CiA 402 control word used to command the device state. |
| 02 | `0x6060` | Operation Modes | `UNSIGNED8` | Selects the requested device operation mode. |
| 03 | `0x7000` | Magnet Command | `UNSIGNED8` | Command value used to control the magnet. |
```

---

# Testing
## Hot-Plug Controller