BLOCK RACER OFFLINE — PROYEK ANDROID

Isi ZIP ini adalah proyek Android Studio yang membungkus game HTML offline
menjadi aplikasi Android layar penuh (landscape). File game disimpan lokal
di app/src/main/assets/index.html, jadi game tidak membutuhkan internet.

CARA MEMBUAT APK:
1. Ekstrak ZIP ini.
2. Buka Android Studio.
3. Pilih Open, lalu pilih folder BlockRacerAndroid.
4. Tunggu Gradle Sync selesai (pertama kali perlu internet untuk mengunduh komponen build).
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug akan muncul di app/build/outputs/apk/debug/app-debug.apk.

Catatan:
- Ini proyek sumber Android, bukan file APK yang sudah dikompilasi.
- Lingkungan pembuatan saat ini tidak memiliki Android SDK/Gradle untuk mengompilasi APK.
- Setelah APK terpasang, gameplay berjalan offline.
