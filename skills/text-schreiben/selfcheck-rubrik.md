# Self-Check-Rubrik — v1.1.0

> Festes Qualitäts-Gate. Ein frischer Reviewer-Agent (nicht der Autor) bewertet den Text gegen
> jedes Kriterium mit PASS/FAIL + kurzer Begründung; bei FAIL mit konkreter Fundstelle (Zitat).
> **Nur wenn ALLE Kriterien PASS sind, gilt der Text als fertig.** Bei FAIL: überarbeiten und
> erneut prüfen, maximal 2 Zyklen — danach verbleibende FAILs transparent an den Nutzer melden.
> Rubrik ist versioniert → Ergebnisse sind reproduzierbar.

## Kriterien (alle müssen PASS sein)

1. **VERBOTSWÖRTER** — Kein Wort aus der Verbotsliste (Plugin) und keinem Profil-Zusatz enthalten.
   Auch keine verbotene Eröffnung und kein verbotenes Zeichen — insbesondere kein Geviertstrich
   „—" im Text (auch nicht als „ — "-Einschub).

2. **SATZRHYTHMUS** — Nicht mehr als zwei gleich lange Sätze hintereinander; keine Abschnitte, in
   denen alle Sätze gleich lang sind. Variierte Absatzlängen, kein Block-für-Block-Gleichgewicht.

3. **STRUKTUR** — Keine symmetrische Drei-Abschnitt-Struktur (Intro + 3 gleiche Blöcke + Fazit).
   Keine Schlusspassage, die nur das Vorherige zusammenfasst.

4. **PFLICHT-ELEMENTE** — Suchintention in den ersten zwei Sätzen direkt beantwortet. Mindestens
   ein kontraintuitives Detail. Mindestens ein Ich-Perspektive-Anker mit konkreter
   Situationsbeschreibung (Rolle laut Schreibprofil).

5. **INHALT** — Keine Sätze ohne neue Information. Keine Pauschalaussagen außerhalb des
   Profil-Umfelds (z. B. ganz Deutschland statt des lokalen Fokus). Keine Superlative ohne Beleg.
   Ton und Rolle entsprechen dem Schreibprofil.

## Ausgabeformat des Reviewers

Je Kriterium eine Zeile: `PASS`/`FAIL` + 1–2 Sätze Begründung, bei FAIL mit wörtlicher Fundstelle.
Danach ein Gesamturteil (`FERTIG` nur bei 5× PASS). Der Reviewer schreibt den Text NICHT um —
er urteilt; die Überarbeitung macht der Autor.
