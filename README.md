# 📶 LTE Timer — Qurilish Qo'llanmasi

## Ilova nima qiladi?
- LTE ONLY rejimini yoqadi (faqat 4G/LTE)
- 5 daqiqadan 1 soatgacha taymer o'rnatish imkoni
- Timer tugagach, avtomatik ravishda avtomatik rejimga qaytadi
- Bildirisnomada qolgan vaqt ko'rsatiladi

---

## 1-usul: Android Studio orqali (Tavsiya etiladi)

1. **Android Studio** yuklab oling: https://developer.android.com/studio
2. Bu papkani oching: `File → Open → LteTimer papkasini tanlang`
3. Gradle sync bo'lishini kuting (2-5 daqiqa)
4. Telefoningizni USB orqali ulang
5. `Run` tugmasini bosing ▶️

---

## 2-usul: Online Builder (Android Studio o'rnatmasdan)

1. https://appetize.io yoki https://www.jdoodle.com saytiga boring
2. Yoki GitHub Actions orqali build qiling

---

## 3-usul: Termux (Telefonda to'g'ridan-to'g'ri)

```bash
pkg install gradle openjdk-17
cd LteTimer
gradle assembleDebug
```

APK joylashuvi: `app/build/outputs/apk/debug/app-debug.apk`

---

## ADB Ruxsati (BIR MARTA)

Ilovani o'rnatgandan so'ng, kompyuterda:

```bash
adb shell pm grant com.ltetimer.app android.permission.WRITE_SECURE_SETTINGS
```

### ADB o'rnatish:
- **Windows**: https://developer.android.com/tools/releases/platform-tools ni yuklab, PATH ga qo'shing
- **Mac**: `brew install android-platform-tools`
- **Linux**: `sudo apt install adb`

### USB Debug yoqish:
1. Sozlamalar → Telefon haqida → "Qurilish raqami"ni 7 marta bosing
2. Sozlamalar → Dasturchilar uchun → USB disk raskadrovkasi = ON

---

## Muammo yechimlari

| Muammo | Yechim |
|--------|--------|
| Ilova ishlaydi, lekin tarmoq o'zgarmaydi | ADB ruxsatini bering |
| Taymer to'xtaydi | Telefon batareyasini tejash sozlamalarida ilova uchun cheklovni olib tashlang |
| Bildirishnoma ko'rinmaydi | Sozlamalar → Ilovalar → LTE Timer → Bildirisnomalar = ON |
