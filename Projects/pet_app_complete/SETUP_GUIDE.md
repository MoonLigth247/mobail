# Тэжээвэр Амьтан Үрчлэх App - Setup Guide

## Шат дараалал

### 1. Flutter суулгах

```bash
# Flutter татаж суулгах
# https://flutter.dev/docs/get-started/install

# Flutter зөв суусан эсэхийг шалгах
flutter doctor
```

### 2. Төслийг нээх

```bash
cd pet_adoption_app
flutter pub get
```

### 3. Firebase тохируулах

#### A. Firebase Console дээр project үүсгэх
1. https://console.firebase.google.com/ руу орно
2. "Add project" дарж шинэ project үүсгэнэ
3. Project нэр: "pet-adoption-app"

#### B. Android тохируулах

1. Firebase Console → Project Settings → Add app → Android
2. Package name: `com.example.pet_adoption_app`
3. `google-services.json` файл татаж авна
4. `android/app/` folder дотор хуулна

#### C. iOS тохируулах (optional)

1. Firebase Console → Add app → iOS
2. Bundle ID: `com.example.petAdoptionApp`
3. `GoogleService-Info.plist` файл татаж авна
4. `ios/Runner/` folder дотор хуулна

#### D. Firebase Authentication идэвхжүүлэх

1. Firebase Console → Build → Authentication
2. "Get started" дарна
3. Sign-in method → Email/Password → Enable

#### E. Firestore Database үүсгэх

1. Firebase Console → Build → Firestore Database
2. "Create database" дарна
3. Start in **test mode** (development-д)
4. Location: asia-northeast1 (Tokyo) эсвэл хамгийн ойр газар

### 4. Google Maps API тохируулах

#### A. Google Cloud Console дээр API идэвхжүүлэх

1. https://console.cloud.google.com/ руу орно
2. Firebase project сонгоно
3. APIs & Services → Library
4. "Maps SDK for Android" хайж идэвхжүүлнэ
5. "Maps SDK for iOS" хайж идэвхжүүлнэ (iOS-д)

#### B. API Key үүсгэх

1. APIs & Services → Credentials
2. "Create credentials" → API Key
3. API Key-г хуулж авна

#### C. Android дээр тохируулах

`android/app/src/main/AndroidManifest.xml` файлыг нээж:

```xml
<application>
    <!-- Энэ мөрийг application tag дотор нэмнэ -->
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="YOUR_API_KEY_HERE"/>
    ...
</application>
```

#### D. iOS дээр тохируулах (optional)

`ios/Runner/AppDelegate.swift` файлыг нээж:

```swift
import GoogleMaps

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    GMSServices.provideAPIKey("YOUR_API_KEY_HERE")
    GeneratedPluginRegistrant.register(with: self)
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

### 5. Dependencies татах

```bash
flutter pub get
```

### 6. Төхөөрөмж/Эмулятор ажиллуулах

```bash
# Android emulator
flutter emulators --launch <emulator_id>

# Эсвэл бодит төхөөрөмж холбоно
```

### 7. Апп ажиллуулах

```bash
flutter run
```

### 8. Sample өгөгдөл нэмэх (optional)

`lib/main.dart` файлд sample өгөгдөл нэмэх код нэмнэ:

```dart
import 'sample_data.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  
  // Sample өгөгдөл нэмэх (нэг удаа л ажиллуулах)
  // await sampleDataNemeh();
  
  runApp(MyApp());
}
```

Апп ажиллуулсны дараа comment-г арилгаж дахин ажиллуулна. Өгөгдөл нэмэгдсэний дараа дахин comment хийнэ.

## Алдаа засах

### Алдаа 1: Firebase initialization failed
**Шалтгаан:** google-services.json эсвэл GoogleService-Info.plist файл олдохгүй
**Шийдэл:** Firebase Console-с файлууд дахин татаж зөв folder-д хуулах

### Алдаа 2: Google Maps харагдахгүй
**Шалтгаан:** API key идэвхгүй эсвэл буруу
**Шийдэл:** 
- API key идэвхжүүлсэн эсэхийг шалгах
- AndroidManifest.xml дотор зөв оруулсан эсэхийг шалгах
- Billing идэвхжүүлсэн эсэхийг шалгах (Google Cloud)

### Алдаа 3: Package import error
**Шалтгаан:** Dependencies татагдаагүй
**Шийдэл:**
```bash
flutter clean
flutter pub get
```

### Алдаа 4: Build gradle error (Android)
**Шалтгаан:** compileSdkVersion эсвэл minSdkVersion тохиромжгүй
**Шийдэл:** `android/app/build.gradle` файлд:
```gradle
android {
    compileSdkVersion 33
    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 33
    }
}
```

## Шалгах

Апп амжилттай ажиллаж байгаа эсэхийг дараах байдлаар шалгана:

### ✅ Checklist:
- [ ] Апп эхлэх үед Login screen харагдана
- [ ] Signup хийж болно
- [ ] Login хийж болно
- [ ] Home screen дээр 6 төрөл харагдана
- [ ] Төрөл дээр дарахад Pet List нээгдэнэ
- [ ] Pet card дээр дарахад Detail харагдана
- [ ] Үрчлэх товч дарахад dose calculator ажиллана
- [ ] Map icon дарахад газрын зураг нээгдэнэ
- [ ] Animation-үүд smooth байна

## Unit Test ажиллуулах

```bash
cd packages/pet_dose_calculator
flutter test
```

Бүх тест ногоон байх ёстой.

## Build үүсгэх

### Android APK:
```bash
flutter build apk --release
```

APK байршил: `build/app/outputs/flutter-apk/app-release.apk`

### Android App Bundle:
```bash
flutter build appbundle
```

### iOS:
```bash
flutter build ios --release
```

## Төслийн бүтэц

```
pet_adoption_app/
├── android/              # Android specific files
├── ios/                  # iOS specific files  
├── lib/                  # Dart code
│   ├── main.dart
│   ├── models/
│   ├── services/
│   └── screens/
├── packages/
│   └── pet_dose_calculator/
├── pubspec.yaml
├── README.md
├── DOCUMENTATION.md
└── SETUP_GUIDE.md
```

## Дараагийн алхамууд

1. Sample өгөгдөл нэмэх
2. Зураг upload функц нэмэх (Firebase Storage)
3. UI design сайжруулах
4. Push notification нэмэх
5. Production-д deploy хийх

## Тусламж

Асуудал гарвал:
- Firebase дээр logs шалгах
- `flutter doctor` ажиллуулах
- `flutter clean` болон `flutter pub get` дахин хийх
- Stack trace уншаж алдааг олох

## Хувилбарууд

- Flutter: 3.x
- Dart: 3.x
- Firebase Core: 2.24.0
- Firebase Auth: 4.15.0
- Cloud Firestore: 4.13.0
- Google Maps: 2.5.0

Амжилт хүсье! 🎉
