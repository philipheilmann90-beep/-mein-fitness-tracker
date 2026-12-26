MEIN FITNESS-TRACKER – VERSION 0.1

INHALT
- index.html: App mit Training, Cardio, Erfolgen, Blutdruck
- manifest.webmanifest / icon.svg / sw.js: installierbare Offline-Web-App

WINDOWS TESTEN
1. ZIP entpacken.
2. index.html doppelklicken. Die App sollte im Browser starten.
3. Bei lokalem Datei-Aufruf funktioniert die Offline-Installation noch nicht; dazu ist HTTPS-Hosting nötig.

AUF IPHONE NUTZEN
1. Den Inhalt des Ordners auf einen statischen HTTPS-Webhost laden (z. B. GitHub Pages).
2. Die HTTPS-Adresse in Safari auf dem iPhone öffnen.
3. Teilen -> Zum Home-Bildschirm -> Hinzufügen.
4. Zunächst einen Testeintrag machen. Daten werden im Browser lokal gespeichert; regelmäßig in "Mehr" ein Backup exportieren.

WICHTIG
Diese erste App-Version hat noch KEINE Push-Erinnerungen und KEINEN Apple-Health-Zugriff.
Blutdruck-Erinnerungen 04:00/04:15, 18:45/19:00 und 21:00/21:15 müssen vorerst über iPhone-Wecker oder Erinnerungen erfolgen.
HealthKit erfordert eine spätere native iOS-Komponente. Web Push erfordert eine dafür eingerichtete HTTPS-Push-Infrastruktur.
Die Datei ist eine erste Version, kein Medizinprodukt. Kein Ersatz für Diagnostik oder ärztliche Beratung.


Version mit stabilem Trainingskalender: Der grüne Monatskalender befindet sich unter Training. Ein grüner Tag bedeutet mindestens eine gespeicherte Krafteinheit. Gespeicherte Einträge werden aus dem vorhandenen lokalen Browser-Speicher gelesen, beim Wechsel des Browsers/Datei-Ursprungs ggf. Backup importieren.

UPDATE: Trainingsbereich mit Satzpausentimer (60/90/120 Sekunden) und aufklappbaren Übungshinweisen samt symbolischer Illustration. Die Emojis sind keine anatomisch exakten Übungsfotos.
Nach GitHub-Upload Seite auf iPhone neu öffnen; bei alter Version ggf. App schließen und neu starten.
