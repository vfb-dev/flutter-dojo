# Flutter Dojo

Welcome to my personal **Flutter Dojo**!
This repository contains four mini-projects I built to learn Flutter and Dart, from a simple to-do list to two shopping apps.

## What I’ve Learned

### **Flutter Fundamentals**

* **Widgets** – Building screens with `StatelessWidget` and `StatefulWidget`.
* **Layouts** – Arranging product images, prices, and buttons with `Row`, `Column`, and `Expanded`.
* **Dynamic Lists** – Using `ListView.builder` to display tasks, notes, and products.

### **Reusable Widgets & User Input**

* **Widget Composition** – Breaking screens into smaller pieces like `TodoTile`, `NoteTile`, and `ShoeTile`.
* **Callbacks** – Passing an `onTap` function to a shoe tile so the shop page can add that shoe to the cart.
* **Text Input** – Reading task names and note text with `TextEditingController`.
* **Swipe Actions** – Sliding a task to reveal its delete button.

### **State Management**

* **Local State** – Using `setState` to mark tasks as complete and switch between tabs.
* **Provider** – Sharing a shopping cart between the shop and cart screens.
* **ChangeNotifier** – Calling `notifyListeners()` to refresh the cart when items are added or removed.

### **Local Storage**

* **Hive** – Saving tasks and their completion status so they’re still there when I reopen the app.
* **Isar** – Creating, reading, updating, and deleting notes on the device.
* **Async & Await** – Waiting for database writes to finish before reloading the notes list.

### **Navigation & Themes**

* **Named Routes** – Moving between the intro, shop, and cart screens with `Navigator.pushNamed`.
* **Bottom Navigation** – Switching between the sneaker catalog and the cart.
* **Light & Dark Mode** – Using `ThemeData` and Provider to change the theme across the notes app.

## Project Structure

```bash
flutter-dojo/
├── minimal_shop_app/   # Product catalog, named routes, and cart dialogs
├── notes_app/          # Notes with Isar storage and a dark mode toggle
├── sneaker_shop_app/   # Sneaker catalog, bottom navigation, and a shared cart
├── todo_app/           # Task list with Hive storage and swipe actions
└── README.md           # You are here!
```

Each app has its own `pubspec.yaml` for dependencies and a `lib/main.dart` entry point.

## Author

vfb-dev — Turning ideas into web apps
