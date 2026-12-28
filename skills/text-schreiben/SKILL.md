---
name: text-schreiben
description: >-
  Schreibt und überarbeitet deutsche Content-Texte nach dem Scriptorium-Prozess: Entwurf nach
  Framework-Kern + projekteigenem Schreibprofil (docs/schreibprofil.md), danach PASS/FAIL-Review
  durch einen frischen text-reviewer-Agenten. Nutze dies, wenn ein Ratgeber-, Landing-, Blog- oder
  sonstiger Content-Text geschrieben, umgeschrieben oder überarbeitet werden soll, ebenso eine
  Kundengeschichte, Referenz, ein Reel-Skript, Über-uns-Text oder Vortrag — Stichworte
  "Text schreiben", "Artikel schreiben", "Seite texten", "Text überarbeiten".
---

# Text schreiben (Scriptorium)

Alle Regel-Dateien liegen in diesem Skill-Verzeichnis: `framework-kern.md`, `verbotsliste.md`,
`selfcheck-rubrik.md`, `profil-template.md`.

## Ablauf — Reihenfolge verpflichtend

1. **Profil laden.** Lies `docs/schreibprofil.md` im aktuellen Projekt (Fallback:
   `schreibprofil.md` im Projekt-Root). Fehlt beides: biete an, es aus `profil-template.md`
   anzulegen. Ohne Profil darf nur neutral geschrieben werden — mit explizitem Hinweis an den
   Nutzer, dass Rolle/Umfeld fehlen.
2. **Entwurf schreiben.** Regelbasis: `framework-kern.md` + `verbotsliste.md` + das Schreibprofil
   (Rolle, Zielgruppe, Umfeld, Zusatz-Verbote — gelten kumulativ). Bei Widerspruch gewinnt das
   Profil bei Rolle/Ton/Umfeld, der Kern bei Sprache/Struktur/Rhythmus. Schaltet das Profil die
   Erzählregel ein (Kern, „ERZÄHLENDE TEXTE“), bleibt die im Profil vorgegebene Gliederung erhalten.
3. **Review durch frischen Agenten.** Spawne den Plugin-Agenten `text-reviewer` und übergib ihm
   ausschließlich: (a) den fertigen Entwurf, (b) den Inhalt von `selfcheck-rubrik.md`, (c) das
   Schreibprofil, (d) bei eingeschalteter Erzählregel eine Belegliste: je Hindernis, Wendung und
   behauptetem Zusammenhang eine Zeile mit Fundstelle oder Auszug, aus dem sich die Folge
   nachvollziehbar ergibt. NICHT übergeben: Recherche-Notizen, frühere Fassungen,
   Entstehungskontext — frische Augen sind der Zweck. Der Reviewer urteilt PASS/FAIL je Kriterium; er schreibt nicht um.
4. **Befunde einarbeiten.** Jedes FAIL beheben (begründet, nicht mechanisch), dann erneut
   reviewen lassen. Maximal 2 Überarbeitungszyklen. Bleiben danach FAILs, den Text NICHT als
   fertig ausgeben, sondern die offenen Punkte transparent nennen.
5. **Ausgabe.** Finaler Text plus einzeiliges Review-Ergebnis (z. B. „Review: alle zutreffenden
   Kriterien PASS (5/5, E1 entfällt), 1 Überarbeitungszyklus"). Keine Auflistung aller Änderungen.

## Nicht verhandelbar

- Schritt 3 nie überspringen — auch nicht bei kurzen Texten oder „nur einer kleinen Änderung"
  an einem bestehenden Text (dann den geänderten Abschnitt reviewen lassen).
- Zahlen und Tatsachenbehauptungen nur mit Beleg aus dem Auftrag oder dem Projekt — nichts
  erfinden, keine ungeprüften Superlative (in DE: UWG-Risiko).
- Der Reviewer ist nie der Autor. Kein Selbst-Review im selben Kontext als Ersatz.
