# 👨‍💻 Developer Guide

## For Team Members Working on Vehicle Maintenance Tracker

### Welcome! 👋

This guide helps new developers quickly understand and contribute to the Vehicle Maintenance Tracker project.

---

## 🏗️ Architecture at a Glance

```
┌─────────────────────────────────────────┐
│         User Interface (Screens)        │
│  Display data & handle user input       │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│      State Management (GetX)            │
│  Manage reactive state & business logic │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│      Database Operations (Service)      │
│  CRUD operations & queries              │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│    Local Storage (Hive Database)        │
│  Persist data on device                 │
└─────────────────────────────────────────┘
```

---

## 📁 Folder Structure

```
lib/
├── main.dart                    # App entry point
├── models/                      # Data models
│   ├── vehicle.dart
│   ├── maintenance_log.dart
│   ├── reminder.dart
│   └── expense.dart
├── services/
│   └── database_service.dart   # All DB operations
├── controllers/                 # State management
│   ├── vehicle_controller.dart
│   ├── maintenance_controller.dart
│   ├── reminder_controller.dart
│   └── expense_controller.dart
├── screens/                     # UI screens
│   ├── dashboard_screen.dart
│   ├── vehicle_info_screen.dart
│   ├── maintenance_log_screen.dart
│   ├── reminder_setup_screen.dart
│   ├── expense_tracker_screen.dart
│   └── profile_management_screen.dart
├── widgets/                     # Reusable components
│   ├── vehicle_card.dart
│   ├── maintenance_card.dart
│   ├── reminder_card.dart
│   └── expense_card.dart
├── theme/
│   └── app_theme.dart          # Color & styling
├── constants/
│   └── app_constants.dart      # App constants
└── utils/
    └── date_utils.dart         # Date utilities
```

---

## 🔄 Data Flow for a Common Task

### Example: Adding Maintenance Log

```
1. User taps "+" button on MaintenanceLogScreen
                    ↓
2. Form opens for data input
                    ↓
3. User fills form and taps "Save"
                    ↓
4. MaintenanceLogScreen creates MaintenanceLog object:
   MaintenanceLog(
     id: Uuid().v4(),
     vehicleId: widget.vehicle.id,
     serviceType: selectedServiceType,
     serviceDate: selectedDate,
     mileage: mileage,
     // ... other fields
   )
                    ↓
5. Calls maintenanceController.addMaintenanceLog(log)
                    ↓
6. Controller method:
   Future<void> addMaintenanceLog(MaintenanceLog log) async {
     try {
       await _dbService.addMaintenanceLog(log);
       maintenanceLogs.add(log);
       Get.snackbar('Success', 'Maintenance log added');
     } catch (e) {
       Get.snackbar('Error', 'Failed: $e');
     }
   }
                    ↓
7. Service saves to Hive:
   Future<void> addMaintenanceLog(MaintenanceLog log) async {
     final box = Hive.box<MaintenanceLog>(maintenanceLogsBox);
     await box.put(log.id, log);
   }
                    ↓
8. Hive stores data locally
                    ↓
9. RxList updates trigger Obx() rebuilds
                    ↓
10. UI updates with new maintenance log
```

---

## 🎯 Common Development Tasks

### Adding a New Field to Vehicle

**1. Update Model** (`lib/models/vehicle.dart`):
```dart
@HiveType(typeId: 0)
class Vehicle {
  // ... existing fields ...
  
  @HiveField(10)  // Use next available typeId
  late String newField;
  
  // ... rest of class
}
```

**2. Regenerate Adapters**:
```bash
flutter pub run build_runner build
```

**3. Update Database Service** (`lib/services/database_service.dart`):
- No changes needed if just adding field to model

**4. Update Form Screen** (`lib/screens/vehicle_info_screen.dart`):
- Add TextField for new field
- Add to constructor parameters

**5. Update Widgets** (if displaying):
- Add display in VehicleCard or relevant widget

### Adding a New Screen

**1. Create Screen File**:
```dart
// lib/screens/new_screen.dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';

class NewScreen extends StatefulWidget {
  const NewScreen({Key? key}) : super(key: key);

  @override
  State<NewScreen> createState() => _NewScreenState();
}

class _NewScreenState extends State<NewScreen> {
  final someController = Get.find<SomeController>();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('New Screen')),
      body: const Center(child: Text('Your content here')),
    );
  }
}
```

**2. Add Navigation**:
```dart
// In source screen
FloatingActionButton(
  onPressed: () => Get.to(() => const NewScreen()),
  child: const Icon(Icons.add),
)
```

### Adding a New Controller

**1. Create Controller**:
```dart
// lib/controllers/new_controller.dart
import 'package:get/get.dart';
import '../services/database_service.dart';

class NewController extends GetxController {
  final DatabaseService _dbService = DatabaseService();
  
  final RxList<SomeData> data = <SomeData>[].obs;
  final RxBool isLoading = false.obs;

  Future<void> loadData() async {
    try {
      isLoading.value = true;
      // Load data logic
    } catch (e) {
      Get.snackbar('Error', 'Failed to load: $e');
    } finally {
      isLoading.value = false;
    }
  }
}
```

**2. Use in Screen**:
```dart
final controller = Get.put(NewController());
// or
final controller = Get.find<NewController>();
```

---

## 📋 Coding Standards

### Naming Conventions
```dart
// Classes: PascalCase
class VehicleController { }
class MaintenanceCard { }

// Methods & Variables: camelCase
Future<void> addVehicle() { }
RxList<Vehicle> vehicles = RxList();

// Constants: camelCase in PascalCase class
class AppConstants {
  static const String appName = 'Vehicle Maintenance Tracker';
}

// Private members: leading underscore
void _privateMethod() { }
final _privateVariable = 'private';
```

### File Organization
```dart
// 1. Imports
import 'package:flutter/material.dart';
import 'package:get/get.dart';

// 2. Imports from project
import '../models/vehicle.dart';
import '../theme/app_theme.dart';

// 3. Class definition
class MyWidget extends StatelessWidget {
  // 4. Constants
  static const Duration delay = Duration(seconds: 1);
  
  // 5. Fields
  final String title;
  
  // 6. Constructor
  const MyWidget({required this.title});
  
  // 7. Lifecycle methods (build, etc)
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(title)),
    );
  }
  
  // 8. Private methods
  void _privateMethod() { }
}
```

### Error Handling
```dart
// ✅ Good
try {
  await _dbService.addVehicle(vehicle);
  Get.snackbar('Success', 'Vehicle added');
} catch (e) {
  Get.snackbar('Error', 'Failed to add vehicle: $e');
  debugPrint('Error: $e');
}

// ❌ Bad
await _dbService.addVehicle(vehicle); // No error handling
```

### Form Validation
```dart
// ✅ Good
if (_makeController.text.isEmpty) {
  Get.snackbar('Validation Error', 'Make field required');
  return;
}

// ❌ Bad
_makeController.text.isEmpty; // No action taken
```

---

## 🧪 Testing Your Changes

### Before Committing
```bash
# 1. Format code
dart format lib/

# 2. Analyze
flutter analyze

# 3. Get latest dependencies
flutter pub get

# 4. Run app
flutter run

# 5. Manual testing
# - Navigate all screens
# - Add/edit/delete data
# - Restart app and verify persistence
```

### Adding a Debug Log
```dart
// Use debugPrint for better filtering
debugPrint('User ID: $userId'); // Shows in debug console

// Or print for stdout
print('Debug info'); // Shows in terminal

// Or use GetX logging
developer.log('Debug message', name: 'MyModule');
```

---

## 🔧 Debugging Tips

### FindBug: Data Not Showing Up
```dart
// 1. Check controller is loaded
final controller = Get.find<VehicleController>();
print('Vehicles: ${controller.vehicles}');

// 2. Verify Hive box has data
final box = Hive.box<Vehicle>('vehicles');
print('Hive box items: ${box.length}');

// 3. Check filtering logic
final filtered = vehicles.where((v) => v.id == id).toList();
print('Filtered: $filtered');
```

### FindBug: Widget Not Updating
```dart
// 1. Check Obx is wrapping reactive widget
Obx(() => Text(controller.data.value)); // ✅ Works

// 2. Check you're modifying observable
controller.data.value = newValue; // ✅ Updates UI

// 3. Check controller is singleton
Get.put(Controller()); // Creates one
Get.find<Controller>(); // Finds same instance
```

### FindBug: Hive Adapter Issues
```bash
# 1. Clean project
flutter clean

# 2. Regenerate adapters
flutter pub run build_runner build

# 3. Delete build folder if needed
rm -rf build/

# 4. Try again
flutter pub run build_runner build
```

---

## 📚 Key Concepts to Remember

### GetX Rx Types
```dart
// Simple value
Rx<String> name = Rx('John');
name.value = 'Jane'; // Updates listeners

// List
RxList<Vehicle> vehicles = <Vehicle>[].obs;
vehicles.add(newVehicle); // Updates listeners

// Map
RxMap<String, double> expenses = <String, double>{}.obs;
expenses['Oil Change'] = 50.0; // Updates listeners

// Boolean
RxBool isLoading = false.obs;
isLoading.value = true; // Updates listeners
```

### Observing in UI
```dart
// Single value
Obx(() => Text(controller.name.value))

// List
Obx(() => ListView(
  itemCount: controller.vehicles.length,
  itemBuilder: (_, i) => Text(controller.vehicles[i].make),
))

// Conditional
Obx(() => controller.isLoading.value
  ? CircularProgressIndicator()
  : Text(controller.data.value))
```

### Hive Operations
```dart
// Add/Update
await box.put('key', value); // Put or update

// Get
final item = box.get('key'); // Get by key

// Delete
await box.delete('key'); // Delete by key

// Get all
final items = box.values.toList(); // Get all values

// Query
final filtered = box.values
  .where((item) => item.property == value)
  .toList();
```

---

## 🚀 Performance Tips

### Efficient Queries
```dart
// ❌ Inefficient
final logs = _dbService.getAllMaintenanceLogs()
  .where((log) => log.vehicleId == vehicleId)
  .toList();

// ✅ Better - Query in service
List<MaintenanceLog> getLogsByVehicle(String vehicleId) {
  return _dbService.getMaintenanceLogsByVehicle(vehicleId);
}
```

### Lazy Load Controllers
```dart
// ❌ Not lazy
final vehicles = Get.put(VehicleController());

// ✅ Lazy load
final vehicles = Get.lazyPut(() => VehicleController());
```

### Optimize List Rendering
```dart
// Use ListView.builder for large lists
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemTile(items[index]),
)

// Don't use Column with SingleChildScrollView for long lists
```

---

## 📖 Additional Resources

### In This Project
- `README.md` - Full project documentation
- `ARCHITECTURE.md` - System design deep dive
- `QUICKSTART.md` - Quick reference
- `PROJECT_SUMMARY.md` - Feature overview

### External Resources
- [Flutter Documentation](https://flutter.dev/docs)
- [GetX Documentation](https://github.com/jonataslaw/getx)
- [Hive Documentation](https://docs.hivedb.dev/)
- [Dart Language Guide](https://dart.dev/guides)

---

## 💡 Common Patterns

### Add/Edit Pattern
```dart
// In controller
Future<void> saveItem(Item item) async {
  try {
    isLoading.value = true;
    if (item.id.isEmpty) {
      // New item
      item.id = _dbService.generateId();
      await _dbService.addItem(item);
      items.add(item);
    } else {
      // Existing item
      await _dbService.updateItem(item);
      final index = items.indexWhere((i) => i.id == item.id);
      items[index] = item;
    }
    Get.snackbar('Success', 'Saved');
  } catch (e) {
    Get.snackbar('Error', 'Failed: $e');
  } finally {
    isLoading.value = false;
  }
}
```

### Delete with Confirmation
```dart
void _deleteItem(String id) {
  Get.dialog(
    AlertDialog(
      title: const Text('Delete?'),
      content: const Text('Are you sure?'),
      actions: [
        TextButton(
          onPressed: () => Get.back(),
          child: const Text('Cancel'),
        ),
        TextButton(
          onPressed: () {
            controller.deleteItem(id);
            Get.back();
          },
          child: const Text('Delete'),
        ),
      ],
    ),
  );
}
```

---

## ✅ Pre-Commit Checklist

Before pushing code:
- [ ] Code formatted (`dart format`)
- [ ] No analysis warnings (`flutter analyze`)
- [ ] All screens tested
- [ ] Navigation working
- [ ] Data persists
- [ ] No debug prints left
- [ ] Comments updated
- [ ] Related documentation updated

---

## 🤝 Contributing Guidelines

### Code Review Checklist
- [ ] Follows existing patterns
- [ ] Proper error handling
- [ ] Input validation
- [ ] Uses theme colors
- [ ] Responsive design
- [ ] Performance optimized
- [ ] Well commented
- [ ] No magic numbers

### Commit Messages
```
✅ Good:
feat: Add vehicle deletion with cascade cleanup
fix: Fix reminder overdue detection
docs: Update architecture documentation

❌ Bad:
fixed stuff
updates
changes
```

---

## 📞 Getting Help

### Troubleshooting Steps
1. Check relevant .md file (README, ARCHITECTURE, QUICKSTART)
2. Search for similar code in codebase
3. Check error message carefully
4. Try `flutter clean` and rebuild
5. Review controller/model that's involved
6. Add debug logs to trace issue

### Common Issues

**"Hive adapters not found"**
```bash
flutter pub run build_runner build
```

**"Widget not updating"**
- Check Obx wrapping
- Check value is being updated (.value = )

**"Data not persisting"**
- Verify Hive boxes opened in main.dart
- Check DatabaseService put() calls

---

## 🎓 Learning Path

1. **Understand Data Models** - Read models/ files
2. **Understand Database** - Read database_service.dart
3. **Understand State** - Read controllers/ files
4. **Understand UI** - Read screens/ files
5. **Trace a Feature** - Follow add vehicle flow
6. **Make a Change** - Add a simple field
7. **Build a Feature** - Add a new service type filter

---

**Happy Coding! 🚀**

For questions, refer to the documentation or check the code comments.
