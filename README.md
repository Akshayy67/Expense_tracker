<div align="center">

# Expense Tracker

**Log what you spend, see which category it goes to, and undo a delete you didn't mean.**

A Flutter app with a per-category spending chart and light and dark themes.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart_%5E3.5-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Material Design](https://img.shields.io/badge/Material_Design-757575?style=for-the-badge&logo=materialdesign&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

<img src="expense_tracker.png" alt="Expense Tracker on an Android emulator: a bar chart of spending per category above a list of expenses" width="300">

</div>

---

## What it does

- **Add an expense** from a bottom sheet: a title (up to 50 characters), an amount in rupees, a date from the past year, and one of four categories: food, travel, leisure or work.
- **Checks the input** before saving. A blank title, a missing, non-numeric or negative amount, or no date opens an "Invalid Input" dialog instead of saving.
- **Charts your spending**: one bar per category, scaled against the biggest category, with the category icon under each bar.
- **Swipe to delete, tap to undo**: swiping an expense away shows a 3-second snackbar, and Undo puts it back where it was.
- **Light and dark themes**: the app follows the system setting, and each color scheme is generated from its own seed color.

> Expenses are kept in memory, so the list starts empty each time the app launches.

## Built with

| | |
|---|---|
| Framework | Flutter (Dart SDK `^3.5.4`), Material Design |
| IDs | [`uuid`](https://pub.dev/packages/uuid) `^4.5.1` |
| Date formatting | [`intl`](https://pub.dev/packages/intl) `^0.20.2` |
| Platforms | Android (shown above); Flutter project folders for iOS, web, Windows, macOS and Linux are included |

## Run it locally

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install). The project was created with Flutter 3.24 (Dart 3.5.4) on the stable channel.

```bash
git clone https://github.com/Akshayy67/Expense_tracker.git
cd Expense_tracker
flutter pub get
flutter run
```

> **On a newer Flutter SDK:** newer releases changed `ThemeData.cardTheme` to take a `CardThemeData`, so `lib/main.dart` won't compile as-is. Replace the two `const CardTheme().copyWith(...)` calls with `CardThemeData(...)` and pass the same `color` and `margin`.

A screen recording of the app is in the repo: [`expense_track_video.mp4`](expense_track_video.mp4) (81 MB).

## How it works

- **`lib/main.dart`** builds the light and dark `ThemeData` from `ColorScheme.fromSeed` and opens the `Expenses` screen.
- **`lib/models/expense.dart`** defines `Expense` (a `uuid` id, title, amount, date and category), the `Category` enum and an icon for each category, and `ExpenseBucket`, which totals the expenses in one category.
- **`lib/Widgets/expenses.dart`** owns the list of expenses and handles add, delete and undo with `setState`. **`lib/Widgets/new_expense.dart`** is the bottom-sheet form, with the date picker and validation.
- **`lib/Widgets/charts/chart.dart`** makes one `ExpenseBucket` per category and gives each `ChartBar` its total as a fraction of the largest one. **`chart_bar.dart`** draws that fraction with a `FractionallySizedBox`.

```
lib/
├── main.dart                     # themes + app entry
├── models/expense.dart           # Expense, Category, ExpenseBucket
└── Widgets/
    ├── expenses.dart             # main screen and state
    ├── new_expense.dart          # add-expense form
    ├── charts/chart.dart         # per-category chart
    ├── charts/chart_bar.dart     # a single bar
    └── Expenses_list/            # list and dismissible cards
```
