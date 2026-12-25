# maxmqtt

Ein MQTT-Client im Browser für den eigenen Broker: den Topic-Baum ansehen, Werte und ihren Verlauf
lesen, senden und retained Messages gezielt löschen. Ein Container, selbst gehostet im eigenen
Netz — am Rechner, Tablet und Telefon.

- **Topics** als Baum oder Tabelle, mit Suche, Filtern und gespeicherten Suchen; ein Wert als Text,
  JSON-Baum oder Hex, mit Vergleich zum Vorwert und Verlauf als Diagramm.
- **Beobachtet:** die wichtigen Topics als Kacheln oder Tabelle.
- **Senden** mit QoS und Retain, als Text, Hex oder Base64, aus Vorlagen.
- **Retained aufräumen:** was am Broker liegt, frisch erhoben, mit Vorschau — gelöscht wird nur,
  was ausgewählt und bestätigt ist.
- **Sichern und zurückspielen:** einen Zweig des Brokers als Datei.
- Mehrere Broker, Abos je Verbindung, helles und dunkles Theme.

## Installieren

Auf einem Rechner mit Docker (x86_64 oder arm64) im eigenen Netz:

```bash
mkdir maxmqtt && cd maxmqtt
curl -fsSLO https://raw.githubusercontent.com/maxvelop/maxMQTT/main/compose.yml
docker compose up -d
docker logs maxmqtt
```

Die Oberfläche steht danach unter `http://<adresse-des-rechners>:3000`. Der erste Aufruf setzt das
Passwort; dazu gehört der Einmal-Code aus dem Log. Alles Weitere in der
[Anleitung](installation.md).

maxmqtt sendet an den Broker und löscht dort. Es gehört ins eigene Netz, nie ins Internet
([Anleitung, Sicherheit](installation.md#5-sicherheit)).

## Dateien

| Datei | Inhalt |
|---|---|
| [installation.md](installation.md) | Anleitung: installieren, einrichten, verbinden, aktualisieren, sichern, entfernen |
| [changelog.md](changelog.md) | was sich je Version ändert |
| [compose.yml](compose.yml) | die Compose-Datei |
| [LIZENZ.md](LIZENZ.md) | kostenlos nutzbar, ohne Gewähr; der Quelltext ist nicht offen |
| [FREMDLIZENZEN.md](FREMDLIZENZEN.md) | die Lizenzen der enthaltenen Software |
