# PIMFLOW — Kurzanleitung für Fachanwender

Diese Anleitung führt durch den vollständigen Ablauf: ein Lieferantendokument hochladen, die erkannten Werte prüfen, das Produktbild entscheiden und die Produkte freigeben. Sie richtet sich an Fachanwender im Produktdatenmanagement — technisches Wissen ist nicht nötig.

**Der Grundsatz, der alles erklärt:** Das System schlägt vor, Sie entscheiden. Kein Produkt gelangt in die Stammdaten oder den Shop, ohne dass Sie es freigegeben haben.

---

## 1 · Anmelden

Beim Start fragt PIMFLOW nach Ihrem Namen. Es gibt kein Passwort — der Name dient der Nachvollziehbarkeit: Jeder Upload und jede Freigabe wird mit ihm protokolliert.

![Anmeldung mit Namen](bilder/01-anmeldung.jpg)

Nach dem **Weiter** landen Sie auf der Übersicht: offene Prüfungen, unentschiedene Produkte, freigegebene Produkte — und Verweise direkt zur offenen Arbeit.

![Übersicht](bilder/02-uebersicht.jpg)

## 2 · Dokument hochladen

Unter **Dokumente** ziehen Sie ein PDF in die markierte Fläche oder wählen es per Knopf aus. Erlaubt ist PDF bis 25 MB; alles andere wird mit einer verständlichen Meldung abgewiesen.

![Dokument hochladen](bilder/03-dokument-hochladen.jpg)

Zwei Dinge dabei:

- **„Produktbilder beim Hersteller suchen"** ist zuschaltbar und standardmässig aus. Mit Bildsuche dauert die Analyse spürbar länger (ein bis zwei Minuten statt unter einer Minute) — schalten Sie sie ein, wenn die Produkte am Ende in den Shop sollen.
- Ein bereits hochgeladenes Dokument erkennt das System an seinem Inhalt und weist den zweiten Upload ab — mit dem Hinweis, unter welchem Namen es schon da ist.

Während der Analyse sehen Sie den Fortschritt; danach geht es direkt in die Prüfung.

## 3 · Werte prüfen

Die Prüfansicht zeigt links das Dokument und rechts die ausgelesenen Werte des gewählten Produkts. Das Entscheidende: **Fahren Sie mit der Maus über ein Feld, und die Stelle im Dokument, aus der der Wert stammt, wird hervorgehoben** — verbunden mit einer Linie. Sie prüfen einen Wert, ohne ihn im Dokument suchen zu müssen.

![Prüfansicht mit Fundstelle](bilder/04-pruefung-fundstelle.jpg)

- **Korrigieren:** Jeder Wert ist direkt im Feld bearbeitbar. Ein korrigierter Wert bleibt als solcher erkennbar — der ursprünglich ausgelesene geht nicht verloren.
- **Verwerfen:** Ein Wert, der nicht stimmt und nicht ersetzt werden soll, lässt sich verwerfen (und wieder herstellen).
- **Konfidenz:** Das System gibt zu jedem Wert an, wie sicher es ihn gelesen hat. Felder, die Aufmerksamkeit brauchen, sind hervorgehoben — prüfen Sie diese zuerst; der Rest ist Durchsehen und Bestätigen.
- **Kein Beleg?** Ein Feld ohne auffindbare Fundstelle ist als solches gekennzeichnet. Das heisst: Das System kann nicht zeigen, wo dieser Wert im Dokument steht — schauen Sie dort genauer hin.
- Preise erscheinen in Franken, Gewichte in Gramm, Masse in Millimetern — die Umrechnung aus dem Dokument hat das System bereits erledigt und lässt sich über die Fundstelle nachvollziehen.

## 4 · Produktbild entscheiden

Das gefundene Bild wird angezeigt, nicht nur verlinkt — Sie sehen, ob es den richtigen Artikel zeigt, und können die Herstellerseite daneben öffnen.

![Produktbild und Freigabe](bilder/05-produktbild-freigabe.png)

**Die Herkunftsregel in einem Satz:** Ein automatisch gefundenes Bild wird nur übernommen, wenn es von der Internetseite des Herstellers selbst stammt — denn nur dann ist sicher, dass es wirklich dieses Produkt zeigt und verwendet werden darf.

Findet das System kein eindeutiges Bild, schlägt es bewusst **keines** vor. Dann entscheiden Sie: eine Bildadresse eintragen oder eine Datei vom eigenen Rechner hochladen. Ein unpassendes Bild verwerfen Sie — es wird nie veröffentlicht.

## 5 · Freigeben

Pro Produkt: **Freigeben** oder **Ablehnen**, jeweils protokolliert mit Ihrem Namen. Sind noch Felder ungeprüft, fragt das System nach, bevor es freigibt. Alle offenen Produkte lassen sich auch gemeinsam freigeben — mit sichtbarem Fortschritt, und ein dabei abgewiesenes Produkt wird mit Grund aufgeführt (zum Beispiel eine EAN, die schon ein anderes Produkt trägt).

Nach der Freigabe überträgt PIMFLOW das Produkt samt Bild in den Shop. Der Abschlussbericht zeigt, was entschieden wurde, und die Produktliste zeigt je Produkt den Shop-Stand — eine Ablehnung durch den Shop fällt dort sofort auf, statt unbemerkt zu bleiben.

---

## Wenn etwas nicht klappt

| Situation | Was es bedeutet | Was Sie tun |
|---|---|---|
| Upload abgewiesen | kein PDF, zu gross, oder schon vorhanden | Meldung lesen — sie nennt den Grund |
| Feld ohne Fundstelle | das System kann den Wert nicht im Dokument belegen | Wert gegen das Dokument prüfen, korrigieren oder bestätigen |
| Kein Bild vorgeschlagen | kein eindeutiges Herstellerbild gefunden | Adresse eintragen oder Datei hochladen |
| Produkt „abgelehnt" in der Produktliste | der Shop hat die Übertragung verweigert | Grund im Abschlussbericht lesen, Produkt korrigieren |
| Freigabe gesperrt | Produktname oder Preis fehlt | das fehlende Feld ergänzen |

Bei allem anderen: Später fortsetzen ist immer möglich — eine Prüfung bleibt offen, bis jedes Produkt entschieden ist, und nichts geht verloren.
