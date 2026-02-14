# Family Health - Multi-Generational Health Monitoring App

A comprehensive Flutter health monitoring application designed for families to track fitness, health metrics, and wellness across all age groups from children to seniors.

## 📱 Screenshots
> Add screenshots here

## 🎥 Demo
> Add demo video/GIF here

## 📖 Description

Family Health is an all-in-one health and wellness platform that enables families to monitor and manage health data for multiple family members. The app features step counting, health metrics tracking, emergency alerts, medication reminders, and family connectivity features. Built with Firebase and Supabase backends, it provides real-time health monitoring and comprehensive analytics for the entire family.

## ✨ Features

### Health Tracking
- **Step Counter**: Real-time pedometer using device sensors
- **Activity Monitoring**: Track daily activities and exercise
- **Health Metrics**: Monitor vital signs (heart rate, blood pressure, etc.)
- **Sleep Tracking**: Monitor sleep patterns and quality
- **Calorie Tracking**: Log meals and track caloric intake
- **Water Intake**: Daily hydration reminders and tracking

### Family Features
- **Multi-User Profiles**: Separate profiles for each family member
- **Age-Appropriate Tracking**: Customized metrics for different age groups
- **Family Dashboard**: Overview of entire family's health
- **Emergency Contacts**: Quick access to emergency services
- **Location Sharing**: Share location with family during emergencies
- **Medication Reminders**: Schedule and track medications for elderly members

### Smart Features
- **AI Health Insights**: Personalized health recommendations
- **Goal Setting**: Set and achieve fitness goals
- **Progress Charts**: Visual representation with FL Chart
- **Voice Alerts**: Audio notifications for elderly users
- **Background Services**: Continuous health monitoring
- **Offline Mode**: Track health even without internet

### Notifications & Alerts
- **Medication Reminders**: Never miss a dose
- **Activity Reminders**: Stay active throughout the day
- **Emergency Alerts**: Instant notifications for health emergencies
- **Achievement Notifications**: Celebrate fitness milestones

## 🛠 Tech Stack

- **Framework**: Flutter 3.0+
- **Language**: Dart
- **State Management**: Flutter Riverpod & Provider
- **Backend**: 
  - Supabase (Primary backend)
  - Firebase (Authentication, Messaging, Firestore, Functions)
- **Database**: Supabase PostgreSQL & Cloud Firestore
- **Sensors**: 
  - Pedometer (^4.0.1) - Step counting
  - Sensors Plus (^4.0.2) - Device sensors
  - Health (^9.0.0) - iOS Health & Google Fit integration
- **Location**: Geolocator (^10.1.0)
- **Audio**: 
  - Audioplayers (^5.2.1)
  - Flutter TTS (^3.8.3) - Text-to-speech
  - Audio Session (^0.1.18)
- **Background Services**:
  - Flutter Background Service (^5.0.5)
  - Workmanager (^0.5.2)
- **Charts**: FL Chart (^0.64.0) - Data visualization
- **Notifications**: Flutter Local Notifications (^16.2.0)
- **Networking**: Dio (^5.3.2)
- **Storage**: Shared Preferences (^2.2.0)
- **Permissions**: Permission Handler (^11.1.0)
- **Other**: 
  - Intl (^0.18.1) - Date formatting
  - UUID (^4.2.1) - Unique identifiers
  - Connectivity Plus (^5.0.2) - Network status
  - Contacts Service (^0.6.3) - Emergency contacts

## 🏗 Architecture

### Project Structure
```
lib/
├── models/
│   ├── user_profile.dart
│   ├── health_data.dart
│   ├── activity.dart
│   └── family_member.dart
├── screens/
│   ├── dashboard/         # Main family dashboard
│   ├── profile/           # Individual profiles
│   ├── tracking/          # Health tracking
│   ├── analytics/         # Charts and insights
│   ├── emergency/         # Emergency features
│   └── settings/          # App settings
├── services/
│   ├── health_service.dart
│   ├── sensor_service.dart
│   ├── notification_service.dart
│   ├── location_service.dart
│   └── firebase_service.dart
├── providers/             # Riverpod providers
├── widgets/               # Reusable components
└── utils/
    ├── constants.dart
    └── helpers.dart
```

### Backend Architecture
- **Supabase**: Primary backend for health data storage
- **Firebase Auth**: User authentication and management
- **Cloud Firestore**: Real-time family data synchronization
- **Firebase Functions**: Backend logic and data processing
- **Firebase Messaging**: Push notifications
- **Firebase App Check**: Security and bot protection

## 👨‍💻 My Role & Contributions

**Position**: Lead Developer & Health Tech Architect

### Key Responsibilities
- Architected multi-generational health monitoring system
- Developed sensor integration for accurate step counting
- Built real-time family health dashboard
- Integrated iOS Health and Google Fit APIs
- Implemented background health monitoring services
- Created emergency alert system with location sharing
- Designed age-appropriate UI for different family members
- Led team of developers in feature implementation

### Technical Contributions
- Built efficient sensor data processing pipeline
- Implemented dual-backend architecture (Supabase + Firebase)
- Developed background service for continuous monitoring
- Created voice alert system for elderly users
- Built comprehensive analytics with custom charts
- Implemented offline-first data synchronization
- Optimized battery usage for all-day monitoring

### Design Contributions
- Designed family-centric dashboard
- Created accessibility features for elderly users
- Implemented child-friendly activity tracking
- Designed emergency interface for quick access

## 🚀 Getting Started

### Prerequisites
```bash
flutter --version  # Flutter 3.0 or higher
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/family-health.git
cd family-health
```

2. Install dependencies
```bash
flutter pub get
```

3. Set up Firebase & Supabase
- Configure Firebase project
- Set up Supabase project
- Add configuration files

4. Run the app
```bash
flutter run
```

## 📦 Key Dependencies

- `flutter_riverpod: ^2.4.0` - State management
- `supabase_flutter: ^2.0.0` - Backend
- `firebase_core: ^4.0.0` - Firebase initialization
- `firebase_auth: ^6.0.0` - Authentication
- `cloud_firestore: ^6.0.0` - Database
- `pedometer: ^4.0.1` - Step counting
- `health: ^9.0.0` - Health data integration
- `geolocator: ^10.1.0` - Location services
- `fl_chart: ^0.64.0` - Data visualization
- `flutter_background_service: ^5.0.5` - Background tasks
- `flutter_local_notifications: ^16.2.0` - Notifications
- `flutter_tts: ^3.8.3` - Text-to-speech

## 🔐 Security & Privacy

- HIPAA-compliant data handling
- Encrypted health data storage
- Secure authentication with Firebase
- Permission-based family access
- Data anonymization for analytics
- Emergency access controls

## 📊 Performance

- Optimized sensor polling for battery efficiency
- Efficient data synchronization
- Background service optimization
- Lazy loading of health history
- Cached data for offline access

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](../LICENSE) file for details.

## 📧 Contact

**Developer**: Shoeb
**Project Link**: [https://github.com/yourusername/family-health](https://github.com/yourusername/family-health)

---

Built with ❤️ for Family Wellness
