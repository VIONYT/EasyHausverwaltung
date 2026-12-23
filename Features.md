# Features

Alle Funktionen, die aus `Research.md` abgeleitet sind, mit Umsetzungsstatus. Beschreibung, Rechtsgrundlagen und Quellen je Funktion stehen in `Research.md` in der Kategorie mit derselben Nummer. Die beiden am 22.12.2026 hinzugekommenen Funktionen „Bearbeitbare Vertragsvorlagen mit Platzhaltern und Mustertexten“ und „Eigener Kontenplan und eigenes Buchungsschema je Buchungskreis“ stammen nicht aus `Research.md`; sie sind in `plan/05-fachbausteine-und-dateiformate.md` und `plan/01-architektur-und-datenmodell.md` beschrieben.

**Status**

- ✅ fertiggestellt
- ⚠️ unklar oder nicht vollständig fertiggestellt (mit Notiz, was offen ist)
- ❌ noch nicht begonnen oder nicht bearbeitet

Eine Funktion erhält ✅, wenn der für ihre Stufe geplante Umfang abgenommen ist. Was darüber hinausgeht, wird als eigene Zeile mit ❌ abgespalten (entschieden am 22.12.2026). Eine kurze Notiz in Klammern ist bei jedem Status möglich.

**Aufbau**

- Stufe 1 bis 3 sind die Kernfunktionen: alles, was die Recherche für die jeweilige Zielgruppe als Muss einstuft oder was als Kernfunktion vorgegeben wurde.
- Danach folgen die Vorgaben für Plattform und Sicherheit und die übrigen Funktionen (Soll und Kann) je Kategorie.
- PV = Privatvermieter, MV = Mietverwaltung einschließlich Sondereigentum und Gewerbe, WEG = Verwaltung von Wohnungseigentümergemeinschaften.

Stand: 22.12.2026. Es ist noch nichts umgesetzt.

## Stufe 1: Kernfunktionen für alle Vermietergruppen

### 1. Stammdaten und Objektverwaltung

- ❌ Hierarchische Objektstruktur
- ❌ Stellplätze und Garagen als eigene Einheiten
- ❌ Flächenverwaltung mit Flächenarten und Historie
- ❌ Zentrale Kontaktverwaltung mit Rollen
- ❌ Zählerverwaltung mit Ablesehistorie

### 2. Mietverträge und Mietanpassung

- ❌ Mietvertragsakte mit Konditionshistorie
- ❌ Mietvertrag aus Vorlagen erstellen
- ❌ Untermietvertrag erstellen
- ❌ Garagen- und Stellplatzvertrag erstellen
- ❌ Bearbeitbare Vertragsvorlagen mit Platzhaltern und Mustertexten
- ❌ Staffelmiete
- ❌ Indexmiete
- ❌ Kautionsverwaltung
- ❌ Kündigungserfassung mit Fristberechnung

### 4. Buchhaltung und Zahlungsverkehr

- ❌ Automatische Sollstellung
- ❌ Mieterkonto mit Verrechnungslogik
- ❌ Offene-Posten-Verwaltung
- ❌ Bankanbindung und Umsatzabruf
- ❌ Automatischer Zahlungsabgleich
- ❌ Mahnung aus dem Mieterkonto
- ❌ Eingangsrechnungsbuch mit Umlagezuordnung
- ❌ Buchführungsart je Buchungskreis
- ❌ Eigener Kontenplan und eigenes Buchungsschema je Buchungskreis

### 5. Steuern und Auswertungen

- ❌ Anlage-V-Auswertung je Objekt
- ❌ Standardberichte und Eigentümer-Reporting

### 6. Betriebs- und Heizkostenabrechnung

- ❌ Kostenartenkatalog nach § 2 BetrKV
- ❌ Umlagevereinbarung je Mietvertrag
- ❌ Periodengerechte Abgrenzung
- ❌ Konfigurierbare Umlageschlüssel
- ❌ Taggenaue Abrechnung bei Mieterwechsel
- ❌ Leerstand als eigene Abrechnungspartei
- ❌ Heizkostenabrechnung
- ❌ Pflichtangaben nach § 6a HeizkostenV
- ❌ CO2-Kostenaufteilung
- ❌ Abrechnungsdokument mit Mindestangaben
- ❌ Überwachung der Abrechnungsfrist
- ❌ Versand mit Zugangsdokumentation

### 10. Dokumente, Vorlagen und Schriftverkehr

- ❌ Strukturierte Dokumentenablage
- ❌ Vorlagen und Serienbriefe

### 14. Plattform, Sicherheit und Datenschutz

- ❌ Zwei-Faktor-Anmeldung
- ❌ Löschkonzept mit Fristen und Sperrung

### 15. Schnittstellen und Datenmigration

- ❌ Import von Stammdaten und Buchungen
- ❌ Vollständiger Export und Anbieterwechsel

## Plattform, Sicherheit und Datenschutz

Vorgaben vom 22.12.2026 für die self-hosted App. Die Muss-Funktionen der Kategorie 14 stehen oben in Stufe 1. Wie die Vorgaben umgesetzt werden sollen, steht in `Stack.md`.

- ❌ Self-Hosted-Betrieb mit geringem Ressourcenbedarf
- ❌ Passwortspeicherung mit eigenem Salt je Nutzer (Verfahren am 22.12.2026 entschieden: Argon2id mit 256 Bit Ausgabe, Salt je Passwort und Pepper)
- ❌ Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar
- ❌ Revisionssichere Speicherung
- ❌ Revisionssichere Backups mit Wiederherstellung

## Stufe 2: Kernfunktionen für Mietverwaltung und Sondereigentumsverwaltung

### 2. Mietverträge und Mietanpassung

- ❌ Umsatzsteuer je Stellplatzvertrag
- ❌ Fristen und Wiedervorlagen
- ❌ Gewerbemietvertrag

### 4. Buchhaltung und Zahlungsverkehr

- ❌ Mehrstufiges Mahnwesen mit Mahnlauf
- ❌ SEPA-Lastschrift mit Mandatsverwaltung
- ❌ Zahlungsläufe mit Freigabe
- ❌ Empfängerüberprüfung im Zahlungsverkehr
- ❌ E-Rechnungs-Empfang
- ❌ E-Rechnungs-Ausgang
- ❌ Musterkontenrahmen und Buchungsvorlagen (freier Kontenplan und mitgelieferter Vorschlag kommen schon in Stufe 1; hier bleiben wählbare Buchungsmuster)
- ❌ Getrennte Buchungskreise und Bankkonten
- ❌ GoBD-konforme Buchung
- ❌ DATEV-Export

### 5. Steuern und Auswertungen

- ❌ Umsatzsteuer bei Gewerbe- und Mischobjekten

### 6. Betriebs- und Heizkostenabrechnung

- ❌ Unterjährige Verbrauchsinformation
- ❌ Verbuchung im Mieterkonto

### 8. Sondereigentumsverwaltung und Eigentümerabrechnung

- ❌ Kombiniertes WEG- und SEV-Objektmodell
- ❌ Übernahme der WEG-Einzelabrechnung in die Mieterabrechnung
- ❌ Eigentümerabrechnung mit Auszahlung

### 10. Dokumente, Vorlagen und Schriftverkehr

- ❌ Archiv mit Aufbewahrungsfristen

### 14. Plattform, Sicherheit und Datenschutz

- ❌ Rollen- und Rechtekonzept
- ❌ Mandantenfähigkeit
- ❌ Datenexport für die Betriebsprüfung

### 15. Schnittstellen und Datenmigration

- ❌ Übergabepaket bei Verwalterwechsel

## Stufe 3: Kernfunktionen für die WEG-Verwaltung

### 4. Buchhaltung und Zahlungsverkehr

- ❌ Bankkontenabstimmung

### 7. WEG-Verwaltung

- ❌ Eigentümer- und Einheitenstamm mit Miteigentumsanteilen
- ❌ Verteilerschlüssel mit Beschlussbezug
- ❌ Eigentümerwechsel-Assistent
- ❌ Wirtschaftsplan mit Vorschussberechnung
- ❌ Hausgeld-Sollstellung aus dem Beschluss
- ❌ Sonderumlagen
- ❌ Rücklagenverwaltung mit Soll und Ist
- ❌ Eigene Bankkonten je Gemeinschaft
- ❌ Forderungsaufstellung für Klage und Zwangsversteigerung
- ❌ Jahresabrechnung mit Gesamt- und Einzelabrechnung
- ❌ Abrechnungsspitze als Beschlussvorlage
- ❌ Vermögensbericht
- ❌ Heizkosten in der WEG-Abrechnung
- ❌ Einladungsmanagement
- ❌ Anwesenheit und Abstimmung
- ❌ Niederschrift mit Unterschriften-Ablauf
- ❌ Beschluss-Sammlung

## Weitere Funktionen (Soll und Kann)

In Klammern steht die Einstufung aus der Recherche je Zielgruppe.

### 1. Stammdaten und Objektverwaltung

- ❌ Eigentümergemeinschaften mit Beteiligungsquoten (PV Soll · MV Soll)
- ❌ Schlüssel- und Schließanlagenverwaltung (PV Kann · MV Soll · WEG Soll)

### 2. Mietverträge und Mietanpassung

- ❌ Erlaubnis des Hauptvermieters einholen (PV Soll · MV Soll)
- ❌ Untermietanfragen und Erlaubnis verwalten (PV Soll · MV Soll)
- ❌ Untermieter als Bewohner an der Einheit (PV Soll · MV Soll)
- ❌ Untermietzuschlag als Mietbestandteil (PV Kann · MV Kann)
- ❌ Gewinn- und Mietpreisprüfung der Untermiete (PV Kann · MV Kann)
- ❌ Vorgang unerlaubte Untervermietung (PV Kann · MV Kann)
- ❌ Gewerbliche Zwischenvermietung (MV Kann)
- ❌ Kündigung von Stellplatzverträgen (PV Soll · MV Soll)
- ❌ Kaution und Nebenkosten für Stellplätze (PV Soll · MV Soll)
- ❌ Mietanpassung für Stellplätze (PV Kann · MV Soll)
- ❌ Duplex-Parker: Einweisungsprotokoll (PV Kann · MV Kann)
- ❌ Zusatzvereinbarung für Wallbox (PV Kann · MV Kann)
- ❌ Indexmiete: Dämpfungsregel vorbereiten (PV Soll · MV Soll)
- ❌ Mieterhöhung bis zur Vergleichsmiete (§ 558 BGB) (PV Soll · MV Soll)
- ❌ Mietspiegel- und Vergleichsmietendaten (PV Kann · MV Kann)
- ❌ Modernisierungsmieterhöhung (§§ 559 ff. BGB) (PV Kann · MV Soll)
- ❌ Mietpreisbremse-Prüfung bei Neuvermietung (PV Soll · MV Soll)
- ❌ Mieterwechsel-Ablauf (PV Soll · MV Soll)
- ❌ Wohnungsgeberbestätigung (§ 19 BMG) (PV Soll · MV Soll)
- ❌ Versioniertes Regelwerk für Rechtsparameter (PV Soll · MV Soll · WEG Soll)

### 3. Vermietungsprozess

- ❌ Leerstandsübersicht (PV Soll · MV Soll)
- ❌ Exposé und Inserat mit Portalschnittstelle (PV Kann · MV Soll)
- ❌ Interessentenverwaltung (PV Kann · MV Soll)
- ❌ Digitale Mieterselbstauskunft (PV Kann · MV Soll)
- ❌ Bonitätsprüfung und Nachweise (PV Kann · MV Kann)
- ❌ Besichtigungstermine (PV Kann · MV Kann)
- ❌ E-Signatur mit Formprüfung (PV Kann · MV Kann · WEG Kann)
- ❌ Digitales Wohnungsübergabeprotokoll (PV Soll · MV Soll)

### 4. Buchhaltung und Zahlungsverkehr

- ❌ Manuelle Zahlungserfassung (PV Soll · MV Soll)
- ❌ Abweichende Zahler (PV Soll · MV Soll)
- ❌ Virtuelle Kontonummern und Kontoeröffnung (MV Kann · WEG Kann)
- ❌ Online-Zahlung im Portal (PV Kann · MV Kann)
- ❌ Verzugszinsberechnung (PV Kann · MV Soll · WEG Soll)
- ❌ Rückstandsüberwachung mit Kündigungsschwelle (PV Soll · MV Soll)
- ❌ Schonfristzahlung im Kündigungsablauf (PV Kann · MV Soll)
- ❌ Übergabe an Inkasso, Anwalt oder Mahnverfahren (PV Kann · MV Kann · WEG Kann)
- ❌ Rechnungsfreigabe im Vier-Augen-Prinzip (MV Soll · WEG Soll)
- ❌ Darlehensverwaltung (PV Kann · MV Kann · WEG Kann)
- ❌ Budget- und Liquiditätsplanung (PV Kann · MV Kann · WEG Soll)

### 5. Steuern und Auswertungen

- ❌ AfA- und Anlagenverzeichnis (PV Soll · MV Kann)
- ❌ Feststellungserklärung für Grundstücksgemeinschaften (PV Kann · MV Kann)
- ❌ Vorsteueraufteilung und Berichtigung (MV Kann)
- ❌ Ausweis nach § 35a EStG (PV Soll · MV Soll · WEG Soll)
- ❌ Zinserträge und Kapitalertragsteuer der WEG aufteilen (WEG Soll)
- ❌ Finanz-Dashboard (PV Soll · MV Soll · WEG Soll)
- ❌ Frei konfigurierbare Auswertungen (PV Kann · MV Soll · WEG Soll)

### 6. Betriebs- und Heizkostenabrechnung

- ❌ Vorwegabzug für gemischt genutzte Objekte (PV Kann · MV Soll)
- ❌ Gewerbliche Nebenkostenabrechnung (MV Soll)
- ❌ Zwischenablesung und Ersatzverteilung (PV Soll · MV Soll · WEG Soll)
- ❌ Brennstoffbestandsführung (PV Soll · MV Soll · WEG Soll)
- ❌ Wärmepumpen abrechnen (PV Soll · MV Soll · WEG Soll)
- ❌ Erstattung für selbstversorgende Mieter (PV Soll · MV Soll)
- ❌ Plausibilitätsprüfung vor Freigabe (PV Soll · MV Soll · WEG Soll)
- ❌ Anpassung der Vorauszahlungen (PV Soll · MV Soll)
- ❌ Korrekturabrechnung mit Versionierung (PV Soll · MV Soll)
- ❌ Digitale Belegeinsicht (PV Soll · MV Soll)
- ❌ Einwendungsmanagement (PV Kann · MV Soll)
- ❌ Kabel-TV-Sperre und Glasfaserentgelt (PV Soll · MV Soll · WEG Soll)
- ❌ Grundsteuer (PV Soll · MV Soll)
- ❌ Mieterstrom und Gebäudestrom (PV Kann · MV Kann · WEG Kann)
- ❌ Ladeinfrastruktur (PV Kann · MV Kann · WEG Kann)

### 7. WEG-Verwaltung

- ❌ Teilungserklärung als strukturierte Stammdaten (WEG Soll)
- ❌ Untergemeinschaften und Abrechnungskreise (WEG Soll)
- ❌ Kostenzuordnung bei baulichen Veränderungen (WEG Soll)
- ❌ Beschlussvorlagen und Tagesordnungs-Bausteine (WEG Soll)
- ❌ Vollmachten und Vertretung (WEG Soll)
- ❌ Hybride und virtuelle Versammlung (WEG Soll)
- ❌ Digitaler Umlaufbeschluss (WEG Soll)
- ❌ Beschlussumsetzung verfolgen (WEG Kann)
- ❌ Anträge auf bauliche Veränderungen (WEG Soll)
- ❌ Digitale Belegprüfung für den Beirat (WEG Soll)
- ❌ Verwalterbestellung und Vertragslaufzeiten (WEG Soll)
- ❌ Verwaltervergütung abrechnen (WEG Soll)
- ❌ Nachweise für Zertifizierung und Weiterbildung (WEG Kann)

### 9. Kommunikation, Portale und Vorgangsmanagement

- ❌ Dokumente im Portal (PV Kann · MV Soll · WEG Soll)
- ❌ Schadens- und Anliegenmeldung mit Status (PV Kann · MV Soll · WEG Soll)
- ❌ Mietkonto und Zahlungsübersicht (PV Kann · MV Soll · WEG Soll)
- ❌ Stammdaten und Anträge selbst pflegen (PV Kann · MV Soll · WEG Soll)
- ❌ Eigentümer- und Beiratsportal (MV Soll · WEG Soll)
- ❌ Zählerstand melden (PV Kann · MV Kann)
- ❌ Benachrichtigungen (PV Soll · MV Soll · WEG Soll)
- ❌ Barrierefreiheit (PV Soll · MV Soll · WEG Soll)
- ❌ Mehrsprachigkeit (PV Kann · MV Kann · WEG Kann)
- ❌ Eigenes Branding (MV Kann · WEG Kann)
- ❌ Zentrales Vorgangs- und Ticketsystem (PV Kann · MV Soll · WEG Soll)
- ❌ Eingang aus allen Kanälen (MV Soll · WEG Soll)
- ❌ Regelbasierte Abläufe (MV Soll · WEG Soll)
- ❌ Zuständigkeiten und Vertretung (MV Soll · WEG Soll)
- ❌ Priorisierung, Notfall-Routing und Eskalation (MV Kann · WEG Kann)
- ❌ Kalender mit Terminbuchung (PV Kann · MV Kann · WEG Kann)
- ❌ Einwilligung zur Datenweitergabe an Handwerker (PV Kann · MV Soll · WEG Soll)
- ❌ E-Mail-Integration mit Team-Postfach (PV Kann · MV Soll · WEG Soll)
- ❌ Telefonie-Integration (MV Kann · WEG Kann)
- ❌ Direktnachrichten und Chat (PV Kann · MV Kann · WEG Kann)
- ❌ Messenger-Anbindung (PV Kann · MV Kann)
- ❌ Rundnachrichten bei Störungen (PV Kann · MV Kann · WEG Kann)
- ❌ Digitales Schwarzes Brett und Umfragen (PV Kann · MV Kann · WEG Kann)

### 10. Dokumente, Vorlagen und Schriftverkehr

- ❌ Bescheinigungen aus dem Mieterkonto (PV Soll · MV Soll)
- ❌ Versandkanal je Empfänger und Dokumenttyp (PV Soll · MV Soll · WEG Soll)
- ❌ Versand- und Zugangsprotokoll (PV Soll · MV Soll · WEG Soll)
- ❌ Hybridpost (PV Kann · MV Soll · WEG Soll)
- ❌ Texterkennung und Volltextsuche (PV Kann · MV Kann · WEG Kann)

### 11. Instandhaltung, Technik und Dienstleister

- ❌ Dienstleister- und Handwerkerdatenbank (PV Soll · MV Soll · WEG Soll)
- ❌ Auftragsvergabe aus dem Vorgang (PV Kann · MV Soll · WEG Soll)
- ❌ Angebotseinholung und Preisspiegel (MV Soll · WEG Soll)
- ❌ Rechnungseingang zum Auftrag (MV Soll · WEG Soll)
- ❌ Handwerkerportal oder -App (MV Kann · WEG Kann)
- ❌ Rahmenverträge und Freigabegrenzen (MV Kann · WEG Kann)
- ❌ Wartungs- und Dienstleisterverträge (PV Soll · MV Soll · WEG Soll)
- ❌ Prüf- und Wartungsfristenkalender je Anlage (PV Kann · MV Soll · WEG Soll)
- ❌ Vorkonfigurierter Pflichtenkatalog (PV Kann · MV Soll · WEG Soll)
- ❌ Trinkwasser- und Legionellenmanagement (PV Kann · MV Soll · WEG Soll)
- ❌ Aufzugsverwaltung (MV Soll · WEG Soll)
- ❌ Rauchwarnmelder-Verwaltung (PV Soll · MV Soll · WEG Soll)
- ❌ Verkehrssicherungs-Begehungen (PV Kann · MV Soll · WEG Soll)
- ❌ Mobile Objektbegehung (MV Soll · WEG Soll)
- ❌ Hausmeister- und Dienstleister-App (MV Kann · WEG Kann)
- ❌ Technische Anlagenstammdaten (PV Kann · MV Soll · WEG Soll)
- ❌ Gewährleistungsverfolgung (PV Kann · MV Soll · WEG Soll)
- ❌ Mehrjährige Erhaltungsplanung (PV Kann · MV Soll · WEG Soll)
- ❌ Instandhaltungsbudget und Kostenauswertung (PV Kann · MV Soll · WEG Soll)
- ❌ Sanierungs-Projektakte mit Fördermitteln (PV Kann · MV Kann · WEG Kann)
- ❌ Versicherungsverwaltung (PV Soll · MV Soll · WEG Soll)
- ❌ Versicherungsschaden mit Schadenakte (PV Kann · MV Soll · WEG Soll)
- ❌ Digitale Schließsysteme (MV Kann · WEG Kann)

### 12. Energie, Messtechnik und ESG

- ❌ Energieausweis-Verwaltung (PV Soll · MV Soll · WEG Soll)
- ❌ Übersicht der Messausstattung (PV Soll · MV Soll · WEG Soll)
- ❌ Heizungspflichten verfolgen (PV Kann · MV Soll · WEG Soll)
- ❌ ESG- und CO2-Monitoring (MV Kann · WEG Kann)
- ❌ Heizungsmonitoring und Störmeldungen (MV Kann · WEG Kann)

### 13. KI und Automatisierung

- ❌ Belegerkennung mit Kontierungsvorschlag (PV Kann · MV Kann · WEG Kann)
- ❌ Automatische Verbuchung von Standardfällen (MV Kann · WEG Kann)
- ❌ Posteingangs-Triage (PV Kann · MV Kann · WEG Kann)
- ❌ Chatbot und Telefonassistent (MV Kann · WEG Kann)
- ❌ Vorqualifizierung von Schadensmeldungen (MV Kann · WEG Kann)
- ❌ Assistent und Agenten in natürlicher Sprache (MV Kann · WEG Kann)

### 14. Plattform, Sicherheit und Datenschutz

- ❌ Betroffenenauskunft (PV Soll · MV Soll · WEG Soll)
- ❌ Verfahrensdokumentation (PV Kann · MV Soll · WEG Soll)
- ❌ Nur-Lese-Rolle für Prüfer (MV Soll · WEG Soll)
- ❌ Mobile Nutzung mit Offline-Fähigkeit (PV Kann · MV Soll · WEG Soll)
- ❌ Skalierbarkeit und Massenoperationen (PV Kann · MV Soll · WEG Soll)

### 15. Schnittstellen und Datenmigration

- ❌ Datenaustausch mit Messdienstleistern (PV Kann · MV Soll · WEG Soll)
- ❌ API-Anbindung an Messdienstleister (MV Kann · WEG Kann)
- ❌ Offene, dokumentierte Programmierschnittstelle (PV Kann · MV Soll · WEG Soll)

### 16. Sonderformen der Vermietung und weitere Zielgruppen

- ❌ Möblierungszuschlag berechnen und ausweisen (Soll; möblierte Vermietung)
- ❌ Inventarverzeichnis (Soll; möblierte Vermietung)
- ❌ Zimmer als vermietbare Untereinheit (Soll; Wohngemeinschaften)
- ❌ Pauschal- und Inklusivmiete (Soll; Wohngemeinschaften, möbliert)
- ❌ Zeit- und Kurzzeitmietverträge (Soll; befristete Vermietung)
- ❌ Belegungsplan je Zimmer (Kann; Wohnheime)
- ❌ Belegungskalender mit Channel-Manager (Kann; Ferienvermietung)
- ❌ Meldeschein und Kurtaxe (Kann; Ferienvermietung)
- ❌ Registrierungsnummer je Unterkunft (Kann; Kurzzeitvermietung)
- ❌ Bindungsverwaltung mit Wohnberechtigungsschein (Kann; geförderter Wohnraum)
- ❌ Kostenmiete und Wirtschaftlichkeitsberechnung (Kann; geförderter Altbestand)
- ❌ Mitgliederverwaltung mit Geschäftsanteilen (Kann; Wohnungsgenossenschaften)
- ❌ Österreich-Paket (Kann; Österreich)
- ❌ Schweiz-Paket (Kann; Schweiz)

### 17. Verwalterbetrieb, Onboarding, Support und Preis

- ❌ Geführter Einrichtungsassistent (Soll)
- ❌ Zeit- und Leistungserfassung (Kann)
- ❌ Akquise-CRM für neue Mandate (Kann)

## Nur unter Bedingung nötig

- ❌ Sichtbarkeit der Portalinhalte je Rolle (erst wenn es ein Portal gibt)
- ❌ KI-Kennzeichnung (erst wenn KI im Kundenkontakt eingesetzt wird)

## Nicht als eigene Zeile übernommen

Diese Zeilen aus `Research.md` stehen bewusst nicht in der Liste:

- Hosting in Deutschland oder der EU: liegt beim Self-Hosting in der Hand des Betreibers.
- Auftragsverarbeitungsvertrag und Datenschutz-Dokumentation: ein Auftragsverarbeitungsvertrag ist nur nötig, wenn Dritte die App betreiben.
- Cloud-Betrieb mit zentralen Updates: widerspricht der Vorgabe Self-Hosting.
- Automatische Backups und Wiederherstellung: geht in der Vorgabe „Revisionssichere Backups mit Wiederherstellung“ auf.
- Audit-Log: geht in der Vorgabe „Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar“ auf.
- Kriterien für Anbieter und Einführung aus Kategorie 17, die keine Softwarefunktionen sind: Begleitete Datenübernahme mit Testmigration, Definiertes Supportmodell, Roadmap, Release-Notes und zugesagte Gesetzes-Updates, Schulung mit den übernommenen Echtdaten, Testphase oder kostenlose Basisversion, Transparentes Preismodell.
