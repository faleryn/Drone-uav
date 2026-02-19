# FPV Racing Drone Flight Controller

Program Arduino untuk mengendalikan quadcopter FPV racing dengan konfigurasi frame X, dilengkapi dengan IMU (MPU6050), kontrol PID, mode race agresif, dan OSD overlay.

## 📋 Fitur

- ✈️ **Quadcopter X-Frame Control** - Support konfigurasi X-frame dengan 4 motor
- 🎮 **RC Input Control** - Menerima sinyal dari RC transmitter pada 5 channel
- 📡 **Dual Flight Mode** - Mode Normal (stabil) dan Mode Race (agresif)
- 🔄 **PID Controller** - Kontrol Roll, Pitch, dan Yaw dengan PID terpisah
- 📊 **IMU Integration** - Menggunakan MPU6050 dengan Complementary Filter
- 🔋 **Battery Monitoring** - Monitoring tegangan baterai LiPo dengan warning
- 🔊 **Audio Feedback** - Buzzer untuk feedback status drone
- 💾 **OSD Display** - Support untuk OSD module MAX7456 (Telemetri)
- ⚡ **250Hz Loop Rate** - Update rate 250Hz untuk stabilitas maksimal

## 🔧 Hardware Requirements

### Microcontroller
- Arduino Mega 2560 (atau kompatibel)

### Sensors
- **MPU6050** - 6-axis IMU (Gyroscope + Accelerometer)
  - I2C Address: 0x68
  - Connected via I2C (SDA, SCL)

### Motor & ESC
- 4x Brushless Motor (DL) 
- 4x Electronic Speed Controller (ESC) compatible dengan PWM 1000-2000μs
- Motors dapat menggunakan lilin prop standar FPV

### RC Receiver
- RC Receiver 5-channel minimum
- Channels:
  - Throttle (CH1)
  - Roll (CH2)
  - Pitch (CH3)
  - Yaw (CH4)
  - ARM Switch (CH5)
  - Race Mode Switch (CH6)

### Peripheral
- 1x Buzzer (piezo speaker)
- 1x LED Status
- Power supply untuk sistem: 5V (selama programming/testing)
- LiPo Battery: 4S (16.8V recommended)

### Optional
- OSD Module MAX7456 (untuk overlay telemetri FPV)
- Voltage divider untuk battery monitoring (R1=10kΩ, R2=2kΩ)

## 📌 Pin Configuration

```
MOTOR OUTPUTS:
- PIN_MOTOR_FL (4)  : Front Left Motor
- PIN_MOTOR_FR (5)  : Front Right Motor
- PIN_MOTOR_RL (6)  : Rear Left Motor
- PIN_MOTOR_RR (7)  : Rear Right Motor

RC INPUTS:
- PIN_RX_THROTTLE (8)  : Throttle channel
- PIN_RX_ROLL (9)      : Roll channel
- PIN_RX_PITCH (10)    : Pitch channel
- PIN_RX_YAW (11)      : Yaw channel
- PIN_RX_ARM (12)      : Arm/Disarm switch
- PIN_RX_RACE_MODE (13): Race mode toggle

PERIPHERAL:
- PIN_BUZZER (3)       : Audio feedback
- PIN_LED_STATUS (2)   : Status indicator LED
- PIN_BATTERY (A0)     : Analog input untuk baterai

I2C (MPU6050):
- SDA (20) : Data
- SCL (21) : Clock

SPI (OSD MAX7456):
- PIN_OSD_CS (53)      : Chip Select
- PIN_OSD_MOSI (51)    : Master Out Slave In
- PIN_OSD_MISO (50)    : Master In Slave Out
- PIN_OSD_SCK (52)     : Serial Clock
```

## ⚙️ Instalasi & Setup

### 1. Persiapan Hardware
- Pasang MPU6050 di posisi yang stabil (center of gravity)
- Kalibrasi ESC melalui RC transmitter sebelum first flight
- Pastikan motor berputar dengan arah yang benar (lihat dokumentasi ESC)
- Hubungkan voltage divider ke pin A0 untuk monitoring baterai

### 2. Upload Code
```bash
1. Buka Arduino IDE
2. Open file: drone_race_fpv.ino
3. Select Board: Arduino Mega 2560
4. Select Port: COM (sesuaikan dengan koneksi)
5. Click Upload atau tekan Ctrl+U
```

### 3. Kalibrasi Awal
Setelah upload berhasil:
```
- Buka Serial Monitor (115200 baud)
- Drone akan otomatis melakukan kalibrasi gyro pada startup
- Pastikan drone tetap diam selama kalibrasi
- Tunggu hingga muncul pesan "Kalibrasi selesai!"
- Sistem siap untuk armed
```

## 🚀 Cara Penggunaan

### Mode Operasi

**Normal Mode:**
- Terbang stabil untuk pembelajaran/latihan
- Max angle tilt: 30°
- Tuning PID lebih konservatif

**Race Mode:**
- Terbang agresif untuk racing/freestyle
- Max angle tilt: 60°
- Tuning PID lebih responsif
- Toggle via Race Mode switch di remote

### Kontrol Dasar

| Kontrol | Fungsi |
|---------|--------|
| **Throttle** | Dorong up/down untuk naik/turun |
| **Roll** | Left/right untuk bergerak samping |
| **Pitch** | Forward/backward untuk bergerak maju/mundur |
| **Yaw** | Left/right untuk memutar |
| **ARM Switch** | Push up untuk arm, push down untuk disarm |
| **Race Mode** | Push up untuk race mode, push down untuk normal |

### Safety Features

✅ **Throttle Safety** - Tidak bisa arm jika throttle tidak di posisi minimum  
✅ **Low Battery Warning** - Buzzer akan bunyi jika baterai < 14V (4S)  
✅ **Motor Failsafe** - Motor otomatis off saat disarm  
✅ **Integral Anti-Windup** - Mencegah overshooting kontrol  
✅ **Mode Switching Reset** - PID integral di-reset saat ganti mode  

## 🎛️ PID Tuning

### Normal Mode (Stabilitasi)
```cpp
Roll:
  KP: 1.3  (Proportional gain)
  KI: 0.04 (Integral gain)
  KD: 18.0 (Derivative gain)

Pitch: (sama dengan Roll)

Yaw:
  KP: 4.0
  KI: 0.02
  KD: 0.0
```

### Race Mode (Agresif)
```cpp
Roll:
  KP: 2.5
  KI: 0.05
  KD: 25.0

Pitch: (sama dengan Roll)

Yaw:
  KP: 5.0
  KI: 0.02
  KD: 0.0
```

### Cara Tuning
1. Mulai dengan value Race Mode
2. Jika oscillating (bergetar): turunkan KD
3. Jika response lambat: naikkan KP atau KI
4. Jika overshoot: turunkan KP atau turunkan KI
5. Test di ground terlebih dahulu sebelum test terbang

## 📈 Monitoring

### Serial Output
Buka Serial Monitor (115200 baud) untuk melihat:
- Status kalibrasi gyro
- Offset gyro X, Y, Z
- Status arm/disarm dan flight time
- Telemetri real-time (voltage, throttle, angles, etc)
- Battery warning

Contoh output:
```
==============================
  DRONE RACE + FPV - Arduino  
==============================
Kalibrasi Gyro... Jaga drone tetap diam!
Kalibrasi selesai!
Offset X: 0.45
Offset Y: -0.12
Offset Z: 0.08
>> Baterai: 16.2V
>> Sistem siap! Tunggu ARM...
>> DRONE ARMED!
V:16.1V THR:15% R:2.3 P:-1.5 ARM:Y RACE:N T:15s
```

## 🐛 Troubleshooting

| Masalah | Penyebab | Solusi |
|---------|----------|--------|
| Serial tidak terbaca | Baud rate salah | Ganti ke 115200 |
| Motor tidak merespons | ESC belum dikalibrasi | Kalibrasi ESC dulu |
| Drone berputar/tidak stabil | IMU tidak terkalibrasi | Restart, pastikan drone diam |
| Drone miring terus | MPU6050 tidak level | Periksa mounting, kalibrasi ulang |
| Baterai warning terus bunyi | Tegangan rendah/divider salah | Charge baterai atau adjust ratio |
| RC input tidak terbaca | Pin/wiring RC salah | Periksa koneksi RC receiver |
| Tidak bisa arm | Throttle belum di minimum | Turunkan throttle semua |

## 📊 Spesifikasi Teknis

- **Loop Rate**: 250 Hz (4ms per loop)
- **IMU Update**: Real-time dengan complementary filter
- **PID Type**: Cascaded (angle-based + rate-based via gyro)
- **Motor Protocol**: PWM standard 1000-2000 microsecond
- **RC Protocol**: Standard PWM pulse 1000-2000 microsecond
- **Battery Monitoring**: ADC dengan voltage divider (max 25.2V range)
- **Communication**: Serial UART 115200 baud for debug

## 📝 Notes & Improvements

### Fitur yang dapat ditambahkan:
- [ ] Kalman Filter untuk IMU (lebih akurat dari complementary)
- [ ] Altitude hold + barometer
- [ ] GPS integration untuk stabilisasi
- [ ] Gyro anti-aliasing filter yang lebih baik
- [ ] Bluetooth module untuk wireless tuning
- [ ] Full OSD implementation dengan MAX7456 library
- [ ] SD card logging untuk flight data
- [ ] Multi-rotor support (hexacopter, octocopter)

### Code Improvements:
- Gunakan interrupt untuk RC input (lebih reliable)
- Implement LowPassFilter untuk sensor noise
- Add watchdog timer
- Optimize power consumption

## ⚠️ Peringatan Keselamatan

1. **Propeller Berbahaya** - Selalu lepas propeller saat programming
2. **Lakukan Pre-Flight Check**:
   - Periksa motor spin direction
   - Cek propeller balance
   - Verifikasi kalibrasi ESC
   - Pastikan kabel tidak longgar
3. **Terbang di Area Aman** - Jauh dari orang, hewan, dan benda bernilai
4. **Battery Safety** - Jangan overcharge LiPo, gunakan balance charger
5. **Start Slow** - Mulai dengan throttle rendah dan hover test dulu

## 📄 License

Bebas untuk digunakan, dimodifikasi, dan didistribusikan dengan menyertakan credit kepada original author.

## 🤝 Kontribusi

Untuk peningkatan atau perbaikan bug, silakan fork dan buat pull request.

---

**Last Updated**: 2026  
**Version**: 1.0  
**Status**: Stable/Testing
