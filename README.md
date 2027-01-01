# RebrandInsta

An Instagram-inspired Android application built using Kotlin
and Jetpack Compose, exploring modern Android UI development,
multimedia playback, interactive animations, and push
notification integration.

This project extends the open-source JetInstagram application
with additional screens and Firebase Cloud Messaging support.

## Features

### Home Feed

- Scrollable social media feed
- Story previews
- Interactive post components
- Animated like button
- Double-tap photo like animation
- Dynamic image loading

### Reels

- Short-form video playback
- ExoPlayer integration
- Video interaction controls
- Swipe-based browsing

### Profile

- User profile information
- Profile statistics
- Story highlights
- Grid-based post gallery

### Activity

- Notification interface
- Following and You tabs
- Activity history
- Sample social interactions

### Push Notifications

- Firebase Cloud Messaging integration
- Device registration token retrieval
- Notification channel creation
- Notification handling using FirebaseMessagingService

## Preview

<p align="center">
  <img src="art/jetinstagram.gif" width="240" />
  <img src="art/screen-1.png" width="240" />
  <img src="art/screen-2.png" width="240" />
</p>

The preview assets originate from the JetInstagram base project.

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Kotlin |
| UI Framework | Jetpack Compose |
| Design System | Material Design |
| Image Loading | Coil |
| Video Playback | ExoPlayer |
| Asynchronous Programming | Kotlin Coroutines |
| Push Notifications | Firebase Cloud Messaging |
| Memory Leak Detection | LeakCanary |
| Build System | Gradle |

## Project Structure

- `data` — Sample data and repositories
- `model` — Application data models
- `ui/home` — Home feed and story components
- `ui/reels` — Video playback interface
- `ui/profile` — User profile and post gallery
- `ui/favorites` — Activity and notifications
- `ui/components` — Reusable UI components
- `ui/theme` — Colors, typography, and styling
- `buildSrc` — Dependency configuration

## Technical Highlights

- Declarative UI development using Jetpack Compose.
- Reusable composable components.
- State-driven UI updates.
- Gesture-based interactions and animations.
- Multimedia integration with ExoPlayer.
- Firebase notification service implementation.
- Memory leak detection in debug builds.

## Getting Started

### Prerequisites

- Android Studio
- JDK 17
- Android SDK 34
- Firebase project for messaging configuration

### Installation

1. Clone the repository.

```bash
git clone https://github.com/rdivakar31/RebrandInsta.git
```

2. Open the project in Android Studio.
3. Add your Firebase configuration file to
   `app/google-services.json`.
4. Sync Gradle.
5. Run the application on an emulator or physical device.

## Current Limitations

The application uses sample data for social media content.
Some screens and interactions remain under development.

## Future Enhancements

- User authentication
- Backend API integration
- Persistent local storage
- Media upload functionality
- Real-time messaging
- Expanded automated test coverage

## Project Maintainer

Riya Divakaran

[GitHub Profile](https://github.com/rdivakar31)

## Acknowledgements

This project is an adaptation of
[JetInstagram](https://github.com/vipulasri/JetInstagram)
by Vipul Asri, distributed under the Apache License 2.0.


## License

```
Copyright 2020 Vipul Asri

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

