# ESPHome für Einsteiger – Konfigurationen zum Buch

Alle Konfigurationen aus dem Buch **„ESPHome für Einsteiger – Ausgabe 2027“** von Nico Brandstätter, geprüft und gebaut mit ESPHome 2026.11.

| Datei | Projekt |
|---|---|
| [projekt01-diagnose.yaml](projekt01-diagnose.yaml) | Projekt 1 – Diagnose |
| [projekt02-bluetooth-proxy.yaml](projekt02-bluetooth-proxy.yaml) | Projekt 2 – Bluetooth-Proxy |
| [projekt04-touch.yaml](projekt04-touch.yaml) | Projekt 4 – Berührungstaster |
| [projekt05-raumklima.yaml](projekt05-raumklima.yaml) | Projekt 5 – Raumklima (SHT3x) |
| [projekt06-sensorvergleich.yaml](projekt06-sensorvergleich.yaml) | Projekt 6 – Drei Sensoren im Vergleich |
| [projekt07-08-regenalarm-mit-summer.yaml](projekt07-08-regenalarm-mit-summer.yaml) | Projekt 7 und 8 – Regenalarm mit Summer |
| [projekt09-tuer-fenster.yaml](projekt09-tuer-fenster.yaml) | Projekt 9 – Tür- und Fensterkontakt |
| [projekt10-bewegung.yaml](projekt10-bewegung.yaml) | Projekt 10 – Bewegungsmelder |
| [projekt11-relais-luefter.yaml](projekt11-relais-luefter.yaml) | Projekt 11 – Relais / Lüfter |
| [projekt12-led-streifen.yaml](projekt12-led-streifen.yaml) | Projekt 12 – LED-Streifen |
| [secrets.yaml](secrets.yaml) | Vorlage für deine WLAN-Daten |

## So benutzt du die Dateien

1. Lege das Gerät in ESPHome wie in Kapitel 4 über den Assistenten an. ESPHome erzeugt dabei deinen eigenen Schlüssel (`key`) und das Notfall-Passwort.
2. Übernimm diese beiden Werte in die passende Datei (Stellen `HIER-DEINEN-SCHLUESSEL-EINTRAGEN` und `HIER-DEIN-PASSWORT`). Oder kopiere nur den Teil ab `captive_portal:` unter deine eigene Grundkonfiguration.
3. Deine WLAN-Daten gehören in `secrets.yaml` – nie in die Gerätedatei, und nie in ein öffentliches Repository.

Pins: Anhang B im Buch. Alle Projekte arbeiten mit Kleinspannung (3,3 V / 5 V), nie mit 230 V.

Alle Dateien als ZIP: grüner Knopf **Code → Download ZIP** oben auf dieser Seite.
