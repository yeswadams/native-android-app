# Greeting Card Android App

A simple Android application built with **Kotlin and Jetpack Compose**, following Google's official Android development codelab. This project was my introduction to native Android development, focusing on building user interfaces using Jetpack Compose and understanding the fundamentals of an Android application.

The application displays a personalized greeting card with a customized background color, text, and spacing.

## Overview

The Greeting Card app demonstrates how to build a basic Android interface using Jetpack Compose's declarative UI approach.

Rather than defining layouts using XML, the interface is constructed directly in Kotlin through composable functions.

### Features

- **Personalized Greeting:** Displays a customizable introduction using Kotlin string interpolation.
- **Declarative UI:** Builds the interface using Jetpack Compose composable functions.
- **Custom UI Styling:** Uses Material 3 `Surface` to customize the card's background.
- **Layout Customization:** Applies Compose `Modifier` extensions to control spacing and appearance.
- **Responsive Spacing:** Uses density-independent pixels (`dp`) for consistent UI spacing.
- **Live UI Preview:** Uses Android Studio's Compose Preview to visualize UI components during development.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language |
| Jetpack Compose | Declarative Android UI development |
| Material 3 | UI components and styling |
| Android Studio | Development environment |
| Gradle | Android project build system |

## Concepts & Skills Practiced

This project helped me understand several foundational Android development concepts:

**1. Android Application Structure**
- Understanding the role of `MainActivity`.
- Understanding the `onCreate()` lifecycle entry point.
- Using `setContent()` to initialize a Compose interface.
- Navigating Android project packages and source files.

**2. Kotlin Fundamentals**
- Writing and calling functions.
- Working with function parameters and default arguments.
- Using string interpolation to generate dynamic text.
- Understanding how Kotlin functions integrate with Android UI components.

**3. Jetpack Compose**
- Creating reusable UI components with `@Composable`.
- Understanding declarative UI development.
- Using `Text` and `Surface` components.
- Applying `Modifier` to customize composable elements.
- Working with `Modifier.padding()` and `dp` measurements.

**4. UI Development Workflow**
- Using `@Preview` to inspect composables without launching the entire application.
- Applying changes and observing UI updates through Android Studio.
- Understanding how Compose components are composed within the application hierarchy.

## Project Structure

```text
GreetingCard/
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/example/greetingcard/
│           │       ├── MainActivity.kt
│           │       └── ui/
│           │           └── theme/
│           ├── res/
│           └── AndroidManifest.xml
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

*Note: This represents the standard project organization. Your actual package and configuration files may differ.*

## Getting Started

### Prerequisites

- Android Studio
- Kotlin support configured in Android Studio
- Android Emulator or a physical Android device

### Installation

1. Clone the repository:

   ```bash
   git clone  git@github.com:yeswadams/native-android-app.git
   ```

2. Navigate into the project directory:

   ```bash
   cd greeting-card
   ```

3. Open the project in Android Studio.

4. Allow Gradle to synchronize the project dependencies.

5. Select an available Android emulator or connect a physical Android device.

6. Click **Run** to build and launch the application.

## Learning Resource

This project was completed as part of Google's official Android Basics with Compose learning materials.

- [Google Codelab: Create Your First Android App](https://developer.android.com/codelabs/basic-android-kotlin-compose-first-app)

*Built as part of my continuous journey into native Android development and software engineering.*