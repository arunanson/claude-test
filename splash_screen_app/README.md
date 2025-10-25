# Splash Screen App

A simple Flutter application that demonstrates a splash screen with a placeholder logo and navigation to a dashboard.

## Features

- **Splash Screen**: Displays a placeholder logo (Flutter Dash icon) with a loading indicator
- **Auto Navigation**: Automatically navigates to the dashboard after 3 seconds
- **Dashboard**: Shows "Hello World" message

## Project Structure

```
splash_screen_app/
├── lib/
│   └── main.dart          # Main application file with SplashScreen and Dashboard
├── assets/                # Assets directory for images and other resources
├── pubspec.yaml          # Project dependencies and configuration
└── README.md             # This file
```

## Code Overview

### Main Components

1. **SplashScreen**:
   - Displays a circular blue container with Flutter Dash icon
   - Shows app title and loading indicator
   - Automatically navigates to Dashboard after 3 seconds using a Timer

2. **Dashboard**:
   - Simple screen with an AppBar
   - Displays "Hello World" in the center

## Running the App

To run this application:

```bash
cd splash_screen_app
flutter pub get
flutter run
```

## Requirements

- Flutter SDK (3.0.0 or higher)
- Dart SDK

## How It Works

1. App starts with `SplashScreen` as the home widget
2. `SplashScreen` initializes a 3-second timer in `initState()`
3. After 3 seconds, Navigator pushes the `Dashboard` screen
4. Dashboard displays "Hello World" to the user
