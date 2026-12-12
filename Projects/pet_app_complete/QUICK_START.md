# 🚀 QUICK START - Pet Adoption App

Энэ нь **БҮРЭН** Flutter project юм. Бүх platform файлуудтай!

## ✅ Шаардлага

- Flutter SDK суусан байх
- Android Studio эсвэл VS Code
- Android эмулятор эсвэл утас

## 🎯 5 Алхамд ажиллуулах

### 1️⃣ Flutter SDK шалгах
```bash
flutter doctor
```

Бүгд зөв харагдах ёстой. Асуудал байвал Flutter website-с зааварчилгаа үзнэ.

### 2️⃣ Төслийн folder руу орох
```bash
cd pet_app_complete
```

### 3️⃣ Dependencies татах
```bash
flutter pub get
```

### 4️⃣ Төхөөрөмж холбох/ажиллуулах
```bash
# Утас эсвэл эмулятор шалгах
flutter devices

# Хэрэв Android эмулятор байвал:
flutter emulators
flutter emulators --launch <emulator-name>
```

### 5️⃣ Апп ажиллуулах! 🎉
```bash
flutter run
```

---

## ⚠️ Анхааруулга

### Firebase тохируулах шаардлагатай:

1. **Firebase Console** (https://console.firebase.google.com)
   - Шинэ project үүсгэх
   - Android app нэмэх
   - `google-services.json` файл татах
   - `android/app/` folder дотор хийх

2. **Authentication идэвхжүүлэх**
   - Firebase Console → Authentication
   - Email/Password идэвхжүүлэх

3. **Firestore Database үүсгэх**
   - Firebase Console → Firestore Database
   - Test mode-д үүсгэх

### Google Maps API тохируулах:

1. **Google Cloud Console** (https://console.cloud.google.com)
   - Maps SDK for Android идэвхжүүлэх
   - API Key үүсгэх

2. **API Key оруулах**
   - `android/app/src/main/AndroidManifest.xml` нээх
   - `YOUR_API_KEY_HERE` гэсэн хэсгийг өөрийн API key-гээр солих:
   ```xml
   <meta-data
       android:name="com.google.android.geo.API_KEY"
       android:value="ЭНЭ_ХЭСЭГ_СОЛИХ"/>
   ```

---

## 📱 Эхний удаа ажиллуулах

Апп анх удаа ажиллахад Login screen харагдана:

1. **Бүртгүүлэх** дарж шинэ account үүсгэх
2. Имэйл + нууц үг оруулах
3. Home screen нээгдэнэ
4. Төрөл сонгож амьтад харах

---

## 🧪 Sample өгөгдөл нэмэх (Optional)

Firestore дээр sample амьтдын өгөгдөл нэмэхийн тулд:

1. `lib/main.dart` файл нээх
2. Доорх код-ыг uncomment хийх:
```dart
import 'sample_data.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  
  // Энэ мөрийг uncomment хий (нэг удаа л!)
  await sampleDataNemeh();
  
  runApp(MyApp());
}
```
3. Апп ажиллуулах (нэг удаа)
4. Дахин comment хийх

---

## 🛠️ Түгээмэл асуудал

### "Gradle build failed"
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

### "No devices found"
Android эмулятор ажиллуулах:
```bash
flutter emulators
flutter emulators --launch <name>
```

### "Firebase error"
- `google-services.json` файл `android/app/` дотор байгаа эсэхийг шалгах
- Firebase Console дээр app бүртгэгдсэн эсэхийг шалгах

### "Google Maps харагдахгүй"
- API key идэвхжүүлсэн эсэхийг шалгах
- AndroidManifest.xml дотор зөв оруулсан эсэхийг шалгах
- Google Cloud Console дээр billing идэвхжүүлсэн эсэхийг шалгах

---

## 📂 Project бүтэц

```
pet_app_complete/
├── android/              ✅ Бүрэн Android project
│   ├── app/
│   │   ├── build.gradle
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       └── kotlin/
│   ├── build.gradle
│   └── settings.gradle
├── lib/                  ✅ Flutter Dart code
│   ├── main.dart
│   ├── models/
│   ├── services/
│   └── screens/
├── packages/             ✅ Custom package
│   └── pet_dose_calculator/
├── pubspec.yaml          ✅ Dependencies
└── README.md
```

---

## ✅ Checklist

Апп зөв ажиллаж байгаа эсэхийг шалгах:

- [ ] `flutter doctor` амжилттай
- [ ] `flutter pub get` ажиллалаа
- [ ] Эмулятор/утас холбогдсон
- [ ] Апп ажиллаж Login screen харагдлаа
- [ ] Signup/Login ажиллаж байна
- [ ] Home screen харагдана
- [ ] Pet list нээгдэнэ
- [ ] Pet detail харагдана
- [ ] Map нээгдэнэ

---

## 🎓 Дэлгэрэнгүй

- **README.md** - Ерөнхий танилцуулга
- **DOCUMENTATION.md** - Техникийн дэлгэрэнгүй
- **SETUP_GUIDE.md** - Firebase болон Maps setup

---

## 🎉 Амжилт!

Асуулт байвал:
- GitHub issues үүсгэх
- Stack Overflow дээр асуух
- Flutter documentation үзэх

Happy coding! 🚀
