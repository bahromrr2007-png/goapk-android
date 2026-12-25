# G'ijduvon Go — mijoz APK (Android)

Ilova sayt (`APP_URL/app/user`) ni to'liq ekranli oynada ochadi: GPS, rasm tanlash, orqaga tugmasi, telefon va xarita havolalari ishlaydi.
Sayt HTTPS bo'lishi shart (oddiy `http` ruxsat etilmagan).

## 1-usul: GitHub Actions (kompyuterga hech narsa o'rnatmasdan)
1. Loyihani GitHubga yuklang.
2. Actions → "Mijoz APK" → Run workflow → `app_url` ga saytingiz manzilini yozing (masalan `https://gijduvongo.uz`).
3. 3–5 daqiqadan keyin tugagach, pastdagi Artifacts dan `app-debug.apk` ni yuklab oling va telefonga o'rnating.

## 2-usul: Android Studio
`android-customer` papkasini oching, `gradle.properties` dagi `APP_URL` ni o'zgartiring, Build → Build APK.

## 3-usul: buyruq qatori (JDK 17 + Android SDK bor kompyuterda)
`gradle assembleDebug -PAPP_URL=https://sizning-domen.uz` → `app/build/outputs/apk/debug/app-debug.apk`

Eslatma: bu "debug" imzosidagi APK, to'g'ridan-to'g'ri o'rnatish uchun yaroqli. Google Play uchun alohida imzo (keystore) va `assembleRelease` kerak.
