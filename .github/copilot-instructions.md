# Vehicle Maintenance Tracker - Flutter Project

## Project Overview
This is a comprehensive Flutter mobile application for tracking vehicle maintenance activities. The app includes features for managing multiple vehicles, logging maintenance records, setting reminders, and tracking expenses with visual analytics.

## Project Setup Complete
✅ Flutter project initialized with GetX state management  
✅ Hive database configured for local data persistence  
✅ All core models created (Vehicle, MaintenanceLog, Reminder, Expense)  
✅ State management controllers implemented  
✅ UI screens and widgets developed  
✅ Color theme (Black, White, Red, Green) applied throughout  

## Key Technologies
- **Framework**: Flutter 3.0+
- **State Management**: GetX 4.6.5
- **Local Database**: Hive 2.2.3
- **Charts**: FL Chart 0.64.0
- **Date Handling**: Intl 0.18.0
- **Notifications**: Flutter Local Notifications 16.1.0

## File Structure
```
lib/
├── main.dart
├── models/ (Vehicle, MaintenanceLog, Reminder, Expense)
├── services/ (DatabaseService)
├── controllers/ (VehicleController, MaintenanceController, etc.)
├── screens/ (Dashboard, VehicleInfo, MaintenanceLog, Reminder, Expense, Profile)
├── widgets/ (Reusable card components)
├── theme/ (App theme and colors)
└── utils/ (Date utilities)
```

## Building and Running

### Generate Hive Adapters
Before running the app for the first time, generate the Hive adapters:
```bash
flutter pub run build_runner build
```

### Run the Application
```bash
flutter run
```

### Run on Specific Device
```bash
flutter run -d <device-id>
```

## Development Notes
- All data is persisted locally using Hive
- GetX handles state management and reactive updates
- The app supports dark UI with black/white/red/green color theme
- Charts and visualizations use FL Chart for expense analysis

## Next Steps for Enhancement
1. Implement push notifications for reminders
2. Add cloud sync capability
3. Create edit functionality for maintenance logs and reminders
4. Add photo attachment feature
5. Implement recurring maintenance patterns
6. Add PDF export for maintenance history

## Testing
To run tests (if added):
```bash
flutter test
```

## Build APK/App Bundle
For Android:
```bash
flutter build apk --release
flutter build appbundle --release
```

For iOS:
```bash
flutter build ios --release
```
