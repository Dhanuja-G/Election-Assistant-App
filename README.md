# NLP Project (React + Capacitor Android)

This project is set up to run as:
- Web app (React)
- Android app (Capacitor, APK build via Gradle)

## Prerequisites

- Node.js + npm
- Java 21 (for Android Gradle Plugin 8.x)
- Android Studio (latest stable)
- Android SDK / platform tools

## Environment Setup

### Frontend

Copy `.env.example` to `.env` and set your deployed backend URL:

```env
REACT_APP_API_URL=https://api.example.com
```

Important:
- For APK builds, use a reachable backend URL (public IP/domain).
- Do not use `localhost` in mobile release builds.

### Backend

Copy `backend/.env.example` to `backend/.env` and fill values:

```env
PORT=5000
CORS_ORIGIN=http://localhost:3000,capacitor://localhost,http://localhost
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=nlp_project
DB_POOL_LIMIT=10
OPENAI_API_KEY=
```

## Run Locally (Web)

1. Start backend:
```bash
cd backend
npm install
npm run start
```
2. Start frontend:
```bash
cd ..
npm install
npm run dev
```

## Android Build Commands

From project root:

1. Build web + sync Capacitor:
```bash
npm run android:sync
```

2. Open Android Studio project:
```bash
npm run android:open
```

3. Build debug APK from CLI:
```bash
npm run android:apk:debug
```
Output APK:
`android/app/build/outputs/apk/debug/app-debug.apk`

4. Build release APK from CLI:
```bash
npm run android:apk:release
```
Output APK:
`android/app/build/outputs/apk/release/app-release.apk`

## Release Notes

- Android manifest is configured with `usesCleartextTraffic=false`, so production API should be HTTPS.
- Backend credentials are now environment-based (no hardcoded DB password).
- CORS is environment-driven using `CORS_ORIGIN`.

