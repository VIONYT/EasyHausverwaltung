# Umsetzungsplan

Stand: 22.12.2026 · Status: Planung. Es wird noch nichts programmiert.

## Worum es geht

Geplant ist eine Web-App für Haus- und Mietverwaltung in Deutschland, die der Betreiber auf einem eigenen Gerät laufen lässt. Sie wird mit Django auf PostgreSQL gebaut; die Begründung steht in [Stack.md](Stack.md). Dieser Plan beschreibt, wie Stufe 1 aus [Features.md](Features.md) und die Vorgaben für Plattform und Sicherheit umgesetzt werden sollen. Stufe 2 und 3 sind nur so weit geplant, dass keine Sackgassen entstehen.

Der Plan ist das Ergebnis einer Planungsrunde mit fünf Fachplanern und einem Planer für die Reihenfolge. Gebaut, ausgeführt oder gemessen wurde nichts.

## Aufbau des Plans

| Dokument | Inhalt |
|---|---|
| [01 Architektur und Datenmodell](plan/01-architektur-und-datenmodell.md) | Aufteilung der App in 20 Teile, die rund 70 Fachobjekte mit ihren Regeln, die Grundsatzentscheidungen |
| [02 Änderungshistorie und Revisionssicherheit](plan/02-aenderungshistorie-und-revisionssicherheit.md) | Wie jede Änderung erfasst wird, Prüfkette, Rollentrennung, Löschung nach Fristablauf, Grenzen |
| [03 Anmeldung, Rechte und Kryptografie](plan/03-anmeldung-rechte-kryptografie.md) | Passwortspeicherung, zweiter Faktor, Sitzungen, Rollen, Verschlüsselung, Schlüsselverwaltung |
| [04 Betrieb, Backup und Wiederherstellung](plan/04-betrieb-backup-wiederherstellung.md) | Auslieferung, Ressourcen, Einrichtung, Backup, Wiederherstellung, Updates, Betreiberpflichten |
| [05 Fachbausteine und Dateiformate](plan/05-fachbausteine-und-dateiformate.md) | Bankdateien, Zahlungsabgleich, PDF, Vorlagen, Vertragstexte, Regelwerk für Rechtsparameter |
| [06 Meilensteine](plan/06-meilensteine.md) | Phase 0, die 17 Meilensteine mit Abnahmekriterien, Teststrategie, Fertig-Definition |
| [07 Vorab-Klärungen und Risiken](plan/07-vorab-klaerungen-und-risiken.md) | 20 Entscheidungen für dich, Aufträge an Fachleute, 12 Vorab-Tests, Risiken |

## Die wichtigsten Festlegungen

### Technik

- **Versionen:** Entwicklung auf Django 6.1 und Python 3.14, Version 1.0 erscheint auf Django 6.2 LTS, das für April 2027 erwartet wird. PostgreSQL 18, Version 19 wird mitgetestet.
- **Dienste:** Datenbank, Web-Dienst und Hintergrunddienst laufen dauerhaft, dazu wahlweise Caddy für das Zertifikat. Migrationen laufen als getrennter Einmal-Lauf mit eigener Datenbankrolle.
- **Auslieferung:** in Version 1.0 nur über Docker Compose. Geplantes Minimum sind 2 GB RAM, empfohlen 4 GB. Verbindlich wird das erst nach einer Messung.

### Fachmodell

- **Ein Journal in doppelter Buchführung von Anfang an.** Die einfache Einnahmen-Ausgaben-Sicht für Privatvermieter, die Anlage V und später die WEG-Abrechnung werden aus denselben Buchungen abgeleitet. Privatvermieter sehen den Kontenplan nie.
- **Das Mieterkonto ist ein Personenkonto in der Buchhaltung**, kein eigener Datenbestand. Der Buchhaltungskern kennt keine Mietverträge und trägt deshalb später auch Eigentümer- und Hausgeldkonten.
- **Buchungen sind ab dem Speichern unveränderbar.** Korrigiert wird per Storno. Davor liegt eine frei bearbeitbare Vorerfassung.
- **Ein Vertragsmodell für alle Vertragsarten:** Wohnraum, Untermiete mit Bezug zum Hauptmietvertrag, Garage und Stellplatz als eigener Vertrag oder als Bestandteil des Wohnungsmietvertrags.
- **Rechtsparameter als Daten mit Gültigkeitszeitraum**, nicht im Programmcode: Fristen, Kappungsgrenzen, Zinssätze, CO2-Stufen, Indexwerte.
- **Der Mandant steht ab der ersten Datenbankversion in allen Fachtabellen, der Buchungskreis in allen Finanztabellen**, auch wenn Stufe 1 je genau einen anlegt.

### Sicherheit

- **Passwörter:** Argon2id mit eigenem Salt je Passwort und einem geheimen Zusatzschlüssel außerhalb der Datenbank. Deine Zustimmung dazu steht noch aus.
- **Zweiter Faktor für alle internen Nutzer Pflicht**, mit Passkeys als empfohlenem Verfahren und Einmalcodes als Rückfall.
- **Änderungshistorie in der Datenbank selbst:** Auslöser schreiben jede Änderung in ein Journal, das das Programm lesen, aber nicht ändern kann. Ohne Kontext, also ohne die Angabe, wer handelt (angemeldeter Nutzer, benannter Systemauftrag des Hintergrunddienstes oder der Akteur „Anmeldung“), bricht jeder Schreibvorgang des Programms ab; Migrationen unter der Eigentümerrolle sind erlaubt und werden gekennzeichnet. Das ist ein Eigenbau, weil keine der vier geprüften Bibliotheken genügt.
- **Prüfkette mit signierten Prüfpunkten**, die das Gerät verlassen. Ein Prüfprogramm auf einem zweiten Gerät erkennt nachträgliche Änderungen.
- **Zugesagt wird Erkennung, nicht Verhinderung.** Wer vollen Zugriff auf den Server hat, kann die Historie fälschen; das fällt nur auf, wenn Prüfpunkte vorher ausgelagert wurden.

### Betrieb

- **Einrichtung über einen Befehl**, der alle Schlüssel erzeugt und ein verschlüsseltes Schlüsselpaket samt Notfallblatt ausgibt. Ohne dieses Paket sind nach einem Geräteverlust Backups und verschlüsselte Felder verloren.
- **Backup verschlüsselt an zwei Ziele.** Das zweite ist ein Gerät, das nur neue Daten annimmt.
- **Monatlicher automatischer Wiederherstellungstest**, Wiederherstellung auf einem leeren Gerät mit einem Befehl.
- **Der Wechsel der PostgreSQL-Hauptversion** ist ein geführter Befehl und gehört zum Lieferumfang.

## Reihenfolge

Vor dem ersten Meilenstein liegt eine Phase 0 ohne Programmierung: deine Entscheidungen, Aufträge an Fachleute, Testmaterial und Vorab-Tests. Danach folgen 17 Meilensteine in fester Reihenfolge. Der Plan nennt keine Kalenderdaten und keinen Aufwand in Tagen; die Größen sind relative Schätzungen.

Die ersten vier Meilensteine bauen die Plattform. Das ist nach Schätzung grob ein Drittel des Gesamtumfangs und folgt aus deinen Vorgaben, denn Rollentrennung und Änderungshistorie lassen sich nachträglich nicht sauber einziehen.

| Nr. | Meilenstein | Größe | Funktionen aus `Features.md` |
|---|---|---|---|
| M1 | Grundgerüst, Rollentrennung und Anmeldung | groß | Passwortspeicherung mit eigenem Salt je Nutzer; Zwei-Faktor-Anmeldung |
| M2 | Änderungshistorie | sehr groß | Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar |
| M3 | Prüfpunkte, Prüfung vom zweiten Gerät, Dokumentenarchiv | groß | Revisionssichere Speicherung |
| M4 | Backup, Wiederherstellung und Einrichtungsassistent | groß | Revisionssichere Backups mit Wiederherstellung |
| M5 | Stammdaten und Akten | groß | Hierarchische Objektstruktur; Stellplätze und Garagen als eigene Einheiten; Flächenverwaltung mit Flächenarten und Historie; Zentrale Kontaktverwaltung mit Rollen; Zählerverwaltung mit Ablesehistorie; Strukturierte Dokumentenablage |
| M6 | Vertragsakte | mittel | Mietvertragsakte mit Konditionshistorie; Staffelmiete |
| M7 | Vorlagen, PDF und Vertragserstellung | sehr groß | Vorlagen und Serienbriefe; Mietvertrag aus Vorlagen erstellen; Untermietvertrag erstellen; Garagen- und Stellplatzvertrag erstellen; Kündigungserfassung mit Fristberechnung; Indexmiete |
| M8 | Buchhaltungskern, Sollstellung und Mieterkonto | sehr groß | Buchführungsart je Buchungskreis; Automatische Sollstellung; Mieterkonto mit Verrechnungslogik; Offene-Posten-Verwaltung |
| M9 | Kaution und Mahnung | mittel | Kautionsverwaltung; Mahnung aus dem Mieterkonto |
| M10 | Kontoauszug-Import und Zahlungsabgleich | groß | Bankanbindung und Umsatzabruf; Automatischer Zahlungsabgleich |
| M11 | Datenübernahme, Vollexport und Löschkonzept | groß | Import von Stammdaten und Buchungen; Vollständiger Export und Anbieterwechsel; Löschkonzept mit Fristen und Sperrung |
| M12 | Kostenbelege, Anlage V und Berichte | groß | Eingangsrechnungsbuch mit Umlagezuordnung; Kostenartenkatalog nach § 2 BetrKV; Anlage-V-Auswertung je Objekt; Standardberichte und Eigentümer-Reporting |
| M13 | Betriebskostenabrechnung: Rechenkern | groß | Umlagevereinbarung je Mietvertrag; Konfigurierbare Umlageschlüssel; Periodengerechte Abgrenzung; Taggenaue Abrechnung bei Mieterwechsel; Leerstand als eigene Abrechnungspartei |
| M14 | Abrechnung freigeben, Dokument, Frist und Versand | mittel | Abrechnungsdokument mit Mindestangaben; Überwachung der Abrechnungsfrist; Versand mit Zugangsdokumentation |
| M15 | Heizkosten: Übernahme vom Messdienst, § 6a und CO2 | mittel | Pflichtangaben nach § 6a HeizkostenV; CO2-Kostenaufteilung |
| M16 | Eigene Heizkostenberechnung | groß | Heizkostenabrechnung |
| M17 | Auslieferung 1.0 | groß | Self-Hosted-Betrieb mit geringem Ressourcenbedarf |

Alle 46 Funktionen aus Stufe 1 und den Plattformvorgaben sind genau einem Meilenstein zugeordnet. Drei Zwischenstände werden eigens abgenommen: die Plattform-Abnahme nach M4 (mit Testdaten, noch ohne Fachfunktionen), ein Pilotstand mit echten Daten für die Mietenbuchhaltung nach M11 und einer für die Betriebskostenabrechnung nach M14.

Bei mehreren Funktionen schneidet der Plan Stufe 1 enger, als der Name in `Features.md` vermuten lässt:

- **Bankanbindung:** nur Import von Kontoauszügen als Datei, kein direkter Abruf bei der Bank.
- **Versand:** nur Druck und Brief.
- **Berichte:** als PDF und CSV, kein Excel-Format.
- **Import:** nur aus CSV.
- **Vertragserstellung:** ohne Gewerbe- und Zeitmietverträge.

Der Plan schlägt vor, solche Funktionen nach der Abnahme als fertig zu kennzeichnen und den Rest als eigene, noch nicht begonnene Zeile abzuspalten. Das ist Entscheidung 5 in Dokument 07.

## Was vor dem ersten Meilenstein gebraucht wird

### Deine Entscheidungen

Dokument 07 nennt 20 Entscheidungen, jeweils mit Empfehlung und der Folge, wenn anders entschieden wird. Dreizehn davon müssen vor M1 fallen (Nr. 1 bis 13). Sieben sind sofort nötig, weil Aufträge an Dritte und die Vorab-Tests daran hängen:

1. **Passwortverfahren:** Ist Argon2id mit Salt und Pepper als Umsetzung der Vorgabe „Post-Quantum-Hashes“ in Ordnung?
2. **Zusage zur Revisionssicherheit:** „manipulationserkennende, nur anfügbare Historie; unterstützt GoBD-konformen Betrieb“ statt „unveränderbar“ oder „zertifiziert“?
3. **Lizenz und Verteilweg:** Wird die App quelloffen veröffentlicht, und unter welcher Lizenz?
4. **Budget für Fachleute:** Kanzlei, Steuerberatung, Datenschutzberatung.
5. **Statusregel für `Features.md`:** Darf eine Funktion als fertig gelten, wenn der Umfang von Stufe 1 abgenommen ist und der Rest abgespalten wird?
6. **Pilotumfeld:** Wer ist der erste Nutzer, mit welchen Banken und Messdiensten?
7. **Mindesthardware:** Sind 2 GB RAM und Docker Compose als einziger Weg in Version 1.0 in Ordnung?

### Fachleute

- **Fachkanzlei für Mietrecht:** Texte für Wohnraummietvertrag, Untermietvertrag sowie Garagen- und Stellplatzvertrag, mit dem Recht, sie in der App weiterzugeben. Ohne diese Texte bleibt die Vertragserstellung ein technisches Gerüst. Die Kanzlei hat die längste Vorlaufzeit.
- **Steuerberatung:** Kontenplan, Buchungsschema, Zuordnung zur Anlage V.
- **Datenschutzberatung:** Aufbewahrungsfristen, Löschkonzept, Historie je Nutzer bei Betreibern mit Beschäftigten.

### Vorab-Tests

Zwölf Vorab-Tests prüfen die Annahmen des Plans mit Wegwerf-Prototypen, deren Code nicht ins Produkt übernommen wird. Drei bestimmen die Architektur: der Kern der Änderungshistorie, der Nutzerbezug innerhalb der Datenbanktransaktion und die Ressourcenmessung auf zwei Referenzgeräten. Elf müssen vor dem ersten Meilenstein bestanden sein; der zwölfte prüft Fachdaten wie Kontoauszüge und Messdienst-Abrechnungen und läuft begleitend, weil er an Material Dritter hängt. Sie stehen in Dokument 07.

## Die größten Risiken

- **Umfang.** Stufe 1 ist für eine Person sehr groß. Allein die Plattform macht grob ein Drittel aus.
- **Vertragstexte.** Es gibt keine frei weiterverteilbare, belastbare Quelle. Ohne Kanzlei keine fertige Vertragserstellung.
- **Der Kern der Änderungshistorie** ist ein sicherheitskritischer Eigenbau. Seine Sperre lässt Schreibvorgänge nacheinander laufen; wie stark das Massenläufe bremst, ist ungemessen.
- **Betreiber ohne externes Backup-Ziel.** Dann schützt die Prüfkette nicht gegen jemanden mit vollem Serverzugriff.

## Grenzen dieses Plans

- Nichts wurde gebaut, ausgeführt oder gemessen. Alle Angaben zu Arbeitsspeicher, Laufzeit und Umfang sind Schätzungen.
- Rechtsregeln stammen aus der Recherche und sind nicht am Gesetzestext geprüft.
- Versionsstände stammen aus dem Dezember 2026 und werden vor dem Baubeginn geprüft.
- Die sieben Plandokumente wurden von Agenten geschrieben, automatisch auf Quellen, Verweise und Form geprüft und von drei Prüfern gegengelesen. Deren 54 Befunde sind eingearbeitet. Zwei weitere Prüfer haben nur die geänderten Stellen nachgelesen; auch ihre 24 Befunde und 8 kleineren Hinweise sind eingearbeitet. Eine Schlussprüfung der zweiten Runde brachte 12 Befunde und 5 Hinweise, alle an Nachbarstellen, die nicht mitgezogen waren; sie sind eingearbeitet und nicht noch einmal gegengelesen.
