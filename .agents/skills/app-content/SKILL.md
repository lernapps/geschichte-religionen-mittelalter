---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

## Curriculum

Fach Geschichte, Strang `geschichte/mittelalter` der Lernlandkarte (`map/geschichte.yaml` in lernapps/apps). Orientierung sind
die Lehrpläne HE, BY und NW, wie in `.vibe/research-geschichte.md` von lernapps/apps zusammengefasst; sie sind
Orientierung, nicht Pflicht. In Titeln und Texten steht keine Klassenstufe, weil die Themen je Bundesland in
verschiedenen Jahren unterrichtet werden. Der Explainer folgt der Lernlandkarte, nicht einem Schulbuch.

## Competencies

Alle Ids stehen in der Lernlandkarte. Eine Seite nennt `competencies` (kurz, ohne Fach); Wiederholung `recap`.

Kapitel `drei-religionen` (Drei Religionen am Mittelmeer):
- `recap`: `geschichte/voelkerwanderung`, `geschichte/christen-im-roemischen-reich` (`das-brauchst-du.yaml`).
- `islam-ausbreitung`: `mohammed-und-der-islam.yaml` (Übungen `sure112-deutung`, `koran-was`, `saeulen`, `hidschra-grund`, `mohammed-gottes-sohn`), `ausbreitung.yaml`.
- `drei-religionen`: `judentum-christentum-islam.yaml`, `synagoge-kirche-moschee.yaml` (Gegenwartsbezug: Gotteshäuser in der Stadt).
- `dreiteilung-mittelmeerwelt`: `dreiteilung.yaml` mit Leitfrage und Urteil (`urteil-belege`, `urteil-art`).

Kapitel `glaube-kreuzzuege` (Glaube, Kreuzzüge und Begegnung):
- `glaube-im-mittelalter`: `glaube-und-kirche.yaml`.
- `kreuzzuege`: `kreuzzuege-ursachen-verlauf.yaml`, `jerusalem-1099-christlich-muslimisch.yaml`, `jerusalem-1099-juedisch-byzantinisch.yaml`, `kreuzzuege-folgen.yaml`.
- `kulturkontakt`: `kulturkontakt.yaml` (Gegenwartsbezug: Wörter aus dem Arabischen).
- `konstantinopel-1453`: `konstantinopel-1453.yaml` mit Urteil (`urteil2-belege`, `urteil2-art`).

## Content structure

Jede Seite: Abschnitt `einstieg` (Ziel, Leitfrage, erste Darstellung: Zeitstrahl, Karte, Bild oder Tabelle), Inhaltsabschnitte,
Abschnitt `uebung` mit mindestens vier Übungen in verschiedenen Arten. Das erste Kapitel beginnt (nach der Wiederholung) mit
der `ZeitstrahlAnzeige` und der Leitfrage; die Seite `dreiteilung` und `konstantinopel-1453` enden mit dem Abschnitt
`urteil` („Zurück zur Leitfrage“): `multiple-choice` für Belege, `single-choice` für die Urteilsart. Jede Quelle ist ein
`quote` mit Herkunft; direkt danach das Quellenkärtchen (`table`, Kopf Frage/Antwort, Zeilen Was? Wer? Wann? Für wen?
Warum? Überrest oder Tradition?). Alle Texte sind `{ de, en }`.

## Terminology

Du-Form, einfache Sprache nach Wolf Schneider; Verständlichkeit und Konsistenz gehen vor Kürze. Zusammenhänge
ausschreiben (weil, deshalb, trotzdem) und die Motive der Beteiligten zeigen, ein Gedanke je Absatz, vor Tabelle, Karte und
Schaubild ein Satz, welche Frage sie beantworten. „Darstellung“ nur neben einer Quelle. Motive der Täter von Gewalt sachlich,
nie verständnisvoll, Opfer zuerst. Keine internen Notizen („ungeprüft“) im Kindertext. Jede Religion in ihren eigenen Worten: „Muslime glauben“, „nach dem Glauben der Muslime“, keine
Wertung einer Religion. „Kreuzzug“, „Kreuzfahrer“ (nicht „Befreier“ oder „Eroberer“ als Wertung), „lateinisches Europa“,
„Byzanz“ (Oströmisches Reich). Jahreszahlen „753 v. Chr.“, „800“, „um 1450“. Fachwörter beim ersten Vorkommen auf jeder Seite
erklärt; ein Glossarbegriff (`definition`) steht nur einmal in der App. `ordering`: keine Zahl in den Optionen.

## Exercise patterns

Verwendet werden `single-choice`, `multiple-choice`, `true-false`, `number` (Jahresabstände, mit `mistakes`), `ordering`
(Abläufe ohne Zahl), `matching` (Quelle und Sicht, Wort und Herkunft, Stimmen) und Übungen zu einem Bild
(`foto-1`, `foto-2` in `synagoge-kirche-moschee.yaml`, `wege-unterschied` in `kreuzzuege-ursachen-verlauf.yaml`). Beispiel für
Quellenvergleich: `quelle-sicht` in `jerusalem-1099-christlich-muslimisch.yaml`.

`open-task` (offene Aufgabe mit Musterantwort, „Beschreibe in eigenen Worten, wie die Lage … war und was die Menschen dazu
brachte, …“) steht dort, wo Gruppen mit eigenen Interessen handeln: `mekka-streit` in `mohammed-und-der-islam.yaml`,
`eroberte-staedte` in `dreiteilung.yaml`, je eine in `kreuzzuege-ursachen-verlauf.yaml` und `konstantinopel-1453.yaml`.

## Figures

- `ZeitstrahlAnzeige` (G-01) und `KarteAnzeige` (G-02), kopiert aus dem Branch `vorgaben`; Herkunft im Dateikopf. Daten in
  `src/data/`: `mittelmeer-grundkarte.yaml` (Natural Earth, gemeinfrei), `mittelalter-gebiete.yaml`, `mittelalter-orte.yaml`.
- Karte in drei Farben: `Lateinisches Europa` (Muster 2), `Byzanz` (4), `Islamische Welt` (3); Stände `s600`, `s632`, `s650`,
  `s750`, `s1100`, `s1453`. Gebiete sind stark vereinfachte Eigenzeichnungen nach Fachliteratur (Längen/Breiten), keine
  Atlaskopien. Unveränderte Gebiete teilen die Id (`lat600`, `byz600`), damit nur Neues dick umrandet wird.
- Original-Fotos statt Nachzeichnungen (Nachtrag 4), Nachweis je `figure` mit `source`, `author`, `licence`: `synagoge-worms-innen.jpg`,
  `speyerer-dom-aussen.jpg`, `cordoba-mihrab.jpg` (Seite `synagoge-kirche-moschee`, Übungen `foto-1`, `foto-2`), `hagia-sophia-aussen.jpg`,
  `blauer-koran-kufisch.jpg`, `kairoer-geniza-brief.jpg` (Brief aus dem frühen 13. Jahrhundert, nicht von 1099; die Bildunterschrift sagt das).
  Lieferung der Bilder-Session aus `vorgaben` → `bilder/geschichte-religionen-mittelalter/` mit `nachweis.yaml`.
- Eigene SVG nur für Karten: `images/kreuzzug-wege.svg` (CC0-1.0, ohne Text im Bild; Beschriftung als `labelled-figure`-Labels).

## Components

Eine Komponente wird auf der Seite ihrer ersten Nutzung erklärt (was man sieht, was man bedienen kann). Spätere Seiten
nennen nur die Aufgabe. Jede Seite zeigt nur Gebiete, Orte und Begriffe, die sie braucht oder erklärt; bei einem
Ausschnitt nichts, was außerhalb liegt. Eine Übung zielt nur auf einen Fehler, den die Seite (oder eine frühere) erklärt hat.

| Name | Einführung | Bedienung | Begriffe | Beschriftungen |
|---|---|---|---|---|
| `ZeitstrahlAnzeige` | `mohammed-und-der-islam` | nur ansehen | „Zeitstrahl“ (nicht „Zeitleiste“), „Ausschnitt“ | „Maßstab: großer Zeitstrahl“, „Eingetragen:“, „Davor schon eingetragen:“ (zeitlich geordnet) |
| `KarteAnzeige` | `ausbreitung` | Knöpfe wählen den Stand (auch Pfeiltasten) | „Karte“, „Stand“, „Gebiete“, „Orte“; dicker Rand = neu oder verändert | „neu oder verändert seit dem Stand davor“; Name „Karte der Mittelmeerwelt. Die Grenzen sind grob geschätzt.“; Stände „Um 750“ |
| `labelled-figure` Wege | `kreuzzuege-ursachen-verlauf` | festes Bild, keine Knöpfe | „durchgezogen“, „gestrichelt“ | Buchstaben A–E mit Liste darunter |

## Sources

Lernlandkarte Geschichte; Natural Earth (Küsten). Alte Quellen sind gemeinfrei, aber in eigener Übersetzung oder Nacherzählung
und als solche gekennzeichnet: Koran Sure 112; Dtn 6; Mt 22; Apostolisches Glaubensbekenntnis; Fulcher von Chartres;
Raimund von Aguilers; Ibn al-Athir; Geniza-Briefe; Anna Komnena. Fachlich geprüft von einem Prüfer, Funde stehen im PR.
Nicht verwendet: Schulbuch- und Atlasseiten, gezeichnete Gebäude oder Personen.

## Adding a chapter or round

1. Kompetenz in `map/geschichte.yaml` suchen (nicht ändern); Voraussetzungen prüfen (`requires`).
2. Datei in `src/<kapitel>/`, Seite in `pages` der `chapter.yaml`, Kapitel in `chapters` der `app.yaml`.
3. Mit Einstieg, Inhalt, `uebung` (vier Arten), Quellen mit Kärtchen bauen.
4. Karte: neuen Stand in den `staende` der Seite, Gebiete in `src/data/mittelalter-gebiete.yaml`.
5. `npx vp check --fix`, `npx vp build`, `npx --no -- lernapps check`, Screenshots ansehen, committen.

## Rules learned from mistakes

- Jahr einer Quelle (`origin.year`) muss in jeder Sprache stehen (`{ de, en }`), sonst bricht der Build.
- Eine Tabelle mit drei Spalten scrollt auf dem Telefon: zwei Spalten, längere Zellen.
- Gebiete einer Karte mit gleicher Gestalt in mehreren Ständen teilen eine Id, sonst zeigt die Karte sie als neu.
