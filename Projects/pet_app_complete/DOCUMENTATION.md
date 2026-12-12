# Тэжээвэр Амьтан Үрчлэх App - Дэлгэрэнгүй Баримт

## Төслийн Тойм

Энэ төсөл нь Flutter framework ашиглан бүтээсэн тэжээвэр амьтан үрчлэх мобайл апп юм. Firebase, Google Maps, custom package, animation зэрэг технологи ашигласан.

## Технологийн Stack

- **Frontend:** Flutter (Dart)
- **Backend:** Firebase (Authentication + Firestore)
- **Maps:** Google Maps API
- **Animations:** Flutter Animation framework
- **Custom Package:** pet_dose_calculator

## Архитектур

### 1. Folder Structure

```
pet_adoption_app/
├── lib/
│   ├── main.dart              # App entry point
│   ├── models/                # Data models
│   │   └── pet.dart
│   ├── services/              # Business logic
│   │   ├── auth_service.dart
│   │   └── database_service.dart
│   ├── screens/               # UI screens
│   │   ├── login_screen.dart
│   │   ├── home_screen.dart
│   │   ├── pet_list_screen.dart
│   │   ├── pet_detail_screen.dart
│   │   └── map_screen.dart
│   └── sample_data.dart       # Test data
└── packages/
    └── pet_dose_calculator/   # Custom package
        ├── lib/
        │   └── dose.dart
        └── test/
            └── dose_test.dart
```

### 2. Data Flow

```
User Input → Screen → Service → Firebase → Stream → Screen → UI Update
```

## Core Features

### 1. Firebase Authentication

**Файл:** `lib/services/auth_service.dart`

Функцүүд:
- `бүртгүүлэх(имэйл, нууцҮг)` - Шинэ хэрэглэгч бүртгэх
- `нэвтрэх(имэйл, нууцҮг)` - Хэрэглэгч нэвтрүүлэх
- `гарах()` - Гарах
- `хэрэглэгчТөлөв` - Stream хэрэглэгчийн төлөв

**Жишээ:**
```dart
final AuthService _authService = AuthService();

// Нэвтрэх
String? алдаа = await _authService.нэвтрэх(имэйл, нууцҮг);
if (алдаа == null) {
  // Амжилттай нэвтэрлээ
}
```

### 2. Firestore Database

**Файл:** `lib/services/database_service.dart`

Функцүүд:
- `бүхАмьтад()` - Stream бүх амьтдыг авах
- `төрлөөрШүүх(төрөл)` - Төрлөөр шүүх
- `нэрээрХайх(хайлт)` - Нэрээр хайх
- `амьтанНэмэх(pet)` - Шинэ амьтан нэмэх
- `үрчлэх(id)` - Үрчлэгдсэн гэж тэмдэглэх

**Жишээ:**
```dart
StreamBuilder<List<Pet>>(
  stream: _dbService.төрлөөрШүүх('Муур'),
  builder: (context, snapshot) {
    if (snapshot.hasData) {
      List<Pet> муурууд = snapshot.data!;
      // UI харуулах
    }
  },
)
```

### 3. Animations

Дараах animation-ууд ашигласан:

#### FadeTransition (Login → Home)
```dart
PageRouteBuilder(
  transitionsBuilder: (context, animation, secondaryAnimation, child) {
    return FadeTransition(opacity: animation, child: child);
  },
)
```

#### SlideTransition (Home → Pet List)
```dart
var begin = Offset(1.0, 0.0);
var end = Offset.zero;
return SlideTransition(
  position: animation.drive(Tween(begin: begin, end: end)),
  child: child,
);
```

#### ScaleTransition (Like button)
```dart
ScaleTransition(
  scale: Tween<double>(begin: 1.0, end: 1.2).animate(_animController),
  child: Icon(Icons.favorite),
)
```

#### TweenAnimationBuilder (List items)
```dart
TweenAnimationBuilder<double>(
  tween: Tween(begin: 0.0, end: 1.0),
  duration: Duration(milliseconds: 400),
  builder: (context, value, child) {
    return Transform.translate(
      offset: Offset(0, 50 * (1 - value)),
      child: Opacity(opacity: value, child: child),
    );
  },
)
```

### 4. Custom Package: pet_dose_calculator

**Файл:** `packages/pet_dose_calculator/lib/dose.dart`

Амьтны эмийн тун тооцоолох package.

#### Функцүүд:

1. **weightBasedDose(жин, tунPerKg)**
   - Жингээр тун тооцоолох
   - Жишээ: 5kg амьтан, 10mg/kg → 50mg

2. **ageBasedDose(насСар, тунХувь)**
   - Насаар тун тооцоолох
   - 0-6 сар: 50%
   - 6-12 сар: 75%
   - 12+ сар: 100%

3. **combinedDose(жин, насСар, үндсэнТун)**
   - Жин + нас хослуулсан тун

4. **dailyFrequency(нийтТун, нэгУдаагийнТун)**
   - Өдөрт хэдэн удаа өгөх

5. **isSafeDose(тун, максТун)**
   - Тун аюулгүй эсэх шалгах

6. **getDoseRecommendation(жин, насСар)**
   - Зөвлөмж авах

#### Ашиглах:

```dart
import 'package:pet_dose_calculator/dose.dart';

// Жингээр тун тооцоолох
double тун = DoseCalculator.weightBasedDose(5.0, 10.0);
print('Тун: $тун mg'); // 50.0 mg

// Зөвлөмж авах
String зөвлөмж = DoseCalculator.getDoseRecommendation(3.5, 8);
print(зөвлөмж); // "Стандарт тун хэрэглэж болно."
```

#### Unit Tests:

```bash
cd packages/pet_dose_calculator
flutter test
```

Tests:
- ✅ Жингээр тун тооцоолох
- ✅ Насаар тун тооцоолох
- ✅ Өдрийн давтамж
- ✅ Тун аюулгүй эсэх
- ✅ Алдаа шалгах

### 5. Google Maps Integration

**Файл:** `lib/screens/map_screen.dart`

Функцүүд:
- Google Maps харуулах
- Амьтдын байршил marker-ээр харуулах
- Zoom in/out
- Миний байршил харах (MyLocation toggle)

**Онцлог:**
- Улаанбаатарын төвд анхны камер
- Marker дээр дарахад pet detail дэлгэц нээнэ
- Real-time байршил харах боломжтой

```dart
GoogleMap(
  initialCameraPosition: CameraPosition(
    target: LatLng(47.9184, 106.9177),
    zoom: 12,
  ),
  markers: _markers,
  myLocationEnabled: _байршилХарах,
  zoomControlsEnabled: true,
)
```

## UI/UX Design

### Өнгөний схем:
- Primary: `#E8B4BC` (ягаан гоо)
- Secondary: `#8B6F72` (хүрэн)
- Background: `#E8B4BC`
- Card: Цагаан

### Typography:
- Title: Bold, 28px
- Body: Regular, 14-16px
- Caption: 12px

### Animations timing:
- Screen transition: 400-500ms
- Button press: 200-300ms
- List items: 400ms + стagger

## Firestore Data Structure

### Collection: `pets`

```json
{
  "нэр": "string",
  "төрөл": "string",
  "насСар": number,
  "жин": number,
  "хүйс": "string",
  "байршил": "string",
  "өргөрөг": number,
  "уртраг": number,
  "зураг": "string (URL)",
  "тайлбар": "string",
  "байгууллага": "string",
  "утас": "string",
  "үрчлэгдсэн": boolean
}
```

## App Flow

```
1. App эхлэх
   ↓
2. Firebase initialization
   ↓
3. Auth төлөв шалгах
   ├─ Нэвтэрсэн → Home Screen
   └─ Нэвтрээгүй → Login Screen
       ↓
4. Login/Signup
   ↓
5. Home Screen (төрөл сонгох)
   ↓
6. Pet List (grid view)
   ↓
7. Pet Detail (dose calculator)
   ↓
8. Үрчлэх товч
```

## Шаардлага хангасан байдал

| Шаардлага | Хангасан эсэх | Файл |
|-----------|---------------|------|
| Firebase Auth | ✅ | auth_service.dart |
| Firestore DB | ✅ | database_service.dart |
| Screen transition anim | ✅ | login_screen.dart → home |
| Button press anim | ✅ | pet_detail_screen.dart |
| List fade/slide anim | ✅ | pet_list_screen.dart |
| Custom package | ✅ | pet_dose_calculator/ |
| Unit tests | ✅ | dose_test.dart |
| Google Maps | ✅ | map_screen.dart |
| Zoom | ✅ | zoomControlsEnabled |
| MyLocation | ✅ | myLocationEnabled |
| Markers (bonus) | ✅ | _марkerҮүсгэх() |

## Testing

### Manual Testing Checklist:
- [ ] Login амжилттай болох
- [ ] Signup шинэ хэрэглэгч бүртгэх
- [ ] Төрөл сонгоход list харагдах
- [ ] Pet card дээр дарахад detail нээх
- [ ] Dose calculator тун зөв тооцоолох
- [ ] Үрчлэх товч ажиллах
- [ ] Map marker-үүд харагдах
- [ ] MyLocation toggle ажиллах
- [ ] Animation-үүд smooth байх

### Unit Tests:
```bash
cd packages/pet_dose_calculator
flutter test
```

Бүх тест амжилттай давах ёстой.

## Deployment

### Android:
1. `android/app/build.gradle` минимум SDK = 21
2. Google Maps API key нэмэх
3. Firebase google-services.json файл нэмэх
4. `flutter build apk`

### iOS:
1. `ios/Runner/Info.plist` зөвшөөрөл нэмэх
2. Google Maps API key нэмэх
3. Firebase GoogleService-Info.plist нэмэх
4. `flutter build ios`

## Сайжруулах боломж

1. **Хайлт:** Full-text search Firestore дээр
2. **Filter:** Жин, нас, байршлаар filter
3. **Favorites:** Хадгалсан амьтад
4. **Chat:** Байгууллагатай чат хийх
5. **Push notification:** Шинэ амьтан нэмэгдэхэд мэдэгдэл
6. **Image upload:** Firestore Storage ашиглах
7. **Social sharing:** Амьтныг хуваалцах

## Асуулт-Хариулт

**Q: Firebase error гарвал яах вэ?**
A: google-services.json болон GoogleService-Info.plist файлууд зөв суусан эсэхийг шалга.

**Q: Google Maps харагдахгүй байвал?**
A: API key идэвхжүүлсэн эсэх, AndroidManifest.xml дотор зөв оруулсан эсэхийг шалга.

**Q: Animation хурдан/удаан байвал?**
A: Duration-г өөрчил: `Duration(milliseconds: 400)`

**Q: Package import хийхэд алдаа гарвал?**
A: `flutter pub get` дахин ажиллуул.

## Дүгнэлт

Энэ төсөл нь Firebase, Google Maps, Custom Package, Animation зэрэг олон технологи хослуулсан бүрэн гүйцэд Flutter апп юм. Бүх шаардлагыг хангасан бөгөөд код нь ойлгомжтой, баримтжуулалт сайтай байна.
