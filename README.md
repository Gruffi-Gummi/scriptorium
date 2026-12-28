# scriptorium

Deutsches Text-Handwerk als Claude-Code-Plugin — portabel über Projekte hinweg.

**Idee:** Das Plugin liefert den generischen Kern (Satzrhythmus, Verbotsliste, Struktur- und
E-E-A-T/AEO-Regeln, Self-Check-Rubrik) und den Prozess (Entwurf → frischer Reviewer-Agent →
Überarbeitung). Jedes Projekt liefert nur eine kleine Profil-Datei mit Rolle, Zielgruppe und
Umfeld.

## Aufbau

```
skills/text-schreiben/
├── SKILL.md              # Prozess-Steuerung (Profil laden → schreiben → Review → Ausgabe)
├── framework-kern.md     # generische Schreibregeln (Inhalt, Sprache, Rhythmus, SEO/AEO)
├── verbotsliste.md       # Wörter, Eröffnungen, Strukturmuster — versioniert
├── selfcheck-rubrik.md   # PASS/FAIL-Gate für den Reviewer — versioniert
└── profil-template.md    # Vorlage für docs/schreibprofil.md im Zielprojekt
agents/
└── text-reviewer.md      # frischer Prüf-Agent (urteilt, schreibt nicht um)
```

## Installation

Von GitHub (empfohlen für alle außer dem Maintainer):

```bash
claude plugin marketplace add Gruffi-Gummi/scriptorium
claude plugin install scriptorium@rk-plugins
```

Aus dem lokalen Checkout (zum Entwickeln am Plugin selbst):

```bash
claude plugin marketplace add ~/Documents/Dev-Projects/scriptorium
claude plugin install scriptorium@rk-plugins
```

## Projekt anbinden

Im Zielprojekt `docs/schreibprofil.md` anlegen (Vorlage: `skills/text-schreiben/profil-template.md`).
Ohne Profil schreibt das Skill nur neutral und weist darauf hin.

## Versionierung

`verbotsliste.md` und `selfcheck-rubrik.md` tragen eigene Versionsnummern (Muster: v1.0.0),
damit Review-Ergebnisse reproduzierbar bleiben. Änderungen am Kern = Version hochziehen + Commit.
Zusätzlich die Plugin-Version in `.claude-plugin/plugin.json` erhöhen, damit installierte Kopien
die Änderung beim Aktualisieren übernehmen.
