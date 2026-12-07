# KYRON Market Radar Mobile v0.2

Mobile PWA zur Krypto-Marktbeobachtung.

## Einstiegspunkte

- [KYRON Market Radar Mobile](index.html) — Marktbeobachtung im Repository-Stammverzeichnis.
- [KYRON Aircraft Forge Mobile](kyron-aircraft-forge-mobile/index.html) — Mobile Build Core v0.7 zum Erstellen lokaler Flugzeug-Builds.
- [KYRON Aircraft Forge Mobile v1](kyron-aircraft-forge-mobile-v1/index.html) — Mobile Build Core v1.0 mit iOS- und Android-Einstieg.

## Funktionen

- Binance Spot WebSocket
- Marktdatenanzeige über den Binance Spot WebSocket
- Rolling-High-Breakout-Erkennung
- Momentum- und Volumenfilter
- Breakout- und Watch-Signale
- installierbare Mobile-Web-App
- keine API-Keys
- keine automatische Orderausführung

## GitHub Pages

Der Workflow `.github/workflows/deploy-pages.yml` heißt „Deploy KYRON Aircraft Forge Mobile“. Dieser Änderungsvorschlag stellt ihn auf ausschließlich manuelle Ausführung um und entfernt die automatische Erstellung einer Pages-Site. Für ein Deployment muss der Repository-Owner Pages vorher in den Repository-Einstellungen konfigurieren und GitHub Actions als Quelle auswählen. Der Workflow lädt dann das Repository-Stammverzeichnis als Artefakt hoch und führt das Pages-Deployment aus.

Der [Workflow-Lauf 47743348403](https://github.com/fissafissaintoki/Repository-fissafissaintoki-prompterator-style-lab/actions/runs/47743348403) auf `main` schlug am 07.12.2026 bei „Configure Pages“ fehl: Laut [Job-Log](https://github.com/fissafissaintoki/Repository-fissafissaintoki-prompterator-style-lab/actions/runs/47743348403/job/146379435816) ergab die Site-Abfrage „Not Found“ und die automatische Erstellung „Resource not accessible by integration“. Upload und Deployment wurden übersprungen. Die Ursache des älteren fehlgeschlagenen Laufs 30172394672 bleibt unbekannt, da seine historischen Job-Logs nicht mehr abrufbar sind. Die oben verlinkten Quelldateien sind im Repository vorhanden; eine erreichbare gehostete Website ist damit nicht bestätigt.

Aktivierung und Konfiguration von Pages bleiben unter Kontrolle des Repository-Owners; auch ein manueller Workflow-Lauf ist eine Entscheidung der Repository-Verantwortlichen. Nichts davon wird durch diesen Änderungsvorschlag ausgeführt.

## Governance

Nur Marktbeobachtung. Kein Profitversprechen und keine autonome Handelsausführung.
