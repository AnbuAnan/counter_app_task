# Local Auth + Counter — Flutter + Riverpod

> Offline authentication flow (sign up, login, session, logout) with a counter screen — no backend, everything stored locally with `SharedPreferences`. Built as a technical assignment.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-2.x-00B4AB)
![Architecture](https://img.shields.io/badge/architecture-MVVM-informational)

## Features

- **Sign up** with password rules — minimum length, uppercase, number and special character
- **Login** against locally stored users; **multiple accounts** supported
- **Session handling** — remembers the current user, logout clears the session
- **Counter** on the home screen with increment / decrement
- Reusable gradient button with built-in loading state

## Architecture

```
lib/
├── main.dart
├── models/user_model.dart
├── services/auth_service.dart          # SharedPreferences as a tiny user store
├── view_models/
│   ├── auth/      auth_state · auth_view_model
│   └── counter/   counter_state · counter_view_model
├── views/         login · signup · home
└── widgets/       custom_button · counter_button
```

Immutable state classes + Riverpod notifiers keep UI, validation and storage separate.

## Getting Started

```bash
git clone https://github.com/AnbuAnan/counter_app_task.git
cd counter_app_task
flutter pub get
flutter run
```

> Passwords are stored locally for demo purposes only. A real app should hash credentials and use `flutter_secure_storage` or a backend.

## Author

**Anand G** — Flutter Developer · [GitHub](https://github.com/AnbuAnan)
