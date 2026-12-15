# To2mor Restaurant Dashboard

A Flutter dashboard for restaurant owners to manage their menu, orders, reports and customer reviews. Built with Firebase and a feature-first architecture, with a responsive layout and light/dark themes.

<!-- Add 2-3 screenshots here, e.g. dashboard, menu and orders screens -->

## Features

- **Authentication and approval**: login, sign-up and password reset with Firebase Auth. New accounts go through a pending-approval screen until their account status is active.
- **Dashboard**: statistics grid, insights and charts (`fl_chart`) with date-range filtering.
- **Menu management**: categories, items and item extras, with Excel support for menu items.
- **Orders**: order list, order details and a status update sheet, backed by Cloud Firestore.
- **Reports**: per-date report cards and a day-by-day orders view.
- **Reviews**: customer reviews for the restaurant.
- **Notifications**: Firebase Cloud Messaging with an in-app notification list and deep links into the app.
- **Mart categories**: categories and sub-categories with create/edit forms.
- **Profile and FAQs**: restaurant profile with image upload (Firebase Storage) and a FAQ screen.
- **Location picker**: map-based location selection using `flutter_map` and the Geoapify API.
- **Theming and responsiveness**: light/dark theme via `ThemeCubit` and a responsive layout using `responsive_framework`.

## Tech Stack

| Area | Technologies |
|------|--------------|
| Framework | Flutter, Dart (SDK `^3.7.2`) |
| Backend | Firebase Auth, Cloud Firestore, Firebase Storage, Firebase Cloud Messaging |
| State management | `flutter_bloc` (Cubits), `provider` |
| Dependency injection | `get_it` |
| Networking | `dio` |
| UI and data | `fl_chart`, `flutter_map`, `cached_network_image`, `excel`, `file_picker` |
| Platforms in the project | Web (Firebase Hosting config included), Windows, Android |

## Architecture

The code is organized by feature, with shared building blocks in `core` and `shared`:

```
lib/
├── config/        # App config, FCM config, dependency injection (get_it)
├── core/          # Theme, errors, navigation, utilities
├── features/      # auth, dashboard, menu, orders, reports, reviews,
│                  # notifications, mart_categories, profile, faqs, sidebar
├── shared/        # Reusable widgets and the shared data table
├── Services/      # Firebase Storage, Geoapify and other services
└── main.dart
```

Most features follow a `data/` (models, data sources) and `presentation/` (screens, widgets, Cubits) split. Cubits are registered through `get_it` and provided at the app root.

## Getting Started

**Prerequisites:** Flutter SDK compatible with Dart `^3.7.2` and a Firebase project.

```bash
git clone https://github.com/AntonuosTalaat/to2mor-restaurant-dashboard.git
cd to2mor-restaurant-dashboard
flutter pub get
```

1. Copy `.env.example` to `.env` and set `GEOAPIFY_API_KEY`. The `.env` file is git-ignored but declared as an asset, so it must exist locally.
2. To run against your own Firebase project, generate your own `lib/firebase_options.dart` with `flutterfire configure`.
3. Run the app:

```bash
flutter run -d chrome
```

## Security

- API keys are read from a local `.env` file that is not committed (only `.env.example` is tracked).
- `storage.rules` limits writes under `restaurants/{restaurantId}/` to the authenticated owner, to image files, and to files under 5 MB.
