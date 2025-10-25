# Quick Start Guide - Vehicle Maintenance Tracker

## First Time Setup

### Step 1: Install Dependencies
```bash
cd Project\ 1
flutter pub get
```

### Step 2: Generate Hive Adapters
Before running the app, you must generate the Hive type adapters:
```bash
flutter pub run build_runner build
```

### Step 3: Run the Application
```bash
flutter run
```

## Initial App Usage

### First Launch
1. The app will open to the Dashboard
2. No vehicles will be present initially
3. Click the "Add a Vehicle" button or navigate to "My Vehicles"

### Adding Your First Vehicle
1. Tap the "+" button in the bottom right or use the Profile menu
2. Fill in the vehicle details:
   - **Make**: Manufacturer (e.g., Toyota)
   - **Model**: Vehicle model (e.g., Camry)
   - **Year**: Production year
   - **License Plate**: Vehicle registration
   - **Current Mileage**: Current odometer reading
   - **Color**: Vehicle color (optional)
   - **Notes**: Any additional info (optional)
3. Tap "Save" to add the vehicle

### Dashboard Overview
Once you have a vehicle added:

1. **Vehicle Selector**: Use chips at the top to quickly switch between vehicles
2. **Vehicle Card**: Shows the selected vehicle's main information
3. **Upcoming Reminders**: View scheduled maintenance tasks
4. **Recent Maintenance**: Check the last maintenance activities
5. **Total Expenses**: See total maintenance costs at a glance

### Logging Maintenance
1. Tap the "+" FAB from the dashboard
2. Or navigate to the maintenance section
3. Fill in the service details:
   - Service Type (dropdown)
   - Service Date
   - Current Mileage
   - Serviced By (mechanic/shop name)
   - Cost (optional)
   - Additional Notes
4. Tap "Save"

### Setting Reminders
1. Go to the Reminders section (accessible from dashboard or menu)
2. Tap "+" to add a new reminder
3. Configure:
   - Service Type
   - Reminder Date
   - Mileage Reminder (optional)
   - Description (optional)
4. Use the checkbox to enable/disable reminders
5. Tap "Save"

### Tracking Expenses
1. Navigate to the Expense Tracker section
2. View analytics:
   - **Overview Tab**: See category breakdown with pie charts and monthly trends
   - **History Tab**: List all recorded expenses
3. Expenses are automatically tracked when you log maintenance with costs

### Managing Multiple Vehicles
1. Use "My Vehicles" section to add/edit/delete vehicles
2. Switch between vehicles using the chips on the dashboard
3. All data (maintenance logs, reminders, expenses) is organized per vehicle
4. Deleting a vehicle also removes all associated data

## Key Features Quick Reference

| Feature | Location | Action |
|---------|----------|--------|
| Add Vehicle | Profile Menu | Tap Profile icon → "+ Add Vehicle" |
| View Vehicles | Dashboard | Switch via chips at top |
| Log Maintenance | Dashboard or Maintenance Screen | Tap "+" button |
| Set Reminders | Reminders Screen | Tap "+" button |
| View Expenses | Expense Tracker | View Overview or History tabs |
| Edit Vehicle | Vehicle Info Screen | Tap Edit icon |
| Delete Vehicle | My Vehicles | Swipe or tap delete icon |

## Tips & Best Practices

### ✅ Do
- Keep mileage up-to-date when logging maintenance
- Set reminders ahead of scheduled services
- Use descriptive notes for future reference
- Regularly track expenses for budgeting
- Check upcoming reminders regularly

### ❌ Don't
- Leave required fields empty
- Forget to update vehicle mileage regularly
- Ignore overdue reminders
- Delete vehicles without backing up important data locally

## Troubleshooting

### App Won't Start
- Run `flutter clean && flutter pub get`
- Regenerate adapters: `flutter pub run build_runner build`

### Data Not Showing Up
- Check the selected vehicle at the top of the dashboard
- Verify the vehicle has maintenance logs, reminders, or expenses

### Hive Adapter Issues
- Delete build folder: `rm -rf build/`
- Regenerate: `flutter pub run build_runner build`
- Clean: `flutter clean`

## Development Commands

```bash
# Get dependencies
flutter pub get

# Generate Hive adapters
flutter pub run build_runner build

# Clean project
flutter clean

# Run tests
flutter test

# Build APK
flutter build apk --release

# Build iOS
flutter build ios --release

# Format code
dart format lib/

# Analyze code
flutter analyze
```

## File Locations for Customization

- **Theme Colors**: `lib/theme/app_theme.dart`
- **App Constants**: `lib/constants/app_constants.dart`
- **Service Types**: Update `serviceTypes` in `constants/app_constants.dart`
- **Database**: Data stored in Hive boxes (local device storage)

## Next Steps

1. Add all your vehicles
2. Log existing maintenance records
3. Set up reminders for upcoming services
4. Monitor expenses over time
5. Explore charts and analytics in the Expense Tracker

## Support & Documentation

For more details, see:
- `README.md` - Full project documentation
- `.github/copilot-instructions.md` - Technical setup details

---

**Happy tracking! 🚗**
