# ☕ Dienstplan Gastro – Kammerer KG GB Renchtal West

Automatische **Monats-Dienstplanung** für Cafés, Bars und Restaurants – komplett auf Deutsch.
Der Plan wird mit einem Klick erstellt; Urlaub, Wunschfrei, Krankheit und Berufsschule werden dabei berücksichtigt.

## Funktionen

- **Automatischer Monatsplan** mit einem Klick – fair verteilt nach Soll-Stunden
- **Urlaub & Frei**: Urlaub, Wunschfrei, Krank, Berufsschule, Sonstiges – einzelne Tage oder Zeiträume
- **Regeln**: Mindestruhezeit (Standard 11 h → keine Frühschicht nach einer Spätschicht), max. Arbeitstage am Stück, max. Tage pro Woche je Mitarbeiter
- **Schichtwunsch** je Mitarbeiter (lieber Früh / lieber Spät)
- **Manuelle Änderungen**: Zelle antippen → Schicht ändern. Manuelle Einträge werden 📌 fixiert und bleiben beim Neu-Erstellen erhalten
- **„Nur Lücken füllen“** – z. B. nach einer Krankmeldung, ohne den restlichen Plan zu ändern
- **Prüfung**: unbesetzte Schichten, Ruhezeit-Verstöße, Einsatz trotz Urlaub usw. werden angezeigt
- **Besetzungsübersicht** (Ist/Bedarf) pro Schicht und Tag
- Bundesweite **Feiertage** werden markiert
- **Drucken** (A4 quer) und **Excel/CSV-Export**
- **Sicherung** als JSON herunterladen / laden
- Funktioniert auf Handy, Tablet und PC

## Voreinstellung (Kammerer KG GB Renchtal West)

| Kürzel | Schicht | Zeit | Personen/Tag |
|---|---|---|---|
| F Kb | Frühschicht Kaffeebar | 05:30 – 14:00 | 1 |
| S Kb | Spätschicht Kaffeebar | 14:00 – 22:30 | 1 |
| M Kb 8 | Mittelschicht Kaffeebar | 08:00 – 16:30 | nur manuell |
| M Kb 9 | Mittelschicht Kaffeebar | 09:00 – 17:30 | nur manuell |
| M Kü 10 | Mittelschicht Küche | 10:00 – 19:00 | 1 |
| R 9 | Reinigung | 08:00 – 17:00 | 1 |

Abwesenheiten: **Url** Urlaub · **uU** unbezahlter Urlaub · **-\*** Wunschfrei · **K** krank · **BS** Berufsschule · **Ost** Einsatz GB Ost · **-** frei.
Abweichende Zeiten für einzelne Tage (z. B. **17-22**) lassen sich direkt in der Zelle eintragen.

Gruppen wie auf dem Papierplan: **Stammpersonal**, **Reinigung**, **Aushilfen**, **von GB Ost**.
Aushilfen und Kräfte von GB Ost werden nur eingeplant, wenn das Stammpersonal nicht ausreicht.

Alles ist unter **„Schichten & Regeln“** und **„Mitarbeiter“** anpassbar (Zeiten, Pausen, Bedarf pro Wochentag, Qualifikationen).

## So funktioniert die Planung

1. Für jeden Tag werden zuerst die Schichten mit den wenigsten möglichen Mitarbeitern besetzt (z. B. Küche).
2. Infrage kommt nur, wer die Schicht arbeiten darf, nicht abwesend ist, an dem Tag noch nicht arbeitet,
   die Ruhezeit einhält und die Grenzen für Tage pro Woche / Tage am Stück nicht überschreitet.
3. Unter den Kandidaten bekommt die Person mit dem geringsten Anteil ihrer Soll-Stunden die Schicht
   (Schichtwunsch und möglichst wenige Früh/Spät-Wechsel fließen mit ein).
4. Was nicht besetzt werden kann, wird rot als „unbesetzt“ gemeldet.

Soll-Stunden im Monat = Wochenstunden ÷ 7 × Tage ohne Abwesenheit.

## Starten

```bash
npm install
npm run dev          # Entwicklung: http://localhost:5173
npm test             # Tests der Planungslogik
npm run build        # Produktion → dist/
npm run build:single # eine einzige HTML-Datei → dist-single/index.html (offline nutzbar)
```

### Online stellen (GitHub Pages)

Der Workflow `.github/workflows/deploy.yml` veröffentlicht die App bei jedem Push auf `main`.
Einmalig unter **Settings → Pages → Source: „GitHub Actions“** aktivieren.
(Bei privaten Repositories ist GitHub Pages nur mit einem kostenpflichtigen GitHub-Plan verfügbar.)

## Anmeldung

Beim ersten Öffnen legst du Benutzername und Passwort fest (mind. 8 Zeichen).
Das Passwort wird **nie im Klartext** gespeichert, nur als PBKDF2-Hash (SHA-256, 210 000 Runden) –
und steht deshalb auch nirgends im Quellcode. Nach 5 Fehlversuchen folgt eine Sperre von 30 Sekunden.
Passwort ändern: unter **„Daten“**. Passwort vergessen: Zugang neu einrichten (löscht die Daten auf diesem Gerät;
vorher eine Sicherung herunterladen).

> Wichtig: Ohne Server ist das ein Zugangsschutz für dieses Gerät/diesen Browser.
> Für echte Benutzerkonten mit Rollen (Chef / Mitarbeiter) siehe Roadmap.

## Datenspeicherung

Die Daten werden derzeit **lokal im Browser** gespeichert (localStorage). Für mehrere Geräte bitte die
Sicherung unter „Daten“ nutzen.

## Roadmap (SaaS)

- [x] Lokale Anmeldung mit Passwort
- [ ] Server-Benutzerkonten & mehrere Betriebe (z. B. Supabase / PostgreSQL)
- [ ] Mitarbeiter-Login: Urlaubs- und Wunschfrei-**Anträge** online stellen, Chef genehmigt
- [ ] Plan per Link / E-Mail / WhatsApp an das Team senden
- [ ] Feiertage nach Bundesland, Zuschläge (Sonntag/Feiertag/Nacht)
- [ ] Arbeitszeitkonto (Über-/Minusstunden monatsübergreifend)
- [ ] PDF-Export

## Technik

React 19 · TypeScript · Vite · Vitest – keine Server-Abhängigkeit.

## Lizenz

MIT
