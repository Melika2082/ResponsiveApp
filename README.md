# Responsive Login App

A **responsive login UI** built with **Flutter** â the form adapts between phone and wide-screen layouts, with a Cubit-based state flow.

## Key Features

- ð± **Adaptive layout** â a centered card with a maximum width that scales gracefully from phone to desktop
- âï¸ Email and password fields with reusable, validated text-field widgets
- ð **Forgot-password** flow
- ð§ **Cubit-based state management** (`login_cubit` + `login_state`)
- ð¨ Material card design with custom text-field and welcome widgets

## Technologies

- **Flutter / Dart**
- **flutter_bloc** (Cubit) â state management
- **cupertino_icons** â icon set

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/ResponsiveApp.git
cd ResponsiveApp
flutter pub get
flutter run
```

## Project Structure

```
lib/
âââ cubit/
â   âââ login_cubit.dart      # LoginCubit (state transitions)
â   âââ login_state.dart      # Login / forgot-password states
âââ screens/
â   âââ login_screen.dart     # Responsive login screen
âââ widgets/
â   âââ textfield.dart        # Reusable text field
â   âââ welcome_text.dart     # Welcome header
âââ main.dart
```
