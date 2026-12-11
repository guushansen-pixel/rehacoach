# Changelog

## 1.2.1 (code 4) – 2026-12-11

- Neu gebaut mit der aktuellen Vorlage: schlaegt die gemeinsame Sicherung an HealthLog fehl, versucht die App es nach 1 Stunde erneut statt erst nach 20 Stunden. Sonst unveraendert.

## 1.2 (code 3) – 2026-12-03

- Neu gebaut mit dem apk-builder-Template vom 2026-12-03: **gemeinsame Sicherung über HealthLog** (ab HealthLog 1.5). Die App schickt einmal am Tag beim Öffnen still ihren Datenstand an HealthLog und kann von dort wiederhergestellt werden (`AppBackup.java`). Am App-Code nichts geändert.

## 1.1 (code 2) – 2026-12-02

- **Health-OS-Tagesbericht:** Reha-Coach legt den heutigen Export beim Speichern still in HealthLogs Briefkasten (`android-src/HealthOsBridge.java`, Kopie aus `../health-logger`, `window.HealthOS.send`), 1,5 s verzögert, auch einmal beim Start. Ohne HealthLog passiert nichts. Der Wrapper bindet die Klasse ein und macht HealthLog per `<queries>` sichtbar. Inhalt: heutige Einheiten (`rehaText`) und der Morgen-Check, der heute fällig war (`morningText`).

## 1.0 (code 1) – 2026-11-15

Erste Version.

- Geführte Einheit: Halten, langsames Ablassen (Tempo je Wiederholung),
  Wiederholungen; Pausen, Ton und Vibration.
- Schmerz vorher, je Übung, danach und am Morgen danach.
- Einschätzung nach einer Schmerz-Faustregel (weiter, steigern, reduzieren,
  aussetzen).
- Übungen frei anlegen, ändern, sortieren; vier Vorschläge zum Start.
- Verlauf mit Schmerzkurve, Backup, Export für den Health-OS-Chat.
