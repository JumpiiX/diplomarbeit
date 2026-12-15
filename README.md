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
- **Product Backlog:** [im Anhang](#anhang--product-backlog), alle 33 Tickets über drei Sprints
- **Issue-Tracking:** Linear, Team *Diplomarbeit*, Tickets `TBZ-2` bis `TBZ-34`
- **Quellcode:** Backend und Frontend liegen in privaten Repositories des Kundenprojekts. Aus Vertraulichkeitsgründen besteht während der Projektlaufzeit kein Zugriff; der vollständige Quellcode wird den Experten mit der Abgabe als ZIP-Archiv übergeben (siehe [Zugang zum Quellcode](#zugang-zum-quellcode)).

---

## Inhaltsverzeichnis

**Projekt-Übersicht**
- [Management Summary](#management-summary)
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
- [Risikomanagement](#risikomanagement)
- [SWOT-Analyse](#swot-analyse)
- [Definition of Done](#definition-of-done)
- [Arbeitsweise mit Linear](#arbeitsweise-mit-linear)
- [Kommunikation mit den Experten](#kommunikation-mit-den-experten)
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

**Wirtschaftlichkeit**
- [Wirtschaftlichkeitsbetrachtung](#wirtschaftlichkeitsbetrachtung)

**Anhang**
- [Product Backlog](#anhang--product-backlog)

---

## Management Summary

Im Schweizer Retail werden Produktstammdaten bis heute überwiegend von Hand erfasst. Lieferanten schicken Datenblätter und Kataloge als PDF, Mitarbeitende tippen Produktname, EAN, Gewicht und Masse Feld für Feld ab. Bei grossen Händlern ist das keine Nebentätigkeit, sondern eine eigene Abteilung. Der Aufwand wächst mit dem Sortiment, die Fehlerquote bleibt, und die investierte Zeit erzeugt keinen Wert über die reine Übertragung hinaus.

PIMFLOW automatisiert diesen Schritt, ohne die Verantwortung dafür abzugeben. Ein Sprachmodell liest das Lieferantendokument und schlägt die enthaltenen Produktdaten strukturiert vor. Zu jedem Wert wird die Stelle im Dokument mitgeliefert, aus der er stammt. Ein Fachanwender prüft, korrigiert und gibt frei. Erst dann entsteht ein Produkt.

Der Satz, der die ganze Architektur trägt: **Das System schlägt vor, der Mensch entscheidet.** Nichts erreicht den Stammdatenspeicher ohne ausdrückliche Freigabe einer namentlich erfassten Person. Das ist zugleich die Antwort auf die Schwäche jedes Sprachmodells: Es kann sich irren, und deshalb darf es nicht das letzte Wort haben.

**Ergebnis nach Sprint 1:** Ein Lieferantendokument kann über die API hochgeladen und ausgelesen werden. Am gemeinsam mit dem Kunden definierten Testdatensatz wurden **66 von 66 erwarteten Attributwerten korrekt erkannt**, das sind 100 % bei einem Zielwert von 99 %. Kein Wert wurde erfunden. Zu 96,97 % der Werte konnte die Fundstelle im Dokument nachgewiesen werden; die beiden Ausnahmen sind genau die zwei Felder, die im Dokument nicht vorkommen und korrekt als fehlend gemeldet wurden.

**Ergebnis nach Sprint 2:** Der Weg vom PDF bis in den Shop ist geschlossen. Zu jedem erkannten Produkt wird ein Bild auf der Seite des Herstellers gesucht, und zwar nur dort. Ein geprüfter Vorschlag wird namentlich freigegeben, und das freigegebene Produkt steht mitsamt Bild im Shopify-Shop. Am Testdatensatz fand die Suche zu **6 von 6 Produkten** ein Bild, ausschliesslich von Herstellerseiten; die Messung aus Sprint 1 wurde wiederholt und bestätigt: erneut 66 von 66 Werten korrekt.

**Ergebnis nach Sprint 3:** PIMFLOW hat ein Gesicht. Der gesamte Ablauf (hochladen, prüfen, korrigieren, freigeben) läuft über die Weboberfläche, ohne dass der Fachanwender die API kennt. Das Herzstück ist sichtbar geworden: Wer über ein Feld fährt, sieht die Stelle im Dokument hervorgehoben, aus der der Wert stammt. Damit ist das Versprechen aus Sprint 1, dass jeder Wert auf seinen Beleg zeigt, nicht mehr nur eine API-Antwort, sondern ein Blick.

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

Das ist keine Stilfrage. Es ist der Grund, weshalb 324 Unit-Tests ohne laufende Datenbank durchlaufen, in 0,10 Sekunden. Läge die Fachlogik in den Handlern, bräuchte jeder dieser Tests einen HTTP-Server und eine Datenbank, und niemand würde sie mehr bei jedem Speichern laufen lassen.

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

Eine geteilte Festlegung, wann eine Aufgabe fertig ist. Ohne sie bedeutet „erledigt" bei jedem Ticket etwas anderes, und der Sprint-Fortschritt wird unvergleichbar.[^scrum] Meine Fassung steht unter [Definition of Done](#definition-of-done).

### Risikomanagement

Risiken werden nach Eintrittswahrscheinlichkeit und Auswirkung bewertet und mit einer Massnahme versehen. Der Nutzen liegt weniger in der Bewertung als im Zwang, vor dem Projekt zu benennen, was schiefgehen kann, und nach dem Projekt nachzusehen, ob man richtig lag.

[^scrum]: Schwaber, K. & Sutherland, J. (2020): *The Scrum Guide*. https://scrumguides.org/
[^cohn]: Cohn, M. (2005): *Agile Estimating and Planning*. Prentice Hall.

---

## Sprints und Meilensteine

![Sprints und Meilensteine](docs/images/sprints.svg)

| Sprint | Zeitraum | Dauer | Story Points | Tickets | Termine |
|---|---|---|---|---|---|
| 1: Fundament und Extraktion | 14.09. – 11.10.2026 | 4 Wochen | 51 | 11 | ZP1: 19.10.2026 |
| 2: Qualität, Bilder und Shop | 12.10. – 08.11.2026 | 4 Wochen | 55 | 10 | ZP2: 16.11.2026 |
| 3: PIMFLOW Oberfläche und Abgabe | 09.11. – 18.12.2026 | 5½ Wochen | 59 | 12 | ZP3: 14.12.2026 · Abgabe: 18.12.2026 |

**Die Sprints 1 und 2 sind exakt gleich lang**, als Voraussetzung für den Velocity-Vergleich: Bei ungleich langen Sprints sagt eine höhere Punktzahl nur, dass mehr Zeit zur Verfügung stand. Auch das ist eine Konsequenz aus der letzten Rückmeldung. **Sprint 3 schliesst die Abgabephase mit ein** und läuft bis zur Abgabe am 18.12.: In den letzten anderthalb Wochen entstehen Oberfläche, Schulung und Abgabefassung der Dokumentation nebeneinander, und eine künstliche Grenze zwischen „Sprint" und „Abgabe" würde dieselbe Arbeit nur auf zwei Etiketten verteilen. Für den Velocity-Vergleich wird Sprint 3 deshalb auf seinen Zeitraum bezogen statt direkt neben die beiden Vier-Wochen-Sprints gestellt.

Die Punkteverteilung 51 / 55 / 59 liegt innerhalb von ±7 % um den Mittelwert. Eine weitere Angleichung würde die fachliche Reihenfolge zerreissen: Die Messung der Extraktionsgüte setzt die Extraktion voraus, die Anzeige der Fundstelle deren Berechnung.

Die Zwischenpräsentationen 1 und 2 liegen jeweils acht Tage nach Sprint-Ende: Der Sprint ist zum Zeitpunkt der Präsentation abgeschlossen, die Zahlen stehen fest, und der Burndown lässt sich auswerten statt hochrechnen. Die ZP3 liegt vier Tage vor der Abgabe und zeigt den Stand kurz vor dem Abschluss.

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

**Eingetreten in Sprint 1:** R3, in einer Form, die ich nicht auf dem Zettel hatte: pdfium verweigert eine zweite Bindung im selben Prozess. Details unter [Durchführung](#da-7--fundstelle-im-dokument-belegen).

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
| Microsoft Teams | Projektjournal, organisatorische Abstimmung | laufend |
| Zwischenpräsentationen | Sprint Review mit beiden Experten | 3× je Sprint |
| Abstimmung vor Ort | fachliche Fragen mit dem Firmenexperten | nach Bedarf |

**Zum Verzicht auf wöchentliche Statusberichte:** Merkblatt A führt sie als eigenes Bewertungskriterium. Die unterschriebene Projektbeschreibung sieht vor, darauf zu verzichten. An ihre Stelle treten das fortlaufende Projektjournal (TBZ-12) und die drei Zwischenpräsentationen.

Das ist kein Weglassen, sondern ein Ersatz mit einer anderen Eigenschaft: Ein Journaleintrag entsteht, wenn etwas entschieden oder verworfen wurde, nicht nach Kalender. Ein Wochenbericht in einer Woche ohne Entscheidung beschreibt nichts; ein Journal überspringt sie einfach. Was nachträglich rekonstruiert wird, ist ohnehin keine Beobachtung mehr, sondern eine Erinnerung.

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

Merkblatt A bewertet in sieben Bereichen. Diese Zuordnung zeigt, worin sie in dieser Arbeit sichtbar werden.

| Bereich | Kriterium | Abgedeckt durch |
|---|---|---|
| 1 Wissen | Fachwissen, Hintergründe, neu erarbeitetes Wissen | TBZ-7, TBZ-8 (Modellanbindung, pdfium), Technologieentscheide |
| 2 Praktische Arbeiten | Infrastruktur, technische Umsetzung | TBZ-2, TBZ-5 |
| 2 Praktische Arbeiten | Schulung und Schulungsunterlagen | TBZ-33 (Sprint 3) |
| 3 Intellektuelle Fähigkeiten | Problemdiagnose, Zusammenhänge, Urteilsvermögen | TBZ-9, TBZ-18, TBZ-21 |
| 4 Organisatorische Fähigkeiten | Projektabwicklung, Steuerung | Linear-Cycles, Burndown je Sprint |
| 4 Organisatorische Fähigkeiten | Wöchentlicher Statusbericht | ersetzt durch TBZ-12 und die drei Zwischenpräsentationen |
| 4 Organisatorische Fähigkeiten | Zwischenpräsentationen | ZP1 bis ZP3 |
| 5 Soziale Kompetenzen | Zusammenarbeit, Ausdauer | Zusammenarbeit mit dem Firmenexperten, TBZ-12 |
| 6 Präsentation & Dokumentation | Dokumentation, Kolloquium, Management Summary | diese Dokumentation, TBZ-34 |
| 7 Zielerreichung | Umsetzung der definierten Ziele | TBZ-21 (Correctness ≥ 99 %), Sprint Goals |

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
| TBZ-2 | Projektfundament aufsetzen | Must | 3 | Erledigt |
| TBZ-3 | Schichtenarchitektur festlegen | Must | 3 | Erledigt |
| TBZ-4 | Produktdaten als Typen modellieren | Must | 5 | Erledigt |
| TBZ-5 | Produktdaten dauerhaft speichern | Must | 5 | Erledigt |
| TBZ-6 | Lieferantendokument hochladen | Must | 5 | Erledigt |
| TBZ-7 | Produktdaten mit einem Sprachmodell auslesen | Must | 8 | Erledigt |
| TBZ-8 | Fundstelle im Dokument belegen | Must | 8 | Erledigt |
| TBZ-9 | Werte vereinheitlichen und prüfen | Must | 5 | Erledigt |
| TBZ-10 | Jede Handlung nachvollziehbar protokollieren | Must | 3 | Erledigt |
| TBZ-11 | Fehler an der HTTP-Grenze abbilden | Must | 3 | Erledigt |
| TBZ-12 | Projektjournal führen | Must | 3 | Erledigt |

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

Alle Akzeptanzkriterien zu allen elf Tickets stehen im [Product Backlog im Anhang](#anhang--product-backlog).

![Burndown Sprint 1](docs/images/burndown-sprint1.svg)

*Burndown aus den Linear-Daten zu Cycle 1: Die blaue Linie ist der offene Umfang im Cycle, gestrichelt der ideale Verlauf. Die Stufen entstehen, weil der Ticket-Status gebündelt gepflegt wurde; die 14 Punkte am Cycle-Ende sind die vier Tickets, deren Umstellung auf `Done` erst nach Sprint-Ende nachgetragen wurde. Fachlich war der Milestone am 8. Oktober abgeschlossen, drei Tage vor Sprint-Ende.*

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

Die Koordinaten sind seitenrelativ in Prozent gespeichert, dazu das Seitenverhältnis. So bleibt die Fläche unabhängig davon, in welcher Grösse ein Dokument später dargestellt wird. Die grafische Hervorhebung ist TBZ-24 in Sprint 3.

**Was mich Zeit gekostet hat:**

Die Textsuche darf nicht exakt sein. Ein PDF bricht Zeilen um und setzt Leerzeichen, wo im Layout welche gebraucht werden, nicht wo im Text welche stehen. Ein Zitat wie `12,5 x 8,4 x 5,1 cm` kann im Dokument über einen Zeilenumbruch verteilt sein. Die Suche normalisiert deshalb Leerraum, bevor sie vergleicht.

Und die pdfium-Sache: Die Bibliothek initialisiert prozessweiten Zustand und verweigert eine zweite Bindung. Im ersten Anlauf band jeder Aufruf neu, was im Einzeltest funktionierte und beim parallelen Testlauf abstürzte. Die Fehlermeldung deutete auf ein Speicherproblem, was in die Irre führte. Die Lösung ist ein Singleton hinter einem Mutex, und die Erkenntnis daraus lautet, dass eine C-Bibliothek eigene Regeln mitbringt, egal wie sicher die Sprache darüber ist.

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
| `application/` (Anwendungsfälle, Pipeline) | 98 |
| `infrastructure/claude/` (Modellanbindung) | 73 |
| `infrastructure/shopify/` (Vorarbeit Sprint 2) | 24 |
| `infrastructure/pdf/` (Fundstellensuche) | 12 |
| `config.rs` (Konfigurationsprüfung) | 9 |
| `infrastructure/storage/` (Dateiablage) | 7 |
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

Die Fixture wird über die Prüfsumme der Datei erkannt, nicht über den Dateinamen. Ein Name lässt sich jedem Upload geben, eine Prüfsumme nicht. So kann keine Messung gegen ein Dokument entstehen, für das niemand Sollwerte hinterlegt hat.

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

**100 % an einem Dokument sind nicht 100 % im Betrieb.** Der Testdatensatz ist realistisch aufgebaut, aber es ist ein Dokument. Ein Katalog mit anderem Layout, schlechterem Druck oder einer Sprache, die das Modell seltener gesehen hat, kann zu anderen Ergebnissen führen. Die Messung gegen hinterlegte Sollwerte ist TBZ-21 in Sprint 2.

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
| 3 | Eigener Abschnitt zur pdfium-Rechnung, Schritt für Schritt, mit Grafik | beim Schreiben | offen |
| 4 | Umfang bei ZP2 erneut gegen den verbleibenden Zeitraum spiegeln | 16.11.2026 | offen |

---

## Sprint 1 Retrospektive

> „It's like driving a car at night. You only see as far as your headlights, but you make the whole trip that way."
> Steve Jobs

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

Alle Akzeptanzkriterien zu allen zehn Tickets stehen im [Product Backlog im Anhang](#anhang--product-backlog).

![Burndown Sprint 2](docs/images/burndown-sprint2.svg)

*Burndown aus den Linear-Daten zu Cycle 2, Umfang 69 Punkte inklusive der vier mitgewanderten Sprint-1-Tickets: Sieben der zehn Sprint-2-Tickets schlossen innerhalb des Cycles; die 16 offenen Punkte am Ende sind TBZ-19, TBZ-21 und TBZ-22, die am Montag nach Cycle-Ende auf `Done` gingen.*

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

Der erste Ansatz war eine Websuche: Das Modell bekommt Suchtreffer und liefert eine Bildadresse. Das fand **3 von 7 Artikeln**. Der Grund ist kein Modellversagen: Ein Suchtreffer kennt die **Wörter** einer Seite, aber fast nie die **Adresse des Bildes** darauf.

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

Die Messung aus Sprint 1 wurde zur festen Einrichtung: Das Test-PDF liegt als Fixture im Repository, die Sollwerte daneben, und erkannt wird das Dokument an seiner SHA-256-Prüfsumme: Ein Name lässt sich jedem Upload geben, eine Prüfsumme nicht. Das Ergebnis steht im [Review](#sprint-2-review).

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
| `application/` | 98 | 102 |
| `infrastructure/claude/` | 73 | 73 |
| `infrastructure/shopify/` | 24 | 26 |
| `infrastructure/pdf/` | 12 | 12 |
| `infrastructure/storage/` | 7 | 9 |
| `config.rs` | 9 | 9 |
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
| Tokens | 6 445 Eingabe, 2 796 Ausgabe |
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

Der Vorbehalt aus Sprint 1 gilt unverändert, und er ist eher grösser geworden als kleiner: Sprint 1 hatte eine breitere Messung über mehrere Dokumente in Aussicht gestellt. Sie ist nicht entstanden: Sollwerte liegen weiterhin nur für das eine vereinbarte Dokument vor, und auch die Bildsuche ist an einem kleinen Satz von sieben Artikeln bemessen. Was die Zahlen belegen, ist eng: Dieses Dokument wird fehlerfrei gelesen, und zu diesen Produkten findet die Suche Herstellerbilder. Mehr behaupten sie nicht.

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
| 2 | pdfium-Abschnitt (Massnahme 3 aus ZP1) | beim Schreiben der Abgabefassung | offen |

---

## Sprint 2 Retrospektive

> „The obstacle is the way. What stands in the way becomes the way."
> Marc Aurel, *Selbstbetrachtungen*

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

Ein Lieferantendokument geht hinein; heraus kommen geprüfte, namentlich freigegebene Produkte, die mitsamt Herstellerbild im Shopify-Shop stehen. Alle fünf Projektziele sind damit über die API belegt: gemessen, nicht behauptet.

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

*Burndown aus den Linear-Daten zu Cycle 3, Umfang 75 Punkte inklusive der drei aus Sprint 2 übernommenen Tickets, die gleich zu Beginn schlossen: Fünf Sprint-3-Tickets schlossen im Cycle-Fenster bis zum 6.12.; die 36 offenen Punkte wurden in der Abgabewoche abgeschlossen, in der Sprint 3 weiterlief.*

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

> **Einzufügen:** Datum, Teilnehmende und Rückmeldungen der durchgeführten Einführung in [einfuehrung-rueckmeldungen.md](docs/schulung/einfuehrung-rueckmeldungen.md).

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

**Termin:** Woche vom 14.12.2026
**Teilnehmende:** Corrado Parisi (Schulexperte), Andrej Birka (Firmenexperte)
**Form:** Sprint Review, erstmals vollständig über die Weboberfläche, ohne ein einziges `curl`

**Geplanter Ablauf**

| # | Schritt |
|---|---|
| 1 | Stand, Board und Burndown aus Linear |
| 2 | Dokument per Ziehen hochladen, Analyse mit Bildsuche starten |
| 3 | Prüfansicht: Fundstelle im Dokument beim Überfahren eines Feldes (der Moment des Sprints) |
| 4 | Einen Wert korrigieren, ein Bild ersetzen, Produkte freigeben |
| 5 | Abschlussbericht und Shop-Stand zeigen, Produkte im Storefront |
| 6 | Ausblick: Abgabe am 18.12., Kolloquium im Januar |

### Wie es gelaufen ist

> **Einzufügen nach dem Termin:** Verlauf der Vorführung, Rückmeldung der Experten, offene Fragen. Festzuhalten unmittelbar nach der Präsentation (`demo/sprint-3/zp3-feedback.md`).

### Massnahmen

> **Einzufügen nach dem Termin.**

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

**Als Nächstes:** Abgabe am 18.12., dann Kolloquium und mündliche Prüfung im Januar.

---
---

# Wirtschaftlichkeitsbetrachtung

Die Projektinhalte verlangen eine Bewertung hinsichtlich Kosten-Nutzen, Ressourcen, Nachhaltigkeit und Skalierbarkeit. Der Grundsatz dieser Rechnung steht im Backlog (DA-32): **Sie bleibt bei dem, was belegbar ist.** Jede Zahl ist entweder gemessen, erhoben oder als Annahme gekennzeichnet, denn eine erfundene Vergleichszahl würde die ganze Rechnung wertlos machen.

## Was die maschinelle Erfassung kostet

Die Datengrundlage liefert das System selbst: Zu jeder Extraktion werden Token, Modellaufrufe und Dauer gespeichert. Die Zahlen stammen aus der [Messung vom 10.12.2026](#die-messung) am Testdatensatz mit sechs Produkten; die Modellpreise von der offiziellen Preisliste.[^preise]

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

Der Zeitaufwand wurde beim Kunden erhoben, nicht geschätzt: **rund 5 Minuten je Produkt** für das Abtippen der Attribute aus dem Lieferantendokument samt Bildrecherche, erhoben als etwa 30 Minuten für ein Dokument vom Zuschnitt des Testdatensatzes mit sechs Produkten (Erhebung beim Kunden, Dezember 2026).

Für die Umrechnung in Geld braucht es einen Stundensatz. Angesetzt werden **CHF 60 Vollkosten je Stunde**; die Rechnung lässt sich mit jedem anderen Satz linear nachziehen.

| | je Produkt | je Katalog mit 200 Produkten |
|---|---|---|
| Zeit | 5 Min. | ~17 Arbeitsstunden |
| Kosten bei CHF 60/h | CHF 5 | CHF 1 000 |

## Gegenüberstellung

Die maschinelle Erfassung ersetzt die Personalzeit nicht vollständig: Der Mensch prüft und gibt frei, und diese Prüfzeit darf nicht unterschlagen werden. In den eigenen Prüfdurchläufen während der Entwicklung dauert ein Produkt ohne Befunde **rund 5 Sekunden**: Jeder Wert trägt seine Fundstelle, und nur Beanstandetes muss angefasst werden. Durchsehen und Bestätigen, kein Erfassen. Der Wert ist eine eigene Beobachtung und im Betrieb beim Fachanwender zu validieren; ein Produkt mit Befunden oder Korrekturen kostet entsprechend mehr.

| je Produkt | manuell | mit PIMFLOW |
|---|---|---|
| Personalzeit | 5 Min. (erhoben) | ~5 Sek. Prüfung (beobachtet) |
| Personalkosten (CHF 60/h) | CHF 5 | CHF 0.10 |
| API-Kosten | – | < $1 (obere Schranke), davon $0,003 gemessen fürs Lesen |
| **je 200-Produkte-Katalog** | **~17 h · CHF 1 000** | **~17 Min. · CHF 17 + < $200 API** |

**Die Zeitersparnis liegt damit bei rund 98 Prozent der Personalzeit:** Aus 17 Arbeitsstunden je Katalog werden 17 Minuten. Die Aussage ist robust gegen beide Unsicherheiten dieser Rechnung: Selbst wenn die Prüfung im Betrieb zehnmal länger dauerte als beobachtet, blieben über 80 Prozent der Zeit gespart; und selbst wenn die Bildsuche ihre Kosten-Obergrenze voll ausschöpfte, lägen die Gesamtkosten je Katalog noch immer bei einem Fünftel der manuellen; real ist der API-Anteil mit unter einem Dollar fürs Lesen des ganzen Katalogs vernachlässigbar. Der Wechselkurs USD/CHF ist bei diesem Abstand ohne Einfluss auf die Aussage. Dazu kommt, was keine Minutenzahl abbildet: Die verbleibende Zeit ist Fachleistung (prüfen, entscheiden), die eingesparte war Übertragung.

## Skalierbarkeit und Nachhaltigkeit

**Der Aufwand skaliert mit den Dokumenten statt mit dem Personal.** Das war die Kernkritik an der manuellen Erfassung in der [Problemstellung](#problemstellung): doppeltes Sortiment, doppelter Personalaufwand. Maschinell heisst doppeltes Sortiment doppelte API-Kosten, also Cents statt Stellenprozente. Die Prüfzeit wächst zwar mit, aber sie ist der Teil, der ohnehin beim Menschen bleiben soll.

**Die Architektur hält die Kosten am Boden.** Drei Entscheide aus Sprint 1 und 2 sind hier bares Geld wert:

- **Das kleinste Modell genügt.** Die Messung (TBZ-21) ergab 100 % Correctness mit `claude-haiku-4-5`, dem günstigsten Modell der Familie. Das Design sah ursprünglich Opus vor; der Unterschied ist Faktor 5 beim Preis.
- **Ein sauberes Dokument kostet genau einen Aufruf.** Nachbesserung und Eskalation existieren, laufen aber nur dort, wo Regeln etwas beanstanden. Am Testdatensatz: nie.
- **Aufwand pro Artikel, nicht pro Durchlauf.** Die Bildsuche beginnt klein und eskaliert einzeln; nur der schwere Artikel kostet das grosse Modell.

**Offene Punkte dieser Rechnung**, der Vollständigkeit halber benannt: die beobachteten 5 Sekunden Prüfzeit je Produkt stammen aus den eigenen Durchläufen und sind im Betrieb beim Fachanwender zu validieren; die Verbrauchsdaten der Bildsuche sollten je Suche gespeichert werden, damit aus der Obergrenze ein Messwert wird; und die Betrachtung beruht auf einem Dokumenttyp; ein Katalog mit schlechterem Layout kann Nachbesserungen auslösen und damit teurer lesen.

[^preise]: Modellpreise und Websuche-Gebühr ($10 je 1 000 Suchen, Seitenabruf kostenlos): Anthropic, *Pricing*, https://platform.claude.com/docs/en/about-claude/pricing, abgerufen am 14.12.2026. Alle API-Preise in USD.

---

---
---

# Anhang · Product Backlog

Der vollständige Product Backlog: alle 33 User Stories in Rollen-Form mit ihren Akzeptanzkriterien, je Sprint. Er entstand am 07.09.2026 vor Projektbeginn und wurde anschliessend nach Linear übertragen; der Zeitraum von Sprint 3 ist auf den tatsächlichen Verlauf bis zur Abgabe am 18.12. nachgeführt.

Die Nummern DA-1 bis DA-33 sind die Backlog-Nummern aus der Planung. In Linear wurden die Stories als Tickets TBZ-2 bis TBZ-34 angelegt (Sprint 1: TBZ-2 bis TBZ-12, Sprint 2: TBZ-13 bis TBZ-22, Sprint 3: TBZ-23 bis TBZ-34).

## Sprint 1 · Fundament und Extraktion

**Mo 14.09. – So 11.10.2026 · 4 Wochen · 11 Tickets · 51 Story Points**

**Sprint Goal:** Ein Lieferantendokument kann hochgeladen werden, wird von einem
Sprachmodell gelesen und liefert strukturierte Produktvorschläge, bei denen jeder
Wert auf die Stelle im Dokument zeigt, aus der er stammt.

**Umfang: ausschliesslich Backend und KI.** Kein Oberflächencode.

**Vorführbar zur ZP1** über `curl` gegen die API: PDF hochladen, Extraktion
auslösen, Vorschläge mit Konfidenz und Fundstellen-Koordinaten als JSON abrufen.

---

### DA-1 · Projektfundament aufsetzen

**Als** Software Engineer
**möchte ich** ein lauffähiges Projektgerüst mit typisierter Konfiguration
**damit** jede weitere Arbeit auf einer verlässlichen Grundlage aufsetzt.

**Story Points: 3**

#### Beschreibung

Rust-Projekt mit axum als HTTP-Schicht, PostgreSQL in Docker und einer
Konfiguration, die beim Start einmal aus der Umgebung gelesen und validiert wird.
Fehlt ein Wert oder ist er unbrauchbar, bricht der Prozess sofort ab und benennt
die Variable, statt später beim ersten Zugriff zu scheitern.

Betrifft `src/main.rs`, `src/config.rs`, `docker-compose.yml`.

#### Akzeptanzkriterien

- [ ] `docker compose up -d` startet die Datenbank auf Port 5442
- [ ] `cargo run` startet den Dienst; `GET /api/health` antwortet mit `ok`
- [ ] Konfiguration wird in eine typisierte Struktur gelesen, nicht als Strings verteilt
- [ ] Fehlt `ANTHROPIC_API_KEY`, bricht der Start ab und nennt die Variable
- [ ] Geheimnisse werden in `Debug`-Ausgaben redigiert und erscheinen in keinem Log
- [ ] `.env.example` dokumentiert jede Variable

---

### DA-2 · Schichtenarchitektur festlegen

**Als** Software Engineer
**möchte ich** eine Architektur, in der die Abhängigkeiten nach innen zeigen
**damit** die Fachlogik ohne Datenbank und ohne Netzwerk testbar bleibt.

**Story Points: 3**

#### Beschreibung

Vier Schichten: `domain` (Entitäten, Wertobjekte, Regeln, Ports), `application`
(Anwendungsfälle), `infrastructure` (PostgreSQL, Claude, Dateisystem), `api`
(HTTP). Die Domäne definiert Traits; die Infrastruktur implementiert sie.

Betrifft `src/domain/ports.rs` und den Modulschnitt.

#### Akzeptanzkriterien

- [ ] Die vier Schichten existieren als Module
- [ ] `domain` importiert weder `infrastructure` noch `api`
- [ ] Persistenz, Dateiablage und Extraktion sind als Traits in `domain/ports.rs` definiert
- [ ] Mindestens ein Anwendungsfall ist mit einem Test-Double ohne Datenbank getestet
- [ ] Jede Datei trägt einen Kopfkommentar, der ihre Rolle in der Architektur benennt

---

### DA-3 · Produktdaten als Typen modellieren

**Als** Software Engineer
**möchte ich** Fachwerte als eigene Typen statt als Zeichenketten
**damit** ungültige Zustände gar nicht erst darstellbar sind.

**Story Points: 5**

#### Beschreibung

Bezeichner als Newtypes (`ProductId`, `ProposalId`), Masse als `Grams` und
`Millimetres`, Preise als `Money` in ganzen Rappen. Eingaben werden einmal an der
Grenze in gültige Typen überführt und danach nicht mehr geprüft.

Betrifft `src/domain/ids.rs`, `money.rs`, `measurement.rs`, `product.rs`, `actor.rs`.

#### Akzeptanzkriterien

- [ ] Bezeichner sind Newtypes; drei nackte `Uuid` als Argumente sind nicht möglich
- [ ] `Money` rechnet in ganzen Rappen, nie in Fliesskomma
- [ ] `Grams::parse` und `Millimetres::parse` liefern bei unlesbarer Eingabe einen Fehler, keinen Standardwert
- [ ] Ein Handelnder (`Actor`) ist nicht leer und höchstens 120 Zeichen lang
- [ ] Fehler nutzen `thiserror` mit typisierten Varianten
- [ ] Unit-Tests decken Grenzfälle ab: leer, negativ, überlang, Komma statt Punkt

---

### DA-4 · Produktdaten dauerhaft speichern

**Als** Software Engineer
**möchte ich** Dokumente, Vorschläge und Produkte in PostgreSQL ablegen
**damit** ein Neustart des Dienstes keine Arbeit vernichtet.

**Story Points: 5**

#### Beschreibung

Migrationen, die beim Start automatisch laufen, und Repositories, die das gesamte
SQL einer Tabelle kapseln. Ausschliesslich parametrisierte Abfragen.

Betrifft `migrations/pimflow/`, `src/infrastructure/db/`.

#### Akzeptanzkriterien

- [ ] Migrationen laufen beim Start automatisch
- [ ] Tabellen für `supplier_documents`, `extractions`, `proposals`, `proposal_fields`, `products`
- [ ] Jede Abfrage ist parametrisiert; kein SQL wird aus Zeichenketten zusammengesetzt
- [ ] Repositories implementieren die Traits aus `domain/ports.rs`
- [ ] Eine Entscheidung trägt per Datenbank-Constraint immer Zeitpunkt **und** handelnde Person
- [ ] Integrationstests laufen gegen eine echte Datenbank und legen je Test ein eigenes Schema an

---

### DA-5 · Lieferantendokument hochladen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** ein Datenblatt als PDF hochladen
**damit** die enthaltenen Produktdaten maschinell gelesen werden können.

**Story Points: 5**

#### Beschreibung

Multipart-Upload mit Prüfung der Datei, Ablage im Dateispeicher und Eintrag in der
Datenbank. Eine bereits hochgeladene Datei wird anhand ihrer Prüfsumme erkannt.

Betrifft `src/application/upload_document.rs`, `src/api/handlers/documents.rs`.

#### Akzeptanzkriterien

- [ ] `POST /api/documents` nimmt eine PDF-Datei als Multipart entgegen
- [ ] Der Dateityp wird an den Magic Bytes (`%PDF-`) erkannt, nicht am gemeldeten Content-Type
- [ ] Dateien über 25 MB werden mit HTTP 413 abgewiesen
- [ ] Eine inhaltsgleiche Datei (SHA-256) wird mit HTTP 409 abgewiesen und nennt das bestehende Dokument
- [ ] Jeder Upload nennt die hochladende Person; ohne Namen HTTP 400
- [ ] `GET /api/documents/{id}/file` liefert die Originaldatei zurück
- [ ] Integrationstests decken alle Abweisungsfälle ab

---

### DA-6 · Produktdaten mit einem Sprachmodell auslesen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** die Produktdaten automatisch aus dem Dokument gelesen bekommen
**damit** ich sie nicht Feld für Feld abtippen muss.

**Story Points: 8**

#### Beschreibung

Das PDF wird der Claude API übergeben, die je erkanntem Produkt einen Satz Felder
zurückliefert. Die Antwort ist über ein Schema erzwungen, damit sie nicht als
Freitext ankommt. Zu jedem Wert meldet das Modell seine Konfidenz und den
wörtlichen Textausschnitt, aus dem es den Wert gelesen hat.

Betrifft `src/infrastructure/claude/`, `src/application/extract_document.rs`.

#### Akzeptanzkriterien

- [ ] `POST /api/documents/{id}/extract` liest das Dokument und legt je Produkt einen Vorschlag an
- [ ] Ausgelesen werden: Produktname, Beschreibung, EAN, Hersteller-Nr., Lieferanten-Nr., Marke, Gewicht, Länge, Breite, Höhe, Preis
- [ ] Felder, die keiner dieser Kategorien entsprechen, werden als freie Attribute übernommen
- [ ] Je Feld werden Konfidenz (high/medium/low/missing) und Fundstellen-Zitat mitgeführt
- [ ] Jeder ausgehende Aufruf hat ein Zeitlimit; bei 429 und 5xx wird mit wachsendem Abstand wiederholt
- [ ] Verbrauchte Token, Anzahl Aufrufe und Dauer werden je Extraktion gespeichert
- [ ] Der API-Schlüssel erscheint in keiner Log-Ausgabe
- [ ] Eine unlesbare Modellantwort führt zu einem typisierten Fehler, nicht zu einem Absturz

---

### DA-7 · Fundstelle im Dokument belegen

**Als** Software Engineer
**möchte ich** zu jedem ausgelesenen Wert die Fundstelle im Dokument als Koordinaten ermitteln
**damit** später belegt werden kann, woher der Wert stammt.

**Story Points: 8**

#### Beschreibung

Das Modell meldet den Wortlaut, aus dem es einen Wert gelesen hat. Anschliessend
wird dieser Wortlaut mit pdfium im Dokument gesucht und das umschliessende Rechteck
vermessen. **Die Geometrie stammt damit aus dem Dokument, nie aus dem Modell.**

Ein Zitat, das sich nicht finden lässt, wird als Befund vermerkt. Denn ein Wert,
auf den das Modell nicht zeigen kann, stand möglicherweise nie auf der Seite.

> **Abgrenzung:** Diese Story liefert ausschliesslich die **Berechnung und
> Speicherung** der Koordinaten sowie deren Ausgabe über die API. Die grafische
> Hervorhebung auf dem Dokument ist Gegenstand von DA-23 in Sprint 3.

Betrifft `src/application/pipeline/anchor.rs`, `src/infrastructure/pdf/anchor.rs`.

#### Akzeptanzkriterien

- [ ] Zu jedem Feld mit Zitat werden Seite und Rechteck (oben, links, Breite, Höhe) ermittelt
- [ ] Koordinaten sind seitenrelativ in Prozent, damit sie von einer späteren Darstellungsgrösse unabhängig sind
- [ ] Das Seitenverhältnis wird mitgeführt, damit die Fläche in Sprint 3 massstabsgetreu gezeichnet werden kann
- [ ] Ein nicht auffindbares Zitat erzeugt einen Befund und keinen leeren Bereich
- [ ] pdfium wird als Singleton hinter einem Mutex betrieben, da die Bibliothek keine zweite Bindung zulässt
- [ ] Die Suche toleriert abweichende Leerzeichen und Zeilenumbrüche
- [ ] Die Koordinaten sind über die API abrufbar und per `curl` nachweisbar
- [ ] Unit-Tests belegen Treffer, Fehltreffer und mehrseitige Dokumente

---

### DA-8 · Werte vereinheitlichen und prüfen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** dass offensichtlich falsche Werte markiert werden
**damit** ich meine Prüfung auf die zweifelhaften Stellen richten kann.

**Story Points: 5**

#### Beschreibung

Nach der Extraktion laufen zwei Schritte ohne Modell: Einheiten werden vereinheitlicht
(kg → g, cm → mm, Preis → Rappen), danach greifen Regeln: EAN-Prüfziffer,
Plausibilitätsgrenzen, Pflichtfelder.

**Ein Regelergebnis schlägt die Selbsteinschätzung des Modells in beide Richtungen.**
Das gibt der Konfidenz eine überprüfbare Grundlage statt einer behaupteten.

Betrifft `src/application/pipeline/normalise.rs`, `validate.rs`, `split_dimensions.rs`.

#### Akzeptanzkriterien

- [ ] Gewichte werden zu Gramm, Längen zu Millimetern, Preise zu ganzen Rappen vereinheitlicht
- [ ] Eine kombinierte Massangabe („12,5 x 8,4 x 5,1 cm") wird per Regel in Länge, Breite und Höhe zerlegt
- [ ] Die EAN-13-Prüfziffer wird gerechnet; eine falsche Prüfziffer erzeugt einen Befund
- [ ] Unplausible Werte erzeugen Befunde: Gewicht über 200 kg, Länge über 10 m, Preis über 100 000 CHF
- [ ] Befunde tragen einen Schweregrad: `Rejected` (unbrauchbar) oder `Suspect` (fragwürdig)
- [ ] Ein Befund senkt die Konfidenz des betroffenen Feldes
- [ ] Die Vereinheitlichung ist idempotent: zweimal angewandt ändert sich nichts
- [ ] Ein unlesbarer Wert wird gemeldet und bleibt erhalten, statt verworfen zu werden

---

### DA-9 · Jede Handlung nachvollziehbar protokollieren

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** dass festgehalten wird, wer wann was getan hat
**damit** jede Freigabe später auf eine Person zurückgeführt werden kann.

**Story Points: 3**

#### Beschreibung

Ein Protokoll, das nicht nur die handelnde Person festhält, sondern auch, ob sie
selbst gehandelt hat oder ein Modell in ihrem Auftrag. Ein vom Modell gelesener
Wert ist keine Entscheidung der Person, und das Protokoll muss beides unterscheiden
können.

Betrifft `src/infrastructure/db/audit_log.rs`, `src/domain/actor.rs`.

#### Akzeptanzkriterien

- [ ] Jedes Ereignis speichert Zeitpunkt, Person, Ereignistyp, Gegenstand und Details
- [ ] Bei einer maschinell ausgeführten Handlung wird zusätzlich das Modell vermerkt
- [ ] Upload und Extraktion schreiben Einträge
- [ ] Es werden keine Geheimnisse und keine personenbezogenen Daten protokolliert
- [ ] Strukturiertes Logging über `tracing`, kein `println!`
- [ ] Integrationstest belegt, dass ein Upload einen Protokolleintrag erzeugt

---

### DA-10 · Fehler an der HTTP-Grenze abbilden

**Als** Software Engineer
**möchte ich** dass jeder Fehler als bewusster Statuscode mit stabiler Antwortform ankommt
**damit** ein Aufrufer darauf reagieren kann, ohne Fehlertexte zu interpretieren.

**Story Points: 3**

#### Beschreibung

Domänen- und Infrastrukturfehler werden an der HTTP-Grenze auf Statuscodes
abgebildet. Interne Details werden protokolliert, aber nie an den Aufrufer gegeben.

Betrifft `src/api/error.rs`.

#### Akzeptanzkriterien

- [ ] Jede Fehlerantwort hat dieselbe Form: `{ error: { code, message } }`
- [ ] Statuscodes sind bewusst gewählt: 400, 404, 409, 413, 422, 500, 503
- [ ] Interne Fehlerdetails werden geloggt und nicht ausgeliefert
- [ ] Die Ursachenkette bleibt über `#[source]` erhalten
- [ ] Kein `unwrap()` oder `expect()` im anfragebearbeitenden Code

---

### DA-33 · Projektjournal führen

**Als** Diplomand
**möchte ich** Entscheidungen und Beobachtungen fortlaufend festhalten
**damit** die Experten den Stand jederzeit einsehen können und die Reflexion auf Belegen fusst.

**Story Points: 3**

#### Beschreibung

Merkblatt A verlangt ein „fortlaufendes Projektjournal, z. B. in MS Teams, in dem
zentrale Ereignisse, Entscheidungen, Beobachtungen und Reflexionen nachvollziehbar
festgehalten werden", und dass die Experten „laufend auf den aktuellen
Entwicklungsstand Zugriff haben".

Auf wöchentliche Statusberichte wird gemäss Projektbeschreibung verzichtet; das
Journal und die drei Zwischenpräsentationen treten an deren Stelle.

Ein Eintrag entsteht dann, wenn etwas entschieden oder verworfen wurde, nicht nach
Kalender. Was nachträglich rekonstruiert wird, ist keine Beobachtung mehr, sondern
eine Erinnerung.

#### Akzeptanzkriterien

- [ ] Das Journal wird im Teams-Kanal der Diplomarbeit geführt und ist für beide Experten einsehbar
- [ ] Jede Architekturentscheidung ist mit Datum, Begründung und verworfener Alternative festgehalten
- [ ] Abweichungen von der Planung sind mit Ursache und Massnahme vermerkt
- [ ] Fehlgeschlagene Ansätze sind festgehalten, nicht nur die erfolgreichen
- [ ] Zu jeder Zwischenpräsentation ist die Rückmeldung der Experten dokumentiert
- [ ] Die Einträge sind in der Schlussreflexion als Beleg verwendbar

---

---

## Sprint 2 · Qualität, Bilder und Shop

**Mo 12.10. – So 08.11.2026 · 4 Wochen · 10 Tickets · 55 Story Points**

**Sprint Goal:** Ein geprüftes Produkt gelangt mitsamt Produktbild in den
Shopify-Shop, und die Güte der Extraktion ist an einem definierten Testdatensatz
gemessen.

**Umfang: ausschliesslich Backend, KI und Shopify.** Kein Oberflächencode. Die
einzige sichtbare Oberfläche ist der Shopify-Shop selbst. Er wird nicht gebaut,
sondern über die Shopify API befüllt.

**Vorführbar zur ZP2:** Der vollständige Ablauf vom PDF bis zum angelegten Produkt
im Shop, gezeigt über `curl` gegen die API und anschliessend das fertige Produkt im
Shopify-Storefront. Dazu die gemessene Correctness als Zahl.

---

### DA-11 · Fehlgelesene Werte gezielt nachbessern

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** dass das System bei klar fehlerhaften Werten selbst nachfragt
**damit** ich weniger von Hand korrigieren muss.

**Story Points: 5**

#### Beschreibung

Nur Befunde vom Schweregrad `Rejected` lösen einen zweiten Modellaufruf aus, und
zwar ausschliesslich für die betroffenen Felder, nicht für das ganze Dokument.
Auf einem sauberen Dokument kostet der Durchlauf damit einen einzigen Aufruf.

Betrifft `src/application/pipeline/mod.rs`, `src/infrastructure/claude/extractor.rs`.

#### Akzeptanzkriterien

- [ ] Nur Befunde vom Schweregrad `Rejected` lösen eine Nachbesserung aus
- [ ] Die Anfrage enthält nur die beanstandeten Felder mit dem jeweiligen Problem
- [ ] Höchstens 12 Nachbesserungen je Durchlauf
- [ ] Antworten zu nicht angefragten Feldern werden verworfen
- [ ] Nach der Nachbesserung laufen die Regeln erneut
- [ ] Eine gescheiterte Nachbesserung lässt den Gesamtdurchlauf nicht scheitern
- [ ] Auf einem fehlerfreien Dokument findet genau ein Modellaufruf statt

---

### DA-12 · Bei unbrauchbarer Antwort auf ein stärkeres Modell wechseln

**Als** Software Engineer
**möchte ich** dass bei abgeschnittener Antwort ein grösseres Modell übernimmt
**damit** ein umfangreiches Dokument nicht an der Ausgabegrenze scheitert.

**Story Points: 3**

#### Beschreibung

Eskaliert wird nach Fähigkeit, nicht durch Wiederholung derselben Anfrage. Ein
Zeitfehler oder abgelehnte Zugangsdaten eskalieren bewusst **nicht**, denn ein
grösseres Modell würde daran nichts ändern.

Betrifft `src/application/pipeline/mod.rs`, `src/config.rs`.

#### Akzeptanzkriterien

- [ ] Abgeschnittene oder unlesbare Antworten lösen einen Wechsel auf das stärkere Modell aus
- [ ] Nichtverfügbarkeit und abgelehnte Zugangsdaten lösen **keinen** Wechsel aus
- [ ] Beide Modelle sind über Umgebungsvariablen konfigurierbar
- [ ] Die Extraktion vermerkt, ob eskaliert wurde
- [ ] Unit-Tests belegen beide Richtungen

---

### DA-13 · Einzelne Werte korrigieren oder verwerfen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** einen falschen Wert ersetzen oder ganz verwerfen können
**damit** nur fachlich geprüfte Daten weitergehen.

**Story Points: 5**

#### Beschreibung

„Das ist falsch" und „das muss anders lauten" sind zwei verschiedene Aussagen und
werden getrennt festgehalten (`Replaced` / `Dismissed`). **Der ausgelesene Wert
bleibt in beiden Fällen erhalten**, sonst liesse sich später nicht mehr belegen,
wie oft die Extraktion danebenlag.

> **Abgrenzung:** Diese Story liefert die Regeln und die API-Endpunkte. Die
> Bearbeitung im Browser ist Gegenstand von DA-24 in Sprint 3; hier wird sie per
> `curl` nachgewiesen.

Betrifft `src/application/review_proposal.rs`, `src/domain/proposal.rs`.

#### Akzeptanzkriterien

- [ ] Ein Feld kann ersetzt, verworfen und wieder hergestellt werden
- [ ] Der ursprünglich ausgelesene Wert bleibt unverändert neben der Korrektur bestehen
- [ ] Jede Korrektur trägt Zeitpunkt und Person
- [ ] Ein verworfenes Feld kann ein Pflichtfeld nicht erfüllen
- [ ] Freie Zusatzattribute können ergänzt und entfernt werden
- [ ] Änderungen an einem bereits entschiedenen Vorschlag werden mit HTTP 409 abgewiesen
- [ ] Jede Änderung erzeugt einen Protokolleintrag

---

### DA-14 · Eine Dokumentprüfung als Sitzung führen

**Als** Software Engineer
**möchte ich** die Prüfung eines Dokuments als eigenständiges Aggregat führen
**damit** Fortschritt und Abschluss abfragbar sind, ohne sie aus den Vorschlägen abzuleiten.

**Story Points: 5**

#### Beschreibung

Die Prüfung eines Dokuments wird als eigenständiger Gegenstand geführt: eine
Sitzung, in der eine Person die Produkte eines Dokuments durchgeht. Fortschritt
und Abschlussbericht sind damit direkt abfragbar, statt aus den Vorschlägen
abgeleitet werden zu müssen.

> **Abgrenzung:** Diese Story liefert Aggregat und API. Die Darstellung des
> Fortschritts als Balken oder Zähler ist Gegenstand von DA-27 in Sprint 3.

Betrifft `src/domain/run.rs`, `src/application/review_run.rs`.

#### Akzeptanzkriterien

- [ ] Eine Prüfung wird zu einem Dokument eröffnet und hält Beginn und Person fest
- [ ] Der Fortschritt ist als „entschieden von gesamt" abfragbar
- [ ] Eine Prüfung lässt sich erst abschliessen, wenn jedes Produkt entschieden ist
- [ ] Ein vorzeitiger Abschluss wird mit HTTP 422 abgewiesen
- [ ] Der Abschluss hält Zeitpunkt und Person fest
- [ ] Der Abschlussbericht nennt Freigaben, Ablehnungen und Korrekturen

---

### DA-15 · Geprüftes Produkt in den Stammdatenspeicher übernehmen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** einen geprüften Vorschlag freigeben
**damit** das Produkt als verbindlicher Stammdatensatz vorliegt.

**Story Points: 5**

#### Beschreibung

Der Produktspeicher ist **ausschliesslich einfügend**: Ein Produkt entsteht durch
eine Freigabe, und es gibt keinen Weg, es danach zu überschreiben. Eine Korrektur
findet deshalb dort statt, wo die Werte noch Vorschläge sind. Das hält jeden
Datensatz genau einer Entscheidung zurechenbar.

Eine doppelte EAN wird zu einem **benannten Konflikt**, der das bereits
vorhandene Produkt nennt, statt zu einem gescheiterten Schreibvorgang.

> **Abgrenzung:** Freigabe und Ablehnung erfolgen hier über die API. Die
> Schaltflächen samt Rückfrage sind Gegenstand von DA-26 in Sprint 3.

Betrifft `src/application/review_proposal.rs`, `src/infrastructure/db/product_repository.rs`.

#### Akzeptanzkriterien

- [ ] Ein Vorschlag kann freigegeben oder abgelehnt werden, jeweils mit Notiz
- [ ] Freigabe und Ablehnung halten Zeitpunkt und Person fest
- [ ] Ohne Produktname und Preis ist keine Freigabe möglich (HTTP 422)
- [ ] Eine bereits vorhandene EAN führt zu HTTP 409 und nennt das kollidierende Produkt
- [ ] Es gibt keinen Endpunkt, der ein freigegebenes Produkt ändert oder löscht
- [ ] Ein abgelehnter Vorschlag kann wieder geöffnet werden, ein freigegebener nicht
- [ ] `GET /api/products` liefert die freigegebenen Produkte

---

### DA-16 · Produktbild auf der Herstellerseite suchen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** dass zu jedem Produkt ein Bild auf der offiziellen Herstellerseite gesucht wird
**damit** ich es nicht selbst zusammensuchen muss.

**Story Points: 8**

#### Beschreibung

Zuerst wird ermittelt, auf welcher Domäne die Marke veröffentlicht; die Suche wird
anschliessend auf genau diese Domäne beschränkt. **Ein Bild ist nur dann ein Beleg,
wenn es von der Seite des Herstellers stammt**. Ein Foto von einem Marktplatz
gehört jemand anderem, so deutlich es den Artikel auch zeigt.

Die Annahme oder Ablehnung geschieht allein durch Regeln über die Adresse. Das
macht ein Bild überprüfbar: Die Entscheidung lässt sich aus den zwei Adressen
nachrechnen, ohne jemanden fragen zu müssen.

Betrifft `src/application/find_product_image.rs`, `image_provenance.rs`,
`src/infrastructure/claude/image_finder.rs`, `page_reader.rs`.

#### Akzeptanzkriterien

- [ ] Die Domäne der Marke wird ermittelt; ohne Marke findet keine Suche statt
- [ ] Die Suche ist auf die ermittelte Domäne beschränkt
- [ ] Die Fundseite muss auf der Herstellerdomäne oder einer Unterdomäne liegen
- [ ] Ähnlich aussehende Fremddomänen (`hersteller.com.shop.example`) werden abgelehnt
- [ ] Die Bilddatei selbst darf auf einem CDN liegen, muss aber über `https` erreichbar sein
- [ ] Ist kein Bild eindeutig zuordenbar, wird **keines** vorgeschlagen
- [ ] Jede Suche ist zeitlich begrenzt; danach übernimmt einmalig ein stärkeres Modell
- [ ] Die Bildsuchen aller Produkte eines Dokuments laufen nebenläufig, nicht nacheinander
- [ ] Bild und Fundseite werden gemeinsam gespeichert

---

### DA-17 · Vorgeschlagenes Bild bestätigen, ersetzen oder hochladen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** das gefundene Bild verwerfen, durch eine Adresse ersetzen oder eine eigene Datei hochladen
**damit** auch Produkte ohne brauchbares Herstellerfoto ein Bild bekommen.

**Story Points: 5**

#### Beschreibung

Ein selbst gesetztes Bild wird **nicht** an die Herstellerdomäne gebunden: Die
Regel besteht, um zu verhindern, dass eine maschinelle Suche ein fremdes Foto als
Beleg ausgibt. Wer eine Adresse einträgt, hat entschieden und steht dafür ein. Das
Protokoll hält fest, welcher der beiden Fälle vorliegt.

Ein verworfenes Bild wird behalten, nicht gelöscht: Ein Vorschlag, dessen Bild
einfach entfernt wurde, liesse sich später nicht mehr von einem unterscheiden, für
den nie gesucht wurde.

> **Abgrenzung:** Diese Story liefert Speicherung, Formatprüfung und die
> Endpunkte. Der Upload wird per `curl` mit einer Datei nachgewiesen. Die
> Dateiauswahl und Bildvorschau im Browser sind Gegenstand von DA-25 in Sprint 3.

Betrifft `src/application/review_proposal.rs`, `src/infrastructure/storage/`,
`src/api/handlers/images.rs`.

#### Akzeptanzkriterien

- [ ] Ein Bild kann per Adresse gesetzt und wieder entfernt werden
- [ ] Eine Bilddatei kann hochgeladen werden (JPEG, PNG, WebP)
- [ ] Das Dateiformat wird an den Magic Bytes erkannt, nicht am gemeldeten Content-Type
- [ ] Eine hochgeladene Datei erhält eine öffentlich abrufbare Adresse, damit der Shop sie holen kann
- [ ] Ohne konfigurierte öffentliche Adresse wird der Upload abgewiesen und auf die Adresseingabe verwiesen
- [ ] Bilder über 8 MB werden mit HTTP 413 abgewiesen
- [ ] Ein verworfenes Bild bleibt gespeichert, wird aber nie veröffentlicht
- [ ] Die Herkunft (gefunden / selbst gesetzt) wird unterschieden und protokolliert
- [ ] Dateinamen, die aus dem Verzeichnis herausführen, werden abgewiesen

---

### DA-18 · Freigegebenes Produkt in Shopify anlegen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** dass ein freigegebenes Produkt samt Bild im Shop erscheint
**damit** es ohne erneute Erfassung verkäuflich ist.

**Story Points: 8**

#### Beschreibung

Der Stammdatenspeicher ist die Quelle, der Shop eine Kopie: Werte fliessen nach
aussen, und nichts, was der Shop sagt, wird zurückgelesen. Übertragen werden
Produkt, Variante (EAN, Preis, Artikelnummer, Gewicht), Masse als Metafelder und
das bestätigte Bild.

**Ein Fehlschlag beim Shop lässt die Freigabe nicht scheitern.** Ein Produkt ist
freigegeben, weil eine Person es geprüft hat; ob der Shop eine Sekunde später
erreichbar war, ist eine andere Tatsache, und wird als solche festgehalten.

Betrifft `src/infrastructure/shopify/`, `src/application/publish_product.rs`.

#### Akzeptanzkriterien

- [ ] Nach der Freigabe wird das Produkt über die Shopify GraphQL API angelegt
- [ ] Übertragen werden Titel, Marke, Beschreibung, EAN, Preis, Artikelnummer und Gewicht
- [ ] Masse werden als Metafelder unter eigenem Namensraum übertragen
- [ ] Das bestätigte Bild wird mitgegeben; ein verworfenes Bild wird nicht übertragen
- [ ] Das Produkt wird im Storefront sichtbar veröffentlicht
- [ ] Es gibt **keinen** Endpunkt, der einen nicht freigegebenen Datensatz überträgt
- [ ] Fachliche Ablehnungen des Shops werden erkannt, auch wenn sie mit HTTP 200 ankommen
- [ ] Drosselung durch den Shop wird erkannt und die Anfrage wiederholt
- [ ] Ein Fehlschlag wird mit Begründung gespeichert und ist über `GET /api/publications/failed` abfragbar
- [ ] Ohne konfigurierten Shop bleibt die Freigabe möglich, die Übertragung entfällt
- [ ] Das Zugangstoken erscheint in keiner Log-Ausgabe

---

### DA-19 · Güte der Extraktion messen

**Als** Diplomand
**möchte ich** die Correctness der Extraktion an einem definierten Testdatensatz messen
**damit** die in der Projektbeschreibung zugesagten 99 % belegbar sind.

**Story Points: 8**

#### Beschreibung

Die Projektbeschreibung nennt als Zielwert eine **Correctness von mindestens 99 %**,
gemessen am Anteil korrekt ausgelesener Attributwerte an allen erwarteten. Dafür
braucht es einen Testdatensatz mit dokumentierten Sollwerten und einen Vergleich,
der reproduzierbar läuft.

Grundlage ist das gemeinsam mit dem Kunden definierte Test-PDF:
`https://github.com/JumpiiX/diplomarbeit/blob/main/demo/test.pdf`

**Dies ist die einzige bezifferte Zusage der Projektbeschreibung und muss belegt
werden können.**

Betrifft `fixtures/`, `tests/`, `docs/`.

#### Akzeptanzkriterien

- [ ] Das Test-PDF liegt als Fixture im Repository
- [ ] Die erwarteten Werte sind je Produkt und Feld als Sollwerte dokumentiert
- [ ] Ein reproduzierbarer Lauf vergleicht Ist gegen Soll und gibt die Correctness als Zahl aus
- [ ] Die Auswertung weist je Feld aus, ob korrekt, falsch oder fehlend
- [ ] Das Ergebnis wird mit Modell, Datum und Dokumentversion festgehalten
- [ ] Der gemessene Wert ist in der Dokumentation als Tabelle festgehalten
- [ ] Zusätzlich wird die Belegquote ausgewiesen (Anteil der Werte mit auffindbarer Fundstelle)
- [ ] Weicht das Ergebnis von 99 % ab, wird die Abweichung analysiert und begründet

---

### DA-32 · Wirtschaftlichkeit der Lösung bewerten

**Als** Auftraggeber
**möchte ich** wissen, was eine maschinelle Erfassung gegenüber der manuellen kostet
**damit** ich entscheiden kann, ob sich der Einsatz im Betrieb lohnt.

**Story Points: 3**

#### Beschreibung

Die Projektinhalte verlangen eine „Wirtschaftlichkeitsbetrachtung: Bewertung des
Projekts hinsichtlich Kosten-Nutzen, Ressourcen, Nachhaltigkeit oder
Skalierbarkeit".

Die Datengrundlage liegt bereits vor: Zu jeder Extraktion werden Token, Anzahl
Modellaufrufe und Dauer gespeichert (siehe DA-6). Daraus lassen sich die Kosten je
Dokument und je Produkt errechnen und der manuellen Erfassung gegenüberstellen.

Die Betrachtung bleibt bei dem, was belegbar ist. Der Zeitaufwand der manuellen
Erfassung wird beim Kunden erhoben, nicht geschätzt. Eine erfundene Vergleichszahl
würde die ganze Rechnung wertlos machen.

#### Akzeptanzkriterien

- [ ] Die Kosten je Dokument und je erkanntem Produkt sind aus den gespeicherten Token errechnet
- [ ] Der Zeitaufwand der manuellen Erfassung ist beim Kunden erhoben und als Quelle benannt
- [ ] Beide Werte sind in einer Tabelle gegenübergestellt
- [ ] Die Rechnung nennt ihre Annahmen offen, einschliesslich der Modellpreise zum Erhebungszeitpunkt
- [ ] Die Prüfzeit des Fachanwenders ist als verbleibender Aufwand berücksichtigt, nicht unterschlagen
- [ ] Das Verhalten bei wachsender Sortimentsgrösse ist beurteilt
- [ ] Die Betrachtung ist Teil der Dokumentation

---

---

## Sprint 3 · PIMFLOW Oberfläche

**Mo 09.11. – Fr 18.12.2026 · 12 Tickets · 59 Story Points · schliesst die Abgabe ein**

**Sprint Goal:** Der Fachanwender führt den gesamten Ablauf (hochladen, prüfen,
korrigieren, freigeben) über die Weboberfläche durch, ohne die API zu kennen.

**Umfang: ausschliesslich Oberfläche.** Die Fachlogik steht vollständig aus den
Sprints 1 und 2; dieser Sprint fügt keine neuen fachlichen Regeln hinzu, sondern
macht die vorhandenen bedienbar. Wird während der Umsetzung eine Lücke im Backend
sichtbar, wird sie als eigene Story erfasst statt nebenbei geschlossen.

**Vorführbar zur ZP3:** Der vollständige Ablauf über die Oberfläche, mit
Fundstellen-Anzeige im Dokument.

---

### DA-20 · Frontend-Grundgerüst aufsetzen

**Als** Software Engineer
**möchte ich** ein Frontend-Projekt mit Routing, Datenanbindung und Gestaltungssystem
**damit** die Oberflächen darauf aufbauen können.

**Story Points: 3**

#### Beschreibung

React mit TypeScript und Vite, TanStack Query für Serverdaten, React Router,
Tailwind und shadcn/ui. Ausschliesslich funktionale Komponenten.

Betrifft `pimflow-frontend/`.

#### Akzeptanzkriterien

- [ ] `npm run dev` startet die Anwendung auf Port 5173
- [ ] Anfragen an `/api` werden auf den Dienst weitergeleitet
- [ ] Serverdaten laufen über TanStack Query, nicht über eigene Ladezustände
- [ ] Es gibt eine zentrale Stelle für API-Aufrufe; Komponenten rufen nicht selbst ab
- [ ] Jede Antwort wird zur Laufzeit auf ihre Form geprüft
- [ ] Jede Datei trägt einen Kopfkommentar
- [ ] `tsc` und der Linter laufen ohne Beanstandung

---

### DA-21 · Handelnde Person erfassen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** meinen Namen zu Beginn angeben
**damit** meine Freigaben mir zugeordnet werden.

**Story Points: 2**

#### Beschreibung

Der Dienst verlangt bei jeder verändernden Anfrage einen Namen. Die Oberfläche
fragt ihn einmal ab und führt ihn für die Sitzung mit. Bewusst keine
Authentifizierung, das ist als Ausblick dokumentiert.

#### Akzeptanzkriterien

- [ ] Ohne Namen ist die Anwendung nicht bedienbar
- [ ] Der Name wird bei jeder verändernden Anfrage mitgesendet
- [ ] Der Name bleibt über einen Seitenwechsel erhalten
- [ ] Der Name ist änderbar
- [ ] Die fehlende Authentifizierung ist als Ausblick dokumentiert

---

### DA-22 · Dokument über die Oberfläche hochladen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** ein PDF per Klick oder Ziehen hochladen und die Analyse starten
**damit** ich ohne technische Hilfsmittel arbeiten kann.

**Story Points: 5**

#### Beschreibung

Betrifft `features/runs/CaptureDropzone.tsx`, `routes/DocumentsPage.tsx`.

#### Akzeptanzkriterien

- [ ] Eine PDF-Datei kann per Ziehen oder Auswahl hochgeladen werden
- [ ] Nur PDF wird angenommen; die Grössenbegrenzung ist genannt
- [ ] Die Bildsuche ist zuschaltbar und standardmässig aus, da sie deutlich länger dauert
- [ ] Während der Analyse ist der Fortschritt sichtbar
- [ ] Nach Abschluss wird zur Prüfung gewechselt
- [ ] Fehler (zu gross, Doppelupload, kein PDF) erscheinen als verständliche deutsche Meldung
- [ ] Hochgeladene Dokumente sind in einer Liste mit Stand einsehbar

---

### DA-23 · Fundstelle im Dokument anzeigen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** zu jedem Wert die Stelle im Dokument hervorgehoben sehen
**damit** ich einen Wert prüfen kann, ohne im Dokument zu suchen.

**Story Points: 8**

#### Beschreibung

Das Dokument wird neben den ausgelesenen Werten angezeigt. Fahre ich über ein Feld,
wird die zugehörige Stelle im Dokument hervorgehoben und beides mit einer Linie
verbunden.

**Dies ist das fachlich stärkste Merkmal der Arbeit.** Es macht die Extraktion
überprüfbar, statt sie nur zu behaupten.

Betrifft `features/runs/SourceDocument.tsx`, `ProvenanceLink.tsx`.

#### Akzeptanzkriterien

- [ ] Das Dokument wird neben den Werten angezeigt
- [ ] Zu jedem belegten Feld ist die Fundstelle als Fläche eingezeichnet
- [ ] Die Fläche liegt massstabsgetreu über der Seite, auch bei geänderter Fenstergrösse
- [ ] Beim Überfahren eines Feldes wird die zugehörige Fläche hervorgehoben, und umgekehrt
- [ ] Bei mehrseitigen Dokumenten wird zur richtigen Seite gesprungen
- [ ] Felder ohne auffindbare Fundstelle sind als solche erkennbar
- [ ] Die Anzeige der Fundstellen ist abschaltbar

---

### DA-24 · Werte prüfen und korrigieren

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** Werte direkt in der Übersicht bearbeiten und verwerfen
**damit** ich Fehler ohne Umwege beheben kann.

**Story Points: 5**

#### Beschreibung

Betrifft `features/runs/RunFieldRow.tsx`, `RunReview.tsx`, `RunAttributes.tsx`.

#### Akzeptanzkriterien

- [ ] Jeder Wert ist unmittelbar bearbeitbar
- [ ] Ein Wert kann verworfen und wieder hergestellt werden
- [ ] Ein korrigierter Wert ist als solcher erkennbar
- [ ] Die Konfidenz ist je Feld ablesbar
- [ ] Felder, die Aufmerksamkeit brauchen, sind hervorgehoben und lassen sich einzeln filtern
- [ ] Preise werden in Franken angezeigt und in Rappen gesendet
- [ ] Freie Zusatzattribute können ergänzt und entfernt werden
- [ ] Ein fehlgeschlagener Aufruf zeigt eine verständliche Meldung, der Wert geht nicht verloren

---

### DA-25 · Produktbild prüfen und ersetzen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** das gefundene Bild samt Quelle sehen und ersetzen können
**damit** nur ein passendes Bild in den Shop gelangt.

**Story Points: 5**

#### Beschreibung

Das Bild wird gezeigt, nicht beschrieben. Eine Adresse sagt niemandem, ob das Foto
diesen Artikel zeigt oder das Modell daneben.

Betrifft `features/runs/RunImage.tsx`.

#### Akzeptanzkriterien

- [ ] Das Bild wird angezeigt, mit Verweis auf die Herstellerseite
- [ ] Die Herkunft (vom Hersteller / selbst gesetzt) ist erkennbar
- [ ] Das Bild kann per Adresse ersetzt werden
- [ ] Eine Bilddatei kann vom eigenen Rechner hochgeladen werden
- [ ] Das Bild kann verworfen und wieder verwendet werden
- [ ] Ein nicht ladbares Bild wird als solches gekennzeichnet
- [ ] Wird der Upload abgewiesen, erscheint der Grund

---

### DA-26 · Produkt freigeben oder ablehnen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** ein geprüftes Produkt freigeben oder ablehnen
**damit** nur geprüfte Daten in den Shop gelangen.

**Story Points: 5**

#### Beschreibung

Betrifft `features/runs/RunReview.tsx`, `ApproveAll.tsx`.

#### Akzeptanzkriterien

- [ ] Ein Produkt kann freigegeben oder abgelehnt werden
- [ ] Sind noch Felder ungeprüft, wird vor der Freigabe nachgefragt
- [ ] Ohne Produktname ist die Freigabe gesperrt
- [ ] Ein abgelehntes Produkt kann wieder geöffnet werden; ein freigegebenes nicht, und der Grund wird genannt
- [ ] Alle offenen Produkte können gemeinsam freigegeben werden, mit sichtbarem Fortschritt
- [ ] Wird ein Produkt dabei abgewiesen, wird es mit Grund aufgeführt
- [ ] Eine doppelte EAN nennt das kollidierende Produkt

---

### DA-27 · Prüffortschritt und Abschlussbericht

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** meinen Fortschritt sehen und die Prüfung abschliessen
**damit** ich weiss, wann ich fertig bin und was dabei herauskam.

**Story Points: 5**

#### Beschreibung

Der Bericht weist die Korrekturen getrennt von den Zahlen aus, denn **wie oft die
Extraktion danebenlag, ist die Kennzahl, die zählt**, für das Vertrauen des
Prüfenden wie für die Bewertung des Systems.

Betrifft `features/runs/RunSummary.tsx`, `ReviewProgressBar.tsx`.

#### Akzeptanzkriterien

- [ ] Der Fortschritt ist als „entschieden von gesamt" sichtbar
- [ ] Der Abschluss ist erst möglich, wenn alles entschieden ist
- [ ] Der Bericht nennt Freigaben, Ablehnungen, Korrekturen und Belegquote
- [ ] Jede Korrektur wird als vorher → nachher aufgeführt
- [ ] Der Bericht nennt, für wen protokolliert wurde

---

### DA-28 · Stand im Shop sichtbar machen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** sehen, welche freigegebenen Produkte der Shop abgelehnt hat
**damit** ein Produkt nicht unbemerkt fehlt.

**Story Points: 5**

#### Beschreibung

Da eine fehlgeschlagene Übertragung die Freigabe nicht scheitern lässt, kann eine
Prüfung vollständig erfolgreich aussehen, während ein Artikel nie im Shop ankam.
Diese Lücke schliesst die Oberfläche hier.

Betrifft `features/products/PublicationBadge.tsx`, `routes/ProductsPage.tsx`.

#### Akzeptanzkriterien

- [ ] Die Produktliste zeigt je Produkt den Stand: im Shop, nicht übertragen, abgelehnt, kein Shop
- [ ] Eine Ablehnung ist deutlicher hervorgehoben als ein Erfolg
- [ ] Der Abschlussbericht nennt die in dieser Prüfung freigegebenen, aber abgelehnten Produkte mit Grund
- [ ] „Nicht übertragen" und „kein Shop konfiguriert" sind unterscheidbar
- [ ] Ist ein Storefront hinterlegt, gibt es einen Verweis darauf

---

### DA-29 · Übersichtsseite

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** eine Einstiegsseite mit dem aktuellen Stand
**damit** ich sehe, wo Arbeit liegt.

**Story Points: 3**

#### Beschreibung

Betrifft `routes/DashboardPage.tsx`, `features/products/CompletenessPanel.tsx`.

#### Akzeptanzkriterien

- [ ] Die Seite nennt offene Prüfungen, freigegebene Produkte und zuletzt bearbeitete Dokumente
- [ ] Die Vollständigkeit der Stammdaten ist je Feld ablesbar
- [ ] Von der Übersicht führen Verweise zur offenen Arbeit
- [ ] Ohne Daten erscheint ein erklärender Hinweis statt einer leeren Fläche

---

### DA-31 · Fachanwender in PIMFLOW einführen

**Als** Fachmitarbeiter im Produktdatenmanagement
**möchte ich** eine kurze Anleitung und eine Einführung in das System
**damit** ich damit arbeiten kann, ohne dass mir jemand über die Schulter schaut.

**Story Points: 5**

#### Beschreibung

Das Bewertungsraster führt „Schulung / Schulungsunterlagen" als eigenes Kriterium
(Bereich 2, Praktische Arbeiten), und die Projektinhalte verlangen „Einführung und
Schulung von Nutzenden … mit Feedback-Rückfluss in das Projekt".

Die Unterlagen richten sich an den Fachanwender beim Kunden, nicht an
Entwicklerinnen. Sie erklären den Ablauf entlang der Aufgabe (Dokument hochladen,
Werte prüfen, Bild entscheiden, freigeben) und nicht entlang der Bildschirmmasken.

Der Rückfluss ist Teil der Aufgabe: Was in der Einführung als unklar auffällt, wird
als Befund festgehalten und, wo möglich, noch behoben.

#### Akzeptanzkriterien

- [ ] Eine Kurzanleitung führt durch den vollständigen Ablauf vom Upload bis zur Freigabe
- [ ] Die Anleitung erklärt, was die Konfidenz je Feld bedeutet und wann eine Prüfung nötig ist
- [ ] Die Herkunftsregel für Produktbilder ist in einem Satz erklärt, den ein Fachanwender versteht
- [ ] Die Anleitung enthält Abbildungen der tatsächlichen Oberfläche
- [ ] Eine Einführung mit mindestens einer Person aus dem Fachbereich wurde durchgeführt
- [ ] Die Rückmeldungen aus der Einführung sind schriftlich festgehalten
- [ ] Behobene und nicht behobene Rückmeldungen sind getrennt ausgewiesen und begründet
- [ ] Die Unterlagen liegen im Repository und sind aus der Dokumentation verlinkt

---

### DA-30 · Abschluss: Tests, Dokumentation, Präsentation

**Als** Diplomand
**möchte ich** die Arbeit vollständig geprüft und dokumentiert abgeben
**damit** Ergebnis und Vorgehen nachvollziehbar sind.

**Story Points: 8**

#### Beschreibung

Abschluss der Arbeit: Testabdeckung prüfen, Messwerte festhalten, Dokumentation
fertigstellen, Schlusspräsentation vorbereiten.

#### Akzeptanzkriterien

- [ ] Die Correctness-Messung ist mit exakten Zahlen dokumentiert, nicht mit Wörtern wie „stabil"
- [ ] Das Testsetup ist einheitlich beschrieben und reproduzierbar
- [ ] Alle drei Sprints sind mit Planung, Burndown, Review und Retrospektive dokumentiert
- [ ] Die Sprint Reviews verweisen direkt auf Issues, Commits und Tests
- [ ] Die Abweichung von der geplanten Sprintreihenfolge ist begründet
- [ ] Risikomatrix und SWOT sind gegen den tatsächlichen Verlauf geprüft
- [ ] Die Story-Point-Schätzungen sind je Sprint reflektiert
- [ ] Die Dokumentation ist durchgängig strukturiert und ohne Medienbrüche sequentiell lesbar
- [ ] Ein **Management Summary** liegt vor
- [ ] Das **unterschriebene Ehrenwort** ist beigelegt
- [ ] Die Dokumentation liegt als Markdown und als PDF vor
- [ ] Fremde Inhalte sind an jeder betroffenen Stelle mit exakter Quellenangabe gekennzeichnet
- [ ] Der Quellcode ist als ZIP-Archiv abgabefertig
- [ ] Schul- und Firmenexperte haben die Dokumentation **vor** dem Abgabetermin erhalten
- [ ] Die Bestätigungsmail an `admin.wb@tbz.zh.ch` ist versandt (Schulexemplar, beide Experten, Ehrenwort)
- [ ] Die Schlusspräsentation dauert **15 Minuten**, ist in Schriftsprache gehalten und zeigt die Demo früh
- [ ] Der Raum für das Kolloquium ist beim Sekretariat der TBZ Weiterbildung reserviert

---

## Übersicht

| Sprint | Zeitraum | Wochen | Stories | Story Points | SP / Woche |
|---|---|---|---|---|---|
| 1 · Fundament und Extraktion | 14.09. – 11.10. | 4 | 11 | 51 | 12,8 |
| 2 · Qualität, Bilder und Shop | 12.10. – 08.11. | 4 | 10 | 55 | 13,8 |
| 3 · PIMFLOW Oberfläche | 09.11. – 18.12. | 5,5 | 12 | 59 | 10,7 |
| **Gesamt** | | **13,5** | **33** | **165** | **12,2** |

Sprint 1 liegt bewusst tiefer: Er beginnt mit dem Aufsetzen des Projekts, und in
einer unbekannten Ausgangslage ist die Schätzung am unsichersten. Die Abweichung
wird in der Retrospektive gegen die tatsächliche Velocity geprüft.

#### Verteilung der Schätzungen

| Punkte | Anzahl |
|---|---|
| 2 | 1 |
| 3 | 9 |
| 5 | 16 |
| 8 | 7 |

Keine Story über 8 Punkten. Das ist eine Konsequenz aus der Rückmeldung zur SA5, wo
eine 13-Punkte-Story zu spät zerlegt wurde.

#### Backend und Oberfläche im Paar

Mehrere fachliche Themen erscheinen zweimal: einmal als Fachlogik samt API in
Sprint 1 oder 2, einmal als Bedienung in Sprint 3. Das ist keine Doppelspurigkeit,
sondern die Folge der gewählten Reihenfolge. Die Trennlinie verläuft immer
zwischen *Regel und Schnittstelle* einerseits und *Darstellung* andererseits.

| Thema | Backend (Sprint 1/2) | Oberfläche (Sprint 3) |
|---|---|---|
| Dokument aufnehmen | DA-5 Upload-Endpunkt | DA-22 Ziehen und Ablegen |
| Fundstelle | DA-7 Koordinaten berechnen | DA-23 Fläche auf dem Dokument zeichnen |
| Werte korrigieren | DA-13 Regeln und Endpunkte | DA-24 Bearbeiten in der Tabelle |
| Produktbild | DA-16/17 Suche, Ablage, Endpunkte | DA-25 Bildvorschau und Dateiauswahl |
| Freigabe | DA-15 Übernahme in den Speicher | DA-26 Schaltflächen und Rückfrage |
| Prüfsitzung | DA-14 Aggregat und Fortschrittsabfrage | DA-27 Fortschritt und Abschlussbericht |
| Shop-Anbindung | DA-18 Übertragung und Fehlerprotokoll | DA-28 Stand je Produkt sichtbar machen |

**Faustregel:** Sprint 1 und 2 machen etwas *möglich*, Sprint 3 macht es
*bedienbar*.
