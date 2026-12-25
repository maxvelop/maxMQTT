# maxmqtt installieren und benutzen

maxmqtt ist ein MQTT-Client im Browser: ein Container mit Dienst, Oberfläche und einer kleinen
Datenbank. Er verbindet sich mit dem eigenen MQTT-Broker (etwa Mosquitto), zeigt die Topics als
Baum, hält Werte und ihren Verlauf, solange ein Browser offen ist, sendet und löscht retained
Messages. Diese Anleitung gilt ab Version 8.0.0. Was sich je Version ändert, steht in
[changelog.md](changelog.md).


## 1. Installieren

### Was der Rechner braucht
- Linux auf **x86_64** oder **arm64** (aarch64, etwa ein Raspberry Pi mit 64-Bit-System) mit Docker
  Engine und dem Compose-Plugin (`docker compose version` antwortet).
- Einen freien Port für die Oberfläche, in der Vorgabe 3000.
- Den Weg zum Broker: der Container baut die Verbindung von sich aus auf (MQTT oder MQTT über
  WebSocket, je mit oder ohne TLS).
- Rund 40 MB Arbeitsspeicher im Betrieb; der Container ist auf 384 MB begrenzt.

Ein Konto oder ein Token braucht es nicht: das Image `ghcr.io/maxvelop/maxmqtt` ist öffentlich.

### Starten
```bash
mkdir maxmqtt && cd maxmqtt
curl -fsSLO https://raw.githubusercontent.com/maxvelop/maxMQTT/main/compose.yml
docker compose up -d
```

Die Datei [compose.yml](compose.yml) startet den Container `maxmqtt` und legt zwei Volumes an:

| Volume | Inhalt |
|---|---|
| `maxmqtt_maxmqtt-data` | die Datenbank: Verbindungen (Broker-Passwörter verschlüsselt), Beobachtetes, Filter, Vorlagen, Einstellungen, Sitzungen |
| `maxmqtt_maxmqtt-env` | die zwei Schlüssel des Dienstes (unten) |

### Der erste Start
Beim ersten Start legt maxmqtt im Volume `maxmqtt-env` zwei Schlüssel an: `secret.key`
verschlüsselt die Broker-Passwörter in der Datenbank, `session.key` zeichnet die Sitzungen. Sie
liegen mit Absicht nicht bei der Datenbank: eine Kopie der Datenbank allein liest kein
Broker-Passwort. Geht `secret.key` verloren, müssen die Broker-Passwörter neu eingegeben werden.

Dann nennt der Dienst in seinem Log einen **Einmal-Code**:

```bash
docker logs maxmqtt
```

### Das Passwort setzen
Die Oberfläche steht unter `http://<adresse-des-rechners>:3000`. Solange kein Passwort gesetzt
ist, zeigt sie die Einrichtung: den Einmal-Code aus dem Log eingeben und ein Passwort wählen
(mindestens 12 Zeichen). Danach ist man angemeldet. maxmqtt kennt ein Konto, darum gibt es keinen
Benutzernamen.

Der Code gilt nur, solange kein Passwort gesetzt ist, und nur bis zum nächsten Neustart des
Containers; danach steht ein neuer im Log. Fünf falsche Eingaben sperren die Adresse, von der sie
kamen, für eine Minute, bei weiteren länger (bis 60 Minuten).

### Port und Zeitzone
Zwei Werte lassen sich in einer Datei `.env` neben der `compose.yml` setzen:

```
MAXMQTT_PORT=8080
TZ=Europe/Vienna
```

Ohne die Datei gilt Port 3000 und die Zeitzone `Europe/Berlin`. Nach einer Änderung:
`docker compose up -d`.

### Eigenes neben der Compose-Datei
Die `compose.yml` bleibt, wie sie ist — so lässt sie sich bei einer neuen Version ersetzen. Was
eine Installation anders will, steht in einer `compose.override.yml` daneben; Docker Compose liest
beide Dateien zusammen. Beispiele stehen unter „Bei einer Version bleiben" und „Die Schlüssel
selbst setzen".

### Hinter einem Reverse-Proxy
maxmqtt spricht HTTP. Wer es über HTTPS erreichen will — das braucht ein Telefon, um die
Oberfläche als App zu installieren —, stellt einen Reverse-Proxy davor (Caddy, nginx, Traefik) und
leitet auf den Port der Oberfläche weiter, samt WebSocket für den Pfad `/socket.io/`.
Zwei Dinge sind dabei anders: maxmqtt sieht dann jede Anfrage unter der Adresse des Proxys, die
Sperre nach Fehlversuchen der Anmeldung gilt also für alle Geräte gemeinsam; und das
Sitzungs-Cookie trägt kein `Secure`-Merkmal.


## 2. Einen Broker verbinden

### Eine Verbindung anlegen
Unter **Verbindungen** → „Neue Verbindung":

| Feld | Bedeutung |
|---|---|
| Name | frei, steht in der Auswahl |
| Protokoll | `mqtt`, `mqtts` (TLS), `ws` oder `wss` (MQTT über WebSocket) |
| Host, Port | die Adresse des Brokers, wie der Container sie erreicht |
| Benutzer, Passwort | leer bei einem Broker ohne Anmeldung |
| Client-ID | leer: maxmqtt wählt eine |
| Zertifikat prüfen | bei `mqtts` und `wss`; ausschalten nur bei einem selbst ausgestellten Zertifikat im eigenen Netz |
| Abos | die Filter, die maxmqtt abonniert; Vorgabe `#` (alles), höchstens 16 |

„Verbindung testen" baut die Verbindung einmal auf und wieder ab, ohne etwas zu speichern.
Ein gespeichertes Broker-Passwort gibt der Dienst nie wieder heraus: das Feld bleibt beim
Bearbeiten leer, und ein leeres Feld lässt das gespeicherte stehen.

Läuft der Broker als Container auf demselben Rechner, ist `localhost` der Container von maxmqtt
selbst, nicht der Rechner: als Host gehört die Adresse des Rechners im Netz hinein (etwa
`192.0.2.10`) oder, in einem gemeinsamen Docker-Netz, der Name des Broker-Containers.

`$SYS`-Topics schließt das Abo `#` nach MQTT aus: die Seite **Broker** bietet an, `$SYS/#` zu den
Abos der Verbindung zu nehmen.

### Wann maxmqtt verbunden ist
maxmqtt hält eine Broker-Verbindung nur, solange ein angemeldeter Browser offen ist. 30 Sekunden
nach dem letzten trennt es alle Verbindungen und verwirft die gehaltenen Werte; der nächste
Browser baut sie neu auf. Was dann wiederkommt, sind die retained Messages des Brokers und was neu
gesendet wird. Werte und Verlauf liegen nur im Arbeitsspeicher, nie auf der Platte.


## 3. Die Oberfläche

| Seite | Zeigt |
|---|---|
| **Topics** | den Baum oder eine Tabelle aller Topics, daneben Wert, Vergleich zum Vorwert, Verlauf und Unter-Topics; eine Übersicht, wenn nichts gewählt ist |
| **Beobachtet** | angeheftete Topics als Kacheln oder Tabelle, mit eigenem Namen und gewähltem JSON-Feld |
| **Retained** | alle retained Messages des Brokers, frisch erhoben |
| **Broker** | Kennzahlen aus `$SYS` und die Grenzen des Dienstes |
| **Verbindungen** | die Broker-Verbindungen |

- **Suchen und filtern:** mehrere Begriffe, `-wort` schließt aus; dazu „im Wert", „nur retained",
  „letzte 60 s", „nur beobachtete", „still seit". Eine Suche lässt sich speichern, ein Zweig
  ausblenden.
- **Senden:** Topic, Nutzlast als Text, Hex oder Base64, QoS und Retain. Gesendet wird nur über
  den Knopf; Vorlagen und „Zuletzt gesendet" füllen nur das Formular.
- **Retained löschen:** einzeln am Topic oder über „Retained aufräumen" für einen Zweig. Die Liste
  wird dafür frisch am Broker erhoben und zeigt Namen, Vorschau und Größe; gelöscht wird, was
  ausgewählt und bestätigt ist. Hat sich der Bestand inzwischen geändert, bricht der Dienst ab,
  statt etwas anderes zu löschen als das Gezeigte. **Einen Rückweg gibt es nicht:** ein gelöschter
  Wert ist weg, bis sein Erzeuger ihn neu sendet.
- **Sichern und zurückspielen:** „Zweig sichern" lädt die retained Messages eines Zweigs als Datei
  `maxmqtt-sicherung-….json` in den Browser; „Sicherung zurückspielen" sendet sie wieder, nach
  einer Bestätigung mit der Zahl der Einträge. Zurückgespielte Werte lesen andere Systeme, als
  kämen sie vom Gerät — ein Befehls-Topic darin schaltet.
- **Strom:** das Dock unten zeigt die Nachrichten eines Filters, wie sie eintreffen
  (Strg und die Taste links neben der 1). **Befehlspalette:** Strg+K.
- **Einstellungen** (im Kontomenü): wie eine Aktualisierung gezeigt wird, und die Regeln, nach
  denen die Herkunft eines Topics erkannt wird (Zigbee2MQTT, Home Assistant, Tasmota, Shelly,
  ESPHome, Node-RED und eigene). Theme: hell, dunkel oder wie das System.

### Grenzen
maxmqtt ist ein Betrachter, kein Archiv. Damit ein großer Broker den Container nicht füllt, gelten
feste Grenzen; die Seite **Broker** zeigt, ob eine erreicht wurde.

| Grenze | Wert |
|---|---|
| Verbindungen zugleich | 16 |
| Topics je Verbindung | 5000; darüber weicht das am längsten unberührte |
| Nutzlast gesamt | 48 MiB; darüber wird zuerst Verlauf gekürzt |
| eine Nachricht | 1 MiB; eine größere wird verworfen und gezählt |
| Verlauf je Topic | 50 Einträge und 256 KiB |
| Beobachtet, ausgeblendete Zweige | je 200 je Verbindung |
| Vorlagen, gespeicherte Suchen | 200 und 50 |
| Senden, Löschen, Verbinden | 60 Aktionen je Minute |


## 4. Aktualisieren

```bash
cd maxmqtt
docker compose pull
docker compose up -d
```

Die `compose.yml` nennt den Tag `8`: er folgt jeder Version der Hauptversion 8. Datenbank und
Schlüssel bleiben in ihren Volumes. Eine neue Hauptversion bekommt eine neue `compose.yml`; was sie
verlangt, steht in [changelog.md](changelog.md). Offene Browser-Tabs nach einer Aktualisierung
einmal neu laden.

### Bei einer Version bleiben
Eine `compose.override.yml` neben der `compose.yml`:

```yaml
services:
  maxmqtt:
    image: "ghcr.io/maxvelop/maxmqtt:8.0.0"
```

Jede freigegebene Version bleibt unter ihrem genauen Tag abrufbar.

### Immer die neueste Version
Der Tag `latest` zeigt auf die jeweils neueste Version, auch über eine Hauptversion hinweg. Wer ihn
im selben Eintrag setzt (`image: "ghcr.io/maxvelop/maxmqtt:latest"`), bekommt mit `docker compose
pull` auch eine neue Hauptversion — ohne deren neue `compose.yml`. Vor einer solchen Aktualisierung
lohnt der Blick in [changelog.md](changelog.md).

### Zurück zu einer früheren Version
Denselben Eintrag mit der früheren Version setzen, dann `docker compose up -d`. Ob eine Version
die Datenbank so verändert, dass die frühere sie nicht mehr liest, steht im Changelog der Version.


## 5. Sicherheit
- **Nur im eigenen Netz.** maxmqtt spricht HTTP ohne Verschlüsselung und gibt jedem, der das
  Passwort kennt, das Senden und Löschen am Broker. Der Port der Oberfläche gehört nicht ins
  Internet; von außen führt der Weg über ein VPN.
- **Ein Passwort, ein Konto.** Fünf Fehlversuche sperren die Adresse, von der sie kamen, für 1 bis
  60 Minuten. Ein Gerät im Netz kommt über IPv4 mit seiner eigenen Adresse an. Zugriffe vom Rechner
  des Containers selbst und über IPv6 kommen dagegen alle mit derselben Adresse an (der des
  Docker-Netzes) und teilen sich die Zählung. Eine Sitzung endet sieben Tage nach der Anmeldung;
  ein Passwortwechsel beendet jede andere Sitzung sofort.
- **Broker-Passwörter** liegen verschlüsselt in der Datenbank (AES-256-GCM); der Schlüssel liegt in
  einem anderen Volume. Der Dienst gibt sie nie an die Oberfläche zurück.
- **Nutzlasten** stehen nie im Log und nie auf der Platte — außer in Vorlagen, die man selbst
  anlegt, und in einer Sicherung, die der Browser als Datei speichert.
- **Dem Broker gegenüber** ist maxmqtt ein Client mit den Rechten des Kontos, das in der
  Verbindung steht. Wer nur lesen soll, gibt ihm am Broker ein Konto ohne Schreibrecht.
- maxmqtt baut von sich aus keine Verbindung nach außen auf — nur zu den Brokern, die in den
  Verbindungen stehen.


## 6. Die Installation sichern
Was eine Installation ausmacht, liegt in den zwei Volumes. maxmqtt sichert sie nicht selbst.
Sichern, bei gestopptem Container:

```bash
cd maxmqtt
docker compose stop
docker run --rm -v maxmqtt_maxmqtt-data:/quelle:ro -v "$PWD":/ziel alpine sh -c 'umask 077 && tar czf /ziel/maxmqtt-data.tgz -C /quelle .'
docker run --rm -v maxmqtt_maxmqtt-env:/quelle:ro -v "$PWD":/ziel alpine sh -c 'umask 077 && tar czf /ziel/maxmqtt-env.tgz -C /quelle .'
docker compose start
```

Beide Dateien gehören zusammen und an einen sicheren Ort: `maxmqtt-env.tgz` enthält den Schlüssel
zu den Broker-Passwörtern in `maxmqtt-data.tgz`. Sie gehören `root` und sind nur für ihn lesbar.

Zurückholen, auf demselben oder einem neuen Rechner (dort zuerst „Starten" aus Abschnitt 1):

```bash
cd maxmqtt
docker compose stop
docker run --rm -v maxmqtt_maxmqtt-data:/ziel -v "$PWD":/quelle:ro alpine sh -c 'cd /ziel && tar xzf /quelle/maxmqtt-data.tgz'
docker run --rm -v maxmqtt_maxmqtt-env:/ziel -v "$PWD":/quelle:ro alpine sh -c 'cd /ziel && tar xzf /quelle/maxmqtt-env.tgz'
docker compose start
```


## 7. Passwort vergessen, ausgesperrt

**Passwort vergessen:**

```bash
docker exec maxmqtt node admin.js passwort-entfernen
```

Das entfernt das Passwort und beendet jede Sitzung; ein offenes Fenster der Oberfläche verliert
seine Live-Daten innerhalb von 15 Sekunden. Die Oberfläche zeigt danach wieder die Einrichtung
(Seite neu laden); der Einmal-Code steht dann im Log (`docker logs maxmqtt`).
Verbindungen, Beobachtetes und Einstellungen bleiben.

**Ausgesperrt** nach Fehlversuchen — warten, oder:

```bash
docker exec maxmqtt node admin.js sperren-loesen
```


## 8. Die Schlüssel selbst setzen
Wer die zwei Schlüssel nicht im Volume, sondern selbst verwalten will, setzt sie als Umgebung —
etwa in einer `compose.override.yml` mit `env_file`. Ein Schlüssel aus der Umgebung geht der Datei
im Volume vor.

| Variable | Form |
|---|---|
| `MAXMQTT_SECRET_KEY` | genau 64 Hex-Zeichen (`openssl rand -hex 32`) |
| `SESSION_SECRET` | mindestens 16 Zeichen (`openssl rand -base64 48`) |

Ein gewechselter `MAXMQTT_SECRET_KEY` macht die gespeicherten Broker-Passwörter unlesbar: die
Verbindungen bleiben, ihr Passwort wird neu eingegeben. Ein gewechselter `SESSION_SECRET` beendet
jede Sitzung.


## 9. Lizenz
maxmqtt ist kostenlos nutzbar, ohne Gewähr; der Quelltext ist nicht offen: [LIZENZ.md](LIZENZ.md).
Die Lizenzen der enthaltenen Software stehen in [FREMDLIZENZEN.md](FREMDLIZENZEN.md) und liegen im
Image unter `/app/LIZENZ.md` und `/app/FREMDLIZENZEN.md`.


## 10. Entfernen

```bash
cd maxmqtt
docker compose down
```

Das entfernt den Container; die zwei Volumes bleiben. Mit ihnen gehen Verbindungen, Einstellungen
und Schlüssel endgültig:

```bash
docker volume rm maxmqtt_maxmqtt-data maxmqtt_maxmqtt-env
```

Am Broker ändert das Entfernen nichts.
