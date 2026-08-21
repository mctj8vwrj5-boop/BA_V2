# Literaturbibliothek — Übersicht

Literatur zu **Kapitel 3 des Exposés („Theoretische Verortung", Abschnitte 3.1–3.5)**.

In der Gliederung der Arbeit (Exposé, Abschnitt 7) wird daraus **Kapitel 2 „Theoretische
Grundlagen"** mit 14 Seiten. Kapitel 3 der *Arbeit* ist dagegen der
„Untersuchungsgegenstand" — dafür ist keine Theorieliteratur, sondern die
Dokumentenanalyse die Quelle.

**Rechercheschluss: 21. August 2026.** Für Abschnitt 3.5 ist dieses Datum in der Arbeit
auszuweisen, wie das Exposé es selbst verlangt.

---

## Aufbau

| Datei | Inhalt |
|---|---|
| `3-1_Implizites-Wissen.md` | Polanyi, SECI und Kritik, Wissensmanagement-Bausteine, Knowledge Elicitation |
| `3-2_Schluesselpersonenrisiko.md` | Wissensverlust, Wissensbewahrung, demografischer Wandel, Business Continuity |
| `3-3_Schatten-IT-Excel.md` | Schatten-IT, Business-managed IT, Spreadsheet-Error-Forschung |
| `3-4_Belieferungsplanung.md` | Automobillogistik, Teileversorgung, Materialbereitstellung, Milk Run, JIT/JIS |
| `3-5_LLM-qualitative-Forschung.md` | LLM-gestützte Kodierung, Halluzination, Transparenzstandards |
| `3-6_Methodik-Fallstudie.md` | Fallstudiendesign, Experteninterview, Gütekriterien (speist Kapitel 4 der Arbeit) |
| `literatur.bib` | alle Titel als BibTeX, Import in Citavi / Zotero / LaTeX |

Jeder Kerntitel ist einheitlich aufgebaut: **Kernaussage** (was der Text sagt), **Rolle in
der Arbeit** (wofür er gebraucht wird), **Zitierstelle** (wo er hingehört). Ergänzende
Titel stehen am Ende jeder Datei als reine Angaben ohne Kommentar.

---

## Güteklassen

Jeder Titel trägt eine Einstufung. Sie steht auch im BibTeX-Feld `keywords`.

| Klasse | Bedeutung | Verwendung |
|---|---|---|
| **A** | Peer-Review-Zeitschrift oder Standardmonografie | uneingeschränkt zitierfähig, trägt Argumente |
| **B** | Lehrbuch, Handbuch, Herausgeberband, Dissertation | zitierfähig, gut für Definitionen und Systematik |
| **C** | Preprint, Konferenz-Kurzbeitrag, Projektbericht | nur mit ausdrücklicher Kennzeichnung im Text |
| **N** | Norm, Praxisquelle | Beleg für betriebliche Praxis, nie Theoriefundament |

**Regel für die Arbeit:** Jede zentrale Behauptung braucht mindestens eine A- oder
B-Quelle. C-Quellen dürfen ergänzen, aber nie allein tragen. Das betrifft vor allem
Abschnitt 3.5, wo die aktuellste Literatur teilweise noch nicht begutachtet ist.

---

## Verwendete Suchbegriffe und ihre Ausbeute

Die Suchbegriffe stammen aus dem Exposé selbst. Spalte „Ausbeute" bewertet, ob der Begriff
zu wissenschaftlicher Literatur geführt hat.

| Strang | Suchbegriff aus dem Exposé | Ausbeute |
|---|---|---|
| 3.1 | tacit knowledge | sehr gut — Polanyi, Tsoukas, Nonaka/von Krogh |
| 3.1 | knowledge externalization / SECI model | sehr gut — inkl. Kritikstrang (Gourlay) |
| 3.1 | knowledge elicitation | sehr gut — Cooke, Hoffman, Klein |
| 3.1 | knowledge acquisition bottleneck | gut — Hoffman 1987 als Primärbeleg |
| 3.2 | key person risk | **schwach** — kein etablierter Forschungsbegriff, siehe unten |
| 3.2 | knowledge retention / knowledge loss | sehr gut — Massingham, Levallet/Chan, DeLong |
| 3.2 | expertise transfer | mittel — überlappt mit knowledge retention |
| 3.2 | Wissensbewahrung, demografischer Wandel | gut — KI_eeper-Band, ZfA-Beitrag |
| 3.3 | shadow IT | sehr gut — Zimmermann/Rentrop, Haag/Eckhardt, Kopper et al. |
| 3.3 | end-user computing | gut — überwiegend über die Spreadsheet-Literatur |
| 3.3 | spreadsheet errors | sehr gut — Panko, Powell et al., Hermans |
| 3.3 | Excel operational risk | mittel — kaum eigenständige Forschung, geht in Spreadsheet-Errors auf |
| 3.4 | Inbound-Logistik Automobilindustrie | gut — Klug, Göpfert et al., Boysen et al. |
| 3.4 | Materialbereitstellung Montage | gut — Klug, Kilic/Durmusoglu |
| 3.4 | Werksversorgung | **schwach** — nur Praxisquellen |
| 3.4 | Zeitfenstermanagement | **schwach** — nahezu ausschließlich Anbieterseiten |
| 3.4 | milk run | gut — Emde/Boysen, aber innerbetrieblich, nicht lagerübergreifend |
| 3.5 | LLM qualitative coding | sehr gut — Xiao et al., De Paoli, Dai et al. |
| 3.5 | GPT thematic analysis | sehr gut — De Paoli, Morgan |
| 3.5 | AI-assisted content analysis | gut — Tai et al., Kuckartz/Rädiker |
| 3.5 | human-in-the-loop qualitative research | gut — Dai et al., Jones |

---

## Recherchelücken

**1. „Key person risk" ist kein Forschungsbegriff.** Der Begriff existiert in der
Versicherungs- und Finanzierungspraxis (Key-Person-Versicherung), nicht als eigenständiges
Konstrukt der Managementforschung. Die Arbeit sollte ihn als *Praxisbegriff einführen* und
theoretisch über zwei etablierte Stränge fundieren: **knowledge loss / knowledge
retention** (Massingham, Levallet/Chan, DeLong) und **Business Impact Analyse** nach
ISO 22301, in der Personenabhängigkeit als Ressourcenengpass geführt wird. Damit steht der
Begriff auf tragfähigem Grund, statt nur behauptet zu werden.

**2. Strang 3.4 ist der schwächste.** „Zeitfenstermanagement" und „Werksversorgung" führen
fast ausschließlich zu Anbieter- und Beratungsseiten. Empfehlung: 3.4 auf **Klug (2018)**
für die Fachsystematik und **Boysen et al. (2015)** für die wissenschaftliche Verankerung
stützen und Zeitfenstermanagement als betriebliche Randbedingung beschreiben, nicht als
Forschungsgegenstand. Wer dort nachrecherchieren will, sollte es unter *dock scheduling*
oder *truck appointment scheduling* versuchen — dort gibt es Literatur, allerdings hafen-
und lagerbezogen.

**3. Es fehlt Literatur zum Fall „Artefakt als Wissensquelle".** Die Kombination
„Interview **plus** gewachsenes Software-Artefakt als zwei Erhebungswege" ist in der
qualitativen Methodenliteratur kaum behandelt. Der nächstliegende Anschluss kommt aus der
Software-Engineering-Ecke: **Hermans et al. (2012, 2015)** zur systematischen Analyse von
Tabellenkalkulationen. Das ist ungewöhnlich für eine BWL-Arbeit, aber genau deshalb ein
eigenständiger Beitrag — und es macht die Dokumentenanalyse in Abschnitt 4.2a methodisch
belegbar, statt sie als „Formeln durchsehen" zu beschreiben.

**4. Die Forschungslücke im Exposé ist in ihrer jetzigen Form nicht mehr haltbar.**
Der Satz „Die Verbindung beider Stränge … ist bislang kaum untersucht" (Exposé,
Abschnitt 1) wird durch drei Funde relativiert:

- **Ottersböck/Dander/Stowasser (Hrsg.) (2025):** *Wissensmanagement mit Künstlicher
  Intelligenz* — Springer, Open Access, Ergebnisband des BMBF-Projekts KI_eeper;
- **Ottersböck et al. (2024):** „Babyboomer weg, Wissen weg" in der *Zeitschrift für
  Arbeitswissenschaft*;
- **HAC-SECI-Kapitel (2024):** SECI-Modell explizit mit LLM-gestützter Externalisierung
  verbunden.

Das schadet der Arbeit nicht — es verlangt eine schärfere Formulierung. Tragfähig bleibt
die Lücke, wenn sie auf drei Merkmale zugespitzt wird, die keiner dieser Funde zugleich
aufweist:

1. Ein **gewachsenes Software-Artefakt** als zweite Wissensquelle neben dem Interview.
2. Ein **validiertes** Regelwerk mit **Quellenrückführung je einzelner Regel**.
3. **Bewertung durch die Wissensträger selbst**, mit Quotenbildung über die Regelzahl.

Die genannten Arbeiten adressieren jeweils nur Teilmengen davon. Formulierungsvorschlag
für Abschnitt 1 des Exposés: nicht „kaum untersucht", sondern „bislang nicht am Fall eines
gewachsenen Planungsartefakts und nicht mit regelweiser Validierung durch die
Wissensträger untersucht".

---

## Prüfstatus der Angaben

Verifiziert per Recherche am 21.08.2026. **`link.springer.com`, `api.crossref.org` und
`arxiv.org` sind aus der Arbeitsumgebung heraus gesperrt** (Egress-Policy, HTTP 403), eine
maschinelle DOI-Auflösung war daher nicht möglich. Alle Angaben stammen aus Suchtreffern,
Verlags- und Repositorienseiten.

Titel mit unvollständiger oder ungeprüfter Angabe sind in den Kapiteldateien mit
**⚠ Angabe prüfen** markiert und tragen im BibTeX das Schlagwort `pruefen`. Vor der ersten
Zitation im Fließtext ist die Angabe an der Primärquelle zu prüfen und die Markierung zu
entfernen.

Vollständige Liste der offenen Punkte:

| # | Offener Punkt | Strang |
|---|---|---|
| 1 | Kapitelautor:innen und Seitenzahlen aller fünf herangezogenen Kapitel des KI_eeper-Bandes | 3.2 |
| 2 | Vollständige Autor:innenliste, Band, Heft und Seiten von Ottersböck u. a. 2024 | 3.2 |
| 3 | Seitenangabe des Kapitels Wuscher/Voigt/Fischer 2016 | 3.2 |
| 4 | Endseiten der beiden Galan-Reviews 2023 | 3.2 |
| 5 | DOI von Massingham 2018 | 3.2 |
| 6 | Jahresangabe Spörrer (Erstausgabe 2014 KWV, Springer-Ausgabe 2018) | 3.2 |
| 7 | Reihe, Band und Seiten von Kopper et al. 2019 | 3.3 |
| 8 | Seitenangabe Powell et al. 2009 | 3.3 |
| 9 | Erscheinungsjahr und Herausgeberreihenfolge des *Handbuch Logistik* | 3.4 |
| 10 | Heftnummer von Wagner/Silveira-Camargos 2012 (Angaben schwanken zwischen Heft 1 und 2) | 3.4 |
| 11 | Artikelnummer und DOI von De Paoli 2024b in FQS | 3.5 |
| 12 | Seitenangabe Dai et al. 2023 | 3.5 |
| 13 | Vornamen der Autoren des HAC-SECI-Kapitels (Matsumoto u. a. 2024) | 3.5 |
| 14 | Seitenangabe Tsoukas 2003 und Shadbolt/Smart 2015 | 3.1 |

Es sind ausschließlich Detailangaben offen — Seitenzahlen, Heftnummern, einzelne
Vornamen. Autor:innen, Titel, Jahr, Verlag und DOI sind bei allen Kerntiteln
verifiziert.

---

## Lesereihenfolge

Für Woche 2–3 des Zeitplans, wenn die Interviewtermine noch ausstehen:

1. **Zuerst, weil sie das Erstprüfergespräch vorbereiten:** Flyvbjerg (2006) zur
   Einzelfallstudie und Kuckartz/Rädiker (2024, Kap. zu KI) zur methodischen Akzeptanz von
   Sprachmodellen. Beide beantworten offene Punkte aus Abschnitt 10 des Exposés.
2. **Dann der theoretische Kern:** Nonaka (1994), Nonaka/von Krogh (2009), Gourlay (2006).
3. **Dann das Feld:** Klug (2018), Kapitel zur Materialbereitstellung.
4. **Dann der Methodenteil:** De Paoli (2024), Xiao et al. (2023), Huang et al. (2025).
5. **Vor der Dokumentenanalyse:** Hermans et al. (2012) und Zimmermann (2018) — beide
   liefern konkrete Erhebungsraster für das Alt-Werkzeug.

**Vor der Endfassung des Exposés zu lesen:** der KI_eeper-Band und das HAC-SECI-Kapitel.
Beide betreffen die Formulierung der Forschungslücke unmittelbar (siehe Lücke 4).
