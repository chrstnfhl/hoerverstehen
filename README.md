# Hörverstehen – Ablaufplaner

Ein browserbasiertes Werkzeug, mit dem Lehrkräfte Hörverstehensaufgaben aus Ansagen, Audiodateien und Pausen zusammenstellen können.

## Funktionen

- Ansagen eingeben und mit ausgewählten Piper-Stimmen erzeugen
- Audiodateien einfügen, Ausschnitte auswählen und vorhören
- Ton aus einem Browser-Tab aufnehmen, soweit der Browser dies unterstützt
- Abschnitte sortieren, duplizieren und bearbeiten
- Den Ablauf abspielen, als WAV-Datei erstellen und Projekte sichern

## Nutzung

Die Anwendung benötigt einen aktuellen Browser. Für Sprachmodelle und Stimmenliste ist beim Laden eine Internetverbindung erforderlich. Je nach Stimme wird beim ersten Einsatz ein größeres Modell heruntergeladen. Die Erzeugung und Verarbeitung finden im Browser statt; die Anwendung benötigt kein eigenes Server-Backend.

Projekte können als Datei heruntergeladen und später wieder geöffnet werden. Browserdaten können getrennt je nach Domain und Browserprofil gespeichert werden. Es empfiehlt sich deshalb, wichtige Projekte zusätzlich als Datei zu sichern.

## GitHub Pages

`index.html` ist die Startdatei für eine statische Veröffentlichung. Unter **Settings → Pages** lässt sich die Veröffentlichung für den Branch `main` und das Hauptverzeichnis `/ (root)` konfigurieren.
