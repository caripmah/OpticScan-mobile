# IntelliSight

A modern, AI-powered eye scanning and health diagnostic mobile application built with Flutter.

---

## Features

- **Smart Eye Scanner** — Capture and analyze eye images using the device camera for early health detection.
- **Detailed Diagnosis** — Receive professional-grade diagnostic results and doctor feedback directly in the app.
- **Examination History** — Keep track of all your previous scans and health progress in one place.
- **Secure Authentication** — Robust login and registration system to keep your health data private.
- **Profile Management** — Customize your personal information and track your health statistics.
- **Smooth UI/UX** — Clean, modern interface powered by GetX and Lucide Icons for a seamless user experience.

---

## Screenshots

|                           Login                              |                             Home                              |                           Scanner                            |                           Detail                            |
| :----------------------------------------------------------: | :-----------------------------------------------------------: | :----------------------------------------------------------: | :---------------------------------------------------------: |
| <img src="lib/assets/ss_login.png" width="200"> | <img src="lib/assets/ss_home.png" width="200"> | <img src="lib/assets/ss_fitur.png" width="200"> | <img src="lib/assets/ss_detail.png" width="200"> |

---

## Tech Stack

| Layer            | Technology                                                                             |
| ---------------- | -------------------------------------------------------------------------------------- |
| Frontend         | [Flutter](https://flutter.dev)                                                         |
| State Management | [GetX](https://pub.dev/packages/get)                                                   |
| API Backend      | Custom REST API ([IntelliSight API](https://intellisight-api.humicprototyping.com))    |
| Networking       | [Dio](https://pub.dev/packages/dio)                                                    |
| Icons            | [Lucide Icons](https://lucide.dev)                                                     |
| Utilities        | [JWT Decoder](https://pub.dev/packages/jwt_decoder), [Shared Preferences](https://pub.dev/packages/shared_preferences) |
| Camera           | [Camera Plugin](https://pub.dev/packages/camera)                                       |

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/your-username/optic-scan-mobile.git
cd optic-scan-mobile

# Install dependencies
flutter pub get

# Run the app
flutter run
```

---

## How It Works

1. **Auth** — Create an account or sign in to access the platform.
2. **Scan** — Navigate to the scanner and capture a clear image of your eye.
3. **Analyze** — The app uploads the image to the IntelliSight API for analysis.
4. **Result** — View your diagnostic results, including potential issues and doctor notes.

---

## Roadmap

- [ ] Real-time AI analysis on device
- [ ] Multi-language support (English/Indonesian)
- [ ] PDF export for examination results
- [ ] Integration with wearable health devices

---

## Contributing

Contributions are welcome! Fork the repo, create a branch, and submit a pull request.

---
