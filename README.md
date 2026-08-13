# SiAbsen

![Platform](https://img.shields.io/badge/platform-ESP32-000000?style=flat-square)
![Framework](https://img.shields.io/badge/framework-Arduino-00979D?style=flat-square)
![Database](https://img.shields.io/badge/database-Cloud%20Firestore-FFCA28?style=flat-square)
![Status](https://img.shields.io/badge/status-active-success?style=flat-square)

**SiAbsen** adalah perangkat presensi berbasis sidik jari menggunakan ESP32, sensor fingerprint R307/AS608, OLED, buzzer, dan Cloud Firestore. Firmware ini dirancang agar proses pemindaian tetap responsif meskipun perangkat sedang berkomunikasi dengan internet.

Proyek ini digunakan untuk mendukung sistem presensi guru di **MTs Salafiyah Purwakarta**.

## Fitur utama

- Identifikasi sidik jari menggunakan sensor R307/AS608.
- Pencatatan presensi masuk ke Cloud Firestore.
- Penentuan status `hadir` atau `terlambat` berdasarkan batas toleransi sesi.
- Pencegahan presensi ganda untuk guru yang sama pada tanggal yang sama.
- Pembukaan dan penutupan sesi secara otomatis berdasarkan hari dan jam.
- Enrollment sidik jari yang dipicu dari aplikasi web.
- Penghapusan sidik jari yang dipicu dari aplikasi web.
- Informasi status, pesan kesalahan, dan jam WIB pada layar OLED.
- Pola bunyi buzzer yang berbeda untuk setiap hasil pemindaian.
- Heartbeat berkala untuk menunjukkan bahwa perangkat masih online.
- Sinkronisasi waktu menggunakan NTP.
- Login Firebase menggunakan Anonymous Authentication.
- Percobaan ulang ketika pembacaan sidik jari atau pengiriman presensi gagal.
- Restart otomatis setelah kegagalan Firestore berulang.

## Alur sistem

```mermaid
flowchart TD
    A["Sensor sidik jari"] --> B["ESP32"]
    B --> C["Firebase Authentication"]
    C --> D["Cloud Firestore"]
    E["Aplikasi admin"] <--> D
    B --> F["OLED dan buzzer"]
```

ESP32 memprioritaskan pemindaian sidik jari. Polling Firestore ditunda ketika ada jari pada sensor sehingga komunikasi HTTPS tidak membuat perangkat terlambat merespons pengguna.

## Perangkat yang dibutuhkan

| Komponen | Jumlah | Keterangan |
| --- | ---: | --- |
| ESP32 development board | 1 | Pengendali utama dan koneksi Wi-Fi |
| Sensor fingerprint R307/AS608 | 1 | Penyimpanan dan pencocokan sidik jari |
| OLED SSD1306 128×64 I²C | 1 | Menampilkan status perangkat |
| Buzzer aktif | 1 | Memberikan umpan balik suara |
| Kabel jumper | Secukupnya | Menyambungkan komponen |
| Catu daya | 1 | Sesuaikan dengan kebutuhan ESP32 dan modul |

## Wiring

| Perangkat | Pin perangkat | Pin ESP32 |
| --- | --- | --- |
| OLED SSD1306 | SDA | GPIO 18 |
| OLED SSD1306 | SCL | GPIO 19 |
| Sensor fingerprint | TX | GPIO 16 (RX2) |
| Sensor fingerprint | RX | GPIO 17 (TX2) |
| Buzzer aktif | Signal | GPIO 23 |
| Semua modul | GND | GND |

> Periksa spesifikasi tegangan sensor fingerprint dan buzzer yang digunakan. Jangan menghubungkan modul ke tegangan yang tidak didukung. Jika buzzer langsung berbunyi terus saat ESP32 dinyalakan, sesuaikan nilai `BUZZER_LOW_TRIGGER` di firmware.

## Library Arduino

Pasang library berikut melalui **Arduino IDE → Library Manager**:

- Adafruit Fingerprint Sensor Library
- Adafruit GFX Library
- Adafruit SSD1306
- ArduinoJson versi 6 atau 7

Library `WiFi`, `HTTPClient`, `WiFiClientSecure`, `Wire`, dan `time` tersedia bersama paket board ESP32.

## Persiapan Firebase

1. Buat atau pilih sebuah project di [Firebase Console](https://console.firebase.google.com/).
2. Aktifkan **Cloud Firestore**.
3. Buka **Authentication → Sign-in method** lalu aktifkan **Anonymous**.
4. Salin Firebase Web API Key dan Project ID.
5. Buat dokumen Firestore yang dibutuhkan oleh sistem atau biarkan aplikasi admin membuatnya.
6. Atur **Firestore Security Rules** sesuai kebutuhan aplikasi.

> Jangan menggunakan Firestore dalam test mode untuk penggunaan produksi. Anonymous Authentication hanya memastikan permintaan memiliki token; keamanan akses tetap ditentukan oleh Firestore Security Rules.

## Konfigurasi firmware

Sebelum melakukan kompilasi, isi konfigurasi berikut pada firmware lokal:

```cpp
const char* WIFI_SSID           = "NAMA_WIFI";
const char* WIFI_PASSWORD       = "PASSWORD_WIFI";
const char* FIREBASE_API_KEY    = "FIREBASE_WEB_API_KEY";
const char* FIREBASE_PROJECT_ID = "FIREBASE_PROJECT_ID";
```

Jangan commit nilai asli ke repository publik. Versi yang disimpan di GitHub sebaiknya tetap menggunakan placeholder:

```cpp
const char* WIFI_SSID           = "MASUKAN PUNYA ANDA";
const char* WIFI_PASSWORD       = "MASUKAN PUNYA ANDA";
const char* FIREBASE_API_KEY    = "MASUKAN PUNYA ANDA";
const char* FIREBASE_PROJECT_ID = "MASUKAN PUNYA ANDA";
```

Untuk pengembangan berikutnya, konfigurasi rahasia sebaiknya dipindahkan ke `secrets.h`, lalu file tersebut dimasukkan ke `.gitignore`.

## Struktur data Firestore

Firmware membaca atau menulis koleksi dan dokumen berikut:

| Path | Fungsi | Field utama |
| --- | --- | --- |
| `sesi_aktif/current` | Status sesi presensi saat ini | `status`, `namaSesi`, `toleransiMenit`, `jamMulai`, `tanggal`, `dibukaOtomatis`, `diakhiriOtomatis` |
| `jadwal_otomatis/current` | Jadwal buka dan tutup sesi | `aktif`, `namaSesi`, `toleransiMenit`, `jamBuka`, `jamTutup`, `hariAktif` |
| `enroll_requests/current` | Permintaan pendaftaran sidik jari | `status`, `fingerprintId`, `pesan`, `respondedAt` |
| `delete_requests/current` | Permintaan penghapusan sidik jari | `status`, `fingerprintId`, `pesan`, `respondedAt` |
| `attendance/{id_tanggal}` | Presensi seorang guru pada satu tanggal | `teacherId`, `tanggal`, `status`, `jamMasuk` |
| `device_logs/{logId}` | Log hasil pemindaian dan kesalahan | `fingerprintId`, `sukses`, `keterangan`, `waktu` |
| `device_logs/heartbeat` | Status online perangkat | `fingerprintId`, `sukses`, `keterangan`, `waktu` |

ID dokumen presensi menggunakan pola:

```text
{fingerprintId}_{YYYY-MM-DD}
```

Contoh: `12_2026-08-13`. Pola ini mencegah satu ID sidik jari membuat lebih dari satu presensi pada hari yang sama.

Field `teacherId` pada firmware ini berisi `fingerprintId` dalam bentuk teks. Nilainya harus sama dengan data guru yang digunakan oleh aplikasi web.

### Format `hariAktif`

Field `hariAktif` berupa tujuh karakter `0` atau `1`:

| Indeks | Hari |
| ---: | --- |
| 0 | Minggu |
| 1 | Senin |
| 2 | Selasa |
| 3 | Rabu |
| 4 | Kamis |
| 5 | Jumat |
| 6 | Sabtu |

Nilai `1` berarti jadwal aktif pada hari tersebut. Contoh `0111110` berarti aktif Senin sampai Jumat.

## Instalasi dan upload

1. Clone repository ini.

   ```bash
   git clone <URL_REPOSITORY>
   cd <NAMA_FOLDER_REPOSITORY>
   ```

2. Buka file firmware melalui Arduino IDE.
3. Pasang paket board ESP32 melalui **Boards Manager**.
4. Pasang seluruh library yang tercantum pada bagian sebelumnya.
5. Isi konfigurasi Wi-Fi dan Firebase secara lokal.
6. Pilih board yang sesuai, misalnya **ESP32 Dev Module**.
7. Pilih port perangkat.
8. Klik **Verify**, kemudian **Upload**.
9. Buka **Serial Monitor** pada baud rate `115200` untuk melihat proses koneksi dan diagnosis.

Saat pertama kali menyala, perangkat akan:

1. Memeriksa OLED dan sensor fingerprint.
2. Menghubungkan ESP32 ke Wi-Fi.
3. Menyinkronkan waktu melalui NTP menggunakan zona waktu WIB (`UTC+7`).
4. Login anonim ke Firebase.
5. Mengirim heartbeat dan masuk ke kondisi siap.

## Pola buzzer

| Kondisi | Pola bunyi |
| --- | --- |
| Presensi berhasil | 1 beep pendek |
| Terlambat | 2 beep pendek |
| Sudah presensi hari ini | 1 beep panjang |
| Sidik jari tidak terdaftar | 2 beep panjang |
| Peringatan atau offline | 1 beep pendek |
| Kesalahan penyimpanan | 1 beep panjang tegas |

## Troubleshooting

### Sensor fingerprint tidak terdeteksi

- Pastikan TX sensor terhubung ke GPIO 16 dan RX sensor ke GPIO 17.
- Pastikan TX dan RX tidak tertukar.
- Periksa GND dan tegangan sensor.
- Pastikan baud rate sensor sesuai dengan firmware, yaitu `57600`.

### OLED tidak menampilkan apa pun

- Periksa sambungan SDA dan SCL.
- Firmware menggunakan alamat I²C `0x3C`.
- Pastikan modul mendapat tegangan dan ground yang benar.

### Login anonim Firebase gagal

- Periksa `FIREBASE_API_KEY` dan `FIREBASE_PROJECT_ID`.
- Pastikan Anonymous Sign-in sudah diaktifkan.
- Lihat kode HTTP pada Serial Monitor.

### Presensi ditolak karena belum ada sesi

- Pastikan dokumen `sesi_aktif/current` berstatus `aktif`.
- Pastikan field `tanggal` sama dengan tanggal hari ini dalam zona WIB.
- Jika memakai jadwal otomatis, periksa `aktif`, `jamBuka`, `jamTutup`, dan `hariAktif`.

### Sidik jari kadang tidak terbaca

- Bersihkan permukaan sensor.
- Tempelkan jari secara rata sampai proses selesai.
- Pastikan koneksi sensor stabil.
- Firmware mencoba pembacaan hingga empat kali sebelum menyatakan gagal.

## Catatan keamanan

- Jangan simpan SSID, password Wi-Fi, API key, token, atau kredensial lain di repository publik.
- Batasi akses Firestore melalui Security Rules; jangan hanya mengandalkan Anonymous Authentication.
- Firmware saat ini menggunakan `client.setInsecure()`, sehingga sertifikat TLS tidak diverifikasi. Untuk penggunaan produksi, pasang root CA yang sesuai dan aktifkan verifikasi sertifikat.
- Batasi siapa yang dapat membuat permintaan enrollment dan penghapusan sidik jari dari aplikasi admin.
- Jangan menyimpan citra sidik jari mentah di Firestore. Firmware ini hanya menyimpan template pada memori sensor dan ID referensinya pada sistem.

## Batasan saat ini

- Sistem mencatat presensi masuk saja.
- Zona waktu ditetapkan ke WIB (`UTC+7`).
- Kapasitas ID enrollment dibatasi pada ID `1–127` oleh logika firmware.
- Perangkat memerlukan Wi-Fi dan Firestore agar dapat mencatat presensi.
- Token autentikasi menggunakan akun anonim Firebase.

## Pengembangan lanjutan

Beberapa peningkatan yang dapat ditambahkan:

- Memindahkan kredensial ke `secrets.h`.
- Verifikasi sertifikat TLS menggunakan root CA.
- Dukungan presensi pulang.
- Penyimpanan antrean presensi lokal ketika internet terputus.
- Dukungan zona waktu yang dapat dikonfigurasi.
- Firebase App Check atau autentikasi perangkat yang lebih kuat.
- Pembaruan firmware melalui OTA.
- Pengujian otomatis untuk parser payload Firestore dan logika jadwal.

## Kontribusi

Issue dan pull request dipersilakan. Saat melaporkan masalah, sertakan:

- Tipe board ESP32.
- Model sensor fingerprint.
- Versi library yang digunakan.
- Log Serial Monitor yang relevan tanpa kredensial atau data sensitif.

---

Dibuat untuk membantu proses presensi yang lebih cepat, terukur, dan mudah dipantau.
