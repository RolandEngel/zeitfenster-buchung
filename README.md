# Zeitfenster-Buchung: kostenlose Online-Zeitfensterbuchung für Lkw

Ein einfaches **Zeitfenster-Buchungssystem für den Wareneingang**: Speditionen buchen ihren Entladetermin online selbst, das Lager kann Personal und Abläufe im Voraus planen. Mit PHP und MySQL, einbaubar in die eigene Website, ohne Monatsgebühr.

**[Projektseite](https://phalax.de/beschreibung.php) · [Testumgebung](https://phalax.de/zeitfensterprojekt/) · [Kostenlos herunterladen](https://phalax.de/download.php)**

> **Hinweis:** Hier findest du die Projektbeschreibung. Der Programmcode liegt nicht in diesem Repository. Das vollständige Paket gibt es kostenlos auf [phalax.de](https://phalax.de/download.php).

## So sieht es aus

**Buchungsformular für Speditionen**

![Formular für eine neue Buchung mit Datum, Spedition und Zeitfenster](bilder/zeitfenster-buchung.webp)

**Tagesübersicht für das Lager**

![Tagesübersicht mit allen Anlieferungen im Admin-Bereich](bilder/zeitfenster-verwaltung.webp)

## Funktionen

- **Termine online buchen:** Speditionen wählen Datum und freies Zeitfenster selbst, volle Zeitfenster sind gesperrt
- **Einstellbare Zeitfenster:** 15 bis 120 Minuten, mit begrenzter Zahl der Anlieferungen je Zeitfenster
- **Dauer nach Ladung:** große Ladungen belegen auf Wunsch automatisch mehrere Zeitfenster hintereinander
- **Tagesplan für das Lager:** Status (angekommen, entladen, nicht erschienen), Tor-Zuweisung mit Warnung bei doppelter Belegung und Druckansicht
- **E-Mails:** automatische Bestätigung mit Kalendereintrag (.ics)
- **Bestellabgleich:** Bestellliste als CSV-Datei einlesen und Bestellnummern prüfen
- **Rollen:** Kunde, Lager, Schichtleiter und Administrator
- **Kundenfirmen:** Disponenten derselben Spedition sehen gegenseitig ihre Termine
- **Änderungsprotokoll:** wer hat wann was geändert, auch bei stornierten und gelöschten Terminen
- **Mehrere Standorte:** jedes Lager mit eigenen Zeiten, Toren und Schließtagen
- **Zweiter Faktor:** Anmeldung zusätzlich mit einem Code aus einer Authenticator-App
- **Schnittstelle:** Bestellungen schicken sowie Termine und Stornos abholen (JSON über HTTPS)
- **Feiertage und Schließtage:** gesetzliche Feiertage je Bundesland und eigene Schließtage
- **Drei Sprachen:** Deutsch, Englisch und Polnisch (Admin-Bereich auf Deutsch)

## Voraussetzungen

- Apache-Webspace
- PHP 8.0 oder neuer (empfohlen 8.2 oder neuer)
- MySQL, MariaDB oder SQLite

## Installation

1. [Paket herunterladen](https://phalax.de/download.php) und auf den Webspace hochladen
2. Adresse im Browser aufrufen und dem Installationsassistenten folgen
3. Firmenname, Zeiten und Farben einstellen
4. Die Datei `public/install.php` vom Server löschen

Eine bebilderte Anleitung liegt dem Paket bei.

## Warum es dieses Projekt gibt

Ein Bekannter sprach mich an, weil die Spediteure bei ihm im Wareneingang viel zu lange warten mussten. Oft standen mehrere Lkw gleichzeitig auf dem Hof. Ich kenne das Problem aus elf Jahren im Baustoffhandel. Viele fertige Lösungen waren mir zu teuer und zu kompliziert, deshalb habe ich ein eigenes System geschrieben.

## Nutzungsbedingungen

© 2026 Roland Engel. Alle Rechte vorbehalten.

Die Nutzung ist kostenlos, auch in Unternehmen. Veränderung und Weitergabe sind nur mit meiner vorherigen Zustimmung erlaubt. Es gelten die [Nutzungsbedingungen](https://phalax.de/impressum.php#nutzung). Dieses Projekt ist keine Open-Source-Software.

## Kontakt

Fragen, Wünsche oder Rückmeldungen gern an [info@phalax.de](mailto:info@phalax.de).

---

## English summary

**Zeitfenster-Buchung** is a free dock appointment scheduling system for inbound deliveries. Carriers book their unloading slot online, and the warehouse can plan staff and workflows ahead. It runs on your own web space with PHP 8.0+ and MySQL, MariaDB or SQLite. It includes a change log, multiple locations, two-factor login and a JSON API. Carriers can use it in English, German and Polish; the admin area is in German.

The source code is not part of this repository. The software is free to use, including commercially, but it is not open source. [Try the demo](https://phalax.de/zeitfensterprojekt/) or [download it](https://phalax.de/download.php).
