# ilmistan

# Ilmistan - Land of Knowledge

## 📱 Flutter Educational Platform for Afghan Students & Teachers

Ilmistan ("Land of Knowledge") is a production-ready multilingual learning app designed specifically for Afghan students and teachers, built with Flutter and focused on accessibility, cultural relevance, and monetization.

## 🎯 Project Mission

Deliver accessible, culturally resonant education in Pashto (RTL), Dari (RTL), and English (LTR) with offline support, gamification, and modern UI for the Afghan educational community.

## 👥 Target Users

- **Students (15-30)**: Low-end Android devices, limited bandwidth, offline content needs
- **Teachers**: Non-technical users needing easy content creation tools
- **Admins**: Content moderation and management capabilities

## 🚀 Core Features (MVP)

### 🔐 Authentication

- Email/phone with OTP verification
- Role selection (Student/Teacher)

### 🌍 Localization

- English (default), Pashto & Dari RTL support
- Onboarding language switching

### 📚 Course System

- Categorized course catalog with search/filters
- Multiple lesson types: Text, images, PDF, video, quizzes
- Course details with progressive learning

### 💾 Offline Support

- Download individual lessons or full courses
- 2 concurrent downloads with resume support

### 👨‍🏫 Teacher Tools

- WYSIWYG content editor
- Media upload with progress tracking
- Course submission for admin approval

### 💰 Monetization

- One-time course purchases
- Platform fee 20%, teacher keeps 80%
- Payouts via mobile money/bank transfer

### 🏆 Gamification

- Points system for completions and quizzes
- Leaderboards (weekly/monthly/all-time)
- Streak tracking with privacy options

### 🎨 UI/UX

- Light/dark themes with Afghan-inspired gradients
- Modern fonts (Noto Sans Arabic for Pashto/Dari)
- Micro-interactions and smooth animations

## 🛠 Technical Stack

### Frontend

- **Framework**: Flutter (latest stable)
- **State Management**: Riverpod
- **Navigation**: Go Router
- **Local Storage**: Hive

### Backend

- **MVP**: Firebase (Auth, Firestore, Storage, Functions)
- **Future**: Self-hosted Node.js/PostgreSQL

### Key Packages

```
flutter_localizations, easy_localization
flutter_riverpod, go_router
hive, hive_flutter
firebase_auth, cloud_firestore, firebase_storage
video_player, chewie/better_player
cached_network_image, connectivity_plus
dio, flutter_secure_storage
```

## 📁 Project Structure

```
lib/
├── main.dart                 # App entry point
├── app/                     # App configuration
│   ├── app.dart
│   └── routes.dart
├── features/                # Feature-based architecture
│   ├── auth/
│   ├── courses/
│   ├── profile/
│   └── leaderboard/
├── shared/                  # Shared resources
│   ├── widgets/
│   ├── services/
│   ├── models/
│   └── utils/
├── core/                    # Core functionality
│   ├── localization/
│   ├── theme/
│   └── constants/
└── generated/              # Auto-generated files
```

## 🎨 Design System

### Colors (Afghan-inspired)

- **Primary**: Green (#16A34A) - Growth & Knowledge
- **Secondary**: Blue (#1E40AF) - Trust & Stability
- **Accent**: Gold (#CA8A04) - Heritage & Quality

### Typography

- **English**: Noto Sans/Serif
- **Pashto/Dari**: Noto Sans Arabic (RTL support)

## 🔄 Development Phases

1. **Phase 1**: Flutter skeleton, localization, theme, navigation, auth
2. **Phase 2**: Course catalog, lesson display, offline cache
3. **Phase 3**: Teacher course creation, admin approval UI
4. **Phase 4**: Monetization, purchase flow, payouts
5. **Phase 5**: Offline download manager, Hive sync
6. **Phase 6**: Gamification, points, leaderboards
7. **Phase 7**: Testing, CI/CD, Play Store release

## 📊 Data Models

### User

```dart
{
  id: string,
  name: string,
  email: string,
  phone: string?,
  role: 'student' | 'teacher',
  language: 'en' | 'ps' | 'dr',
  avatarUrl: string?,
  walletBalance: number
}
```

### Course

```dart
{
  id: string,
  title: string,
  description: string,
  teacherId: string,
  price: number,
  thumbnailUrl: string,
  status: 'draft' | 'pending' | 'approved' | 'rejected'
}
```

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (latest stable)
- Android Studio / VS Code
- Firebase project setup

### Installation

```bash
flutter pub get
flutter run
```

### Building for Production

```bash
flutter build apk --release
```

## 🎯 MVP Goals

- 500+ users in 3 months
- 4+ star Play Store rating
- 100+ courses at launch
- Support for low-end devices (1-2GB RAM)

## 🔒 Security & Privacy

- HTTPS & secure tokens
- Encrypted local storage
- Minimal personal data collection
- Teacher ID verification for monetization

## 📈 Analytics & Monitoring

- Firebase Analytics & Crashlytics
- User registrations, purchases, DAU
- Lesson completion rates
- Offline download metrics

---

_Built with ❤️ for the future of Afghan education_
