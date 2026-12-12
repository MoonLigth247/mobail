# Тэжээвэр Амьтан Үрчлэх App

Flutter апп бүтээсэн. Firebase Authentication, Firestore, Google Maps, Animation ашигласан.

## Онцлогууд

### 1. Firebase Integration
- ✅ Firebase Authentication (имэйл/нууц үг)
- ✅ Firestore Database (амьтдын мэдээлэл хадгалах)
- ✅ Амьтдын мэдээллийг CRUD үйлдлүүд

### 2. Animation (Chapter 12)
- ✅ Screen transition animation (FadeTransition, SlideTransition)
- ✅ Button press animation (ScaleTransition)
- ✅ List item fade/slide animation (TweenAnimationBuilder)
- ✅ Login screen animations

### 3. Custom Flutter Package
- ✅ **pet_dose_calculator** package үүсгэсэн
- ✅ DoseCalculator class
- ✅ weightBasedDose, ageBasedDose функцүүд
- ✅ Unit tests бичсэн

### 4. Google Maps
- ✅ MapView page (амьтдын байршил харах)
- ✅ Zoom functionality
- ✅ MyLocation toggle
- ✅ Pet location markers (5% bonus)

## Суулгах

### 1. Dependencies татах
```bash
flutter pub get
```

### 2. Firebase тохируулах

**Android:** `android/app/google-services.json` файл нэмнэ
**iOS:** `ios/Runner/GoogleService-Info.plist` файл нэмнэ

Firebase Console дээр project үүсгээд:
- Authentication идэвхжүүлэх (Email/Password)
- Firestore Database үүсгэх
- Android/iOS app бүртгэх

### 3. Google Maps API тохируулах

**Android:** `android/app/src/main/AndroidManifest.xml` дотор:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_API_KEY_HERE"/>
```

**iOS:** `ios/Runner/AppDelegate.swift` дотор:
```swift
GMSServices.provideAPIKey("YOUR_API_KEY_HERE")
```

### 4. Ажиллуулах
```bash
flutter run
```

## Файлын бүтэц

```
lib/
├── main.dart                 # Main entry point
├── models/
│   └── pet.dart             # Pet model
├── services/
│   ├── auth_service.dart    # Firebase Auth
│   └── database_service.dart # Firestore
├── screens/
│   ├── login_screen.dart    # Login/Signup
│   ├── home_screen.dart     # Home with categories
│   ├── pet_list_screen.dart # Pet grid view
│   ├── pet_detail_screen.dart # Pet details
│   └── map_screen.dart      # Google Maps
└── packages/
    └── pet_dose_calculator/  # Custom package
        ├── lib/
        │   └── dose.dart
        └── test/
            └── dose_test.dart
```

## Дэлгэцүүд

1. **Login Screen** - Firebase authentication
2. **Home Screen** - Амьтдын төрлөөр ангилах
3. **Pet List Screen** - Grid view дээр амьтдыг харах
4. **Pet Detail Screen** - Амьтны дэлгэрэнгүй + dose calculator
5. **Map Screen** - Google Maps дээр байршил харах

## Custom Package Ашиглах

```dart
import 'package:pet_dose_calculator/dose.dart';

// Жингээр тун тооцоолох
double тун = DoseCalculator.weightBasedDose(5.0, 10.0); // 50mg

// Насаар тун тооцоолох  
double насныТун = DoseCalculator.ageBasedDose(8, 100.0); // 75mg

// Зөвлөмж авах
String зөвлөмж = DoseCalculator.getDoseRecommendation(жин, нас);
```

## Unit Tests ажиллуулах

```bash
cd packages/pet_dose_calculator
flutter test
```

## Шаардлагууд хангасан эсэх

- ✅ Firebase Authentication
- ✅ Firestore Database
- ✅ 4+ төрлийн animation
- ✅ Custom Flutter package
- ✅ Unit tests
- ✅ Google Maps MapView
- ✅ Zoom functionality
- ✅ MyLocation toggle
- ✅ Markers (5% bonus)

## Тэмдэглэл

- Монгол хэл дээр variable нэрүүд ашигласан
- Энгийн, ойлгомжтой код бичсэн
- Student-friendly implementation
