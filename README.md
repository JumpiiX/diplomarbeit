# PIMFLOW

**Where Product Information Management meets artificial intelligence Flow.**

**TBZ Höhere Fachschule für Technik Zürich**
**Diplomand:** David Unterguggenberger | **Klasse:** ITCNE24 · dipl. Informatiker HF, Cloud-native Engineer
**Zeitraum:** September – Dezember 2026
**Firmenexperte:** Andrej Birka (CTO, Ambit IQ) | **Schulexperte:** Corrado Parisi (TBZ)

---

> **Ein Wort zum Schreibstil**
>
> Corrado hat mir vor zwei Arbeiten einen Hinweis gegeben, den ich seither befolge: keine grossen Textblöcke. Eine Doku voller Textwände liest niemand gern.
>
> Was ich diesmal zusätzlich mitnehme, ist der zweite wiederkehrende Punkt aus beiden Rückmeldungen: Worte wie „funktional" oder „stabil" sind keine Nachweise. Wo in dieser Arbeit eine Aussage über Qualität steht, steht eine Zahl daneben und dazu, wie sie entstanden ist.

---

## Wichtige Links

- **Testdatensatz:** [demo/test.pdf](demo/test.pdf), das mit dem Kunden vereinbarte Test-PDF
- **Product Backlog:** Linear, Team *Diplomarbeit*, alle 33 Tickets über drei Sprints mit Akzeptanzkriterien
- **Issue-Tracking:** Linear, Team *Diplomarbeit*, Tickets `TBZ-2` bis `TBZ-34`
- **Quellcode:** Backend und Frontend liegen in privaten Repositories des Kundenprojekts. Aus Vertraulichkeitsgründen besteht während der Projektlaufzeit kein Zugriff; der vollständige Quellcode wird den Experten mit der Abgabe als ZIP-Archiv übergeben (siehe [Zugang zum Quellcode](#zugang-zum-quellcode)).

---

## Inhaltsverzeichnis

**Projekt-Übersicht**
- [Management Summary](#management-summary) mit [ehrenwörtlicher Erklärung](#ehrenwörtliche-erklärung)
- [Einführung](#einführung)
- [Problemstellung](#problemstellung)
- [Projektziele](#projektziele)
- [Abgrenzung](#abgrenzung)
- [Architektur](#architektur)
- [Tech-Stack und Technologieentscheide](#tech-stack-und-technologieentscheide)

**Projektmanagement**
- [Theoretische Grundlagen](#theoretische-grundlagen)
- [Sprints und Meilensteine](#sprints-und-meilensteine)
- [Abweichung von der Projektbeschreibung](#abweichung-von-der-projektbeschreibung)
- [Risikomanagement](#risikomanagement-1)
- [SWOT-Analyse](#swot-analyse)
- [Definition of Done](#definition-of-done-1)
- [Arbeitsweise mit Linear](#arbeitsweise-mit-linear)
- [Kommunikation mit den Experten](#kommunikation-mit-den-experten)
- [Projektjournal](#projektjournal)
- [Abdeckung des Bewertungsrasters](#abdeckung-des-bewertungsrasters)

**Sprint 1: Fundament und Extraktion**
- [Sprint 1 Planung](#sprint-1-planung)
- [Sprint 1 Durchführung](#sprint-1-durchführung)
- [Sprint 1 Testing](#sprint-1-testing)
- [Sprint 1 Review](#sprint-1-review)
- [Zwischenpräsentation 1](#zwischenpräsentation-1)
- [Sprint 1 Retrospektive](#sprint-1-retrospektive)
- [Sprint 1 Fazit](#sprint-1-fazit)

**Sprint 2: Qualität, Bilder und Shop**
- [Sprint 2 Planung](#sprint-2-planung)
- [Sprint 2 Durchführung](#sprint-2-durchführung)
- [Sprint 2 Testing](#sprint-2-testing)
- [Sprint 2 Review](#sprint-2-review)
- [Zwischenpräsentation 2](#zwischenpräsentation-2)
- [Sprint 2 Retrospektive](#sprint-2-retrospektive)
- [Sprint 2 Fazit](#sprint-2-fazit)

**Sprint 3: PIMFLOW Oberfläche**
- [Sprint 3 Planung](#sprint-3-planung)
- [Sprint 3 Durchführung](#sprint-3-durchführung)
- [Sprint 3 Testing](#sprint-3-testing)
- [Sprint 3 Review](#sprint-3-review)
- [Zwischenpräsentation 3](#zwischenpräsentation-3)
- [Sprint 3 Retrospektive](#sprint-3-retrospektive)
- [Sprint 3 Fazit](#sprint-3-fazit)

**Abschluss**
- [Wirtschaftlichkeitsbetrachtung](#wirtschaftlichkeitsbetrachtung)
- [Inbetriebnahme](#inbetriebnahme)
- [Fazit](#fazit)
- [Reflexion](#reflexion)

**Anhang**
- [Quellen und Glossar](#anhang--quellen-und-glossar)

---

## Management Summary

### Stammdaten

| | |
|---|---|
| Diplomand | David Unterguggenberger |
| Klasse | ITCNE24, dipl. Informatiker HF, Cloud-native Engineer |
| Schulexperte | Corrado Parisi, TBZ |
| Firmenexperte | Andrej Birka, CTO Ambit IQ |
| Firma | Ambit IQ |
| Projekttitel | PIMFLOW: KI-gestütztes Produkt-Onboarding mit nachweisbarer Herkunft |

### Ausgangslage und Problemstellung

Im Schweizer Retail werden Produktstammdaten bis heute überwiegend von Hand erfasst. Lieferanten schicken Datenblätter und Kataloge als PDF, Mitarbeitende tippen Produktname, EAN, Gewicht und Masse Feld für Feld ab. Bei grossen Händlern ist das keine Nebentätigkeit, sondern eine eigene Abteilung.

Der Aufwand wächst mit dem Sortiment, die Fehlerquote bleibt, und die investierte Zeit erzeugt keinen Wert über die reine Übertragung hinaus. Ein Sprachmodell kann solche Dokumente lesen, bringt aber ein neues Problem mit: Es kann etwas behaupten, das nicht dasteht. Die eigentliche Aufgabe ist deshalb nicht die Extraktion, sondern deren Überprüfbarkeit.

### Zielsetzung

| # | Ziel | Messbar woran |
|---|---|---|
| 1 | KI-gestützte Dokumentenextraktion | Correctness von mindestens 99 % am definierten Testdatensatz |
| 2 | Nachweis der Fundstelle | Zu jedem Wert Seite und Rechteck im Dokument |
| 3 | Produktbild-Recherche | Bild ausschliesslich von der offiziellen Herstellerseite, mit Quellenangabe |
| 4 | Human-in-the-Loop Review | Jedes Attribut korrigierbar, jede Freigabe protokolliert |
| 5 | Shopify-Integration | Freigegebenes Produkt inklusive Bild im Shop angelegt |

### Projektumfang

**In-Scope:** Lieferantendokumente im PDF-Format auslesen, die Fundstelle jedes Werts im Dokument nachweisen, Produktbilder auf Herstellerseiten suchen, Prüfung und Freigabe durch einen Fachanwender mit vollständigem Protokoll, Übertragung freigegebener Produkte nach Shopify, Weboberfläche für den gesamten Ablauf, Messung der Extraktionsgüte gegen hinterlegte Sollwerte.

**Out-of-Scope:** Authentifizierung und Rollenverwaltung, ersetzt durch eine namentliche Erfassung an derselben Stelle im Request. Mandantenfähigkeit, da ein Kunde. Ein Rückkanal aus Shopify, denn der Stammdatenspeicher ist die Quelle und der Shop ein Ziel. Andere Dokumentformate als PDF: Word, Excel und Scans sind als Ausbaustufe untersucht, aber nicht umgesetzt.

### Vorgehen und Methodik

Scrum mit drei Sprints à vier Wochen, abgebildet als Cycles in Linear mit Burndown und Velocity je Sprint. Die drei Zwischenpräsentationen dienten als Sprint Reviews mit beiden Experten.

Technisch: Rust mit axum und PostgreSQL im Backend, React mit TypeScript im Frontend, Clean Architecture mit nach innen zeigenden Abhängigkeiten. Die Extraktion läuft als Pipeline mit festen Schritten statt als Agentenschleife; nur der erste Schritt ruft ein Sprachmodell, alles Weitere sind Regeln. Die Vermessung der Fundstellen übernimmt pdfium, dieselbe Bibliothek, die Chrome verwendet. Gemessen wird gegen einen mit dem Kunden vereinbarten Testdatensatz, dessen Sollwerte von Hand abgelesen wurden.

### Zentrale Ergebnisse

- **Die Extraktion ist belegt statt behauptet.** Am Testdatensatz wurden 66 von 66 erwarteten Attributwerten korrekt erkannt, also 100 % bei einem Zielwert von 99 %. Kein Wert wurde erfunden. Zu 96,97 % der Werte liess sich die Fundstelle im Dokument nachweisen; die beiden Ausnahmen sind genau die zwei Felder, die im Dokument nicht vorkommen und korrekt als fehlend gemeldet wurden.
- **Der Weg vom PDF bis in den Shop ist geschlossen.** Zu jedem erkannten Produkt wird ein Bild auf der Seite des Herstellers gesucht, und nur dort: 6 von 6 Produkten am Testdatensatz. Ein geprüfter Vorschlag wird namentlich freigegeben und steht mitsamt Bild im Shopify-Shop.
- **Die Oberfläche macht die Belege sichtbar.** Wer über ein Feld fährt, sieht die Stelle im Dokument hervorgehoben, aus der der Wert stammt. Alle 33 Tickets über drei Sprints sind abgeschlossen, 351 Tests laufen grün.

### Nutzen für die Organisation

Die manuelle Erfassung eines Produkts dauert beim Kunden sieben Minuten (P50), die Prüfung eines vorbefüllten Vorschlags eine halbe. Das sind rund 93 Prozent weniger Personalzeit, bei Lesekosten von etwa zwei Rappen je Dokument. Aus 23 Arbeitsstunden für einen Katalog mit 200 Produkten werden knapp zwei.

Wichtiger als die Zahl ist die Verschiebung dahinter: Der Aufwand skaliert mit den Dokumenten statt mit dem Personal, und die verbleibende Zeit ist Fachleistung. Prüfen und entscheiden bleibt beim Menschen, das Abtippen entfällt. Die vollständige Rechnung samt Annahmen steht in der [Wirtschaftlichkeitsbetrachtung](#wirtschaftlichkeitsbetrachtung).

### Herausforderungen und Learnings

Die grösste Herausforderung war die Bildsuche. Der erste Ansatz fand nur 3 von 7 Artikeln, und der Fehler lag nicht im Modell, sondern im Zugang: Ein Suchtreffer kennt die Wörter einer Seite, aber fast nie die Adresse des Bildes darauf. Erst das Abrufen der gefundenen Seite brachte 6 von 7. Daraus wurde ein Grundsatz: vor dem besseren Modell den besseren Zugang prüfen.

Das wichtigste Learning kam aus einem eigenen Fehler. Bei der Optimierung der Extraktion habe ich Benchmarks gebaut, Fehler gezählt und dort verbessert, wo die meisten auftraten. Was in dieser Auswertung fehlte, waren die Durchläufe, die gar keine Antwort zurückgebracht hatten: still gescheitert, ohne Eintrag. Genau dort hätte ich zuerst ansetzen müssen. Die Lehre steckt heute im System: Was fehlt, wird sichtbar gemacht statt übergangen. Ein Wert ohne Fundstelle wird zum Befund, und kein eindeutiges Bild heisst kein Bild.

### Schlussfolgerung

Alle fünf Projektziele sind erreicht, jedes an einer nachprüfbaren Zahl festgemacht statt an einer Aussage über Qualität. PIMFLOW ist kein Prototyp, der etwas andeutet: Ein Lieferantendokument geht hinein, geprüfte Produkte mit Bild kommen im Shop heraus, und jeder einzelne Wert zeigt auf die Stelle, aus der er stammt.

Der Satz, der die Architektur trägt, hat alle drei Sprints unverändert überstanden: **Das System schlägt vor, der Mensch entscheidet.** Nichts erreicht den Stammdatenspeicher ohne ausdrückliche Freigabe einer namentlich erfassten Person. Das ist zugleich die Antwort auf die Schwäche jedes Sprachmodells: Es kann sich irren, und deshalb darf es nicht das letzte Wort haben.

### Empfehlungen und nächste Schritte

1. **Breitere Messung.** Sollwerte für weitere Dokumenttypen erfassen, damit aus einer Messung eine Messreihe wird. Das prüft die eigene Aussage, statt sie zu vergrössern.
2. **Verbrauchsdaten der Bildsuche speichern**, wie es für die Extraktion bereits geschieht. Dann wird aus der heutigen Kostenobergrenze ein Messwert.
3. **Authentifizierung einführen.** Die namentliche Erfassung belegt bereits die Stelle im Request, an der später eine geprüfte Identität steht.
4. **Weitere Kanäle anbinden.** Die Trennung zwischen Speicher und Kanal ist dafür gebaut; was heute nach Shopify geht, kann ein zweiter Kanal mitlesen.
5. **Prüfzeiten im Betrieb messen** statt im Benchmark, damit die Wirtschaftlichkeitsrechnung auf Betriebsdaten steht.

### Ehrenwörtliche Erklärung

Hiermit erkläre ich:

- Ich habe die vorliegende Diplomarbeit selbstständig und ohne unzulässige Hilfe Dritter verfasst.
- Alle verwendeten Quellen, Zitate und Hilfsmittel sind vollständig angegeben.
- Die Arbeit wurde in dieser Form keiner anderen Prüfungsinstanz vorgelegt.

Die Arbeit ist im Rahmen eines laufenden Kundenprojekts bei Ambit IQ entstanden. Die darin entwickelte Software sowie die zugehörige Dokumentation sind von mir erstellt. Bei der Umsetzung kamen KI-gestützte Entwicklungswerkzeuge zum Einsatz; die fachlichen Entscheidungen, die Architektur, die Messungen und die Dokumentation verantworte ich selbst. Ich habe die geltenden Verhaltens- und Sicherheitsrichtlinien eingehalten und die vorgeschriebenen Zugangs- und Besuchsregelungen beachtet.

Winterthur, den 18.12.2026

<img src="docs/images/unterschrift.png" alt="Unterschrift David Unterguggenberger" width="180">

David Unterguggenberger

---

## Einführung

Ich arbeite als Software Engineer bei Ambit IQ. Davor war ich bei brack.ch, einem der grössten Schweizer Retailer. Dort habe ich zum ersten Mal gesehen, wie Produktdaten tatsächlich ins System kommen: nicht über eine Schnittstelle, sondern über Menschen, die PDFs öffnen und abtippen.

Das hat mich damals erstaunt. Nicht weil es dumm gemacht wäre, sondern weil es keine bessere Lösung gab. Lieferanten liefern keine strukturierten Daten. Sie liefern Kataloge, die für Menschen gemacht sind: Tabellen über zwei Seiten, Masse in einer einzigen Zelle, Gewichte mal in Gramm und mal in Kilogramm, Preise mit und ohne Währung.

Klassische Software scheitert daran, weil sie eine feste Struktur braucht. Ein Sprachmodell scheitert nicht daran, weil es Layout lesen kann. Aber es bringt ein neues Problem mit: Es kann etwas behaupten, das nicht dasteht.

Genau an dieser Stelle setzt diese Arbeit an. Die interessante Frage ist nicht, ob ein Modell ein PDF lesen kann. Das kann es. Die interessante Frage ist, **wie man einem ausgelesenen Wert ansieht, ob er stimmt.**

Dieselben Probleme finden sich bei den Kunden von Ambit IQ wieder. Deshalb entsteht diese Arbeit nicht im luftleeren Raum, sondern innerhalb eines laufenden Kundenprojekts, mit echten Dokumenten und echten Anforderungen.

---

## Problemstellung

### Wie Produktdaten heute entstehen

```
Lieferant                 Händler
   │                         │
   ├── PDF-Katalog  ────────▶ Mitarbeiter öffnet PDF
   ├── Datenblatt            │
   └── Preisliste            ├── liest Produktname ab, tippt ihn ein
                             ├── liest EAN ab, tippt sie ein
                             ├── liest Gewicht ab, rechnet kg in g um, tippt es ein
                             ├── liest Masse ab, zerlegt sie, tippt sie ein
                             ├── sucht ein Produktbild auf der Herstellerseite
                             └── wiederholt das je Produkt
```

Bei einem Katalog mit 200 Produkten und elf Feldern sind das 2200 Übertragungen von Hand. Jede einzelne davon kann schiefgehen.

### Was daran teuer ist

| Problem | Wirkung |
|---|---|
| Aufwand skaliert linear | Doppeltes Sortiment heisst doppelter Personalaufwand |
| Fehlerquote bleibt konstant | Mehr Produkte heisst mehr Fehler, nicht weniger |
| Kein fachlicher Mehrwert | Abtippen ist keine Fachleistung, wird aber von Fachkräften erledigt |
| Bildrecherche kommt dazu | Jedes Produkt braucht ein Bild, das jemand suchen und zuordnen muss |

### Warum es nicht längst gelöst ist

Der naheliegende Gedanke ist ein Parser. Der scheitert daran, dass jeder Lieferant ein eigenes Layout hat, und diese Layouts sich ändern. Ein Parser je Lieferant ist teurer als das Abtippen.

Der zweite Gedanke ist ein Sprachmodell. Das löst das Layout-Problem, schafft aber ein Vertrauensproblem: Ein Modell liefert zu jeder Frage eine Antwort, auch zu einer, die das Dokument nicht beantwortet. Ein erfundenes Gewicht ist schlimmer als ein fehlendes, weil niemand danach sucht.

**Die eigentliche Aufgabe dieser Arbeit ist deshalb nicht die Extraktion, sondern deren Überprüfbarkeit.**

---

## Projektziele

| # | Ziel | Messbar woran |
|---|---|---|
| 1 | KI-gestützte Dokumentenextraktion | Correctness ≥ 99 % am definierten Testdatensatz |
| 2 | Nachweis der Fundstelle | Zu jedem Wert Seite und Rechteck im Dokument |
| 3 | Produktbild-Recherche | Bild ausschliesslich von der offiziellen Herstellerseite, mit Quellenangabe |
| 4 | Human-in-the-Loop Review | Jedes Attribut korrigierbar, jede Freigabe protokolliert |
| 5 | Shopify-Integration | Freigegebenes Produkt inklusive Bild im Shop angelegt |

**Correctness** ist definiert als der Anteil korrekt extrahierter Attributwerte an allen erwarteten Attributwerten, gemessen gegen einen Testdatensatz mit bekannten Sollwerten.

Ziele 1 und 2 sind in Sprint 1 belegt, die Ziele 3 bis 5 seit Sprint 2 über die HTTP-API. Seit Sprint 3 ist alles davon über die Weboberfläche bedienbar.

---

## Abgrenzung

Was diese Arbeit **nicht** leistet, und warum:

| Nicht Gegenstand | Begründung |
|---|---|
| Authentifizierung, Benutzerverwaltung, Rollen | Ersetzt durch eine namentliche Erfassung, die dieselbe Stelle im Request belegt. Echte Authentifizierung wäre später ein Eingriff in eine Middleware, nicht in jeden Handler. |
| Mandantenfähigkeit | Ein Kunde. |
| Rückkanal aus Shopify | Der Stammdatenspeicher ist die Quelle, Shopify ein Ziel. Zwei Wahrheiten wären schlimmer als eine unvollständige. |
| Beliebige Dokumentformate | PDF. Word, Excel und Scans sind als Ausbaustufe untersucht, aber nicht Teil dieser Arbeit. |
| Oberflächencode in Sprint 1 und 2 | Siehe [Abweichung von der Projektbeschreibung](#abweichung-von-der-projektbeschreibung). |

---

## Architektur

![Schichten und Abhängigkeiten](docs/images/architektur.svg)

Vier Schichten, und alle Abhängigkeiten zeigen nach innen. Die Domäne kennt weder Datenbank noch HTTP noch Claude. Sie definiert Traits in `domain/ports.rs`, und die Infrastruktur erfüllt sie.

Das ist keine Stilfrage. Es ist der Grund, weshalb die über 330 Unit-Tests ohne laufende Datenbank durchlaufen, in rund einer Zehntelsekunde. Läge die Fachlogik in den Handlern, bräuchte jeder dieser Tests einen HTTP-Server und eine Datenbank, und niemand würde sie mehr bei jedem Speichern laufen lassen.

```
src/
├── main.rs           Zusammenbau, Start
├── config.rs         typisierte Konfiguration, einmal beim Start geprüft
├── api/              HTTP: Routen, DTOs, Fehler auf Statuscodes
├── application/      Anwendungsfälle, gegen Ports formuliert
├── domain/           Entitäten, Wertobjekte, Regeln, Ports, kein I/O
└── infrastructure/   PostgreSQL, Claude, pdfium, Dateiablage
```

### Zwei getrennte Datenbanken

`pimflow_db` ist der Stammdatenspeicher und gehört PIMFLOW. `pimflow_mock_db` steht für die bestehenden Produktdaten des Kunden und wird ausschliesslich gelesen.

Getrennte Datenbanken statt getrennter Schemas, weil die Mock-Datenbank wegwerfbar sein muss. Wird das echte Kundensystem angebunden, verschwindet sie, und nichts im Stammdatenspeicher bricht. Fremdschlüssel über Datenbankgrenzen sind in PostgreSQL nicht möglich, und genau das ist hier erwünscht, denn ein Verweis auf ein fremdes System ist auch in Wirklichkeit kein Fremdschlüssel.

### Der Speicher wird nur beschrieben, nie überschrieben

Ein Produkt entsteht durch Freigabe. Es gibt keinen Weg, eines danach zu ändern. Korrekturen passieren, solange die Werte noch Vorschläge sind.

Das klingt nach einer Einschränkung und ist eine Zusicherung: Jeder Datensatz im Speicher lässt sich auf genau eine Entscheidung einer genau benannten Person zurückführen. Ein nachträgliches Update würde diese Kette zerreissen.

### Was das Modell extrahiert hat, bleibt erhalten

Eine Korrektur des Prüfers wird **neben** den ursprünglichen Wert geschrieben, nicht darüber. Das kostet etwas Schema-Komplexität und bringt zwei Dinge: eine vollständige Nachvollziehbarkeit, und messbare Daten darüber, wie oft und wo das Modell falsch lag. Letzteres ist die Grundlage für die Auswertung in Sprint 2.

---

## Tech-Stack und Technologieentscheide

| Bereich | Gewählt | Verworfen | Begründung |
|---|---|---|---|
| Backend | Rust mit axum | Node.js, Python | Starkes Typsystem, keine Laufzeitüberraschungen bei der Datenkonvertierung. Ungültige Zustände lassen sich im Typ ausschliessen statt im Test suchen. |
| Datenbank | PostgreSQL mit sqlx | Diesel, SeaORM | `sqlx` prüft SQL zur Kompilierzeit gegen das echte Schema. Ein Tippfehler in einer Abfrage bricht den Build, nicht die Produktion. |
| Sprachmodell | Claude API direkt über `reqwest` | Anthropic-Crate von crates.io | Es gibt kein offizielles Rust-SDK. Die verfügbaren Crates sind unfertig oder seit 2024 unverändert. Der benötigte Umfang sind rund 200 Zeilen eigener Code; ein veralteter Wrapper würde nur neue API-Felder blockieren. |
| PDF-Vermessung | pdfium über `pdfium-render` | `lopdf`, `pdf-extract` | Es geht nicht um Text, sondern um Koordinaten. pdfium ist die Bibliothek, die auch Chrome verwendet. |
| Dokumentenlesen | PDF als `document`-Block an Claude | lokale Textextraktion | Claude liest Layout und Tabellen. Ein Textextraktor liefert eine Zeichenfolge ohne Struktur, und die Struktur ist genau das, worauf es bei einem Katalog ankommt. |

### Zu Rust

Die Wahl war nicht neutral: Rust ist die Sprache, in der bei Ambit IQ entwickelt wird, und ich hatte sie bereits in zwei Arbeiten eingesetzt. Aber sie passt hier auch fachlich. Ein Gewicht ist keine Zahl, sondern `Grams`. Ein Preis ist kein Float, sondern `Money` in ganzen Rappen. Eine Produkt-ID ist keine UUID, sondern `ProductId`. Drei nackte UUIDs als Funktionsargumente sind ein Vertauschungsfehler, der auf seine Gelegenheit wartet; drei verschiedene Newtypes sind es nicht.

### Zu pdfium und dem Vendoring

pdfium wird von keinem Paketmanager ausgeliefert, und die `static`-Variante von `pdfium-render` erzeugt nur die Bindings, nicht die Bibliothek selbst. Sie liegt deshalb unter `vendor/pdfium/` im Repository.

Ein Detail, das mich Zeit gekostet hat: pdfium initialisiert prozessweiten Zustand und verweigert eine zweite Bindung. Die Instanz läuft deshalb als Singleton hinter einem Mutex. Beim ersten parallelen Test war das nicht so, und der Fehler sah aus wie ein Speicherproblem.

---

## Theoretische Grundlagen

### Scrum

Scrum ist ein Rahmenwerk für die iterative Entwicklung in Sprints fester Länge. Es definiert drei Verantwortlichkeiten (Product Owner, Scrum Master, Entwickler), fünf Ereignisse und drei Artefakte.[^scrum]

In einer Einzelarbeit fallen die drei Rollen zusammen. Was bleibt und was ich tatsächlich nutze, sind die Ereignisse: Sprint Planning zu Beginn, Review am Ende, Retrospektive danach. Die Zwischenpräsentationen der Diplomarbeit sind als Sprint Reviews ausgestaltet, was gut passt, weil ein Review genau das ist: das Ergebnis den Stakeholdern zeigen und Rückmeldung einholen.

Was ich bewusst weglasse: Daily Scrums mit mir selbst. Ein Ereignis, dessen Zweck die Abstimmung im Team ist, hat ohne Team keinen Zweck. An seiner Stelle steht das Projektjournal.

### Story Points und Fibonacci

Story Points schätzen Aufwand relativ statt absolut. Die Fibonacci-Reihe (1, 2, 3, 5, 8) bildet ab, dass die Schätzgenauigkeit mit der Grösse abnimmt: Zwischen 1 und 2 ist der Unterschied noch beurteilbar, zwischen 20 und 21 nicht mehr.[^cohn]

**Keine Story in diesem Projekt ist grösser als 8 Punkte.** Das ist eine direkte Folge der Rückmeldung zur letzten Arbeit, wo eine 13-Punkte-Story deutlich länger dauerte als geschätzt und sich im Nachhinein als drei Aufgaben herausstellte. Grössere Themen sind hier vorab zerlegt.

### Definition of Done

Eine geteilte Festlegung, wann eine Aufgabe fertig ist. Ohne sie bedeutet „erledigt" bei jedem Ticket etwas anderes, und der Sprint-Fortschritt wird unvergleichbar.[^scrum] Meine Fassung steht im gleichnamigen Kapitel weiter unten.

### Risikomanagement

Risiken werden nach Eintrittswahrscheinlichkeit und Auswirkung bewertet und mit einer Massnahme versehen. Der Nutzen liegt weniger in der Bewertung als im Zwang, vor dem Projekt zu benennen, was schiefgehen kann, und nach dem Projekt nachzusehen, ob man richtig lag.

[^scrum]: Schwaber, K. & Sutherland, J. (2020): *The Scrum Guide*. https://scrumguides.org/
[^cohn]: Cohn, M. (2005): *Agile Estimating and Planning*. Prentice Hall.
[^doctorow]: Doctorow, E. L., zitiert in: Plimpton, G. (Hrsg.) (1988): *Writers at Work: The Paris Review Interviews*, Eighth Series. Das Zitat wird im Netz häufig Steve Jobs zugeschrieben; die belegte Quelle ist Doctorow.
[^wald]: Wald, A. (1943): *A Method of Estimating Plane Vulnerability Based on Damage of Survivors*. Statistical Research Group, Columbia University. Das Beispiel ist als „Survivorship Bias" bekannt geworden.
[^aurel]: Marc Aurel: *Selbstbetrachtungen*, Buch V, 20. Die geläufige englische Fassung „The impediment to action advances action. What stands in the way becomes the way" stammt aus der Übersetzung von Gregory Hays (2002).

---

## Sprints und Meilensteine

![Sprints und Meilensteine](docs/images/sprints.svg)

| Sprint | Zeitraum | Dauer | Story Points | Tickets | Termine |
|---|---|---|---|---|---|
| 1: Fundament und Extraktion | 14.09. – 11.10.2026 | 4 Wochen | 51 | 11 | ZP1: 19.10.2026 |
| 2: Qualität, Bilder und Shop | 12.10. – 08.11.2026 | 4 Wochen | 55 | 10 | ZP2: 16.11.2026 |
| 3: PIMFLOW Oberfläche und Abgabe | 09.11. – 18.12.2026 | 5½ Wochen | 59 | 12 | ZP3: 16.12.2026 · Abgabe: 18.12.2026 |

**Die Sprints 1 und 2 sind exakt gleich lang**, als Voraussetzung für den Velocity-Vergleich: Bei ungleich langen Sprints sagt eine höhere Punktzahl nur, dass mehr Zeit zur Verfügung stand. Auch das ist eine Konsequenz aus der letzten Rückmeldung. **Sprint 3 schliesst die Abgabephase mit ein** und läuft bis zur Abgabe am 18.12.: In den letzten anderthalb Wochen entstehen Oberfläche, Schulung und Abgabefassung der Dokumentation nebeneinander, und eine künstliche Grenze zwischen „Sprint" und „Abgabe" würde dieselbe Arbeit nur auf zwei Etiketten verteilen. Für den Velocity-Vergleich wird Sprint 3 deshalb auf seinen Zeitraum bezogen statt direkt neben die beiden Vier-Wochen-Sprints gestellt.

Die Punkteverteilung 51 / 55 / 59 liegt innerhalb von ±7 % um den Mittelwert. Eine weitere Angleichung würde die fachliche Reihenfolge zerreissen: Die Messung der Extraktionsgüte setzt die Extraktion voraus, die Anzeige der Fundstelle deren Berechnung.

Die Zwischenpräsentationen 1 und 2 liegen jeweils acht Tage nach Sprint-Ende: Der Sprint ist zum Zeitpunkt der Präsentation abgeschlossen, die Zahlen stehen fest, und der Burndown lässt sich auswerten statt hochrechnen. Die ZP3 liegt zwei Tage vor der Abgabe und zeigt den Stand kurz vor dem Abschluss.

---

## Abweichung von der Projektbeschreibung

Die unterschriebene Projektbeschreibung sieht die Oberfläche in Sprint 2 und die Shopify-Integration in Sprint 3 vor. Das Board dreht das um: **Sprint 1 und 2 bauen ausschliesslich Backend, KI und Shopify.** Die Oberfläche folgt in Sprint 3.

**Begründung:** Der fachliche Kern dieser Arbeit ist die Extraktion. Das ist auch der Teil mit dem echten Risiko. Ob ein Modell einen Lieferantenkatalog zuverlässig liest, weiss man erst, wenn man es gemessen hat. Steht dieser Teil früh und ist belegt, bleibt für die Oberfläche ein voller Sprint mit bekannter Datenlage. Umgekehrt hätte ich eine Oberfläche über einer Extraktion gebaut, von der ich nicht weiss, ob sie trägt.

Praktisch heisst das: Zur ZP1 und ZP2 wird über `curl` gegen die API und über den Shopify-Shop vorgeführt, nicht über eine eigene Weboberfläche. Jede Anforderung dieser beiden Sprints gilt als erfüllt, wenn sie über die HTTP-API nachweisbar ist.

Die Abweichung ist mit dem Firmenexperten abgestimmt und wird in jedem Sprint Review angesprochen.

---

## Risikomanagement

![Risikomatrix](docs/images/risikomatrix.svg)

| # | Risiko | Wahrscheinlichkeit | Auswirkung | Massnahme |
|---|---|---|---|---|
| R1 | Extraktion ungenau oder unvollständig | mittel | hoch | Human-in-the-Loop als Grundprinzip, Regeln über der Modellantwort, messbare Prompt-Iteration |
| R2 | Anforderungsänderungen im Kundenprojekt | mittel | mittel | Iteratives Vorgehen, Sprint-Umfang während des Sprints stabil |
| R3 | Technische Überraschungen | mittel | mittel | MVP zuerst, Kernfunktionen priorisiert |
| R4 | Kein eindeutiges Produktbild auffindbar | hoch | hoch | Nur eindeutig zuordenbare Bilder von offiziellen Herstellerseiten; sonst kein Vorschlag, manueller Upload möglich |
| R5 | Zeitkonflikt mit dem Kundenprojekt | niedrig | mittel | Regelmässige Abstimmung, Fortschrittskontrolle an Sprintzielen |

**Eingetreten in Sprint 1:** R3, in einer Form, die ich nicht auf dem Zettel hatte: pdfium verweigert eine zweite Bindung im selben Prozess. Details unter [Sprint 1 Durchführung](#tbz-8--fundstelle-im-dokument-belegen).

**Eingetreten in Sprint 2:** R4, in der erwarteten Form: Nicht zu jedem Artikel liess sich ein Bild eindeutig der Herstellerseite zuordnen, und das Ergebnis der Suche schwankt zwischen Durchläufen. Die Massnahme griff wie vorgesehen: Wo kein Bild zuordenbar ist, wird keines vorgeschlagen, und der manuelle Weg steht offen (TBZ-19). Details unter [Sprint 2 Durchführung](#tbz-18--produktbild-auf-der-herstellerseite-suchen).

**R1 hat sich bisher nicht bestätigt.** Die Messung ergab 100 % am Testdatensatz, in Sprint 2 wiederholt mit demselben Ergebnis (TBZ-21). Das entwertet das Risiko nicht: Ein Dokument ist ein Dokument, und Sollwerte liegen weiterhin nur für dieses eine vor.

---

## SWOT-Analyse

| | |
|---|---|
| **Stärken** | Fachliche Vorerfahrung aus dem Retail (brack.ch)<br>Rust und Clean Architecture bereits erprobt<br>Echtes Kundenprojekt mit echten Dokumenten<br>Fachliche Betreuung durch den CTO vor Ort |
| **Schwächen** | Einzelentwickler, kein Review durch Zweite<br>Keine Erfahrung mit pdfium vor Projektbeginn<br>Qualität der Extraktion hängt an einem externen Dienst |
| **Chancen** | Das Problem existiert branchenweit, nicht nur bei einem Kunden<br>Die Extraktion ist als Baustein für weitere Anwendungsfälle nutzbar<br>Lösung soll nach der Diplomarbeit weiterentwickelt werden |
| **Risiken** | Modellverhalten kann sich mit einer neuen Version ändern<br>Lieferantendokumente sind beliebig unterschiedlich<br>Produktbilder auf Herstellerseiten nicht immer eindeutig zuordenbar |

---

## Definition of Done

Gilt einheitlich für jedes Ticket:

- [ ] Code oder Konfiguration funktioniert und ist getestet
- [ ] `cargo fmt --check`, `cargo clippy -- -D warnings` und `cargo test` sind sauber
- [ ] In Git committed und gepusht, in atomaren Commits
- [ ] Dokumentation erstellt oder aktualisiert
- [ ] Keine bekannten Fehler offen

Ein Ticket ohne alle fünf Haken ist nicht erledigt, auch wenn es funktioniert.

---

## Arbeitsweise mit Linear

Die drei Sprints sind als **Cycles** im Team *Diplomarbeit* abgebildet. Linear zeichnet daraus Burndown und Velocity automatisch.

**Workflow:** `Backlog → Todo → In Progress → In Review → Done`

Zwei Einstellungen, die bewusst so gesetzt sind:

- **Cycle-Länge vier Wochen, kein Cooldown.** Die Sprints schliessen lückenlos aneinander an.
- **Die Automatik „Completed issues" ist ausgeschaltet.** Sonst wandert ein nachträglich abgeschlossenes Ticket in den nächsten Cycle und verfälscht beide Burndown-Charts.

Der Sprint-Umfang bleibt während des laufenden Sprints stabil. Kommt etwas dazu, geht es in den nächsten Sprint.

**Board-Screenshots zu Beginn und Ende jedes Sprints.** Das ist eine Konsequenz aus der Rückmeldung zur letzten Arbeit: Nebeneinander gestellt zeigen sie das Commitment und den tatsächlichen Fortschritt, statt nur das Ergebnis. Sie stehen jeweils bei der [Sprint-Planung](#sprint-1-planung) und beim [Sprint-Review](#sprint-1-review).

Die Angabe „22 issues hidden by filters" auf beiden Screenshots bezieht sich auf die Tickets der Sprints 2 und 3, die über den Milestone-Filter ausgeblendet sind. Sichtbar ist ausschliesslich Sprint 1.

---

## Kommunikation mit den Experten

| Weg | Wofür | Rhythmus |
|---|---|---|
| Microsoft Teams | organisatorische Abstimmung | laufend |
| Zwischenpräsentationen | Sprint Review mit beiden Experten | einmal je Sprint, insgesamt drei |
| Abstimmung vor Ort | fachliche Fragen mit dem Firmenexperten | nach Bedarf |

**Zum Verzicht auf wöchentliche Statusberichte:** Merkblatt A führt sie als eigenes Bewertungskriterium. Die unterschriebene Projektbeschreibung sieht vor, darauf zu verzichten. An ihre Stelle treten das fortlaufende Projektjournal (TBZ-12) und die drei Zwischenpräsentationen.

Das ist kein Weglassen, sondern ein Ersatz mit einer anderen Eigenschaft: Ein Journaleintrag entsteht, wenn etwas entschieden oder verworfen wurde, nicht nach Kalender. Ein Wochenbericht in einer Woche ohne Entscheidung beschreibt nichts; ein Journal überspringt sie einfach. Was nachträglich rekonstruiert wird, ist ohnehin keine Beobachtung mehr, sondern eine Erinnerung.

### Projektjournal

Festgehalten wird, was entschieden, verworfen oder überraschend anders gekommen ist. Die folgende Übersicht führt diese Einträge chronologisch zusammen; ausführlich stehen sie jeweils in der Durchführung und in den Retrospektiven des betreffenden Sprints. Die drei Zwischenpräsentationen sind dabei die festen Journalpunkte: Sie halten den Stand gegenüber beiden Experten fest und sind mit Ablauf, Rückmeldung und abgeleiteten Massnahmen dokumentiert.

| Zeitpunkt | Eintrag | Ausführlich |
|---|---|---|
| Sept. | Ports zu fein geschnitten: Traits mit fünfzehn Methoden, von denen die Anwendungsfälle drei brauchen. Neu geschnitten aus Sicht des Anwendungsfalls. | [Sprint 1 Durchführung](#tbz-2-bis-tbz-5--das-fundament) |
| Sept. | pdfium stürzt im parallelen Testlauf ab, die Fehlermeldung deutet auf ein Speicherproblem. Ursache ist die verweigerte zweite Bindung. Kosten: ein halber Tag. | [pdfium im Detail](#von-der-textstelle-zum-rechteck-die-anbindung-von-pdfium-im-detail) |
| Sept. | Die Textsuche muss unschärfer werden als gedacht: Ein PDF setzt Leerzeichen nach Layout, nicht nach Text. | [TBZ-8](#tbz-8--fundstelle-im-dokument-belegen) |
| 15.09. | Erste vollständige Messung am Testdatensatz: 66 von 66 Werten korrekt, ein Modellaufruf, `claude-haiku-4-5` statt des geplanten grösseren Modells. | [Sprint 1 Review](#die-messung) |
| 08.10. | Milestone Sprint 1 abgeschlossen, drei Tage vor Sprint-Ende. | [Sprint 1 Review](#das-ergebnis-am-sprint-ende) |
| 19.10. | **ZP1** mit beiden Experten. Rückmeldung: Umfang gegen Restzeit spiegeln, „make it work, make it nice, make it fast", pdfium sauber dokumentieren. | [Zwischenpräsentation 1](#zwischenpräsentation-1) |
| Okt. | Erster Ansatz der Bildsuche findet nur 3 von 7 Artikeln. Ursache ist nicht das Modell: Ein Suchtreffer kennt die Wörter einer Seite, nicht die Adresse ihres Bildes. | [TBZ-18](#tbz-18--produktbild-auf-der-herstellerseite-suchen) |
| Okt. | Umbau auf Suchen und anschliessendes Abrufen der Seite: 6 von 7. Gleiches Modell, anderer Zugang. | [TBZ-18](#tbz-18--produktbild-auf-der-herstellerseite-suchen) |
| Okt. | Ein Suchdurchlauf beschäftigt sich 60 Sekunden, ohne etwas zu liefern, während fünf fertige Produkte warten. Seither bekommt ein Durchlauf eine feste Zeit und wird danach abgegeben. | [TBZ-18](#tbz-18--produktbild-auf-der-herstellerseite-suchen) |
| Nov. | Shopify lehnt fachlich mit HTTP 200 ab. Die Antwort wird seither gelesen, nicht nur ihr Status. | [TBZ-20](#tbz-20--freigegebenes-produkt-in-shopify-anlegen) |
| 16.11. | **ZP2** mit beiden Experten, erstmals mit dem Shop als sichtbarem Ergebnis. Rückmeldung durchwegs positiv, keine Beanstandung. | [Zwischenpräsentation 2](#zwischenpräsentation-2) |
| Nov. | Die Fundstellen-Anzeige bleibt eine reine Zeichenaufgabe, weil die Koordinaten seit Sprint 1 prozentual gespeichert sind. Späte Dividende einer frühen Entscheidung. | [TBZ-26](#tbz-26--fundstelle-im-dokument-anzeigen) |
| Dez. | Einführung mit drei Fachanwendern. Alle drei kommen ohne Begleitung durch den Ablauf; keine Änderung an Anleitung oder Oberfläche nötig. | [TBZ-33](#tbz-33--fachanwender-in-pimflow-einführen) |
| 10.12. | Messung wiederholt und bestätigt: erneut 66 von 66, dazu 6 von 6 Produkten mit Herstellerbild. | [Sprint 2 Review](#sprint-2-review) |
| 16.12. | **ZP3** mit beiden Experten, Vorführung vollständig über die Oberfläche. Termin der Schlusspräsentation festgelegt. | [Zwischenpräsentation 3](#zwischenpräsentation-3) |

Was dabei auffällt und weder in einem Wochenbericht noch in einem Burndown stünde: Die Einträge häufen sich dort, wo etwas **nicht** wie geplant lief. Genau das ist ihr Zweck.

### Zugang zum Quellcode

Backend und Frontend liegen in privaten Repositories des Kundenprojekts. Aufgrund interner Sicherheits- und Vertraulichkeitsvorgaben besteht während der Projektlaufzeit kein direkter Zugriff für Dritte.

Nachvollziehbarkeit ist stattdessen so hergestellt:

- **Diese Dokumentation** nennt zu jeder Aussage die betroffenen Dateien mit Pfad
- **Linear** ist für beide Experten einsehbar, Tickets `TBZ-2` bis `TBZ-34`
- **Die Zwischenpräsentationen** führen den jeweiligen Stand live vor
- **Mit der Abgabe** wird der vollständige Quellcode als ZIP-Archiv übergeben

Dieses Vorgehen ist in der Projektbeschreibung festgehalten und mit beiden Experten abgestimmt.

---

## Abdeckung des Bewertungsrasters

Merkblatt A bewertet in sieben Bereichen. Diese Zuordnung nennt zu jedem Kriterium die Stelle, an der es in dieser Arbeit nachprüfbar wird.

| Bereich | Kriterium | Wo es in dieser Arbeit steht |
|---|---|---|
| 1 Wissen | Fachwissen | [Architektur](#architektur), [Tech-Stack und Technologieentscheide](#tech-stack-und-technologieentscheide) mit fünf verworfenen Alternativen |
| 1 Wissen | Hintergrundwissen | [Theoretische Grundlagen](#theoretische-grundlagen) mit Quellen, [Problemstellung](#problemstellung) |
| 1 Wissen | Neu erarbeitetes Wissen | [pdfium im Detail](#von-der-textstelle-zum-rechteck-die-anbindung-von-pdfium-im-detail), [Bildsuche](#tbz-18--produktbild-auf-der-herstellerseite-suchen) |
| 2 Praktische Arbeiten | Infrastruktur-Betrieb | [Inbetriebnahme](#inbetriebnahme) mit Plattformwahl, Konfiguration und Betrieb |
| 2 Praktische Arbeiten | Technische Umsetzung | drei Sprint-Durchführungen, [Testing](#sprint-2-testing) mit 351 Tests |
| 2 Praktische Arbeiten | Schulung und Schulungsunterlagen | [Kurzanleitung](docs/schulung/kurzanleitung.md) mit Abbildungen, [Einführung](#tbz-33--fachanwender-in-pimflow-einführen) mit drei Fachanwendern |
| 3 Intellektuelle Fähigkeiten | Problemdiagnose | [pdfium-Absturz](#von-der-textstelle-zum-rechteck-die-anbindung-von-pdfium-im-detail), [Bildsuche 3 von 7](#tbz-18--produktbild-auf-der-herstellerseite-suchen) |
| 3 Intellektuelle Fähigkeiten | Zusammenhänge erkennen | [Das grösste Learning](#das-grösste-learning-ich-habe-am-falschen-ende-optimiert), [Architektur-Alternativen](#architektur-alternativen-im-vergleich) |
| 3 Intellektuelle Fähigkeiten | Urteilsvermögen | [Wirtschaftlichkeitsbetrachtung](#wirtschaftlichkeitsbetrachtung) mit benannten Grenzen, [Was die Zahl nicht sagt](#sprint-2-review) |
| 4 Organisatorische Fähigkeiten | Projektabwicklung | [Sprints und Meilensteine](#sprints-und-meilensteine), Board-Screenshots und Burndown je Sprint |
| 4 Organisatorische Fähigkeiten | Steuerung und Kontrolle | [Arbeitsweise mit Linear](#arbeitsweise-mit-linear), [Risikomanagement](#risikomanagement-1), drei Retrospektiven |
| 4 Organisatorische Fähigkeiten | Wöchentlicher Statusbericht | begründet ersetzt durch [Projektjournal](#projektjournal) und die drei Zwischenpräsentationen |
| 4 Organisatorische Fähigkeiten | Zwischenpräsentationen | [ZP1](#zwischenpräsentation-1), [ZP2](#zwischenpräsentation-2), [ZP3](#zwischenpräsentation-3), je mit Rückmeldung und Massnahmen |
| 5 Soziale Kompetenzen | Zusammenarbeit | [Kommunikation mit den Experten](#kommunikation-mit-den-experten), Einführung mit drei Fachanwendern, Erhebung der Zeiten beim Kunden |
| 5 Soziale Kompetenzen | Fleiss und Ausdauer | 165 Story Points über drei Sprints, [Projektjournal](#projektjournal) |
| 6 Präsentation & Dokumentation | Dokumentation | diese Arbeit, sequentiell lesbar, mit [Quellenverzeichnis und Glossar](#anhang--quellen-und-glossar) |
| 6 Präsentation & Dokumentation | Management Summary | [Management Summary](#management-summary) nach TBZ-Vorlage, mit ehrenwörtlicher Erklärung und Unterschrift |
| 6 Präsentation & Dokumentation | Präsentation | [Vorbereitung auf die Schlusspräsentation](#vorbereitung-auf-die-schlusspräsentation), drei durchgeführte ZPs |
| 7 Zielerreichung | Umsetzung der definierten Ziele | [Zielerreichung](#zielerreichung): alle fünf Ziele mit Zusage, Ergebnis und Nachweis |

---
---

# Sprint 1: Fundament und Extraktion

**14.09. – 11.10.2026 · 4 Wochen · 11 Tickets · 51 Story Points**

## Sprint 1 Planung

**Sprint Goal**

> Ein Lieferantendokument kann hochgeladen werden, wird von einem Sprachmodell gelesen und liefert strukturierte Produktvorschläge, bei denen jeder Wert auf die Stelle im Dokument zeigt, aus der er stammt.

**Umfang:** ausschliesslich Backend und KI. Kein Oberflächencode.

### Was ich mir vorgenommen habe

Drei Fragen standen am Anfang:

1. Wie schneide ich die Architektur, damit die Fachlogik ohne Datenbank testbar bleibt?
2. Kann ein Sprachmodell einen echten Lieferantenkatalog zuverlässig genug lesen?
3. Und, die eigentliche Frage: Wie belege ich, dass ein ausgelesener Wert wirklich im Dokument steht?

Die dritte Frage ist der Kern. Ohne sie wäre PIMFLOW ein Werkzeug, das plausible Vermutungen produziert.

### User Stories

| Ticket | Story | Priorität | SP | Status |
|---|---|---|---|---|
| [TBZ-2](https://linear.app/ambit-iq/issue/TBZ-2) | Projektfundament aufsetzen | Must | 3 | Erledigt |
| [TBZ-3](https://linear.app/ambit-iq/issue/TBZ-3) | Schichtenarchitektur festlegen | Must | 3 | Erledigt |
| [TBZ-4](https://linear.app/ambit-iq/issue/TBZ-4) | Produktdaten als Typen modellieren | Must | 5 | Erledigt |
| [TBZ-5](https://linear.app/ambit-iq/issue/TBZ-5) | Produktdaten dauerhaft speichern | Must | 5 | Erledigt |
| [TBZ-6](https://linear.app/ambit-iq/issue/TBZ-6) | Lieferantendokument hochladen | Must | 5 | Erledigt |
| [TBZ-7](https://linear.app/ambit-iq/issue/TBZ-7) | Produktdaten mit einem Sprachmodell auslesen | Must | 8 | Erledigt |
| [TBZ-8](https://linear.app/ambit-iq/issue/TBZ-8) | Fundstelle im Dokument belegen | Must | 8 | Erledigt |
| [TBZ-9](https://linear.app/ambit-iq/issue/TBZ-9) | Werte vereinheitlichen und prüfen | Must | 5 | Erledigt |
| [TBZ-10](https://linear.app/ambit-iq/issue/TBZ-10) | Jede Handlung nachvollziehbar protokollieren | Must | 3 | Erledigt |
| [TBZ-11](https://linear.app/ambit-iq/issue/TBZ-11) | Fehler an der HTTP-Grenze abbilden | Must | 3 | Erledigt |
| [TBZ-12](https://linear.app/ambit-iq/issue/TBZ-12) | Projektjournal führen | Must | 3 | Erledigt |

**Total: 51 Story Points**

### Das Commitment am Sprint-Start

![Linear-Board am Sprint-1-Start](docs/images/board-sprint1-start.png)

*Linear, Projekt „PIMFLOW Diplomarbeit", zu Beginn von Sprint 1. Alle elf Tickets stehen auf `Todo`, zusammen 51 Story Points. Der Milestone „Sprint 1 · Fundament und Extraktion" läuft bis zum 11. Oktober. Die Sprints 2 und 3 sind mit 55 und 59 Punkten bereits angelegt, aber über den Milestone-Filter ausgeblendet.*

Das ist der Stand, auf den ich mich festgelegt habe, bevor die erste Zeile Code entstanden ist. Das Gegenstück steht beim [Sprint-Review](#das-ergebnis-am-sprint-ende).

Beispielhaft die Story-Form, in der alle Tickets im Backlog stehen:

> **TBZ-8 · Fundstelle im Dokument belegen**
>
> **Als** Software Engineer
> **möchte ich** zu jedem ausgelesenen Wert die Fundstelle im Dokument als Koordinaten ermitteln
> **damit** später belegt werden kann, woher der Wert stammt.
>
> **Akzeptanzkriterien**
> - Zu jedem Feld mit Zitat werden Seite und Rechteck ermittelt
> - Koordinaten seitenrelativ in Prozent, unabhängig von einer späteren Darstellungsgrösse
> - Ein nicht auffindbares Zitat erzeugt einen Befund, keinen leeren Bereich
> - Die Suche toleriert abweichende Leerzeichen und Zeilenumbrüche
> - Unit-Tests belegen Treffer, Fehltreffer und mehrseitige Dokumente

Alle elf Tickets stehen in dieser Form im Linear-Board, jedes mit seinen Akzeptanzkriterien.

![Burndown Sprint 1](docs/images/burndown-sprint1.svg)

*Burndown über die elf Sprint-1-Tickets: Die blaue Linie ist der offene Umfang, gestrichelt der ideale Verlauf. Die Stufen entstehen, weil der Ticket-Status gebündelt gepflegt wurde und mehrere Tickets am selben Tag auf `Done` gingen. Der Milestone war am 8. Oktober abgeschlossen, drei Tage vor Sprint-Ende.*

---

## Sprint 1 Durchführung

### TBZ-2 bis TBZ-5 · Das Fundament

**Unspektakulär und unverzichtbar.**

Rust-Projekt mit axum, PostgreSQL in Docker, und eine Konfiguration, die beim Start einmal aus der Umgebung gelesen und geprüft wird. Fehlt `ANTHROPIC_API_KEY`, bricht der Prozess sofort ab und nennt die Variable, statt eine Stunde später beim ersten Extraktionsversuch.

Zwei Entscheidungen, die sich später ausgezahlt haben:

**Fachwerte sind eigene Typen.** `Grams`, `Millimetres`, `Money` in ganzen Rappen, `ProductId`, `ProposalId`. Der Aufwand dafür ist einmalig, der Nutzen dauerhaft: Ein Preis kann nicht versehentlich als Fliesskommazahl gerundet werden, und zwei IDs lassen sich nicht vertauschen. `Money` rechnet ausschliesslich in ganzen Rappen, denn Fliesskomma hat in Geldbeträgen nichts verloren.

**Ports in der Domäne, Implementierung aussen.** `domain/ports.rs` definiert, was der Anwendungsfall braucht; `infrastructure/db/` liefert es. Beim Testen tritt ein Test-Double an dieselbe Stelle.

Die Ports haben mich zwei Anläufe gekostet. Der erste Schnitt war zu fein: je Tabelle ein Trait mit fünfzehn Methoden, von denen die Anwendungsfälle drei brauchten. Der zweite Schnitt fragt: Was braucht dieser Anwendungsfall? Und genau das steht im Trait.

**Betroffen:** `src/config.rs`, `src/domain/ids.rs`, `money.rs`, `measurement.rs`, `src/domain/ports.rs`, `src/infrastructure/db/`, `migrations/pimflow/`

### TBZ-6 · Lieferantendokument hochladen

**Ein Upload ist mehr Prüfung als Übertragung.**

Der Dateityp wird an den Magic Bytes erkannt (`%PDF-`), nicht am gemeldeten Content-Type. Ein Content-Type ist eine Behauptung des Clients, die ersten fünf Bytes sind es nicht.

Eine inhaltsgleiche Datei wird über SHA-256 erkannt und mit HTTP 409 abgewiesen, unter Nennung des bestehenden Dokuments. Das ist beim Schreiben dieser Dokumentation praktisch aufgefallen: Beim Versuch, das Test-PDF erneut hochzuladen, kam

```json
{"error":{"code":"conflict","message":"this document was already uploaded as diplomarbeit-test.pdf"}}
```

Genau so soll es sein. Der Prüfer erfährt, dass die Datei schon da ist, und wo.

**Drei Fallen bei Multipart in axum**, jede davon hat mich Zeit gekostet:

- Der `Multipart`-Extraktor hat ein Standardlimit von 2 MB. Das weist die meisten Lieferantendokumente ab. Das Limit wird je Route auf 25 MB angehoben, unterhalb der 32-MB-Grenze der Claude API.
- `Multipart` muss der **letzte** Handler-Parameter sein, weil er den Body verbraucht. `State` und `Path` kommen davor.
- `field.bytes().await` lädt das gesamte Feld in den Speicher. `Field` implementiert `Stream`, also wird direkt auf die Platte geschrieben. Sonst bestimmen parallele Uploads grosser PDFs die Speicherobergrenze.

Das Limit wird nie ganz abgeschaltet. Ein unbegrenzter Body ist ein sehr einfacher Weg, den Dienst umzubringen.

**Betroffen:** `src/application/upload_document.rs`, `src/api/handlers/documents.rs`

### TBZ-7 · Produktdaten mit einem Sprachmodell auslesen

**Die Antwort wird erzwungen, nicht erhofft.**

Das PDF geht als `document`-Block an die Claude API. Die Antwortform ist über ein Schema festgelegt, damit nicht Freitext zurückkommt, den ich anschliessend parsen müsste. Zu jedem Wert meldet das Modell zwei Dinge: seine Konfidenz und **den wörtlichen Textausschnitt, aus dem es den Wert gelesen hat**.

Dieses Zitat ist der Schlüssel zu TBZ-8. Ohne es wäre die Fundstelle nicht bestimmbar.

Ausgelesen werden elf Felder: Produktname, Beschreibung, EAN, Hersteller-Nummer, Lieferanten-Nummer, Marke, Gewicht, Länge, Breite, Höhe, Preis. Was in keine dieser Kategorien fällt, wird als freies Attribut übernommen statt verworfen.

Jeder ausgehende Aufruf hat ein Zeitlimit. Bei 429 und 5xx wird mit wachsendem Abstand wiederholt. Verbrauchte Token, Anzahl Aufrufe und Dauer werden je Extraktion gespeichert. Das ist die Grundlage für die Wirtschaftlichkeitsbetrachtung in Sprint 2.

**Betroffen:** `src/infrastructure/claude/`, `src/application/extract_document.rs`

### TBZ-8 · Fundstelle im Dokument belegen

**Das ist das Herzstück der Arbeit.**

![Woher die Koordinaten kommen](docs/images/anchor.svg)

Das Modell sagt: „Ich habe 141 g gelesen, und zwar aus dem Text `141 g`." Was es **nicht** sagt, ist, wo das steht. Diese Frage beantwortet pdfium: Es sucht den Wortlaut im Dokument und vermisst das umschliessende Rechteck.

Der Unterschied ist grundlegend. Würde ich das Modell nach Koordinaten fragen, bekäme ich plausible Zahlen, die ich nicht prüfen kann. So stammt der Wert vom Modell und die Geometrie aus dem Dokument: zwei unabhängige Quellen, und die zweite überprüft die erste.

**Ein Zitat, das sich nicht finden lässt, wird zum Befund.** Das ist der eigentliche Gewinn: Ein Wert, auf den das Modell nicht zeigen kann, stand möglicherweise nie auf der Seite. Statt ihn stillschweigend zu übernehmen, wird er markiert.

Die Koordinaten sind seitenrelativ in Prozent gespeichert, dazu das Seitenverhältnis. So bleibt die Fläche unabhängig davon, in welcher Grösse ein Dokument später dargestellt wird. Die grafische Hervorhebung ist TBZ-26 in Sprint 3.

#### Von der Textstelle zum Rechteck: die Anbindung von pdfium im Detail

Corrado hat bei der ZP1 angemerkt, dass hier eine C-Bibliothek eingebunden ist und das sauber beschrieben gehört, nicht nur das Ergebnis. Er hat recht: Der Satz „das Modell nennt das Zitat, pdfium misst das Rechteck" stimmt zwar, verschweigt aber die Arbeit dazwischen. Zwischen Zitat und fertigem Rechteck liegen sechs Schritte, und jeden einzelnen davon habe ich zuerst falsch gemacht. Gemerkt habe ich es immer erst, wenn das Rechteck an der falschen Stelle sass.

**Was pdfium ist und warum es vendoriert wird.** pdfium ist die PDF-Engine, die auch in Chrome steckt: eine C++-Bibliothek, angesprochen über die Rust-Bindung `pdfium-render`. Kein Paketmanager liefert sie aus, und die `static`-Variante der Bindung erzeugt nur die Anbindung, nicht die Bibliothek selbst. Sie liegt deshalb als Binärdatei unter `vendor/pdfium/` im Repository. Gebunden wird zur Laufzeit: zuerst gegen die mitgelieferte Datei, und falls die fehlt, gegen eine systemweit installierte. Schlägt beides fehl, nennt die Fehlermeldung beide Pfade, statt nur „not found" zu melden.

**Schritt 1: Die Bibliothek darf nur einmal gebunden werden.** pdfium initialisiert prozessweiten Zustand und verweigert eine zweite Bindung. Im ersten Anlauf band jeder Aufruf neu. Das funktionierte im Einzeltest und stürzte beim parallelen Testlauf ab, und die Fehlermeldung deutete auf ein Speicherproblem, was mich einen halben Tag in die falsche Richtung schickte. Die Instanz lebt seither in einem prozessweiten Singleton hinter einem Mutex. Der Mutex ist nicht Vorsicht, sondern Notwendigkeit: Die Instanz ist nicht `Sync`, die Bibliothek erlaubt paralleles Arbeiten gar nicht. Das Serialisieren ist verkraftbar, weil das Suchen ein kurzer, rein rechnender Durchgang über ein bereits geladenes Dokument ist.

**Schritt 2: Die Suche muss unscharf sein.** Ein PDF setzt Zeilenumbrüche und Leerzeichen nach Layout, nicht nach Text. Ein Zitat wie `12,5 x 8,4 x 5,1 cm` kann im Dokument über einen Zeilenumbruch verteilt sein. Vor dem Vergleich wird deshalb auf beiden Seiten der Leerraum normalisiert, und verglichen wird ohne Rücksicht auf Gross- und Kleinschreibung. Zitate unter drei Zeichen werden gar nicht erst gesucht: Eine Zeichenfolge wie `12` findet sich auf jeder Katalogseite irgendwo, und ein Treffer, der zufällig ist, wäre schlimmer als kein Treffer.

**Schritt 3: Der durchsuchte Text muss aus denselben Zeichen bestehen wie die Masse.** Das war der Fehler, der mich am längsten gekostet hat. pdfium liefert zwei Lesarten einer Seite: den Seitentext als Ganzes und die einzelnen Zeichen mit ihren Koordinaten. Beide sind nicht deckungsgleich, der Seitentext ist räumlich gefiltert und kommt ein paar Zeichen kürzer heraus. Wer im Seitentext sucht und die gefundene Position benutzt, um in die Zeichenliste zu greifen, landet **neben** dem Zitat. Durchsucht wird deshalb eine Zeichenkette, die aus genau den Zeichen zusammengesetzt ist, die auch die Masse tragen.

**Schritt 4: Die Position muss zurückgerechnet werden.** Gesucht wird im normalisierten Text, gemessen wird im ursprünglichen. Ein Zeilenumbruch ist normalisiert ein Zeichen und im Original zwei. Nimmt man die normalisierte Länge direkt im Original, fehlt für jeden überspannten Umbruch ein Zeichen, und das Rechteck endet mitten im Wort. Beide Enden werden deshalb einzeln zurückgerechnet.

**Schritt 5: Waagrecht und senkrecht brauchen verschiedene Masse.** pdfium kennt zu jedem Zeichen zwei Begrenzungen: die enge, die dort endet, wo die Tinte endet, und die lose, die die Zeile beschreibt. Waagrecht ist die enge richtig, sonst zieht sich das Rechteck über die Polsterung der Tabellenzelle. Senkrecht ist sie falsch, denn sie folgt der Tinte jedes einzelnen Zeichens: Eine Ziffer, ein Bindestrich und ein `g` mit Unterlänge melden drei verschiedene Höhen, und das Rechteck sitzt je nachdem, welche Zeichen das Zitat zufällig enthält. Senkrecht wird deshalb die lose Begrenzung genommen, die für jedes Zeichen einer Zeile dieselbe ist. Erst damit sitzt die Fläche ruhig um den Text statt um seine Buchstabenformen.

**Schritt 6: Prozent statt Punkte.** Gespeichert wird nicht das Rechteck in PDF-Punkten, sondern seitenrelativ in Prozent, dazu das Seitenverhältnis. Der Ursprung wandert dabei von unten links (PDF) nach oben links (Bildschirm). Diese Entscheidung aus Sprint 1 ist der Grund, warum die Anzeige in Sprint 3 (TBZ-26) eine reine Zeichenaufgabe blieb: Die Oberfläche rechnet nichts nach, sie legt die Fläche prozentual über die Seite, in jeder Fenstergrösse.

**Was bleibt, wenn nichts gefunden wird:** nichts. Kein geratenes Rechteck, keine Null-Fläche. Das Feld trägt dann keine Fundstelle, und genau das wird zum Befund. Eine C-Bibliothek bringt eigene Regeln mit, unabhängig davon, wie sicher die Sprache darüber ist. Rust schützt vor vielem, aber nicht vor prozessweitem Zustand in fremdem Code und nicht davor, die falsche von zwei angebotenen Messungen zu nehmen.

**Betroffen:** `src/application/pipeline/anchor.rs`, `src/infrastructure/pdf/anchor.rs`

### TBZ-9 · Werte vereinheitlichen und prüfen

**Zwei Schritte ohne Modell.**

Nach der Extraktion greifen Regeln. Erst Vereinheitlichung: Kilogramm zu Gramm, Zentimeter zu Millimeter, Preise zu ganzen Rappen. Dann Prüfung: EAN-13-Prüfziffer rechnen, Plausibilitätsgrenzen, Pflichtfelder.

Eine kombinierte Massangabe wie `12,5 x 8,4 x 5,1 cm` steht im Katalog in einer einzigen Zelle und wird per Regel in Länge, Breite und Höhe zerlegt. Das ist bewusst keine Aufgabe für das Modell: Eine Zeichenkette an `x` zu trennen und in Millimeter umzurechnen ist deterministisch, und was deterministisch geht, sollte nicht geraten werden.

Der Grundsatz dahinter:

> **Ein Regelergebnis schlägt die Selbsteinschätzung des Modells, in beide Richtungen.**

Sagt das Modell „hohe Konfidenz" und die EAN-Prüfziffer stimmt nicht, gilt die Prüfziffer. Sagt das Modell „unsicher" und alle Regeln greifen sauber, steigt die Konfidenz. Damit hat die Konfidenz eine überprüfbare Grundlage statt einer behaupteten.

Befunde tragen einen Schweregrad: `Rejected` für unbrauchbar, `Suspect` für fragwürdig. Ein unlesbarer Wert wird gemeldet und **bleibt erhalten**, statt verworfen zu werden, denn der Prüfer soll sehen, was dastand.

**Betroffen:** `src/application/pipeline/normalise.rs`, `validate.rs`, `split_dimensions.rs`

### TBZ-10 und TBZ-11 · Protokoll und Fehlerbehandlung

Das Protokoll hält nicht nur fest, **wer** gehandelt hat, sondern auch **ob die Person selbst gehandelt hat oder ein Modell in ihrem Auftrag**. Ein vom Modell gelesener Wert ist keine Entscheidung der Person, und ein Protokoll, das beides gleich behandelt, wäre irreführend. Bei maschinellen Handlungen wird zusätzlich das Modell vermerkt.

An der HTTP-Grenze hat jede Fehlerantwort dieselbe Form:

```json
{ "error": { "code": "conflict", "message": "this document was already uploaded as diplomarbeit-test.pdf" } }
```

Statuscodes sind bewusst gewählt: 400, 404, 409, 413, 422, 500, 503. Interne Details werden geloggt, nie ausgeliefert. Die Ursachenkette bleibt über `#[source]` erhalten, damit im Log die vollständige Kette steht und beim Aufrufer nur, was er verwerten kann.

Im anfragebearbeitenden Code gibt es kein `unwrap()` und kein `expect()`. Beides ist in Tests erlaubt und beim Start, wo ein Fehlschlag den Prozess tatsächlich beenden soll.

**Betroffen:** `src/infrastructure/db/audit_log.rs`, `src/api/error.rs`

### Die Pipeline im Ganzen

![Die Extraktions-Pipeline](docs/images/pipeline.svg)

Die sechs Schritte sind feste Knoten, keine Agentenschleife. Das war eine bewusste Entscheidung: Die Reihenfolge steht vorher fest, und wo die Reihenfolge feststeht, ist eine Schleife, die sich selbst überlegt, was als Nächstes kommt, nur eine teurere Art, dasselbe zu tun.

| Knoten | Modell? | Warum |
|---|---|---|
| extract | ja | Layout und Tabellen lesen braucht ein Sprachmodell |
| anchor | nein | ein Zitat im PDF finden ist Textsuche |
| normalise | nein | Einheiten umrechnen ist Zeichenkettenverarbeitung |
| validate | nein | Prüfziffern und Grenzwerte sind Arithmetik |
| repair | nur bei Bedarf | läuft nur auf dem, was die Regeln nicht klären konnten |
| score | nein | verbindet Modellangabe mit Regelergebnis |

**Ein sauberes Dokument kostet genau einen Modellaufruf.** Das ist bei der Messung unten belegt.

---

## Sprint 1 Testing

Aus der Rückmeldung zur letzten Arbeit: *„Ab einer gewissen Komplexität erwarte ich Unit- und Integrationstests."* Das war berechtigt, und hier ist es von Anfang an berücksichtigt.

### Testsetup

Damit die Zahlen reproduzierbar sind, hier das vollständige Setup:

```bash
docker compose up -d       # PostgreSQL: 5442 Betrieb, 5443 Mock, 5444 Test

cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
PIMFLOW_TEST_DATABASE_URL=postgres://pimflow:pimflow@localhost:5444/pimflow_test cargo test
```

Die Testdatenbank liegt auf `tmpfs` und **jeder Test legt sein eigenes Schema an**. Die Tests sind damit voneinander unabhängig, in beliebiger Reihenfolge lauffähig und hinterlassen nichts. Ohne gesetzte `PIMFLOW_TEST_DATABASE_URL` überspringen sich die Integrationstests selbst und nur die Unit-Tests laufen.

### Ergebnis

Ausgeführt am 15.09.2026, Rust 1.97.1, macOS 15.6:

| Prüfung | Ergebnis | Dauer |
|---|---|---|
| `cargo fmt --check` | sauber | – |
| `cargo clippy -- -D warnings` | sauber, keine Warnung | – |
| Unit-Tests | **324 bestanden**, 0 fehlgeschlagen | 0,10 s |
| Integrationstests | **19 bestanden**, 0 fehlgeschlagen | 0,94 s |
| **Total** | **343 Tests, alle grün** | 1,04 s |

Verteilt über 39 Dateien. Die Schwerpunkte liegen dort, wo Fehler wehtun:

| Bereich | Tests |
|---|---|
| `domain/` (Regeln, Wertobjekte) | 100 |
| `application/` (Anwendungsfälle, Pipeline) | 99 |
| `infrastructure/claude/` (Modellanbindung) | 73 |
| `infrastructure/shopify/` (Vorarbeit Sprint 2) | 24 |
| `infrastructure/pdf/` (Fundstellensuche) | 12 |
| `config.rs` (Konfigurationsprüfung) | 9 |
| `infrastructure/storage/` (Dateiablage) | 7 |
| **Unit-Tests gesamt** | **324** |
| Integrationstests über HTTP | 19 |

**Dass 324 Unit-Tests in einer Zehntelsekunde durchlaufen, ist kein Zufall, sondern das Ergebnis der Architektur.** Sie brauchen weder Datenbank noch Netzwerk, weil die Fachlogik keines von beidem kennt. Wären die Regeln in den Handlern, bräuchte jeder dieser Tests einen Server.

### Was getestet wird

- **Grenzfälle statt Normalfälle.** Leere Eingabe, negatives Gewicht, überlanger Name, Komma statt Punkt, EAN mit falscher Prüfziffer.
- **Verhalten, nicht Implementierung.** Die Tests fragen, was herauskommt, nicht wie es zustande kam.
- **Feste Daten.** Keine Abhängigkeit von Uhrzeit oder Zufallsreihenfolge.
- **Die Modellantwort wird gegen eine aufgezeichnete Antwort geprüft**, nicht gegen einen Live-Aufruf. Ein Test, der die API ruft, prüft das Netz mit.

---

## Sprint 1 Review

### Die Messung

Der mit dem Kunden vereinbarte Testdatensatz ([demo/test.pdf](demo/test.pdf), SHA-256 `7930a9cf…5efd9`) enthält sechs Produkte mit je elf Feldern. **Die Sollwerte wurden von Hand aus dem Dokument abgelesen, nicht maschinell erzeugt**. Ein Massstab, den das Modell selbst erstellt hat, würde das Modell an sich selbst messen.

Zwei der 66 Felder sind bewusst leer: Sie stehen im Dokument nicht und müssen als fehlend erkannt werden, nicht erfunden.

Die Fixture wird über die Prüfsumme der Datei erkannt, nicht über den Dateinamen. Ein Name lässt sich jedem Upload geben, eine Prüfsumme nicht. Die Prüfsumme entscheidet dabei nicht, **ob** gemessen wird, sondern **wie das Ergebnis zu lesen ist**: Stimmt sie überein, sagt die Zahl, wie gut dieses Dokument gelesen wurde. Stimmt sie nicht, weist der Bericht aus, dass gegen den Massstab eines anderen Dokuments verglichen wurde, und die Zahl sagt dann, wie weit die beiden auseinanderliegen.

![Messung am Testdatensatz](docs/images/messung.svg)

**Gemessen am 15.09.2026** über `GET /api/documents/{id}/accuracy`:

| Kennzahl | Ergebnis |
|---|---|
| Erwartete Attributwerte | 66 |
| Korrekt extrahiert | **66** |
| Falsch | 0 |
| Fehlend | 0 |
| Erfunden | 0 |
| **Correctness** | **100,0 %** (Ziel: 99 %) |
| Produkte erwartet / erkannt | 6 / 6 |
| Werte mit belegter Fundstelle | 64 von 66 (96,97 %) |
| Modellaufrufe | 1 |
| Modell | `claude-haiku-4-5` |
| Tokens | 6 445 Eingabe, 3 041 Ausgabe |
| Dauer | 40,7 s |

Je Produkt:

| Produkt | Korrekt | Mit Fundstelle |
|---|---|---|
| Logitech MX Master 3S | 11 / 11 | 11 / 11 |
| Logitech MX Keys S | 11 / 11 | 11 / 11 |
| Logitech Brio 4K | 11 / 11 | 10 / 11 |
| Anker 737 Power Bank | 11 / 11 | 11 / 11 |
| Samsung T9 SSD 2TB | 11 / 11 | 10 / 11 |
| TP-Link Deco X50 | 11 / 11 | 11 / 11 |

**Die beiden Werte ohne Fundstelle sind genau die zwei Felder, die im Dokument nicht vorkommen**: `supplier_sku` bei der Brio 4K und `weight_grams` bei der Samsung T9. Beide wurden korrekt als fehlend gemeldet. Ein Feld, das nicht dasteht, hat nichts zu verankern.

Das ist mir das liebste Einzelergebnis der Messung. Nicht die 100 %, sondern diese zwei Lücken: Genau dort, wo ein Sprachmodell erfahrungsgemäss etwas Plausibles erfindet, hat es nichts geliefert.

### Was die Zahl nicht sagt

Ein ehrlicher Vorbehalt, und ich möchte ihn lieber selbst formulieren als im Kolloquium dazu gefragt werden:

**100 % an einem Dokument sind nicht 100 % im Betrieb.** Der Testdatensatz ist realistisch aufgebaut, aber es ist ein Dokument. Ein Katalog mit anderem Layout, schlechterem Druck oder einer Sprache, die das Modell seltener gesehen hat, kann zu anderen Ergebnissen führen. Eine belastbarere Aussage bräuchte Sollwerte für mehrere Dokumente; angelegt ist in Sprint 2 mit TBZ-21 zunächst nur die wiederholbare Messung gegen dieses eine.

Was die Zahl belegt, ist enger und trotzdem aussagekräftig: Die Pipeline liest einen realistischen Lieferantenkatalog ohne Fehler und ohne zu erfinden, und sie kann für 96,97 % der Werte zeigen, wo sie stehen.

**Bemerkenswert am Rande:** Die Extraktion lief mit `claude-haiku-4-5`, dem kleinsten Modell der Familie. Das war ursprünglich nicht so geplant, denn das Design sah Opus vor. Dass das kleinste Modell 100 % erreicht, spricht dafür, dass die Arbeit in der Pipeline steckt und nicht in roher Modellstärke. Für die Wirtschaftlichkeitsbetrachtung in Sprint 2 ist das der interessanteste Befund aus diesem Sprint.

### Sprint-Ziele gegen Ergebnis

| Ziel | Ergebnis | Nachweis |
|---|---|---|
| Dokument hochladbar | erreicht | `POST /api/documents`, 19 Integrationstests |
| Produktdaten ausgelesen | erreicht | 6 von 6 Produkten, 66 von 66 Feldern |
| Werte vereinheitlicht und geprüft | erreicht | Gewichte in Gramm, Masse in Millimetern, Preise in Rappen; EAN-Prüfziffer gerechnet |
| Fundstelle nachweisbar | erreicht | 64 von 66 Werten mit Seite und Rechteck |
| Alles über die API vorführbar | erreicht | Vorführung zur ZP1 über `curl` |

**Alle 51 Story Points abgeschlossen. Alle elf Tickets erfüllen die Definition of Done.**

### Das Ergebnis am Sprint-Ende

![Linear-Board am Sprint-1-Ende](docs/images/board-sprint1-ende.png)

*Dasselbe Board am Ende von Sprint 1. Alle elf Tickets stehen auf `Done`, die vollen 51 Story Points sind abgeschlossen. Im Aktivitätsprotokoll rechts: „Milestone Sprint 1 · Fundament und Extraktion completed · Oct 8".*

Gegenüber dem [Commitment vom Sprint-Start](#das-commitment-am-sprint-start) hat sich am Umfang nichts verändert: dieselben elf Tickets, dieselben 51 Punkte, keine Verschiebung in einen späteren Sprint und keine nachträgliche Aufnahme. Das ist die Aussage, die sich erst aus den beiden Screenshots nebeneinander ergibt.

Der Milestone wurde am **8. Oktober** abgeschlossen, drei Tage vor dem geplanten Sprint-Ende am 11. Oktober. Die Zeitreserve stammt überwiegend aus TBZ-7, das sich durch das erzwungene Antwortschema als leichter erwies als geschätzt; sie wurde durch den Mehraufwand bei TBZ-8 (pdfium) teilweise wieder aufgebraucht. Die Gegenüberstellung von Schätzung und Wirklichkeit steht in der [Retrospektive](#schätzung-gegen-wirklichkeit).

---

## Zwischenpräsentation 1

**Termin:** 19.10.2026, 11:30 – 12:00 Uhr
**Teilnehmende:** Corrado Parisi (Schulexperte), Andrej Birka (Firmenexperte)
**Form:** Sprint Review, bei dem Sprint Backlog, Fortschritt und umgesetzte Funktionen gemeinsam durchgegangen werden

**Geplanter Ablauf**

| # | Schritt | Befehl |
|---|---|---|
| 1 | Sprint Backlog und Burndown aus Linear | – |
| 2 | Dokument hochladen | `./demo.sh upload ../test.pdf` |
| 3 | Auslesen lassen | `./demo.sh extract` |
| 4 | Vorschläge mit Fundstellen zeigen | `./demo.sh show` |
| 5 | Gegen die Sollwerte messen | `./demo.sh accuracy` |
| 6 | Abweichung von der Sprint-Reihenfolge begründen | – |
| 7 | Ausblick auf Sprint 2 | – |

Die Vorführung kommt bewusst früh. Das ist die Konsequenz aus der Rückmeldung zur letzten Präsentation: *„Ich würde die Demo früher zeigen. Das funktionierende Erlebnis ist dein stärkster Beleg."*

Die Schritte 2 bis 5 laufen über [`demo/sprint-1/demo.sh`](demo/sprint-1/demo.sh). Das Skript fügt der Anwendung nichts hinzu: Es ruft dieselben HTTP-Endpunkte auf, die ab Sprint 3 auch die Oberfläche benutzt, und druckt vor jedem Schritt den `curl`-Aufruf, den es absetzt. Die Aufbereitung der Antwort liegt bewusst in einer eigenen Datei ([`formatiere.py`](demo/sprint-1/formatiere.py)), damit beim Vorführen sichtbar bleibt, welcher Teil die API aufruft und welcher nur formatiert.

**Vorbereitung vor dem Termin**

```bash
cd pimflow-backend && docker compose up -d && cargo run   # Server auf :8080
cd diplomarbeit/demo/sprint-1 && ./demo.sh reset          # sauberer Ausgangszustand
```

Der Schritt `extract` ruft das Sprachmodell und dauert rund 40 Sekunden. Er braucht eine Internetverbindung und einen gültigen `ANTHROPIC_API_KEY`. Fällt beides aus, bleibt die Messung aus Schritt 5 trotzdem vorführbar, solange das Dokument aus einem früheren Durchlauf noch vorhanden ist.

### Wie es gelaufen ist

Der Ablauf ist aufgegangen wie geplant. Die Vorführung lief durch, und die beiden Teile, auf die es mir ankam, kamen an: der Fundstellen-Nachweis über `show` und die Messung über `accuracy`.

**Beide Experten waren zufrieden.** Es gab keine Beanstandung an Inhalt, Umfang oder Vorgehen.

Zwei Punkte habe ich selbst angesprochen, bevor jemand danach fragen konnte: die gedrehte Sprint-Reihenfolge und den Vorbehalt, dass 100 % an einem Dokument nicht 100 % im Betrieb sind. Nachgefragt wurde zu beiden nichts mehr. Einen Einwand, den man kommen sieht, formuliert man offenbar besser selbst.

### Rückmeldung

**Fokus auf das Wichtigste.** Der einzige inhaltliche Hinweis, und er kam als Warnung statt als Kritik: Der Umfang ist ambitioniert, und wer sich überschätzt, bekommt am Ende nicht alles durch. Die Konsequenz heisst priorisieren statt verbreitern. Was auf ein Bewertungskriterium einzahlt, wird zuerst fertig. Der Rest ist Ausblick und kein Rückstand.

**„Make it work, make it nice, make it fast."** Corrados Leitlinie. Der ganze Inhalt des Satzes steckt in der Reihenfolge:

| Phase | Was zählt | Wo im Projekt |
|---|---|---|
| **work** | es tut, was es soll, und das ist belegt | Sprint 1: Extraktion, Fundstelle, Messung |
| **nice** | brauchbar für den Menschen, der entscheidet | Sprint 3: Oberfläche, Prüfsitzung |
| **fast** | schnell genug für den Betrieb | zuletzt, und nur wo gemessen zu langsam |

Das deckt sich mit dem, was in Sprint 1 tatsächlich passiert ist. Erst lief die Pipeline und war gemessen, dann kam alles andere. Dass `claude-haiku-4-5` statt Opus genügt, war ein Messergebnis und keine Vorannahme. Eine Optimierung vor der Messung wäre an der falschen Stelle gelandet.

**Die pdfium-Anbindung soll ordentlich dokumentiert werden.** Wir sind im Gespräch darauf gekommen, dass hier eine C-Bibliothek eingebunden ist, und Corrado meinte, das gehöre sauber beschrieben, nicht nur das Ergebnis.

Da hat er recht. Der Satz „das Modell nennt das Zitat, pdfium misst das Rechteck" stimmt zwar, verschweigt aber die Arbeit dazwischen. Zwischen Zitat und fertigem Rechteck liegen mehrere Rechenschritte, und jeden einzelnen davon habe ich zuerst falsch gemacht. Gemerkt habe ich es immer erst, wenn das Rechteck an der falschen Stelle sass.

### Massnahmen

| # | Massnahme | Wann | Stand |
|---|---|---|---|
| 1 | Beim Sprint-2-Planning jedes Ticket gegen ein Bewertungskriterium prüfen | Sprint 2 | umgesetzt |
| 2 | „make it work, make it nice, make it fast" als Leitlinie aufnehmen | beim Schreiben | umgesetzt |
| 3 | Eigener Abschnitt zur pdfium-Rechnung, Schritt für Schritt | beim Schreiben | umgesetzt, siehe [Durchführung](#von-der-textstelle-zum-rechteck-die-anbindung-von-pdfium-im-detail) |
| 4 | Umfang bei ZP2 erneut gegen den verbleibenden Zeitraum spiegeln | 16.11.2026 | offen |

---

## Sprint 1 Retrospektive

> „It's like driving a car at night. You only see as far as your headlights, but you make the whole trip that way."
> E. L. Doctorow[^doctorow]

Das trifft, wie dieser Sprint tatsächlich gelaufen ist. Am Anfang wusste ich nicht, ob ein Modell einen Lieferantenkatalog zuverlässig liest, und ich wusste auch nicht, wie das Ganze am Ende aussehen würde. Also habe ich nicht den ganzen Weg geplant, sondern den nächsten Schritt: erst die Architektur einfach halten, dann ein Dokument hochladen, dann einmal extrahieren, dann die Fundstelle. Jeder Schritt hat gezeigt, wo der nächste liegt.

Es ist dasselbe Argument wie „make it work, make it nice, make it fast", nur von der anderen Seite gesehen: Beide Sätze sagen, dass die Reihenfolge die Arbeit macht.

### Was gut lief

- **Die Architekturentscheidung hat sich sofort ausgezahlt.** 324 Unit-Tests ohne Datenbank in 0,10 Sekunden bedeuten, dass ich sie tatsächlich bei jeder Änderung laufen lasse. Ein Testlauf, der eine Minute dauert, wird übersprungen.
- **Die Trennung von Modell und Regel war richtig.** Alles, was deterministisch geht, geht deterministisch. Das Modell macht genau einen Schritt.
- **Der Fundstellen-Nachweis funktioniert und ist das stärkste Argument der Arbeit.** Er beantwortet die Frage, die bei jedem KI-Projekt zuerst kommt.
- **Testdatensatz und Sollwerte vor der Messung festgelegt.** Damit ist die Messung ein Nachweis und keine nachträgliche Rechtfertigung.

### Was schwierig war

- **pdfium.** Prozessweiter Zustand, keine zweite Bindung, und eine Fehlermeldung, die auf ein Speicherproblem hindeutete. Der Fehler trat nur im parallelen Testlauf auf, was die Suche verlängert hat. Gekostet: etwa ein halber Tag.
- **Der erste Schnitt der Ports war zu fein.** Traits mit fünfzehn Methoden, von denen drei gebraucht wurden. Neu geschnitten aus der Sicht des Anwendungsfalls statt aus der Sicht der Tabelle.
- **Die Textsuche musste unschärfer werden als gedacht.** Ein PDF setzt Leerzeichen und Zeilenumbrüche nach Layout, nicht nach Text. Ohne Normalisierung des Leerraums fand die Suche korrekte Zitate nicht wieder.

### Schätzung gegen Wirklichkeit

| Ticket | Geschätzt | Gefühlter Aufwand | Abweichung |
|---|---|---|---|
| TBZ-8 Fundstelle belegen | 8 | ~10 | zu niedrig, pdfium war unbekanntes Gebiet |
| TBZ-3 Schichtenarchitektur | 3 | ~5 | zu niedrig, Ports zweimal geschnitten |
| TBZ-7 Extraktion | 8 | ~7 | leicht zu hoch, das Schema hat viel abgenommen |
| übrige acht Tickets | 32 | ~32 | zutreffend |

**Muster:** Ich unterschätze konsequent Aufgaben mit einer Technologie, die ich noch nicht kenne, und schätze Vertrautes zuverlässig. Bei pdfium war nicht die Aufgabe schwer, sondern das Verhalten der Bibliothek unbekannt.

**Massnahme für Sprint 2:** Für jede Story mit unbekannter Technologie wird ein Punkt Aufschlag eingeplant, oder eine Zeitbox zur Erkundung vorgeschaltet. Betrifft in Sprint 2 vor allem die Bildrecherche, wo die serverseitige Websuche neu ist.

### Was ich mitnehme

**Wo etwas herkommt, ist wichtiger als wie sicher es wirkt.** Ein Modell mit „hoher Konfidenz" sagt nur, dass es zu seiner Antwort steht. Ein Zitat, das im Dokument wiedergefunden wird, ist ein Beleg. Der ganze Aufbau der Pipeline folgt aus diesem Unterschied.

**Was deterministisch geht, sollte nicht geraten werden.** Eine EAN-Prüfziffer ist Arithmetik. Eine Masszerlegung ist Zeichenkettenverarbeitung. Beides an ein Modell zu geben, kostet Geld und macht das Ergebnis unprüfbar.

**Eine C-Bibliothek bringt eigene Regeln mit**, unabhängig davon, wie sicher die Sprache darüber ist. Rust schützt vor vielem, aber nicht vor prozessweitem Zustand in fremdem Code.

---

## Sprint 1 Fazit

**Das Fundament steht, und es steht belegt.**

Ein Lieferantendokument geht hinein, strukturierte Produktvorschläge kommen heraus, und zu fast jedem Wert lässt sich zeigen, wo er im Dokument steht. Am vereinbarten Testdatensatz wurden 66 von 66 Attributwerten korrekt erkannt, ohne einen erfundenen Wert.

Was mir an diesem Sprint am meisten gefällt, ist nicht die Zahl. Es sind die zwei Felder, die das Modell **nicht** geliefert hat. Genau dort, wo ein Sprachmodell normalerweise etwas Plausibles hinschreibt, kam nichts, weil im Dokument nichts stand.

Sichtbar ist davon bisher nichts. Es gibt keine Oberfläche, nur API-Antworten in JSON. Aber der Teil mit dem echten Risiko ist erledigt und gemessen, und das war der Zweck dieses Sprints.

**Als Nächstes:** In Sprint 2 wird die Extraktion gehärtet, das Produktbild kommt dazu, und ein freigegebenes Produkt findet seinen Weg in den Shopify-Shop.

---
---

# Sprint 2: Qualität, Bilder und Shop

**12.10. – 08.11.2026 · 4 Wochen · 10 Tickets · 55 Story Points**

## Sprint 2 Planung

**Sprint Goal**

> Ein geprüftes Produkt gelangt mitsamt Produktbild in den Shopify-Shop, und die Güte der Extraktion ist an einem definierten Testdatensatz gemessen.

**Umfang:** weiterhin ausschliesslich Backend, KI und Shopify. Die einzige sichtbare Oberfläche ist der Shopify-Shop selbst. Er wird nicht gebaut, sondern über seine API befüllt.

### Was ich mir vorgenommen habe

Sprint 1 hat gezeigt, dass die Extraktion trägt. Drei Fragen blieben offen:

1. Hält das Leitprinzip auch auf der menschlichen Seite? Korrigieren, freigeben, ablehnen: als API-Endpunkte, mit Protokoll und ohne Hintertür.
2. Findet eine maschinelle Suche ein Produktbild, das als **Beleg** taugt und nicht bloss ein ähnliches Foto von irgendwo ist?
3. Übersteht ein freigegebenes Produkt den Weg in einen echten Shop, ohne dass der Shop zur zweiten Wahrheit wird?

Die zweite Frage war das Risiko dieses Sprints. Bei der Extraktion liegt das Dokument vor und muss gelesen werden; bei der Bildsuche muss erst gefunden werden, was es überhaupt zu lesen gibt.

### User Stories

| Ticket | Story | Priorität | SP | Status |
|---|---|---|---|---|
| [TBZ-13](https://linear.app/ambit-iq/issue/TBZ-13) | Fehlgelesene Werte gezielt nachbessern | Must | 5 | Erledigt |
| [TBZ-14](https://linear.app/ambit-iq/issue/TBZ-14) | Bei unbrauchbarer Antwort auf ein stärkeres Modell wechseln | Must | 3 | Erledigt |
| [TBZ-15](https://linear.app/ambit-iq/issue/TBZ-15) | Einzelne Werte korrigieren oder verwerfen | Must | 5 | Erledigt |
| [TBZ-16](https://linear.app/ambit-iq/issue/TBZ-16) | Eine Dokumentprüfung als Sitzung führen | Must | 5 | Erledigt |
| [TBZ-17](https://linear.app/ambit-iq/issue/TBZ-17) | Geprüftes Produkt in den Stammdatenspeicher übernehmen | Must | 5 | Erledigt |
| [TBZ-18](https://linear.app/ambit-iq/issue/TBZ-18) | Produktbild auf der Herstellerseite suchen | Must | 8 | Erledigt |
| [TBZ-19](https://linear.app/ambit-iq/issue/TBZ-19) | Vorgeschlagenes Bild bestätigen, ersetzen oder hochladen | Must | 5 | Erledigt |
| [TBZ-20](https://linear.app/ambit-iq/issue/TBZ-20) | Freigegebenes Produkt in Shopify anlegen | Must | 8 | Erledigt |
| [TBZ-21](https://linear.app/ambit-iq/issue/TBZ-21) | Güte der Extraktion messen | Must | 8 | Erledigt |
| [TBZ-22](https://linear.app/ambit-iq/issue/TBZ-22) | Wirtschaftlichkeit der Lösung bewerten | Must | 3 | Erledigt |

**Total: 55 Story Points**

### Das Commitment am Sprint-Start

![Linear-Board am Sprint-2-Start](docs/images/board-sprint2-start.png)

*Cycle 2 in Linear zu Beginn von Sprint 2: die zehn Sprint-2-Tickets TBZ-13 bis TBZ-22 mit zusammen 55 Story Points auf `Todo`. Zusätzlich im Cycle stehen die vier Sprint-1-Tickets TBZ-9 bis TBZ-12, deren Erledigt-Status zum Cycle-Wechsel noch nicht nachgetragen war und die deshalb mitwanderten; daher zeigt die Kopfzeile 69 Punkte.*

Beispielhaft wieder die Story-Form, in der alle Tickets im Backlog stehen:

> **TBZ-18 · Produktbild auf der Herstellerseite suchen**
>
> **Als** Fachmitarbeiter im Produktdatenmanagement
> **möchte ich** dass zu jedem Produkt ein Bild auf der offiziellen Herstellerseite gesucht wird
> **damit** ich es nicht selbst zusammensuchen muss.
>
> **Akzeptanzkriterien**
> - Die Domäne der Marke wird ermittelt; ohne Marke findet keine Suche statt
> - Die Suche ist auf die ermittelte Domäne beschränkt
> - Die Fundseite muss auf der Herstellerdomäne oder einer Unterdomäne liegen
> - Ähnlich aussehende Fremddomänen (`hersteller.com.shop.example`) werden abgelehnt
> - Die Bilddatei selbst darf auf einem CDN liegen, muss aber über `https` erreichbar sein
> - Ist kein Bild eindeutig zuordenbar, wird **keines** vorgeschlagen
> - Jede Suche ist zeitlich begrenzt; danach übernimmt einmalig ein stärkeres Modell
> - Die Bildsuchen aller Produkte eines Dokuments laufen nebenläufig, nicht nacheinander
> - Bild und Fundseite werden gemeinsam gespeichert

Alle zehn Tickets stehen in dieser Form im Linear-Board, jedes mit seinen Akzeptanzkriterien.

![Burndown Sprint 2](docs/images/burndown-sprint2.svg)

*Burndown über die zehn Sprint-2-Tickets: Der Verlauf ist stufiger als in Sprint 1, weil die Arbeit an mehreren Tickets parallel lief und der Status jeweils gebündelt nachgezogen wurde. Am Ende des Sprints sind alle 55 Punkte fachlich abgeschlossen; bei dreien davon (TBZ-19, TBZ-21, TBZ-22) wurde der Status am Montag nach Sprint-Ende nachgezogen, was im Linear-Cycle sichtbar ist. Der Cycle in Linear weist zusätzlich die vier Sprint-1-Tickets aus, deren Statuswechsel in diesen Zeitraum fiel; sie gehören nicht zum Umfang dieses Sprints und stehen deshalb nicht in dieser Kurve.*

---

## Sprint 2 Durchführung

### TBZ-13 und TBZ-14 · Die Pipeline bekommt zwei Auswege

**Nachgebessert wird gezielt, eskaliert wird nach Fähigkeit.**

Nur Befunde vom Schweregrad `Rejected` lösen eine Nachbesserung aus, und die Anfrage enthält ausschliesslich die beanstandeten Felder mit dem jeweiligen Problem, nicht das ganze Dokument. Nach der Antwort laufen die Regeln erneut, und eine gescheiterte Nachbesserung lässt den Durchlauf nicht scheitern. Auf einem sauberen Dokument bleibt es damit bei genau einem Modellaufruf; die Messung unten weist das aus („Nachbesserungen: 0 von 0 angefragt").

Die zweite Absicherung ist der Modellwechsel: Eine abgeschnittene oder unlesbare Antwort eskaliert auf das stärkere Modell. Ein Zeitfehler oder abgelehnte Zugangsdaten eskalieren bewusst **nicht**, denn ein grösseres Modell würde daran nichts ändern. Beide Modelle sind über die Umgebung konfigurierbar; im Betrieb liest `claude-haiku-4-5`, eskaliert wird auf `claude-sonnet-5`.

**Betroffen:** `src/application/pipeline/mod.rs`, `src/infrastructure/claude/extractor.rs`, `src/config.rs`

### TBZ-15, TBZ-16 und TBZ-17 · Der menschliche Teil

**Drei Tickets, ein Prinzip: Die Entscheidung gehört dem Menschen, und sie bleibt ihm zurechenbar.**

„Das ist falsch" und „das muss anders lauten" sind zwei verschiedene Aussagen und werden getrennt festgehalten (`Replaced` / `Dismissed`). Der ausgelesene Wert bleibt in beiden Fällen neben der Korrektur erhalten, sonst liesse sich später nicht belegen, wie oft die Extraktion danebenlag.

Die Prüfung eines Dokuments ist eine **Sitzung**: eröffnet mit Person und Zeitpunkt, der Fortschritt als „entschieden von gesamt" abfragbar, und abgeschlossen erst, wenn jedes Produkt entschieden ist. Ein vorzeitiger Abschluss wird mit HTTP 422 abgewiesen, eine Änderung an einem bereits entschiedenen Vorschlag mit HTTP 409.

Die Freigabe schreibt in den **nur einfügenden** Speicher. Eine bereits vorhandene EAN wird dabei nicht zum gescheiterten Schreibvorgang, sondern zum Konflikt, der das haltende Produkt benennt. Die übrigen akzeptierten Werte landen trotzdem. Es gibt keinen Endpunkt, der ein freigegebenes Produkt ändert oder löscht.

**Betroffen:** `src/application/review_proposal.rs`, `review_run.rs`, `src/domain/run.rs`, `proposal.rs`

### TBZ-18 · Produktbild auf der Herstellerseite suchen

**Das Herzstück dieses Sprints, und der Umweg, der ihn geprägt hat.**

![Die Bildsuche](docs/images/bildsuche.svg)

Der erste Ansatz war eine Websuche: Das Modell bekommt Suchtreffer und liefert eine Bildadresse. An einem Satz von sieben Artikeln, mit dem die Suche während der Entwicklung erprobt wurde, fand das **3 von 7**. Der Grund ist kein Modellversagen: Ein Suchtreffer kennt die **Wörter** einer Seite, aber fast nie die **Adresse des Bildes** darauf.

Der Umbau: suchen, dann die gefundene Seite **selbst abrufen** und ihr Markup lesen: `og:image`, `img`-Quellen, notfalls weiter in die Galerie. Gleiches Modell, gleiche Artikel: **6 von 7**. Die Erkenntnis dahinter ist die wichtigste dieses Sprints: Suchen ist Lesen *über* eine Seite, Abrufen ist Lesen *der* Seite.

Quer dazu zwei Begrenzungen. Erstens arbeitet zuerst das kleinere Modell, und nur ein Artikel, an dem es scheitert, kostet das grössere (`claude-sonnet-5`, Eskalation auf `claude-opus-5`). Zweitens bekommt ein Durchlauf **begrenzte Zeit**: Eine Suche, die sich immer weiter fortsetzt, kann jedes einzelne Request-Timeout überdauern und trotzdem nichts liefern. Eine tat genau das und beschäftigte sich 60 Sekunden, während fünf fertige Produkte auf sie warteten. Seither wird ein Durchlauf abgegeben statt abgewartet. Bei der Messung am 10.12. griff genau dieser Mechanismus: Der Durchlauf zum TP-Link-Router wurde nach 25 Sekunden an das stärkere Modell abgegeben, und am Ende trugen 6 von 6 Produkten ein Bild.

Ob ein gefundenes Bild **angenommen** wird, entscheidet kein Modell, sondern eine Regel über zwei Adressen: Die Fundseite muss auf der Herstellerdomäne oder einer Unterdomäne liegen, ähnlich aussehende Fremddomänen werden abgelehnt. Die Bilddatei selbst darf auf einem CDN liegen. Anker etwa liefert die Fotos der eigenen Produktseiten über ein Shopify-CDN aus, und genau dieser Fall trat am Testdatensatz auf. Entscheidend ist, dass die **Seite** dem Hersteller gehört, denn sie macht das Bild zu seinem. Ist nichts eindeutig zuordenbar, wird nichts vorgeschlagen.

Alle Produkte eines Dokuments suchen **gleichzeitig**, denn kein Bild hängt vom anderen ab.

**Betroffen:** `src/application/find_product_image.rs`, `image_provenance.rs`, `attach_images.rs`, `src/infrastructure/claude/image_finder.rs`, `page_reader.rs`

### TBZ-19 · Vorgeschlagenes Bild bestätigen, ersetzen oder hochladen

**Wer selbst setzt, steht dafür ein.**

Ein selbst gesetztes Bild wird nicht an die Herstellerdomäne gebunden. Die Regel existiert, damit eine **maschinelle** Suche kein fremdes Foto als Beleg ausgibt; ein Mensch, der eine Adresse einträgt, hat entschieden. Das Protokoll hält fest, welcher der beiden Fälle vorliegt.

Beim Upload gelten dieselben Grundsätze wie beim PDF in Sprint 1: Das Format wird an den Magic Bytes erkannt, nicht am gemeldeten Content-Type; über 8 MB wird mit HTTP 413 abgewiesen; Dateinamen, die aus dem Verzeichnis herausführen, ebenso. Ein verworfenes Bild bleibt gespeichert und wird nur nie veröffentlicht. Ein Vorschlag, dessen Bild einfach gelöscht würde, wäre später nicht mehr von einem zu unterscheiden, für den nie gesucht wurde.

**Betroffen:** `src/application/review_proposal.rs`, `src/infrastructure/storage/`, `src/api/handlers/images.rs`

### TBZ-20 · Freigegebenes Produkt in Shopify anlegen

**Ein Fehlschlag beim Shop lässt die Freigabe nicht scheitern.**

![Von der Freigabe in den Shop](docs/images/freigabe-shop.svg)

Der Stammdatenspeicher ist die Quelle, der Shop eine Kopie, und nichts, was der Shop sagt, wird zurückgelesen. Übertragen werden Titel, Marke, Beschreibung, EAN, Preis, Artikelnummer und Gewicht; die Masse gehen als Metafelder unter eigenem Namensraum mit, denn ein Feld, das mangels Platz verworfen würde, wäre für jeden künftigen Kanal verloren.

Drei Dinge, die der Shopify-Anbindung ihre Form gegeben haben:

- **Shopify teilt ein Produkt in Produkt und Variante**, also sind es zwei Aufrufe. Ein Produkt, das nur den ersten überstanden hat, ist trotzdem im Shop. Deshalb meldet der Variantenaufruf seinen Fehlschlag eigenständig, statt unterzugehen.
- **Fachliche Ablehnungen kommen mit HTTP 200.** Die GraphQL-API antwortet freundlich und verweigert im Inhalt. Die Antwort wird deshalb gelesen, nicht nur ihr Status.
- **Ein unerreichbarer Shop wird festgehalten statt beklagt.** Die Freigabe ist die Entscheidung einer Person; ob der Shop eine Sekunde später erreichbar war, ist eine andere Tatsache. Ein Fehlschlag wird mit Begründung gespeichert und ist über `GET /api/publications/failed` abfragbar. Das ist die ehrliche Antwort auf „ist alles im Shop?", die eine vorbeiscrollende Logzeile nicht geben kann.

Das Zugangstoken erscheint in keiner Log-Ausgabe.

**Betroffen:** `src/infrastructure/shopify/`, `src/application/publish_product.rs`

### TBZ-21 und TBZ-22 · Messen und rechnen

Die Messung aus Sprint 1 wurde zur festen Einrichtung: Das Test-PDF liegt als Fixture im Repository, die Sollwerte daneben, und erkannt wird das Dokument an seiner SHA-256-Prüfsumme. Die Oberfläche bietet die Messung für jedes gelesene Dokument an und schreibt dazu, woran gemessen wurde: Gehören die Sollwerte nicht zum Dokument, steht über dem Bericht, dass gegen einen fremden Massstab verglichen wurde. Das Ergebnis steht im [Review](#sprint-2-review).

Für die Wirtschaftlichkeitsbetrachtung liegt die Datengrundlage seit Sprint 1 vor: Zu jeder Extraktion werden Token, Modellaufrufe und Dauer gespeichert. Die Betrachtung selbst steht im Kapitel [Wirtschaftlichkeitsbetrachtung](#wirtschaftlichkeitsbetrachtung).

---

## Sprint 2 Testing

Das Setup ist unverändert gegenüber [Sprint 1](#testsetup): drei Datenbanken in Docker, die Testdatenbank auf `tmpfs`, jeder Test mit eigenem Schema.

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
PIMFLOW_TEST_DATABASE_URL=postgres://pimflow:pimflow@localhost:5444/pimflow_test cargo test
```

### Ergebnis

Ausgeführt am 10.12.2026, Rust 1.98.1, macOS 15.6:

| Prüfung | Ergebnis | Dauer |
|---|---|---|
| `cargo fmt --check` | sauber | – |
| `cargo clippy -- -D warnings` | sauber, keine Warnung | – |
| Unit-Tests | **332 bestanden**, 0 fehlgeschlagen | 0,09 s |
| Integrationstests | **19 bestanden**, 0 fehlgeschlagen | 0,92 s |
| **Total** | **351 Tests, alle grün** | 1,01 s |

| Bereich | Sprint 1 | Sprint 2 |
|---|---|---|
| `domain/` | 100 | 100 |
| `application/` | 99 | 103 |
| `infrastructure/claude/` | 73 | 73 |
| `infrastructure/shopify/` | 24 | 26 |
| `infrastructure/pdf/` | 12 | 12 |
| `infrastructure/storage/` | 7 | 9 |
| `config.rs` | 9 | 9 |
| **Unit-Tests gesamt** | **324** | **332** |
| Integrationstests über HTTP | 19 | 19 |

Der Zuwachs sieht klein aus, acht Tests für zehn Tickets. Das hat einen Grund, der zur Ehrlichkeit dieser Tabelle gehört: Ein grosser Teil der Sprint-2-Logik war in Sprint 1 bereits als Vorarbeit entstanden und mitgetestet, sichtbar damals an den 73 Tests der Modellanbindung und den 24 des Shopify-Clients. Gezählt wird hier der Stand des Repositories, nicht die Arbeit eines Kalendermonats.

Dass die Zahlen vom 10.12. stammen und nicht vom Sprint-Ende, ist unschädlich: Sprint 3 ist ausschliesslich Oberfläche und fügt dem Backend keine fachlichen Regeln hinzu, der gemessene Stand ist der Stand von Sprint 2.

---

## Sprint 2 Review

### Die Messung

Für diese Fassung der Dokumentation wurde die Messung am **10.12.2026** über `GET /api/documents/{id}/accuracy` wiederholt; die Vorführung zur ZP2 am 16.11.2026 zeigte dieselben Kennwerte live.

| Kennzahl | Ergebnis |
|---|---|
| Erwartete Attributwerte | 66 |
| Korrekt extrahiert | **66** |
| Falsch / Fehlend / Erfunden | 0 / 0 / 0 |
| **Correctness** | **100,0 %** (Ziel: 99 %) |
| Werte mit belegter Fundstelle | 64 von 66 (96,97 %) |
| Produkte erwartet / erkannt | 6 / 6 |
| Modellaufrufe | 1 |
| Nachbesserungen | 0 von 0 angefragt |
| Eskaliert | nein |
| Modell | `claude-haiku-4-5` |
| Tokens | 6 445 Eingabe, 2 796 Ausgabe (am 15.09.: 3 041 Ausgabe; die Ausgabelänge schwankt leicht zwischen Durchläufen, das Ergebnis nicht) |
| Dauer | 77,4 s gesamt, davon rund 24 s Lesen; der Rest ist die Bildsuche |

Die beiden Werte ohne Fundstelle sind unverändert die zwei Felder, die im Dokument nicht vorkommen und korrekt als fehlend gemeldet wurden.

### Das Bild zu jedem Produkt

Neu gegenüber Sprint 1: Dieselbe Extraktion sucht zu jedem Produkt ein Bild: **6 von 6 gefunden**, jedes von der Seite des Herstellers.

| Produkt | Bilddatei liegt auf |
|---|---|
| Logitech MX Master 3S | `resource.logitech.com` |
| Logitech MX Keys S | `resource.logitech.com` |
| Logitech Brio 4K | `resource.logitech.com` |
| Anker 737 Power Bank | `cdn.shopify.com`, verlinkt von der Produktseite auf `anker.com` |
| Samsung T9 SSD 2TB | `images.samsung.com` |
| TP-Link Deco X50 | `static.tp-link.com` |

Der Anker-Fall ist der Beleg für die Regel aus TBZ-18: Die Datei darf auf einem CDN liegen, solange die **Fundseite** dem Hersteller gehört.

**Die Suche ist nicht deterministisch.** Über mehrere Durchläufe schwankte das Ergebnis am Testdatensatz zwischen 5 und 6 von 6. Das ist kein Fehler, sondern die Regel bei der Arbeit: Ein Bild, das in einem Durchlauf nicht eindeutig zuordenbar war, wird nicht vorgeschlagen, und der manuelle Weg aus TBZ-19 steht offen.

### Was die Zahl nicht sagt

Der Vorbehalt aus Sprint 1 gilt unverändert, und er ist eher grösser geworden als kleiner: TBZ-21 hat die Messung wiederholbar gemacht, aber nicht breiter. Sollwerte liegen weiterhin nur für das eine vereinbarte Dokument vor, und auch die Bildsuche ist an den sechs Produkten dieses einen Dokuments bemessen. Was die Zahlen belegen, ist eng: Dieses Dokument wird fehlerfrei gelesen, und zu diesen Produkten findet die Suche Herstellerbilder. Mehr behaupten sie nicht.

### Sprint-Ziele gegen Ergebnis

| Ziel | Ergebnis | Nachweis |
|---|---|---|
| Werte korrigierbar, Prüfung als Sitzung | erreicht | `Replaced`/`Dismissed` über die API, Abschluss erst nach letzter Entscheidung (HTTP 422 davor) |
| Freigabe in den Stammdatenspeicher | erreicht | insert-only, EAN-Konflikt benennt das haltende Produkt (HTTP 409) |
| Produktbild von der Herstellerseite | erreicht | 6 von 6 am Testdatensatz, Annahme als nachrechenbare Regel |
| Produkt samt Bild im Shop | erreicht | ZP2-Demo am 16.11.: 6 freigegeben, 6 im Storefront sichtbar |
| Correctness gemessen | erreicht | 100,0 % am 10.12.2026, Ziel 99 % |

**Alle 55 Story Points abgeschlossen. Alle zehn Tickets stehen in [Linear](https://linear.app/ambit-iq) auf `Done` und erfüllen die Definition of Done.**

### Das Ergebnis am Sprint-Ende

![Linear-Board am Sprint-2-Ende](docs/images/board-sprint2-ende.png)

*Cycle 2 am Ende von Sprint 2, rechts der Verlauf vom 12.10. bis 8.11.: 53 von 69 Punkten im Cycle abgeschlossen. Sieben der zehn Sprint-2-Tickets schlossen innerhalb des Cycles; die übrigen drei (TBZ-19, TBZ-21, TBZ-22) wurden am Montag nach Cycle-Ende auf `Done` gestellt und von Linear in den Folge-Cycle übertragen. Der Rest des Cycle-Umfangs sind die mitgewanderten Sprint-1-Tickets. Am Umfang der zehn committeten Tickets hat sich während des Sprints nichts geändert.*

---

## Zwischenpräsentation 2

**Termin:** 16.11.2026
**Teilnehmende:** Corrado Parisi (Schulexperte), Andrej Birka (Firmenexperte)
**Form:** Sprint Review mit Live-Demo, erstmals mit sichtbarem Ergebnis ausserhalb der API: dem Shop

**Geplanter Ablauf**

| # | Schritt | Befehl |
|---|---|---|
| 1 | Stand, Board und Burndown aus Linear | – |
| 2 | Leeren Shop zeigen | – |
| 3 | Dokument hochladen und auslesen, Bildsuche läuft mit | `./demo.sh upload ../test.pdf` · `./demo.sh extract` |
| 4 | Vorschläge mit Fundstellen und Bild-Links zeigen | `./demo.sh show` |
| 5 | Freigeben, 6 Produkte erscheinen im Shop | `./demo.sh approve` |
| 6 | Gegen die Sollwerte messen | `./demo.sh accuracy` |
| 7 | Herausforderung Bildsuche: der Zugang entscheidet | – |
| 8 | Ausblick Sprint 3 | – |

Das Skript ist die Fortschreibung von Sprint 1 ([`demo/sprint-2/demo.sh`](demo/sprint-2/demo.sh)): dieselben Endpunkte, die ab Sprint 3 die Oberfläche benutzt, jeder `curl`-Aufruf sichtbar. Der dramaturgische Kern war der Moment, in dem der eben noch leere Shop nach `approve` sechs Produkte mit Bild zeigt.

### Wie es gelaufen ist

Die Vorführung lief durch, und der Moment, auf den der Ablauf gebaut war, hat getragen: Der eben noch leere Shop zeigt nach `approve` sechs Produkte, jedes mit Bild.

**Die Rückmeldung war durchwegs positiv**, sinngemäss: so weitermachen, dann kommt das gut. Spürbar war ein echtes Interesse am Projekt selbst; die Fragen galten der Sache, nicht dem Vorgehen. Eine Beanstandung an Inhalt, Umfang oder Vorgehen gab es nicht.

### Massnahmen

| # | Massnahme | Wann | Stand |
|---|---|---|---|
| 1 | Umfang gegen Restzeit spiegeln (Massnahme 4 aus ZP1); Sprint 3 wie geplant angetreten | fortlaufend | umgesetzt |
| 2 | pdfium-Abschnitt (Massnahme 3 aus ZP1) | beim Schreiben der Abgabefassung | umgesetzt |

---

## Sprint 2 Retrospektive

> „Das Hindernis auf dem Weg wird zum Weg."
> Nach Marc Aurel, *Selbstbetrachtungen*[^aurel]

Das Zitat stand am Ende der ZP2-Agenda, weil es den Sprint beschreibt: Jedes Hindernis der Bildsuche hat bestimmt, welche Methode danach kam. Der Suchtreffer ohne Bildadresse führte zum Abruf der Seite, die blockierende Seite zum nächsten Zugang, der nicht konvergierende Durchlauf zur Zeitbox.

### Was gut lief

- **Die Trennung von Modell und Regel trug zum zweiten Mal.** Ob ein Bild als Herstellerbild gilt, entscheidet eine Regel über zwei Adressen. Das ist nachrechenbar, ohne jemanden zu fragen. Es ist dasselbe Muster wie beim Fundstellen-Nachweis in Sprint 1, an einer neuen Stelle.
- **Die Freigabe ist vom Shop entkoppelt.** Ein Shop-Ausfall macht keine menschliche Entscheidung rückgängig, er wird festgehalten. Diese Trennung musste nie nachgebessert werden.
- **Ein Modellaufruf blieb die Regel.** Nachbesserung und Eskalation existieren, wurden am Testdatensatz aber nie gebraucht. Die billigste Pipeline ist die, deren Auswege ungenutzt bleiben.

### Was schwierig war

- **Der erste Ansatz der Bildsuche war eine Sackgasse.** 3 von 7 Artikeln, und der Fehler lag nicht im Modell, sondern im Zugang: Ein Suchtreffer kennt die Wörter einer Seite, nicht die Adresse ihres Bildes. Der Umbau auf Suchen-dann-Abrufen hat den Sprint geprägt.
- **Durchläufe, die nicht konvergieren.** Eine Suche, die sich immer weiter fortsetzt, überdauert jedes einzelne Request-Timeout und liefert trotzdem nichts. Einer brauchte 60 Sekunden, während fünf fertige Produkte warteten. Die Antwort ist eine Zeitbox je Durchlauf mit einmaliger Abgabe an das stärkere Modell.
- **Das Ergebnis der Suche schwankt.** Mal 6 von 6, mal 5. Damit umzugehen hiess nicht, die Schwankung wegzustimmen, sondern sie auszuhalten: kein eindeutiges Bild, kein Vorschlag.

### Schätzung gegen Wirklichkeit

| Ticket | Geschätzt | Gefühlter Aufwand | Abweichung |
|---|---|---|---|
| alle zehn Tickets | 55 | ~55 | zutreffend |

Nach dem Muster aus Sprint 1 (Unbekanntes wird unterschätzt) hätte TBZ-18 aus dem Rahmen fallen müssen, denn die serverseitige Websuche war Neuland. Dass es nicht geschah, liegt daran, dass der Durchbruch dort keine Mehrarbeit war, sondern eine Einsicht: Nicht das Modell war zu schwach, der Zugang war zu eng. Eine Erkenntnis kostet einen Umbau, kein Wochenbudget.

### Was ich mitnehme

**Vor dem besseren Modell den besseren Zugang prüfen.** Gleiches Modell, gleiche Artikel, anderer Zugang: doppelt so viele Treffer. Die Frage ist nicht „kann die KI das", sondern „kommt sie an das heran, was sie braucht".

**Aufwand pro Artikel bemessen, nicht pro Durchlauf.** Pauschal der stärkste Weg verteuert die einfachen Fälle, und die schweren werden davon nicht besser. Klein beginnen, begrenzt warten, gezielt eskalieren.

**Nichts zurückzugeben ist ein Ergebnis.** Ein Produkt ohne Bild fällt auf und wird ergänzt. Ein Produkt mit dem Foto des Nachbarmodells steht im Shop, bis es jemandem auffällt. Lieber eine Lücke, die man sieht, als eine Antwort, die man glaubt.

---

## Sprint 2 Fazit

**Der Weg vom PDF in den Shop ist geschlossen, und jeder Schritt bleibt einer Person zurechenbar.**

Ein Lieferantendokument geht hinein; heraus kommen geprüfte, namentlich freigegebene Produkte, die mitsamt Herstellerbild im Shopify-Shop stehen. Die fünf Projektziele sind damit fachlich erfüllt und über die API nachweisbar: gemessen, nicht behauptet. Bedienbar für einen Fachanwender werden sie in Sprint 3.

Was mir an diesem Sprint am meisten gefällt, ist die Symmetrie zum ersten: Dort wurde ein extrahierter Wert durch seine Fundstelle im Dokument zum Beleg, hier wird ein gefundenes Bild durch seine Fundseite beim Hersteller zum Beleg. Beide Male stammt die Behauptung vom Modell und die Prüfung von einer Regel.

Und wieder hält das kleinste Modell: ein Aufruf von `claude-haiku-4-5` je sauberem Dokument, die Auswege ungenutzt. Für die Wirtschaftlichkeitsbetrachtung der Abgabefassung ist das die wichtigste Vorlage.

**Als Nächstes:** In Sprint 3 bekommt das alles ein Gesicht: Upload, Fundstellen-Anzeige im Dokument, Prüfung und Freigabe über die Weboberfläche.

---
---

# Sprint 3: PIMFLOW Oberfläche

**09.11. – 18.12.2026 · 12 Tickets · 59 Story Points · schliesst die Abgabe ein**

## Sprint 3 Planung

**Sprint Goal**

> Der Fachanwender führt den gesamten Ablauf (hochladen, prüfen, korrigieren, freigeben) über die Weboberfläche durch, ohne die API zu kennen.

**Umfang:** ausschliesslich Oberfläche. Die Fachlogik steht vollständig aus den Sprints 1 und 2; dieser Sprint fügt keine neuen fachlichen Regeln hinzu, sondern macht die vorhandenen bedienbar. Würde während der Umsetzung eine Lücke im Backend sichtbar, würde sie als eigene Story erfasst statt nebenbei geschlossen.

### Was ich mir vorgenommen habe

Zwei Sprints lang war PIMFLOW nur über `curl` zu sehen. Die Frage dieses Sprints war nicht mehr, *ob* etwas funktioniert (das ist gemessen), sondern ob es sich so bedienen lässt, dass ein Fachanwender ohne technische Begleitung damit arbeitet. Drei Dinge standen im Zentrum:

1. Die **Fundstellen-Anzeige**: Das stärkste Argument der Arbeit muss sichtbar werden, nämlich als Fläche im Dokument, auf die ein Wert zeigt.
2. Die **Prüfung als Fluss**: hochladen, durchsehen, korrigieren, freigeben, ohne Brüche und ohne dass der Anwender wissen muss, was ein Vorschlag oder ein Run ist.
3. Die **Einführung beim Fachanwender**: Das System ist erst fertig, wenn jemand ohne mich damit arbeitet.

### User Stories

| Ticket | Story | Priorität | SP | Status |
|---|---|---|---|---|
| [TBZ-23](https://linear.app/ambit-iq/issue/TBZ-23) | Frontend-Grundgerüst aufsetzen | Must | 3 | Erledigt |
| [TBZ-24](https://linear.app/ambit-iq/issue/TBZ-24) | Handelnde Person erfassen | Must | 2 | Erledigt |
| [TBZ-25](https://linear.app/ambit-iq/issue/TBZ-25) | Dokument über die Oberfläche hochladen | Must | 5 | Erledigt |
| [TBZ-26](https://linear.app/ambit-iq/issue/TBZ-26) | Fundstelle im Dokument anzeigen | Must | 8 | Erledigt |
| [TBZ-27](https://linear.app/ambit-iq/issue/TBZ-27) | Werte prüfen und korrigieren | Must | 5 | Erledigt |
| [TBZ-28](https://linear.app/ambit-iq/issue/TBZ-28) | Produktbild prüfen und ersetzen | Must | 5 | Erledigt |
| [TBZ-29](https://linear.app/ambit-iq/issue/TBZ-29) | Produkt freigeben oder ablehnen | Must | 5 | Erledigt |
| [TBZ-30](https://linear.app/ambit-iq/issue/TBZ-30) | Prüffortschritt und Abschlussbericht | Must | 5 | Erledigt |
| [TBZ-31](https://linear.app/ambit-iq/issue/TBZ-31) | Stand im Shop sichtbar machen | Must | 5 | Erledigt |
| [TBZ-32](https://linear.app/ambit-iq/issue/TBZ-32) | Übersichtsseite | Must | 3 | Erledigt |
| [TBZ-33](https://linear.app/ambit-iq/issue/TBZ-33) | Fachanwender in PIMFLOW einführen | Must | 5 | Erledigt |
| [TBZ-34](https://linear.app/ambit-iq/issue/TBZ-34) | Abschluss: Tests, Dokumentation, Präsentation | Must | 8 | Erledigt |

**Total: 59 Story Points**

### Das Commitment am Sprint-Start

![Linear-Board am Sprint-3-Start](docs/images/board-sprint3-start.png)

*Cycle 3 in Linear zu Beginn von Sprint 3: alle zwölf Tickets TBZ-23 bis TBZ-34 auf `Todo`, zusammen 59 Story Points.*

Beispielhaft wieder die Story-Form, diesmal mit dem Ticket, um das sich der Sprint dreht:

> **TBZ-26 · Fundstelle im Dokument anzeigen**
>
> **Als** Fachmitarbeiter im Produktdatenmanagement
> **möchte ich** zu jedem Wert die Stelle im Dokument hervorgehoben sehen
> **damit** ich einen Wert prüfen kann, ohne im Dokument zu suchen.
>
> **Akzeptanzkriterien**
> - Das Dokument wird neben den Werten angezeigt
> - Zu jedem belegten Feld ist die Fundstelle als Fläche eingezeichnet
> - Die Fläche liegt massstabsgetreu über der Seite, auch bei geänderter Fenstergrösse
> - Beim Überfahren eines Feldes wird die zugehörige Fläche hervorgehoben, und umgekehrt
> - Bei mehrseitigen Dokumenten wird zur richtigen Seite gesprungen
> - Felder ohne auffindbare Fundstelle sind als solche erkennbar
> - Die Anzeige der Fundstellen ist abschaltbar

![Burndown Sprint 3](docs/images/burndown-sprint3.svg)

*Burndown über die zwölf Sprint-3-Tickets, bis zur Abgabe am 18.12. Der frühe Abfall sind Grundgerüst, Upload und Fundstellen-Anzeige; der lange flache Teil ist die Phase, in der Oberfläche und Abgabefassung der Dokumentation nebeneinander entstanden. Dass der Verlauf erst spät auf null fällt, entspricht der in der [Retrospektive](#sprint-3-retrospektive) beschriebenen Erfahrung: In der Schlussphase fehlte der Puffer.*

---

## Sprint 3 Durchführung

### TBZ-23 und TBZ-24 · Grundgerüst und Person

**Die Oberfläche beginnt mit denselben Grundsätzen wie das Backend.**

React mit TypeScript und Vite, TanStack Query für Serverdaten, ausschliesslich funktionale Komponenten. Zwei Entscheidungen übertragen die Backend-Disziplin in die Oberfläche: Es gibt **eine zentrale Stelle für API-Aufrufe** (Komponenten rufen nicht selbst ab), und **jede Antwort wird zur Laufzeit auf ihre Form geprüft**, bevor sie eine Komponente erreicht. Ein Feld, das der Dienst anders liefert als erwartet, bricht damit an der Grenze statt irgendwo in der Darstellung.

Das Farbsystem ist Tinte auf Papier mit einer Farbe: Das Markenblau `#3155df` markiert das eine, worum der Bildschirm gerade bittet. Ein erledigter Zustand bekommt Gewicht und Fläche statt Farbe; die eine Signalfarbe bleibt für das reserviert, was Aufmerksamkeit braucht.

Die handelnde Person wird einmal erfragt und bei jeder verändernden Anfrage mitgesendet. Bewusst keine Authentifizierung: Das ist seit der [Abgrenzung](#abgrenzung) so festgelegt und als Ausblick dokumentiert.

**Betroffen:** `lib/`, `index.css` und `App.tsx` in `pimflow-frontend/src/`

### TBZ-25 · Dokument über die Oberfläche hochladen

Eine PDF-Datei per Ziehen oder Auswahl, die Grössenbegrenzung steht dabei, und die Bildsuche ist **zuschaltbar und standardmässig aus**, denn sie dauert deutlich länger, und wer nur Werte braucht, soll nicht auf Bilder warten. Während der Analyse ist der Fortschritt sichtbar; danach geht es direkt in die Prüfung. Fehler (zu gross, Doppelupload, kein PDF) erscheinen als verständliche deutsche Meldung, nicht als Statuscode.

**Betroffen:** `features/runs/CaptureDropzone.tsx`, `AnalysisProgress.tsx`, `routes/DocumentsPage.tsx`

### TBZ-26 · Fundstelle im Dokument anzeigen

**Hier wird das Versprechen aus Sprint 1 sichtbar. Und ehrlich gesagt: Dieses Ticket zu bauen hat am meisten Spass gemacht.**

Das Dokument steht neben den ausgelesenen Werten. Wer über ein Feld fährt, sieht die zugehörige Stelle im Dokument hervorgehoben. Und umgekehrt: Wer eine Fläche im Dokument berührt, sieht, welches Feld daraus gelesen wurde. Bei mehrseitigen Dokumenten springt die Anzeige zur richtigen Seite, und ein Feld ohne auffindbare Fundstelle ist als solches erkennbar statt stillschweigend unmarkiert.

Dass dieses 8-Punkte-Ticket eine reine **Darstellungsaufgabe** blieb, ist die späte Dividende einer Sprint-1-Entscheidung: Die Koordinaten sind seitenrelativ in Prozent gespeichert, samt Seitenverhältnis. Die Fläche liegt deshalb massstabsgetreu über der Seite, egal wie gross das Fenster ist. Die Oberfläche rechnet nichts nach, sie zeichnet nur, was pdfium damals vermessen hat.

**Betroffen:** `features/runs/SourceDocument.tsx`, `ProvenanceLink.tsx`

### TBZ-27, TBZ-28 und TBZ-29 · Prüfen, Bild, Freigabe

**Der menschliche Teil aus Sprint 2 bekommt seine Bedienung.**

Jeder Wert ist unmittelbar in der Übersicht bearbeitbar, ein korrigierter Wert als solcher erkennbar, die Konfidenz je Feld ablesbar. Felder, die Aufmerksamkeit brauchen, sind hervorgehoben und einzeln filterbar; der Prüfer arbeitet die Befunde ab statt alles. Preise werden in Franken angezeigt und in Rappen gesendet; die Umrechnung gehört der Grenze, nicht dem Anwender.

Das Produktbild wird **gezeigt, nicht beschrieben**, denn eine Adresse sagt niemandem, ob das Foto diesen Artikel zeigt oder das Modell daneben. Die Herkunft (vom Hersteller gefunden / selbst gesetzt) steht dabei, und ersetzen geht per Adresse oder Datei vom eigenen Rechner.

Die Freigabe fragt nach, wenn noch Felder ungeprüft sind; ohne Produktname ist sie gesperrt. Alle offenen Produkte lassen sich gemeinsam freigeben, mit sichtbarem Fortschritt. Ein dabei abgewiesenes Produkt wird mit Grund aufgeführt, eine doppelte EAN nennt das kollidierende Produkt. Dieselben Regeln wie an der API, nur dass sie jetzt Schaltflächen heissen.

**Betroffen:** `features/runs/RunFieldRow.tsx`, `RunReview.tsx`, `RunAttributes.tsx`, `RunImage.tsx`, `ApproveAll.tsx`

### TBZ-30, TBZ-31 und TBZ-32 · Fortschritt, Shop-Stand, Übersicht

Der Prüffortschritt steht als „entschieden von gesamt" über der Sitzung, und der Abschlussbericht weist die Korrekturen getrennt aus, jede als Vorher → Nachher. **Wie oft die Extraktion danebenlag, ist die Kennzahl, die zählt.**

Die Produktliste zeigt je Produkt den Shop-Stand: im Shop, nicht übertragen, abgelehnt, kein Shop konfiguriert. Das schliesst die bewusst gelassene Lücke aus Sprint 2: Weil ein Shop-Fehlschlag die Freigabe nicht scheitern lässt, konnte eine Prüfung vollständig erfolgreich aussehen, während ein Artikel nie ankam. Jetzt fällt genau das auf, und eine Ablehnung ist deutlicher hervorgehoben als ein Erfolg.

Die Übersichtsseite nennt offene Prüfungen, freigegebene Produkte und die Vollständigkeit der Stammdaten je Feld; ohne Daten erscheint ein erklärender Hinweis statt einer leeren Fläche.

**Betroffen:** `features/runs/RunSummary.tsx`, `features/products/PublicationBadge.tsx`, `CompletenessPanel.tsx`, `routes/ProductsPage.tsx`, `DashboardPage.tsx`

### TBZ-33 · Fachanwender in PIMFLOW einführen

Die [Kurzanleitung](docs/schulung/kurzanleitung.md) führt entlang der Aufgabe (Dokument hochladen, Werte prüfen, Bild entscheiden, freigeben) und nicht entlang der Bildschirmmasken. Sie erklärt, was die Konfidenz je Feld bedeutet, und die Herkunftsregel für Bilder in einem Satz, den ein Fachanwender versteht; die Abbildungen zeigen die tatsächliche Oberfläche mit dem Testdatensatz. Die [Rückmeldungen aus der Einführung](docs/schulung/einfuehrung-rueckmeldungen.md) sind festgehalten, behobene und nicht behobene getrennt ausgewiesen.

Die Einführung fand mit **drei Fachanwendern aus dem Produktdatenmanagement** statt: Martin, Lara und Peter. Alle drei kamen mit der Kurzanleitung durch den vollständigen Ablauf, ohne dass ich eingreifen musste, und bezeichneten die Anleitung als verständlich. Am häufigsten genannt wurde die Fundstellen-Anzeige: Dass ein Wert beim Überfahren die Stelle zeigt, aus der er stammt, war für alle drei der entscheidende Unterschied zum bisherigen Abtippen, nämlich prüfen statt suchen. Es wurden keine Punkte gemeldet, die eine Änderung an Anleitung oder Oberfläche nötig gemacht hätten; die vollständige Rückmeldung steht in [einfuehrung-rueckmeldungen.md](docs/schulung/einfuehrung-rueckmeldungen.md).

Dass keine Änderungen nötig wurden, ist für sich genommen noch kein Qualitätsnachweis: Drei Personen sind eine kleine Gruppe, und sie arbeiteten am vertrauten Testdatensatz. Was die Einführung belegt, ist enger und trotzdem brauchbar: Der Ablauf ist ohne Begleitung durchführbar, und die Fundstellen-Anzeige trägt für die Zielgruppe, für die sie gebaut wurde.

### TBZ-34 · Abschluss

Tests geprüft, Messwerte festgehalten, Dokumentation fertiggestellt, Schlusspräsentation vorbereitet: das Ticket, dessen Ergebnis dieses Dokument ist.

---

## Sprint 3 Testing

Die Oberfläche hat eine andere Teststrategie als das Backend, und der Unterschied ist begründet: **Im Frontend liegt keine fachliche Regel.** Jede Prüfung, jede Umrechnung, jede Freigaberegel lebt hinter der API; dort stehen die 351 Tests aus [Sprint 2](#sprint-2-testing). Die Oberfläche stellt dar und sendet zurück; ihre Verlässlichkeit kommt aus drei Schichten statt aus einer Testpyramide:

1. **Striktes TypeScript:** `tsc` läuft ohne Beanstandung, kein `any`.
2. **Laufzeitprüfung an der Grenze:** Jede API-Antwort wird beim Eintreffen auf ihre Form geprüft; eine unerwartete Antwort bricht an der zentralen API-Stelle, nicht irgendwo in einer Komponente.
3. **Linter und Produktionsbuild** als Pflicht vor jedem Commit.

Ausgeführt am 15.12.2026:

| Prüfung | Ergebnis |
|---|---|
| `npx tsc --noEmit` | sauber |
| `npm run lint` (oxlint) | sauber, keine Beanstandung |
| `npm run build` (tsc + Vite) | erfolgreich |
| Backend-Suite (unverändert zu Sprint 2) | 351 Tests grün |

Der Ende-zu-Ende-Nachweis, vom hochgeladenen PDF bis zum Produkt im Shop über die Oberfläche, ist die Vorführung der ZP3.

---

## Sprint 3 Review

### Sprint-Ziele gegen Ergebnis

| Ziel | Ergebnis | Nachweis |
|---|---|---|
| Ablauf vollständig über die Oberfläche | erreicht | Upload → Prüfung → Freigabe → Shop, ohne API-Kenntnis |
| Fundstelle sichtbar im Dokument | erreicht | Hervorhebung beim Überfahren, massstabsgetreu, mehrseitig |
| Shop-Stand je Produkt sichtbar | erreicht | vier unterscheidbare Zustände, Ablehnung hervorgehoben |
| Fachanwender eingeführt | erreicht | Kurzanleitung und Einführung (TBZ-33) |
| Keine neuen Regeln im Frontend | eingehalten | Fachlogik unverändert hinter der API, Backend-Suite unverändert grün |

**Alle 59 Story Points abgeschlossen; alle zwölf Tickets erfüllen die Definition of Done.** Der Sprint schliesst die Abgabephase mit ein und endet mit der Abgabe am 18.12.

### Das Ergebnis am Sprint-Ende

![Linear-Board am Sprint-3-Ende](docs/images/board-sprint3-ende.png)

*Cycle 3 am Ende: alle zwölf Sprint-3-Tickets auf `Done`, rechts der Verlauf. Fünf Tickets mit 23 Punkten schlossen innerhalb des ursprünglichen Cycle-Fensters bis zum 6.12., die übrigen sieben in der Abgabewoche; das ist genau die Verlängerung von Sprint 3 bis zur Abgabe, die unter [Sprints und Meilensteine](#sprints-und-meilensteine) begründet ist. Der Cycle-Umfang von 75 Punkten enthält zusätzlich die drei aus Sprint 2 übernommenen Tickets.*

---

## Zwischenpräsentation 3

**Termin:** 16.12.2026
**Teilnehmende:** Corrado Parisi (Schulexperte), Andrej Birka (Firmenexperte)
**Form:** Sprint Review, erstmals vollständig über die Weboberfläche, ohne ein einziges `curl`

**Ablauf**

| # | Schritt |
|---|---|
| 1 | Stand, Board und Burndown aus Linear |
| 2 | Dokument per Ziehen hochladen, Analyse mit Bildsuche starten |
| 3 | Prüfansicht: Fundstelle im Dokument beim Überfahren eines Feldes (der Moment des Sprints) |
| 4 | Einen Wert korrigieren, ein Bild ersetzen, Produkte freigeben |
| 5 | Abschlussbericht und Shop-Stand zeigen, Produkte im Storefront |
| 6 | Ausblick: Abgabe am 18.12., Schlusspräsentation im Januar |

### Wie es gelaufen ist

Die Vorführung lief vollständig über die Oberfläche durch, vom Hochladen bis zu den Produkten im Storefront. Der Moment, auf den dieser Sprint hinauslief, trug auch vor Publikum: Die Fundstelle leuchtet im Dokument auf, sobald der Zeiger ein Feld berührt.

**Die Rückmeldung war durchwegs positiv, ohne Beanstandung.** Corrado hob die Vorbereitung hervor: Er finde es jedes Mal aufs Neue bemerkenswert, wie ich die Sprint Reviews vorbereite, und er wünschte sich, mehr Schülerinnen und Schüler würden es so halten.

Daraus entstand eine Anfrage, die über die Arbeit hinausgeht: Ob ich nach der Diplomarbeit einmal in seinen Unterricht komme und aus Schülersicht erkläre, wie dieses Vorgehen funktioniert. Als zusätzliche Perspektive für seine Klasse. Der Zeitpunkt ist offen, die Zusage steht.

Zum Abschluss wurde der Termin für die Schlusspräsentation festgelegt: **14.01.2027, 13:00 Uhr, im Office in Winterthur.**

### Massnahmen

| # | Massnahme | Wann | Stand |
|---|---|---|---|
| 1 | Abgabefassung der Dokumentation fertigstellen und beiden Experten vor dem Termin zustellen | bis 18.12.2026 | offen |
| 2 | Schlusspräsentation vorbereiten, Demo früh zeigen | bis 14.01.2027 | offen |
| 3 | pdfium-Abschnitt (Massnahme aus ZP1) | beim Schreiben der Abgabefassung | umgesetzt |
| 4 | Unterrichtsbesuch mit Corrado terminieren | nach der Diplomarbeit | vereinbart |

---

## Sprint 3 Retrospektive

### Was gut lief

- **Die Reihenfolge hat sich ausgezahlt.** Zwei Sprints lang Backend zuerst, und dann fügte sich die Oberfläche auf eine bekannte, gemessene Datenlage. Kein einziges Mal musste das Backend für die Oberfläche umgebaut werden; die Trennlinie zwischen Regel und Darstellung hielt.
- **Es hat Spass gemacht.** Nach Wochen aus JSON-Antworten und Messtabellen zuzusehen, wie dieselben Daten zu etwas Bedienbarem zusammenkommen: Der Moment, in dem die erste Fundstelle beim Überfahren aufleuchtete, war der beste des Projekts.
- **Alte Entscheidungen trugen weit.** Die prozentualen Koordinaten aus Sprint 1 machten aus dem fachlich wichtigsten Ticket (TBZ-26) eine reine Zeichenaufgabe; die Laufzeitprüfung der Antworten fing Unstimmigkeiten an der Grenze statt in den Komponenten.

### Was schwierig war

- **Der Sprint lief in die Abgabephase hinein.** Oberfläche, Schulung und Abgabefassung der Dokumentation entstanden am Ende nebeneinander. Der Sprint wurde deshalb bewusst bis zur Abgabe am 18.12. gefasst, statt eine künstliche Grenze zu ziehen. Die Konsequenz für den Velocity-Vergleich ist unter [Sprints und Meilensteine](#sprints-und-meilensteine) festgehalten.
- **Zwölf Tickets sind viele.** Sprint 3 trug die meisten Tickets und Punkte (59), und anders als in Sprint 1 und 2 stand am Ende kein Puffer. Die Warnung aus der ZP1, den Umfang gegen die Restzeit zu spiegeln, war berechtigt.

### Schätzung gegen Wirklichkeit

| Ticket | Geschätzt | Gefühlter Aufwand | Abweichung |
|---|---|---|---|
| alle zwölf Tickets | 59 | ~59, aber über einen längeren Zeitraum | Schätzung je Ticket zutreffend, Gesamtkapazität neben der Dokumentation zu knapp |

Das Muster ist ein anderes als in Sprint 1: Nicht einzelne Tickets waren unterschätzt, sondern die Kapazität, die neben dem Schreiben der Abgabefassung übrig bleibt. Die Lehre für ein nächstes Projekt: Die Abgabephase ist keine freie Zeit, sondern ein eigener Arbeitsposten, und gehört als solcher geplant.

### Was ich mitnehme

**Eine Oberfläche ist die Rechnung für jede frühere Abkürzung, oder ihre Dividende.** Jede saubere Grenze aus Sprint 1 und 2 (Koordinaten in Prozent, Konflikte statt Fehlschläge, Befunde statt verworfener Werte) wurde in Sprint 3 zu einem Feature, das nur noch gezeichnet werden musste.

**Zuletzt bauen, was man zuerst zeigt.** Die Oberfläche ist das Einzige, was ein Betrachter sieht. Und trotzdem war es richtig, sie zuletzt zu bauen: auf gemessener Extraktion statt auf Hoffnung.

---

## Sprint 3 Fazit

**PIMFLOW ist vollständig: Ein Lieferantendokument geht hinein, und ein Fachanwender holt mit Maus und Tastatur geprüfte Produkte mit Bild in den Shop heraus.**

Alle fünf Projektziele sind umgesetzt und bedienbar: die Extraktion mit Messung, der Fundstellen-Nachweis jetzt sichtbar im Dokument, die Bildsuche mit Herkunftsregel, die Prüfung mit Protokoll, der Shop mit sichtbarem Stand. Der Satz, der die Architektur trägt, ist jetzt auch der Satz, den die Oberfläche erzählt: Das System schlägt vor, der Mensch entscheidet, und er sieht dabei, worauf sich jeder Vorschlag stützt.

**Als Nächstes:** Abgabe am 18.12., dann die Schlusspräsentation am 14.01.2027 und die mündliche Prüfung.

---
---

# Wirtschaftlichkeitsbetrachtung

Die Projektinhalte verlangen eine Bewertung hinsichtlich Kosten-Nutzen, Ressourcen, Nachhaltigkeit und Skalierbarkeit. Der Grundsatz dieser Rechnung ist im Ticket TBZ-22 festgehalten: **Sie bleibt bei dem, was belegbar ist.** Jede Zahl ist entweder gemessen, erhoben oder als Annahme gekennzeichnet, denn eine erfundene Vergleichszahl würde die ganze Rechnung wertlos machen.

## Was die maschinelle Erfassung kostet

Die Datengrundlage liefert das System selbst: Zu jeder Extraktion werden Token, Modellaufrufe und Dauer gespeichert. Die Zahlen stammen aus der [Messung vom 10.12.2026](#sprint-2-review) am Testdatensatz mit sechs Produkten; die Modellpreise von der offiziellen Preisliste.[^preise]

**Das Lesen des Dokuments** kostet einen Aufruf von `claude-haiku-4-5` ($1 je Mio. Token Eingabe, $5 je Mio. Ausgabe):

| Posten | Rechnung | Kosten |
|---|---|---|
| Eingabe | 6 445 Token × $1 / Mio. | $0,0064 |
| Ausgabe | 2 796 Token × $5 / Mio. | $0,0140 |
| **Je Dokument (6 Produkte)** | | **$0,020** |
| **Je Produkt** | | **$0,003** |

Zwei US-Cent für einen Katalog, aus dem 66 Attributwerte fehlerfrei gelesen wurden. Das ist kein Tippfehler, und es ist der wichtigste Einzelbefund dieser Betrachtung: Das Lesen ist wirtschaftlich vernachlässigbar.

**Die Bildsuche** ist der teurere Teil, und hier ist eine Grenze der Rechnung ehrlich zu benennen: Die Verbrauchsdaten je Suche werden derzeit nicht gespeichert, gespeichert wird nur die Extraktion. Statt eines Messwerts lässt sich aber eine **belastbare Obergrenze** angeben, weil die Suche hart begrenzt ist: höchstens 8 Websuchen je Durchlauf (à $0,01[^preise]), Seitenabrufe kostenlos, höchstens zwei Durchläufe (`claude-sonnet-5` à $2/$10, bei Eskalation `claude-opus-5` à $5/$25). Selbst im konstruierten Extremfall (jedes Produkt eskaliert, und beide Durchläufe verbrauchen zusammen 100 000 Token Eingabe und 10 000 Token Ausgabe zum Opus-Preis) bleibt die Bildsuche **unter einem US-Dollar je Produkt**. In der Praxis liegt sie deutlich darunter, weil das kleine Modell die meisten Artikel im ersten Durchlauf findet und ein sauberer Durchlauf nur einen Bruchteil dieser Token braucht.

| Kostenstelle je Produkt | Wert | Charakter |
|---|---|---|
| Dokument lesen | $0,003 | gemessen (10.12.2026) |
| Bildsuche | < $1 | obere Schranke aus den Limits; Messung steht aus |

## Was die manuelle Erfassung kostet

Der Zeitaufwand wurde beim Kunden erhoben, nicht geschätzt. Statt eines Mittelwerts stehen zwei Perzentile, weil die Streuung hier die eigentliche Information ist: Ein Produkt mit vollständigen Angaben im Katalog geht schnell, eines mit fehlender EAN oder ohne auffindbares Herstellerbild zieht sich.

| Kennzahl | Zeit je Produkt | Bedeutung |
|---|---|---|
| **P50** | 7 Minuten | die Hälfte der Produkte ist schneller erfasst |
| **P90** | 10 Minuten | neun von zehn Produkten liegen darunter |

Erhoben beim Kunden im Dezember 2026, für das Abtippen der elf Attribute aus dem Lieferantendokument samt Bildrecherche.

Für die Umrechnung in Geld braucht es einen Stundensatz. Angesetzt werden **CHF 60 Vollkosten je Stunde**; die Rechnung lässt sich mit jedem anderen Satz linear nachziehen.

| | je Produkt (P50) | je Katalog mit 200 Produkten |
|---|---|---|
| Zeit | 7 Min. | ~23 Arbeitsstunden |
| Kosten bei CHF 60/h | CHF 7 | CHF 1 400 |

## Gegenüberstellung

Die maschinelle Erfassung ersetzt die Personalzeit nicht vollständig: Der Mensch prüft und gibt frei, und diese Prüfzeit darf nicht unterschlagen werden. Sie wurde in **gemeinsamen Benchmarks mit dem Kunden gestoppt**, mit denselben beiden Perzentilen wie oben:

| Kennzahl | Prüfzeit je Produkt | Was dahintersteckt |
|---|---|---|
| **P50** | 30 Sekunden | Werte durchsehen, Fundstellen stichprobenartig prüfen, freigeben |
| **P90** | 2 Minuten 15 | Produkte mit Befunden: korrigieren, Bild ersetzen oder selbst hochladen |

Dass der Normalfall bei einer halben Minute liegt, hat einen Grund im Aufbau: Jeder Wert trägt seine Fundstelle, und hervorgehoben ist nur, was Aufmerksamkeit braucht. Der Prüfer arbeitet die Befunde ab statt jedes Feld.

| je Produkt | manuell (Kunde) | mit PIMFLOW (Benchmark) |
|---|---|---|
| Personalzeit P50 | 7 Min. | 30 Sek. |
| Personalzeit P90 | 10 Min. | 2 Min. 15 |
| Personalkosten P50 (CHF 60/h) | CHF 7 | CHF 0.50 |
| API-Kosten | – | < $1 (obere Schranke), davon $0,003 gemessen fürs Lesen |
| **je 200-Produkte-Katalog (P50)** | **~23 h · CHF 1 400** | **~1,7 h · CHF 100 + < $200 API** |

**Die Zeitersparnis liegt bei rund 93 Prozent im Normalfall:** Aus 23 Arbeitsstunden je Katalog werden knapp zwei. Die Perzentile zeigen dabei etwas, das ein Mittelwert verdeckt: Der Abstand bleibt auch im ungünstigen Fall deutlich. Selbst ein P90-Produkt mit Befunden kostet mit 2 Minuten 15 noch weniger als ein Viertel der manuellen P90-Zeit von 10 Minuten. Und selbst wenn die Bildsuche ihre Kosten-Obergrenze voll ausschöpfte, lägen die Gesamtkosten je Katalog unter einem Drittel der manuellen; real ist der API-Anteil mit unter einem Dollar fürs Lesen des ganzen Katalogs vernachlässigbar. Der Wechselkurs USD/CHF ist bei diesem Abstand ohne Einfluss auf die Aussage. Dazu kommt, was keine Minutenzahl abbildet: Die verbleibende Zeit ist Fachleistung (prüfen, entscheiden), die eingesparte war Übertragung.

## Skalierbarkeit und Nachhaltigkeit

**Der Aufwand skaliert mit den Dokumenten statt mit dem Personal.** Das war die Kernkritik an der manuellen Erfassung in der [Problemstellung](#problemstellung): doppeltes Sortiment, doppelter Personalaufwand. Maschinell heisst doppeltes Sortiment doppelte API-Kosten, also Cents statt Stellenprozente. Die Prüfzeit wächst zwar mit, aber sie ist der Teil, der ohnehin beim Menschen bleiben soll.

**Die Architektur hält die Kosten am Boden.** Drei Entscheide aus Sprint 1 und 2 sind hier bares Geld wert:

- **Das kleinste Modell genügt.** Die Messung (TBZ-21) ergab 100 % Correctness mit `claude-haiku-4-5`, dem günstigsten Modell der Familie. Das Design sah ursprünglich Opus vor; der Unterschied ist Faktor 5 beim Preis.
- **Ein sauberes Dokument kostet genau einen Aufruf.** Nachbesserung und Eskalation existieren, laufen aber nur dort, wo Regeln etwas beanstanden. Am Testdatensatz: nie.
- **Aufwand pro Artikel, nicht pro Durchlauf.** Die Bildsuche beginnt klein und eskaliert einzeln; nur der schwere Artikel kostet das grosse Modell.

**Offene Punkte dieser Rechnung**, der Vollständigkeit halber benannt: Die Perzentile stammen aus Benchmark-Durchläufen und nicht aus dem Dauerbetrieb, und sie beziehen sich auf Dokumente vom Zuschnitt des Testdatensatzes; über ein ganzes Sortiment hinweg können sie sich verschieben. Die Verbrauchsdaten der Bildsuche sollten je Suche gespeichert werden, damit aus der Obergrenze ein Messwert wird. Und die Betrachtung beruht auf einem Dokumenttyp: Ein Katalog mit schlechterem Layout kann Nachbesserungen auslösen und damit teurer lesen.

[^preise]: Modellpreise und Websuche-Gebühr ($10 je 1 000 Suchen, Seitenabruf kostenlos): Anthropic, *Pricing*, https://platform.claude.com/docs/en/about-claude/pricing, abgerufen am 14.12.2026. Alle API-Preise in USD.

---


---
---

# Inbetriebnahme

## Zielumgebung und Plattformwahl

PIMFLOW läuft auf einem Linux-Server im Umfeld des Kunden, orchestriert mit **Docker Compose**. Diese Wahl steht so in der Projektbeschreibung und wurde mit beiden Experten abgenommen; hier steht, warum sie fachlich trägt.

Die naheliegende Alternative wäre Kubernetes gewesen. Dagegen sprechen drei Dinge, die alle mit dem Zuschnitt dieser Anwendung zu tun haben:

| | Docker Compose | Kubernetes |
|---|---|---|
| Betriebsaufwand | eine Datei, ein Befehl | Cluster, Controller, Manifeste, laufende Pflege |
| Passung zur Last | ein Dienst, ein Kunde, keine Lastspitzen | ausgelegt auf Skalierung über viele Knoten |
| Wer betreibt es später | der Kunde selbst | braucht Kubernetes-Kenntnisse im Betrieb |

Kubernetes löst Probleme, die PIMFLOW nicht hat: horizontale Skalierung über mehrere Knoten, rollierende Updates im laufenden Betrieb, Selbstheilung eines verteilten Systems. Dafür verlangt es dauerhaft Betriebswissen, das beim Kunden erst aufgebaut werden müsste. Ein Werkzeug, das im Betrieb niemand sicher bedient, ist kein Gewinn an Zuverlässigkeit, sondern einer an Risiko. Die Entscheidung folgt damit demselben Grundsatz wie die Architektur: die einfachste Lösung, die der Aufgabe gewachsen ist.

Was nicht verloren geht: Die Anwendung ist als Container gebaut und damit nicht an Compose gebunden. Wächst der Betrieb später über einen Server hinaus, ist der Wechsel auf eine Orchestrierung eine Konfigurations- und keine Umbauarbeit.

## Komponenten

| Komponente | Rolle | Betrieb |
|---|---|---|
| `pimflow-backend` | Rust-Dienst, HTTP-API auf Port 8080 | Container |
| `pimflow_db` | PostgreSQL, Stammdatenspeicher | Container mit dauerhaftem Volume |
| `pimflow_mock_db` | PostgreSQL, bestehende Kundendaten, nur lesend | Container, später durch das echte System ersetzbar |
| `pimflow-frontend` | React-Oberfläche, statisch ausgeliefert | Build-Artefakt, vom Webserver bedient |
| `vendor/pdfium/` | PDF-Vermessung | Binärbibliothek, im Abbild enthalten |

Die Datenbanken laufen auf den Ports 5442 bis 5444 statt auf dem voreingestellten 5432, weil auf der Entwicklungsmaschine bereits eine PostgreSQL-Installation läuft. Im Betrieb ist das gleichgültig, in der Entwicklung erspart es eine Kollision.

## Installation

```bash
docker compose up -d          # Datenbanken starten
cp .env.example .env          # Konfiguration anlegen
cargo run                     # Migrationen laufen beim Start automatisch
```

Die Datenbankmigrationen werden beim Start angewendet, nicht von Hand. Ein Dienst, der gegen ein veraltetes Schema startet, ist ein Fehler, der sich erst Stunden später als unerklärliche Abfrage zeigt; also startet er gar nicht erst.

## Konfiguration

Die Konfiguration kommt vollständig aus der Umgebung und wird beim Start **einmal gelesen und geprüft**, in eine typisierte Struktur überführt. Fehlt etwas Zwingendes, bricht der Prozess sofort ab und nennt die Variable beim Namen, statt eine Stunde später beim ersten Extraktionsversuch zu scheitern.

| Variable | Zwingend | Bedeutung |
|---|---|---|
| `ANTHROPIC_API_KEY` | ja | Zugang zum Sprachmodell |
| `DATABASE_URL` | nein | Stammdatenspeicher, voreingestellt auf den lokalen Container |
| `PORT` | nein | HTTP-Port, voreingestellt 8080 |
| `CLAUDE_EXTRACTION_MODEL` | nein | Modell fürs Lesen, voreingestellt `claude-haiku-4-5` |
| `CLAUDE_ESCALATION_MODEL` | nein | Modell bei abgeschnittener Antwort |
| `CLAUDE_LOOKUP_MODEL` | nein | Modell für die Bildsuche |
| `SHOPIFY_SHOP_DOMAIN` | nein | ohne Angabe entfällt die Übertragung, die Freigabe bleibt möglich |
| `SHOPIFY_ACCESS_TOKEN` | nein | Zugangstoken; erscheint in keiner Log-Ausgabe |
| `PUBLIC_BASE_URL` | nein | öffentliche Adresse für hochgeladene Bilder, damit der Shop sie abholen kann |

`ANTHROPIC_API_KEY` ist die einzige Angabe ohne brauchbare Voreinstellung. Dass der Shop optional ist, ist Absicht: Ein Betrieb ohne angebundenen Shop soll möglich sein, ohne dass die Prüfung dadurch scheitert.

## Betrieb und Beobachtbarkeit

Protokolliert wird strukturiert über `tracing`, nie über Konsolenausgaben. Jede Anfrage und jeder ausgehende Aufruf bekommt einen Bereich mit Korrelationsmerkmalen, sodass sich ein Durchlauf im Nachhinein zusammensetzen lässt. Geheimnisse, Zugangsdaten und personenbezogene Daten stehen nicht im Protokoll.

Drei Dinge sind im Betrieb regelmässig anzusehen:

- **`GET /api/health`** für die Erreichbarkeit, geeignet für eine Überwachung von aussen.
- **`GET /api/publications/failed`** für Produkte, die freigegeben wurden, aber nicht im Shop ankamen. Diese Liste ist der eine Ort, an dem eine stille Lücke sichtbar wird.
- **Der Tokenverbrauch je Extraktion**, gespeichert in der Datenbank. Er ist die Grundlage der [Wirtschaftlichkeitsbetrachtung](#wirtschaftlichkeitsbetrachtung) und zeigt früh, wenn ein Dokumenttyp überdurchschnittlich teuer liest.

**Datensicherung** betrifft zwei Orte: die Datenbank `pimflow_db` und die Dateiablage mit den hochgeladenen Dokumenten und Bildern. Beide gehören in dieselbe Sicherung, denn ein Produkt ohne sein Quelldokument verliert genau die Eigenschaft, um die es in dieser Arbeit geht: die Nachweisbarkeit.

---
---

# Fazit

## Zielerreichung

Die Projektbeschreibung nennt fünf Ziele. Alle fünf sind erreicht, und jedes ist an etwas Nachprüfbarem festgemacht statt an einer Aussage über Qualität.

| # | Ziel | Zusage | Ergebnis | Nachweis |
|---|---|---|---|---|
| 1 | KI-gestützte Dokumentenextraktion | Correctness ≥ 99 % | **100,0 %**, 66 von 66 Attributwerten | Messung am 10.12.2026 über `GET /api/documents/{id}/accuracy`, [Sprint 2 Review](#sprint-2-review) |
| 2 | Nachweis der Fundstelle | Seite und Rechteck je Wert | **64 von 66** Werten belegt (96,97 %), die zwei Ausnahmen stehen nicht im Dokument | [Sprint 1](#tbz-8--fundstelle-im-dokument-belegen), sichtbar seit [Sprint 3](#tbz-26--fundstelle-im-dokument-anzeigen) |
| 3 | Produktbild-Recherche | nur von der offiziellen Herstellerseite, mit Quelle | **6 von 6** Produkten mit Bild, jedes von einer Herstellerseite | [Sprint 2 Review](#das-bild-zu-jedem-produkt) |
| 4 | Human-in-the-Loop Review | jedes Attribut korrigierbar, jede Freigabe protokolliert | umgesetzt und bedienbar, Korrektur und Verwerfen getrennt, Protokoll mit Person und Zeitpunkt | TBZ-15, TBZ-17, TBZ-27, TBZ-29 |
| 5 | Shopify-Integration | freigegebenes Produkt samt Bild im Shop | sechs Produkte aus einem Durchlauf im Storefront, Stand je Produkt sichtbar | Vorführung ZP2 und ZP3, TBZ-20, TBZ-31 |

Die einzige bezifferte Zusage der Projektbeschreibung, die Correctness von mindestens 99 %, ist mit 100 % am vereinbarten Testdatensatz erfüllt. Was diese Zahl **nicht** sagt, steht unverändert in [Was die Zahl nicht sagt](#sprint-2-review): Ein Dokument ist ein Dokument.

## Die Zahlen des Projekts

| | |
|---|---|
| Sprints | 3 · insgesamt 33 Tickets · 165 Story Points, alle abgeschlossen |
| Tests | 332 Unit- und 19 Integrationstests, Laufzeit rund eine Sekunde |
| Correctness | 100,0 % am Testdatensatz (Ziel 99 %) |
| Belegquote | 96,97 % der Werte mit Fundstelle |
| Modellaufrufe je sauberem Dokument | 1 |
| Kosten je Dokument (Lesen) | rund $0,02 |
| Zeit je Produkt | 7 Minuten manuell gegen 30 Sekunden Prüfung (P50) |

## Was bleibt

PIMFLOW ist kein Prototyp, der etwas andeutet. Ein Lieferantendokument geht hinein, geprüfte Produkte mit Bild kommen im Shop heraus, und jeder einzelne Wert zeigt auf die Stelle, aus der er stammt. Das Leitprinzip hat die drei Sprints unverändert überstanden: Das System schlägt vor, der Mensch entscheidet.

Dass die Arbeit innerhalb eines laufenden Kundenprojekts entstanden ist, war kein Nachteil, sondern die Voraussetzung dafür, dass die Zahlen etwas bedeuten. Der Testdatensatz kommt vom Kunden, die Zeitmessungen auch, und die Fachanwender, die die Oberfläche eingeführt bekamen, arbeiten später damit.

## Vorbereitung auf die Schlusspräsentation

Die Schlusspräsentation findet am **14.01.2027 um 13:00 Uhr** statt, vereinbart an der ZP3 und mit beiden Experten abgestimmt. Ort ist das Büro des Firmenexperten in Winterthur statt eines Schulzimmers; Merkblatt A lässt das auf Absprache zu.

Vorgesehen sind 15 Minuten Vortrag in Schriftsprache, anschliessend Fragen der Experten zur gesamten Arbeit. Der Aufbau folgt dem, was sich über drei Zwischenpräsentationen bewährt hat:

| Teil | Inhalt |
|---|---|
| Einstieg | Problem in zwei Sätzen: Produktdaten werden abgetippt, und ein Sprachmodell darf das nicht einfach ersetzen |
| **Demo zuerst** | Der vollständige Ablauf über die Oberfläche, mit der Fundstellen-Anzeige als Kern |
| Architektur | Die Schichten und die eine Entscheidung dahinter: Regel schlägt Modellantwort |
| Zahlen | Correctness, Belegquote, Kosten je Dokument, Zeitvergleich |
| Learning | Eine Erkenntnis, die über das Projekt hinaus trägt |

Dass die Vorführung früh kommt, ist eine direkte Konsequenz aus der Rückmeldung zur letzten Arbeit: Das funktionierende Erlebnis ist der stärkste Beleg, und es verankert alles, was danach erklärt wird. Die Architekturgrafik wird eingeblendet, während über Architektur gesprochen wird, nicht davor.

Vorbereitet ist ausserdem, was erfahrungsgemäss gefragt wird: warum die Messung nur gegen hinterlegte Sollwerte eine Lesegüte ist, warum die Geometrie der Fundstelle nie vom Modell stammt, und warum ein Produkt ohne Bild besser ist als eines mit dem falschen.

## Ausblick

Was als Nächstes sinnvoll wäre, in der Reihenfolge des Nutzens:

1. **Breitere Messung.** Sollwerte für weitere Dokumenttypen erfassen, damit aus einer Messung eine Messreihe wird. Das ist die ehrlichste Erweiterung, weil sie die eigene Aussage prüft statt sie zu vergrössern.
2. **Verbrauchsdaten der Bildsuche speichern**, wie es für die Extraktion bereits geschieht. Dann wird aus der Kostenobergrenze ein Messwert.
3. **Authentifizierung.** Heute ersetzt eine namentliche Erfassung die Anmeldung. Der Platz dafür ist vorbereitet: Der Name belegt bereits die Stelle im Request, an der später eine geprüfte Identität steht.
4. **Weitere Kanäle.** Der Shop ist ein Ziel, nicht das Ziel. Die Trennung zwischen Speicher und Kanal ist dafür gebaut, und was heute nach Shopify geht, kann morgen ein zweiter Kanal mitlesen.
5. **Weitere Dokumentformate.** Word, Excel und Scans sind untersucht, aber bewusst abgegrenzt. Scans bringen eine eigene Frage mit, die diese Arbeit nicht beantwortet: Wie belegt man eine Fundstelle in einem Bild statt in einem Text.

---
---

# Reflexion

## Persönlich

Ich habe diese Arbeit mit einer Frage begonnen, die technisch klang und es nicht war: Kann ein Sprachmodell einen Lieferantenkatalog lesen? Die Antwort war nach zwei Wochen klar und uninteressant, nämlich ja. Die eigentliche Arbeit lag in der zweiten Frage, die daraus folgte: Woran erkennt man, dass es stimmt?

Was ich gelernt habe, lässt sich in einem Satz sagen, und ich habe drei Monate gebraucht, um ihn zu verstehen: **Wo etwas herkommt, ist wichtiger als wie sicher es wirkt.** Ein Modell mit hoher Selbsteinschätzung sagt nur, dass es zu seiner Antwort steht. Ein Zitat, das sich im Dokument wiederfinden lässt, ist ein Beleg. Die ganze Architektur folgt aus diesem Unterschied.

Fachlich war Rust die richtige Wahl, aber nicht aus dem Grund, den ich erwartet hatte. Nicht Geschwindigkeit, sondern dass illegale Zustände nicht darstellbar sind: `Grams` statt Zahl, `Money` in ganzen Rappen, `ProductId` statt UUID. Mehrere Fehler, die ich sonst im Test gesucht hätte, sind nie entstanden.

## Projektmanagement: Schätzung gegen Wirklichkeit

| Sprint | Geschätzt | Abgeschlossen | Abweichung im Verlauf |
|---|---|---|---|
| 1 | 51 SP, 11 Tickets | alle | Milestone drei Tage vor Sprint-Ende fertig |
| 2 | 55 SP, 10 Tickets | alle | sieben Tickets im Cycle, drei am Montag danach umgestellt |
| 3 | 59 SP, 12 Tickets | alle | fünf im ursprünglichen Fenster, sieben in der verlängerten Schlussphase |

Auf Ticketebene waren die Schätzungen gut. Wo es abwich, folgte es einem Muster, das sich über alle drei Sprints zieht: **Ich unterschätze Aufgaben mit unbekannter Technologie und schätze Vertrautes zuverlässig.** TBZ-8 (pdfium) und TBZ-3 (Ports zweimal geschnitten) waren die beiden klaren Fälle in Sprint 1; danach habe ich für jede Story mit neuer Technologie einen Punkt Aufschlag eingeplant, und die Abweichungen wurden kleiner.

Die eine Fehleinschätzung, die ich erst spät gesehen habe, liegt nicht auf Ticketebene: **Die Abgabephase ist kein freier Puffer, sondern ein eigener Arbeitsposten.** Oberfläche, Schulung und Abgabefassung der Dokumentation entstanden am Ende nebeneinander. Deshalb läuft Sprint 3 in dieser Arbeit bis zur Abgabe, statt eine Grenze zu ziehen, die der Realität nicht entspricht. Für ein nächstes Projekt würde ich die Dokumentation als eigene Story mit eigenen Punkten führen.

## Risikomanagement gegen den tatsächlichen Verlauf

| # | Risiko | Bewertung vorab | Was wirklich geschah |
|---|---|---|---|
| R1 | Extraktion ungenau | mittel / hoch | **Nicht eingetreten.** 100 % am Testdatensatz, in zwei Messungen bestätigt. Die Bewertung bleibt trotzdem stehen: Ein Dokument ist keine Messreihe. |
| R2 | Anforderungsänderungen | mittel / mittel | **Nicht eingetreten.** Der Sprint-Umfang blieb in allen drei Sprints unverändert. |
| R3 | Technische Überraschungen | mittel / mittel | **Eingetreten**, in einer Form, die ich nicht auf dem Zettel hatte: pdfium verweigert eine zweite Bindung. Gekostet: ein halber Tag. |
| R4 | Kein eindeutiges Produktbild | hoch / hoch | **Eingetreten wie erwartet.** Der erste Ansatz fand 3 von 7 Bildern. Die Massnahme griff: kein eindeutiges Bild, kein Vorschlag, manueller Weg offen. |
| R5 | Zeitkonflikt mit dem Kundenprojekt | niedrig / mittel | **Nicht eingetreten.** Die Arbeit lief innerhalb des Kundenprojekts statt daneben. |

Zwei Dinge fallen auf. Erstens war **R4 das einzige Risiko, dessen Massnahme ich wirklich gebraucht habe**, und es war auch das einzige, das vorab mit „hoch/hoch" bewertet war. Die Bewertung hat ihren Zweck erfüllt. Zweitens traf der eigentliche Zeitverlust kein bewertetes Risiko, sondern eine Lücke in der Planung: die Dokumentation selbst. Ein Risikoregister findet, was man sich vorstellen kann; was fehlt, findet es nicht.

## SWOT gegen den tatsächlichen Verlauf

| Vorab angenommen | Was daraus wurde |
|---|---|
| Stärke: Retail-Vorerfahrung | Hat getragen. Die Feldauswahl und die Frage nach der Belegbarkeit stammen direkt daher. |
| Stärke: Rust und Clean Architecture erprobt | Hat getragen, siehe die 332 Unit-Tests ohne Datenbank. |
| Schwäche: Einzelentwickler ohne Review | Spürbar bei den Ports, die ich zweimal geschnitten habe. Ein zweites Augenpaar hätte das früher gesehen. |
| Schwäche: keine pdfium-Erfahrung | Genau eingetreten, siehe R3. |
| Risiko: Modellverhalten ändert sich | Nicht eingetreten, aber nicht entwarnt: Die Pipeline ist so gebaut, dass Regeln über der Modellantwort stehen, gerade deswegen. |
| Chance: Lösung über die Arbeit hinaus nutzbar | Bestätigt. Die Weiterentwicklung nach der Diplomarbeit ist vorgesehen. |

## Architektur-Alternativen im Vergleich

Zwei Entscheidungen hätten anders ausfallen können, und beide waren echte Abwägungen.

**Erstens: Pipeline mit festen Knoten statt Agentenschleife.** Eine Agentenschleife hätte das Modell selbst entscheiden lassen, welcher Schritt als Nächstes kommt. Das klingt flexibler und wäre für diese Aufgabe falsch gewesen: Die Reihenfolge steht vorher fest. Eine Schleife, die sich jedes Mal neu überlegt, was sie schon weiss, kostet zusätzliche Modellaufrufe und macht einen Fehlschlag unauffindbar, weil kein Knoten benannt ist, an dem es brach. Die feste Pipeline kostet auf einem sauberen Dokument genau einen Aufruf; eine Agentenschleife hätte für dasselbe Ergebnis ein Vielfaches gebraucht. Der Preis der Entscheidung: Ein wirklich neuartiger Dokumenttyp braucht einen neuen Knoten statt nur einen neuen Prompt.

**Zweitens: Nur einfügender Speicher statt änderbarer Datensätze.** Der naheliegende Entwurf wäre eine Produkttabelle, die man aktualisiert. Stattdessen entsteht ein Produkt durch Freigabe und wird danach nie überschrieben; Korrekturen passieren, solange die Werte Vorschläge sind. Das kostet Schema-Komplexität und bringt zwei Dinge, die diese Arbeit braucht: Jeder Datensatz ist auf genau eine Entscheidung einer benannten Person zurückführbar, und es bleibt messbar, wie oft die Extraktion danebenlag, weil der ausgelesene Wert neben der Korrektur erhalten bleibt. Der Preis: Eine fachliche Änderung an einem freigegebenen Produkt ist nicht vorgesehen und müsste als eigener Vorgang entworfen werden.

## Das grösste Learning: Ich habe am falschen Ende optimiert

Die Erkenntnis, die ich aus dieser Arbeit am ehesten mitnehme, kam aus einem Fehler, den ich selbst gemacht habe.

Ich wollte die Extraktion schneller und zuverlässiger machen und habe dafür Benchmarks gebaut: Durchläufe aufzeichnen, Fehler zählen, nachsehen, an welchem Schritt der Pipeline es brach. Dann habe ich genau dort optimiert, wo die meisten Fehler auftraten. Das fühlte sich methodisch an, es war messbasiert, und es war trotzdem falsch herum gedacht.

Denn was in dieser Auswertung fehlte, waren die Durchläufe, die **gar keine Antwort zurückgebracht** hatten. Keine Fehlermeldung, kein Eintrag, nichts: still gescheitert. In meiner Fehlerstatistik tauchten sie nicht auf, weil sie nichts hinterlassen hatten, worüber sich eine Statistik führen liesse. Ich habe also die ganze Zeit die Fälle verbessert, die zurückgekommen sind, und dabei die übersehen, die es nicht geschafft haben.

Dafür gibt es ein bekanntes Bild. Im Zweiten Weltkrieg untersuchte das US-Militär zurückgekehrte Bomber und markierte jedes Einschussloch, um zu entscheiden, wo die Panzerung verstärkt werden sollte. Das Ergebnis sah so aus:

![Zurückgekehrte Bomber mit markierten Einschusslöchern](docs/images/flugzeug-einschuesse.svg)

*Die Treffer häufen sich an Flügeln, Rumpf und Heck. Der naheliegende Schluss: dort verstärken, wo die meisten Löcher sind.*

Der Statistiker Abraham Wald widersprach genau dieser Schlussfolgerung. Verstärkt werden müsse dort, wo **keine** Löcher sind, nämlich vorne. Die Maschinen mit Treffern an dieser Stelle seien nie zurückgekommen und fehlten deshalb in der Auswertung.[^wald]

![Die Auflösung: die Front ohne Treffer](docs/images/flugzeug-aufloesung.svg)

*Dieselbe Auswertung, eine Frage später: Der Bereich ohne Löcher ist nicht der sichere, sondern der tödliche. Was fehlt, ist das Signal.*

Genau das war mein Fehler, nur mit Pipeline-Durchläufen statt Flugzeugen. Die Lehre daraus steckt heute im System, und zwar an der wichtigsten Stelle: **Was fehlt, muss sichtbar werden, statt zu verschwinden.** Ein Wert, dessen Fundstelle sich nicht finden lässt, wird zum Befund, statt stillschweigend übernommen zu werden. Ein Produkt, zu dem kein eindeutiges Herstellerbild gefunden wird, bekommt kein Bild, statt ein ungefähr passendes. Ein Durchlauf, der nicht konvergiert, wird nach einer festen Zeit abgegeben, statt endlos weiterzulaufen.

Das ist derselbe Gedanke wie beim Fundstellen-Nachweis, nur eine Ebene höher: Nicht nur ein einzelner Wert braucht einen Beleg, auch die eigene Auswertung braucht einen Blick auf das, was in ihr nicht vorkommt. Eine Statistik zeigt, was zurückgekommen ist. Was nicht zurückkam, muss man sich selbst dazudenken.

## Was ich sonst mitnehme

**Was deterministisch geht, sollte nicht geraten werden.** Eine EAN-Prüfziffer ist Arithmetik, eine Masszerlegung ist Zeichenkettenverarbeitung. Beides an ein Modell zu geben, kostet Geld und macht das Ergebnis unprüfbar.

**Nichts zurückzugeben ist ein Ergebnis.** Ein Produkt ohne Bild fällt auf und wird ergänzt. Ein Produkt mit dem Foto des Nachbarmodells steht im Shop, bis es jemandem auffällt. Lieber eine Lücke, die man sieht, als eine Antwort, die man glaubt.

**Vor dem besseren Modell den besseren Zugang prüfen.** Gleiches Modell, gleiche Artikel, anderer Zugang: doppelt so viele Treffer. Die Frage ist selten, ob ein Modell etwas kann, sondern ob es an das herankommt, was es dafür braucht.

**Eine Oberfläche ist die Rechnung für jede frühere Abkürzung.** Jede saubere Grenze aus Sprint 1 und 2 wurde in Sprint 3 zu einem Feature, das nur noch gezeichnet werden musste.

---
---

# Anhang · Quellen und Glossar

## Quellenverzeichnis

**Literatur und Standards**

- Schwaber, K. & Sutherland, J. (2020): *The Scrum Guide*. https://scrumguides.org/
- Cohn, M. (2005): *Agile Estimating and Planning*. Prentice Hall.
- Wald, A. (1943): *A Method of Estimating Plane Vulnerability Based on Damage of Survivors*. Statistical Research Group, Columbia University.
- Marc Aurel: *Selbstbetrachtungen*, Buch V, 20.
- Doctorow, E. L., zitiert in: Plimpton, G. (Hrsg.) (1988): *Writers at Work: The Paris Review Interviews*, Eighth Series.

**Technische Dokumentation**

- Anthropic: *Pricing*. https://platform.claude.com/docs/en/about-claude/pricing (abgerufen am 14.12.2026)
- Anthropic: *Claude API Documentation*. https://platform.claude.com/docs/
- Shopify: *GraphQL Admin API*. https://shopify.dev/docs/api/admin-graphql
- `pdfium-render`: Rust-Bindung für pdfium. https://github.com/ajrcarey/pdfium-render
- Projekt-Repositories: `pimflow-backend`, `pimflow-frontend` (private Repositories des Kundenprojekts, Übergabe als ZIP mit der Abgabe)

**Projektinterne Grundlagen**

- Merkblatt A, TBZ Höhere Fachschule, Stand Juni 2026: Bewertungsraster und Pflichtinhalte der Diplomarbeit
- Unterschriebene Projektbeschreibung inklusive Zusatzvereinbarungen
- Rückmeldungen der Experten zu den Semesterarbeiten SA4 und SA5
- Erhebung der Erfassungszeiten beim Kunden, Dezember 2026

Fremde Inhalte sind an der betreffenden Stelle als Fussnote gekennzeichnet. Alle Grafiken in `docs/images/` sind selbst erstellt; die Board- und Verlaufsabbildungen sind Bildschirmfotos aus Linear.

## Glossar

| Begriff | Bedeutung in dieser Arbeit |
|---|---|
| **Attributwert** | Ein einzelner Wert eines Produkts, etwa EAN, Gewicht oder Preis. Elf je Produkt. |
| **Belegquote** | Anteil der Werte, zu denen eine Fundstelle im Dokument gefunden wurde. |
| **Correctness** | Anteil korrekt ausgelesener Attributwerte an allen erwarteten, gemessen gegen bekannte Sollwerte. |
| **EAN** | Europäische Artikelnummer, 13-stellig mit Prüfziffer. |
| **Eskalation** | Wechsel auf ein stärkeres Modell, wenn eine Antwort unbrauchbar ist. Nach Fähigkeit, nicht durch Wiederholung. |
| **Fixture** | Das Test-PDF samt von Hand erfassten Sollwerten, Grundlage jeder Messung. |
| **Fundstelle** | Seite und Rechteck im Dokument, aus dem ein Wert gelesen wurde. Von pdfium vermessen, nicht vom Modell genannt. |
| **Human-in-the-Loop** | Arbeitsweise, bei der das System vorschlägt und ein Mensch entscheidet. |
| **Konfidenz** | Einschätzung, wie sicher ein Wert gelesen wurde. Regelergebnisse überstimmen die Selbsteinschätzung des Modells. |
| **Nachbesserung** | Zweiter, gezielter Modellaufruf nur für Felder, die die Regeln beanstandet haben. |
| **Pipeline** | Die sechs festen Schritte vom PDF zum Vorschlag: extract, anchor, normalise, validate, repair, score. |
| **Port** | Schnittstelle, die die Domäne definiert und die Infrastruktur erfüllt. Grundlage der Testbarkeit ohne Datenbank. |
| **Prüfsumme (SHA-256)** | Fingerabdruck einer Datei. Erkennt den Testdatensatz unabhängig vom Dateinamen. |
| **Run** | Eine Prüfsitzung: ein Mensch geht die Produkte eines Dokuments durch und schliesst sie ab. |
| **Story Point** | Relatives Mass für den Aufwand einer User Story, hier nach Fibonacci bis maximal 8. |
| **Vorschlag (Proposal)** | Ein noch nicht entschiedenes Produkt mit allen ausgelesenen Werten, Befunden und Fundstellen. |
| **Velocity** | Abgeschlossene Story Points je Sprint, Grundlage für Planung und Vergleich. |
