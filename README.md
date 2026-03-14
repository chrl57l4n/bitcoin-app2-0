# Bitcoin Sentiment Dashboard

Android WebView App für das Bitcoin Sentiment Dashboard.

## APK herunterladen

Nach jedem Push auf `main` wird automatisch eine APK gebaut.

1. Gehe zu **Actions** → letzter erfolgreicher Build
2. Unter **Artifacts** → `bitcoin-dashboard-debug` herunterladen
3. APK auf dem Gerät installieren (Einstellungen → Unbekannte Quellen erlauben)

## Lokaler Build

```bash
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

## Anforderungen

- Android 8.0+ (API 26)
- Internet-Verbindung für Live-Daten
