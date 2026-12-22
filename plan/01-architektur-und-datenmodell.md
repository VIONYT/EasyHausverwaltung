# Architektur und Datenmodell

Teil des Umsetzungsplans, Übersicht in [Plan.md](../Plan.md). Stand: 22.12.2026. Es ist noch nichts umgesetzt.

## Das Wichtigste

- Die Anwendung besteht in Stufe 1 aus 20 kleinen Django-Apps in vier Schichten und rund 70 Fachobjekten. Rechenregeln sind reine Funktionen ohne Datenbankzugriff, damit Fristen, Verteilung, Sollstellung und Verrechnung schnell und vollständig testbar sind.
- Kern ist von Anfang an ein einziges Journal in doppelter Buchführung. Die Einnahmen-Ausgaben-Sicht, die Auswertung für die Anlage V (Steuerformular für Einkünfte aus Vermietung und Verpachtung) und später die Jahresabrechnung der Wohnungseigentümergemeinschaft (WEG) werden aus denselben Buchungen abgeleitet.
- Das Mieterkonto ist kein eigener Datenbestand, sondern ein Personenkonto, also ein Konto je Geschäftspartner im Nebenbuch der Buchhaltung. Der Buchhaltungskern kennt keine Mietverträge und trägt deshalb später Eigentümer- und Hausgeldkonten ohne Umbau.
- Drei getrennte Zeitmechanismen haben je eine feste Aufgabe: Gültigkeitszeilen für fachliche Stichtagswerte, das Protokoll für die Frage, wer wann was geändert hat, und Schnappschüsse (unveränderliche Kopien der Eingaben) für freigegebene Abrechnungen, Schreiben und Mahnungen.
- Jede Buchung ist ab dem Speichern unveränderbar und wird nur per Storno, also durch eine Gegenbuchung, korrigiert. Dazu kommt eine Periodensperre je Buchungskreis, der abgeschlossenen Vermögenseinheit eines Eigentümers mit eigenen Konten.
- Die Spalten für Mandant (die Verwaltung oder der Betreiber als oberste Datengrenze) und Buchungskreis stehen ab der ersten Migration in allen betroffenen Tabellen. Stufe 1 legt je genau einen an.
- Die größten Risiken sind der Umfang von Stufe 1 für eine Person, rechtlich geprüfte Vertragstexte und das Buchungsschema, das ein Steuerberater abnehmen muss. Keine Rechtsregel ist am Gesetzestext geprüft, nichts ist gebaut oder gemessen.

## Technischer Rahmen

Die folgenden Festlegungen gelten für alle Plandokumente. Rollen und Schlüssel sind in [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md) ausgeführt, der Betrieb in [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md).

| Baustein | Festlegung |
| --- | --- |
| Framework und Datenbank | Django mit PostgreSQL, entschieden vom Auftraggeber am 22.12.2026. |
| Django | Entwickelt wird auf Django 6.1.x. Version 1.0 erscheint auf Django 6.2 LTS, erwartet für April 2027 [6]. |
| Python | Python 3.14 ist die Basis. Python 3.15 läuft nur in der automatischen Prüfung mit. |
| PostgreSQL | PostgreSQL 18 ist festgeschrieben, PostgreSQL 19 wird mitgetestet. Der Datenbanktreiber ist `psycopg` 3. |
| Dienste | `db`, `web`, `worker` und optional `caddy` (Caddy 2.11.x, per Digest festgeschrieben). |
| Einmal-Läufe | `db-pflege` läuft als Superuser, `migrate` läuft mit der Eigentümerrolle. |
| Datenbankrollen | `hv_owner` (Eigentümer, nur Migrationen), `hv_laufzeit` (Gruppenrolle ohne Anmeldung), `hv_app` (Anmelderolle von `web` und `worker`, Mitglied von `hv_laufzeit`), `hv_backup`, `hv_restoretest`. |
| Auslieferung | Version 1.0 wird nur über Docker Compose ausgeliefert, das geplante Minimum sind 2 GB RAM und 64 Bit. Beides steht unter dem Vorbehalt der Zustimmung des Auftraggebers. |
| Oberfläche | Die Seiten entstehen auf dem Server. Teilansichten lädt `htmx` nach, eine kleine Bibliothek zum Austausch von Seitenteilen. |

Wo dieses Dokument von der Laufzeitrolle spricht, sind die Rechte der Gruppenrolle `hv_laufzeit` gemeint, mit denen `hv_app` arbeitet.

## Schichten und Apps

Die Anwendung ist in vier Schichten mit fester Abhängigkeitsrichtung geschnitten: Eine App verwendet nur Apps derselben oder einer tieferen Schicht. Die Richtung wird als automatischer Test erzwungen. Vorgesehen ist dafür das Paket `import-linter` mit einem Schichtenvertrag; Version und Tauglichkeit mit Python 3.14 sind nicht geprüft.

| Schicht | Apps | Aufgabe |
| --- | --- | --- |
| 1 Kern | `kern` | Wurzel ohne Fachwissen. |
| 2 Plattform | `nutzer`, `protokoll`, `datenschutz`, `regelwerk`, `dokumente`, `betrieb` | Querschnittsdienste ohne Mietwissen. |
| 3 Fachapps | `personen`, `objekte`, `zaehler`, `vertraege`, `buchhaltung`, `forderungen`, `rechnungen`, `bank`, `abrechnung` | Fachmodell und Fachregeln. |
| 4 Zusammenführung | `akten`, `auswertung`, `austausch`, `oberflaeche` | Akten, Berichte, Import und Export sowie die Bedienoberfläche über allen Fachapps. |

Innerhalb der Fachschicht gilt die Reihenfolge `personen`, `objekte`, `zaehler`, `vertraege`, `buchhaltung`, `forderungen`, `rechnungen`, `bank`, `abrechnung`; jede App greift nur auf weiter vorn stehende zu. Zwei Einschränkungen gehen darüber hinaus: `buchhaltung` kennt weder `vertraege` noch `zaehler`, und `abrechnung` greift nicht auf `bank` zu. In der Plattformschicht hängen `nutzer` und `regelwerk` nur an `kern`, `protokoll` und `dokumente` zusätzlich an `nutzer`, `datenschutz` an `nutzer` und `protokoll`, `betrieb` an `protokoll`.

Jede Fachapp besteht aus vier Sorten von Modulen: Modelle (dünn, nur Datenstruktur), Regeln (reine Funktionen auf Wertobjekten, also kleinen unveränderlichen Datentypen, ohne Datenbank), Dienste (je ein Anwendungsfall in einer Transaktion) und Abfragen (nur lesend). Ansichten, Formulare, Seitenvorlagen und Adressen liegen ausschließlich in `oberflaeche`. Die Django-Adminfläche dient nur Betreiberaufgaben: Nutzer, Protokoll, Löschläufe, Regelwerk und Betrieb.

Begründung: Rechenregeln lassen sich so ohne Datenbank und ohne Webanfrage sehr schnell testen, was bei rechtlich heiklen Regeln der größte Qualitätshebel ist. Der Buchhaltungskern ohne Mietwissen ist die Voraussetzung für WEG und Sondereigentum. Kleine Apps kosten in Django wenig und geben auch der Entwicklung mit KI-Unterstützung klare Grenzen. Verworfen wurden eine einzige große App, Fachlogik in Modellmethoden und Signalen sowie Fachabläufe in der Adminfläche, weil Fachlogik dann in Ansichten wandert, schwer testbar wird und versteckte Nebenwirkungen bekommt.

| App | Zweck | Stufe |
| --- | --- | --- |
| `kern` | Mandant, abstrakte Basisklasse mit Mandantenspalte und Zeitstempeln, Wertobjekte für Zeitraum und Geld, Verteilungsrechner, Werktagsrechner, Arbeitskontext, Nummernkreis und Feldregister für den Datenschutz. | 1 |
| `nutzer` | Eigenes Nutzermodell, Rollenzuweisung je Mandant mit vier festen Rollen und optionalem Objektbezug, Anbindung von Anmeldung und zweitem Faktor. | 1, Ausbau 2 |
| `protokoll` | Änderungsprotokoll per Datenbank-Trigger mit Hash-Kette, Zugriffsprotokoll, Prüfpunkte und schreibgeschützte Adminansicht je Nutzer und je Datensatz. | 1 |
| `datenschutz` | Löschkonzept mit Löschregeln je Datenklasse, Sperrung, Löschlauf mit Vorschlag und Bestätigung sowie Löschprotokoll. | 1 |
| `regelwerk` | Mitgelieferte, versionierte Referenzdaten: Rechtsparameter mit Stichtag, Forderungsarten, Kostenarten, Indexreihen und Feiertage je Bundesland. | 1 |
| `dokumente` | Dokumentenablage, Vorlagen mit Versionen und Textbausteinen, erzeugte Schreiben und Versand mit Zugangsnachweis. Die App kennt keine Fachobjekte. | 1 |
| `betrieb` | Hintergrundläufe, Zeitsteuerung, Backup-Status, Diagnose und Konsistenzprüfungen als Kommandos. | 1 |
| `personen` | Zentrale Kontakte: Personen, Adressen und Kontaktwege mit Gültigkeit, Bankverbindungen. | 1 |
| `objekte` | Objekt, Gebäude, Einheit, Bezugsgrößen mit Historie, Eigentumsverhältnis und Heizanlage. | 1 |
| `zaehler` | Messstelle, Zähler mit Gerätewechsel, Ablesungen und Verbrauchsermittlung über Zeiträume. | 1 |
| `vertraege` | Vertragsakte für Wohnraum, Untermiete und Stellplatz mit Parteien, Gegenstand, Konditionen, Staffel, Index, Kaution, Kündigung und Belegung. | 1 |
| `buchhaltung` | Hauptbuch ohne Mietwissen: Buchungskreis, Sachkonto, Kontenfindung, Buchung, Buchungszeile, Personenkonto, Posten, Ausgleich, Periodenabschluss. Die App ist der einzige Schreibweg ins Journal. | 1, mehrere Buchungskreise 2 |
| `forderungen` | Mietenbuchhaltung auf dem Kern: Vertragskonto, Sollstellungslauf, Verrechnung, manuelle Zahlung, Kautionsbuchungen und Mahnung. | 1, mehrstufiger Mahnlauf 2 |
| `rechnungen` | Eingangsrechnungsbuch mit Kostenbelegen und Positionen als einzige Quelle der Kosten für Abrechnung und Anlage V. | 1, E-Rechnung auslesen 2 |
| `bank` | Bankkonto, Import von Kontoauszügen als Datei, Kontoumsatz, Zuordnungsvorschlag, Zuordnungsregeln und Buchung bei Bestätigung, in den eindeutigen Fällen aus Dokument 05 ohne Rückfrage. | 1 nur Datei, direkter Bankzugang 2 |
| `abrechnung` | Betriebs- und Heizkostenabrechnung mit Umlageschlüsseln, Versionen, Einzelabrechnungen, CO2-Aufteilung und Fristüberwachung. | 1 |
| `akten` | Mehrfachzuordnung von Dokumenten zu Fachobjekten (Objekt-, Mieter- und Vertragsakte) mit echten Fremdschlüsseln. | 1 |
| `auswertung` | Nur lesend: Anlage-V-Auswertung je Objekt, Standardberichte und Steuerzuordnung je Veranlagungsjahr. | 1 |
| `austausch` | Import aus CSV mit Probelauf und Vollexport als ZIP-Datei. | 1, Übergabepaket und DATEV 2 |
| `oberflaeche` | Alle Ansichten, Formulare und Seitenvorlagen. Die App ruft nur Dienste und Abfragen auf und enthält keine Rechenregeln. | 1 |
| `zahlungsverkehr` | Ausblick: SEPA-Mandate, Lastschrift- und Zahlungsläufe mit Freigabe, Empfängerüberprüfung, direkter Bankzugang. | 2 |
| `eigentuemer` | Ausblick: Verwaltungsvertrag, Eigentümerkonto, Eigentümerabrechnung mit Auszahlung. | 2 |
| `steuern` | Ausblick: Steuerschlüssel, Umsatzsteuer, Auswertung für die Voranmeldung, Kontenrahmen-Zuordnung für DATEV. | 2 |
| `weg` | Ausblick: Gemeinschaft, Hausgeldkonto, Wirtschaftsplan, Sonderumlage, Rücklagen, Jahresabrechnung. | 3 |

## Grundsatzentscheidungen

Die Entscheidungen sind nach Tragweite geordnet, die verworfenen Alternativen stehen gesammelt am Ende des Abschnitts. In der Vorarbeit haben drei Gutachten den Django-Entwurf geprüft. Ihre Korrekturen sind eingearbeitet, soweit sie das Datenmodell betreffen: Nutzerkontext innerhalb der Transaktion, Abbruch ohne Akteur, kein `TRUNCATE`, Fristprüfung in der Schwärzungsfunktion, IBAN mit Blindindex, logikfreie Platzhalter, Bank in Stufe 1 nur als Datei, Vollexport als ZIP-Datei.

### Buchhaltung

**Doppelte Buchführung als Kern.** Ab Stufe 1 gibt es ein einziges Journal in doppelter Buchführung, also mit Soll und Haben je Geschäftsvorfall. Die Buchführungsart je Buchungskreis ist nur ein Darstellungs- und Bedienmodus: Der Modus „einfach“ blendet Konten aus, bucht alles automatisch und zeigt die zahlungsbasierte Sicht; der Modus „doppelt“ zeigt zusätzlich Journal, Konten und Salden und erlaubt freie Buchungen. Beide Modi erzeugen identische Buchungen, der Modus ist jederzeit umstellbar. Begründung: [Features.md](../Features.md) verlangt beide Sichten aus denselben Buchungen, und Stufe 2 (Export an die Steuerberater-Software DATEV, getrennte Buchungskreise, Umsatzsteuer) sowie Stufe 3 (Rücklagen, Kontenabstimmung) brauchen die doppelte Buchführung zwingend. Ein späterer Wechsel wäre der teuerste denkbare Umbau, weil jede Buchungsregel und alle Altdaten betroffen wären. Der Kern selbst ist klein: Konto, Buchung, Zeile, Posten, Ausgleich.

**Mieterkonto als Personenkonto.** Das Mieterkonto ist ein Personenkonto im Nebenbuch, dem Unterbuch zu den Sammelkonten für Forderungen und Verbindlichkeiten im Hauptbuch. Jede Buchungszeile auf einem Sammelkonto trägt ein Personenkonto und genau einen Posten, einen Offene-Posten-Satz mit Fälligkeit, Forderungsart und Leistungsmonat. Verrechnet wird über Ausgleichszeilen zwischen Posten. Die Verknüpfung zum Vertrag liegt außerhalb des Kerns im Vertragskonto der App `forderungen`. Begründung: Saldo des Mieterkontos, offene Posten und Hauptbuch können nicht auseinanderlaufen, weil Posten und Zeile denselben Betrag tragen. Der veränderliche Mahnstatus bleibt vom unveränderbaren Journal getrennt, offene Posten sind zu jedem früheren Stichtag rekonstruierbar, und dieselbe Mechanik trägt später Lieferanten, Eigentümer und Hausgeld.

**Buchungskreis.** Der Mandant ist die Verwaltung oder der Betreiber. Ein Buchungskreis ist eine abgeschlossene Vermögenseinheit eines Rechtsträgers (Eigentümer, später WEG) mit eigenen Konten, Bankkonten, Nummern und Perioden. Das Objekt ist kein eigener Kreis, sondern Pflichtmerkmal an jeder Ertrags- und Aufwandszeile. Stufe 1 legt genau einen Kreis an. Begründung: Privatvermieter führen oft mehrere Häuser über ein Bankkonto, ein Kreis je Objekt würde jeden Bankumsatz über Kreisgrenzen zwingen. Anlage V und Abrechnung je Objekt entstehen über das Objektmerkmal, die Trennung fremder Gelder in Stufe 2 und 3 über einen Kreis je Eigentümer oder Gemeinschaft.

**Festschreibung.** Festschreibung heißt, dass Gebuchtes nicht mehr geändert werden kann, und sie hat zwei Stufen. Erstens ist jede Buchung ab dem Speichern unveränderbar: Die Laufzeitrolle darf in Journal und Zeilen nur einfügen und lesen, „Korrigieren“ in der Oberfläche bedeutet Storno plus Neubuchung. Zweitens gibt es eine Periodensperre je Buchungskreis (`festgeschrieben_bis`), die ein Trigger durchsetzt, also eine Regel, die die Datenbank bei jeder Änderung selbst ausführt. Entwürfe leben in eigenen Tabellen vor dem Journal: Vorschau der Sollstellung, Abrechnungsentwurf, Zuordnungsvorschlag, erfasste Rechnung und die Vorerfassung einer manuellen Buchung. Abrechnungen und Vorlagen haben eigene Freigabestände. Begründung: Ein Journal ohne den Zustand „gebucht, aber noch änderbar“ ist einfacher als ein Modell mit zwei Zuständen und stützt die Vorgabe der revisionssicheren Speicherung ohne Zusatzlogik.

**Eigenes Hauptbuch statt Bibliothek.** Der Kern wird selbst gebaut und durch Regeln in der Datenbank abgesichert. Das Paket `django-hordak` liegt zuletzt in Version 2.0.0 vom 29.11.2024 vor und ist mit Django 4.2 und 5.0 getestet, ein Beleg für Django 6 fehlt [2]. Das Paket `django-ledger` steht unter der Lizenz GPL v3 und bringt ein eigenes Entitätenmodell mit [3]. Beide kennen weder die Trennung nach Buchungskreisen noch Festschreibung, Posten mit Forderungsart oder die Kopplung an das Protokoll.

**Verrechnungslogik.** Eine Zahlung wird zuerst nach der ausdrücklichen Tilgungsbestimmung des Zahlers verrechnet, sonst nach einer im Regelwerk hinterlegten Rangfolge (fällig vor nicht fällig, Tilgungsrang der Forderungsart, älter vor jünger). Eine manuelle Zuordnung ist jederzeit möglich. Jeder Ausgleich speichert seine Grundlage, Überzahlungen bleiben als Guthabenposten stehen. Begründung: Die Aufteilung entscheidet, welche Vorauszahlungen als gezahlt gelten und wann Kündigungsschwellen erreicht sind, sie muss also erklärbar sein. Die Rangfolge als Daten erlaubt eine Anpassung an die Rechtsprechung ohne Codeänderung.

**Zahlungsbasierte Sicht.** Einnahmen-Ausgaben-Übersicht und Anlage V werden aus Zahlungen abgeleitet. Maßgeblich sind das Zahlungsdatum der Buchung auf dem Geldkonto, die Forderungs- oder Kostenart des ausgeglichenen Postens oder der direkten Aufwandszeile und das Objekt der Zeile. Kaution, Privatbewegungen und Umbuchungen zählen nie, nicht zugeordnete Zahlungen erscheinen in einer Klärungsliste. Dieselbe Ableitung trägt später die Jahresabrechnung der WEG.

**Kaution.** Vereinbarung, Raten und Anlageform stehen am Vertrag. Geldbewegungen laufen über ein eigenes Personenkonto der Art Kaution und eigene Sachkonten mit derselben Posten- und Ausgleichsmechanik. Kaution erscheint nie als Einnahme und wird nur über die ausdrückliche Kautionsabrechnung mit Mietforderungen verrechnet. Das genaue Buchungsschema (ab wann Verbindlichkeit, Zinsen) ist mit einem Steuerberater festzulegen.

**Kosten aus einer Quelle.** Jede Aufwandsbuchung mit Kostenart hat genau eine Rechnungsposition im Eingangsrechnungsbuch, auch Bankgebühren und Bescheide. Abrechnung und Anlage V lesen Kosten nur dort; Leistungszeitraum, Umlagefähigkeit, Brennstoff- und CO2-Angaben stehen an der Position. Begründung: Kosten werden nicht doppelt erfasst, und die Regel, dass über alle Abrechnungen höchstens 100 Prozent einer Position verteilt werden, verhindert eine doppelte Umlage über Jahresgrenzen.

### Zeit und Historie

**Historisierung mit drei Mechanismen.** Gültigkeitszeilen mit `gueltig_ab` und `gueltig_bis` gibt es nur dort, wo eine Fachrechnung einen Wert zum Stichtag braucht: Konditionen, Bezugsgrößen, Belegung, Vertragsparteien und Vertragsgegenstände, Eigentumsverhältnisse, Umlageregeln und Umlagevereinbarungen, Adressen, Rechtsparameter. Das zentrale Protokoll beantwortet für alle Tabellen, wer wann was geändert hat; es ist in [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md) beschrieben. Freigegebene Ergebnisse (Abrechnungsversion, Schreiben, Mahnung) speichern einen Schnappschuss ihrer Eingaben. Die Oberfläche unterscheidet „Korrigieren“ (Tippfehler, in der Zeile) und „Ändern ab Datum“ (neue Zeile). Begründung: Das Protokoll kann keine Stichtagsabfragen für Rechenregeln liefern, Gültigkeitszeilen können nicht belegen, wer etwas eingegeben hat, und Schnappschüsse machen versandte Abrechnungen unabhängig von späteren Stammdatenänderungen. Die Vermischung dieser Aufgaben nennt der Fachplan die häufigste Fehlerquelle solcher Systeme.

**Zeitraum-Konvention und Überschneidungsverbot.** Zeiträume bestehen aus zwei Datumsspalten, das Ende zählt mit (bis einschließlich 31.03.), ein leeres Ende bedeutet offen. Alle Tageszählungen laufen über das Wertobjekt Zeitraum in `kern`. Überschneidungen verhindert ein Ausschluss-Constraint, eine Bedingung der Datenbank, die überlappende Zeilen ablehnt (in Django `ExclusionConstraint` mit der PostgreSQL-Erweiterung `btree_gist`). Wo das nicht reicht, etwa zwischen Wohnung und Zimmer, prüft zusätzlich der Dienst. Begründung: Verträge, Kündigungen und Abrechnungszeiträume werden rechtlich mit einschließendem Ende ausgedrückt, ein einziger Rechenort verhindert Fehler um einen Tag, und die Datenbank erzwingt die Regel auch gegen Importe und Skripte. Die temporalen Schlüssel von PostgreSQL 18 werden nicht genutzt, weil ihre Aufnahme in eine Django-Version nicht belegt ist; das zugehörige Django-Ticket 36627 ist geschlossen [4].

**Stichtage und Regelwerk.** Keine Fachregel liest die Systemuhr, Stichtag und Uhr kommen aus dem Arbeitskontext. Finanzdaten tragen getrennt Belegdatum, Buchungsdatum, Leistungszeitraum, Fälligkeit und Zahlungsdatum; Erklärungen tragen Erklärungs- und Zugangsdatum. Rechtsparameter werden mit ausdrücklichem Stichtag und der zur Regel gehörenden Art des Bezugsdatums abgefragt (Vertragsschluss, Zugang, Beginn des Abrechnungszeitraums, Fälligkeit), und jedes Ergebnis speichert die verwendete Parameterversion. Regeln, bei denen sich die Logik ändert und nicht nur ein Wert, erhalten eine Regel-ID mit eigener Gültigkeit. Begründung: Stufe 1 braucht bereits Kautionsgrenze, Staffelabstand, Indexfristen, Kündigungsfristen, CO2-Stufen, Verbrauchsanteile sowie Abrechnungs- und Aufbewahrungsfristen. Laut Fachplan ist die am 17.12.2026 beschlossene Mietrechtsreform noch nicht in Kraft, Regeln müssen deshalb nach Vertrags- oder Zugangsdatum unterscheiden können.

**Arbeitskontext statt versteckter Filter.** Jeder Dienst erhält einen ausdrücklichen Arbeitskontext mit Mandant, Buchungskreis, Akteur, Uhr und Vorgangs-ID. Im Web öffnet eine Middleware, eine Zwischenschicht um jede Anfrage, selbst die Transaktion um die gesamte Anfrage und setzt darin die Sitzungswerte der Datenbank für Nutzer, Mandant und Vorgang. Worker und Kommandozeile nutzen denselben Mechanismus. Ohne Akteur bricht die Laufzeitrolle beim Schreiben ab. Begründung: Die Django-Einstellung `ATOMIC_REQUESTS` umschließt nur die Ansicht, ein transaktionslokaler Wert aus der Middleware wäre vor der Ansicht verloren [1]. Ausdrückliche Parameter halten Dienste testbar, und die Vorgangs-ID (zum Beispiel Sollstellungslauf 12) gruppiert Änderungen in der Adminfläche.

**Abrechnung mit Schnappschuss und Versionen.** Ein Abrechnungslauf hat nummerierte Versionen. Mit der Freigabe werden alle Eingaben (Kostenpositionen, Schlüsselwerte, Zeitanteile, Zählerstände, Parameterversionen) und Ergebnisse in die Version kopiert und unveränderbar. Eine Korrektur ist eine neue Version mit Bezug auf die alte, gebucht wird nur die Differenz. Jede Einheit ist an jedem Tag genau einer Partei zugeordnet, Leerstand ist eine eigene Partei. Begründung: Eine versandte Abrechnung muss Jahre später identisch erklärbar sein, auch wenn Flächen, Verträge oder Parameter geändert wurden. Die Tagesregel macht Leerstand und Mieterwechsel zu einem einzigen Mechanismus und verhindert die Umverteilung auf andere Mieter.

### Mandant, Geld und Löschen

**Mandantenspalte von Anfang an.** `mandant_id` ist ab der ersten Migration Pflichtspalte in jeder Fachtabelle und kommt über die abstrakte Basisklasse; eindeutige Schlüssel enthalten immer den Mandanten. Nummernkreise und Dateiablage gelten je Mandant. Der Datenbankkontext mit Nutzer, Mandant und Vorgang wird ab dem ersten Meilenstein gesetzt. Ob Row-Level-Security, der Zeilenfilter der Datenbank, sofort eingeschaltet wird, entscheidet ein Vorab-Test. Stufe 1 hat genau einen Mandanten und keine Verwaltungsoberfläche dafür. Begründung: Ein nachträgliches Einziehen der Spalte träfe jede Tabelle, jeden eindeutigen Schlüssel und das Protokoll, jetzt kostet es eine Spalte und einen Test.

**Geld und Rundung.** Beträge werden als Dezimalzahl mit 14 Stellen, davon zwei Nachkommastellen, gespeichert (`NUMERIC`) und in Python ausschließlich als `Decimal` gerechnet. Es gibt nur Euro und keine Währungsspalte. Anteile und Quoten haben eine höhere Genauigkeit (sechs bis neun Stellen) oder stehen als Zähler und Nenner. Kaufmännisch gerundet wird nur an definierten Stellen, nämlich je Sollstellung und je Anteil. Verteilungen laufen über ein Restcent-Verfahren, das übrig bleibende Cent so zuteilt, dass die Summe der Anteile exakt dem Gesamtbetrag entspricht. Im Journal ist Soll positiv und Haben negativ, wodurch die Regel „Summe aller Zeilen einer Buchung gleich null“ eine einfache Prüfung wird.

**Löschen und Sperren.** Es gibt kein pauschales Gelöscht-Kennzeichen, sondern vier Fälle. Erfassungsfehler ohne abhängige Daten werden echt gelöscht und protokolliert. Stammdaten mit Abhängigkeiten werden archiviert. Personenbezogene Daten durchlaufen die Zustände aktiv, gesperrt und anonymisiert, gesteuert durch Löschregeln und Löschlauf. Journal, Posten, Ausgleiche, Dokumentversionen und Versandnachweise werden nie gelöscht, nur storniert oder aufgehoben. Fremdschlüssel von Stammdaten zu Finanzdaten sind immer schützend, nie kaskadierend; das gilt auch für die neuen datenbankseitigen Löschoptionen aus Django 6.1 [5]. Begründung: Ein allgemeines Gelöscht-Feld verschleiert, ob etwas rechtlich gelöscht, gesperrt oder nur ausgeblendet ist, und jede Abfrage müsste es beachten.

**Kennzeichnung personenbezogener Felder.** Ein Register in `kern` stuft jedes Modellfeld ein: kein Personenbezug oder eine Kategorie (Identität, Kontakt, Bank, Steuer, Vertragsinhalt, Verbrauch, Freitext) mit Datenklasse und Anonymisierungsregel. Ein Test schlägt fehl, wenn ein Feld nicht eingestuft ist. Löschlauf, spätere Betroffenenauskunft, Export und das Schwärzen von Protokollinhalten lesen dieses Register. Begründung: Ohne Kennzeichnung von Anfang an wäre das Löschkonzept, eine Muss-Funktion der Stufe 1, später eine Suche durch das ganze Schema.

**Wo Regeln durchgesetzt werden.** Es gilt eine Rangfolge. Wo möglich, setzt die Datenbank die Regel durch (Summe null, Überschneidung, Eindeutigkeit, Nur-Anfügen, Periodensperre), sonst genau ein Dienst. Dazu kommen Eigenschaftstests, also Tests mit vielen automatisch erzeugten Eingaben, für Verteilung, Sollstellung, Verrechnung und Fristen. Ein tägliches Kommando prüft übergreifende Regeln (Posten gegen Sammelkonten, Geldkonto gegen Auszug, Sollstellung gegen Konditionen, 100-Prozent-Grenze der Kostenpositionen) und zeigt das Ergebnis in der Adminfläche. Begründung: Regeln in der Datenbank gelten auch für Importe, Skripte und Fehler im Anwendungscode.

### Verträge und Abläufe

**Vertragsmodell.** Es gibt eine Entität Vertrag für alle Arten mit den Merkmalen eigene Seite (Vermieter oder Mieter), optionaler Hauptvertrag und Stellplatzmodus. Eine Untermiete ist ein eigener Vertrag mit Bezug auf den Hauptvertrag; der Hauptmietvertrag des Nutzers ist ein Vertrag mit eigener Seite Mieter und damit Stammdatum ohne Sollstellung. Ein Stellplatz ist entweder ein eigener Vertrag (eigene Kündigungsregel, keine Kautionsgrenze) oder ein zusätzlicher Vertragsgegenstand am Wohnraumvertrag mit eigenem Mietbestandteil. Ein rechtlich gekoppelter Einzelvertrag wird über Abfragen erkannt und mit Warnung geführt. Begründung: Die Unterscheidung zwischen eigenständig und Bestandteil bestimmt laut `Research.md` Kündigung, Mieterhöhung und Kaution und muss deshalb im Modell stehen, nicht nur im Dokument. Das Modell trägt später Gewerbe und gewerbliche Zwischenvermietung.

**Sollstellung als Differenzverfahren.** Sollstellung heißt, die geschuldeten Beträge eines Monats als Forderung auf das Mieterkonto zu buchen. Der Lauf berechnet je Sollschlüssel (Vertrag, Forderungsart, Einheit, Leistungsmonat) den Sollwert aus den aktuellen Konditionen und bucht nur die Differenz zum bereits Gebuchten. Dadurch ist er beliebig wiederholbar, und rückwirkende Konditionsänderungen ergeben eine Differenz-Sollstellung. Ein Lauf schließt je Vertrag eine kleine Transaktion ab. Begründung: Eine Regel deckt Erstlauf, Wiederholung, Mietänderung, Ein- und Auszug und Korrektur ab, ohne Stornoketten. Kleine Transaktionen entschärfen die Serialisierung durch die Sperre der Protokollkette.

**Heizkosten in zwei Schritten.** Innerhalb von Stufe 1 kommt zuerst die Übernahme der Einzelergebnisse des Messdienstes (Eingabe oder CSV, mit Summenprüfung gegen die Gesamtkosten), danach die eigene Berechnung mit Grund- und Verbrauchsanteil. CO2-Aufteilung und Pflichtangaben nach § 6a der Heizkostenverordnung werden in beiden Wegen aus demselben Datensatz gespeist. Begründung: Die Übernahme deckt laut `Research.md` den Kernumfang für Privatvermieter und ist fachlich weit weniger riskant als die eigene Trennung von Heizung und Warmwasser.

**Dokumente, Vorlagen und Akte.** Dokumente liegen inhaltsadressiert, also unter dem Hash ihres Inhalts, und versioniert in `dokumente`. Fachobjekte verweisen direkt auf ihre Kernbelege; die Mehrfachzuordnung zur Akte liegt in `akten` mit echten Fremdschlüsseln je Zieltyp. Vorlagen sind versioniert, bestehen aus Abschnitten und Textbausteinen und kennen nur logikfreie Platzhalter aus einer festen Feldliste. Jedes erzeugte Schreiben friert seine Werte ein. Begründung: Logikfreie Platzhalter haben eine kleinere Angriffsfläche als eine abgespeckte Vorlagensprache, echte Fremdschlüssel sichern die Integrität und erleichtern Löschkonzept und spätere Zeilenrechte.

**Bank nur als Datei.** Stufe 1 importiert Kontoauszüge nur als Datei: zuerst camt, das XML-Format der Banken für Kontoauszüge (im Fachplan camt.053), dann das ältere Textformat MT940 über eine Bibliothek, CSV-Profile nur, wenn die Testdateien es verlangen. Das Original wird archiviert, daraus entstehen unveränderbare Umsätze und Zuordnungsvorschläge; gebucht wird nach Bestätigung, ohne Rückfrage nur in den eng gefassten eindeutigen Fällen aus Dokument 05. Die IBAN ist überall feldverschlüsselt und über einen Blindindex suchbar, einen mit geheimem Schlüssel gebildeten Suchwert; die Schlüssel dafür gehören zu den Geheimnissen, die auf der Kommandozeile mit dem Befehl `hv init` entstehen. Direkter Bankzugang, Mandate und Zahlungsdateien kommen in Stufe 2, das Modell reserviert dafür nur das Merkmal der Anbindungsart. Formate und Bibliotheken stehen in [05 Fachbausteine und Dateiformate](05-fachbausteine-und-dateiformate.md).

**Import und Export.** Der Import arbeitet je Datenart aus CSV mit Probelauf, Fehlerliste und Echtlauf in einer Transaktion; jeder importierbare Stammdatensatz trägt eine Referenzspalte. Salden und offene Posten kommen als Eröffnungsbuchungen zum Stichtag, historische Journale werden bewusst nicht importiert. Der Vollexport ist eine ZIP-Datei aus CSV je Tabelle, Dokumenten, Hash-Manifest und versionierter Schemabeschreibung und trägt später das Übergabepaket.

**Sprache der Bezeichner.** Apps, Modelle und Felder tragen deutsche Fachbegriffe in ASCII-Schreibweise (`vertraege`, `Sollstellung`, `gueltig_ab`), technische Rahmenbegriffe folgen den Django-Konventionen. Begründung: Für Sollstellung, Umlageschlüssel oder Kaution gibt es keine eindeutigen englischen Entsprechungen, und Übersetzungen erzeugen Fehler zwischen Gesetz, `Features.md` und Code. Die Zustimmung des Auftraggebers zu diesem Vorschlag steht aus.

### Verworfene Alternativen

| Entscheidung | Verworfen | Grund |
| --- | --- | --- |
| Doppelte Buchführung | Einfache Einnahmen-Ausgaben-Tabelle mit späterem Ausbau; beide Verfahren parallel bauen. | Zwei Buchungslogiken und eine Migration der Finanzhistorie; doppelter Testaufwand. |
| Mieterkonto | Eigene Tabelle neben dem Journal; Felder für offene Posten direkt an der Buchungszeile. | Zwei Wahrheiten mit Abstimmbedarf; Verletzung der Unveränderbarkeit des Journals. |
| Buchungskreis | Kreis je Objekt als Standard; kein Buchungskreis in Stufe 1. | Unpraktisch für Privatvermieter; späteres Nachrüsten träfe jede Finanztabelle. |
| Festschreibung | Buchungen bis zur Festschreibung änderbar (übliches Kanzleimodell). | Zweiter Codepfad und schwächere Aussage zur Unveränderbarkeit. |
| Zahlungsbasierte Sicht | Eigene Tabelle für Einnahmen und Ausgaben. | Doppelerfassung und Risiko von Abweichungen. |
| Verrechnung | Feste Regel im Code (älteste Forderung zuerst). | Rechtlich nicht immer zutreffend (eigenes Wissen des Fachplans, vor der Umsetzung zu prüfen). |
| Kaution | Nur Stammdatum ohne Buchung; Kaution auf dem Mietkonto. | Kein Abgleich mit Bankumsätzen; Vermischung von Sicherheit und Miete. |
| Kosten | Kosten direkt aus Journalzeilen lesen; getrennte Kostenerfassung für die Abrechnung. | Das Journal trägt keine Abgrenzungs- und Mengenangaben; Doppelerfassung. |
| Historisierung | Historientabelle je Modell (`django-simple-history`, `django-pghistory`); vollständig bitemporales Modell oder Event Sourcing. | Laut Gutachten lückenhaft, weil signalbasiert, oder für die Hash-Kette ungeeignet; für ein kleines Team zu aufwendig. |
| Zeiträume | Halboffene Intervalle; Prüfung nur im Python-Code. | Abweichend von jeder Vertragsurkunde und fehleranfällig bei Ein- und Ausgabe; umgehbar. |
| Regelwerk | Konstanten im Code; vollständige Regelmaschine mit eigener Sprache. | Jede Rechtsänderung wäre ein Programmupdate ohne Nachvollziehbarkeit alter Ergebnisse; überdimensioniert. |
| Arbeitskontext | Automatisch filternde Manager über Thread-Variablen; `ATOMIC_REQUESTS` allein. | Versteckte Wirkung; laut Gutachten fehlerhaft [1]. |
| Abrechnung | Jederzeit neu aus Stammdaten berechnen; nur das PDF aufbewahren. | Ergebnisse ändern sich rückwirkend; keine Differenzrechnung bei einer Korrektur. |
| Mandant | Datenbank oder Schema je Mandant (`django-tenants`); zusammengesetzte Fremdschlüssel mit Mandant. | Vervielfachte Migrationen, zu schwer für eine Einzelinstallation; Django kennt laut Fachplan keine Beziehungen auf zusammengesetzte Primärschlüssel (unbelegt). |
| Geld | Cent als Ganzzahl; `django-money`; getrennte Soll- und Haben-Spalten. | Nur bei SQLite nötig; Zusatzabhängigkeit ohne Nutzen bei einer Währung; doppelte Prüfregeln. |
| Löschen | Soft-Delete-Bibliothek für alle Modelle; kaskadierendes Löschen. | Versteckte Filter und unklare Rechtsbedeutung; für Finanzdaten ungeeignet. |
| Feldregister | Liste in der Dokumentation; Schlüssel je Person mit Schlüsselvernichtung. | Veraltet sofort; laut Gutachten aufwendiger und rechtlich unsicherer als Prüfwert in der Kette plus Schwärzen. |
| Vertragsmodell | Getrennte Tabellen je Vertragsart; Hauptmietvertrag nur als Textfelder am Untermietvertrag. | Dreifache Sollstellungs- und Kündigungslogik; kein Weg zur Zwischenvermietung und keine Prüfung von Laufzeit und Gegenstand. |
| Sollstellung | Storno und Neuaufbau ganzer Monate; Lauf nur einmal je Monat erlaubt. | Unübersichtliche Mieterkonten; keine saubere Antwort auf rückwirkende Änderungen. |
| Heizkosten | Sofort die vollständige eigene Berechnung; Heizkosten ganz verschieben. | Größtes Einzelrisiko in Stufe 1; laut `Features.md` eine Muss-Funktion. |
| Dokumente | Generische Fremdschlüssel über `contenttypes`; frei programmierbare Vorlagen; Ordnerbaum als Ablagestruktur. | Keine Integrität in der Datenbank; Risiko eingeschleuster Vorlagenbefehle; ersetzt durch Dokumentart, Schlagworte und Zuordnungen. |
| Import | `django-import-export` als einziger Importweg, auch für Verträge, Salden und Buchungen; Import historischer Journale. | Ohne Fachprüfungen und ohne Eröffnungsbuchungen; hohes Fehlerrisiko. Für flache Stammdaten nutzen Dokument 05 und M11 das Paket in der Adminfläche; seine Importklassen rufen dieselben Prüfungen auf wie die Dienste. |

## Fachobjekte je App

Die Tabellen nennen je Fachobjekt den Zweck und die wichtigsten Regeln. Nicht in jeder Zeile wiederholt wird: Jede Fachtabelle trägt `mandant_id` und den Protokoll-Trigger, jede Finanztabelle zusätzlich den Buchungskreis, und importierbare Stammdaten tragen `import_referenz`. Die Apps `oberflaeche` und `betrieb` haben keine eigenen Fachobjekte.

### `kern` und `nutzer`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Mandant (`kern`) | Oberste Datengrenze: die Verwaltung oder der Betreiber. | Kein Fremdschlüssel zeigt über Mandantengrenzen, das prüft ein automatischer Test über alle Beziehungen. Stufe 1 hat genau einen Mandanten, der bei der Einrichtung entsteht. Ein Mandant wird stillgelegt, nie gelöscht. |
| Hilfsbausteine (`kern`) | Zeitraum, Geld und Rundung, Verteilungsrechner, Werktagsrechner, Arbeitskontext, Nummernkreis, Feldregister. | Die Bausteine enthalten kein Fachwissen. Der Werktagsrechner erhält die Feiertage als Menge übergeben, der Nummernkreis vergibt Nummern je Mandant. |
| Nutzer und Rollenzuweisung (`nutzer`) | Interne Anwender und ihre Zugehörigkeit zu Mandanten. | Das eigene Nutzermodell steht vor der ersten Migration fest, Anmeldename ist die E-Mail-Adresse. Eine Rollenzuweisung verbindet Nutzer, Mandant und eine der vier festen Rollen mit Gültigkeitszeitraum und optionalem Objektbezug. Nutzer werden deaktiviert, nie gelöscht, und haben bewusst keine Verknüpfung zu Person. |

### `protokoll` und `datenschutz`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Änderungsprotokoll (`protokoll`) | Hält fest, wer wann was geändert hat, und macht Manipulation erkennbar. | Jede Fachtabelle und die Nutzer- und Rechtetabellen haben den Trigger, sonst schlägt ein Test fehl; `TRUNCATE` ist der Laufzeitrolle auf allen Fachtabellen entzogen. Ein Eintrag trägt Akteur, Quelle (Web, Worker, Kommandozeile, Import), Vorgangs-ID, Tabelle, Objekt-ID, Vorher- und Nachher-Werte, Prüfwert und Vorgänger-Hash. In Stufe 1 gibt es genau eine Kette für Daten. |
| Zugriffsprotokoll (`protokoll`) | Hält Abrufe und Anmeldeereignisse fest. | Ein Eintrag trägt Akteur, Ereignis, Ziel und gekürzte IP-Adresse. In Stufe 1 gibt es genau eine Kette für Zugriffe. |
| Prüfpunkt (`protokoll`) | Stützt die Prüfung der Ketten; der Aufbau steht in Dokument 02. | Inhalte werden nur über eine Funktion geschwärzt, die die Frist selbst prüft. Die Kettenprüfung meldet fehlende Inhalte ohne protokollierten Löschlauf. |
| Löschregel (`datenschutz`) | Legt je Datenklasse fest, wann gesperrt und wann gelöscht oder anonymisiert wird. | Jede Datenklasse (zum Beispiel Mieterstamm, Vertrag, Buchungsbeleg, Geschäftsbrief, Bankumsatz, Zählerstand, Zugriffsprotokoll) hat genau eine aktive Regel. Die Regel nennt Fristbeginn, Frist aus dem Regelwerk, Aktion und Rechtsgrundlage und bezieht sich über das Feldregister auf Modelle und Felder. |
| Löschlauf und Löschprotokoll (`datenschutz`) | Führt das Löschkonzept aus und weist es nach. | Ein Lauf erzeugt zuerst einen Vorschlag, ausgeführt werden nur bestätigte Vorschläge. Anonymisierung leert die Felder der Person, die Zeile bleibt, damit Buchungen und Verträge gültig bleiben. Das Löschprotokoll enthält keine personenbezogenen Inhalte. |
| Sperrung (`datenschutz`) | Sperrt eine Person, einen Vertrag oder ein Dokument oder schützt sie vor Löschung. | Solange eine Aufbewahrungsfrist oder eine Löschsperre wegen eines laufenden Streits besteht, wird nicht gelöscht; vor Fristablauf löscht nur ein Löschantrag in den vorzeitig löschbaren Klassen aus Dokument 02. Gesperrte Datensätze erscheinen nicht in Suche und Listen. |

### `regelwerk`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Rechtsparameter und Parameterversion | Fristen, Grenzen, Sätze und Stufentabellen stichtagsbezogen statt fest im Code. | Je Parameter und Gebiet gibt es keine überlappenden Gültigkeiten. Jede Fachregel fragt mit ausdrücklichem Stichtag ab; fehlt ein Wert, bricht die Berechnung ab, statt zu raten. Mitgelieferte Versionen sind schreibgeschützt, Abweichungen sind eigene Versionen, und noch nicht verkündete Regeln stehen nur als Entwurf. |
| Forderungsart | Trennt Forderungen fachlich: Miete, Vorauszahlungen für Betriebs- und Heizkosten, Pauschale, Kaution, Abrechnungsergebnis, Mahngebühr, Sonstige. | Jeder Posten trägt genau eine Forderungsart mit Tilgungsrang. Systemeinträge sind weder löschbar noch umdeutbar. Kaution zählt nie als Einnahme. |
| Kostenart | Katalog nach § 2 Nr. 1 bis 17 der Betriebskostenverordnung (BetrKV) und nicht umlagefähige Arten (Verwaltung, Instandhaltung, Finanzierung). | Heiz- und Warmwasserkosten werden immer nach dem Leistungsprinzip abgegrenzt, bei dem der Zeitraum der Leistung zählt. Gesperrte Kostenarten sind ab dem Stichtag nicht umlegbar (Beispiel im Fachplan: Kabelfernsehen seit 01.07.2024). Die sonstigen Betriebskosten der Nr. 17 sind nur mit konkret benannter Unterart umlegbar. |
| Indexreihe und Indexstand | Verbraucherpreisindex für die Indexmiete. | Ein Stand ist eindeutig je Reihe, Basisjahr und Monat, und eine Veränderung wird nur zwischen Ständen desselben Basisjahres berechnet. Veröffentlichte Stände werden nicht überschrieben, eine Revision ist ein neues Basisjahr. Die Umstellung auf das Basisjahr 2025 wird für Anfang 2028 erwartet, bis dahin gilt 2020 = 100 [7]. |
| Feiertag | Grundlage für Werktagsfristen bei Fälligkeit und Kündigung. | Ein Feiertag ist eindeutig je Datum und Bundesland, ein leeres Bundesland bedeutet bundesweit. Ob der Samstag als Werktag zählt, ist Parameter der jeweiligen Regel, nicht des Kalenders. |

### `dokumente` und `akten`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Dokument und Dokumentversion | Unveränderbare, inhaltsadressierte Ablage. | Eine Datei wird nie überschrieben, eine neue Fassung ist eine neue Version mit SHA-256-Hash. Der Hash wird beim Abruf und im Prüflauf nachgerechnet, der Dateityp am Inhalt geprüft. Gelöscht wird nur durch den Löschlauf, vor Fristablauf nur in den vorzeitig löschbaren Klassen aus Dokument 02 (`INTERESSENT`, `STAMM`); die Metadatenzeile mit Hash bleibt. |
| Dokumentart | Katalog mit Aufbewahrungsklasse und Formhinweis. | Jedes Dokument hat genau eine Art, und `aufbewahren_bis` wird aus Art und Ereignisdatum berechnet. Die Klassen sind Beleg, Buch, Geschäftsbrief, Vertrag, Stammdaten, Interessent, dauerhaft und ohne; vorzeitig löschbar sind nach Dokument 02 nur Stammdaten und Interessent. Die Klasse dauerhaft ist vom Löschvorschlag ausgenommen und für die WEG vorbereitet. |
| Vorlage, Vorlagenversion, Textbaustein | Vorlagenbibliothek für Verträge und Schreiben. | Platzhalter stammen nur aus einer festen, im Code geführten Feldliste je Vorlagenart und enthalten keine Logik; unbekannte Platzhalter verhindern die Freigabe. Freigegebene Versionen sind unveränderbar, mitgelieferte Vorlagen schreibgeschützt und nur kopierbar. Abschnitte werden nur über fest definierte Vertragsmerkmale ein- oder ausgeblendet (Staffel, Index, Untermietvariante, Stellplatzmodus). |
| Schreiben | Aus einer Vorlage erzeugtes Dokument mit eingefrorenen Werten. | Ein Schreiben ist unveränderbar und liegt als archivfähiges PDF (PDF/A) in der Akte; erneutes Erzeugen ergibt ein neues Schreiben. Aus dem Schnappschuss der Platzhalterwerte und der Vorlagenversion ist der Inhalt reproduzierbar. |
| Versand | Nachweis, wann was auf welchem Weg an wen ging und wann es zuging. | Ein Versand ist nach dem Speichern nicht änderbar, nur um Zugang und Nachweis ergänzbar, und speichert eine Kopie der verwendeten Anschrift. Fristrelevante Sendungen ohne Zugangsnachweis werden gelistet, der Zugang liegt nie vor dem Versand. Bei elektronischem Kanal für Dokumentarten mit Schriftform wird gewarnt. |
| Dokumentzuordnung (`akten`) | Ordnet ein Dokument mehreren Fachobjekten zu. | Jede Zeile hat genau ein Ziel aus Objekt, Einheit, Person, Vertrag, Zähler, Buchung, Eingangsrechnung oder Abrechnungslauf. Sie ist eindeutig je Dokument und Ziel. Zuordnungen zu gebuchten Belegen werden nicht entfernt. |

### `personen`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Person | Jede natürliche oder juristische Person genau einmal. | Rollen entstehen durch Beziehungen: Vertragspartei, Eigentumsverhältnis, Lieferantenkonto, Bürge, Rechtsträger eines Buchungskreises. Dubletten (Name plus Geburtsdatum oder gleiche IBAN) lösen eine Warnung aus, kein Verbot; Geburtsdatum und Steuerdaten werden nur bei bestehendem Zweck erfasst. Gelöscht wird nur ohne jede Beziehung, sonst wird gesperrt und später anonymisiert. |
| Adresse und Kontaktweg | Anschriften und Erreichbarkeit mit Verlauf. | Je Person und Adressart (Zustellung, Meldeadresse, Rechnung) überlappen Gültigkeiten nicht. Schreiben verwenden die am Versandtag gültige Zustelladresse. |
| Bankverbindung | Konten von Mietern und Lieferanten für den Zahlungsabgleich, später für Lastschrift und Auszahlung. | Die IBAN steht nie im Klartext in Datenbank oder Protokoll: Gespeichert werden der verschlüsselte Wert, der Blindindex als Suchwert und eine maskierte Anzeige. Die Prüfziffer wird bei der Eingabe geprüft. Eine Bankverbindung ist eindeutig je Person und Suchwert. |

### `objekte`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Objekt | Liegenschaft oder Wirtschaftseinheit, auf die sich Abrechnung und Anlage V beziehen. | Die Nummer ist eindeutig je Mandant. Objekte mit Verträgen, Buchungen oder Dokumenten werden archiviert, nicht gelöscht. Der Abrechnungszeitraum umfasst höchstens zwölf Monate. |
| Gebäude | Hauseingang oder Baukörper innerhalb des Objekts. | Die Gebäudeart (Wohngebäude, Nichtwohngebäude, gemischt) bestimmt den Rechenweg der CO2-Aufteilung. Stellplätze dürfen ohne Gebäude direkt am Objekt hängen. |
| Einheit | Kleinste vermietbare oder abrechenbare Sache: Wohnung, Gewerbe, Zimmer, Stellplatz, Garage, Nebenraum. | Die Nummer ist eindeutig je Objekt, und es gibt höchstens zwei Ebenen (Einheit und Untereinheit im selben Objekt). Eine Wohnung und ihre Zimmer sind auf derselben Überlassungsebene nicht gleichzeitig getrennt vermietet. Die Art ist nach dem ersten Vertrag nicht mehr änderbar, stattdessen entsteht eine neue Einheit. |
| Bezugsgröße | Verteilwerte je Einheit mit Gültigkeitszeitraum: Wohn-, Nutz- und Heizfläche, Miteigentumsanteil, freie Größen. | Je Einheit und Art überlappen Gültigkeiten nicht (Ausschluss-Constraint), der Wert ist größer als null. Änderungen ab Datum erzeugen eine neue Zeile; Tippfehler werden in der Zeile korrigiert, aber nicht mehr, sobald eine freigegebene Abrechnung den Wert verwendet hat. Die vereinbarte Vertragsfläche steht getrennt am Vertragsgegenstand. |
| Eigentumsverhältnis | Wer Eigentümer von Objekt oder Einheit ist, mit Quote und Zeitraum. | Genau ein Ziel ist gesetzt (Objekt oder Einheit), und die Quoten je Ziel und Tag ergeben zusammen höchstens 1. Der Beginn ist der wirtschaftliche Übergang, das Grundbuchdatum steht getrennt daneben. Stufe 1 nutzt nur ganze Objekte und meist die Quote 1/1. |
| Heizanlage | Technische Stammdaten für Heizkosten und CO2-Aufteilung. | Jede Einheit hängt je Zeitraum an höchstens einer Anlage. Der Energieträger bestimmt, ob CO2-Kosten anfallen. |

### `zaehler`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Messstelle | Fester Messort an Einheit, Gebäude oder Objekt, der Gerätewechsel überdauert. | Je Messstelle ist zu jedem Zeitpunkt höchstens ein Gerät eingebaut. Der Verbrauch wird je Messstelle über Gerätewechsel hinweg berechnet. Eine Messstelle kann einem Hauptzähler untergeordnet sein. |
| Zähler (Gerät) | Physisches Gerät mit Nummer, Umrechnungsfaktor und Eichfrist. | Die Gerätenummer ist eindeutig je Mandant und Medium. Ein Gerätewechsel verlangt Ausbau- und Einbaustand am selben Tag. Ausgebaute Geräte nehmen keine Ablesungen mehr an. |
| Ablesung | Zählerstand mit Datum und Herkunft als Grundlage verbrauchsabhängiger Verteilung. | Eine Ablesung ist eindeutig je Zähler, Datum und Art (Turnus, Zwischenablesung, Einbau, Ausbau, Schätzung); Stände fallen nicht, außer mit dem Kennzeichen Überlauf. Schätzwerte bleiben gekennzeichnet und erscheinen in der Abrechnung. Eine von einer freigegebenen Abrechnung verwendete Ablesung wird nicht geändert, nur durch eine Korrekturablesung ersetzt. |

### `vertraege`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Vertrag | Ein Mietverhältnis als Akte für die Arten Wohnraum, Untermiete, Stellplatz und Sonstige; Gewerbe ist reserviert. | Der Status läuft nur vorwärts über Entwurf, ausgefertigt, aktiv und beendet; sollgestellt wird nur für aktive Verträge mit eigener Seite Vermieter. Eine Untermiete verlangt einen Hauptvertrag, ihr Gegenstand liegt innerhalb dessen Gegenstands, und bei früherem Ende des Hauptvertrags wird gewarnt. Das Mietende liegt nicht vor dem Mietbeginn und ändert sich nur über Kündigung, Aufhebung oder Befristung. |
| Vertragspartei | Personen am Vertrag mit Rolle (Vermieter, Mieter, Bürge, Bevollmächtigter) und Zeitraum. | An jedem Tag der Laufzeit gibt es mindestens einen Vermieter und einen Mieter. Mehrere Mieter haften gemeinsam und teilen ein Mieterkonto. Bei Untermiete ist der Hauptmieter der Vermieter. |
| Vertragsgegenstand | Welche Einheiten in welchem Zeitraum überlassen sind, als Hauptsache oder Nebensache. | Je Einheit und Überlassungsebene (0 vom Eigentümer, 1 Untermiete) überlappen Zeiträume nicht (Ausschluss-Constraint); die Prüfung über Wohnung und Zimmer hinweg macht zusätzlich der Dienst. Der Zeitraum liegt in der Vertragslaufzeit, und es gibt genau eine Hauptsache je Tag. Ein Stellplatz als Bestandteil ist ein zusätzlicher Gegenstand, kein eigener Vertrag, und löst eine Warnung vor Teilkündigung aus. |
| Kondition (Mietbestandteil) | Betrag je Forderungsart mit Wirksamkeitsdatum; steuert die Sollstellung. | Je Vertrag, Forderungsart und Einheit überlappen Zeiträume nicht, der Betrag ist nicht negativ, und der Zeitraum liegt in der Vertragslaufzeit. Rückwirkende Änderungen sind erlaubt und führen beim nächsten Lauf zu einer Differenz-Sollstellung; gebuchte Posten werden nie verändert. Vorauszahlung und Pauschale derselben Kostenart gelten nicht gleichzeitig. |
| Staffelvereinbarung und Staffelstufe | Vereinbarte Mietstaffeln. | Stufen sind Geldbeträge, nie Prozentsätze. Der Abstand zwischen Stufen und zum Mietbeginn beträgt mindestens den Wert aus dem Regelwerk (derzeit ein Jahr). Stufen werden beim Anlegen als künftige Konditionen ausgerollt; Staffel- und Indexvereinbarung überlappen zeitlich nicht. |
| Indexvereinbarung und Indexanpassung | Indexmiete: Vereinbarung und einzelne Anpassungserklärungen. | Beide Indexstände stammen aus derselben Reihe und demselben Basisjahr, und seit der letzten Mietänderung liegt mindestens ein Jahr. Das Wirksamkeitsdatum ergibt sich aus Zugangsdatum und Regelwerk (übernächster Monat) und ist nicht frei eingebbar. Die Kondition entsteht erst mit dem Status wirksam. |
| Kaution | Vereinbarte Mietsicherheit mit Raten, Anlage und Abrechnung bei Auszug. | Bei Wohnraum und Untermiete gilt die Grenze aus dem Regelwerk (höchstens drei Monatsmieten ohne Betriebskosten, Zahlung in drei Raten zulässig); beim eigenständigen Stellplatzvertrag wird keine Grenze geprüft. Kaution erscheint nie in Einnahmen oder Anlage V. Bürgschaft und verpfändetes Sparbuch erzeugen keine Geldbewegung. |
| Kündigung | Beendigung mit nachvollziehbarer Fristberechnung. | Je Vertrag gibt es höchstens eine wirksame Kündigung, und beim einheitlichen Mietverhältnis keine Kündigung nur des Stellplatzes. Das berechnete Ende ist aus Zugang, Regel und Parameterversion jederzeit reproduzierbar, eine Abweichung verlangt eine Begründung. Die Wirksamkeit setzt das Vertragsende und schließt Konditionen, Gegenstände und Parteien zum selben Tag, sodass die Sollstellung ohne eigenen Schritt endet. |
| Belegung | Personenzahl je Vertrag im Zeitverlauf für personenbezogene Umlageschlüssel. | Zeiträume überlappen je Vertrag nicht, die Personenzahl ist mindestens 1. Basis des Schlüssels sind Personentage. |

Der Vertrag führt außerdem die Untermietvariante (möbliertes Zimmer in der eigenen Wohnung mit Zusatzfrage nach Familie oder Haushalt, unmöbliertes Zimmer, ganze Wohnung) und den Stellplatzmodus (eigenständig oder gekoppelt an einen Vertrag, mit den Abfragen selbes Grundstück, Koppelungsklausel und eigene Frist), weil beide die Kündigungsregel bestimmen. Die Vertragserstellung aus Vorlagen ist ein Dienst dieser App.

### `buchhaltung`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Buchungskreis und Buchungskreisumfang | Abgeschlossene Vermögens- und Abrechnungseinheit eines Rechtsträgers; der Umfang ordnet Objekte oder Einheiten mit Zeitraum zu. | Jede Finanzzeile gehört zu genau einem Kreis, und eine Buchung berührt nur Konten ihres Kreises. Eine Einheit gehört je Tag in der Mietsphäre zu höchstens einem Kreis. Stufe 1 legt je Mandant automatisch genau einen Kreis der Art Eigenbestand an. |
| Sachkonto und Kontenfindung | Kontenplan je Buchungskreis und die Zuordnung von Forderungs- und Kostenarten zu Konten. | Die Nummer ist eindeutig je Kreis; Konten mit Buchungen sind weder löschbar noch in Kontoart oder Funktion änderbar. Jede Forderungs- und Kostenart hat je Kreis genau ein Zielkonto, sonst bricht die Buchung ab. Je Kreisart wird eine Kontenplan-Vorlage mitgeliefert, im Modus „einfach“ bleiben Konten unsichtbar. |
| Vorerfassung | Frei bearbeitbarer Entwurf einer manuellen Buchung vor dem Journal. | Sie ist keine Buchung und berührt weder Salden noch Auswertungen. Beim Buchen entsteht daraus genau eine Buchung; danach ist die Vorerfassung gesperrt. Ihre Änderungen stehen wie bei jeder Tabelle in der Änderungshistorie. |
| Buchung | Journalkopf: ein Geschäftsvorfall. | Die Summe aller Zeilen ist null (aufgeschobener Constraint-Trigger zum Ende der Transaktion), und es gibt mindestens zwei Zeilen. Buchungen werden nie geändert oder gelöscht, höchstens einmal storniert, und das Storno spiegelt alle Zeilen. Die laufende Nummer ist je Kreis und Jahr lückenlos, das Buchungsdatum liegt nach `festgeschrieben_bis`. |
| Buchungszeile | Einzelne Kontobewegung mit Auswertungsmerkmalen: Objekt, Einheit, Kostenart, Forderungsart, Leistungszeitraum. | Der Betrag ist ungleich null und hat zwei Nachkommastellen. Ein Personenkonto ist Pflicht, wenn das Sachkonto es verlangt, sonst verboten; Ertrags- und Aufwandszeilen tragen immer ein Objekt. Aufwandszeilen mit Kostenart haben genau eine Rechnungsposition als Quelle. |
| Personenkonto | Nebenbuchkonto: Mieterkonto, Kautionskonto, Lieferantenkonto; später Eigentümer- und Hausgeldkonto. | Der Saldo ist die Summe der Posten und stimmt mit den Zeilen auf den Sammelkonten überein (täglicher Konsistenzlauf). Die Nummer ist eindeutig je Kreis, und je Kreis und Person gibt es höchstens ein Lieferantenkonto. Sobald Posten existieren, wird nicht gelöscht. |
| Posten | Offener-Posten-Satz zu einer Zeile auf einem Personenkonto: Forderung, Zahlung, Gutschrift, Verbindlichkeit. | Je Zeile mit Personenkonto gibt es genau einen Posten mit identischem, unveränderbarem Betrag. Der offene Betrag ist der Betrag minus die Summe der aktiven Ausgleiche und wechselt nie das Vorzeichen. Veränderlich sind nur Mahnstufe, Mahnsperre und Ausgleichsvermerk. |
| Ausgleich | Ordnet einen Haben-Posten (Zahlung, Gutschrift) einem Soll-Posten zu, auch teilweise. | Beide Posten liegen auf demselben Personenkonto und haben entgegengesetzte Vorzeichen; die Summe aktiver Ausgleiche je Posten übersteigt dessen Betrag nicht. Ausgleiche werden nie gelöscht, nur aufgehoben, und das Storno einer Zahlung öffnet die Forderungen wieder. Die Grundlage (Tilgungsbestimmung, gesetzlich, manuell, Regel) wird immer gespeichert. |
| Periodenabschluss | Festschreibung von Buchungszeiträumen je Buchungskreis. | Ein Trigger weist Buchungen mit Datum bis einschließlich `festgeschrieben_bis` ab. Der Stichtag bewegt sich im Normalfall nur vorwärts; ein Zurücksetzen ist ein eigener, protokollierter Vorgang mit Begründung und erneuter Anmeldung. Nachträge für alte Leistungszeiträume werden in der offenen Periode gebucht und tragen den alten Leistungszeitraum. |

### `forderungen`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Vertragskonto | Verknüpft einen Vertrag mit seinen Personenkonten, ohne dass der Buchhaltungskern Verträge kennt. | Je Vertrag gibt es genau ein Mietkonto und höchstens ein Kautionskonto. Sie entstehen beim Übergang des Vertrags auf aktiv. Der Buchungskreis ergibt sich aus dem Umfang der Hauptsache zum Mietbeginn. |
| Sollstellungslauf und Sollstellung | Erzeugt periodische Forderungen aus den Konditionen. | Nach jedem Lauf ist je Sollschlüssel die Summe der Sollstellungen gleich dem Sollwert laut aktuellen Konditionen; ein zweiter Lauf ohne Datenänderung erzeugt nichts. Der Lauf stellt nur Leistungsmonate ab dem Sollstellungsbeginn des Vertragskontos soll: ab Mietbeginn oder, bei übernommenen Verträgen, ab dem Übernahmestichtag der Eröffnungsbuchungen, der immer ein Monatserster ist; frühere Monate stehen nur als Eröffnungsposten im Konto. Anteilige Monate werden taggenau gerechnet und kaufmännisch gerundet, die Fälligkeit kommt aus Vertragsregel oder Regelwerk (dritter Werktag, Feiertage des Bundeslands). Die Vorschau schreibt keine Buchung. |
| Zahlung | Geldeingang oder Geldausgang auf einem Personenkonto mit Zahlungsweg, Zahler und Tilgungsbestimmung. | Jede Zahlung hat genau eine Buchung, und das Zahlungsdatum (Wertstellung) bestimmt die zahlungsbasierte Sicht. Überzahlungen bleiben als offenes Guthaben stehen und werden mit der nächsten fälligen Forderung verrechnet. Korrigiert wird nur per Storno und Neuerfassung. |
| Mahnung | Mahnung aus dem Mieterkonto mit eingefrorenem Stand. | Gemahnt werden nur fällige, offene, nicht gesperrte Posten; Kautionsposten sind ausgeschlossen. Nach dem Versand sind die Beträge unveränderbar, und die Mahnstufe am Posten entspricht der höchsten versendeten Mahnung. Stufe 1 nutzt nur eine Mahnstufe. |

### `rechnungen`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Eingangsrechnung (Kostenbeleg) | Jeder Kostenbeleg: Rechnung, Bescheid, Gebühr, Bankbeleg, Eigenbeleg. | Die Summe der Positionen ist gleich dem Belegbetrag; Lieferant plus Rechnungsnummer sind je Kreis eindeutig (harte Sperre bei Rechnungen, Warnung bei den übrigen Belegarten). Nach dem Buchen ist der Beleg unveränderbar, korrigiert wird per Storno und Neuerfassung. Der Bezahlt-Status folgt aus dem Ausgleich des Lieferantenpostens, und ein Belegbild ist außer beim Bankbeleg Pflicht. |
| Rechnungsposition | Kostenzeile mit allem, was Abrechnung und Anlage V brauchen: Kostenart, Objekt, Leistungszeitraum, Umlagefähigkeit, Menge, Brennstoff- und CO2-Angaben. | Das Objekt ist Pflicht, der Leistungszeitraum bei umlagefähigen Positionen ebenfalls. Über alle Abrechnungsläufe hinweg werden höchstens 100 Prozent einer Position verteilt; je Lauf zählt nur die jüngste freigegebene Version, damit eine Korrekturversion dieselbe Position erneut verteilen kann. CO2-Angaben sind bei Brennstoffrechnungen Pflicht, wenn das Objekt der CO2-Aufteilung unterliegt. |

E-Rechnungen werden in Stufe 1 nur unverändert archiviert. Das Auslesen ist das erste Paket von Stufe 2.

### `bank`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Bankkonto | Eigenes Konto des Buchungskreises für Miete oder Kaution. | Ein Bankkonto gehört zu genau einem Buchungskreis und hat genau ein Sachkonto der Funktion Geld. Der Buchsaldo des Geldkontos entspricht dem Auszugssaldo, sobald alle Umsätze zugeordnet sind. Kautionskonten sind vom Mietkonto getrennt. |
| Kontoauszug | Importierte Auszugsdatei im Original. | Anfangssaldo plus Summe der Umsätze ergibt den Endsaldo, sonst wird der Import abgelehnt. Derselbe Dateiinhalt wird je Konto nur einmal importiert; eine Lücke oder ein Saldensprung zum Vorauszug erzeugt eine Warnung. Die Originaldatei bleibt unverändert im Archiv. |
| Kontoumsatz | Einzelne Bankbewegung, unveränderbar nach dem Import. | Nach dem Import ändert sich nur der Status (offen, vorgeschlagen, teilweise, zugeordnet), und er folgt aus den bestätigten Zuordnungen. Der Dublettenschlüssel ist eindeutig je Bankkonto: die Bankreferenz, sonst ein Hash aus Datum, Betrag, Gegenkonto, Zweck und Position. Die IBAN der Gegenseite wird verschlüsselt mit Suchwert gespeichert. |
| Umsatzzuordnung | Vorschlag und Bestätigung, wohin ein Umsatz oder Teilbetrag gebucht wird: Personenkonto, Kostenbeleg, Sachkonto, Umbuchung oder privat. | Die Summe bestätigter Teilbeträge übersteigt den Umsatzbetrag nicht. Jede bestätigte Zuordnung hat genau eine Buchung, unbestätigte haben keine; zurückgenommen wird nur per Storno. Ohne Bestätigung bucht Stufe 1 nur in den eindeutigen Fällen aus Dokument 05 (genau ein Kandidat aus eigener Referenz, aus der Zahlungsreferenz mit Prüfziffer oder aus gelernter Zuordnung zusammen mit eindeutigem Betrag); diese Buchung gilt als bestätigte Zuordnung mit der Grundlage Regel. Eine direkte Aufwandszuordnung erzeugt zugleich einen Kostenbeleg, private Bewegungen gehen auf das Privatkonto. |
| Zuordnungsregel | Aus bestätigten Zuordnungen angelegte Wenn-dann-Regel. | Eine Regel allein erzeugt nur einen Vorschlag; ohne Bestätigung gebucht wird erst, wenn zusätzlich der Betrag eindeutig zu genau einer offenen Sollstellung passt (Dokument 05). Eine Regel, deren Ziel stillgelegt ist (zum Beispiel ein beendeter Vertrag), wird übersprungen. Die Regel enthält keinen Klartext der IBAN. |

Der Parser je Dateiformat ist eine reine Funktion, die aus den Bytes der Datei Datensätze macht.

### `abrechnung`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Umlageschlüssel | Verteilmaßstab: Bezugsgröße, Personen, Einheiten, Verbrauch, Festanteil oder direkte Zuordnung. | Flächen-, Personen- und Einheitenschlüssel sind zeitanteilig nach Tagen, Verbrauch nie. Die Summe der Anteile ist immer exakt die Kostensumme (Restcent-Verfahren, durch Eigenschaftstest abgesichert). Eine Gesamtbasis von null führt zum Abbruch mit Meldung. |
| Umlageregel | Standard je Objekt: welcher Schlüssel und welches Abgrenzungsprinzip für welche Kostenart gilt. | Je Objekt, Abrechnungskreis und Kostenart überlappen Zeiträume nicht. Ein Wechsel wirkt nur für Abrechnungszeiträume, die ab dem Datum beginnen. Heizkostenarten werden immer nach dem Leistungsprinzip abgegrenzt. |
| Umlagevereinbarung | Was mit diesem Mieter je Kostenart vereinbart ist. | Nicht vereinbarte Kostenarten werden für diesen Vertrag berechnet, aber dem Eigentümer zugewiesen und nie auf andere Mieter verteilt. Zeiträume überlappen nicht. Verträge mit Pauschale oder Inklusivmiete nehmen an der Verteilung teil, erhalten aber keine Einzelabrechnung. |
| Abrechnungskreis | Teilmenge der Einheiten, die eine Kostenart gemeinsam trägt, zum Beispiel nur Stellplätze. | Je Objekt gibt es genau einen Standardkreis mit allen Einheiten der obersten Ebene; ist eine Wohnung zimmerweise überlassen, treten für diesen Zeitraum ihre Zimmer an ihre Stelle, damit Fläche und Kostenanteil nicht doppelt zählen. Das trägt nur, wenn die Bezugsgrößen der Zimmer zusammen die der Wohnung ergeben (Gemeinschaftsflächen anteilig), was der Dienst vor der Freigabe prüft; wie Einheiten- und Verbrauchsschlüssel die Zimmer einer Wohnung zählen, ist vor M13 festzulegen. Stellplatzkosten werden nie auf Einheiten ohne Stellplatz verteilt, sie erhalten einen eigenen Kreis. Mitgliedschaften überlappen je Einheit und Kreis nicht. |
| Abrechnungslauf | Eine Abrechnung für Objekt und Zeitraum über alle Versionen: Betriebskosten, Heizkosten oder kombiniert. | Der Zeitraum umfasst höchstens zwölf Monate, und je Objekt und Art überlappen Zeiträume nicht. Das Fristende wird aus Zeitraumende und Regelwerk berechnet (derzeit zwölf Monate) und zusammen mit dem Zugang je Mieter überwacht. |
| Abrechnungsversion | Ein festgeschriebener Stand der Abrechnung. | Je Lauf gibt es nur einen Entwurf. Ab der Freigabe sind alle Zahlen und Eingabewerte als Schnappschuss gespeichert und unveränderbar; eine Korrektur ist eine neue Version mit Verweis auf die alte. Ergibt eine Korrektur nach Fristablauf eine höhere Nachforderung, wird gewarnt. |
| Kostenposition | In die Version übernommene Kosten je Kostenart. | Beim Leistungsprinzip zählt der Anteil nach Tagen der Überschneidung von Leistungs- und Abrechnungszeitraum, beim Abflussprinzip das Zahlungsdatum im Zeitraum. Der abgegrenzte Betrag übersteigt den Quellbetrag nicht. Manuelle Positionen verlangen Begründung und Beleg. |
| Abrechnungsanteil | Ergebnis der Verteilung je Kostenposition und Nutzungsabschnitt. | Jede Einheit des Kreises ist an jedem Tag des Zeitraums genau einer Partei zugeordnet (Vertrag oder Leerstand); Leerstand und Eigennutzung tragen ihren Anteil selbst. Die Summe aller Anteile einer Kostenposition ist gleich deren abgegrenztem Betrag. Ein Mieterwechsel teilt taggenau oder nach Zwischenablesung. |
| Einzelabrechnung | Abrechnung für eine Partei mit Vorauszahlungen und Saldo. | Der Saldo ist die Summe der umgelegten Anteile minus die angerechneten Vorauszahlungen, die ausschließlich aus Posten der Vorauszahlungs-Forderungsarten mit Leistungsmonat im Zeitraum stammen. Das Dokument enthält Gesamtkosten, Schlüssel, Anteil, Vorauszahlungen und Saldo je Kostenart aus dem Schnappschuss. Die Frist gilt erst mit dokumentiertem Zugang als gewahrt. |
| Heizkostenabrechnung und Heizkostenanteil | Heiz- und Warmwasserkosten: Übernahme der Ergebnisse des Messdienstes oder eigene Rechnung. | Der Verbrauchsanteil liegt innerhalb der Grenzen des Regelwerks (derzeit 50 bis 70 Prozent), und die Summe der Anteile ist gleich den Gesamtkosten der Anlage. Bei Übernahme müssen die Einzelergebnisse die Gesamtkosten des Messdienstes ergeben, sonst gibt es keine Freigabe. Fehlende Pflichtangaben oder ein fehlender CO2-Ausweis erzeugen eine Warnung mit Hinweis auf das Kürzungsrecht. |
| CO2-Aufteilung | Aufteilung der CO2-Kosten zwischen Vermieter und Mieter je Gebäude. | Stufe und Vermieteranteil kommen aus der zum Abrechnungszeitraum gültigen Tabelle im Regelwerk, nie aus dem Code; bei Nichtwohngebäuden gilt die Halbteilung. Vermieter- plus Mieterbetrag ergeben die CO2-Kosten. Der Ausweis steht in jeder Einzelabrechnung mit Heizkosten. |

### `austausch` und `auswertung`

| Objekt | Zweck | Wichtigste Regeln |
| --- | --- | --- |
| Importlauf und Importzeile (`austausch`) | Import aus CSV mit Probelauf für Objekte, Einheiten, Personen, Verträge, Konditionen, Zähler, Ablesungen, Eröffnungsposten und Kautionen. | Ein Echtlauf ist nur nach fehlerfreiem Probelauf derselben Datei möglich und läuft als eine Transaktion: alles oder nichts. Wiederholte Importe aktualisieren über `import_referenz` (eindeutig je Mandant und Objektart). Salden kommen als Eröffnungsbuchung zum Stichtag, und jede importierte Änderung steht mit Quelle Import und Lauf im Protokoll. |
| Exportlauf (`austausch`) | Vollständiger Export in dokumentierten Formaten. | Ein Export verlangt eine erneute Anmeldung und wird protokolliert. Er enthält CSV je Tabelle, Dokumente, Hash-Manifest und eine versionierte Schemabeschreibung. Die Exportdatei wird nach Ablauf gelöscht. |
| Steuerzuordnung (`auswertung`) | Ordnet Forderungs- und Kostenarten den Kategorien der Anlage V je Veranlagungsjahr zu. | Je Jahr und Schlüssel gibt es genau eine Zuordnung. Die Auswertung zählt nur Zahlungsflüsse im Jahr, nie Kaution, Privatbewegungen oder Umbuchungen. Nicht zugeordnete Beträge erscheinen in einer eigenen Klärungsliste. |

## Vorbereitet für Stufe 2 und 3

Die Tabelle zeigt, was das Modell der Stufe 1 für spätere Stufen schon trägt und was bewusst nicht gebaut wird.

| Thema | Stufe | Schon im Modell | Bewusst nicht gebaut |
| --- | --- | --- | --- |
| Getrennte Buchungskreise je Eigentümer | 2 | Jede Finanzzeile trägt den Buchungskreis; Nummern, Periodensperre, Kontenplan und Bankkonten gelten je Kreis. Der aktive Kreis steht im Arbeitskontext. | Oberfläche für weitere Kreise. |
| SEPA-Lastschrift und Zahlungsläufe | 2 | Bankverbindung mit verschlüsselter IBAN und Suchwert, Posten mit Fälligkeit, Mandatsreferenz und Ende-zu-Ende-Kennung am Kontoumsatz. Eine Rücklastschrift ist ein Zahlungsstorno, das Posten wieder öffnet. | Mandat, Vorabankündigung, Zahlungslauf, Zahlungsdateien, Empfängerüberprüfung, direkter Bankzugang. |
| DATEV-Export | 2 | Journal mit lückenloser Nummer, Buchungs- und Belegdatum, Belegnummer, Leistungszeitraum und Belegverweis. Automatische Buchungen folgen dem Muster eine Zeile gegen mehrere Zeilen und sind damit in Buchungssätze zerlegbar. | Zuordnung zu den Kontenrahmen SKR 03 und SKR 04, Exportdatei. |
| Gewerbe mit Umsatzsteuer | 2 | Buchungen sind mehrzeilig und nehmen eine Steuerzeile auf; die Kondition gilt dann als Nettobetrag, der Posten als Zahlbetrag. Vertragsart Gewerbe, Kontofunktion Umsatzsteuer und ein leeres Feld für den Steuerschlüssel an der Buchungszeile sind reserviert, Fristregeln hängen an Regel-IDs. | Steuerrechnung mit Steuerschlüsseln, Voranmeldung, Dauerrechnung, Vorsteueraufteilung. |
| E-Rechnung | 2 | Stufe 1 archiviert das Original unverändert. | Auslesen und Prüfen. |
| Sondereigentum | 2 | Eigentumsverhältnis und Buchungskreisumfang arbeiten auf Einheitenebene. Der Umlageschlüssel Festanteil und die Bezugsgröße Miteigentumsanteil erlauben die Übernahme des Schlüssels der Gemeinschaft, deren Einzelabrechnung kann als Kostenbeleg einfließen. | Verwaltungsvertrag, Eigentümerabrechnung, Auszahlung. |
| Rollen und Rechte | 2 | Vier feste Rollen mit Rollenzuweisung und optionalem Objektbezug bestehen ab dem ersten Meilenstein. Der Sichtbereich eines Nutzers wird an einer einzigen Abfragestelle bestimmt. | Frei einstellbare Rollenmatrix, getrennte Zahlungsfreigabe, Vier-Augen-Prinzip. |
| Mandantenfähigkeit | 2 | `mandant_id` überall, Datenbankkontext gesetzt, Nummernkreise und Dateiablage je Mandant. | Mandantenverwaltung. |
| Mehrstufiges Mahnwesen, Verzugszinsen, Wiedervorlagen | 2 | Mahnung und Posten tragen eine Mahnstufe, der Posten eine Mahnsperre. Berechnete Termine stehen an ihrer Quelle (Kündigung, Indexprüfung, Abrechnungsfrist, Eichfrist) und können später eingesammelt werden. | Mahnlauf, Zinsrechnung, Wiedervorlagen. |
| Verbuchung der Abrechnung im Mieterkonto | 2 laut `Features.md` | Die Einzelabrechnung hat einen optionalen Verweis auf einen Posten, die Kondition kennt den Änderungsgrund Anpassung nach Abrechnung. | Der Fachplan empfiehlt, die Verbuchung schon mit Stufe 1 zu liefern, weil der Aufwand klein sei (Schätzung). Das ist nicht entschieden. |
| Archiv, Prüferexport, Übergabepaket | 2 | Dokumentart mit Aufbewahrungsklasse und Frist, Exportlauf mit Art und Umfang. | Objektpaket, Prüferexport, Texterkennung. |
| WEG-Verwaltung | 3 | Ein Hausgeldkonto ist ein Personenkonto mit eigener Verknüpfung zu Einheit und Eigentümer; der Sollstellungsdienst arbeitet auf neutralen Sollzeilen, die später der Wirtschaftsplan liefert. Reserviert sind die Forderungsarten Hausgeld, Rücklage und Sonderumlage und die Kontofunktion Rücklage. Schuldner ist, wer bei Fälligkeit Eigentümer ist; dafür trägt das Eigentumsverhältnis das Grundbuchdatum. | Sämtliche WEG-Objekte: Gemeinschaft, Hausgeldkonto, Wirtschaftsplan, Beschluss, Jahresabrechnung. |

Ebenfalls bewusst nicht in Stufe 1 gebaut werden: Portal, Vorgangs- und Fristenverwaltung, Mieterhöhung nach §§ 558 und 559 des Bürgerlichen Gesetzbuchs (BGB), Mietpreisbremse, Gebietskulissen als gepflegte Daten, Vorwegabzug, Darlehen, eine Abschreibungsrechnung, mehrere Währungen und freie Auswertungen. Zwei Dinge kommen nach den Dokumenten 05 und 06 doch in Stufe 1 und brauchen noch ein Fachobjekt: die Abschreibung als von Hand gepflegter Jahresbetrag je Objekt (M12) und Gradtagszahlen als Zeitreihe im Regelwerk für den Nutzerwechsel in der eigenen Heizkostenberechnung (M16).

## Fachliche Lücken und offene Punkte

Die Tabelle nennt je Funktion aus `Features.md`, was das Modell der Stufe 1 nicht abdeckt.

| Funktion | Lücke |
| --- | --- |
| Bankanbindung und Umsatzabruf | Abgedeckt ist nur der Dateiimport. Der Abruf über die Bankschnittstellen FinTS, EBICS oder PSD2 aus der Funktionsbeschreibung fehlt bis Stufe 2. |
| Heizkostenabrechnung | Die eigene Berechnung (Trennung von Heizung und Warmwasser, Bewertungsfaktoren von Heizkostenverteilern, Ersatzverteilung) ist nur als zweiter Schritt skizziert und fachlich nicht durchgerechnet. |
| Pflichtangaben nach § 6a der Heizkostenverordnung | Felder sind vorgesehen, die Datenquellen für witterungsbereinigten Vorjahresvergleich und Vergleichsnutzer sind nicht modelliert. In Stufe 1 gibt es nur Handeingabe oder Übernahme vom Messdienst. |
| CO2-Kostenaufteilung | Stufenmodell und Halbteilung sind abgedeckt. Sonderfälle (Fernwärme, selbstversorgende Mieter mit Erstattung, Kürzung des Vermieteranteils bei öffentlich-rechtlichen Beschränkungen) gibt es nur als Kennzeichen. Der zweite Rechenweg ab 2028 ist nicht gebaut und nur aus Sekundärquellen belegt. |
| Anlage-V-Auswertung | Abgedeckt sind zahlungsbasierte Einnahmen und Werbungskosten je Objekt. Die Abschreibung geht nur als von Hand gepflegter Jahresbetrag je Objekt ein. Nicht abgedeckt sind eine Abschreibungsrechnung, die Verteilung größerer Erhaltungsaufwendungen, verbilligte Vermietung, Eigennutzungsanteile, Aufteilung auf mehrere Eigentümer und Einkünfte aus Untervermietung. Wer die Zuordnung zu den Formularzeilen je Veranlagungsjahr pflegt, ist offen. |
| Standardberichte und Eigentümer-Reporting | Listen und Journal sind ableitbar, Berichte an fremde Eigentümer setzen Stufe 2 voraus. Eine Excel-Ausgabe ist nicht vorgesehen, nur PDF und CSV. |
| Mietvertrag aus Vorlagen erstellen | Die Mechanik ist modelliert, die rechtlich geprüften Vertragstexte sind es nicht (Inhalt, Pflege bei Rechtsänderungen, Haftung). Die Anlagen Mietpreisbremse-Auskunft und SEPA-Mandat wären zunächst nur statische Beilagen. |
| Untermietvertrag erstellen | Die an den Hauptvermieter gezahlte Miete wird nicht als Verbindlichkeit geführt. Die Weitergabe von Betriebskosten aus der Abrechnung des Hauptvermieters ist nur über einen Kostenbeleg lösbar und fachlich nicht geprüft. Die Erlaubnis des Hauptvermieters ist nur als Dokument ablegbar. |
| Garagen- und Stellplatzvertrag erstellen | Das Umsatzsteuer-Kennzeichen kommt erst in Stufe 2, obwohl die Vermietung an Dritte laut Fachplan grundsätzlich steuerpflichtig ist, wenn der Vermieter kein Kleinunternehmer ist. Stufe 1 kann keine Steuer ausweisen und braucht mindestens einen Warnhinweis. |
| Kündigungserfassung mit Fristberechnung | Abgedeckt sind die Standardfristen für Wohnraum, das möblierte Zimmer in der eigenen Wohnung und den eigenständigen Stellplatz. Sonderkündigungsrechte, Kündigungsverzicht, Zeitmietvertrag, Widerspruch und stillschweigende Verlängerung gibt es nur über ein abweichendes Enddatum mit Begründung. |
| Indexmiete | Modelliert ist Handeingabe oder Dateiimport der Indexstände; ein automatischer Abruf wäre eine ausgehende Verbindung und steht im Zielkonflikt mit der Datensparsamkeit. Die rechtliche Behandlung der Umstellung des Basisjahres in Altverträgen ist offen. Die Dämpfungsregel der Reform ist nur als Entwurfsparameter vorgesehen. |
| Kautionsverwaltung | Zinsen werden nur manuell gebucht, es gibt keine Zinsberechnung und keine Behandlung der Kapitalertragsteuer. Das Buchungsschema ist nicht abgenommen. |
| Automatischer Zahlungsabgleich | Das Lernen von Regeln bedeutet das Anlegen einer Regel aus einer bestätigten Zuordnung, kein statistisches Verfahren. Abweichende Zahler wie das Jobcenter sind nur über Regeln abbildbar. |
| Mahnung aus dem Mieterkonto | Es gibt keine Verzugszinsen. Zulässigkeit und Höhe von Mahngebühren sind nicht geregelt. |
| Eingangsrechnungsbuch mit Umlagezuordnung | E-Rechnungen werden nur archiviert, nicht gelesen oder geprüft, obwohl die Empfangspflicht laut Fachplan seit 2025 alle Vermieter trifft. Der Ausweis nach § 35a des Einkommensteuergesetzes fehlt. |
| Buchführungsart je Buchungskreis | In Stufe 1 gibt es nur einen Kreis, die Funktion beschränkt sich auf dessen Modus. Freie Buchungen im Modus „doppelt“ sind nur als einfache Maske vorgesehen. |
| Periodengerechte Abgrenzung | Das Abflussprinzip braucht das Zahlungsdatum der Rechnung; ist die Zahlung nicht zugeordnet, fehlt es. Eine Rückfallregel ist nicht festgelegt. |
| Taggenaue Abrechnung bei Mieterwechsel | Die Tageszählmethode (tatsächliche Tage oder 30-Tage-Monat) und das Vorgehen ohne Zwischenablesung sind nicht entschieden. |
| Abrechnungsdokument mit Mindestangaben | Die Daten liegen im Schnappschuss vor. Der Aufbau des Dokuments ist nicht entworfen und braucht eine rechtliche Durchsicht. |
| Versand mit Zugangsdokumentation | Modelliert ist das Festhalten von Versand und Zugang. Ob die Software in Stufe 1 selbst E-Mails versendet oder nur Druckdateien erzeugt, ist offen. |
| Dokumentenablage, Vorlagen, Kontaktverwaltung | Hochladen geht nur über den Browser, Eingang per E-Mail und Foto aus einer App fehlen. Ein freier Layout-Editor und die Gestaltung des Briefkopfs sind nicht geplant. Die Kommunikationshistorie besteht nur aus ausgehenden Schreiben, Interessenten gibt es erst mit dem Vermietungsprozess. |
| Hierarchische Objektstruktur | Ausstattung und Zustand sind nur einfache Merkmale, ein Merkmalskatalog fehlt. |
| Löschkonzept mit Fristen und Sperrung | Die Mechanik ist modelliert. Die konkreten Fristen für Mieterstammdaten nach Vertragsende, Bankumsätze und Zählerstände sind nicht festgelegt. |
| Import und Export | Der Import liest nur CSV, keine Excel-Dateien, und Buchungen nur als Eröffnungssalden und offene Posten. Ob das Änderungsprotokoll zum Export gehört und ob ein Rückimport zugesichert wird, ist offen. Vollständig verlustfrei sind nur Sicherung und Wiederherstellung. |

Drei Stellen des Fachplans widersprechen der Schichtenrichtung und sind vor dem Bau zu klären. Die Rollenzuweisung in `nutzer` (Schicht 2, hängt nur an `kern`) trägt einen optionalen Objektbezug, das Objekt liegt aber in `objekte` (Schicht 3) und entsteht erst in M5, während die Rollenzuweisung schon in M1 gebaut wird. Die Sperrung in `datenschutz` zeigt auf Person, Vertrag oder Dokument, obwohl die Plattformschicht unter den Fachapps liegt. Die Rechnungsposition in `rechnungen` verweist optional auf den Abrechnungskreis, der in der später stehenden App `abrechnung` liegt.

Die folgenden Fragen an den Auftraggeber stammen aus dem Fachplan; die Sammlung aller Klärungen steht in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md).

| Frage | Stand im Modell oder Vorschlag |
| --- | --- |
| Tragen Apps, Modelle und Felder deutsche Fachbegriffe in ASCII-Schreibweise oder englische? | Vorschlag: deutsch. |
| Reicht in Stufe 1 ein einziger Buchungskreis je Installation, oder soll schon Stufe 1 für fremde Eigentümer verwalten können? | Das Modell legt einen Kreis an. |
| Genügt bei den Heizkosten zunächst die Übernahme der Ergebnisse des Messdienstes? | Vorschlag: ja, die eigene Berechnung folgt als zweiter Schritt. |
| Wer liefert und pflegt rechtlich geprüfte Vertragstexte (eigener Anwalt, lizenzierte Formulare, nur leere Gerüste)? | Kein Vorschlag. |
| Sollen Privatvermieter den Kontenplan nie sehen, und soll sich die Vorlage an SKR 03 oder SKR 04 anlehnen? | Vorschlag: nie sichtbar. Die Anlehnung ist offen. |
| Werden anteilige Mieten und Zeitanteile nach tatsächlichen Kalendertagen oder mit 30-Tage-Monat gerechnet? | Vorschlag: Kalendertage. |
| Zählen in der Abrechnung die tatsächlich gezahlten Vorauszahlungen oder die Sollbeträge? | Vorschlag: gezahlte Beträge. |
| Soll das Abrechnungsergebnis schon in Stufe 1 ins Mieterkonto gebucht werden? | Vorschlag: ja. |
| Welche Löschfristen gelten für Mieterstammdaten nach Vertragsende, Bankumsätze und Zählerstände, und wer bestätigt Löschläufe? | Kein Vorschlag. |
| Soll bei Untermiete die an den Hauptvermieter zu zahlende Miete als Verbindlichkeit geführt werden? | Das Modell führt den Hauptmietvertrag nur als Stammdatum. |
| Versendet die Software in Stufe 1 selbst E-Mails, oder erzeugt sie nur Druckdateien und dokumentiert den Versand? | Kein Vorschlag. |
| Darf Stufe 1 bei der Stellplatzvermietung an Dritte von Kleinunternehmern ausgehen und nur warnen? | Kein Vorschlag. |
| Werden Indexstände von Hand oder per Datei eingespielt, oder trotz ausgehender Verbindung automatisch abgerufen? | Vorschlag: Handeingabe oder Dateiimport. |
| Ist das Geschäftsjahr immer das Kalenderjahr, und gibt es ausschließlich Euro? | Das Modell kennt nur Euro und führt den Beginn des Geschäftsjahres je Buchungskreis. |
| Wer nimmt Buchungsschema, Kautionsbehandlung und Anlage-V-Zuordnung ab, und wer die Fristen- und Verrechnungsregeln? | Vorgesehen sind ein Steuerberater und ein Mietrechtler. |

## Vorab-Tests, Risiken und Baureihenfolge

Vor Baubeginn werden die riskantesten Annahmen des Modells geprüft; die Punkte 4 und 5 gehören zu Vorab-Test 12 (Fachdaten) und laufen begleitend, Kontoauszüge vor M10 und Messdienst-Abrechnungen vor M15. Die vollständige Liste steht in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md).

1. Prototyp des Buchhaltungskerns zusammen mit Protokoll-Trigger und Rollentrennung: Summenprüfung, Nur-Anfügen, lückenlose Nummern bei gleichzeitigen Zugriffen und Laufzeit eines Sollstellungslaufs für 300 Einheiten auf der Zielhardware mit dem geplanten Minimum von 2 GB RAM.
2. Ausschluss-Constraints mit zwei Datumsspalten und einschließendem Ende in Django-Migrationen, samt der Frage, ob `migrate` die Erweiterung `btree_gist` anlegen kann oder `db-pflege` das übernimmt.
3. Row-Level-Security mit dem Datenbankkontext; das Ergebnis entscheidet, ob sie sofort eingeschaltet wird.
4. Echte Kontoauszugsdateien für Felder und Dublettenschlüssel, vor allem für das Vorhandensein der Bankreferenz.
5. Zwei bis drei echte Abrechnungen von Messdiensten als Vorlage für die Übernahme.
6. Fachliche Abnahme von Kontenplan, Kautionsschema und Anlage-V-Zuordnung durch einen Steuerberater sowie der Fristen- und Verrechnungsregeln durch einen Mietrechtler.

| Risiko | Gegenmaßnahme |
| --- | --- |
| Der Umfang von Stufe 1 ist für eine Person sehr groß. | Vertikale Scheiben mit benutzbarem Zwischenstand, Heizkosten zuerst nur als Übernahme, nicht Gebautes schriftlich festhalten. |
| Die doppelte Buchführung überfordert Privatvermieter, oder das automatische Buchungsschema ist steuerlich falsch (Vorauszahlungen, Kaution, Privatbewegungen). | Modus „einfach“ ohne sichtbare Konten, Abnahme durch einen Steuerberater vor Baubeginn, Beispielfälle als feste Testdaten. |
| Lückenlose Journalnummern, die Sperre der Protokollkette und Massenläufe bremsen sich gegenseitig, vor allem auf kleiner Hardware. | Läufe im Worker mit kleinen Transaktionen je Vertrag. Für Nur-Anfügen-Tabellen wie das Journal empfiehlt der Fachplan, nur Verweis und Prüfwert zu protokollieren. Gemessen wird vor Baubeginn. |
| Vertragsvorlagen ohne rechtliche Prüfung erzeugen fehlerhafte Verträge und veralten bei Rechtsänderungen. | Vorlagen versioniert mit Rechtsstand, mitgelieferte Texte nur nach anwaltlicher Prüfung, sonst leere Gerüste, dazu ein deutlicher Hinweis im Produkt. |
| Rechtsregeln sind falsch oder ändern sich in der Logik (Fristenberechnung, Tilgungsreihenfolge, Werktagsdefinition, Rechenweg der CO2-Aufteilung). | Regeln als reine Funktionen mit Regel-ID und Gültigkeit, Parameter im Regelwerk, Testfälle aus Gesetzesbeispielen und Urteilen. Jede Regel wird vor der Umsetzung am amtlichen Wortlaut und durch einen Mietrechtler geprüft. |
| Gültigkeitszeilen, Protokoll und Schnappschüsse werden vermischt und erzeugen rückwirkend andere Ergebnisse. | Feste Zuständigkeit je Mechanismus, getrennte Aktionen in der Oberfläche, Sperre der Korrektur in der Zeile nach Verwendung in einer freigegebenen Abrechnung, Konsistenzlauf. |
| Personenbezogene Daten stehen in unveränderbaren Tabellen (Buchungstext, Verwendungszweck und Name im Kontoumsatz, Protokollinhalt) und kollidieren mit Löschpflichten. | Buchungstexte ohne Namen erzeugen, Felder im Register einstufen, Schwärzen nach Fristablauf über eine eigene Funktion mit Fristprüfung und Löschprotokoll. |
| Überschneidungsregeln über die Einheitenhierarchie und über Überlassungsebenen lassen sich nicht vollständig in der Datenbank ausdrücken. | Hierarchie auf zwei Ebenen begrenzen, Prüfung im Dienst mit Sperre auf der Einheit, zusätzlich im täglichen Konsistenzlauf. |
| Die Mandantentrennung bleibt mit nur einem Mandanten ungetestet. | Automatische Tests mit zwei Mandanten von Anfang an, Test über alle Fremdschlüssel, eindeutige Schlüssel immer mit Mandant. |
| Das eigene Hauptbuch enthält Fehler, die eine Bibliothek vermieden hätte. | Kern klein halten (fünf Tabellen), Regeln in der Datenbank erzwingen, Eigenschaftstests, Prototyp vor Baubeginn. |
| Die Formate der Messdienste sind uneinheitlich, die eigene Heizkostenberechnung ist fachlich anspruchsvoll. | Zuerst nur Übernahme mit Summenprüfung, eigene Berechnung erst nach fachlicher Durchsicht. |
| Django 6.2 ist die letzte LTS-Version, danach folgen Jahresversionen ab 2028.0 [6]. | Das Modell nutzt nur seit Jahren stabile Datenbankfunktionen: Ausschluss-Constraints, aufgeschobene Trigger, `NUMERIC`. |

Der Fachplan schlägt vertikale Scheiben vor, die jeweils für sich benutzbar sind. Verworfen wurde der schichtweise Bau (erst alle Modelle, dann alle Masken), weil Rückmeldungen dann spät kommen. Die verbindliche Einteilung steht in [06 Meilensteine](06-meilensteine.md).

1. Stammdaten, Verträge, Vorlagen und Vertragserstellung.
2. Sollstellung, manuelle Zahlung, Mieterkonto und Mahnung.
3. Bankimport und Abgleich.
4. Kostenbelege und Betriebskostenabrechnung.
5. Heizkosten und CO2-Aufteilung.
6. Anlage V und Berichte.
7. Import, Export und Löschläufe.

## Grenzen und nicht Geprüftes

- Es wurde kein Code geschrieben oder ausgeführt und nichts gemessen. Alle Aussagen zu Machbarkeit und Aufwand sind Einschätzungen.
- Keine Rechtsaussage wurde am Gesetzestext geprüft. Ohne Beleg aus eigenem Wissen des Fachplans stammen die Tilgungsreihenfolge nach §§ 366, 367 BGB samt Rechtsprechung zur Reihenfolge Vorauszahlung vor Nettomiete, die unterschiedliche Behandlung des Samstags bei Fälligkeit und Kündigungsfrist, der Ausschluss von Staffel- und Indexmiete im selben Zeitraum und die Einordnung von Untermieteinkünften in der Anlage V.
- Nicht geprüft sind der Aufbau der Anlage V für 2026, die genaue Stufentabelle und die Sonderfälle des CO2-Kostenaufteilungsgesetzes sowie die Formel zur Trennung von Heizung und Warmwasser in der Heizkostenverordnung.
- `Research.md` wurde für den Fachplan nur in den Kategorien 1, 2, 4, 5, 6, 7 (Auszug), 8, 10, 14, 15 und 16 sowie zu Rechtsrahmen, Kernumfang und Grenzen gelesen. Die Kategorien 3, 9, 11 bis 13 und 17 und der Marktteil fehlen.
- Ob Django-Ticket 36627 in eine Version eingeflossen ist, blieb offen [4]. Nicht ausprobiert sind `ExclusionConstraint` mit zwei Datumsspalten und einschließendem Ende, die Erweiterung `btree_gist` ohne Superuser-Recht und aufgeschobene Constraint-Trigger zusammen mit dem Protokoll-Trigger.
- Unbelegt ist, dass Django keine Beziehungen auf zusammengesetzte Primärschlüssel kennt. Beim Paket `import-linter` sind Version und Tauglichkeit mit Python 3.14 nicht geprüft.
- `django-hordak` und `django-ledger` wurden nur über Suchtreffer beurteilt, nicht am Quelltext [2] [3].
- Die Umstellung des Verbraucherpreisindex auf das Basisjahr 2025 stammt aus der Zusammenfassung von Suchtreffern, nicht aus dem Volltext [7].
- Nicht geprüft sind echte Kontoauszugsdateien, Abrechnungsformate von Messdiensten und die DATEV-Nummernbereiche für Personenkonten.
- Die Verträglichkeit des Modells mit PostgreSQL 19 ist nicht geprüft; vorausgesetzt werden nur seit Langem vorhandene Datenbankfunktionen.
- Mengengerüst und Speicherbedarf (Zeilen je Jahr, Größe des Protokolls) wurden nicht geschätzt.
- Unter dem Vorbehalt der Zustimmung des Auftraggebers stehen das Minimum von 2 GB RAM, die Auslieferung nur über Docker Compose und die Passwortspeicherung mit Argon2id, die in [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md) beschrieben ist.

## Quellen

1. [Django-Dokumentation: Datenbanktransaktionen][1]
2. [django-hordak: Dokumentation][2]
3. [django-ledger: Projektübersicht bei Trendshift][3]
4. [Django-Ticket 36627 zu temporalen Schlüsseln aus PostgreSQL 18][4]
5. [Django 6.1: Versionshinweise][5]
6. [Django-Weblog vom 10.08.2026: jährlicher Veröffentlichungsrhythmus][6]
7. [Amt für Statistik Berlin-Brandenburg: Revision der Verbraucherpreise erklärt][7]

[1]: https://docs.djangoproject.com/en/stable/topics/db/transactions/
[2]: https://django-hordak.readthedocs.io/
[3]: https://trendshift.io/repositories/180802
[4]: https://code.djangoproject.com/ticket/36627
[5]: https://docs.djangoproject.com/en/6.1/releases/6.1/
[6]: https://djangoproject.com/weblog/2026/aug/10/annual-release-cycle
[7]: https://www.statistik-berlin-brandenburg.de/news/2026/verbraucherpreise-revision-erklaert
