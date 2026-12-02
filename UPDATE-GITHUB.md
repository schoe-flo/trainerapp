# Update auf GitHub

## Enthaltene Änderungen
- Bei "Training" kann jetzt per Texteingabe nach Hundename sowie Vor- oder Nachname des Halters gesucht werden.
- Das bestehende Dropdown bleibt zusätzlich erhalten.
- Die Minuteneingabe je Trainingsinhalt wurde entfernt.
- Jede Trainingseinheit wird automatisch mit 60 Minuten geführt.
- Die Trainingshistorie zeigt deshalb pro Termin 60 min.
- Vorhandene lokal gespeicherte Kunden und Trainings bleiben erhalten, weil der localStorage-Schlüssel unverändert ist.
- Der Service-Worker-Cache wurde auf Version v2 erhöht, damit GitHub-Updates zeitnah übernommen werden.

## Update eines bestehenden GitHub-Repositories
1. Diese ZIP-Datei entpacken.
2. Im bestehenden GitHub-Repository auf **Add file > Upload files** gehen.
3. `index.html`, `manifest.json`, `service-worker.js` und `UPDATE-GITHUB.md` in das Stammverzeichnis hochladen.
4. Den Ordner `icons` ebenfalls hochladen bzw. die bestehenden Icon-Dateien ersetzen.
5. **Commit changes** wählen. Commit-Nachricht z. B. `Training search and fixed 60 minute duration`.
6. Unter **Settings > Pages** prüfen, dass weiterhin `Deploy from a branch`, Branch `main`, Ordner `/(root)` gewählt ist.
7. Warten, bis unter **Actions** bzw. **Settings > Pages** das Deployment abgeschlossen ist.
8. Die PWA auf dem iPhone vollständig schließen und erneut öffnen.
9. Falls noch die alte Version angezeigt wird: Safari öffnen, die GitHub-Pages-URL einmal direkt laden und danach die PWA erneut starten. Der neue Service Worker verwendet `hundeschule-trainer-v2`.

## Funktionstest nach dem Update
1. `Training` öffnen.
2. Im Suchfeld z. B. `Bello`, `Anna` oder `Müller` eingeben.
3. Treffer antippen. Das Dropdown muss dieselbe Auswahl anzeigen.
4. Alternativ direkt über das Dropdown auswählen.
5. Training öffnen und zwei Trainingsinhalte ergänzen.
6. Es darf kein Minutenfeld mehr erscheinen.
7. Training speichern.
8. In der Historie muss der Termin mit `60 min` erscheinen.
9. Seite/PWA neu starten und prüfen, dass die Daten weiterhin vorhanden sind.

Hinweis: Weiterhin Prototyp. Keine produktiven Kundendaten verwenden, solange Backend, Authentifizierung, Berechtigungen und Datenschutzkonzept noch nicht umgesetzt sind.
