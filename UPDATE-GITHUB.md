# Update auf Version 3

## Änderungen
- Training: Unter dem Suchfeld werden erst Treffer angezeigt, nachdem Text eingegeben wurde. Es werden nicht mehr pauschal alle Hunde/Halter aufgelistet.
- Startseite: Suchtreffer erscheinen direkt unter dem Suchfeld. Während einer Suche werden Schnellzugriffe und „Zuletzt geöffnet“ ausgeblendet.
- Neukunde/Bearbeiten: Es gibt keine Pflichtfelder mehr.
- Hund: Neues Feld „Kastriert“ mit „Ja“, „Nein“ und „Keine Angabe“.
- Training: Weiterhin feste Dauer von 60 Minuten ohne Minutenfelder.
- Datenkompatibilität: Der localStorage-Schlüssel `hundeschuleTrainerApp_v1` bleibt gleich. Bestehende Daten werden weiter eingelesen. Bei alten Hunden wird Kastrationsstatus automatisch als „Keine Angabe“ ergänzt.
- PWA-Cache wurde auf `hundeschule-trainer-v3` erhöht.

## GitHub aktualisieren
1. ZIP entpacken.
2. Im vorhandenen Repository **Add file > Upload files** öffnen.
3. Alle Dateien/Ordner aus dem ZIP hochladen und vorhandene Dateien ersetzen.
4. **Commit changes**, z. B. mit `UX search and customer form v3`.
5. Unter **Settings > Pages**: `Deploy from a branch`, `main`, `/(root)` beibehalten.
6. Deployment abwarten.
7. Auf dem iPhone die PWA komplett schließen.
8. GitHub-Pages-URL einmal in Safari öffnen und neu laden.
9. PWA erneut vom Home-Bildschirm starten.

## Kurzer Test
- Startseite: Suchfeld leer -> „Zuletzt geöffnet“ sichtbar. `Bello` eingeben -> Treffer direkt unter Suchfeld, „Zuletzt geöffnet“ ausgeblendet.
- Training: Suchfeld leer -> keine Trefferliste. `Bello` oder `Müller` eingeben -> nur passende Treffer.
- Neuer Kunde: Leeres Formular lässt sich speichern.
- Hund: „Kastriert“ lässt sich auf Ja/Nein/Keine Angabe setzen.
- Training: Keine Minutenfelder; Historie zeigt 60 min.
