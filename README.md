# NAJDA Mobile App (demo)

Flutter app for reporting an emergency and following the response on a live map. It is the mobile demo for [NAJDA](https://github.com/abdelrahmanzaher74/NAJDA-Graduation-Project), a team graduation project about emergency dispatch.

> This is an academic project, not a real emergency service. This version runs on simulated data and does not need a backend.

<p>
  <img src="images/sign-in.jpg" width="220" alt="Sign-in screen">
  <img src="images/home.jpg" width="220" alt="Citizen home screen with the SOS button and quick reports">
  <img src="images/report.jpg" width="220" alt="Emergency report with the current location on a map">
</p>

## Try it

1. On an Android phone (Android 7.0 or later), download **[najda-demo.apk](https://github.com/abdelrahmanzaher74/NAJDA-Mobile-App-demo/releases/latest/download/najda-demo.apk)**.
2. Open the file and allow the install. Android may warn you, because the app does not come from the Play Store.
3. Sign in with `citizen@test.com` and the password `123456`. Other roles are under [Demo sign-in](#demo-sign-in).

Reports stay inside the app. Nobody is contacted.

## Features

**Citizens**

- Report a medical, fire or police emergency with the current location
- Follow the report's status and the assigned units on a map
- Chat about an active incident
- Read first aid and safety guidance in English and Arabic
- Save a medical profile
- Apply to become a first responder

**Responders**

- First responders can set their availability status
- Ambulance, fire and police crews can sign in, but their home screen is still a placeholder

**Across the app**

- Arabic and English, with light and dark themes
- Reports are saved when the connection drops and sent when it returns
- Mock locations are detected and blocked when reporting
- Access to each screen depends on the user's role

## Built with

| Area | Tools |
|---|---|
| App | Flutter, Dart |
| State management | Riverpod |
| Navigation | GoRouter, with role-based redirects |
| Maps and location | flutter_map, OpenStreetMap, Geolocator |
| Storage and connectivity | shared_preferences, connectivity_plus |
| Networking | Dio client, prepared for the backend |

## Project structure

```
lib/
├── app/        App setup, router, theme and language
├── core/       Location, map, network, storage and error handling
├── features/   auth, incident, chat, medical, guidance, responder, profile...
└── l10n/       English and Arabic text
```

Most features are split into `data` and `presentation`. The data layer sits behind repository interfaces, so the simulated repositories can be replaced with real ones without changing the screens.

## Run it from the code

You need a Flutter version that includes Dart 3.12.2 or later.

```bash
git clone https://github.com/abdelrahmanzaher74/NAJDA-Mobile-App-demo.git
cd NAJDA-Mobile-App-demo
flutter pub get
flutter run
```

### Demo sign-in

The password is `123456`. The part of the email before `@` picks the role:

| Email | Role |
|---|---|
| `citizen@test.com` | Citizen |
| `responder@test.com` | First responder |
| `ambulance@test.com` | Ambulance crew |
| `fire@test.com` | Firefighter |
| `police@test.com` | Police |

When the app asks for a verification code, use `123456`.

## Author

[Abdelrahman Zaher](https://github.com/abdelrahmanzaher74)
