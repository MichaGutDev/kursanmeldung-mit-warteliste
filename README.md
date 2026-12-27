# Kursanmeldung mit Warteliste

Abschlussprojekt von Micha Gut im Modul n8n-Werkstatt der Developer Akademie.

Mit diesem n8n-Workflow melden sich Schüler über ein Formular für Kurse an und wieder ab. Ist ein Kurs voll, kommen sie auf die Warteliste. Wird ein Platz frei, rückt automatisch nach, wer am längsten wartet.

## Was der Workflow kann

- **Anmelden:** prüft, ob es den Kurs gibt, ob jemand schon eingeschrieben ist und ob noch ein Platz frei ist
- **Abmelden:** gibt den Platz frei oder lässt die nächste Person von der Warteliste nachrücken
- **Auswertung:** zeigt die Auslastung aller Kurse oder die Wartelisten pro Kurs

Jeder Weg endet auf einer eigenen Seite. Klappt etwas nicht, steht dort der Grund.

## Einrichten

1. Zwei Data Tables in n8n anlegen:
   - `kurse`: `name`, `leitung`, `min_klasse`, `max_klasse`, `max_plaetze`, `belegt`, `anmeldeschluss`, `aktiv`
   - `anmeldungen`: `schueler`, `kurs_id`, `status`, `abgemeldet_am`
2. In `kurse` die Kurse in dieser Reihenfolge erfassen, weil das Formular die Nummern fest anzeigt: 1 Robotik, 2 Theater, 3 Schach. `belegt` startet bei 0.
3. `kursanmeldung-mit-warteliste.json` in n8n importieren.
4. Den Workflow veröffentlichen und die Production URL der Startseite öffnen.

## Dateien

- `kursanmeldung-mit-warteliste.json`: der Workflow als Export
- `checkliste-kursanmeldung-light_bearbeitet.pdf`: die ausgefüllte Checkliste