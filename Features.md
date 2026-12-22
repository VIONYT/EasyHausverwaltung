# Features

Kernfunktionen der geplanten App mit Umsetzungsstatus. Beschreibung, Rechtsgrundlagen und Quellen je Funktion stehen in `Research.md` in der genannten Kategorie.

**Status**

- ✅ fertiggestellt
- ⚠️ unklar oder nicht vollständig fertiggestellt (mit Notiz, was offen ist)
- ❌ noch nicht begonnen oder nicht bearbeitet

Stand: 22.12.2026. Es ist noch nichts umgesetzt.

## Stufe 1: Kernfunktionen für alle Vermietergruppen

### Stammdaten (Research.md, Kategorie 1)

- ❌ Hierarchische Objektstruktur (Objekt, Gebäude, Einheit)
- ❌ Stellplätze und Garagen als eigene Einheiten
- ❌ Flächenverwaltung mit Flächenarten und Historie
- ❌ Zentrale Kontaktverwaltung mit Rollen
- ❌ Zählerverwaltung mit Ablesehistorie

### Mietvertragsverwaltung (Kategorie 2 und 3)

- ❌ Mietvertragsakte mit Konditionshistorie
- ❌ Erstellung von Mietverträgen aus Vorlagen
- ❌ Erstellung von Untermietverträgen
- ❌ Erstellung von Garagen- und Stellplatzverträgen
- ❌ Staffelmiete
- ❌ Indexmiete
- ❌ Kautionsverwaltung
- ❌ Kündigungserfassung mit Fristberechnung

### Buchhaltung und Zahlungsverkehr (Kategorie 4)

- ❌ Automatische Sollstellung
- ❌ Mieterkonto mit Verrechnungslogik
- ❌ Offene-Posten-Verwaltung
- ❌ Bankanbindung und Umsatzabruf
- ❌ Automatischer Zahlungsabgleich
- ❌ Mahnung aus dem Mieterkonto
- ❌ Eingangsrechnungsbuch mit Umlagezuordnung
- ❌ Buchführungsart je Buchungskreis

### Steuern und Auswertungen (Kategorie 5)

- ❌ Anlage-V-Auswertung je Objekt
- ❌ Standardberichte

### Betriebs- und Heizkostenabrechnung (Kategorie 6)

- ❌ Kostenartenkatalog nach § 2 BetrKV
- ❌ Umlagevereinbarung je Mietvertrag
- ❌ Periodengerechte Abgrenzung
- ❌ Konfigurierbare Umlageschlüssel
- ❌ Taggenaue Abrechnung bei Mieterwechsel
- ❌ Leerstand als eigene Abrechnungspartei
- ❌ Heizkostenabrechnung (eigene Erstellung oder Übernahme vom Messdienst)
- ❌ Pflichtangaben nach § 6a HeizkostenV
- ❌ CO2-Kostenaufteilung
- ❌ Abrechnungsdokument mit Mindestangaben
- ❌ Überwachung der Abrechnungsfrist
- ❌ Versand mit Zugangsdokumentation

### Dokumente (Kategorie 10)

- ❌ Strukturierte Dokumentenablage
- ❌ Vorlagen und Serienbriefe

### Datenübernahme (Kategorie 15)

- ❌ Import von Stammdaten und Buchungen
- ❌ Vollständiger Export

## Plattform, Sicherheit und Datenschutz

Vorgaben vom 22.12.2026 für die self-hosted App, ergänzt um die Muss-Funktionen aus Kategorie 14.

- ❌ Self-Hosted-Betrieb mit geringem Ressourcenbedarf
- ❌ Passwortspeicherung mit eigenem Salt je Nutzer (Vorgabe: Post-Quantum-Hashes; das Verfahren legt die Stack-Planung fest)
- ❌ Zwei-Faktor-Anmeldung
- ❌ Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar
- ❌ Revisionssichere Speicherung
- ❌ Revisionssichere Backups mit Wiederherstellung
- ❌ Löschkonzept mit Fristen und Sperrung

## Stufe 2: Mietverwaltung und Sondereigentumsverwaltung

### Verträge und Fristen (Kategorie 2)

- ❌ Fristen und Wiedervorlagen
- ❌ Gewerbemietvertrag (Umsatzsteueroption, Wertsicherung, Optionsrechte)

### Buchhaltung und Zahlungsverkehr (Kategorie 4 und 5)

- ❌ Mehrstufiges Mahnwesen mit Mahnlauf
- ❌ SEPA-Lastschrift mit Mandatsverwaltung
- ❌ Zahlungsläufe mit Freigabe
- ❌ Empfängerüberprüfung im Zahlungsverkehr
- ❌ E-Rechnungs-Empfang
- ❌ E-Rechnungs-Ausgang (nur bei Umsatzsteueroption)
- ❌ Umsatzsteuer bei Gewerbe- und Mischobjekten
- ❌ Musterkontenrahmen und Buchungsvorlagen
- ❌ Getrennte Buchungskreise und Bankkonten je Eigentümer
- ❌ GoBD-konforme Buchung
- ❌ DATEV-Export

### Abrechnung (Kategorie 6)

- ❌ Unterjährige Verbrauchsinformation
- ❌ Verbuchung des Abrechnungsergebnisses im Mieterkonto

### Plattform (Kategorie 10, 14 und 15)

- ❌ Rollen- und Rechtekonzept
- ❌ Mandantenfähigkeit
- ❌ Archiv mit Aufbewahrungsfristen
- ❌ Datenexport für die Betriebsprüfung
- ❌ Übergabepaket bei Verwalterwechsel

### Sondereigentumsverwaltung (Kategorie 8)

- ❌ Kombiniertes WEG- und SEV-Objektmodell
- ❌ Übernahme der WEG-Einzelabrechnung in die Mieterabrechnung
- ❌ Eigentümerabrechnung mit Auszahlung

## Stufe 3: WEG-Verwaltung (Kategorie 7)

### Stammdaten

- ❌ Eigentümer- und Einheitenstamm mit Miteigentumsanteilen
- ❌ Verteilerschlüssel mit Beschlussbezug
- ❌ Eigentümerwechsel-Assistent

### Hausgeld und Rücklagen

- ❌ Wirtschaftsplan mit Vorschussberechnung
- ❌ Hausgeld-Sollstellung aus dem Beschluss
- ❌ Sonderumlagen
- ❌ Rücklagenverwaltung mit Soll und Ist
- ❌ Eigene Bankkonten je Gemeinschaft
- ❌ Bankkontenabstimmung
- ❌ Forderungsaufstellung für Klage und Zwangsversteigerung

### Abrechnung

- ❌ Jahresabrechnung mit Gesamt- und Einzelabrechnung
- ❌ Abrechnungsspitze als Beschlussvorlage
- ❌ Vermögensbericht
- ❌ Heizkosten in der WEG-Abrechnung

### Versammlung

- ❌ Einladungsmanagement
- ❌ Anwesenheit und Abstimmung
- ❌ Niederschrift mit Unterschriften-Ablauf
- ❌ Beschluss-Sammlung

## Nur unter Bedingung nötig

- ❌ Sichtbarkeit der Portalinhalte je Rolle (erst wenn es ein Portal gibt)
- ❌ KI-Kennzeichnung (erst wenn KI im Kundenkontakt eingesetzt wird)

## Nicht übernommen

Zwei Muss-Funktionen aus der Recherche entfallen, weil die App selbst betrieben wird: „Hosting in Deutschland oder der EU“ und „Auftragsverarbeitungsvertrag“. Beides liegt beim Self-Hosting in der Hand des Betreibers.

Die Soll- und Kann-Funktionen aus `Research.md` (Portal, Vorgangsmanagement, Vermietungsprozess, Instandhaltung, KI und weitere) kommen in diese Liste, sobald sie eingeplant werden.
