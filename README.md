# App Go — Flutter Source Code

Source code aplikasi Flutter **App Go**. Paket ini hanya berisi source aplikasi (client), tanpa backend, tanpa server VPS, tanpa konfigurasi API, dan tanpa konfigurasi database/Firebase.

## Identitas aplikasi

- Nama aplikasi: **App Go**
- Application ID / namespace: `com.utdsoftware.appgo`
- URL scheme: `appgo`
- Deep link host: `appgo.example.com`

## Yang sudah dikosongkan

- Tidak ada folder server/backend di paket ini.
- `API_BASE_URL` default kosong (`String.fromEnvironment('API_BASE_URL', defaultValue: '')`).
- Tidak ada `google-services.json` / `GoogleService-Info.plist` milik proyek Firebase mana pun.
- Tidak ada URL atau kredensial backend lama.

## Cara menjalankan

```bash
cd app
flutter pub get
flutter run --dart-define=API_BASE_URL=https://domain-backend-anda.com
```

Jika ingin memakai Firebase/push notification, buat project Firebase sendiri lalu letakkan `google-services.json` di `app/android/app/` dan/atau `GoogleService-Info.plist` di `app/ios/Runner/`.

## Build APK release

```bash
cd app
flutter build apk --release --dart-define=API_BASE_URL=https://domain-backend-anda.com
```

Pastikan konfigurasi signing (`android/key.properties` dan keystore) dibuat sendiri; paket ini tidak menyertakan keystore atau kredensial apa pun.
