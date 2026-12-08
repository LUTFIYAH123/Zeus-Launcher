# TE Launcher — Signed Release APK

Workflow ini membangun **APK release bertanda tangan**, lalu menerbitkannya ke GitHub Releases. APK release memerlukan keystore milik pemilik aplikasi. Jangan pernah mengunggah file keystore atau password ke repository.

## 1. Siapkan keystore satu kali

Buat keystore pribadi di komputer atau Termux yang memiliki Java `keytool`:

```bash
keytool -genkeypair -v -keystore te-launcher-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias te-launcher
```

Simpan file `te-launcher-release.jks`, password keystore, alias, dan password key di tempat aman. **Jangan membuat keystore baru untuk setiap rilis** karena pembaruan aplikasi harus ditandatangani dengan kunci yang sama.

## 2. Buat nilai Base64

Di Linux/Termux:

```bash
base64 te-launcher-release.jks | tr -d '\n'
```

Salin hasilnya. Jangan kirim hasil, password, atau file `.jks` ke chat atau commit repository.

## 3. Tambahkan GitHub Actions Secrets

Repository → Settings → Secrets and variables → Actions → New repository secret. Buat empat secrets berikut:

| Nama secret | Isi |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Hasil Base64 dari file `.jks` |
| `ANDROID_KEYSTORE_PASSWORD` | Password keystore |
| `ANDROID_KEY_ALIAS` | `te-launcher` (atau alias yang kamu pilih) |
| `ANDROID_KEY_PASSWORD` | Password key |

## 4. Upload ke repository

Letakkan file `TE-Launcher-Sprint1-FIXED.zip` di root repository dan file workflow ini di `.github/workflows/android.yml`. Commit keduanya. Workflow akan otomatis berjalan.

## 5. Ambil APK

Jika Actions berhasil, buka tab **Releases** repository dan unduh `app-release.apk`. File yang sama juga tersedia sebagai Actions Artifact selama 30 hari.

## Catatan

- APK ini release-signed, bukan debug-signed.
- Simpan backup keystore dengan aman. Kehilangan kunci dapat menghalangi pembaruan aplikasi yang sudah terpasang.
- Build belum dianggap berhasil sampai GitHub Actions selesai dengan status hijau dan APK muncul di Releases.
- Sebelum distribusi luas, uji instalasi dan fungsi launcher pada beberapa perangkat Android.
