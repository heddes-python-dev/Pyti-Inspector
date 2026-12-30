# Changelog

Bemerkenswerte Änderungen des Pyti Inspectors werden hier dokumentiert.

## Unreleased

### Hinzugefügt

- Die Eventtabelle nach einem Eventtyp filtern, auch während einer laufenden Sitzung.

## [0.2.0] - 2026-11-06

### Hinzugefügt

- Pyti-1.5+-Sandbox-Ereignisse über den externen Launcher empfangen, ohne
  Netzwerkzugriff für den isolierten Skriptprozess.
- X- und Y-Bewegungsschritte im Dashboard getrennt anzeigen.

### Verbessert

- Bewegungsmetriken beginnen für jede Sitzung bei null und zählen Sprünge
  anhand ihrer Koordinatendifferenz.

## [0.1.0] - 2026-11-01

### Hinzugefügt

- Eigenständiges PySide6-Dashboard für Telemetrie über versioniertes JSON-Lines
- Loopback-TCP-Empfänger mit Validierung und Größenlimit für Events
- Variablen-, Sensor-, Aktions-, Laufzeit- und Fehleranzeige
- Externer Pyti-Launcher mit In-Memory-Instrumentierung ohne Änderungen am
  Pyti-Repository
- Demo-Sender, Protokoll- und Adaptertests sowie Installationsdokumentation
