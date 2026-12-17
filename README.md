# Partner Finder App

**A partner matching app I built with Flutter. It covers discovery, profiles, and connection flows.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/GetX-8E24AA?style=for-the-badge&logo=flutter&logoColor=white" alt="GetX" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

I built this partner matching app around discovery and connection. Users browse profiles. They view details. They connect. I kept the Flutter UI responsive and design-led.

## Key Features

- **Profile discovery** - browse and explore partner profiles
- **Rich profile views** - photos, details, and preferences in a clean layout
- **Connection flows** - express interest and manage connections
- **Secure onboarding** - PIN-based verification during sign-up
- **Responsive UI** - ScreenUtil-based layouts that adapt across devices

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| State management | GetX |
| UI | ScreenUtil, Google Fonts, SVG assets, PIN input |
| Utilities | Intl formatting |

## Project Structure

```
lib/
  core/       Shared infrastructure, theme, and utilities
  features/   Feature modules (discovery, profile, connections, auth)
  app.dart    App widget and configuration
  main.dart   Entry point
```

## Getting Started

```bash
git clone https://github.com/erfanworks/partner-finder-app.git
cd partner-finder-app
flutter pub get
flutter run
```

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer in Dhaka, Bangladesh. I build iOS and Android apps.
Portfolio: https://shawon-flutter.vercel.app
