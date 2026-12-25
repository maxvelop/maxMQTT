# Changelog

Was sich für Nutzer von maxmqtt ändert, je Version. Die Anleitung steht in
[installation.md](installation.md).


## 8.0.0 — 25.12.2026

Die erste öffentliche Version: das Image `ghcr.io/maxvelop/maxmqtt` für x86_64 und arm64.

- **Topics** als Baum oder Tabelle mit Suche, Filtern und gespeicherten Suchen; Werte als Text,
  JSON-Baum oder Hex, mit Vergleich zum Vorwert und Verlauf.
- **Beobachtet:** angeheftete Topics als Kacheln oder Tabelle.
- **Senden** mit QoS und Retain, als Text, Hex oder Base64, mit Vorlagen.
- **Retained aufräumen** aus einer frisch erhobenen Liste; **Sichern und Zurückspielen** eines
  Zweigs als Datei.
- **Ein Start ohne Vorbereitung:** der erste Start legt die Schlüssel des Dienstes selbst an und
  nennt im Log einen Einmal-Code, mit dem in der Oberfläche das Passwort gesetzt wird.
- **Passwort vergessen, ausgesperrt:** zwei Befehle am Container
  ([Anleitung, Abschnitt 7](installation.md#7-passwort-vergessen-ausgesperrt)).
