# Flutter Authentication Screens

A clean, responsive Flutter authentication UI with **Login**, **Registration** and a post-login **Home** screen, built with Material 3 and a custom blue theme.

> **Note:** This project is a UI/UX implementation. Sign-in and sign-up are simulated with short delays and there is no backend. Plug in your own API or Firebase Auth where marked in the screen files.

## Screenshots

| Login | Register | Register (form) |
|:---:|:---:|:---:|
| <img src="docs/screenshots/login.png" width="260" alt="Login screen"> | <img src="docs/screenshots/register.png" width="260" alt="Registration screen"> | <img src="docs/screenshots/register-form.png" width="260" alt="Registration form fields"> |

## Features

### Login Screen
- Email and password fields with validation (required fields, email format, minimum password length)
- Show/hide password toggle
- **Remember Me** saves the email using `shared_preferences`
- **Forgot Password** bottom sheet with email input and a simulated reset link
- Loading indicator while signing in
- Link to the Registration screen

### Registration Screen
- Full Name, Email, Password and Confirm Password fields
- Validation on every field, including password match check
- Show/hide toggles on both password fields
- Loading indicator while submitting
- Success dialog that returns the user to Login
- Link back to Login

### Home Screen
- Post-login destination
- Logout button that returns to Login

## Validation Rules

| Field | Rule |
|---|---|
| Full name | Required, at least 2 characters |
| Email | Required, must be a valid email address |
| Password | Required, at least 6 characters |
| Confirm password | Required, must match the password |

## Project Structure

```
lib/
├── main.dart                    # App entry, theme and routes
├── screens/
│   ├── login_screen.dart        # Login + Forgot Password
│   ├── register_screen.dart     # Registration
│   └── home_screen.dart         # Post-login home
├── widgets/
│   └── custom_text_field.dart   # Reusable labeled input with show/hide password
└── utils/
    └── validators.dart          # Form validation logic
```

## Routes

| Route | Screen |
|---|---|
| `/login` (initial) | `LoginScreen` |
| `/register` | `RegisterScreen` |
| `/home` | `HomeScreen` |

## Getting Started

**Requirements:** Flutter SDK 3.10 or newer, Dart 3.0 or newer.

```bash
# Install dependencies
flutter pub get

# Run on a connected device, emulator or desktop
flutter run

# Build a release APK
flutter build apk --release
```

## Dependencies

- [`shared_preferences`](https://pub.dev/packages/shared_preferences) `^2.2.2` for Remember Me persistence
- [`cupertino_icons`](https://pub.dev/packages/cupertino_icons) `^1.0.6`

## Theme

- Material 3 with primary color `#3D5A99`
- Roboto font
- Rounded 12px inputs and buttons, with red error borders

## Next Steps

- Connect to a real auth backend (REST API, Firebase Auth, Supabase, etc.)
- Store tokens securely (e.g. `flutter_secure_storage`)
- Implement the actual password reset flow
