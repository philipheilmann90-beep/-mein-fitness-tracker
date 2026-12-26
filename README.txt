MEIN FITNESS-TRACKER – Komplettupdate 0.3

Enthalten:
- 3-Tage-Kraftplan, Offline-Übungsillustrationen und Anleitungen
- Satzpausentimer, zuletzt verwendete Gewichte, grüner Monatskalender
- Cardio, Körpermaße, Trainingshistorie, Blutdrucktabelle, Verlauf und Backup
- Blutdruck-Erinnerungszeiten und optionaler ICS-Kalenderexport (nicht bedingte Termine!)
- Verbesserter Netzwerk-zuerst-Updateprozess mit Update-Hinweis

EINMALIGES UPDATE AUF GITHUB
1. Backup direkt auf dem iPhone unter Mehr > Backup exportieren sichern.
2. Auf GitHub im Repository die bestehenden Dateien index.html, sw.js, icon.svg, manifest.webmanifest, README.txt mit den neuen Versionen ERSETZEN (gleiche Pfade im Hauptverzeichnis, nicht einen neuen Ordner hinzufügen).
3. GitHub Pages Veröffentlichung abwarten, dann die App schließen und neu öffnen.
4. In der App unter dem Titel steht Version 0.3. Falls dort noch 0.2 steht, im Safari-Tab die Adresse mit ?v=3 öffnen; App neu starten. Nicht sofort löschen, da Datenverlust droht.

WICHTIGE TECHNISCHE GRENZEN
- Eine statische GitHub-Pages-Web-App hat keinen direkten Zugriff auf Apple Health / HealthKit. Für automatischen Pulsimport wird eine native iPhone-App benötigt.
- Echte Web-Push-Erinnerungen im Hintergrund erfordern zusätzlich einen Push-Server und Berechtigung. Der ICS-Kalenderexport ist optional; die Erinnerungen sind nicht an die Erfassung gekoppelt und werden NICHT automatisch abgesagt.
- Bereits gespeicherte Daten bleiben bei einem Update unter derselben App-Installation und Domain normalerweise erhalten. Backups schützen vor Browser-/iOS-Datenverlust.
- Bilder sind bewusst schematische lokale SVG-Zeichnungen ohne externe Bildlinks.

Version 0.4: Klare dreistufige Anleitungen und direkte Links zu Übungstechnik-Videos anstelle unklarer Strichzeichnungen.

Version 0.5: 15 Übungen mit jeweils Ausgangs- und Endposition (RepDB-Bilder), Schritt-für-Schritt-Anleitungen und Video-Suchlinks. Die Illustrationen werden aus dem RepDB-GitHub-Repository geladen und benötigen Internet. Quellenhinweis in der App unter Mehr. Keine automatische Gesundheitsdatensynchronisation oder Push-Alarmierung.
