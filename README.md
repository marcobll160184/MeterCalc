# MeterCalc
Kostenlose statische PWA. Keine betrieblichen Daten in diesem Projekt. Die private JSON-Datei niemals in das Repository kopieren.

## Veröffentlichung
1. ZIP entpacken. In GitHub Desktop File > New repository, Name MeterCalc, lokalen Pfad zum übergeordneten Ordner wählen. Alternativ ein leeres Repository erstellen und die Projektdateien hineinkopieren. index.html muss im Repository-Hauptordner liegen.
2. Commit erstellen und Publish repository wählen. Für kostenloses GitHub Pages muss das Repository öffentlich sein. Nur Programmdateien veröffentlichen.
3. Auf github.com im Repository Settings > Pages > Deploy from a branch > main > / (root) > Save. Auf die veröffentlichte HTTPS-Adresse warten.
4. Auf dem iPhone die Adresse in Safari öffnen, Teilen > Zum Home-Bildschirm > Als Web-App öffnen (falls angezeigt) > Hinzufügen.
5. App über das neue Symbol öffnen. Einstellungen > JSON importieren. Private Datenbank aus Dateien auswählen. Import ersetzt den vorhandenen Bestand nach Bestätigung.
6. Offline-Bereitschaft abwarten, Flugmodus einschalten und Berechnung testen. Regelmäßig JSON-Sicherungen exportieren und sicher aufbewahren. iOS kann lokalen Webspeicher löschen; Backups sind notwendig.

## Windows-Test
Optional mit installiertem Python: im Projektordner `python -m http.server 8000` ausführen und http://localhost:8000 öffnen. Nicht per file:// öffnen. Alternativ VS Code Live Server verwenden.

## Berechnung
(Gesamtgewicht kg - Spulengewicht kg) / Metergewicht kg/m. Nur Kabel verwenden die separat gewählte Spule. Ausgabe auf zwei Dezimalstellen; Waagenauflösung begrenzt die tatsächliche Genauigkeit. Keine automatische Begrenzung auf volle Rollenlänge.

## Updates
Programmdateien aktualisieren und committen. Bei Änderungen die Cache-Version in sw.js erhöhen. Lokale Datenbank bleibt bestehen, solange Ursprung und Browserdaten erhalten bleiben. Wake Lock ist abhängig von iOS und kann vom System aufgehoben werden. Keine externen Bibliotheken oder Netzwerk-APIs.
