# Self-Check-Rubrik — v1.2.0

> Festes Qualitäts-Gate. Ein frischer Reviewer-Agent (nicht der Autor) bewertet den Text gegen
> jedes Kriterium mit PASS/FAIL + kurzer Begründung; bei FAIL mit konkreter Fundstelle (Zitat).
> **Nur wenn alle zutreffenden Kriterien PASS sind, gilt der Text als fertig.** Bei FAIL: überarbeiten und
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
   Situationsbeschreibung (Rolle laut Schreibprofil). Persönliche Erfahrungen müssen belegt sein.
   Fehlt eine belegte Erfahrung, gilt die Ersatzregel des Schreibprofils. Gibt es keine
   Ersatzregel, melde den fehlenden Beleg als FAIL. Erfinde keine Situation.

5. **INHALT** — Keine Sätze ohne neue Information. Keine Pauschalaussagen außerhalb des
   Profil-Umfelds (z. B. ganz Deutschland statt des lokalen Fokus). Keine Superlative ohne Beleg.
   Ton und Rolle entsprechen dem Schreibprofil.

## Bedingtes Kriterium

**E1 · ERZÄHLBOGEN**

Gilt für die Textteile, für die das Schreibprofil die Erzählregel einschaltet.

- **PASS:** Jeder Übergang zwischen Handlungsschritten ergibt sich aus einem Hindernis, einer
  Wendung oder einer Folge. Die Belegliste stützt die geschilderten Hindernisse, Wendungen und
  Zusammenhänge.
- **FAIL:** Handlungsschritte sind nur zeitlich aneinandergereiht, die Belegliste fehlt oder sie
  stützt eine behauptete Wendung, ein Hindernis oder einen Zusammenhang nicht. Zitiere die
  betroffene Textstelle. Fehlt die gesamte Belegliste, benenne diesen Mangel.
- **ENTFÄLLT:** Das Profil schaltet die Regel für diesen Text nicht ein. Begründe das kurz.

## Ausgabeformat des Reviewers

Je Kriterium eine Zeile: `PASS`/`FAIL` + 1–2 Sätze Begründung, bei FAIL mit wörtlicher Fundstelle.
Beim bedingten Kriterium ist zusätzlich `ENTFÄLLT` mit kurzer Begründung zulässig.
Danach ein Gesamturteil (`FERTIG` nur, wenn alle zutreffenden Kriterien PASS sind; ENTFÄLLT zählt
weder als PASS noch als FAIL). Der Reviewer schreibt den Text NICHT um —
er urteilt; die Überarbeitung macht der Autor.
