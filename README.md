# Vehicle Maintenance Tracker

A comprehensive Flutter mobile application designed to help users efficiently manage and track their vehicle maintenance activities. This app supports multiple vehicles, provides maintenance logging, expense tracking, and scheduled reminders.

## Features

### 🚗 Multi-Vehicle Support
- Add and manage multiple vehicle profiles
- Quick vehicle switching from the dashboard
- Vehicle details including make, model, year, license plate, and mileage

### 📋 Maintenance Logging
- Record maintenance activities (oil changes, tire rotations, inspections, etc.)
- Track service dates and mileage
- Store mechanic/service center information
- Attach invoice numbers and costs
- Add detailed notes for each service

### ⏰ Reminder Management
- Schedule maintenance reminders based on dates
- Set optional mileage-based reminders
- Mark reminders as active/inactive
- View upcoming, overdue, and all reminders
- Get alerts for upcoming services

### 💰 Expense Tracking
- Log maintenance expenses by category
- Track payment methods
- Visual breakdown of expenses by category (Pie charts)
- Monthly expense trends (Bar charts)
- Total expense summaries

### 📊 Dashboard Overview
- Quick view of all vehicles
- Summary of upcoming reminders
- Recent maintenance history
- Total expenses at a glance
- Quick navigation to detailed sections

## Color Theme
The application uses a professional color scheme:
- **Primary Black** (#1A1A1A) - Main text and headers
- **Primary White** (#FFFFFF) - Background and cards
- **Primary Red** (#E63946) - Alerts and important actions
- **Primary Green** (#06A77D) - Success and positive actions

## Project Structure

```
lib/
├── main.dart                           # Entry point
├── models/
│   ├── vehicle.dart                   # Vehicle data model
│   ├── maintenance_log.dart           # Maintenance log model
│   ├── reminder.dart                  # Reminder model
│   └── expense.dart                   # Expense model
├── services/
│   └── database_service.dart          # Hive database operations
├── controllers/
│   ├── vehicle_controller.dart        # Vehicle state management
│   ├── maintenance_controller.dart    # Maintenance state management
│   ├── reminder_controller.dart       # Reminder state management
│   └── expense_controller.dart        # Expense state management
├── screens/
│   ├── dashboard_screen.dart          # Main dashboard
│   ├── vehicle_info_screen.dart       # Vehicle details
│   ├── maintenance_log_screen.dart    # Maintenance logging
│   ├── reminder_setup_screen.dart     # Reminder management
│   ├── expense_tracker_screen.dart    # Expense tracking
│   └── profile_management_screen.dart # Vehicle profile management
├── widgets/
│   ├── vehicle_card.dart              # Vehicle display card
│   ├── maintenance_card.dart          # Maintenance log card
│   ├── reminder_card.dart             # Reminder display card
│   └── expense_card.dart              # Expense display card
├── theme/
│   └── app_theme.dart                 # App theme and styling
└── utils/
    └── date_utils.dart                # Date formatting utilities
```

## Dependencies

- **get** (^4.6.5) - State management and navigation
- **hive** (^2.2.3) - Local database
- **hive_flutter** (^1.1.0) - Hive integration with Flutter
- **intl** (^0.18.0) - Internationalization and date formatting
- **fl_chart** (^0.64.0) - Charts for expense visualization
- **flutter_local_notifications** (^16.1.0) - Local notifications
- **timezone** (^0.9.0) - Timezone support for reminders
- **table_calendar** (^3.0.9) - Calendar widget
- **uuid** (^4.0.0) - Unique ID generation

## Getting Started

### Prerequisites
- Flutter SDK (version 3.0.0 or higher)
- Dart SDK
- Android Studio or Xcode (for emulator)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd vehicle_maintenance_tracker
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Generate Hive adapters**
   ```bash
   flutter pub run build_runner build
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

## Usage

### Adding a Vehicle
1. Navigate to "My Vehicles" from the menu
2. Click the "Add Vehicle" button
3. Fill in the vehicle details (make, model, year, license plate, mileage)
4. Click "Save"

### Logging Maintenance
1. From the dashboard or maintenance section, click the "+" button
2. Select the service type from the dropdown
3. Enter the service date and current mileage
4. (Optional) Add cost, mechanic info, and notes
5. Click "Save"

### Setting Reminders
1. Navigate to the "Reminders" section
2. Click "+" to add a new reminder
3. Select the service type and reminder date
4. (Optional) Set mileage-based reminders
5. Click "Save"

### Tracking Expenses
1. Go to "Expense Tracker"
2. View overview with category breakdown and charts
3. Click "History" to see all expense records
4. Total expenses update automatically

### Managing Multiple Vehicles
1. Use the vehicle selector chips on the dashboard to switch vehicles
2. All data (logs, reminders, expenses) is filtered by selected vehicle
3. Manage vehicles in the "My Vehicles" section

## Data Persistence

The app uses **Hive** for local data storage:
- All data is stored locally on the device
- No internet connection required
- Data persists between app sessions
- Database is automatically initialized on app startup

## Future Enhancements

- [ ] Push notifications for reminders
- [ ] Cloud sync functionality
- [ ] Fuel economy tracking
- [ ] Service cost estimates
- [ ] Export maintenance history as PDF
- [ ] Photos for maintenance records
- [ ] Integration with mechanic services
- [ ] Recurring maintenance patterns
- [ ] Dark mode support
- [ ] Multi-language support

## Architecture

The app follows Clean Architecture principles with separation of concerns:

- **Models** - Data entities with Hive annotations
- **Services** - Business logic and database operations
- **Controllers** - State management using GetX
- **Screens** - UI presentation layer
- **Widgets** - Reusable UI components
- **Theme** - Centralized styling

## State Management

The app uses **GetX** for:
- Reactive state management
- Navigation
- Dependency injection
- Snackbar notifications

## Database

**Hive** provides:
- Type-safe local storage
- Fast, lightweight performance
- No SQL queries needed
- Automatic data serialization

## Contributors

This project was developed as a comprehensive Flutter learning example.

## License

This project is open source and available under the MIT License.

## Support

For issues, feature requests, or questions, please open an issue in the repository.

---

**Version:** 1.0.0  
**Last Updated:** October 2025
