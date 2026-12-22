# Research: Wichtige Funktionen einer Hausverwaltungs- und Mietverwaltungssoftware

Stand: 22.12.2026 (Erstfassung 21.12.2026) · Fokus: Deutschland (Österreich und Schweiz nur am Rand)

## Inhalt

- [Kurzfassung](#kurzfassung)
- [Über diese Recherche](#über-diese-recherche)
- Funktionskategorien
  1. [Stammdaten und Objektverwaltung](#1-stammdaten-und-objektverwaltung)
  2. [Mietverträge und Mietanpassung](#2-mietverträge-und-mietanpassung)
  3. [Vermietungsprozess](#3-vermietungsprozess)
  4. [Buchhaltung und Zahlungsverkehr](#4-buchhaltung-und-zahlungsverkehr)
  5. [Steuern und Auswertungen](#5-steuern-und-auswertungen)
  6. [Betriebs- und Heizkostenabrechnung](#6-betriebs--und-heizkostenabrechnung)
  7. [WEG-Verwaltung](#7-weg-verwaltung)
  8. [Sondereigentumsverwaltung und Eigentümerabrechnung](#8-sondereigentumsverwaltung-und-eigentümerabrechnung)
  9. [Kommunikation, Portale und Vorgangsmanagement](#9-kommunikation-portale-und-vorgangsmanagement)
  10. [Dokumente, Vorlagen und Schriftverkehr](#10-dokumente-vorlagen-und-schriftverkehr)
  11. [Instandhaltung, Technik und Dienstleister](#11-instandhaltung-technik-und-dienstleister)
  12. [Energie, Messtechnik und ESG](#12-energie-messtechnik-und-esg)
  13. [KI und Automatisierung](#13-ki-und-automatisierung)
  14. [Plattform, Sicherheit und Datenschutz](#14-plattform-sicherheit-und-datenschutz)
  15. [Schnittstellen und Datenmigration](#15-schnittstellen-und-datenmigration)
  16. [Sonderformen der Vermietung und weitere Zielgruppen](#16-sonderformen-der-vermietung-und-weitere-zielgruppen)
  17. [Verwalterbetrieb, Onboarding, Support und Preis](#17-verwalterbetrieb-onboarding-support-und-preis)
- [Rechtlicher Rahmen: geprüfte Regeln und Stichtage](#rechtlicher-rahmen-geprüfte-regeln-und-stichtage)
- [Marktüberblick](#marktüberblick)
- [Ableitung: Kernumfang je Zielgruppe](#ableitung-kernumfang-je-zielgruppe)
- [Grenzen und offene Punkte](#grenzen-und-offene-punkte)
- [Quellenverzeichnis](#quellenverzeichnis)

## Kurzfassung

- **Der Kern ist eine Kette, kein Funktionskatalog.** Unverzichtbar ist der Ablauf Stammdaten → Mietvertrag → Sollstellung → Bankabruf → Zahlungsabgleich → offene Posten → Mahnung, dazu die Betriebskostenabrechnung. Alles andere baut darauf auf.
- **Die Betriebs- und Heizkostenabrechnung ist ein zentrales Kaufargument.** Sie ist fachlich am stärksten reguliert (BetrKV, HeizkostenV, CO2KostAufG, Zwölf-Monats-Frist) und in Tests und Nutzerstimmen einer der häufigsten Lob- und Kritikpunkte, neben Bedienung, Preisen und Portal.
- **Drei Zielgruppen brauchen drei verschiedene Produkte.** Privatvermieter wollen Abrechnung, Mieteingangskontrolle und Anlage V. Professionelle Miet- und SEV-Verwalter brauchen zusätzlich getrennte Buchungskreise, Eigentümerabrechnung, Lastschrift, DATEV und Rechte. WEG-Verwaltung ist fachlich ein eigenes Produkt (Wirtschaftsplan, Jahresabrechnung, Vermögensbericht, Versammlung, Beschluss-Sammlung).
- **Rechtsparameter sollten pflegbar sein.** 2026 hat sich viel geändert: Das GEG heißt seit 29.07.2026 Gebäudemodernisierungsgesetz, die CO2-Kostenaufteilung wurde erweitert, und der Bundestag hat am 17.12.2026 eine Mietrechtsreform beschlossen, die noch nicht in Kraft ist. Fristen, Grenzen und Gebietskulissen gehören deshalb besser in ein versioniertes Regelwerk als fest in den Code.
- **Zwei Stichtage stehen unmittelbar an.** Bis 31.12.2026 müssen Heizkostenverteiler und Wärme-/Warmwasserzähler fernablesbar sein, ab 2027 wird die monatliche Verbrauchsinformation damit praktisch flächendeckend. Ab 01.01.2027 müssen Unternehmen mit mehr als 800.000 EUR Vorjahresumsatz E-Rechnungen ausstellen, ab 2028 alle übrigen; Kleinunternehmer bleiben ausgenommen. Das betrifft bei Vermietern nur umsatzsteuerpflichtige Gewerbemieten; empfangen müssen seit 2025 alle.
- **E-Mail, Telefon und Brief bleiben die Hauptkanäle.** Laut Bitkom nutzen nur 1 % der Mieter ein Portal oder eine App, 58 % schreiben E-Mails. Ein Portal ist für Verwalter marktüblich, aber eingehende E-Mails und Briefversand sauber zu verarbeiten ist wichtiger.
- **KI ist Differenzierung, kein Kern.** Belegerkennung, Posteingangs-Triage und Telefon-/Chat-Assistenten sind 2026 bei den großen Anbietern angekommen. Wer KI im Kundenkontakt einsetzt, muss sie seit 02.08.2026 kennzeichnen.
- **Die Mietvertragsverwaltung ist als Kernfunktion gesetzt.** Auf Vorgabe vom 22.12.2026 gehört die Erstellung von Mietverträgen, Untermietverträgen sowie Garagen- und Stellplatzverträgen für alle Vermietergruppen zum Kern. Für Untermietverträge fand sich bei den geprüften Vermieter-Programmen (immocloud, objego, Vermietet.de, Lexware hausverwalter, WISO Mietvertrag, Wohnify) in den Suchtreffern kein Beleg; es gibt sie bei Formular- und Vertragsportalen wie Haus & Grund, 123recht und wonder.legal. Das könnte ein Unterscheidungsmerkmal sein.
- **Datenübernahme entscheidet über den Wechsel.** Der Verband VDIV nennt die Übernahme der Altdaten als entscheidendes Auswahlkriterium; Nutzer kritisieren vor allem Migration, intransparente Preise und Support. Import, vollständiger Export und ein Übergabepaket beim Verwalterwechsel sind deshalb Pflicht.

## Über diese Recherche

**Vorgehen.** Acht Recherche-Agenten haben je ein Themenfeld per Websuche bearbeitet (deutsch und englisch). Danach haben drei Faktenprüfer alle 304 rechtlichen Aussagen einzeln nachgeprüft (278 bestätigt, 26 korrigiert; die Korrekturen sind eingearbeitet). Eine Lückenanalyse hat 40 weitere Funktionen ergänzt und Dubletten benannt, die hier zusammengeführt oder per Querverweis verbunden sind. Recherche, Faktenprüfung und Lückenanalyse kamen zusammen auf rund 600 Suchanfragen und gut 700 Quellen; 488 davon sind im Verzeichnis nachgewiesen. Zum Schluss haben vier Gegenleser das fertige Dokument mit den geprüften Aussagen abgeglichen. Am 22.12.2026 kam eine Nachrecherche zu Untermiet- sowie Garagen- und Stellplatzverträgen hinzu (61 Suchanfragen; 63 rechtliche Aussagen geprüft, davon 4 korrigiert).

**Legende.** Die Priorität ist je Zielgruppe angegeben:

| Kürzel | Bedeutung |
|---|---|
| **M** | Muss: gesetzlich nötig oder ohne das ist die Software für die Zielgruppe unbrauchbar |
| **S** | Soll: marktüblicher Standard, den Nutzer erwarten |
| **K** | Kann: Differenzierung oder Komfort |
| – | für die Zielgruppe nicht relevant |
| **PV** | Privatvermieter (wenige eigene Einheiten) |
| **MV** | professionelle Mietverwaltung, auch Sondereigentumsverwaltung und Gewerbe |
| **WEG** | Verwaltung von Wohnungseigentümergemeinschaften |

Die Prioritäten sind eine Einschätzung aus den Quellen, keine Messung. Wo eine Funktion auf Vorgabe als Kernfunktion gesetzt wurde, ist das vermerkt. Die Zahlen in der Spalte „Quellen“ verweisen auf das [Quellenverzeichnis](#quellenverzeichnis).

**Wichtigste Einschränkung.** Ein Abruf der Webseiten im Volltext war in der Rechercheumgebung nicht möglich: Alle 60 Versuche scheiterten an der Netzwerkfreigabe. Alle Aussagen stützen sich deshalb auf die Auszüge und Zusammenfassungen der Websuche, auch die Rechtsprüfung. Gesetzeswortlaute wurden nicht am amtlichen Text gegengelesen. Details stehen unter [Grenzen und offene Punkte](#grenzen-und-offene-punkte). Diese Recherche ist keine Rechtsberatung.

---

## 1. Stammdaten und Objektverwaltung

Das Stammdatenmodell (Objekt, Gebäude, Einheit, Fläche, Zähler, Vertrag, Person) ist das Fundament: Abrechnung, Dokumentenzuordnung und Auswertungen greifen darauf zu.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Hierarchische Objektstruktur | Objekt, Gebäude oder Hauseingang und Einheit (Wohnung, Gewerbe, Stellplatz, Nebenraum) als verknüpfte Stammdaten mit Lage, Ausstattung und Zustand. | M | M | M | [1] [2] |
| Stellplätze und Garagen als eigene Einheiten | Unabhängig von der Wohnung anlegen, mit Typ (Garage, Tiefgarage, Außenstellplatz, Carport, Duplex-Parker) und Nummer; einzeln oder gekoppelt an einen Wohnraumvertrag vermieten. Voraussetzung für die Stellplatzverträge in Kategorie 2. | M | M | S | [2] [3] |
| Flächenverwaltung mit Flächenarten und Historie | Wohnfläche nach Wohnflächenverordnung, Nutz- und Heizfläche, Miteigentumsanteile, jeweils mit Gültigkeitszeitraum. Vertragsfläche und tatsächliche Fläche getrennt führen, weil Abweichungen Rechtsfolgen haben. | M | M | M | [4] [5] |
| Zentrale Kontaktverwaltung mit Rollen | Jede Person oder Firma einmal anlegen und in Rollen (Mieter, Bürge, Eigentümer, Beirat, Dienstleister, Interessent) mit Objekten und Verträgen verknüpfen, samt Kommunikationshistorie. | M | M | M | [6] [7] |
| Eigentümergemeinschaften mit Beteiligungsquoten | GbR, Erbengemeinschaft oder Bruchteilsgemeinschaft als Eigentümer mit Quoten und Gültigkeitszeitraum; Überschüsse anteilig ausschütten und auswerten. | S | S | – | [8] |
| Zählerverwaltung mit Ablesehistorie | Zähler und Heizkostenverteiler je Einheit mit Nummer, Typ, Ständen, Gerätewechsel und Foto. Die Ablesehistorie ist Pflicht für die Abrechnung, die Überwachung der Eichfrist (sechs Jahre bei Wasser- und Wärmezählern) ist Soll. | M | M | M | [9] [10] |
| Schlüssel- und Schließanlagenverwaltung | Schlüsselbestand je Einheit mit Schließplan, Ausgabe und Rückgabe an Mieter und Handwerker, Verlustfälle. | K | S | S | [11] [12] |

## 2. Mietverträge und Mietanpassung

Das Mietrecht ist stark formalisiert. Den größten Nutzen bringen Assistenten, die Fristen, Formvorschriften und Obergrenzen prüfen. Einfache Vermieter-Tools decken das laut Tests nur teilweise ab.

### Vertragserstellung und Vertragsakte

Die Erstellung von Mietverträgen, Untermietverträgen sowie Garagen- und Stellplatzverträgen ist auf Vorgabe vom 22.12.2026 Kernfunktion für alle Vermietergruppen (Privatvermieter, Mietverwaltung, Sondereigentum, Gewerbe). Die Recherche hatte die Vertragserstellung als Soll eingestuft. Garagenverträge bieten einzelne Produkte bereits an, etwa objego als Vorlage und immocloud als eigenen Vertragstyp [13] [14]. Für Untermietverträge fand sich bei den geprüften Vermieter-Programmen (immocloud, objego, Vermietet.de, Lexware hausverwalter, WISO Mietvertrag, Wohnify) in den Suchtreffern kein Beleg; es gibt sie bei Formular- und Vertragsportalen wie Haus & Grund, 123recht und wonder.legal [15] [16].

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Mietvertragsakte mit Konditionshistorie | Wohnraum-, Gewerbe-, Untermiet-, Stellplatz- und Zeitmietverträge mit mehreren Mietern und Mietbestandteilen. Jede Änderung wird mit Wirksamkeitsdatum historisiert und steuert die Sollstellung. | M | M | – | [6] [17] |
| Mietvertrag aus Vorlagen erstellen | Wohnraum- und Gewerbemietvertrag samt Anlagen (Hausordnung, Datenschutzinformation, Mietpreisbremse-Auskunft, SEPA-Mandat) per Assistent aus Vorlagen mit Stammdaten erzeugen; Varianten für Staffel-, Index- und Zeitmiete. Die Vorlagen müssen bei Rechtsänderungen gepflegt werden. | M | M | – | [18] [14] |
| Untermietvertrag erstellen | Für Nutzer, die selbst Hauptmieter sind: Vertrag mit Bezug auf den Hauptmietvertrag, genauer Bezeichnung der Räume und Mitbenutzungsflächen, Miete, Kaution und Kündigung. Die Variante (möbliertes Zimmer in der selbst bewohnten Wohnung, unmöbliertes Zimmer, ganze Wohnung) bestimmt Kündigungsfrist und Mieterschutz; beim möblierten Zimmer muss zusätzlich abgefragt werden, ob es dem Untermieter dauerhaft mit Familie oder Haushalt überlassen ist. | M | M | – | [19] [20] |
| Erlaubnis des Hauptvermieters einholen | Für Hauptmieter: Antrag auf Untermieterlaubnis mit Person, Grund und Dauer erzeugen, Status führen und die erteilte Erlaubnis am Untermietvertrag ablegen. Ohne Erlaubnis drohen Abmahnung und Kündigung des Hauptmietvertrags. | S | S | – | [21] [22] |
| Garagen- und Stellplatzvertrag erstellen | Assistent für Garage, Stellplatz, Carport und Duplex-Parker mit Anlagen (Garagenordnung, SEPA-Mandat, Empfangsbestätigung für Schlüssel). Zuerst wird gewählt, ob der Stellplatz eigenständig vermietet wird oder Bestandteil des Wohnraummietvertrags ist; davon hängen Kündigung, Mieterhöhung und Kaution ab. Die Umsatzsteuer richtet sich unabhängig davon danach, ob der Stellplatz an den Wohnungsmieter oder an Dritte vermietet wird. | M | M | – | [14] [23] |

### Untermiete aus Sicht des Hauptvermieters

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Untermietanfragen und Erlaubnis verwalten | Antrag des Mieters als Vorgang erfassen, Prüfliste abarbeiten (berechtigtes Interesse nach Vertragsschluss, Teil oder ganze Wohnung, wichtiger Grund in der Person des Untermieters, Überbelegung, Zumutbarkeit) und Erlaubnis oder Ablehnung erzeugen. Eine pflichtwidrig verweigerte Erlaubnis kann Schadensersatz auslösen. | S | S | – | [22] [24] |
| Untermieter als Bewohner an der Einheit | Untermieter ohne Vertragsbeziehung zum Eigentümer mit Ein- und Auszugsdatum führen, damit die Personenzahl für personenbezogene Umlageschlüssel stimmt. | S | S | – | [25] [26] |
| Untermietzuschlag als Mietbestandteil | Zuschlag als eigene, an das Untermietverhältnis gekoppelte Position am Hauptmietvertrag führen. Er entsteht nicht automatisch, sondern nur, wenn die Erlaubnis dem Vermieter sonst unzumutbar wäre, und muss vereinbart sein. Bei preisgebundenem Wohnraum gelten stattdessen feste Sätze (2,50 EUR monatlich bei einer Person, 5 EUR bei zwei und mehr Personen). | K | K | – | [27] [28] |
| Gewinn- und Mietpreisprüfung der Untermiete | Untermiete der anteiligen Hauptmiete und den wohnungsbezogenen Aufwendungen gegenüberstellen; Hinweis bei Gewinn, weil der nach dem BGH-Urteil vom 28.01.2026 kein berechtigtes Interesse begründet (ab wann ein Gewinn vorliegt, ließ der BGH offen), und bei möglicher Überschreitung der Mietpreisbremse. | K | K | – | [29] [30] |
| Vorgang unerlaubte Untervermietung | Sachverhalt dokumentieren, Abmahnung mit Abhilfefrist erzeugen, Wiedervorlage setzen, Kündigung vorbereiten. | K | K | – | [31] [32] |
| Gewerbliche Zwischenvermietung | Hauptmietvertrag mit dem Zwischenmieter und dessen Endmietverträge an derselben Einheit verknüpfen. Soll der Zwischenmieter Wohnraum gewerblich zu Wohnzwecken weitervermieten (§ 565 BGB, nicht bei Gewerberaum), tritt bei Ende des Hauptmietvertrags der Eigentümer oder ein neuer Zwischenmieter in die Endmietverträge ein, einschließlich der Kautionen. | – | K | – | [33] [34] |

### Garagen und Stellplätze

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kündigung von Stellplatzverträgen | Beendigungstermin nach § 580a Abs. 1 Nr. 3 BGB oder nach vertraglicher Frist berechnen und das Kündigungsschreiben erzeugen. Ist der Stellplatz Teil eines einheitlichen Wohnraummietverhältnisses, vor der unzulässigen Teilkündigung warnen. | S | S | – | [35] [36] |
| Kaution und Nebenkosten für Stellplätze | Kaution beim eigenständigen Vertrag ohne Drei-Monatsmieten-Prüfung; Nebenkosten als Pauschale oder mit eigenem Abrechnungskreis, damit Stellplatzkosten nicht auf Mieter ohne Stellplatz umgelegt werden. | S | S | – | [37] [38] |
| Umsatzsteuer je Stellplatzvertrag | Kennzeichen je Vertrag: steuerfreie Nebenleistung (Stellplatz an denselben Mieter wie die Wohnung, räumlicher Zusammenhang), steuerpflichtig mit 19 % (Vermietung an Dritte) oder Kleinunternehmer. Die Umsatzgrenzen von 25.000 und 100.000 EUR (netto, ohne steuerfreie Wohnungsmieten) überwachen. | S | M | – | [39] [40] |
| Mietanpassung für Stellplätze | Beim eigenständigen Vertrag vereinbarte Staffeln oder Anpassungsklauseln ohne Mietspiegel- und Kappungsprüfung; beim einheitlichen Vertrag folgt der gesondert ausgewiesene Stellplatzanteil dem Wohnraumverfahren. | K | S | – | [41] [42] |
| Duplex-Parker: Einweisungsprotokoll | Vom Mieter bestätigtes Einweisungsprotokoll mit Bedienungsanleitung als Vertragsanlage; fehlende Einweisung kann den Vermieter haftbar machen. | K | K | – | [3] [43] |
| Zusatzvereinbarung für Wallbox | Vorlage für die Erlaubnis einer Mieter-Wallbox (Fachbetrieb, Kosten, Sicherheit, Rückbau) und das Abrechnungsmodell für den Ladestrom am Stellplatz. | K | K | – | [44] [45] |

### Mietanpassung, Kaution und Kündigung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Staffelmiete | Staffeln als Geldbeträge mit Stichtag; Prüfung des Mindestabstands von einem Jahr, automatische Anpassung der Sollmiete. | M | M | – | [46] [47] |
| Indexmiete | Verbraucherpreisindex pflegen oder abrufen, Veränderung berechnen, Jahresfrist prüfen, Erklärung in Textform mit altem und neuem Indexstand und neuem Betrag erzeugen; wirksam ab dem übernächsten Monat. | M | M | – | [48] [49] |
| Indexmiete: Dämpfungsregel vorbereiten | Nach der am 17.12.2026 beschlossenen Reform zählt in Gebieten mit abgesenkter Kappungsgrenze der Teil des Indexanstiegs über 3 % pro Jahr nur zur Hälfte (Index plus 5 % ergibt Miete plus 4 %). Dafür braucht es ein Gebietskennzeichen je Objekt und eine Stichtagslogik. Noch nicht in Kraft. | S | S | – | [50] [51] |
| Mieterhöhung bis zur Vergleichsmiete (§ 558 BGB) | Assistent prüft Wartefrist und Kappungsgrenze (20 % bzw. 15 % in drei Jahren), führt durch die Begründung und erzeugt das Verlangen in Textform; Zustimmungsfrist wird überwacht. | S | S | – | [52] [53] |
| Mietspiegel- und Vergleichsmietendaten | Ortsübliche Vergleichsmiete und Einordnungsmerkmale je Einheit hinterlegen und der aktuellen Miete gegenüberstellen. | K | K | – | [54] [55] |
| Modernisierungsmieterhöhung (§§ 559 ff. BGB) | Umlagefähige Kosten nach Abzug von Erhaltungsanteil und Förderung, 8 % Jahresumlage, Kappungsgrenze; Sonderregeln für Heizungstausch (§ 559e) und Wärmepumpen (§ 559f, neu seit 29.07.2026). | K | S | – | [56] [57] |
| Mietpreisbremse-Prüfung bei Neuvermietung | Zulässige Miete (Vergleichsmiete plus 10 %) berechnen, Vormiete und Ausnahmen dokumentieren, vorvertragliche Auskunft in Textform erzeugen. | S | S | – | [58] [59] |
| Kautionsverwaltung | Art (Barkaution, Sparkonto, Bürgschaft), Höhe mit Prüfung gegen drei Nettokaltmieten, Ratenplan, getrennte Anlage, Zinsen und Kautionsabrechnung bei Auszug. | M | M | – | [60] [61] |
| Kündigungserfassung mit Fristberechnung | Kündigung mit Zugangsdatum erfassen, Vertragsende nach Gesetz oder Vertrag berechnen, Bestätigung erzeugen, Sollstellungen beenden. | M | M | – | [62] [18] |
| Mieterwechsel-Ablauf | Geführter Ablauf von der Kündigungsbestätigung über Abnahme, Zwischenablesung und Kautionsabrechnung bis zur Neuvermietung. | S | S | – | [63] [64] |
| Fristen und Wiedervorlagen | Termine aus Vertragsdaten (Staffel, Indexprüfung, Vertragsende, Optionen, Zustimmungsfristen) plus manuelle Wiedervorlagen, mit Erinnerung und Zuständigkeit. | S | M | M | [6] [65] |
| Gewerbemietvertrag | Umsatzsteueroption mit Steuerausweis, Wertsicherungsklausel, Festlaufzeit und Verlängerungsoptionen. Die Indexklausel setzt eine Bindung von mindestens zehn Jahren voraus und unterliegt der AGB-Kontrolle. | – | M | – | [66] [67] |
| Wohnungsgeberbestätigung (§ 19 BMG) | Bestätigung mit den Pflichtangaben aus Vertrags- und Personendaten erzeugen; Frist zwei Wochen nach Einzug. Gesetzliche Pflicht des Vermieters, als Vorlage umsetzbar. Bei Untermiete ist der Hauptmieter Wohnungsgeber. | S | S | – | [68] [69] |
| Versioniertes Regelwerk für Rechtsparameter | Kappungsgrenzen, Fristen, Zinssätze und Stufenmodelle als stichtagsbezogen pflegbare Parameter statt fest im Code; Gebietskulissen mit Kennzeichen je Objekt (Mietpreisbremse, abgesenkte Kappungsgrenze). | S | S | S | [70] [50] |

## 3. Vermietungsprozess

Spezialisten wie Immomio und EverReal decken die ganze Kette von Inserat bis Vertrag ab. Für Privatvermieter reicht meist die Anbindung an ein Portal und eine Vertragsvorlage. Typische Fallstricke sind der Datenschutz bei der Selbstauskunft und das Signaturniveau. Die Vertragserstellung selbst steht als Kernfunktion in [Kategorie 2](#2-mietverträge-und-mietanpassung).

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Leerstandsübersicht | Leerstehende und gekündigte Einheiten mit Beginn, Dauer, Grund, Mietausfall und Vermarktungsstatus; Leerstandsquote je Objekt. | S | S | – | [71] [72] |
| Exposé und Inserat mit Portalschnittstelle | Inserat aus Stammdaten erzeugen und per OpenImmo oder Portal-API übertragen, einschließlich der Pflichtangaben aus dem Energieausweis. | K | S | – | [73] [74] |
| Interessentenverwaltung | Anfragen aus Portalen dem Inserat zuordnen, Dubletten erkennen, Status von Anfrage bis Zusage führen, Sammelabsagen. | K | S | – | [73] [75] |
| Digitale Mieterselbstauskunft | Online-Formular, das je Phase nur zulässige Angaben abfragt (Orientierungshilfe der Datenschutzkonferenz); Übernahme in die Mieterstammdaten bei Vertragsschluss. | K | S | – | [76] [77] |
| Bonitätsprüfung und Nachweise | Bonitäts- und Einkommensnachweise erst in der passenden Phase anfordern und das Ergebnis dokumentieren; optional Schnittstelle zu einer Auskunftei. | K | K | – | [78] [79] |
| Besichtigungstermine | Einzel- und Sammeltermine mit Zeitfenstern, Einladung per Klick, Zu- und Absagen, Erinnerungen. | K | K | – | [80] [73] |
| E-Signatur mit Formprüfung | Verträge und Protokolle digital unterzeichnen. Das System muss warnen, wenn nur die qualifizierte elektronische Signatur oder Papier genügt (Wohnraumvertrag über ein Jahr, Staffel- und Indexmiete, Kündigung). Für eigenständige Garagen- und Stellplatzverträge über ein Jahr genügt seit 01.01.2025 die Textform; ist der Stellplatz Teil des Wohnraummietvertrags, gilt dessen Schriftform. | K | K | K | [81] [82] |
| Digitales Wohnungsübergabeprotokoll | Mobile, offlinefähige Erfassung je Raum mit Mängeln, Fotos, Zählerständen, Schlüsseln und Unterschriften; Vorbefüllung aus den Stammdaten. | S | S | – | [83] [84] |

## 4. Buchhaltung und Zahlungsverkehr

Hier liegt der unverzichtbare Kern. Privatvermieter-Tools punkten mit Kontoabruf und automatischer Zuordnung, haben aber teils kein Rechnungswesen und keinen DATEV-Export. Profi-Systeme bieten doppelte Buchführung, EBICS und getrennte Buchungskreise.

### Mietenbuchhaltung und Zahlungsverkehr

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Automatische Sollstellung | Periodische Forderungen je Vertrag (Miete, Vorauszahlungen, Stellplatz, Hausgeld), anteilig bei Ein- und Auszug und bei Mietänderungen. | M | M | M | [85] [86] |
| Mieterkonto mit Verrechnungslogik | Personenkonto je Mietverhältnis mit getrennten Forderungsarten und druckbarem Kontoauszug; Teil- und Überzahlungen nach Tilgungsbestimmung oder gesetzlicher Reihenfolge verrechnen. | M | M | – | [87] [88] |
| Offene-Posten-Verwaltung | Unbezahlte Forderungen und Verbindlichkeiten je Mieter, Eigentümer und Lieferant mit Fälligkeit und Altersstruktur. | M | M | M | [85] [89] |
| Bankanbindung und Umsatzabruf | Umsätze per FinTS/HBCI, EBICS oder PSD2-Schnittstelle abrufen, zusätzlich Dateiimport im Format camt.053. PSD2-Zugriffe müssen alle 180 Tage erneuert werden, EBICS nicht. | M | M | M | [90] [91] |
| Automatischer Zahlungsabgleich | Bankumsätze anhand von Betrag, IBAN, Name und Verwendungszweck den Sollstellungen zuordnen, Regeln lernen, Unklares in eine Klärungsliste legen. | M | M | M | [84] [86] |
| Manuelle Zahlungserfassung | Zahlungen ohne Bankumsatz (bar, Verrechnung) erfassen und quittieren; einfachster Einstieg ohne Bankanbindung. | S | S | – | [84] |
| Abweichende Zahler | Jobcenter, Sozialamt oder Bürgen je Vertrag mit Teilbeträgen hinterlegen, damit der Abgleich Direktzahlungen dem richtigen Mieterkonto zuordnet. | S | S | – | [92] [93] |
| SEPA-Lastschrift mit Mandatsverwaltung | Mandate verwalten, Lastschriftdateien aus den Sollstellungen erzeugen, Vorabankündigung erstellen; bei Rücklastschrift den Posten automatisch wieder öffnen. | K | M | M | [94] [95] |
| Zahlungsläufe mit Freigabe | Zahlungsvorschläge aus fälligen Rechnungen, Eigentümerauszahlungen und Guthaben; Übergabe als Sammelauftrag, Freigabe durch berechtigte Person. | K | M | M | [96] [97] |
| Empfängerüberprüfung im Zahlungsverkehr | Seit 09.10.2025 gleichen Banken Name und IBAN ab. Die Software muss die Prüfergebnisse je Zahlung zurücklesen und Abweichungen vor der Freigabe anzeigen. | K | M | M | [98] [97] |
| Bankkontenabstimmung | Buchsaldo und Banksaldo je Konto gegenüberstellen, nicht abgestimmte Umsätze ausweisen, Anfangs- und Endbestand je Jahr dokumentieren. | – | S | M | [99] [100] |
| Virtuelle Kontonummern und Kontoeröffnung | Virtuelle IBAN je Mieter für nahezu vollständige automatische Zuordnung; Treuhand-, WEG- und Kautionskonten aus der Software eröffnen. | – | K | K | [95] [101] |
| Online-Zahlung im Portal | Offene Posten im Portal über einen Zahlungsdienstleister begleichen, mit Quittung. International Standard, in Deutschland selten. | K | K | – | [102] [103] |

### Mahnwesen und Rückstände

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Mehrstufiges Mahnwesen | Mahnlauf über alle überfälligen Posten mit Stufen, Fristen, Gebühren, Textvorlagen und Mahnsperre je Person. Für Privatvermieter genügt als Muss die einfache Mahnung aus dem Mieterkonto. | M | M | M | [104] [105] |
| Verzugszinsberechnung | Taggenaue Zinsen auf Basis des Basiszinssatzes: fünf Prozentpunkte darüber bei Verbrauchern, neun bei Gewerbe. | K | S | S | [106] [107] |
| Rückstandsüberwachung mit Kündigungsschwelle | Warnung, sobald die gesetzlichen Schwellen für eine Kündigung wegen Zahlungsverzugs erreicht sind; Forderungsaufstellung nach Monaten und Forderungsarten für Anwalt oder Mahnbescheid. | S | S | – | [108] [109] |
| Schonfristzahlung im Kündigungsablauf | Fristlauf und Eingang der Nachzahlung nach einer Verzugskündigung überwachen. Die am 17.12.2026 beschlossene Reform lässt die Schonfristzahlung einmalig auch die ordentliche Kündigung heilen, laut Berichten nicht bei Kleinvermietern mit höchstens drei Wohnungen außerhalb von Gebieten mit abgesenkter Kappungsgrenze. Noch nicht in Kraft. | K | S | – | [110] [111] |
| Übergabe an Inkasso, Anwalt oder Mahnverfahren | Forderungsaufstellung samt Belegen exportieren; Titel, Kosten und Vollstreckungsstand am Konto nachhalten. | K | K | K | [112] [113] |

### Eingangsrechnungen und Buchführung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Eingangsrechnungsbuch mit Umlagezuordnung | Rechnungen mit Belegbild, Objekt, Kostenart, Leistungszeitraum und Kennzeichen umlagefähig oder nicht erfassen, damit sie ohne Doppelerfassung in die Abrechnungen fließen. | M | M | M | [89] [114] |
| E-Rechnungs-Empfang | XRechnung und ZUGFeRD annehmen, prüfen, lesbar darstellen, in die Buchung übernehmen und die Originaldatei unveränderbar archivieren. Für den Empfang genügt rechtlich ein E-Mail-Postfach; aufbewahren müssen auch Privatvermieter die Rechnung im strukturierten Original. | S | M | M | [115] [116] |
| E-Rechnungs-Ausgang | E-Rechnungen und Miet-Dauerrechnungen für optierte Gewerbemieten erzeugen, Neuausstellung bei Änderung der Pflichtangaben; ebenso eigene Rechnungen des Verwalters an unternehmerische Kunden, etwa die Vergütung an die Gemeinschaft. Bei Vermietung nur mit Umsatzsteueroption nötig, dort Muss. | – | M | S | [117] [118] |
| Rechnungsfreigabe im Vier-Augen-Prinzip | Sachliche Prüfung und Freigabe mit Betragsgrenzen und Protokoll; geänderte Bankverbindungen und mögliche Dubletten werden markiert. | – | S | S | [119] [120] |
| Buchführungsart je Buchungskreis | Doppelte Buchführung für professionelle Verwaltung; zahlungsbasierte Sicht (Zufluss und Abfluss) für Privatvermieter und die WEG-Jahresabrechnung, möglichst aus denselben Buchungen. | M | M | M | [121] [122] |
| Musterkontenrahmen und Buchungsvorlagen | Anpassbare Kontenrahmen je Verwaltungsart mit Zuordnung zu SKR 03/04 für den Export; Dauerbuchungen. | – | M | M | [6] [123] |
| Getrennte Buchungskreise und Bankkonten | Eigener Buchungskreis je Objekt, Eigentümer oder WEG mit zugeordneten Konten; Fremdgelder strikt vom Vermögen des Verwalters getrennt. | – | M | M | [124] [125] |
| GoBD-konforme Buchung | Buchungen festschreiben, Korrektur nur per Storno, Änderungen protokollieren, Belege unveränderbar mit der Buchung verknüpfen. | S | M | M | [126] [127] |
| DATEV-Export | Buchungsstapel je Objekt und Zeitraum mit Kontenmapping und Belegbildern; nicht gemappte Konten vor dem Export melden. | K | M | M | [128] [129] |
| Darlehensverwaltung | Darlehen je Objekt mit Tilgungsplan, Trennung in Zins und Tilgung, Restschuld im Zeitverlauf. | K | K | K | [130] [131] |
| Budget- und Liquiditätsplanung | Einnahmen, laufende Kosten und Maßnahmen je Objekt planen, Liquiditätsvorschau, Vergleich Plan gegen Ist. | K | K | S | [132] [133] |

## 5. Steuern und Auswertungen

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Anlage-V-Auswertung je Objekt | Einnahmen und Werbungskosten je Objekt nach Zahlungszeitpunkt in der Struktur der Anlage V, mit Export für Steuersoftware oder Steuerberater. Für Privatvermieter ein zentrales Kaufargument. | M | S | – | [85] [134] |
| AfA- und Anlagenverzeichnis | Anschaffungskosten, Abschreibungsart und Restwerte für Gebäude, Einbauküchen und Möbel; Übernahme der Jahres-AfA in die Anlage-V-Auswertung. | S | K | – | [135] [136] |
| Feststellungserklärung für Grundstücksgemeinschaften | Gemeinschaftliche Einkünfte und Werbungskosten für mehrere Beteiligte aufbereiten, Sonderwerbungskosten einzelnen zuordnen. | K | K | – | [137] [8] |
| Umsatzsteuer bei Gewerbe- und Mischobjekten | Steuerpflicht je Einheit oder Vertrag, Ausweis von Netto, Steuer und Brutto, Steuerschlüssel für Eingangsrechnungen, Auswertung für die Voranmeldung. | – | M | – | [138] [139] |
| Vorsteueraufteilung und Berichtigung | Vorsteuer bei Mischobjekten nach Flächen- oder Umsatzschlüssel aufteilen, Optionsfähigkeit je Mieter prüfen, Berichtigungszeiträume nach § 15a UStG überwachen. | – | K | – | [140] [141] |
| Ausweis nach § 35a EStG | Begünstigte Kostenanteile (Arbeits-, Maschinen- und Fahrtkosten) bei der Rechnungserfassung kennzeichnen und je Mieter oder Eigentümer ausweisen: in der Betriebskostenabrechnung, in der Jahresabrechnung oder als Bescheinigung. | S | S | S | [142] [143] |
| Zinserträge und Kapitalertragsteuer der WEG aufteilen | Erträge aus Rücklagenkonten und einbehaltene Steuer je Eigentümer ausweisen. | – | – | S | [144] [145] |
| Finanz-Dashboard | Cashflow, Einnahmen und Ausgaben, Rendite, Leerstandsquote, Rückstände und Mietausfall je Objekt und Portfolio. | S | S | S | [146] [147] |
| Standardberichte und Eigentümer-Reporting | Sollstellungs- und Mieterliste, Rückstandsliste, Journal, Konten- und Saldenlisten, Einnahmen-Ausgaben-Übersicht; periodische Eigentümerberichte; Export als PDF, Excel, CSV. | M | M | M | [109] [148] |
| Frei konfigurierbare Auswertungen | Eigene Listen aus Stamm- und Bewegungsdaten zusammenstellen und exportieren. | K | S | S | [149] [150] |

## 6. Betriebs- und Heizkostenabrechnung

Fachlich der anspruchsvollste Bereich: regelkonforme Verteilung, formell prüfbares Dokument, Fristenüberwachung. Typische Fehler ohne Software sind falsche Umlageschlüssel, nicht umlagefähige Kosten, vergessene Zeitanteile bei Mieterwechsel und Leerstandskosten, die auf die übrigen Mieter verteilt werden [151].

### Kostenarten und Verteilung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kostenartenkatalog nach § 2 BetrKV | Vorangelegte Kostenarten Nr. 1 bis 17, erweiterbar; jede Buchung trägt das Kennzeichen umlagefähig oder nicht (Verwaltung, Instandhaltung). | M | M | – | [152] [153] |
| Umlagevereinbarung je Mietvertrag | Je Vertrag hinterlegen, welche Kostenarten und Schlüssel vereinbart sind; nicht vereinbarte Positionen werden für diesen Mieter nicht umgelegt. | M | M | – | [154] [155] |
| Periodengerechte Abgrenzung | Je Kostenart Leistungs- oder Abflussprinzip wählbar; für Heiz- und Warmwasserkosten ist das Leistungsprinzip zwingend. | M | M | M | [114] [156] |
| Konfigurierbare Umlageschlüssel | Wohnfläche (gesetzlicher Standard im Mietrecht), Miteigentumsanteile (gesetzlicher Standard in der WEG), Personen, Einheiten, Verbrauch, Festbetrag oder Direktzuordnung, je Kostenart und Objekt. | M | M | M | [157] [158] |
| Vorwegabzug für gemischt genutzte Objekte | Kosten, die Gewerbeeinheiten überproportional verursachen, vorab herausrechnen; Abrechnungskreise für Wohnen und Gewerbe. | K | S | – | [159] [160] |
| Taggenaue Abrechnung bei Mieterwechsel | Zeitabhängige Kosten taggenau, verbrauchsabhängige nach Zwischenständen aufteilen; eigene Abrechnung für Vor- und Nachmieter. | M | M | – | [136] [161] |
| Leerstand als eigene Abrechnungspartei | Leerstehende oder selbstgenutzte Einheiten erhalten ihren Kostenanteil zulasten des Eigentümers; keine Umverteilung auf die übrigen Mieter. | M | M | – | [162] [163] |
| Gewerbliche Nebenkostenabrechnung | Bei Umsatzsteueroption Abrechnung netto mit Umsatzsteuerausweis; frei vereinbarte Kostenarten außerhalb der BetrKV (Verwaltung, Center-Management) mit konkreter Bezeichnung und Kostendeckel. | – | S | – | [164] [165] |

### Zähler und Heizkosten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Heizkostenabrechnung | Eigene Abrechnung mit Grund- und Verbrauchsanteil (50 bis 70 % nach Verbrauch) oder Übernahme der Einzelergebnisse des Messdienstleisters. | M | M | M | [166] [136] |
| Pflichtangaben nach § 6a HeizkostenV | Energieträgermix, Steuern und Abgaben, Entgelte für Messausstattung, witterungsbereinigter Vorjahresvergleich, Vergleich mit einem Durchschnittsnutzer. | M | M | M | [167] [168] |
| Unterjährige Verbrauchsinformation | Monatliche Verbrauchswerte aus fernablesbaren Geräten per Portal, App, E-Mail oder Brief bereitstellen; Nutzer aktiv benachrichtigen und den Zeitpunkt protokollieren. Ab 2027 praktisch flächendeckend. | S | M | S | [169] [167] |
| Zwischenablesung und Ersatzverteilung | Bei Nutzerwechsel Zwischenablesung anstoßen; fehlt sie, nach Gradtagszahlen oder zeitanteilig verteilen; Schätzung bei Geräteausfall kennzeichnen. | S | S | S | [170] [9] |
| Brennstoffbestandsführung | Anfangsbestand, Lieferungen und Endbestand für Heizöl, Pellets oder Flüssiggas; Endbestand wird Anfangsbestand der Folgeperiode. | S | S | S | [171] [172] |
| Wärmepumpen abrechnen | Strom der Wärmepumpe als Heizkostenart führen und über Wärmemengenzähler verteilen. | S | S | S | [173] [174] |
| CO2-Kostenaufteilung | Wohngebäude: Zehn-Stufen-Modell nach CO2-Ausstoß je Quadratmeter. Nichtwohngebäude: hälftige Teilung. Neu: Für Heizungen nach § 43 GModG kommt laut Sekundärquellen ab 2028 ein zweiter Rechenweg mit pauschaler Halbteilung, der auch Gasnetzentgelte erfasst. Ausweis in der Abrechnung, sonst 3 % Kürzungsrecht. | M | M | S | [175] [176] |
| Erstattung für selbstversorgende Mieter | Bei Gasetagenheizung eingereichte Lieferantenrechnungen erfassen, Vermieteranteil berechnen und erstatten; Frist zwölf Monate. | S | S | – | [177] [178] |

### Abrechnung, Versand und Einwendungen

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Abrechnungsdokument mit Mindestangaben | Gesamtkosten je Kostenart, erläuterter Schlüssel, eigener Anteil, Vorauszahlungen und Saldo; Vorwegabzüge und Zeitanteile offen ausgewiesen. | M | M | – | [179] [151] |
| Überwachung der Abrechnungsfrist | Fristende zwölf Monate nach Periodenende je Objekt berechnen und mit Ampel überwachen; maßgeblich ist der Zugang beim Mieter. | M | M | – | [180] [151] |
| Plausibilitätsprüfung vor Freigabe | Vorjahresvergleich je Kostenart, fehlende Zählerstände, Summendifferenzen und nicht vereinbarte Kostenarten melden. | S | S | S | [181] [172] |
| Anpassung der Vorauszahlungen | Vorschlag je Mieter aus dem Abrechnungsergebnis, Erklärung in Textform, Anpassung der Sollstellung; kein pauschaler Sicherheitszuschlag. | S | S | – | [182] [183] |
| Verbuchung im Mieterkonto | Nachzahlungen und Guthaben mit Fälligkeit buchen und mit Zahlungen abgleichen. | S | M | – | [151] [158] |
| Korrekturabrechnung mit Versionierung | Versandte Abrechnungen festschreiben; Korrektur als neue Version mit Differenzbuchung. Warnung, wenn die Nachforderung nach Fristablauf das ursprüngliche Ergebnis übersteigt. | S | S | – | [184] [185] |
| Versand mit Zugangsdokumentation | Stapelversand per Brief, E-Mail oder Portal; Versandart, Datum und Zugangsnachweis je Mieter speichern. Das allgemeine Versandprotokoll für alle übrigen Schreiben steht in [Kategorie 10](#10-dokumente-vorlagen-und-schriftverkehr). | M | M | – | [186] [187] |
| Digitale Belegeinsicht | Belege einer Abrechnung bündeln und auf Anforderung über Portal oder befristeten Link bereitstellen. Seit 2025 bei Wohnraum zulässig; bei Gewerbe nur mit Vereinbarung. | S | S | – | [188] [189] |
| Einwendungsmanagement | Einwendungen als Vorgang mit Eingangsdatum, Kostenart, Status und Antwort; Ende der Zwölf-Monats-Frist berechnen. | K | S | – | [180] [187] |

### Besondere Kostenarten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kabel-TV-Sperre und Glasfaserentgelt | Laufende TV- und Breitbandentgelte sind seit 01.07.2024 nicht mehr umlagefähig. Das Glasfaserbereitstellungsentgelt als eigene Kostenart mit Jahres- und Gesamtobergrenze führen (Werte per Parameter: geltend 60 EUR je Jahr und 540 EUR gesamt; eine Novelle hat der Bundestag am 17.12.2026 beschlossen, sie ist noch nicht verkündet). | S | S | S | [190] [191] |
| Grundsteuer | Bescheide je Objekt und Jahr hinterlegen, Umlage gegen den festgesetzten Betrag prüfen, Nachveranlagungen dem richtigen Jahr zuordnen. | S | S | – | [192] [193] |
| Mieterstrom und Gebäudestrom | Strom aus Photovoltaik außerhalb der Betriebskostenabrechnung als eigenes Abrechnungsverhältnis führen oder per Schnittstelle von Spezialdiensten übernehmen. | K | K | K | [194] [195] |
| Ladeinfrastruktur | Ladepunkte Stellplätzen und Nutzern zuordnen, Verbräuche übernehmen, vom Allgemeinstrom abziehen und nutzerbezogen abrechnen. | K | K | K | [196] [197] |

## 7. WEG-Verwaltung

WEG-Verwaltung ist fachlich ein eigenes Produkt. Der Pflichtkern folgt aus § 28 WEG (Wirtschaftsplan, Jahresabrechnung, Vermögensbericht), § 24 WEG (Einberufung, Niederschrift, Beschluss-Sammlung) und §§ 23, 25 WEG (Versammlung, Umlaufbeschluss, Stimmrecht). Die Priorität gilt hier nur für WEG-Verwalter.

### Stammdaten und Kostenverteilung

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Eigentümer- und Einheitenstamm mit Miteigentumsanteilen | Eigentümer (auch mehrere je Einheit), Miteigentumsanteile, Flächen und Stimmrechte je Sondereigentumseinheit. | M | [198] [199] |
| Teilungserklärung als strukturierte Stammdaten | Miteigentumsanteile, Sondernutzungsrechte, Stimmrechtsregelung und abweichende Kostenverteilung beim Anlegen einer Gemeinschaft übernehmen. | S | [200] |
| Verteilerschlüssel mit Beschlussbezug | Schlüssel je Kostenart, per Beschluss änderbar, mit Beschlussreferenz und Stichtag historisiert. | M | [201] [202] |
| Untergemeinschaften und Abrechnungskreise | Kosten und Rücklagen hausweise führen; trotzdem eine einheitliche Jahresabrechnung der Gesamtgemeinschaft. | S | [203] [204] |
| Eigentümerwechsel-Assistent | Wechsel zum Datum der Grundbuchumschreibung; Sollstellungen, Sonderumlagen und Abrechnungsspitze treffen den Eigentümer, der bei Fälligkeit eingetragen ist. | M | [205] [206] |

### Wirtschaftsplan, Hausgeld und Rücklagen

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Wirtschaftsplan mit Vorschussberechnung | Voraussichtliche Einnahmen und Ausgaben, Anteil je Einheit, Rücklagenzuführung; Beschlussvorlage für die Vorschüsse. | M | [207] [208] |
| Hausgeld-Sollstellung aus dem Beschluss | Periodische Sollstellungen je Eigentümerkonto, getrennt nach Bewirtschaftung und Rücklage. | M | [209] [210] |
| Sonderumlagen | Gesamtbetrag, Schlüssel, Einzelbeträge und Fälligkeit oder Raten; automatische Sollstellung und Ausweis in der Jahresabrechnung. | M | [211] [212] |
| Rücklagenverwaltung mit Soll und Ist | Erhaltungsrücklage und weitere Rücklagen getrennt mit Anfangsbestand, tatsächlichen Zuführungen, Entnahmen und Endbestand; geschuldete Beiträge zusätzlich ausweisen. | M | [213] [214] |
| Eigene Bankkonten je Gemeinschaft | Konten lauten auf die Gemeinschaft als Inhaberin, nicht auf den Verwalter; strikt getrennt gebucht. | M | [125] [124] |
| Forderungsaufstellung für Klage und Zwangsversteigerung | Hausgeldrückstände je Eigentümer nach Zeiträumen aufstellen, für die gerichtliche Durchsetzung und die Anmeldung in der Zwangsversteigerung. | M | [105] [215] |

### Jahresabrechnung und Berichte

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Jahresabrechnung mit Gesamt- und Einzelabrechnung | Reine Einnahmen-Ausgaben-Rechnung des Kalenderjahres; Einzelabrechnungen verteilen nach den hinterlegten Schlüsseln. | M | [207] [216] |
| Abrechnungsspitze als Beschlussvorlage | Differenz zwischen Vorschuss-Soll und Kostenanteil je Einheit; beschlossen werden seit der Reform 2020 nur Nachschüsse oder die Anpassung der Vorschüsse. | M | [217] [218] |
| Vermögensbericht | Stand der Rücklagen und Aufstellung des wesentlichen Gemeinschaftsvermögens, jedem Eigentümer bereitzustellen. | M | [219] [207] |
| Heizkosten in der WEG-Abrechnung | Verbrauchsabhängige Verteilung in den Einzelabrechnungen, tatsächliche Zahlungen in der Gesamtabrechnung; Abgrenzung ausweisen. | M | [220] [221] |
| Kostenzuordnung bei baulichen Veränderungen | Kosten einem abweichenden Kreis kostentragender Eigentümer zuordnen; dafür das Abstimmungsverhalten je Eigentümer speichern. | S | [222] [223] |

### Eigentümerversammlung und Beschlüsse

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Einladungsmanagement | Einladung in Textform mit Tagesordnung und Anlagen; Kontrolle der Einberufungsfrist (soll mindestens drei Wochen betragen), Versanddokumentation. | M | [224] [225] |
| Beschlussvorlagen und Tagesordnungs-Bausteine | Anpassbare Texte für wiederkehrende Punkte; Zahlen aus Wirtschaftsplan und Abrechnung werden eingesetzt. | S | [226] [225] |
| Vollmachten und Vertretung | Stimmrechtsvollmachten in Textform je Versammlung erfassen und bei Anwesenheit und Abstimmung berücksichtigen. | S | [227] [199] |
| Anwesenheit und Abstimmung | Anwesenheit erfassen, Ergebnis je Beschluss nach Kopf-, Objekt- oder Wertprinzip und für qualifizierte Mehrheiten berechnen. | M | [228] [229] |
| Hybride und virtuelle Versammlung | Online-Teilnahme mit Rede- und Stimmrecht; Gestattungsbeschlüsse mit Laufzeit verwalten, Präsenzpflicht der Übergangsregel bis 2028 beachten. | S | [230] [231] |
| Niederschrift mit Unterschriften-Ablauf | Protokoll mit Beschlusswortlaut, Ergebnis und Verkündung; erforderliche Unterschriften digital oder auf Papier einholen. | M | [224] [228] |
| Digitaler Umlaufbeschluss | Abstimmung in Textform über Portal oder E-Mail mit Frist und Ergebnisfeststellung; Allstimmigkeit oder vorab beschlossene Mehrheit für einen einzelnen Gegenstand. | S | [232] [233] |
| Beschluss-Sammlung | Beschlüsse und Urteilsformeln fortlaufend nummeriert mit Wortlaut, Ort und Datum; Vermerke zu Anfechtung und Aufhebung; Einsicht für Eigentümer. | M | [224] [234] |
| Beschlussumsetzung verfolgen | Aus Beschlüssen Aufgaben, Aufträge und Fristen ableiten; Umsetzungsstand für Beirat und Eigentümer sichtbar. | K | [228] [235] |
| Anträge auf bauliche Veränderungen | Anträge auf Balkonkraftwerk, Wallbox, Barriereabbau oder Einbruchschutz mit Status und Auflagen führen und als Tagesordnungspunkt vorschlagen. | S | [236] [237] |

### Beirat und Verwalterorganisation

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Digitale Belegprüfung für den Beirat | Beiräte sehen Rechnungen, Belege und Kontoauszüge online ein und dokumentieren Prüfvermerke. | S | [238] [239] |
| Verwalterbestellung und Vertragslaufzeiten | Bestellungsbeschluss, Zeitraum und Vertrag je Gemeinschaft; Erinnerung an das Ende und das Zeitfenster für die Wiederbestellung. | S | [240] [241] |
| Verwaltervergütung abrechnen | Grundvergütung je Einheit automatisch buchen, Sondervergütungen leistungsbezogen erfassen und bei Bedarf einzelnen Eigentümern zuordnen. | S | [242] [243] |
| Nachweise für Zertifizierung und Weiterbildung | Zertifikate nach § 26a WEG und Weiterbildungsstunden (20 Stunden in drei Jahren) je Person erfassen und an das Fristende erinnern. | K | [244] [245] |

Sollstellung, Lastschrift, Zahlungsabgleich, Mahnwesen und getrennte Buchungskreise stehen mit eigener WEG-Priorität in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr). Das Eigentümerportal steht in [Kategorie 9](#9-kommunikation-portale-und-vorgangsmanagement), der Ausweis nach § 35a EStG in [Kategorie 5](#5-steuern-und-auswertungen).

## 8. Sondereigentumsverwaltung und Eigentümerabrechnung

Bei der Sondereigentumsverwaltung (SEV) verwaltet der Verwalter eine vermietete Eigentumswohnung für deren Eigentümer. Zentral ist die Brücke zwischen der Abrechnung der Gemeinschaft und der Betriebskostenabrechnung des Mieters. Die Priorität gilt für Verwalter, die für Dritte vermieten.

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Kombiniertes WEG- und SEV-Objektmodell | Dieselbe Einheit in der WEG (Eigentümer gegenüber Gemeinschaft) und in der SEV (Eigentümer gegenüber Mieter) führen; Mietkonto, WEG-Konto und Rücklagenkonto bleiben getrennt. | M | [123] [246] |
| Übernahme der WEG-Einzelabrechnung in die Mieterabrechnung | Positionen als umlagefähig oder nicht kennzeichnen, mit dem Mietvertrag abgleichen und, wenn dort nichts anderes vereinbart ist, mit dem Schlüssel der Gemeinschaft an den Mieter weitergeben. Warnung, wenn die WEG-Abrechnung fehlt: Die Zwölf-Monats-Frist läuft trotzdem. | M | [247] [248] |
| Eigentümerabrechnung mit Auszahlung | Mieteinnahmen, Hausgeld, Verwaltervergütung und sonstige Ausgaben je Eigentümer und Zeitraum abrechnen; Überschuss als Auszahlung vorschlagen, Unterdeckung anfordern. | M | [123] [210] |

Getrennte Buchungskreise und Konten je Eigentümer stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr), das Eigentümer-Reporting in [Kategorie 5](#5-steuern-und-auswertungen).

## 9. Kommunikation, Portale und Vorgangsmanagement

Telefon (82 %), Brief (66 %) und E-Mail (58 %) dominieren den Kontakt zwischen Mietern und Verwaltung; Portale und Apps nutzt 1 %, vor allem weil sie nicht angeboten werden [249]. Portal und App gehören bei Software für Verwalter trotzdem zum erwarteten Standard. Weil die meisten Mieter sie nicht nutzen, müssen Telefon, Brief und E-Mail gleichwertig im selben Vorgang landen. In einer Ausschreibung für über 5.000 Einheiten war das Online-Portal im WEG-Teil zwingend [200]; die Lückenanalyse hält das Eigentümerportal deshalb für ein Muss. Die Tabelle führt es als Soll, weil es keine gesetzliche Pflicht gibt.

### Portal und App für Mieter und Eigentümer

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Dokumente im Portal | Abrechnungen, Verträge, Protokolle und Schreiben je Mietverhältnis oder Eigentümer abrufbar; Benachrichtigung bei neuen Dokumenten. | K | S | S | [84] [250] |
| Schadens- und Anliegenmeldung mit Status | Geführte Meldung mit Kategorie, Ort und Fotos; Bearbeitungsstand und Termine sichtbar. Meistgenutzte Portalfunktion. | K | S | S | [1] [251] |
| Mietkonto und Zahlungsübersicht | Kontostand, Sollstellungen, Zahlungen und offene Posten einsehen. | K | S | S | [252] [253] |
| Stammdaten und Anträge selbst pflegen | Kontaktdaten und Bankverbindung ändern, SEPA-Mandat erteilen, Standardanträge stellen; Änderungen laufen über eine Freigabe. | K | S | S | [1] [254] |
| Eigentümer- und Beiratsportal | Verwaltungsunterlagen, Protokolle und Beschluss-Sammlung online; erweiterte Leserechte für Beiräte. | – | S | S | [235] [255] |
| Zählerstand melden | Zählerstand per App mit Foto erfassen; Plausibilisierung, optional Bilderkennung. | K | K | – | [256] [257] |
| Sichtbarkeit der Portalinhalte je Rolle | Je Dokument, Vorgang und Nachricht festlegen, was Mieter, Eigentümer, Beiräte und Dienstleister sehen. Muss, sobald ein Portal angeboten wird. Interne Benutzerrollen und Audit-Log stehen in [Kategorie 14](#14-plattform-sicherheit-und-datenschutz). | M | M | M | [258] [259] |
| Benachrichtigungen | Push und E-Mail bei neuen Dokumenten, Terminen und Statuswechseln; Kanal und Häufigkeit einstellbar. | S | S | S | [1] [84] |
| Barrierefreiheit | Bedienbar mit Tastatur und Screenreader, Erklärung zur Barrierefreiheit. Ob ein Mieterportal unter das Barrierefreiheitsstärkungsgesetz fällt, hängt vom Einzelfall ab (Vertragsabschluss online). | S | S | S | [260] [261] |
| Mehrsprachigkeit | Portal, App und Systembenachrichtigungen in mehreren Sprachen, Sprache je Nutzer. | K | K | K | [262] [263] |
| Eigenes Branding | Logo, Farben und Absender der Verwaltung in Portal, E-Mails und Schreiben. | – | K | K | [264] |

### Vorgangsmanagement

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Zentrales Vorgangs- und Ticketsystem | Jedes Anliegen als Vorgang mit Objekt-, Einheiten- und Personenbezug, Status, Priorität und Verlauf; Vorlagen und Checklisten je Vorgangsart. | K | S | S | [265] [266] |
| Eingang aus allen Kanälen | E-Mail, Portal, Telefon und Messenger landen in einer gemeinsamen Inbox und werden zum Vorgang; Absender werden Kontakt und Einheit zugeordnet. | – | S | S | [267] [1] |
| Regelbasierte Abläufe | Eingang bestätigen, Zuständige informieren, Status setzen, Meldende auf dem Laufenden halten; Überfälliges hervorheben. | – | S | S | [268] [269] |
| Zuständigkeiten und Vertretung | Automatische Zuweisung nach Objekt, Vorgangsart und Team; Vertretung bei Abwesenheit; interne Notizen. | – | S | S | [270] [267] |
| Priorisierung, Notfall-Routing und Eskalation | Dringlichkeitsstufen mit Reaktionsfristen; Notfälle an Bereitschaft oder Notdienst; Eskalation bei Fristüberschreitung. | – | K | K | [235] [271] |
| Kalender mit Terminbuchung | Termine mit Objekt- und Vorgangsbezug, Outlook-Synchronisation, Online-Buchung freier Zeitfenster. | K | K | K | [65] [267] |
| Einwilligung zur Datenweitergabe an Handwerker | Bei der Schadensmeldung abfragen und dokumentieren, ob Telefonnummer und E-Mail an den Handwerker gehen dürfen. | K | S | S | [272] [266] |

### Kanäle

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| E-Mail-Integration mit Team-Postfach | Postfächer anbinden; E-Mails Objekt, Person und Vorgang zuordnen, im Team sichtbar, Antworten mit Textbausteinen. | K | S | S | [267] [86] |
| Telefonie-Integration | Bei eingehenden Anrufen öffnet sich die Kontaktakte; Anrufe werden mit Zeit und Notiz protokolliert. | – | K | K | [273] [274] |
| Direktnachrichten und Chat | Nachrichten im Portal mit Bezug zu Einheit oder Vorgang, abgelegt in der Kontakthistorie. | K | K | K | [275] [276] |
| Messenger-Anbindung | WhatsApp-Nachrichten über die Business-Plattform in der gemeinsamen Inbox; nur mit Einwilligung. | K | K | – | [267] [277] |
| Rundnachrichten bei Störungen | Alle Betroffenen eines Hauses per Push, E-Mail oder SMS informieren, etwa bei Wasserabstellung. | K | K | K | [278] [84] |
| Digitales Schwarzes Brett und Umfragen | Aushänge und Termine je Objekt; Stimmungsbilder per Umfrage, klar getrennt von rechtsverbindlichen Beschlüssen. | K | K | K | [279] [235] |

## 10. Dokumente, Vorlagen und Schriftverkehr

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Strukturierte Dokumentenablage | Digitale Objekt- und Mieterakte mit Dokumentarten, Schlagworten und Mehrfachzuordnung; Upload per Scan, E-Mail oder App-Foto; eigene Ordner. | M | M | M | [280] [281] |
| Vorlagen und Serienbriefe | Vorlagenbibliothek mit Platzhaltern und Briefkopf für Mieterhöhung, Mahnung, Bestätigungen und Ankündigungen; Ablage jedes Schreibens in der Akte. | M | M | M | [282] [283] |
| Bescheinigungen aus dem Mieterkonto | Mietschuldenfreiheit, Mietbescheinigung und Zahlungsbestätigung auf Knopfdruck aus Vertrags- und Kontodaten. | S | S | – | [284] [285] |
| Archiv mit Aufbewahrungsfristen | Unveränderbare, versionierte Ablage mit Frist je Dokumentart (acht Jahre Buchungsbelege, zehn Jahre Bücher und Abschlüsse, sechs Jahre Geschäftsbriefe) und Löschvorschlag. In der WEG-Verwaltung sind Beschluss-Sammlung, Niederschriften und Teilungserklärung dauerhaft aufzubewahren und vom Löschvorschlag auszunehmen. | S | M | M | [286] [287] |
| Versandkanal je Empfänger und Dokumenttyp | Bevorzugten Kanal und Zustimmung zur elektronischen Korrespondenz hinterlegen; Serienversand teilt automatisch auf; Warnung bei Dokumenten mit Schriftform. | S | S | S | [288] [289] |
| Versand- und Zugangsprotokoll | Versandzeit, Kanal, Empfänger und Abruf oder Zustellbeleg unveränderbar speichern; fristgebundene Sendungen ohne Nachweis markieren. Für Betriebskostenabrechnungen ist der Zugangsnachweis Muss, siehe [Kategorie 6](#6-betriebs--und-heizkostenabrechnung). | S | S | S | [290] [291] |
| Hybridpost | Schreiben per Schnittstelle an einen Druck- und Versanddienst übergeben, auch als Einschreiben; Status und Kosten je Sendung. | K | S | S | [292] [293] |
| Texterkennung und Volltextsuche | Eingehende Dokumente per Texterkennung durchsuchbar machen; Volltextsuche über alle Dokumente. Automatische Klassifizierung und Zuordnung stehen in [Kategorie 13](#13-ki-und-automatisierung). | K | K | K | [267] [294] |

## 11. Instandhaltung, Technik und Dienstleister

Rückgrat ist die Kette Meldung → Vorgang → Angebot und Auftrag → Rückmeldung → Rechnung → Abschluss. Professionelle Systeme decken sie ab, oft über Zusatzplattformen; Lösungen für Privatvermieter sind hier dünn [84]. Die Prüfpflichten sind auf viele Regelwerke verteilt und werden oft noch in Excel geführt [295].

### Aufträge und Dienstleister

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Dienstleister- und Handwerkerdatenbank | Stammdaten mit Gewerken, Objektzuordnung, Konditionen und Historie aller Beauftragungen. | S | S | S | [296] [297] |
| Auftragsvergabe aus dem Vorgang | Auftrag mit Objekt, Beschreibung, Fotos und Kontaktdaten erzeugen und elektronisch übermitteln; Status läuft zurück. | K | S | S | [296] [266] |
| Angebotseinholung und Preisspiegel | Anfragen an mehrere Dienstleister, Gegenüberstellung, Übernahme des angenommenen Angebots in den Auftrag. Seit dem BGH-Urteil vom 27.03.2026 nicht starr erzwingen, aber als Entscheidungsgrundlage dokumentieren. | – | S | S | [298] [299] |
| Rechnungseingang zum Auftrag | Rechnungen (PDF und E-Rechnung) dem Auftrag zuordnen; Prüfung, Freigabe und Buchung stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr). | – | S | S | [300] [301] |
| Handwerkerportal oder -App | Dienstleister nehmen Aufträge digital an, melden Termin und Erledigung zurück und reichen die Rechnung im Vorgang ein. | – | K | K | [298] [302] |
| Rahmenverträge und Freigabegrenzen | Regeln, bis zu welcher Auftragshöhe ohne Rückfrage beauftragt wird; optional legen Dienstleister Kleinaufträge selbst an. | – | K | K | [303] [298] |
| Wartungs- und Dienstleisterverträge | Verträge mit Leistungsumfang, Kosten, Laufzeit und Kündigungsfrist; Erinnerung vor Fristablauf. | S | S | S | [304] [305] |

### Wartung, Prüffristen und Betreiberpflichten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Prüf- und Wartungsfristenkalender je Anlage | Jede Pflicht mit Intervall, Fälligkeit, Verantwortlichem und Prüfprotokoll an Objekt oder Anlage; Erinnerung vor Fälligkeit. | K | S | S | [295] [1] |
| Vorkonfigurierter Pflichtenkatalog | Vorlagen mit typischen Pflichten und Intervallen (Legionellen, Aufzug, Rauchwarnmelder, Spielplatz, Feuerstättenschau, Heizungsprüfung), je Objekt aktivierbar; muss bei Rechtsänderungen gepflegt werden. | K | S | S | [306] [307] |
| Trinkwasser- und Legionellenmanagement | Probenahmetermine, Laborbefunde und Folgetermine; beim Erreichen des Maßnahmenwerts Ablauf für Ursachenklärung, Risikoabschätzung und Information von Gesundheitsamt und Bewohnern. | K | S | S | [308] [309] |
| Aufzugsverwaltung | Haupt- und Zwischenprüfung, Prüfberichte, Mängelverfolgung, Wartungsvertrag, Notrufdienst. | – | S | S | [310] [311] |
| Rauchwarnmelder-Verwaltung | Bestand je Einheit und Raum mit Einbaudatum, jährlicher Inspektion und Austausch; Zuständigkeit je Bundesland hinterlegbar. | S | S | S | [312] [313] |
| Verkehrssicherungs-Begehungen | Wiederkehrende Kontrollgänge nach Prüfkatalog planen und als Protokoll archivieren; Ampelstatus je Objekt. | K | S | S | [314] [307] |
| Mobile Objektbegehung | Begehung per Smartphone mit Checklisten, Fotos und Mängelerfassung, auch offline; Mängel erzeugen direkt Vorgänge. | – | S | S | [315] [316] |
| Hausmeister- und Dienstleister-App | Aufgabenlisten und wiederkehrende Tätigkeiten mit Rückmeldung; Leistungsnachweis per QR-Code am Objekt. | – | K | K | [317] [318] |

### Technische Daten, Planung und Versicherung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Technische Anlagenstammdaten | Anlagen je Objekt (Heizung, Aufzug, Lüftung, Trinkwasser, Brandschutz) mit Hersteller, Baujahr, Wartungsfirma, Dokumenten und Störungshistorie. | K | S | S | [319] [320] |
| Gewährleistungsverfolgung | Abnahmedatum, Vertragsgrundlage und Fristende je Auftrag; Erinnerung vor Ablauf. | K | S | S | [321] [322] |
| Mehrjährige Erhaltungsplanung | Maßnahmenplan je Objekt und Bauteil mit Kostenschätzung und Priorität; Abgleich mit Rücklage oder Budget. | K | S | S | [323] [324] |
| Instandhaltungsbudget und Kostenauswertung | Jahresbudget je Objekt mit Vergleich Plan gegen Ist; Auswertung nach Einheit, Gewerk und Dienstleister. | K | S | S | [325] |
| Sanierungs-Projektakte mit Fördermitteln | Größere Maßnahmen als Projekt mit Budget, Gewerken, Beschlüssen und Abnahme; Förderprogramme mit Antragszeitpunkt, Auflagen und Auszahlung nachhalten. | K | K | K | [326] [327] |
| Versicherungsverwaltung | Policen je Objekt mit Versicherer, Sparte, Deckung, Selbstbehalt, Beitrag, Laufzeit und Kündigungsfrist. | S | S | S | [328] [329] |
| Versicherungsschaden mit Schadenakte | Vorgang als Versicherungsfall kennzeichnen, Meldung an Versicherer oder Makler, Regulierungsstand und Erstattungen verfolgen. | K | S | S | [329] [297] |
| Digitale Schließsysteme | Zutrittsrechte für Allgemeinbereiche zentral vergeben, beim Mieterwechsel digital übergeben, Handwerkern befristet Zugang geben. | – | K | K | [330] [331] |

## 12. Energie, Messtechnik und ESG

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Energieausweis-Verwaltung | Art, Ausstellungsdatum, Kennwerte und Ablauf nach zehn Jahren je Gebäude; Erinnerung vor Ablauf, Übernahme der Pflichtangaben ins Inserat, Nachweis der Vorlage. Ab 01.01.2027 gilt für neu ausgestellte Ausweise ein erweiterter Katalog; ältere Ausweise bleiben bis zum Ablauf gültig, deshalb beide Kataloge je nach Ausstellungsdatum vorhalten. | S | S | S | [332] [333] |
| Übersicht der Messausstattung | Je Gerät Einbaudatum, Fernablesbarkeit und Interoperabilität führen und gegen die Stichtage 31.12.2026 und 31.12.2031 prüfen; Warnliste für drohende Kürzungsrechte. | S | S | S | [334] [335] |
| Heizungspflichten verfolgen | Je Heizungsanlage Einbaudatum, Energieträger und Zahl der Einheiten; daraus Fristen für Heizungsprüfung, hydraulischen Abgleich und Termine aus dem Feuerstättenbescheid ableiten. | K | S | S | [336] [337] |
| ESG- und CO2-Monitoring | Verbrauchs- und Emissionskennzahlen je Gebäude, Vergleich mit Zielpfaden, Simulation von Sanierungsmaßnahmen, Export für Berichte. | – | K | K | [338] [339] |
| Heizungsmonitoring und Störmeldungen | Schnittstelle zu Fernüberwachungssystemen; Störungen werden automatisch als Vorgang angelegt. | – | K | K | [340] [341] |

CO2-Kostenaufteilung, Verbrauchsinformation, Mieterstrom und Ladeinfrastruktur stehen in [Kategorie 6](#6-betriebs--und-heizkostenabrechnung).

## 13. KI und Automatisierung

KI ist 2026 ein etabliertes Differenzierungsmerkmal. In Deutschland werben unter anderem Aareon, casavi, DOMUS und Impower damit, in den USA AppFolio, Yardi und DoorLoop mit KI-Agenten. Die meisten Quellen betonen: Vorschläge und Entwürfe bleiben prüf- und freigabepflichtig, rechtlich relevante Themen bleiben beim Menschen. Einzelne Anbieter werben dagegen mit selbstständig handelnder KI.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Belegerkennung mit Kontierungsvorschlag | Rechnungsdaten aus PDF oder Scan auslesen und Objekt, Kostenart und Buchung vorschlagen. Mit der E-Rechnung sinkt der Nutzen reiner Texterkennung. | K | K | K | [120] [119] |
| Automatische Verbuchung von Standardfällen | Wiederkehrende Bankumsätze und Rechnungen regel- und lernbasiert buchen; nur Abweichungen werden vorgelegt. Geht über den Zahlungsabgleich in Kategorie 4 hinaus, weil auch Ausgaben und Rechnungen gebucht werden. | – | K | K | [342] [343] |
| Posteingangs-Triage | Eingehende E-Mails, Briefe und Portalnachrichten nach Anliegen und Dringlichkeit sortieren, Objekt und Vorgang zuordnen, Antwort entwerfen. | K | K | K | [344] [345] |
| Chatbot und Telefonassistent | Standardfragen rund um die Uhr beantworten, Meldungen aufnehmen, Vorgänge anlegen, Notfälle an Menschen oder Notdienst weiterleiten. | – | K | K | [346] [347] |
| Vorqualifizierung von Schadensmeldungen | Meldungen kategorisieren, fehlende Angaben ergänzen, Gewerk und Dringlichkeit vorschlagen. | – | K | K | [1] |
| Assistent und Agenten in natürlicher Sprache | Fragen zu Beständen beantworten, Auswertungen erstellen, Schreiben entwerfen, mehrstufige Abläufe anstoßen; Aktionen bleiben nachvollziehbar. | – | K | K | [348] [349] |
| KI-Kennzeichnung | Assistenten im Kundenkontakt geben sich als KI zu erkennen, erzeugte Inhalte werden gekennzeichnet. Pflicht nach Art. 50 KI-Verordnung seit 02.08.2026, sobald solche Funktionen angeboten werden. | M | M | M | [350] [351] |

## 14. Plattform, Sicherheit und Datenschutz

Die Software gibt Zahlungen frei und enthält Bank- und Personendaten. Hosting in Deutschland oder der EU ist am deutschen Markt faktisch Ausschlusskriterium.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Zwei-Faktor-Anmeldung | Zweiter Faktor per Authenticator-App mit Backup-Codes, erzwingbar je Rolle; Single Sign-on für größere Verwaltungen als Option. | M | M | M | [352] [353] |
| Hosting in Deutschland oder der EU | Datenhaltung und Backups im Europäischen Wirtschaftsraum, belegt durch Zertifikat nach ISO 27001; Standort und Unterauftragnehmer dokumentiert. | M | M | M | [18] [354] |
| Automatische Backups und Wiederherstellung | Tägliche verschlüsselte Sicherungen auf getrennten Servern mit getesteter Wiederherstellung. | M | M | M | [354] [355] |
| Auftragsverarbeitungsvertrag und Datenschutz-Dokumentation | Vertrag nach Art. 28 DSGVO digital abschließbar, Beschreibung der technischen und organisatorischen Maßnahmen, Liste der Unterauftragnehmer, Meldeweg für Datenschutzvorfälle. | M | M | M | [356] [357] |
| Löschkonzept mit Fristen und Sperrung | Regelbasierte Löschung oder Anonymisierung von Interessenten-, Bewerber- und Altmieterdaten; Daten unter Aufbewahrungspflicht werden gesperrt statt gelöscht; Löschprotokoll. | M | M | M | [358] [359] |
| Betroffenenauskunft | Alle Daten zu einer Person auf Knopfdruck zusammenstellen und exportieren; Anfrage und Monatsfrist als Vorgang verfolgen. | S | S | S | [258] |
| Rollen- und Rechtekonzept | Rollen mit Rechten je Funktion und je Objekt oder Mandant; Zahlungsfreigaben getrennt berechtigbar. | K | M | M | [18] [360] |
| Mandantenfähigkeit | Strikte Trennung der Daten je Verwaltungsfirma; der Mandant ist die Verwaltung, der Buchungskreis das Objekt oder die Gemeinschaft. | – | M | M | [264] [361] |
| Audit-Log | Protokoll, wer wann welche Daten angesehen, geändert, exportiert oder freigegeben hat; durchsuchbar und exportierbar. | K | S | S | [352] [362] |
| Verfahrensdokumentation | Technische System- und Betriebsdokumentation des Anbieters und eine ausfüllbare Vorlage für den Anwender. | K | S | S | [127] [363] |
| Datenexport für die Betriebsprüfung | Maschinell auswertbarer Export aller steuerrelevanten Daten eines Zeitraums (Datenträgerüberlassung). | K | M | M | [364] [365] |
| Nur-Lese-Rolle für Prüfer | Unmittelbarer Lesezugriff des Prüfers auf das System als Ergänzung zum Export. | – | S | S | [364] [366] |
| Cloud-Betrieb mit zentralen Updates | Webanwendung ohne lokale Installation; Gesetzesänderungen kommen per Update. Lokale oder hybride Bereitstellung als Option. | S | S | S | [18] [367] |
| Mobile Nutzung mit Offline-Fähigkeit | App oder responsive Oberfläche für Begehung, Übergabe, Zählerstände und Unterschrift, die ohne Netz arbeitet und später synchronisiert. | K | S | S | [368] [316] |
| Skalierbarkeit und Massenoperationen | Gleiche Datenbasis von wenigen bis mehreren tausend Einheiten; Sollstellungen, Abrechnungen und Serienbriefe im Stapel. | K | S | S | [369] [86] |

## 15. Schnittstellen und Datenmigration

Bankanbindung und DATEV stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr), Immobilienportale in [Kategorie 3](#3-vermietungsprozess), Hybridpost in [Kategorie 10](#10-dokumente-vorlagen-und-schriftverkehr).

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Import von Stammdaten und Buchungen | Vorlagenbasierter Import von Objekten, Einheiten, Personen, Verträgen, Salden, Kautionen und Mandaten aus CSV oder Excel mit Prüfung, Fehlerliste und Probelauf; wiederholte Importe aktualisieren über Referenz-IDs. | M | M | M | [370] [371] |
| Vollständiger Export und Anbieterwechsel | Gesamter Datenbestand jederzeit in dokumentierten, maschinenlesbaren Formaten. Der EU Data Act verlangt seit 12.09.2025 beschriebene Wechselverfahren; ab 12.01.2027 sind Wechselentgelte unzulässig. | M | M | M | [372] [373] |
| Übergabepaket bei Verwalterwechsel | Alle Daten und Dokumente eines Objekts oder einer Gemeinschaft als strukturierter Export plus PDF-Archiv mit Übergabeprotokoll. | – | M | M | [374] [375] |
| Datenaustausch mit Messdienstleistern | Liegenschafts-, Nutzer- und Kostendaten exportieren und Abrechnungsergebnisse importieren, nach dem Standard der Arbeitsgemeinschaft Heiz- und Wasserkostenverteilung. | K | S | S | [376] [377] |
| API-Anbindung an Messdienstleister | Direkter Abgleich von Stammdaten, Kosten, Einzelabrechnungen und Verbrauchswerten ohne manuellen Dateiaustausch. | – | K | K | [377] [378] |
| Offene, dokumentierte Programmierschnittstelle | REST-API und Webhooks für Stammdaten, Buchungen, Dokumente und Vorgänge, damit Portale, Banking und Auswertungen angebunden werden können. | K | S | S | [6] [379] |

## 16. Sonderformen der Vermietung und weitere Zielgruppen

Diese Fälle fehlten in der ursprünglichen Recherche und wurden durch die Lückenanalyse ergänzt; welche Produkte sie abdecken, wurde nicht untersucht. Einschätzung dieser Recherche: Möblierte Vermietung, Zimmervermietung und Pauschalmiete gehören nicht zum Kernumfang, das Datenmodell sollte sie aber von Anfang an zulassen (Zimmer als Untereinheit, Zuschlag als eigener Mietbestandteil, Vertrag ohne Abrechnung). Empfehlung aus der Lückenanalyse: Ferienvermietung, Wohnheime, geförderten Wohnraum, Genossenschaften sowie Österreich und Schweiz zunächst außerhalb des Kernumfangs lassen oder per Schnittstelle abdecken.

| Funktion | Zielgruppe | Beschreibung | Prio | Quellen |
|---|---|---|:-:|---|
| Möblierungszuschlag berechnen und ausweisen | möblierte Vermietung | Zuschlag aus dem Zeitwert des Inventars ableiten und getrennt von der Nettokaltmiete ausweisen. Die beschlossene Reform verlangt die Offenlegung vor Vertragsschluss; noch nicht in Kraft. | S | [380] [51] |
| Inventarverzeichnis | möblierte Vermietung | Möbel und Ausstattung mit Anschaffungsjahr, Wert, Zustand und Fotos als Vertragsanlage und Grundlage für Übergabe und Zuschlag. | S | [381] [382] |
| Zimmer als vermietbare Untereinheit | Wohngemeinschaften | Einzelverträge je Zimmer mit Gemeinschaftsflächen oder ein gemeinsamer Vertrag mit gesamtschuldnerischer Haftung; eigenes Mieterkonto und Kaution je Mieter. | S | [383] [384] |
| Pauschal- und Inklusivmiete | Wohngemeinschaften, möbliert | Vertragsmodell ohne Betriebskostenabrechnung; Ausschluss aus dem Abrechnungslauf und Auswertung der tatsächlichen Kosten gegen die Pauschale. | S | [385] [386] |
| Zeit- und Kurzzeitmietverträge | befristete Vermietung | Befristungsgrund (nach § 575 BGB bei Vertragsschluss schriftlich mitzuteilen), Laufzeit und Verlängerungen erfassen und an das Vertragsende erinnern. Die beschlossene Reform begrenzt die Kurzzeitvermietung auf sechs, verlängerbar auf zehn Monate, und verschärft die Dokumentationspflichten; noch nicht in Kraft. | S | [387] [388] |
| Belegungsplan je Zimmer | Wohnheime | Grafischer Belegungsplan und Vertragserstellung für viele Zimmer mit hoher Fluktuation. | K | [389] [390] |
| Belegungskalender mit Channel-Manager | Ferienvermietung | Buchungen, Preise und Verfügbarkeit mit Buchungsportalen synchronisieren; sinnvoller als Schnittstelle zu Spezialsoftware. | K | [391] [392] |
| Meldeschein und Kurtaxe | Ferienvermietung | Gästemeldung und Gästebeitrag je Aufenthalt erfassen und an Meldesysteme übergeben. | K | [393] |
| Registrierungsnummer je Unterkunft | Kurzzeitvermietung | Kommunale Registrierungsnummer nach EU-Verordnung 2024/1028 mit Gültigkeit führen und ins Inserat übernehmen. | K | [394] [395] |
| Bindungsverwaltung mit Wohnberechtigungsschein | geförderter Wohnraum | Förderart, Mietpreis- und Belegungsbindung mit Bindungsende je Wohnung; Nachweis des Mieters dokumentieren. | K | [396] [397] |
| Kostenmiete und Wirtschaftlichkeitsberechnung | geförderter Altbestand | Laufende Aufwendungen den Erträgen gegenüberstellen und Mietanpassungen auf die Kostenmiete stützen. | K | [398] [399] |
| Mitgliederverwaltung mit Geschäftsanteilen | Wohnungsgenossenschaften | Mitgliederliste, Ein- und Austritte, Geschäftsanteile, Dividendenlauf und Auseinandersetzungsguthaben. | K | [400] [401] |
| Österreich-Paket | Österreich | Mietzinsarten nach Mietrechtsgesetz mit Wertsicherung, monatliche Vorschreibung, Abrechnung bis 30. Juni des Folgejahres. Eigenes Regelwerk, kein Parametersatz des deutschen Rechts. | K | [402] [403] |
| Schweiz-Paket | Schweiz | Mietzinsanpassung nach Referenzzinssatz auf amtlichem Formular, QR-Rechnung, Nebenkosten akonto oder pauschal, Stockwerkeigentum. | K | [404] [405] |

## 17. Verwalterbetrieb, Onboarding, Support und Preis

Die VDIV-Quellen stellen Datenübernahme, Schulung und Stabilität des Herstellers über einzelne Funktionen. Laut VDIV-Verwalter-Monitor zweifeln 46 % der Verwaltungen an der Innovationsfähigkeit ihres Systems [406] [407]. Die Priorität gilt für professionelle Verwalter. Für Privatvermieter sind Einrichtungsassistent, Supportmodell, Preismodell, Testphase und Gesetzes-Updates ebenso Soll; die übrigen Zeilen entfallen.

| Funktion oder Kriterium | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Geführter Einrichtungsassistent | Schritt für Schritt Objekt, Einheiten, Mieter und Konten anlegen; kontextbezogene Hilfen; Oberfläche, die auch bei vielen Objekten schnell bleibt. | S | [54] [408] |
| Begleitete Datenübernahme mit Testmigration | Übernahme aus der Altsoftware zuerst als prüfbarer Testlauf, dann abgestimmter Echttermin, optional im Parallelbetrieb. | S | [409] [410] |
| Schulung mit den übernommenen Echtdaten | Schulung nach der Migration am eigenen Bestand, ergänzt um Webinare und Hilfe in der Anwendung. | S | [409] |
| Definiertes Supportmodell | Kanäle, Reaktionszeiten und Angabe, ob Support im Preis enthalten ist oder einen Wartungsvertrag voraussetzt. | S | [354] |
| Transparentes Preismodell | Öffentliche Preise je Einheit oder Staffel; Nutzerlizenzen, aufpreispflichtige Module, Einrichtungskosten und Mindestlaufzeit offenlegen. | S | [411] [412] |
| Testphase oder kostenlose Basisversion | Voller Umfang zeitlich begrenzt (üblich 14 bis 45 Tage) oder kostenloser Grundtarif, ohne automatische kostenpflichtige Verlängerung. | S | [413] [281] |
| Roadmap, Release-Notes und zugesagte Gesetzes-Updates | Nachweis der Weiterentwicklung und der fristgerechten Umsetzung von Rechtsänderungen. | S | [406] [407] |
| Zeit- und Leistungserfassung | Arbeitszeiten auf Objekte und Vorgänge buchen, als Grundlage für Sondervergütungen und die Rentabilität je Mandat. | K | [264] [267] |
| Akquise-CRM für neue Mandate | Anfragen neuer Objekte, Gesprächsnotizen und Angebotsstand bis zur Übernahme führen. | K | [414] [235] |

---

## Rechtlicher Rahmen: geprüfte Regeln und Stichtage

Die Tabellen fassen die Regeln zusammen, die Softwarefunktionen unmittelbar bestimmen. Jede Aussage wurde von einem Faktenprüfer nachgeprüft, überwiegend per Websuche. Ein Teil wurde nur aus dem Kenntnisstand des Prüfers bestätigt und nicht durch Suchtreffer belegt, darunter Leerstand, Eigentümerwechsel, Aufzugsprüfung, Elektroprüfung, Gewährleistung, die DSGVO-Fristen und die Herausgabe beim Verwalterwechsel. Am amtlichen Gesetzestext wurde nichts gegengelesen. Vor einer Umsetzung am Wortlaut prüfen.

### Noch nicht in Kraft oder gerade geändert

| Thema | Stand im Dezember 2026 | Folge für die Software | Quellen |
|---|---|---|---|
| Mietrechtsreform | Am 17.12.2026 vom Bundestag beschlossen; Bundesrat und Verkündung stehen aus. Inhalt laut Berichten: Dämpfung der Indexmiete in Gebieten mit abgesenkter Kappungsgrenze (Anstieg über 3 % zählt nur zur Hälfte), Offenlegung und Begrenzung des Möblierungszuschlags, Kurzzeitvermietung bis sechs, verlängerbar auf zehn Monate (in den Quellen uneinheitlich berichtet), Schonfristzahlung heilt einmalig auch die ordentliche Kündigung (nicht bei Kleinvermietern mit höchstens drei Wohnungen außerhalb dieser Gebiete), Wertgrenze des vereinfachten Modernisierungsverfahrens 20.000 EUR. Geplantes Inkrafttreten gestaffelt: Indexmiete, Schonfrist und Modernisierung am Tag nach der Verkündung, Möblierung und Kurzzeitvermietung am ersten Tag des vierten Folgemonats und nur für Neuverträge. | Indexberechnung, Mietbestandteile, Vertragsarten und Kündigungsablauf parametrierbar halten, mit Stichtag je Regel und Unterscheidung nach Vertragsdatum; nicht vor der Verkündung fest einbauen. | [51] [415] |
| Gebäudemodernisierungsgesetz | Das Gebäudeenergiegesetz wurde zum 29.07.2026 geändert und umbenannt. Die 65-Prozent-Pflicht und das Betriebsverbot für über 30 Jahre alte Kessel sind entfallen; weitere Teile treten 2027, 2028 und 2030 in Kraft. | Pflichtenkatalog für Heizungen und Energieausweise aktualisieren. | [416] [417] |
| Energieausweis ab 2027 | Ab 01.01.2027 digital und maschinenlesbar, erweiterte Pflichtangaben in Anzeigen, Vorlagepflicht auch bei Vertragsverlängerung. Vorhandene Ausweise bleiben bis zum Ablauf gültig. | Inseratsfelder und Stammdaten erweitern. | [418] [332] |
| CO2-Kostenaufteilung | Zum 29.07.2026 erweitert (§§ 5a bis 5d): Für vermietete Wohngebäude mit Heizung nach § 43 GModG tragen Vermieter und Mieter ab 01.01.2028 CO2-Kosten und Gasnetzentgelte je zur Hälfte, unabhängig vom Gebäudezustand, ab 01.01.2029 auch die Mehrkosten des biogenen Brennstoffanteils; Härtefallregel in § 5d. Stichtage nur aus Sekundärquellen. Das Stufenmodell bleibt im Übrigen. | Zweiter Rechenweg je Heizungsart, der auch Netzentgelte und Brennstoffmehrkosten teilt. | [419] [420] |
| Glasfaserbereitstellungsentgelt | Geltend: höchstens 60 EUR je Wohneinheit und Jahr, grundsätzlich längstens fünf Jahre, bei aufwändigen Maßnahmen bis zu neun Jahre, insgesamt höchstens 540 EUR; nur bei freier Anbieterwahl des Mieters und für bis 31.12.2027 errichtete Infrastruktur. Der Bundestag hat am 17.12.2026 eine Novelle mit Änderungen beschlossen; sie ist noch nicht verkündet, die endgültigen Werte sind nicht verifiziert. | Jahres- und Gesamtobergrenze sowie Laufzeit als Parameter; neue Werte erst nach der Verkündung übernehmen. | [191] [421] |
| CO2-Preis | Preiskorridor 55 bis 65 EUR je Tonne gilt auch 2027. | Nur relevant, wenn CO2-Kosten nicht aus der Lieferantenrechnung übernommen werden. | [422] |
| Untermiete: Gewinnverbot (nur Empfehlung) | Die Expertenkommission Mietrecht hat am 14.12.2026 empfohlen, gesetzlich klarzustellen, dass Untermiete kein Gewinngeschäft sein darf. Das ist nur eine Empfehlung; die am 17.12.2026 beschlossene Reform ändert die §§ 540 und 553 BGB nach den Quellen nicht. Mittelbar betroffen wären Untermietverträge über die noch nicht geltenden Regeln zu Möblierungszuschlag und Kurzzeitvermietung. | Gewinnprüfung der Untermiete als Parameter vorsehen; Untermietvorlagen nach der Verkündung der Reform prüfen. | [423] [424] |

### Mietrecht

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Kaution (§ 551 BGB) | Höchstens drei Monatsmieten ohne Betriebskosten, zahlbar in drei Raten, getrennt vom Vermögen des Vermieters anzulegen; Erträge stehen dem Mieter zu. | Obergrenze prüfen, Ratenplan, getrenntes Kautionskonto, Zinsfortschreibung. | [425] [426] |
| Staffelmiete (§ 557a BGB) | Schriftform, Ausweis als Geldbetrag, jeweils mindestens ein Jahr unverändert; Kündigungsausschluss höchstens vier Jahre. | Staffelplan mit Abstandsprüfung. | [47] [427] |
| Indexmiete (§ 557b BGB) | Vereinbarung in Schriftform; Änderung per Erklärung in Textform mit Indexänderung und neuem Betrag; wirksam ab dem übernächsten Monat; mindestens ein Jahr unverändert. | Indexabruf, Berechnung, Erklärung, Wiedervorlage. | [47] [49] |
| Mieterhöhung (§§ 558 ff. BGB) | Miete seit 15 Monaten unverändert, Verlangen frühestens ein Jahr nach der letzten Erhöhung; Kappungsgrenze 20 % in drei Jahren, 15 % in ausgewiesenen Gebieten; Textform mit Begründung. | Wartefrist- und Kappungsprüfung, Zustimmungsfrist. | [53] [52] |
| Modernisierung (§§ 559 ff. BGB) | 8 % der Kosten pro Jahr, höchstens 3 EUR je Quadratmeter in sechs Jahren (2 EUR bei Mieten unter 7 EUR). Heizungstausch mit Förderung: 10 % abzüglich Förderung, höchstens 0,50 EUR je Quadratmeter in sechs Jahren. | Berechnung mit Kappungsprüfung. | [56] [57] |
| Mietpreisbremse | Neuvertragsmiete höchstens 10 % über der Vergleichsmiete in ausgewiesenen Gebieten; Verordnungen können bis 31.12.2029 gelten; Ausnahmen nur mit Auskunft in Textform vor Vertragsschluss. | Gebietskennzeichen, Vormiete, Auskunftsschreiben. | [428] [429] |
| Kündigung | Schriftform bei Wohnraum; Frist drei Monate, für Vermieter nach fünf und acht Jahren je drei Monate länger. | Fristberechnung, Warnung bei elektronischem Versand. | [62] [430] |
| Schriftform und Signatur | Wohnraumverträge über ein Jahr, Staffel- und Indexvereinbarungen sowie Kündigungen brauchen Schriftform; elektronisch nur mit qualifizierter Signatur. Für Gewerbemietverträge genügt seit 2025 die Textform. | Formprüfung je Dokumenttyp. | [107] [81] |
| Zahlungsverzug | Miete fällig bis zum dritten Werktag (Samstag zählt nicht); fristlose Kündigung bei Verzug an zwei aufeinanderfolgenden Terminen mit mehr als einer Monatsmiete oder bei Rückstand von zwei Monatsmieten. | Fälligkeitslogik, Rückstandswarnung. | [107] [108] |
| Wohnungsgeberbestätigung | Bestätigung des Einzugs binnen zwei Wochen, schriftlich oder elektronisch. | Vorlage mit Frist. | [68] |
| Untermiete: Erlaubnis (§§ 540, 553 BGB) | Untervermietung braucht die Erlaubnis des Vermieters. Bei Wohnraum besteht ein Anspruch darauf, wenn ein Teil überlassen wird und nach Vertragsschluss ein berechtigtes Interesse entstanden ist; Gewinn über die wohnungsbezogenen Aufwendungen hinaus zählt nicht dazu (BGH, 28.01.2026). Ein Untermietzuschlag kommt nur in Betracht, wenn die Erlaubnis sonst unzumutbar wäre. | Antrag, Prüfliste und Erlaubnisschreiben; Untermiethöhe abfragen; Zuschlag nur als vereinbarter Mietbestandteil. | [24] [29] |
| Untermietverhältnis | Eigenes Mietverhältnis zwischen Hauptmieter und Untermieter; die Kautionsgrenze gilt. Ist das Zimmer Teil der vom Hauptmieter selbst bewohnten Wohnung, von ihm überwiegend zu möblieren und dem Untermieter nicht zum dauernden Gebrauch mit Familie oder auf Dauer angelegtem Haushalt überlassen, gelten Kündigungsschutz und Mietpreisbremse nicht; beide Seiten können bis zum 15. zum Monatsende kündigen. Endet der Hauptmietvertrag, kann der Eigentümer die Wohnung auch vom Untermieter herausverlangen; bei gewerblicher Zwischenvermietung von Wohnraum zu Wohnzwecken tritt er stattdessen in die Endmietverträge ein. | Vertragsvariante mit Abfrage von Möblierung und Überlassung an Familie oder Haushalt bestimmt Fristen und Schutz; Bezug zum Hauptmietvertrag führen. | [431] [20] |
| Garage und Stellplatz als eigener Vertrag | Bei monatlich oder nach längeren Abschnitten bemessener Miete Kündigung bis zum dritten Werktag zum Ablauf des übernächsten Monats (§ 580a Abs. 1 Nr. 3 BGB; die längere Frist für Geschäftsräume gilt nicht), ohne Kündigungsgrund, Frist vertraglich änderbar. Keine Kautionsgrenze, keine Mieterhöhung nach §§ 558 ff. BGB. Formfrei; bei Laufzeit über einem Jahr Textform. | Eigener Fristenrechner; Mietanpassung nur nach Vertrag. | [35] [432] |
| Garage und Stellplatz als Teil des Wohnungsmietvertrags | Bei einheitlichem Mietverhältnis ist eine Teilkündigung unzulässig (BGH, 12.10.2011), und es gilt in der Regel Wohnraummietrecht, auch für die Erhöhung der gesondert ausgewiesenen Stellplatzmiete (BGH, 22.10.2024). Getrennte Urkunden begründen eine Vermutung für selbständige Verträge. Sie ist im Regelfall widerlegt, wenn Wohnung und Stellplatz auf demselben Grundstück liegen, und kann auch durch Koppelungsklauseln widerlegt werden; eine eigene Kündigungsfrist oder eine ausdrückliche Unabhängigkeitsklausel spricht für Selbständigkeit (nur Indiz, Instanzrechtsprechung uneinheitlich). | Vertragsmodus je Stellplatz führen; Lage auf demselben Grundstück und Koppelungsklauseln abfragen; vor Teilkündigung warnen. | [23] [433] |

### Betriebs- und Heizkosten

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Abrechnungsfrist (§ 556 Abs. 3 BGB) | Abrechnung muss dem Mieter binnen zwölf Monaten nach Ende des Zeitraums zugehen; danach keine Nachforderung. Einwendungen binnen zwölf Monaten nach Zugang. | Fristüberwachung, Zugangsnachweis. | [180] [434] |
| Belegeinsicht (§ 556 Abs. 4 BGB) | Seit 01.01.2025 darf der Vermieter von Wohnraum Belege elektronisch bereitstellen; für Gewerbe gilt das nicht ohne Vereinbarung. | Digitale Belegeinsicht mit Protokoll. | [188] |
| Umlagefähigkeit | 17 Kostenarten nach § 2 BetrKV; Verwaltung und Instandhaltung sind keine Betriebskosten. | Katalog mit Kennzeichen. | [152] [434] |
| Leerstand | Anteilige Kosten leerstehender Wohnungen trägt der Vermieter. | Leerstand als Abrechnungspartei. | [162] |
| Verbrauchsanteil (§ 7 HeizkostenV) | 50 bis 70 % der Heizkosten nach erfasstem Verbrauch. | Parameter je Objekt. | [166] |
| Fernablesbarkeit (§ 5 HeizkostenV) | Bestandsgeräte bis 31.12.2026 nachrüsten oder ersetzen; Interoperabilität und Anbindbarkeit an ein Smart-Meter-Gateway bis 31.12.2031. | Übersicht der Messausstattung. | [334] |
| Verbrauchsinformation (§ 6a HeizkostenV) | Bei fernablesbaren Geräten monatliche Information; sie muss den Nutzer aktiv erreichen. | Bereitstellung mit Benachrichtigung und Nachweis. | [167] [169] |
| Kürzungsrechte (§ 12 HeizkostenV) | 15 % ohne verbrauchsabhängige Abrechnung, je 3 % bei fehlender Fernablesbarkeit und bei fehlender Information; die Rechte addieren sich. | Warnliste je Objekt. | [435] [436] |
| CO2-Kostenaufteilung | Wohngebäude: zehn Stufen nach Kilogramm CO2 je Quadratmeter; Nichtwohngebäude: höchstens 50 % beim Mieter. Ausweis in der Abrechnung, sonst 3 % Kürzung. | Stufenermittlung und Ausweis. | [176] [437] |
| Kabel-TV | Laufende Entgelte für TV und Breitband seit 01.07.2024 nicht mehr umlagefähig; Betriebsstrom und Glasfaserbereitstellungsentgelt bleiben es. | Laufende Entgelte sperren, Betriebsstrom und Glasfaserentgelt als eigene Positionen zulassen. | [190] |
| Vermietete Eigentumswohnung | Ohne Vereinbarung gilt der Schlüssel der Gemeinschaft; abgerechnet werden muss binnen zwölf Monaten auch ohne Beschluss über die Jahresabrechnung. | Brücke WEG zu Mieterabrechnung. | [247] [248] |
| Gewerbe | Die Ausschlussfrist gilt nicht; „sämtliche Betriebskosten“ erfasst die Kostenarten der BetrKV, weitere Positionen müssen konkret benannt sein. | Freie Kostenarten und Fristen je Vertrag. | [438] [439] |
| Stellplatzkosten | Betriebskosten, die für Stellplätze anfallen, dürfen nicht auf Wohnungsmieter ohne Stellplatz umgelegt werden (BGH, 13.12.2011). | Eigener Abrechnungskreis für Garagen und Stellplätze. | [38] |

### Wohnungseigentum

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Wirtschaftsplan, Jahresabrechnung, Vermögensbericht (§ 28 WEG) | Beschlossen werden Vorschüsse sowie Nachschüsse oder die Anpassung der Vorschüsse; der Vermögensbericht ist jedem Eigentümer bereitzustellen. | Beschlussvorlagen auf Vorschüsse und Abrechnungsspitze ausrichten. | [207] [218] |
| Jahresabrechnung | Reine Einnahmen-Ausgaben-Rechnung; Rücklage mit tatsächlichen und geschuldeten Zahlungen darstellen. | Zahlungsbasierte Sicht, Rücklage mit Soll und Ist. | [216] [214] |
| Konten | Inhaberin ist die Gemeinschaft; Treuhandkonten des Verwalters sind unzulässig. | Kontoinhaber je Konto führen. | [124] |
| Eigentümerwechsel | Es schuldet, wer bei Fälligkeit im Grundbuch steht. | Zuordnung nach Fälligkeit. | [205] [440] |
| Einberufung und Niederschrift (§ 24 WEG) | Einberufung in Textform, Frist soll mindestens drei Wochen betragen; Niederschrift unverzüglich mit Unterschriften. | Fristkontrolle, Unterschriften-Ablauf. | [224] |
| Beschluss-Sammlung (§ 24 Abs. 7 WEG) | Fortlaufend nummeriert, mit Vermerken zu Anfechtung und Aufhebung, unverzüglich zu führen. | Eigenes Register mit Status. | [224] |
| Hybride und virtuelle Versammlung (§ 23 WEG) | Online-Teilnahme per Mehrheitsbeschluss; rein virtuelle Versammlung mit mindestens drei Vierteln der abgegebenen Stimmen für höchstens drei Jahre ab Beschlussfassung; bei Beschluss vor dem 01.01.2028 bis einschließlich 2028 jährlich eine Präsenzversammlung, wenn nicht einstimmig verzichtet wird (§ 48 Abs. 6 WEG). | Gestattungsbeschlüsse mit Laufzeit. | [441] [230] |
| Umlaufbeschluss | Zustimmung aller in Textform; Mehrheit genügt nur nach vorherigem Beschluss für einen einzelnen Gegenstand. | Zwei Verfahrensarten. | [223] [232] |
| Stimmrecht und Vollmacht (§ 25 WEG) | Kopfprinzip, abweichend vereinbar; Vollmachten in Textform; jede Versammlung ist beschlussfähig. | Stimmprinzip je Gemeinschaft. | [229] [199] |
| Verwalter | Bestellung höchstens fünf Jahre (drei bei der ersten); Anspruch auf zertifizierten Verwalter seit 01.12.2023; Weiterbildung 20 Stunden in drei Jahren gilt für Verwalter fort. | Fristen und Nachweise. | [241] [244] |
| Vergleichsangebote | Keine starre Drei-Angebote-Regel (BGH, 27.03.2026); der Beschluss braucht aber eine ausreichende Tatsachengrundlage. | Preisspiegel als Option, nicht als Sperre. | [299] |

### Steuern, Buchführung und Zahlungsverkehr

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| E-Rechnung: Empfang | Seit 01.01.2025 müssen alle inländischen Unternehmer empfangen können, auch Vermieter mit steuerfreien Umsätzen und Eigentümergemeinschaften. Ein PDF per E-Mail ist keine E-Rechnung. | Empfang, Prüfung, Archiv des XML. | [115] [442] |
| E-Rechnung: Ausstellung | Pflicht ab 01.01.2027 bei mehr als 800.000 EUR Vorjahresumsatz, ab 01.01.2028 für alle. Ausgenommen: steuerfreie Vermietung, Rechnungen an Privatpersonen, Kleinbeträge bis 250 EUR, Kleinunternehmer. | Nur bei Umsatzsteueroption; Steuerung je Vertrag. | [118] [442] |
| Dauerrechnung | Bei umsatzsteuerpflichtiger Miete genügt eine E-Rechnung für den ersten Zeitraum mit dem Vertrag als Anhang; Neuausstellung bei Änderung der Angaben. | Dauerrechnung je Vertrag. | [117] |
| GoBD | Unveränderbarkeit, Nachvollziehbarkeit, Verfahrensdokumentation; Korrektur nur nachvollziehbar, etwa per Storno. Zertifikate binden die Finanzverwaltung nicht. | Festschreibung, Protokoll. | [126] [363] |
| Aufbewahrung | Buchungsbelege acht Jahre (seit 2025), Bücher und Abschlüsse zehn, Geschäftsbriefe sechs. | Fristen je Dokumentart. | [443] [286] |
| § 35a EStG | 20 % der begünstigten Aufwendungen (Arbeits-, Maschinen- und Fahrtkosten, kein Material), höchstens 4.000 EUR jährlich für haushaltsnahe Dienstleistungen und 1.200 EUR jährlich für Handwerkerleistungen; Rechnung und unbare Zahlung erforderlich; Nachweis über aufgeschlüsselte Abrechnung oder Bescheinigung. | Kennzeichen an der Rechnung, Ausweis je Person. | [444] [445] |
| Umsatzsteueroption (§ 9 UStG) | Nur bei Vermietung an Unternehmer mit vorsteuerunschädlicher Nutzung; Teiloption für abgrenzbare Flächen möglich. | Steuerpflicht je Einheit oder Vertrag. | [139] [446] |
| Umsatzsteuer auf Stellplätze | Stellplatzvermietung ist grundsätzlich umsatzsteuerpflichtig (§ 4 Nr. 12 Satz 2 UStG). Steuerfrei ist sie als Nebenleistung zur steuerfreien Wohnungsvermietung an denselben Mieter, wenn Stellplatz und Wohngrundstück räumlich zusammenhängen, auch bei getrenntem Vertrag (BFH, 10.12.2020). Kleinunternehmer bleiben befreit: Nettogrenzen 25.000 EUR im Vorjahr und 100.000 EUR im laufenden Jahr; steuerfreie Wohnungsmieten zählen nicht mit. Beim Überschreiten der 100.000 EUR entfällt die Befreiung sofort, schon der überschreitende Umsatz ist steuerpflichtig. | Steuerkennzeichen je Stellplatzvertrag; Umsatzgrenzen laufend überwachen und ab dem überschreitenden Umsatz auf Steuerausweis umstellen. | [447] [40] |
| Empfängerüberprüfung | Seit 09.10.2025 gleichen Banken Name und IBAN bei Überweisungen ab; Firmenkunden können bei Sammelaufträgen verzichten. | Ergebnisse anzeigen, Namen exakt pflegen. | [97] |
| Kontoabruf | PSD2-Zugriffe alle 180 Tage neu autorisieren; EBICS bleibt unbefristet. Das Format MT940 wird durch camt.053 abgelöst, der Termin ist je Bank verschieden. | Erneuerungsstatus je Konto, camt-Import. | [448] [449] |
| SEPA-Lastschrift | Vorabankündigung 14 Tage vor Fälligkeit, sofern nichts anderes vereinbart; Mandat verfällt nach 36 Monaten ohne Einzug. | Mandatsstatus, Ankündigung. | [94] [450] |

### Datenschutz und Plattform

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Auftragsverarbeitung | Vertrag nach Art. 28 DSGVO, sobald der Anbieter das System mit Zugriff auf personenbezogene Daten betreibt. | Vertrag digital abschließbar. | [357] [356] |
| Auskunft und Meldung | Auskunft binnen eines Monats; Datenschutzverletzungen möglichst binnen 72 Stunden melden. | Auskunftsexport, Meldeweg. | [258] [451] |
| Selbstauskunft und Löschung | Fragen nur, soweit für die jeweilige Phase erforderlich; keine feste Löschfrist, in der Praxis bis etwa sechs Monate nach Absage. | Phasenabhängiges Formular, Löschfristen. | [76] [359] |
| Barrierefreiheit | Das Barrierefreiheitsstärkungsgesetz gilt seit 28.06.2025 für Online-Dienste gegenüber Verbrauchern mit Vertragsabschluss; Kleinstunternehmen sind ausgenommen. Ob ein Mieterportal darunterfällt, ist eine Einzelfallfrage. | Portal nach WCAG 2.1 AA auslegen. | [452] [453] |
| KI-Verordnung | Transparenzpflichten nach Art. 50 gelten seit 02.08.2026. | Kennzeichnung von Chatbots und KI-Inhalten. | [351] [454] |
| EU Data Act | Wechselregeln für Cloud-Dienste seit 12.09.2025; ab 12.01.2027 keine Wechselentgelte. | Dokumentierter Export und Wechselverfahren. | [372] [373] |
| Verwalterwechsel | Der ausscheidende Verwalter muss alle Unterlagen herausgeben, auch elektronische Daten. | Übergabepaket je Objekt. | [374] |

### Technik und Betreiberpflichten

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Heizungsprüfung (§ 60b GModG) | Für wassergeführte Heizungen ohne Wärmepumpe in Gebäuden ab sechs Einheiten: vor dem 01.10.2009 eingebaute Anlagen bis 30.09.2027, jüngere innerhalb eines Jahres nach Ablauf von 15 Jahren. | Frist je Anlage ableiten. | [336] |
| Legionellen (§ 31 TrinkwV) | Großanlagen mit Duschen bei Vermietung mindestens alle drei Jahre untersuchen; Maßnahmenwert 100 KBE je 100 ml. Die Anzeige an das Gesundheitsamt erfolgt in erster Linie durch das Labor. | Termine, Befunde, Maßnahmenablauf. | [309] [455] |
| Aufzug | Hauptprüfung spätestens alle zwei Jahre, dazwischen Zwischenprüfung. | Termine je Anlage. | [310] |
| Rauchwarnmelder | Einbau durch den Eigentümer; Inspektion mindestens jährlich; Zuständigkeit für die Betriebsbereitschaft je Bundesland verschieden. | Zuständigkeit konfigurierbar. | [313] [456] |
| Feuerstättenschau | Zweimal in sieben Jahren; der Feuerstättenbescheid legt Fristen fest. | Termine aus dem Bescheid. | [337] [457] |
| Keine allgemeine Pflicht | Für Mietwohnungen gibt es keine gesetzliche Pflicht zur regelmäßigen Prüfung der Elektroanlage; für Feuerlöscher in reinen Wohngebäuden weder Vorhalte- noch Wartungspflicht nach Bundesrecht. | Im Pflichtenkatalog als Empfehlung kennzeichnen, nicht als Pflicht. | [458] [459] |
| Eichfristen | Sechs Jahre für Kalt-, Warmwasser- und Wärmezähler. | Erinnerung je Zähler. | [10] |
| Gewährleistung | Fünf Jahre ab Abnahme bei Bauwerken, vier Jahre nach VOB/B. | Fristende je Auftrag. | [321] |

---

## Marktüberblick

### Segmente

1. **Werkzeuge für Privatvermieter:** objego, immocloud, Vermieten+ (früher Vermietet.de), WISO Vermieter, hellohousing, Wohnify. Schwerpunkt: Nebenkostenabrechnung, Mieteingangskontrolle, Dokumente, einfache Bedienung.
2. **Cloud-Systeme für professionelle Verwalter:** Immoware24, Impower, SCALARA, Haufe axera, homevoice. Schwerpunkt: Buchhaltung für WEG, Miete und SEV mit Banking.
3. **Etablierte ERP- und Desktop-Systeme:** DOMUS, Aareon (Karthago, PowerHaus, Wodis Yuneo, RELion), Win-CASA, GFAD haussoft.
4. **Kommunikations- und Prozessplattformen als Aufsatz:** casavi, facilioo, etg24, hausify, Vulcavo für Versammlungen.
5. **Vermietungsplattformen:** EverReal, Immomio.
6. **US-Suiten als Referenz:** AppFolio, Buildium, DoorLoop, Yardi, TenantCloud.

Aareon konsolidiert den Markt, unter anderem durch die Übernahme des Immobiliengeschäfts von Haufe-Lexware im Jahr 2024.

### Anbieter im Überblick

Funktions- und Preisangaben stammen aus Herstellerunterlagen und Vergleichsportalen und wurden nicht auf den Anbieterseiten geprüft. Preisangaben verschiedener Portale widersprechen sich teils deutlich.

| Produkt | Zielgruppe | Schwerpunkt und Besonderheit | Preisangabe laut Quelle | Quellen |
|---|---|---|---|---|
| objego | Privatvermieter mit wenigen Einheiten | Nebenkostenabrechnung, Vorlagen, Suche; kostenlose Basisversion; kein Mieterportal, keine eigenen Ordner | Basis kostenlos; Verwaltung 7,95 EUR pro Monat; Nebenkosten 0,95 EUR je Einheit und Monat | [281] |
| immocloud | Privatvermieter und kleine Verwaltungen | Automatische Mietbuchung, Mieterportal mit Nachrichten (laut Drittquelle erst ab dem zweiten Tarif), Übergabe-App; Testsieger bei trusted.de | Staffel nach Einheiten, etwa 10 EUR pro Monat bis 5 Einheiten, etwa 16 bis 18 EUR bis 15 Einheiten | [460] |
| Vermieten+ (ImmoScout24) | Privatvermieter | Anbindung an ImmoScout24, Einrichtungsassistent; kein Mieterportal, kein DATEV | 9,90 EUR pro Monat plus 0,99 EUR je weitere Einheit | [147] |
| WISO Vermieter und Hausverwalter (Buhl) | Privatvermieter und kleine Verwaltungen | Nähe zur Steuererklärung, Heizkostenabrechnung, niedriger Einstiegspreis | ab 34,99 EUR pro Jahr (bis 5 Einheiten) | [461] |
| hellohousing | Privatvermieter | Stark bei der Nebenkostenabrechnung, Anbindung von Funkzählern; sonst Lücken | ab 4,50 EUR pro Monat | [462] |
| Wohnify | private und kleine gewerbliche Vermieter | Einstiegsprodukt mit Abrechnung und Mietvertragserstellung | ab etwa 8 EUR, nicht vom Anbieter veröffentlicht | [463] |
| Immoware24 | professionelle Miet-, WEG- und SEV-Verwaltung | Alles aus einer Cloud: Buchhaltung, WEG-Paket, Portal, EBICS, DATEV; Kritik an veraltetem Design | abhängig von Einheiten, Nutzern und Modulen | [408] |
| Impower | professionelle Verwaltungen | Automatisierte Buchhaltung, offene Schnittstellen, teilautomatisierte Migration | nicht öffentlich | [379] |
| SCALARA | WEG-, Miet- und SEV-Verwaltung | Buchhaltung mit integriertem Banking, Ticketsystem, unbegrenzte Nutzerzahl | ab 199 EUR laut einem Portal | [464] |
| Haufe PowerHaus und axera (Aareon) | kleine bis mittlere Verwaltungen | PowerHaus lokal mit DATEV-Export; axera als Cloud-System mit offener Schnittstelle | auf Anfrage | [465] |
| DOMUS | kleine bis große Verwaltungen | Buchhaltungsorientiert, eigenes Portal, KI-Assistent ab 2026 | auf Anfrage | [466] |
| Aareon (Wodis Yuneo, RELion) | Wohnungsunternehmen, große Verwaltungen | ERP mit Handwerkerportal und Partnerökosystem, KI-Assistenz für Posteingang und Rechnungen | auf Anfrage | [467] |
| Karthago (Aareon) | mittlere und große Verwaltungen | Modulares ERP mit doppelter Buchhaltung, E-Rechnungs-Import | auf Anfrage | [468] |
| Win-CASA | kleine und mittlere Verwaltungen | Lokal installiert, Kaufmodell, Portale als Module | Kauf ab 398 EUR | [469] |
| GFAD haussoft | Verwaltungen | Modular, lange am Markt; Support nur mit Wartungsvertrag | auf Anfrage | [470] |
| homevoice | professionelle Verwaltungen | Cloud ohne Modul-Baukasten, Datenübernahme und Schulung im Preis | 149 EUR Grundgebühr plus 1 EUR je Einheit und Monat | [86] |
| casavi | Verwaltungen und Wohnungsunternehmen | Kundenportal, Vorgangsmanagement, Dienstleisterplattform; Aufsatz auf bestehende Systeme | nicht öffentlich | [471] |
| facilioo | Verwaltungen mit Fokus Instandhaltung | Vorgänge, Beauftragungen, Ausschreibungen, Fristen | nicht öffentlich | [269] |
| etg24 | WEG- und Mietverwaltungen | Portal, Dokumente, Online-Versammlung und Umlaufbeschluss; kostenlose Basisversion | Basis kostenlos; sonst 0,18 bis 0,24 EUR je Einheit und Monat netto, Mindestgebühr auf Basis von 375 Einheiten | [235] |
| hausify | Verwaltungen und Vermieter | Reines Kommunikationsportal mit Ticketsystem, keine Abrechnung | ab 25 EUR pro Monat | [472] |
| Vulcavo | WEG-Verwaltungen | Spezialsoftware für Präsenz-, Hybrid- und Online-Versammlungen | nicht öffentlich | [225] |
| EverReal | Verwalter, Wohnungsunternehmen | Digitaler Vermietungsprozess mit Anbindung an ERP-Systeme | nicht öffentlich | [75] |
| Immomio | Wohnungsunternehmen, Verwalter | Vermietungsplattform mit digitalem Mietvertrag und Signatur | nicht öffentlich | [473] |
| wegportal24 | selbstverwaltete Gemeinschaften | Webbasierte Selbstverwaltung, Preis je Gemeinschaft | ab 39,95 EUR pro Monat je Gemeinschaft | [474] |
| Buildium (USA) | kleine bis mittlere Verwalter | Buchhaltung, Online-Mietzahlung, Portale; Kritik an Zusatzgebühren | ab 62 USD pro Monat | [475] |
| AppFolio (USA) | größere Portfolios | Komplettplattform mit KI-Assistent und Agenten | etwa 1,40 USD je Einheit und Monat mit Mindestgebühr | [348] |
| DoorLoop (USA) | kleine bis mittlere Vermieter | Komplettlösung mit KI-Agenten je Tarif | ab 2,50 USD je Einheit und Monat | [476] |
| Yardi (USA) | kleine bis sehr große Portfolios | Breeze für kleine, Voyager für große Bestände; KI-Agenten | ab 1 USD je Einheit und Monat mit Mindestgebühr | [349] |
| TenantCloud (USA) | selbstverwaltende Vermieter | Online-Zahlung, Wartungsanfragen, Mieterprüfung | ab 15 USD pro Monat | [477] |

### Preismodelle

- **Privatvermieter:** Staffel nach Einheiten oder Grundpreis plus Einheit, meist 5 bis 40 EUR pro Monat; Freemium oder 14 bis 45 Tage Test sind üblich.
- **Professionelle Verwalter:** Preis je Einheit und Monat mit Grund- oder Mindestgebühr, oft nur auf Anfrage; Zusatzmodule wie das Portal kosten häufig extra.
- **Desktop-Software:** teils Kauf oder Jahreslizenz.
- **USA:** 1 bis 5 USD je Einheit und Monat mit Mindestgebühren, die kleine Portfolios teuer machen.

### Was Nutzer loben und kritisieren

Die Bewertungsbasis ist bei deutschen Produkten dünn, oft nur wenige Bewertungen je Produkt [408]. Vergleichsportale arbeiten mit bezahlten Platzierungen [478].

**Lob**

- Einfache Bedienung, moderne Oberfläche und schneller Einstieg per Assistent [282] [54]
- Automatische Zuordnung der Mietzahlungen und automatischer Kontoabruf [275]
- Mieterportal mit Nachrichtenfunktion [275]
- Schnelle, einfache Nebenkostenabrechnung [479]
- Miete, WEG und Buchhaltung in einem System [408]
- Automatische Aufbereitung für die Anlage V [163]
- Digitale Versammlung: Ergebnis sofort, Protokoll direkt erzeugt [228]

**Kritik**

- Veraltetes, unübersichtliches Design und wenig Nutzerführung (im Test vor allem bei Immoware24) [408]
- Intransparente Preise, Aufpreis-Module und schwer vergleichbare Preismodelle [412]
- Support nur mit Wartungsvertrag oder gegen Aufpreis [480]
- Fehlende Funktionen bei Einsteigerprodukten: kein Mieterportal, keine eigenen Ordner, kein DATEV, kein Rechnungswesen [281] [481]
- Unflexible Kostenverteilung und nicht zugeordnete Summen in der Nebenkostenabrechnung [482] [54]
- Störungen der Bankanbindung und wiederkehrende TAN-Abfragen [483] [90]
- Aufwendige Datenmigration; nicht übernommene Altdaten müssen nachgetragen werden [410]
- Einsteigerlösungen stoßen bei wachsendem Bestand an Grenzen [369]

### Zahlen und Trends

- 82 % der Mieter kontaktieren die Verwaltung per Telefon, 66 % per Brief, 58 % per E-Mail, 1 % über App oder Portal (Bitkom, Januar 2026, 491 Befragte) [249]
- 46 % der Mieter sind dafür, Nebenkostenabrechnungen künftig nur noch digital bereitzustellen (Bitkom, Oktober 2026) [484]
- Die Schadensmeldung ist die meistgenutzte App-Funktion; die Bearbeitung dauert laut einer zitierten Studie 28 statt bis zu 94 Minuten [251]
- 70,3 % der Verwaltungen nennen Digitalisierung als wichtigste Priorität, 77,0 % wollen Prozesse automatisieren, 60,8 % die KI-Nutzung ausbauen; 62,1 % sehen sich überlastet (VDIV-Branchenbarometer 2026) [485] [486]
- Über 70 % der Verwaltungen berichten von Kapazitätsengpässen; die telefonische Erreichbarkeit bindet viel Arbeitszeit [346]
- Trends: KI-Posteingang und KI-Agenten, automatische Verbuchung, Open Banking, Plattform-Ökosysteme mit offenen Schnittstellen, ESG-Monitoring, digitale Eigentümerversammlung

---

## Ableitung: Kernumfang je Zielgruppe

Diese Schnitte sind eine Einschätzung aus der Recherche und der Lückenanalyse; als Vorgabe gesetzt ist nur die Mietvertragsverwaltung. Sie nennen die Muss-Funktionen; mit „(Soll)“ gekennzeichnete Punkte sind marktüblich und sollten früh eingeplant werden.

**Privatvermieter (kleinster sinnvoller Umfang)**

- Objekt, Einheit (auch Garage und Stellplatz), Mieter und Mietvertrag mit Staffel- und Indexmiete
- Mietvertragsverwaltung für alle Vermietergruppen: Mietverträge, Untermietverträge sowie Garagen- und Stellplatzverträge aus Vorlagen erstellen (Vorgabe vom 22.12.2026)
- Sollstellung, Bankabruf mit Zahlungsabgleich oder manuelle Zahlungserfassung, Mahnung, Kaution
- Betriebskostenabrechnung mit Umlageschlüsseln, CO2-Aufteilung und Übernahme der Heizkostenabrechnung des Messdienstes
- Vorlagen, Dokumentenablage, Anlage-V-Auswertung
- Import und Export per CSV
- Portal, Ticketsystem, KI und Vermarktung erst danach

**Mietverwaltung und SEV (zusätzlich)**

- Getrennte Buchungskreise und Konten je Eigentümer, Eigentümerabrechnung mit Auszahlung
- SEPA-Lastschrift, Zahlungsläufe mit Freigabe, DATEV-Export
- Rollen und Rechte, GoBD-konforme Buchung, E-Rechnungs-Empfang
- Vorgangsmanagement mit E-Mail-Eingang und Auftragsvergabe (Soll)
- Übergabepaket bei Verwalterwechsel

**WEG-Verwaltung (eigene Ausbaustufe)**

- Wirtschaftsplan, Hausgeld-Sollstellung, Sonderumlagen, Rücklagen
- Jahresabrechnung mit Abrechnungsspitze, Vermögensbericht
- Einladung, Abstimmung, Niederschrift, Beschluss-Sammlung; Umlaufbeschluss (Soll)
- Eigentümerportal mit Belegprüfung für den Beirat (Soll)

---

## Grenzen und offene Punkte

**Was nicht geprüft werden konnte**

- **Kein Volltext.** Die Netzwerkfreigabe der Rechercheumgebung ließ den Abruf von Webseiten nicht zu, darunter gesetze-im-internet.de, haufe.de und vdiv.de. Alle Aussagen beruhen auf den Auszügen der Websuche. Die Zuordnung einzelner Aussagen zu einer Quelle ist nur so genau wie diese Auszüge.
- **Gesetzeswortlaute.** Die Faktenprüfung lief ebenfalls über die Websuche. Besonders prüfbedürftig sind die Änderungen aus 2026, die nur über Sekundärquellen belegt sind: Gebäudemodernisierungsgesetz, neue §§ 5a bis 5d CO2KostAufG (laut Sekundärquellen hälftige Teilung der CO2-Kosten und Gasnetzentgelte ab 01.01.2028, der Mehrkosten des biogenen Brennstoffanteils ab 01.01.2029; einzelne Quellen nennen nur 2029), §§ 559e und 559f BGB, die Novelle des Telekommunikationsgesetzes und die Mietrechtsreform.
- **Preise und Funktionsumfang der Anbieter.** Sie stammen aus Drittquellen und widersprechen sich teils. Vor einer Verwendung auf den Anbieterseiten gegenprüfen.
- **Nutzerstimmen.** Wenige Bewertungen je Produkt, überwiegend aus provisionsfinanzierten Portalen.
- **Österreich und Schweiz.** Nur angerissen.

**Offene Rechtsfragen aus den Quellen**

- Ob das Einstellen einer Betriebskostenabrechnung in ein Portal als fristwahrender Zugang gilt, ist nicht geklärt. Empfehlung der Quellen: Benachrichtigung und Abrufprotokoll.
- Ob ein Mieterportal unter das Barrierefreiheitsstärkungsgesetz fällt, hängt davon ab, ob darüber Verbraucherverträge geschlossen werden.
- Der Anscheinsbeweis für den Zugang eines Einwurf-Einschreibens ist zwischen den Gerichten uneinheitlich [487] [488].
- Die elektronische Belegeinsicht bei Gewerbemiete ist ohne Vereinbarung nicht gedeckt; eine höchstrichterliche Entscheidung fehlt.

**Ideen ohne Quellenbeleg**

Die Lückenanalyse nennt weitere sinnvolle Funktionen, für die sich keine Quelle fand. Sie sind deshalb nicht in den Tabellen: Ratenzahlungs- und Stundungsvereinbarung mit Mahnsperre, Mietminderungsverwaltung, Personenzahl-Historie je Einheit für den Personenschlüssel, Erbbaurecht und Pacht, Zwangs- und Insolvenzverwaltung, Umsatzmiete im Gewerbe, globale Suche, Freifelder, Testmandant.

---

## Quellenverzeichnis

Alle Adressen stammen aus den Ergebnissen der Websuche vom 21. und 22.12.2026. Viele Quellen sind Herstellerseiten oder Vergleichsportale mit Werbecharakter.

1. [yagemi: Hausverwaltung Software und Mieterportal (Stammdaten als Grundstruktur)][1]
2. [Lexware hausverwaltung Datenblatt][2]
3. [objego Helpcenter: Garagen/Stellplätze erfassen und verwalten][3]
4. [Haus & Grund: Wohnfläche (Infoblatt V11)][4]
5. [dejure.org][5]
6. [SoftGuide: Verwaltio][6]
7. [Software24 (Win-CASA): CRM Beschreibung und Bedienhinweise][7]
8. [Haufe: Anlage V, Grundstücksgemeinschaften][8]
9. [HeizkostenV § 9b Kostenaufteilung bei Nutzerwechsel][9]
10. [ista: Eichfrist Wasserzähler und Wärmezähler][10]
11. [CREM Solutions: iX-Haus Schlüsselverwaltung (PDF)][11]
12. [Lexware hausverwaltung Datenblatt 2025][12]
13. [objego: Vorlage zum Mietvertrag für Garage & Stellplätze][13]
14. [immocloud Hilfe: Digitale Mietverträge erstellen][14]
15. [123recht: Untermietvertrag für Wohnung - Generator][15]
16. [wonder.legal: Untermietvertrag für Wohnraum][16]
17. [Berliner Mieterverein Info 18: Zeitmietvertrag][17]
18. [heise: Vergleich Hausverwaltungssoftware][18]
19. [Berliner Mieterverein: Untermietverträge - diese 7 Punkte sollten Sie beachten][19]
20. [ImmoScout24: Kündigungsfrist möblierter Wohnraum][20]
21. [Berliner MieterGemeinschaft (MieterEcho): Untervermietung - was ist erlaubt][21]
22. [Berliner Mieterverein Info 8: Vermieter - Hauptmieter - Untermieter][22]
23. [Bundesgerichtshof, Urteil vom 12.10.2011, Az. VIII ZR 251/10][23]
24. [Haufe: Bundesgerichtshof zum Recht der Untervermietung (VIII ZR 88/22)][24]
25. [ImmoScout24: Wohnungsgeberbestätigung][25]
26. [ImmoScout24: Verteilerschlüssel Personenanzahl / Wohnfläche][26]
27. [Berliner MieterGemeinschaft: Untermietzuschlag][27]
28. [ImmoScout24: BGH-Urteil Untervermietung nach Auszug][28]
29. [LTO: BGH - Untervermietung mit Gewinn ist kein berechtigtes Interesse (VIII ZR 228/23)][29]
30. [Berliner Mieterverein: BGH-Rechtsprechung Untervermietung (VIII ZR 228/23)][30]
31. [Berliner MieterGemeinschaft: Kündigung wegen unerlaubter Untervermietung][31]
32. [ETL Rechtsanwälte: Untervermietung (unbefugt)][32]
33. [Gesetze im Internet: § 565 BGB Gewerbliche Weitervermietung][33]
34. [Berliner Mieterverein Info 110: Zwischenvermietung und Mieterschutz (§ 565 BGB)][34]
35. [ImmoScout24: Kündigungsfrist für den Stellplatz][35]
36. [Berliner Mieterverein: Garagenkündigung (BGH)][36]
37. [ERGO Rechtsportal: Der Garagenmietvertrag][37]
38. [www.anwalt24.de][38]
39. [UStAE Abschnitt 4.12.2 (steuerschroeder.de)][39]
40. [IHK: Kleinunternehmerregelung][40]
41. [Berliner Mieterverein: Stellplatz-Mieterhöhung (BGH)][41]
42. [LG München I, Endurteil v. 21.06.2023 – 14 S 11787/22][42]
43. [AG München, Pressemitteilung 10/2020 (Duplexschaden)][43]
44. [Haufe: Mietermodernisierung – E-Mobilität (§ 554 BGB)][44]
45. [v2charge: Wallbox in der Mietwohnung 2026][45]
46. [Finanztip: Staffelmiete][46]
47. [www.buzer.de][47]
48. [Destatis: Verbraucherpreisindizes – Umbasierung und Wertsicherungsklauseln][48]
49. [Gesetze im Internet: § 557b BGB][49]
50. [beck-aktuell: Mietrechtsreform im Bundestag (17.12.2026)][50]
51. [www.bundestag.de][51]
52. [Berliner Mieterverein Info 20: Mieterhöhungen nach § 558 BGB][52]
53. [www.gesetze-im-internet.de][53]
54. [trusted.de: Vermietet.de][54]
55. [Haufe: Mietspiegelreform – neues Mietspiegelrecht][55]
56. [Finanztip: Modernisierung der Mietwohnung][56]
57. [www.buzer.de][57]
58. [Berliner Mieterverein Info 169: Mietpreisbremse bei Wiedervermietung][58]
59. [LTO: Bundestag verlängert Mietpreisbremse bis 2029][59]
60. [Haufe: Mietkaution – Höhe, Fälligkeit und Zahlung][60]
61. [Berliner Mieterverein: Info 7 – Mietkaution und die Rechte des Mieters][61]
62. [Landeshauptstadt München: Infoblatt Ordentliche Kündigung][62]
63. [Aareon: Erweiterungsoption Wechselmanagement][63]
64. [ista: In 3 Schritten zum erfolgreichen Mieterwechsel][64]
65. [SoftGuide: NOVALIS Immobilienverwaltung mit CRM, DMS und Online-Portal][65]
66. [IHK Rheinhessen: Mietvertrag für gewerblich genutzte Räume][66]
67. [www.gesetze-im-internet.de][67]
68. [IHK Chemnitz: Pflichten für Vermieter nach dem Bundesmeldegesetz][68]
69. [Gesetze im Internet: § 19 BMG Mitwirkung des Wohnungsgebers][69]
70. [Deutscher Bundestag: Bundestag stimmt für Änderungen im Mietrecht (KW 51/2026)][70]
71. [Immoware24 Handbuch: Dashboard][71]
72. [SoftGuide: Funktion Leerstandsmanagement][72]
73. [Aareon: Leistungsbeschreibung Wohnungshelden (08/2025)][73]
74. [wordpress.org][74]
75. [OMR Reviews: EverReal][75]
76. [DSK: Orientierungshilfe Selbstauskünfte Mietinteressenten V2 – Anhang Musterfragebogen][76]
77. [IHK Halle: Datenschutzrechtliche Anforderungen an Mieterselbstauskünfte][77]
78. [ImmoScout24: SCHUFA-BonitätsCheck][78]
79. [EverReal Case Study MIAG][79]
80. [DocuSign Fallstudie: Immomio][80]
81. [Dr. Web: Mietvertrag und E-Signatur in der Hausverwaltung][81]
82. [Noerr: Elektronische Signaturen in der Immobilienwirtschaft][82]
83. [VDIV: Best Practice digitale Wohnungsübergabe][83]
84. [heise: immocloud im Test][84]
85. [Buhl: WISO Hausverwalter 365][85]
86. [Hausverwaltungssoftware Vergleich 2026 (Dr. Web)][86]
87. [Deutsches Mietrecht: Mietrückstände – so verrechnen Vermieter Zahlungen des Mieters][87]
88. [Haufe: Miete – Verzug][88]
89. [Immoware24: Wichtige Einstiegstipps][89]
90. [Banking Software Vergleich 2026 (Dr. Web)][90]
91. [Immoware24 Produktbroschüre][91]
92. [Stadt Gerlingen: Übernahme von Mietrückständen während des Bürgergeld-Bezugs][92]
93. [Buhl Vermieter-Web: Mietschuldenübernahme des Jobcenters][93]
94. [GoCardless: SEPA-Vorabankündigungen][94]
95. [Aareal / First Financial: Mietenmanagement][95]
96. [Immoware24: BAS (Bank Access Server) Informationen][96]
97. [IHK Schwarzwald-Baar-Heuberg: Empfängerprüfung bei Überweisungen][97]
98. [DATEV: Verification of Payee][98]
99. [Buildium: 6 must-have property management accounting tools][99]
100. [www.otto-schmidt.de][100]
101. [VDIV: Treuhandkonten direkt aus Ihrer Hausverwaltungssoftware (Advertorial)][101]
102. [Landager: Miete im Mieterportal bezahlen][102]
103. [HousingAnywhere: Online-Mietzahlung][103]
104. [Software24 (Win-CASA): Mahnen][104]
105. [Haufe: Hausgeldinkasso - Überblick][105]
106. [Deutsches Mietrecht: Mietrückstand – ab wann Zinsen?][106]
107. [www.gesetze-im-internet.de][107]
108. [Haus & Grund: Kündigung wegen Zahlungsverzugs – was ist die Schonfristzahlung?][108]
109. [Rent Manager: Complete Double-Entry Accounting System][109]
110. [LTO: Justizministerium plant große Reform im Mietrecht][110]
111. [www.haufe.de][111]
112. [Haufe: Hausgeld-Mahnwesen, Inkasso][112]
113. [Creditreform: Produktblatt Mahnwesen][113]
114. [ista: Abflussprinzip/Leistungsprinzip][114]
115. [IHK Dresden: Ab 2025 müssen alle Unternehmen E-Rechnungen empfangen][115]
116. [Haufe: E-Rechnung – was Vermieter wissen müssen][116]
117. [ETL: E-Rechnung bei Vermietung und Verpachtung – Option und Dauerrechnung][117]
118. [DIHK: E-Rechnung - 2027 endet für größere Betriebe die allgemeine Übergangsfrist][118]
119. [OMR: Rechnungsfreigabe im Mittelstand][119]
120. [VDIV: KI-Unterstützung beim Rechnungseingang][120]
121. [SoftGuide: Hausverwaltung – Hausverwaltungssoftware][121]
122. [Haufe: Jahresabrechnung – Grundsätze][122]
123. [Immoware24: Handbuch SEV in WEG-Objekten][123]
124. [VDIV: Hausgeld – Treuhandkonten des Verwalters sind verboten][124]
125. [Haufe: Konten im Wohnungseigentum][125]
126. [Lexware: GoBD][126]
127. [BMF-Schreiben GoBD vom 28.11.2019 (LfSt Bayern)][127]
128. [Immoware24: Update-Info Schnittstelle Buchungsexport (DATEV)][128]
129. [DATEV-Community: Hausverwaltungssoftware][129]
130. [SoftGuide: Funktion Darlehensverwaltung][130]
131. [CREM Solutions (iX-Haus): Hypothekenbuchhaltung][131]
132. [Haufe Akademie: Hausverwaltung (Budgetplanung)][132]
133. [Immoware24: Handbuch Abrechnung WEG-Verwaltung][133]
134. [Buhl: Ratgeber Anlage V][134]
135. [Lexware: Anlagenbuchhaltung][135]
136. [Buhl: WISO Hausverwalter 365][136]
137. [Haufe: Feststellungserklärung 2025, Anlage FE-V][137]
138. [Haus & Grund Frankfurt: Gewerbemietverträge][138]
139. [betriebs-berater.ruw.de][139]
140. [iww: Umsatzsteuerliche Brennpunkte bei der Vermietung von Grundstücken][140]
141. [Steuerschroeder: Umsatzschlüssel bei gemischt genutzten Gebäuden][141]
142. [Berliner Mieterverein: Info 117 – § 35a EStG im Mietrecht][142]
143. [Haufe: ABC-Führer Lohnsteuer - Wohnungseigentümergemeinschaft (§ 35a EStG)][143]
144. [Haufe: Zinsabschlagsteuer (WEG)][144]
145. [smartsteuer: Erhaltungsrücklage][145]
146. [Immoware24: Handbuch Dashboard][146]
147. [ImmoScout24: Vermieten+ (Einfach vermieten und verwalten)][147]
148. [AppFolio: Accounting and Reporting][148]
149. [crem solutions: iX-Haus Dynamische Tabellen][149]
150. [Lexware hausverwaltung Datenblatt 2024][150]
151. [Dr. Web: Betriebskostenabrechnung Software Vergleich 2026][151]
152. [BetrKV § 2 Aufstellung der Betriebskosten (Gesetze im Internet)][152]
153. [www.berliner-mieterverein.de][153]
154. [Haufe-Kommentar § 556 BGB: Sonstige Betriebskosten][154]
155. [bmgev.de][155]
156. [IWW: Heizkosten, Abrechnung nach Abflussprinzip unzulässig][156]
157. [BGB § 556a Abrechnungsmaßstab für Betriebskosten][157]
158. [Immoware24 Handbuch: Abrechnung Mietverwaltung][158]
159. [Haufe-Kommentar § 556 BGB: Vorwegabzug Grundsätze][159]
160. [www.haufe.de][160]
161. [immoportal: Nebenkostenabrechnung bei Mieterwechsel][161]
162. [www.immowelt.de][162]
163. [heise: objego im Test][163]
164. [Haufe: Umsatzsteuer in der Nebenkostenabrechnung bei Gewerbemiete][164]
165. [Haufe: BGH, Begriff Center-Management ist unklar][165]
166. [HeizkostenV Gesamttext][166]
167. [HeizkostenV § 6a Abrechnungs- und Verbrauchsinformationen][167]
168. [ista: Abrechnungsinformationen][168]
169. [Haufe: Unterjährige Verbrauchsinformation, Fristen für Verwalter][169]
170. [HeizkostenV § 9a Kostenverteilung in Sonderfällen][170]
171. [Haufe: Heizölverbuchung][171]
172. [vzbv Marktwächter: Checkliste Heizkostenabrechnungen][172]
173. [VDIV: Verbrauchserfassung bei zentralen Wärmepumpen ab Oktober 2025 Pflicht][173]
174. [ista: Heizkostenabrechnung Wärmepumpe][174]
175. [BMWK: Berechnung und Aufteilung der Kohlendioxidkosten][175]
176. [Haufe: CO2-Preis-Aufteilung, die einzelnen Stufen][176]
177. [CO2KostAufG § 6][177]
178. [www.buzer.de][178]
179. [Berliner MieterGemeinschaft: Formelle Anforderungen und Berichtigung nach Fristablauf][179]
180. [Haufe: Betriebskostenabrechnung, die häufigsten Fallen][180]
181. [KI-Syndikat: Use Case Nebenkostenabrechnung][181]
182. [BGB § 560 Veränderungen von Betriebskosten][182]
183. [www.immowelt.de][183]
184. [IWW: Korrektur der Abrechnung auch nach Fristablauf möglich][184]
185. [Haufe-Kommentar § 556 BGB: Berichtigung von Abrechnungen][185]
186. [IWW: Zugang von Abrechnungen dokumentieren][186]
187. [www.gesetze-im-internet.de][187]
188. [Berliner Mieterverein: Digitale Belege für Betriebskosten][188]
189. [Osborne Clarke: Wandel von Betriebskostenbelegen von Papier zu digital][189]
190. [Bundesnetzagentur: Ende des Nebenkostenprivilegs][190]
191. [www.bundesregierung.de][191]
192. [IWW: Grundsteuer bei Mischnutzung, kein Vorwegabzug][192]
193. [rewis.io][193]
194. [EnWG § 42b Gemeinschaftliche Gebäudeversorgung][194]
195. [Solarserver: Solarize integriert Mieterstrom als Nebenbuch][195]
196. [ADAC: Wallbox im Mehrfamilienhaus][196]
197. [Mennekes: Flyer Förderprogramm Mehrparteienhaus][197]
198. [§ 16 Abs. 2 WEG (dejure.org)][198]
199. [www.gesetze-im-internet.de][199]
200. [SoftGuide-Ausschreibung: Immobilienunternehmen sucht Hausverwaltungssoftware (WEG, MV, SEV)][200]
201. [VDIV: Kostenverteilung praxisnah geregelt - Neufassung des § 16 Abs. 2 WEG][201]
202. [Haufe: Kostenverteilung (WEG)][202]
203. [Haufe: Jahresabrechnung für Gesamt-WEG ist auch bei Untergemeinschaften zwingend][203]
204. [vdiv.de][204]
205. [VDIV: Die Fälligkeitstheorie bei unterjährigem Eigentümerwechsel][205]
206. [VDIV: 10 Tipps zum Umgang mit Eigentümerwechseln][206]
207. [§ 28 WEG (gesetze-im-internet.de)][207]
208. [Haufe: Wirtschaftsplan - Grundsätze][208]
209. [content.immoware24.de][209]
210. [Software24 (Win-CASA): SEV-Modul][210]
211. [Haufe: Sonderumlage - Grundsätze][211]
212. [Haufe: Anteile an Sonderumlage müssen (nur) bestimmbar sein][212]
213. [Haufe: Jahresabrechnung - Zuführungen zur Rücklage][213]
214. [BGH, Urteil vom 04.12.2009, V ZR 44/09 (anwalt24.de)][214]
215. [www.gesetze-im-internet.de][215]
216. [BGH V ZR 271/12 (rewis)][216]
217. [BGH, Urteil vom 20.09.2024, V ZR 195/23 (rewis.io)][217]
218. [www.haufe.de][218]
219. [VDIV: 11 Tipps rund um den neuen Vermögensbericht][219]
220. [Haufe: WEG-Heizkostenabrechnung zwingend nach Verbrauch][220]
221. [rewis.io][221]
222. [§ 21 WEG - Nutzungen und Kosten bei baulichen Veränderungen (gesetze-im-internet.de)][222]
223. [www.gesetze-im-internet.de][223]
224. [§ 24 WEG - Einberufung, Vorsitz, Niederschrift (gesetze-im-internet.de)][224]
225. [VDIV-Partnerübersicht: Vulcavo][225]
226. [vdiv.de][226]
227. [VDIV: Umgang mit fehlenden oder fehlerhaften Textform-Stimmrechtsvollmachten][227]
228. [VDIV: Keine Panik! (Anbieterübersicht digitale Eigentümerversammlung)][228]
229. [§ 25 WEG - Beschlussfassung (gesetze-im-internet.de)][229]
230. [VDIV: 1a! - die virtuelle Versammlung ist da][230]
231. [casavi: Hybrid Owners Meeting][231]
232. [VDIV: Der Umlaufbeschluss - die gesetzlich geregelte neue Form][232]
233. [Pantaenius/Fritsch: Virtuelle Eigentümerversammlungen (PDF)][233]
234. [Immoware24 Handbuch: Beschlusssammlung][234]
235. [SoftGuide: etg24][235]
236. [Haufe: Balkonkraftwerke, das gilt für WEG und Vermieter][236]
237. [VDIV: Balkonkraftwerke, was gilt][237]
238. [VDIV: Das Ende der analogen Belegprüfung][238]
239. [§ 29 WEG - Verwaltungsbeirat (gesetze-im-internet.de)][239]
240. [§ 26 WEG - Bestellung und Abberufung des Verwalters (gesetze-im-internet.de)][240]
241. [www.buzer.de][241]
242. [VDIV: Leistung hat ihren Preis (Verwaltervergütung)][242]
243. [Immoware24 Handbuch: Verwalterhonorarabrechnung][243]
244. [IHK Osnabrück: Der zertifizierte Verwalter im Wohnungseigentumsgesetz][244]
245. [IHK Hannover: Weiterbildungspflicht für Immobilienmakler/Verwalter][245]
246. [immoware24.de][246]
247. [Haufe: WEG-Jahresabrechnung und Betriebskostenabrechnung bei vermieteter Wohnung][247]
248. [BGH, Urteil vom 25.01.2017, VIII ZR 249/15 (rewis.io)][248]
249. [Bitkom: Anruf statt App - Kontakt zur Hausverwaltung bleibt analog (23.01.2026)][249]
250. [SoftGuide: Funktion Mieterportal][250]
251. [Vodafone Immobilienwirtschaft: Digitale Mieterkommunikation][251]
252. [App Store: Meine WBG Fürth][252]
253. [Buildium: Using a tenant portal app for easier rent payments and maintenance][253]
254. [App Store: MEAG Mieterportal][254]
255. [SoftGuide: Funktion Eigentümerportal][255]
256. [miet-check: Zählerstand-Manager][256]
257. [Aareon Sustain MeterCollect Factsheet][257]
258. [ista: Datenschutz in der Hausverwaltung][258]
259. [Dr. Datenschutz: Die Hausverwaltung einer WEG und der Datenschutz][259]
260. [VDIV-Magazin 3/2025: Digitale Barrieren müssen fallen][260]
261. [CMS: Barrierefreiheitsstärkungsgesetz - Rechtssicherheit für Unternehmen][261]
262. [App Store: Immosolution (Sprachangaben)][262]
263. [Famulor: KI-Telefonassistent für Hausverwaltungen 2026 - Leitfaden][263]
264. [SoftGuide: SMARTBRIX][264]
265. [Immoware24 Handbuch: Ticketsystem][265]
266. [VDIV-Magazin: Vereinfachte Vorgänge - Workflow-Optimierung durch Ticketsysteme][266]
267. [SoftGuide: Hausverwalter.ai][267]
268. [casavi: Workflow-Beispiele Übersicht (PDF)][268]
269. [VDIV Partnerübersicht: facilioo][269]
270. [casavi: Features][270]
271. [KI-Syndikat: Use Case Handwerker-Beauftragung][271]
272. [Dr. Datenschutz: DSGVO-Problem bei der Weitergabe von Mieterdaten an Handwerker][272]
273. [casavi: Call recognition via telephone connection (CTI)][273]
274. [CREM Solutions (iX-Haus): CTI-Telefonanbindung][274]
275. [immocloud Test (trusted.de)][275]
276. [casavi: Efficient customer communication][276]
277. [WBS Legal: WhatsApp Business und Datenschutz][277]
278. [App Store: HausBuddy][278]
279. [Allthings Case Study Weber Verwaltungen][279]
280. [yagemi: Dokumentenmanagement (DMS) – digitale Ablage][280]
281. [ki-syndikat: objego][281]
282. [trusted.de: objego Test][282]
283. [Immoware24 Handbuch: Mastervorlagen][283]
284. [ImmoScout24: Mietschuldenfreiheitsbescheinigung][284]
285. [Haus & Grund: Mietschuldenfreiheitsbescheinigung][285]
286. [WHK Controlling: GoBD und Aufbewahrungsfristen][286]
287. [Haufe: Verwaltungsunterlagen - Aufbewahrungsfristen (WEG)][287]
288. [casavi: Hybrid letter dispatch][288]
289. [VDIV: Urteil - Einladung an die veraltete E-Mail-Adresse][289]
290. [ERGO Rechtsportal: Nebenkostenabrechnung Frist][290]
291. [Berliner Mieterverein: BGH zum Einwurf-Einschreiben][291]
292. [Immoware24 Handbuch: Postausgang (E-POST-Schnittstelle)][292]
293. [Deutsche Post: E-POSTBUSINESS API für Softwarelösungen][293]
294. [skill-sprinters: KI in der Immobilien- und Hausverwaltung][294]
295. [Dr. Web: BetreiberCockpit (Prüffristen)][295]
296. [connect professional: Aareon Hausverwaltung plus 2026 - Funktionstabelle (PDF)][296]
297. [homeandsmart: casavi - moderne und vernetzte Immobilienverwaltung][297]
298. [Aareon: Leistungsbeschreibung Mareon für Wohnungsunternehmen 02.2026 (PDF)][298]
299. [LTO: BGH zu Erhaltungsmaßnahmen - WEG muss keine Vergleichsangebote einholen][299]
300. [Aareon: Leistungsbeschreibung Rechnungsportal 04/2026 (PDF)][300]
301. [IHK Düsseldorf: Die E-Rechnung - Übergangsfristen][301]
302. [Plentific und facilioo: strategische Partnerschaft][302]
303. [Plentific: Rahmenverträge][303]
304. [HITS Wartungsplaner (pfitconsult)][304]
305. [Aareon: Vortrag Wartungsverträge (PDF)][305]
306. [Aareon: Mobile Verkehrssicherung (PDF)][306]
307. [Plentific: Whitepaper Verkehrssicherheit 2023 (PDF)][307]
308. [Bundesgesundheitsministerium: Trinkwasserverordnung und Legionellen][308]
309. [Stadt Bielefeld: Legionellen - Anzeige- und Untersuchungspflichten (PDF)][309]
310. [TÜV SÜD: Betriebssicherheitsverordnung Aufzug][310]
311. [Haufe: Verkehrssicherung im Wohnungseigentum - Aufzüge][311]
312. [ista: Wie oft muss ich den Rauchwarnmelder prüfen?][312]
313. [www.din.de][313]
314. [Aareon: Infoblatt Mobile Verkehrssicherung (PDF)][314]
315. [Aareon: Referenzkundenbericht Mobile Verkehrssicherung (LEG, PDF)][315]
316. [VDIV: Praxistest (mobile Übergabe-Apps)][316]
317. [App Store: ImmoCheck App][317]
318. [VDIV: Remote-Immobilienverwaltung - Effizienz plus Transparenz][318]
319. [SIB Sachsen: Technisches Anlagenbuch (PDF)][319]
320. [App Store: MyBuilding24][320]
321. [Haufe: Privates Baurecht - unterschiedliche Mängelfristen][321]
322. [Re-Leased: Top Property Management Platforms for Maintenance Operations 2026][322]
323. [Haufe: Erhaltungsplanung (ZertVerwV)][323]
324. [bau.de: Wartung im Wohnungseigentum, WEG 2026][324]
325. [Plentific: Aareon-Yuneo-Integration und Instandhaltung][325]
326. [VDIV-Magazin: 10 Tipps zur Beantragung von Fördermitteln für WEG][326]
327. [Haufe: Fördermitteleinsatz, Beantragung von Fördermitteln][327]
328. [SoftGuide: Funktion Schadensmanagement][328]
329. [konii: Effiziente Schadenregulierung setzt beim ERP-System an (Advertorial)][329]
330. [Vodafone Immobilienwirtschaft: Digitale Schließanlage][330]
331. [Baulinks: Resivo von Dormakaba, Zutrittsverwaltung für Immobilienverwaltungen][331]
332. [Haus & Grund: Infoblatt W15 GModG Energieausweis (PDF)][332]
333. [Haus & Grund: GModG – Pflichtangaben in Immobilienanzeigen][333]
334. [HeizkostenV § 5 Ausstattung zur Verbrauchserfassung][334]
335. [Rödl: Heizkostenverteiler-Austausch, Frist 2026][335]
336. [buzer.de: § 60b GModG][336]
337. [www.gesetze-im-internet.de][337]
338. [ista: ESG-Manager][338]
339. [Vermieter-Ratgeber (IVV 10/2024): KlimaPfadfinder (PDF)][339]
340. [baulinks: Digitaler Heizungskeller - optimierter Heizungsbetrieb durch KI][340]
341. [Telekom: Smart Building bei Stadtsiedlung Heilbronn][341]
342. [VDIV aktuell: Viel ungenutztes Potenzial - WEG-Buchhaltung, Rechnungserfassung und Zahlungsverkehr][342]
343. [Impower Blog: Rechnungsverarbeitung (Praxisbeispiel)][343]
344. [ImmoScout24: Mieterkommunikation mit KI][344]
345. [konii: KI gezielt einsetzen, damit Prozesse einfacher werden (Aareon)][345]
346. [VDIV-Magazin: KI-Anruf-Service][346]
347. [fonio.ai: KI-Telefonassistent für die Hausverwaltung][347]
348. [AppFolio Newsroom: AI Agents (Realm-X Performers)][348]
349. [Yardi: Virtuoso AI Agents (11.09.2025)][349]
350. [Haufe: EU AI Act - neue Transparenzpflicht ab August 2026][350]
351. [www.ihk.de][351]
352. [ImmoGenio: Multi-Faktor-Authentifizierung (TOTP/2FA) in der Hausverwaltung][352]
353. [www.microsoft.com][353]
354. [haussoft Test (trusted.de)][354]
355. [www.ninjaone.com][355]
356. [WKO: DSGVO - Pflichten des Auftragsverarbeiters][356]
357. [Haus & Grund: Was ist ein Auftragsverarbeitungsvertrag][357]
358. [Haufe: Löschung der Interessentendaten][358]
359. [VDIV: Weniger ist mehr (Löschfristen)][359]
360. [www.rentvine.com][360]
361. [Buchhaltungssoftware für Immobilienverwaltung Vergleich 2026 (Dr. Web)][361]
362. [www.getapp.com][362]
363. [IHK-Handout GoBD-Webinar vom 19.09.2025][363]
364. [Lexware Hilfe: Wie prüft der Betriebsprüfer (Z1/Z2/Z3)][364]
365. [datenbank.nwb.de][365]
366. [www.ihk-muenchen.de][366]
367. [SoftGuide: Cloud, On-Premises oder hybride Lösung][367]
368. [enloc: EN.Tab mobile Wohnungsübergabe][368]
369. [trusted.de: Hausverwaltungssoftware im Test][369]
370. [CREM Solutions: Stammdatenimport (iX-Haus)][370]
371. [Impower: ERP-Wechsel leicht gemacht][371]
372. [Bundesnetzagentur: Datenverarbeitungsdienste und Anbieterwechsel (Data Act)][372]
373. [IT-Recht Kanzlei: SaaS-Anbieterwechsel, Wechselentgelte ab 2027][373]
374. [VDIV: Wenn die Verwaltung wechselt][374]
375. [www.haufe.de][375]
376. [Immoware24 Handbuch: Liegenschaften (ARGE-DTA-Versionen)][376]
377. [ista Developer Portal][377]
378. [CREM Solutions: iX-Haus Heizkosten plus][378]
379. [VDIV Partnerübersicht: Impower][379]
380. [immowelt: Mietrechtsreform 2026, Möblierungszuschlag][380]
381. [ImmoScout24: Mietvertrag für möblierte Wohnung][381]
382. [captain.legal: Möblierungszuschlag für möbliertes WG-Zimmer][382]
383. [miet-check: WG vermieten, Mietvertrag für Vermieter][383]
384. [Stiftung Warentest: WG-Mietvertrag, drei Varianten][384]
385. [ImmoScout24: WG vermieten][385]
386. [Fairwalter: Datenblatt][386]
387. [immowelt: Mietrechtsreform 2026, Änderungen für Vermieter][387]
388. [dejure.org][388]
389. [SoftGuide-Ausschreibung: Fachhochschule sucht Software zur Verwaltung von Unterkünften][389]
390. [GetApp: Livinsoft][390]
391. [Smoobu: Channel Manager für Ferienwohnungen][391]
392. [Lodgify: Channel-Manager-Software im Vergleich][392]
393. [hackceleration: Ferienhaus-Software Vergleich 2026][393]
394. [Bundesnetzagentur: Kurzzeitvermietungs-Verordnung][394]
395. [EUR-Lex: Verordnung (EU) 2024/1028][395]
396. [Wohnungsbindungsgesetz (WoBindG)][396]
397. [Stadt München: Ablauf der Mietpreis- und Belegungsbindung][397]
398. [Zweite Berechnungsverordnung (II. BV)][398]
399. [WoBindG § 8a][399]
400. [crem solutions: iX-Haus Mitgliederverwaltung][400]
401. [Aareon: Factsheet Mitgliederwesen][401]
402. [ÖVI: Mietzins und Betriebskosten (MRG)][402]
403. [RIS Österreich: § 21 MRG][403]
404. [law.ch: Mietzinserhöhung, Formular- und Begründungspflicht][404]
405. [Beobachter: Ein fehlendes Detail macht die Anfangsmiete ungültig][405]
406. [VDIV-Verwalter-Monitor: ERP-Software, Zufriedenheit und Wechselbereitschaft][406]
407. [VDIV-Magazin: Der ERP-Markt im Wandel][407]
408. [trusted.de: Immoware24 Test][408]
409. [VDIV aktuell: Schritt für Schritt zur neuen Software][409]
410. [VDIV aktuell: VDIV Verwalter-Monitor][410]
411. [softwareabc24: Wie viel kostet eine Hausverwaltungssoftware?][411]
412. [softwareabc24: Wie viel kostet eine Vermieter Software?][412]
413. [OMR Reviews: immocloud][413]
414. [drweb: CRM für Hausverwaltungen][414]
415. [Deutscher Mieterbund: Bundestag beschliesst Reformpaket für mehr Mieterschutz][415]
416. [www.gleisslutz.com][416]
417. [www.haufe.de][417]
418. [VDIV: Energieausweise ab 2027 digital und deutlich umfangreicher][418]
419. [www.gmodg.bund.de][419]
420. [Haufe: CO2-Kosten - Vermieter zahlen deutlich mehr][420]
421. [TKG § 72 Glasfaserbereitstellungsentgelt][421]
422. [Bundestag hib 692/2026: CO2-Preis 2027][422]
423. [beck-aktuell: Bericht der Expertengruppe Mietrecht (14.12.2026)][423]
424. [CMS: Mietrechtsreform 2026 - was der Bundestag beschlossen hat][424]
425. [www.gesetze-im-internet.de][425]
426. [Berliner MieterGemeinschaft: Kaution][426]
427. [Gesetze im Internet: § 557a BGB][427]
428. [www.bundestag.de][428]
429. [Haufe: Mietpreisbremse läuft weiter bis Ende Dezember 2029][429]
430. [Haufe: Kündigung - Form und Inhalt][430]
431. [immowelt: Untervermietung - Vertrag][431]
432. [www.buzer.de][432]
433. [Rechtliche Einheit von Stellplatz und Wohnraummietvertrag nicht isoliert kündbar][433]
434. [www.buzer.de][434]
435. [HeizkostenV § 12 Kürzungsrecht, Übergangsregelungen][435]
436. [Berliner Mieterverein Info 186: Kürzungsrechte bei der Heizkostenabrechnung][436]
437. [www.haufe.de][437]
438. [vdiv.de][438]
439. [Haufe: Keine Ausschlussfrist bei Gewerberaum][439]
440. [www.haufe.de][440]
441. [lexetius.com][441]
442. [www.etl.de][442]
443. [www.gesetze-im-internet.de][443]
444. [www.steuerschroeder.de][444]
445. [Steuertipps: Als Mieter haushaltsnahe Dienstleistungen absetzen][445]
446. [IWW: Flächenbezogener Verzicht auf die Steuerfreiheit (§ 9 UStG)][446]
447. [Bundesfinanzhof, Urteil vom 10.12.2020, Az. V R 41/19][447]
448. [www.eba.europa.eu][448]
449. [Commerzbank: Umstellung von MT-Formaten auf camt-Formate in EBICS][449]
450. [GoCardless: Wann wird ein SEPA-Mandat ungültig?][450]
451. [IHK Schwerin: Melde- und Benachrichtigungspflichten (Art. 33 DSGVO)][451]
452. [IHK Köln: Barrierefreiheit von Dienstleistungen und Produkten][452]
453. [IHK Bremen: BFSG - Pflichten für Unternehmen][453]
454. [Heuking: KI-Omnibus 2026 - Trilog-Einigung zur Änderung des AI Act][454]
455. [www.gesetze-im-internet.de][455]
456. [Berliner Mieterverein: 20 Fragen und Antworten zu Rauchwarnmeldern][456]
457. [co2online: Feuerstättenschau][457]
458. [ohne-makler.net: E-Check-Pflicht][458]
459. [www.ista.com][459]
460. [immocloud Tool-Profil (KI-Syndikat)][460]
461. [Buhl: WISO Vermieter 365][461]
462. [SoftGuide: hellohousing][462]
463. [softwareabc24: Wohnify][463]
464. [softwareabc24: SCALARA][464]
465. [Aareon: Leistungsbeschreibung PowerHaus (05/2026)][465]
466. [DOMUS Produktbroschüre 2026][466]
467. [konii: Aareon NEXT 2026 - KI wird zum digitalen Teamplayer][467]
468. [Aareon: Leistungsbeschreibung KARTHAGO (05/2026)][468]
469. [Capterra: Win-CASA][469]
470. [KI-Syndikat: GFAD (haussoft, immo4u)][470]
471. [casavi Pressemitteilung Rebranding 2026][471]
472. [Capterra: hausify][472]
473. [Docusign: Kundenspotlight Immomio][473]
474. [omr.com][474]
475. [Buildium: Buildium vs AppFolio][475]
476. [Dupple: Best Property Management Software in 2026][476]
477. [Capterra: TenantCloud][477]
478. [WEG-Verwalter-Software: die 7 besten Programme 2026 (Hackceleration)][478]
479. [Capterra: hellohousing][479]
480. [trusted.de: DOMUS Test][480]
481. [trusted.de: Beste Immobilienverwaltung Software][481]
482. [trusted.de: objego Nutzerbewertung][482]
483. [Vermietet.de Bewertungen (ErfahrungenScout)][483]
484. [Bitkom: Jeder Fünfte fragt bei der Nebenkostenabrechnung die KI][484]
485. [VDIV: Branchenbarometer 2026 - Digitalisierung steigt auf der Prioritätenliste][485]
486. [VDIV Presse: Branchenbarometer 2026 - Immobilienverwaltungen zunehmend überlastet][486]
487. [www.beck-aktuell.de][487]
488. [Jura Online: BAG verneint Anscheinsbeweis beim Einwurf-Einschreiben (06.08.2026)][488]

[1]: <https://www.yagemi.de/blog/digitalisierung/hausverwaltung-software-mieterportal/>
[2]: <https://partner.haufe-lexware.com/fileadmin/user_upload/Lexware_hausverwaltung_Datenblatt.pdf>
[3]: <https://helpcenter.objego.de/hc/de/articles/30687622986257-Wie-kann-ich-Garagen-Stellpl%C3%A4tze-in-objego-erfassen-und-verwalten>
[4]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/V11%20-%20Wohnfla%CC%88che.pdf>
[5]: <https://dejure.org/dienste/vernetzung/rechtsprechung?Text=BGHZ+208%2C+18>
[6]: <https://www.softguide.de/programm/verwaltio>
[7]: <https://www.software24.com/media/pdf/17/ca/11/CRM-Beschreibung-und-Bedienhinweise.pdf>
[8]: <https://www.haufe.de/id/beitrag/anlagen-v-einkuenfte-aus-vermietung-und-verpachtung-v-61-grundstuecksgemeinschaften-HI16887062.html>
[9]: <https://www.gesetze-im-internet.de/heizkostenv/__9b.html>
[10]: <https://www.ista.com/de/kontakt-service/fachwissen/eichfrist-wasserzaehler-waermezaehler>
[11]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/iX-Haus-Schluesselverwaltung.pdf>
[12]: <https://lex-blog.de/wp-content/uploads/2024/06/20240606_2025_Lexware_hausverwaltung_Datenblatt.pdf>
[13]: <https://www.objego.de/funktionen/vorlagen-vemieter/mietvertrag-garagen-stellplaetze/>
[14]: <https://help.immocloud.de/de/articles/11538460-digitale-mietvertrage-erstellen>
[15]: <https://www.123recht.de/muster/Untermietvertrag-fuer-Wohnung-Generator--sg130.html>
[16]: <https://www.wonder.legal/de/modele/untermietvertrag>
[17]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-18-zeitmietvertrag-das-mietverhaeltnis-auf-bestimmte-zeit.htm>
[18]: <https://www.heise.de/download/specials/Hausverwaltungssoftware-im-Vergleich-7151831>
[19]: <https://www.berliner-mieterverein.de/aktuelles/newsletter/untermietvertraege-diese-7-punkte-sollten-sie-beachten.htm>
[20]: <https://www.immobilienscout24.de/wissen/vermieten/kuendigungsfrist-moeblierter-wohnraum.html>
[21]: <https://bmgev.de/mieterecho/artikel/untervermietung--was-ist-erlaubt>
[22]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-8-untermiete-und-untervermietung-hauptmieter-und-untermieter.htm>
[23]: <https://rewis.io/urteile/urteil/u0a-12-10-2011-viii-zr-25110/>
[24]: <https://www.haufe.de/recht/weitere-rechtsgebiete/miet-immobilienrecht/bgh-urteil-zur-untervermietung_214_615734.html>
[25]: <https://www.immobilienscout24.de/wissen/vermieten/wohnungsgeberbestaetigung.html>
[26]: <https://www.immobilienscout24.de/wissen/vermieten/verteilerschluessel-personenanzahl-wohnflaeche.html>
[27]: <https://bmgev.de/mietrecht/tipps/untermietzuschlag>
[28]: <https://www.immobilienscout24.de/wissen/vermieten/news-bgh-urteil-untervermietung-nach-auszug.html>
[29]: <https://www.lto.de/recht/nachrichten/n/viiizr22823-bgh-untervermietung-gewinn-mietrecht-berechtigtes-interesse>
[30]: <https://www.berliner-mieterverein.de/recht/bgh/untervermietung-15/>
[31]: <https://bmgev.de/mietrecht/urteile/kuendigung-wegen-unerlaubter-untervermietung>
[32]: <https://www.etl-rechtsanwaelte.de/stichworte/kuendigungsgruende-mietwohnung/untervermietung-unbefugt>
[33]: <https://www.gesetze-im-internet.de/bgb/__565.html>
[34]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-110-zwischenvermietung-und-mieterschutz-%C2%A7565-bgb.htm>
[35]: <https://www.immobilienscout24.de/wissen/vermieten/kuendigungsfrist-stellplatz.html>
[36]: <https://www.berliner-mieterverein.de/recht/bgh/garagenkuendigung.htm>
[37]: <https://www.ergo.de/de/rechtsportal/mietrecht/ein-haus-fuers-auto-der-garagenmietvertrag>
[38]: <https://www.anwalt24.de/urteile/bgh/2011-12-13/viii-zr-286_10>
[39]: <https://www.steuerschroeder.de/steuergesetze/ustae/4.12.2>
[40]: <https://www.ihk.de/sbh/unternehmer/recht-steuern/steuern/kleinunternehmerregelung-5678528>
[41]: <https://www.berliner-mieterverein.de/recht/bgh/stellplatz-mieterhoehung.htm>
[42]: <https://www.gesetze-bayern.de/Content/Rtf/Y-300-Z-BECKRS-B-2023-N-31501?all=False>
[43]: <https://www.justiz.bayern.de/gerichte-und-behoerden/amtsgerichte/muenchen/presse/2020/10.php>
[44]: <https://www.haufe.de/id/beitrag/mietermodernisierung-22-e-mobilitaet-HI16777458.html>
[45]: <https://v2charge.com/de/wallbox-mietwohnung/>
[46]: <https://www.finanztip.de/staffelmiete/>
[47]: <https://www.buzer.de/gesetz/6597/b17876.htm>
[48]: <https://www.destatis.de/DE/Themen/Wirtschaft/Preise/Verbraucherpreisindex/Methoden/Erlaeuterungen/informationen-zur-wertsicherungsklauseln.html>
[49]: <https://www.gesetze-im-internet.de/bgb/__557b.html>
[50]: <https://www.beck-aktuell.de/heute-im-recht/rechtspolitik-gesetzgebung/mietrechtsreform-bundestag-mietpreisbremse-mieterschuttz-2026-12-17>
[51]: <https://www.bundestag.de/presse/hib/kurzmeldungen-1245644>
[52]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-20-mieterhoehungen-nach-%C2%A7558-bgb-berliner-mietspiegel-jahressperrfrist-vergleichsmiete-kappungsgrenze-zustimmungserfordernis/>
[53]: <https://www.gesetze-im-internet.de/bgb/__558.html>
[54]: <https://trusted.de/vermietet-de>
[55]: <https://www.haufe.de/immobilien/wirtschaft-politik/mietspiegel-reform-immobilienbranche-gegen-ausweitung_84342_484664.html>
[56]: <https://www.finanztip.de/mietwohnung-modernisierung>
[57]: <https://www.buzer.de/559e_BGB.htm>
[58]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-169-die-mietpreisbremse-bei-wiedervermietung.htm>
[59]: <https://www.lto.de/recht/nachrichten/n/bundestag-verlaengert-mietpreisbremse-bis-2029>
[60]: <https://www.haufe.de/immobilien/verwaltung/mietkaution/hoehe-faelligkeit-und-zahlung_258_159838.html>
[61]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-7-mietkaution-und-die-rechte-des-mieters.htm>
[62]: <https://stadt.muenchen.de/dam/Home/Stadtverwaltung/Sozialreferat/wohnungsamt/Mietberatung/LHM-Infoblatt-Ordentliche-Kuendigung.pdf>
[63]: <https://www.aareon.de/sixcms/media.php/23/Erweiterungsoption%20Wechselmanagement.pdf>
[64]: <https://www.ista.com/de/blog/vermieten-verwalten/in-3-schritten-zum-erfolgreichen-mieterwechsel/>
[65]: <https://www.softguide.de/programm/novalis-haus-und-mietverwaltungsprogramm>
[66]: <https://www.ihk.de/rheinhessen/rechtundsteuern/gewerberecht/gewerberaummietvertrag-1449730>
[67]: <https://www.gesetze-im-internet.de/prkg/__3.html>
[68]: <https://www.ihk.de/chemnitz/recht-und-steuern/rechtsinformationen/gewerberecht/nach-branchen/immobilenwirtschaft/pflichten-vermieter-2994118>
[69]: <https://www.gesetze-im-internet.de/bmg/__19.html>
[70]: <https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-mietrecht-1245302>
[71]: <https://content.immoware24.de/content/manual/4_Dashboard.pdf>
[72]: <https://www.softguide.de/funktion/leerstandsmanagement>
[73]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/Final_073_Leistungsbeschreibung_Wohnungshelden_202508.pdf>
[74]: <https://wordpress.org/plugins/bsdimmo/>
[75]: <https://omr.com/en/reviews/product/everreal>
[76]: <https://www.datenschutzkonferenz-online.de/media/oh/OH_Einholung_von_Selbstauskuenften_Mietinteressenten_V2_Anhang.pdf>
[77]: <https://www.ihk.de/halle/recht/datenschutz/anforderungen-an-mieterselbstauskuenfte-7006304>
[78]: <https://www.immobilienscout24.de/wissen/mieten/bonitaetsauskunft.html>
[79]: <https://uploads-ssl.webflow.com/5f3639fc341cd56ce35e1043/61925e8f6b1636674f40b6b1_CaseStudy_MIAG.pdf>
[80]: <https://www.docusign.com/de-de/fallstudien/prozessoptimierung-durch-digitale-vermietung-und-docusign-esignature-bei-immomio>
[81]: <https://www.drweb.de/mietvertrag-e-signatur-hausverwaltung-acrobat-soda/>
[82]: <https://www.noerr.com/de/insights/elektronische-signaturen-in-der-immobilienwirtschaft---vertraege-rechtssicher-digital-unterzeichnen>
[83]: <https://vdiv.de/publikationen/magazine/detail/hier-greift-eins-ins-andere-best-practice-digitale-wohnungsuebergabe>
[84]: <https://www.heise.de/download/specials/immocloud-im-Test-Immobilienverwaltung-fuer-Vermieter-und-Hausverwalter-11226206>
[85]: <https://www.buhl.de/software/wiso-hausverwalter-365/>
[86]: <https://www.drweb.de/hausverwaltungssoftware-vergleich/>
[87]: <https://deutschesmietrecht.de/betriebskosten/724-mietrueckstaende-zahlungen-verbuchung.html>
[88]: <https://www.haufe.de/id/beitrag/miete-5-verzug-HI923439.html>
[89]: <https://www.immoware24.de/wp-content/uploads/2017/02/3_Wichtige_Einstiegstipps.pdf>
[90]: <https://www.drweb.de/banking-software-vergleich/>
[91]: <https://www.immoware24.de/wp-content/uploads/2022/04/Produktbroschuere_Immoware24.pdf>
[92]: <https://www.gerlingen.de/-/Dienstleistungen/uebernahme-von-mietrueckstaenden-waehrend-des-bezugs-von-buergergeld-beantragen/vbid6025423>
[93]: <https://buhl.de/vermieter-web/tag/mietschulden>
[94]: <https://gocardless.com/de/handbuch/sepa/vorabankuendigungen>
[95]: <https://www.aareal-bank.com/fileadmin/02_Kunden/06_Downloads_PDF/2024/FF_Mietenmanagement.pdf>
[96]: <https://content.immoware24.de/content/manual/BAS_Informationen.pdf>
[97]: <https://www.ihk.de/sbh/unternehmer/recht-steuern/empfaengerpruefung-bei-ueberweisungen-6749238>
[98]: <https://www.datev.de/web/de/berufsgruppenuebergreifend/gesetzliche-themen/payment/verification-of-payee>
[99]: <https://www.buildium.com/blog/6-must-have-property-management-accounting-tools/>
[100]: <https://www.otto-schmidt.de/news/zivil-und-zivilverfahrensrecht/weg-voraussetzungen-fur-eine-schlussige-jahresgesamtabrechnung-2020-11-18.html>
[101]: <https://vdiv.de/aktuelles/advertorials-details/treuhandkonten-direkt-aus-ihrer-hausverwaltungssoftware>
[102]: <https://landager.com/de/docs/tenant-portal/paying-rent-in-the-tenant-portal>
[103]: <https://housinganywhere.com/de/online-mietzahlung>
[104]: <https://www.software24.com/media/pdf/7e/75/3c/Mahnen.pdf>
[105]: <https://www.haufe.de/id/beitrag/9-hausgeldinkasso-i-ueberblick-HI15273702.html>
[106]: <https://deutschesmietrecht.de/mietvertrag/tipps-vermieter-mietvertrag-mietrecht/436-mietrueckstaende-verzugszinsen-berechnen.html>
[107]: <https://www.gesetze-im-internet.de/bgb/BJNR001950896.html>
[108]: <https://www.hausundgrund.de/verein/heide/blog/kuendigung-wegen-zahlungsverzugs-was-ist-die-schonfristzahlung>
[109]: <https://www.rentmanager.com/accounting/>
[110]: <https://www.lto.de/recht/nachrichten/n/reform-mietrecht-index-moeblierung-schonfrist-2026>
[111]: <https://www.haufe.de/immobilien/verwaltung/bgh-nachzahlung-von-miete-heilt-ordentliche-kuendigung-nicht_258_379062.html>
[112]: <https://www.haufe.de/id/beitrag/hausgeld-mahnwesen-zertverwv-4-inkasso-HI15466025.html>
[113]: <https://www.creditreform.de/fileadmin/user_upload/Creditreform_Koeln/docs/NEU_Produktblatt_Creditreform_Mahnwesen.pdf>
[114]: <https://www.ista.com/de/kontakt-service/fachwissen/abflussprinzip/>
[115]: <https://www.ihk.de/dresden/hauptnavigation/recht-steuern/erechnung-6232764>
[116]: <https://haufe.de/id/beitrag/e-rechnung-was-vermieter-wissen-muessen-HI16738255.html>
[117]: <https://www.etl.de/e-rechnung/vermietung-verpachtung/>
[118]: <https://www.dihk.de/de/serviceportal/fuer-gewerbetreibende-unternehmer/recht-regeln-und-sicherheit/e-rechnung-2027-endet-fuer-groessere-betriebe-die-allgemeine-uebergangsfrist--194590>
[119]: <https://omr.com/de/reviews/contenthub/rechnungsfreigabe-mittelstand>
[120]: <https://vdiv.de/publikationen/magazine/detail/ki-unterstuetzung-beim-rechnungseingang>
[121]: <https://www.softguide.de/programm/hausverwaltung>
[122]: <https://www.haufe.de/id/beitrag/jahresabrechnung-1-grundsaetze-HI8888955.html>
[123]: <https://immoware24.de/wp-content/uploads/2025/01/12_SEVinWEG-Objekten.pdf>
[124]: <https://vdiv.de/aktuelles/urteile/details/hausgeld-treuhandkonten-des-verwalters-sind-verboten>
[125]: <https://www.haufe.de/id/beitrag/konten-im-wohnungseigentum-HI636804.html>
[126]: <https://www.lexware.de/wissen/buchhaltung-finanzen/gobd>
[127]: <https://www.lfst.bayern.de/fileadmin/RESSOURCEN/INFORMATIONEN/Steuerinfos/Weitere_Themen/Aussenpruefung/2019-11-28-GoBD-1.pdf>
[128]: <https://www.immoware24.de/wp-content/uploads/2017/02/Update-Info_Schnittstelle_Buchungsexport.pdf>
[129]: <https://www.datev-community.de/t5/Technisches-zu-Software/Hausverwaltungssoftware/m-p/485138>
[130]: <https://www.softguide.de/funktion/darlehensverwaltung>
[131]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Hypothekenbuchhaltung.pdf>
[132]: <https://www.haufe-akademie.de/blog/themen/immobilien-themenbereiche/hausverwaltung/amp/>
[133]: <https://www.immoware24.de/wp-content/uploads/2025/01/11_AbrechnungWEG-Verwaltung.pdf>
[134]: <https://www.buhl.de/steuer/ratgeber/anlage-v/>
[135]: <https://www.lexware.de/funktionen/anlagenverwaltung/>
[136]: <https://www.buhl.de/wiso-hausverwalter/>
[137]: <https://www.haufe.de/id/beitrag/feststellungserklaerung-2025-ueber-einheitliche-und-gesond-11-anlage-fe-v-HI17108196.html>
[138]: <https://www.hausundgrund.de/verein/frankfurtammain/fachwissen/2025071/Gewerbemietvertr%C3%A4ge>
[139]: <https://betriebs-berater.ruw.de/steuerrecht/urteile/Merkmal-ausschliesslich-beim-Verzicht-auf-die-Umsatzsteuerbefreiung-nach--4-Nr.-12-UStG-16474>
[140]: <https://www.iww.de/mbp/steuern-und-bilanzierung-aktuell/umsatzsteuer-aktuelle-umsatzsteuerliche-brennpunkte-bei-der-vermietung-von-grundstuecken-f84671>
[141]: <https://www.steuerschroeder.de/blog/?p=41587>
[142]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-117-haushaltsnahe-dienstleistungen-und-handwerkerleistungen-im-mietrecht-nach-%C2%A735a-estg-steuerbescheinigung-ueber-betriebskosten.htm>
[143]: <https://www.haufe.de/id/beitrag/hilbertwolf-abc-fuehrer-lst-wohnungseigentuemergemeinschaft-HI7473383.html>
[144]: <https://www.haufe.de/id/beitrag/zinsabschlagsteuer-HI637609.html>
[145]: <https://www.smartsteuer.de/online/lexikon/e/erhaltungsruecklage/>
[146]: <https://immoware24.de/wp-content/uploads/2025/01/4_Dashboard.pdf>
[147]: <https://www.immobilienscout24.de/anbieten/private-anbieter/lp/vermietetde.html>
[148]: <https://www.appfolio.com/features/accounting-and-reporting>
[149]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/iX-Haus-Dynamische-Tabellen.pdf>
[150]: <https://lex-blog.de/wp-content/uploads/2023/08/Lexware_hausverwaltung_Datenblatt_2024.pdf>
[151]: <https://www.drweb.de/betriebskostenabrechnung-software-vergleich/>
[152]: <https://www.gesetze-im-internet.de/betrkv/__2.html>
[153]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-85-umlagefaehige-betriebskosten-oder-nebenkosten-das-duerfen-vermieter-abrechnen.htm>
[154]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-526-sonstige-betriebskosten-HI15985791.html>
[155]: <https://bmgev.de/verteilerschluessel-umlagemassstab>
[156]: <https://www.iww.de/mk/wohnraummiete/heizkosten-abrechnung-nach-abflussprinzip-ist-unzulaessig-f56751>
[157]: <https://www.gesetze-im-internet.de/bgb/__556a.html>
[158]: <https://content.immoware24.de/content/manual/10_AbrechnungMietverwaltung.pdf>
[159]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-361-grundsaetze-HI1840845.html>
[160]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-363-vorwegabzug-bei-einzelnen-betriebskosten-HI1840847.html>
[161]: <https://www.immoportal.com/verwalten/immobilienverwaltung/die-nebenkostenabrechnung-bei-mieterwechsel-was-ist-zu-beachten>
[162]: <https://www.immowelt.de/ratgeber/vermieten/betriebskostenabrechnung>
[163]: <https://www.heise.de/download/specials/objego-im-Test-Immobilien-einfach-verwalten-und-vermieten-9163013>
[164]: <https://www.haufe.de/immobilien/verwaltung/bgh-umsatzsteuer-auf-nebenkosten-bei-der-gewerbemiete_258_532154.html>
[165]: <https://www.haufe.de/immobilien/verwaltung/bgh-begriff-center-management-ist-unklar_258_82834.html>
[166]: <https://www.gesetze-im-internet.de/heizkostenv/BJNR002610981.html>
[167]: <https://www.gesetze-im-internet.de/heizkostenv/__6a.html>
[168]: <https://www.ista.com/de/dienstleistungen/heizkostenabrechnung/abrechnungsinformationen/>
[169]: <https://www.haufe.de/immobilien/verwaltung/unterjaehrige-verbrauchsinformation-fristen-fuer-verwalter_258_644426.html>
[170]: <https://www.gesetze-im-internet.de/heizkostenv/__9a.html>
[171]: <https://www.haufe.de/id/beitrag/heizoelverbuchung-weg-HI1241128.html>
[172]: <https://www.vzbv.de/sites/default/files/downloads/2020/01/30/marktwaechter-energie-checkliste-heizkostenabrechnungen.pdf>
[173]: <https://vdiv.de/news-details/uebergangsfrist-endet-verbrauchserfassung-bei-zentralen-waermepumpen-ab-oktober-2025-pflicht>
[174]: <https://www.ista.com/de/loesungen/heizkostenabrechnung-waermepumpe/>
[175]: <https://www.bundeswirtschaftsministerium.de/Redaktion/DE/Artikel/Energie/berechnung-aufteilung-kohlendioxidkosten>
[176]: <https://www.haufe.de/id/beitrag/co2-preis-aufteilung-zwischen-vermieter-und-mieter-21-die-einzelnen-stufen-HI15467905.html>
[177]: <https://www.gesetze-im-internet.de/co2kostaufg/__6.html>
[178]: <https://www.buzer.de/6_CO2KostAufG.htm>
[179]: <https://bmgev.de/mieterecho/artikel/formelle-anforderungen-an-eine-betriebskostenabrechnung-und-inhaltliche-berichtigung-nach-ablauf-der-abrechnungsfrist>
[180]: <https://www.haufe.de/immobilien/verwaltung/betriebskostenabrechnung/die-haeufigsten-fallen_258_295018.html>
[181]: <https://www.ki-syndikat.de/usecases/immobilien/06-nebenkostenabrechnung/>
[182]: <https://www.gesetze-im-internet.de/bgb/__560.html>
[183]: <https://www.immowelt.de/ratgeber/vermieten/betriebskostenvorauszahlung>
[184]: <https://www.iww.de/mk/archiv/betriebskosten-formell-ordnungsgemaesse-abrechnung-korrektur-auch-nach-fristablauf-moeglich-f17664>
[185]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-53-berichtigung-von-abrechnungen-HI1688731.html>
[186]: <https://www.iww.de/fmp/forderungsrecht/zugangsnachweis-zugang-von-abrechnungen-dokumentieren-f112901>
[187]: <https://www.gesetze-im-internet.de/bgb/__556.html>
[188]: <https://www.berliner-mieterverein.de/magazin/online/hintergrund/digitale-belege-fuer-betriebskosten.htm>
[189]: <https://www.osborneclarke.com/de/insights/digitalisierung-der-immobilienwirtschaft-der-wandel-von-betriebskostenbelegen-von-papier>
[190]: <https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Nebenkostenprivileg/artikel.html>
[191]: <https://www.bundesregierung.de/breg-de/aktuelles/digitalisierung-deutschland-telekommunikationsgesetz-2438672>
[192]: <https://www.iww.de/mk/wohnraummiete/betriebskostenabrechnung-grundsteuer-bei-mischnutzung-kein-vorwegabzug-fuer-gewerblich-genutzte-einheiten-f106866>
[193]: <https://rewis.io/urteile/urteil/xcv-10-05-2017-viii-zr-7916/>
[194]: <https://www.gesetze-im-internet.de/enwg_2005/__42b.html>
[195]: <https://www.solarserver.de/2025/11/28/solarize-plattform-integriert-mieterstrom-als-nebenbuch/>
[196]: <https://www.adac.de/rund-ums-fahrzeug/elektromobilitaet/laden/lademoeglichkeiten-mehrfamilienhaeusern/>
[197]: <https://www.mennekes.de/fileadmin/MEN-Deutschland/emobility/01_documents/10_sonstiges/mennekes_flyer_foerderprogramm_mehrparteienhaus_de_0426.pdf>
[198]: <https://dejure.org/gesetze/WEG/16.2.html>
[199]: <https://www.gesetze-im-internet.de/woeigg/WEG.pdf>
[200]: <https://www.softguide.de/ausschreibungen/immobilienunternehmen-sucht-hausverwaltungssoftware-weg-mv-sev>
[201]: <https://vdiv.de/publikationen/magazine/detail/kostenverteilung-praxisnah-geregelt-die-neufassung-des-16-abs-2-weg-loest-16-abs-2-bis-4-weg-a-f-ab-die-regelungen-hatten-sich-als-wenig-praktikabel-erwiesen>
[202]: <https://www.haufe.de/id/beitrag/kostenverteilung-weg-HI636808.html>
[203]: <https://www.haufe.de/immobilien/verwaltung/bgh-jahresabrechnung-bei-untergemeinschaften_258_549376.html>
[204]: <https://vdiv.de/aktuelles/urteile/details/bgh-justiert-seine-rechtsprechung-zur-jahresabrechnung-in-mehrhausanlagen-mit-untergemeinschaften>
[205]: <https://vdiv.de/publikationen/magazine/detail/die-faelligkeitstheorie-zu-den-rechten-und-pflichten-aus-abrechnungsspitzen-bei-unterjaehrigem-eigentuemerwechsel-kurz-wer-kassiert-wer-zahlt-nach>
[206]: <https://vdiv.de/publikationen/magazine/detail/10-tipps-zum-umgang-mit-eigentuemerwechseln>
[207]: <https://www.gesetze-im-internet.de/woeigg/__28.html>
[208]: <https://www.haufe.de/id/beitrag/wirtschaftsplan-31-grundsaetze-HI9021943.html>
[209]: <https://content.immoware24.de/content/manual/3_Wichtige_Einstiegstipps.pdf>
[210]: <https://www.software24.com/media/pdf/2f/35/40/SEV8DK7KuNOZJomG.pdf>
[211]: <https://www.haufe.de/id/beitrag/sonderumlage-1-grundsaetze-HI14943367.html>
[212]: <https://www.haufe.de/immobilien/verwaltung/bgh-anteil-an-sonderumlage-muss-bestimmbar-sein_258_624428.html>
[213]: <https://www.haufe.de/id/beitrag/jahresabrechnung-241-zufuehrungen-HI8888993.html>
[214]: <https://www.anwalt24.de/urteile/bgh/2009-12-04/v-zr-44_09>
[215]: <https://www.gesetze-im-internet.de/zvg/__10.html>
[216]: <https://rewis.io/urteile/urteil/xal-10-10-2013-v-zr-27112/>
[217]: <https://rewis.io/service/pdf/urteile/3pn-20-09-2024-v-zr-19523.pdf>
[218]: <https://www.haufe.de/immobilien/verwaltung/bgh-nur-zahlungsrelevante-fehler-kippen-jahresabrechnung_258_635188.html>
[219]: <https://vdiv.de/publikationen/magazine/detail/11-tipps-rund-um-den-neuen-vermoegensbericht-was-gehoert-rein-und-warum-ist-das-so>
[220]: <https://www.haufe.de/immobilien/verwaltung/bgh-weg-heizkostenabrechnung-zwingend-nach-verbrauch_258_82848.html>
[221]: <https://rewis.io/urteile/urteil/5ii-17-02-2012-v-zr-25110/>
[222]: <https://www.gesetze-im-internet.de/woeigg/__21.html>
[223]: <https://www.gesetze-im-internet.de/woeigg/BJNR001750951.html>
[224]: <https://www.gesetze-im-internet.de/woeigg/__24.html>
[225]: <https://vdiv.de/partneruebersicht/vulcavo>
[226]: <https://vdiv.de/publikationen/magazine/detail/neue-beschluesse-nach-der-weg-reform-2020-vdiv-deutschland-veroeffentlicht-beschlussvorlagensammlung>
[227]: <https://vdiv.de/aktuelles/urteile/details/versammlungsleitung-umgang-mit-fehlenden-oder-fehlerhaften-textform-stimmrechtsvollmachten>
[228]: <https://vdiv.de/publikationen/magazine/detail/keine-panik>
[229]: <https://www.gesetze-im-internet.de/woeigg/__25.html>
[230]: <https://vdiv.de/aktuelles/urteile/details/1a-die-virtuelle-versammlung-ist-da>
[231]: <https://casavi.com/en/software/hybrid-assemblies/>
[232]: <https://vdiv.de/publikationen/magazine/detail/der-umlaufbeschluss-die-gesetzlich-geregelte-neue-form-und-wie-man-sie-umsetzt>
[233]: <https://cdn.pantaenius.com/content/user_upload/Files/SACH/Branchen/Wohnungswirtschaft/5%20Virtuelle%20Eigent%C3%BCmerversammlungen%20-%20R%C3%BCdiger%20Fritsch.pdf>
[234]: <https://immoware24.de/wp-content/uploads/2025/01/16_Beschlussammlung.pdf>
[235]: <https://www.softguide.de/programm/etg24>
[236]: <https://www.haufe.de/immobilien/verwaltung/balkonkraftwerk-das-gilt-fuer-weg-vermieter_258_626800.html>
[237]: <https://vdiv.de/news-details/balkonkraftwerke-was-gilt>
[238]: <https://vdiv.de/publikationen/magazine/detail/das-ende-der-analogen-belegpruefung>
[239]: <https://www.gesetze-im-internet.de/woeigg/__29.html>
[240]: <https://www.gesetze-im-internet.de/woeigg/__26.html>
[241]: <https://www.buzer.de/26_WEG.htm>
[242]: <https://vdiv.de/publikationen/magazine/detail/leistung-hat-ihren-preis>
[243]: <https://content.immoware24.de/content/manual/9_Verwalterhonorarabrechnung.pdf>
[244]: <https://www.ihk.de/osnabrueck/recht-und-fair-play/handel-und-gewerbe/makler-bautraeger-baubetreuer/der-zertifizierte-verwalter-im-wohnungseigentumsgesetz-5066114>
[245]: <https://www.ihk.de/hannover/hauptnavigation/recht/gewerberecht/weiterbildungspflicht-fuer-immobilienmakler-verwalter-5222378>
[246]: <https://immoware24.de/wp-content/uploads/2025/01/Glossar.pdf>
[247]: <https://www.haufe.de/id/beitrag/8-rechnungswesen-und-finanzverwaltung-iv-weg-jahresabrechnung-und-betriebskostenabrechnung-bei-vermieteter-wohnung-HI15273862.html>
[248]: <https://rewis.io/urteile/urteil/wmc-25-01-2017-viii-zr-24915/>
[249]: <https://www.bitkom.org/Presse/Presseinformation/Anruf-statt-App-Kontakt-Hausverwaltung-analog>
[250]: <https://www.softguide.de/funktion/mieterportal>
[251]: <https://www.vodafone.de/immobilienwirtschaft/magazin/blog/digitale-mieterkommunikation.html>
[252]: <https://apps.apple.com/de/app/meine-wbg-f%C3%BCrth/id6748675116>
[253]: <https://www.buildium.com/blog/tenant-portal-app-easy-for-rent-payments-and-maintenance/>
[254]: <https://apps.apple.com/us/app/id1525508080>
[255]: <https://www.softguide.de/funktion/eigentuemerportal>
[256]: <https://www.miet-check.de/zaehlerstand-manager/>
[257]: <https://www.aareon.de/hubfs/AA-DE-Factsheets/aareon-sustain-metercollect-factsheet-04-2025.pdf>
[258]: <https://www.ista.com/de/blog/vermieten-verwalten/datenschutz-in-der-hausverwaltung-so-sind-mieterdaten-sicher/>
[259]: <https://www.dr-datenschutz.de/die-hausverwaltung-einer-weg-und-der-datenschutz/>
[260]: <https://vdiv.de/publikationen/magazine/detail/digitale-barrieren-muessen-fallen>
[261]: <https://cms.law/de/deu/publication/barrierefreiheitsstaerkungsgesetz-bfsg-rechtssicherheit-fuer-unternehmen>
[262]: <https://apps.apple.com/us/app/immosolution/id6752603358>
[263]: <https://www.famulor.io/de/blog/ai-voice-agent-for-property-management-the-2026-guide>
[264]: <https://www.softguide.de/programm/smartbrix>
[265]: <https://immoware24.de/wp-content/uploads/2025/01/23_Ticketsystem.pdf>
[266]: <https://vdiv.de/publikationen/magazine/detail/vereinfachte-vorgaenge-so-gelingt-workflow-optimierung-durch-ticketsysteme>
[267]: <https://www.softguide.de/programm/hausverwalterai>
[268]: <https://a.storyblok.com/f/291603014912326/407682/4c2db4d642/casavi-workflow-beispiele-uebersicht.pdf>
[269]: <https://vdiv.de/partneruebersicht/facilioo>
[270]: <https://casavi.com/en/features/>
[271]: <https://www.ki-syndikat.de/usecases/immobilien/20-handwerker-beauftragung/>
[272]: <https://www.dr-datenschutz.de/dsgvo-problem-bei-der-weitergabe-von-mieterdaten-an-handwerker/>
[273]: <https://casavi.com/en/?p=50253>
[274]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/CTI-Telefonanbindung.pdf>
[275]: <https://trusted.de/immocloud>
[276]: <https://casavi.com/en/?p=50827>
[277]: <https://www.wbs.legal/it-und-internet-recht/datenschutzrecht/whatsapp-business/>
[278]: <https://apps.apple.com/de/app/hausbuddy/id6444334330>
[279]: <https://allthings.me/hubfs/Allthings%20Case%20Studies/Case%20Study%20-%20Weber.%20Allthings%20CTA.pdf>
[280]: <https://www.yagemi.de/dokumentenmanagement-dms-beratung-hannover/>
[281]: <https://www.ki-syndikat.de/tools/objego/>
[282]: <https://trusted.de/objego>
[283]: <https://immoware24.de/wp-content/uploads/2025/01/19_Mastervorlagen.pdf>
[284]: <https://www.immobilienscout24.de/wissen/vermieten/mietschuldenfreiheitsbescheinigung.html>
[285]: <https://www.hausundgrund.de/mietschuldenfreiheitsbescheinigung-was-vermieter-darueber-wissen-sollten>
[286]: <https://www.whk-controlling.de/buchhaltung/gobd>
[287]: <https://www.haufe.de/id/beitrag/verwaltungsunterlagen-aufbewahrung-einsicht-und-herausgabe-22-aufbewahrungsfristen-HI13045087.html>
[288]: <https://casavi.com/en/?p=32>
[289]: <https://vdiv.de/aktuelles/urteile/details/einladung-an-die-veraltete-e-mail-adresse>
[290]: <https://www.ergo.de/de/rechtsportal/mietrecht/mietnebenkosten/nebenkostenabrechnung-frist>
[291]: <https://www.berliner-mieterverein.de/recht/bgh/einwurf-einschreiben.htm>
[292]: <https://immoware24.de/wp-content/uploads/2025/01/21_Postausgang.pdf>
[293]: <https://www.deutschepost.de/de/e/epost/geschaeftskunden/partner/business-api/softwareloesungen.html>
[294]: <https://skill-sprinters.de/blog/branchen/ki-immobilienverwaltung-hausverwaltung/>
[295]: <https://www.drweb.de/betreibercockpit/>
[296]: <https://www.connect-professional.de/filedownload/documents/900635/aareon-hausverwaltung-plus-2026-tabelle-mit-punktverteilung.pdf>
[297]: <https://www.homeandsmart.de/casavi-898578>
[298]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/mareon/Final_Leistungsbeschreibung_Mareon_f%C3%BCr_Wohnungsunternehmen_02.2026.pdf>
[299]: <https://www.lto.de/recht/nachrichten/n/bgh-vzr725-weg-beschluesse-erhaltungsmassnahmen-vergleichsangebote>
[300]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/aareon-rechnungsportal/Leistungsbeschreibung%20Aareon%20Rechnungsportal_gesamt_202604.pdf>
[301]: <https://www.ihk.de/duesseldorf/recht-und-steuern/die-e-rechnung-kommt--6182206>
[302]: <https://www.plentific.com/de-de/ressourcen/einblicke/plentific-und-facilioo-gehen-strategische-partnerschaft-ein>
[303]: <https://www.plentific.com/de-de/verwaltung/rahmenvertraege>
[304]: <https://www.pfitconsult.de/wartungsplaner/>
[305]: <https://www.aareon.de/sixcms/media.php/23/Aareon-Wartungsvertra%CC%88ge-Vortrag-Rainer-Wendt.pdf>
[306]: <https://www.aareon.de/sixcms/media.php/23/Mobile%20Verkehrssicherung.pdf>
[307]: <https://a.storyblok.com/f/233758/x/9213ef488a/verkehrssicherheit-x-plentific-2023.pdf>
[308]: <https://www.bundesgesundheitsministerium.de/service/begriffe-von-a-z/t/trinkwasser/trinkwasserverordnung-und-legionellen.html>
[309]: <https://www.bielefeld.de/sites/default/files/datei/2024/Legionellen-Anzeige-und-UntersuchungspflichtenTVO.pdf>
[310]: <https://www.tuvsud.com/de-de/indust-re/betriebssicherheitsverordnung-info/betriebssicherheitsverordnung-aufzug>
[311]: <https://haufe.de/id/beitrag/verkehrssicherung-im-wohnungseigentum-wemog-52-aufzuege-HI10480867.html>
[312]: <https://www.ista.com/de/infocenter/faq-detail/faq/wie-oft-muss-ich-den-rauchwarnmelder-pruefen>
[313]: <https://www.din.de/resource/blob/313466/b458eef95a82b14de1191f2392143e55/20181116-pi-rauchwarnmelder-data.pdf>
[314]: <https://produkte.aareon.de/sixcms/media.php/23/Infoblatt_Mobile_Verkehrssicherung.pdf>
[315]: <https://produkte.aareon.de/sixcms/media.php/23/Referenzkundenbericht_Mobile_Verkehrssicherung.pdf>
[316]: <https://vdiv.de/publikationen/magazine/detail/praxistest>
[317]: <https://apps.apple.com/de/app/immocheck-app/id1434956561>
[318]: <https://vdiv.de/publikationen/magazine/detail/remote-immobilienverwaltung-effizienz-plus-transparenz>
[319]: <https://www.sib.sachsen.de/download/CAD/Teil_3_CAD_FM_DokuRL_Technisches_Anlagenbuch.pdf>
[320]: <https://apps.apple.com/kw/app/mybuilding24/id1537826636>
[321]: <https://www.haufe.de/id/beitrag/10-privates-baurecht-5-unterschiedliche-maengelfristen-HI17043052.html>
[322]: <https://www.re-leased.com/software/top-property-management-platforms-for-maintenance-operations-2026>
[323]: <https://www.haufe.de/id/beitrag/erhaltungsplanung-zertverwv-HI15287291.html>
[324]: <https://bau.de/text/260311-wohnungseigentum-verwaltung-koeln-wartung>
[325]: <https://www.plentific.com/de-de/ressourcen/einblicke/aareon-yuneo-integration-wie-vernetzte-systeme-die-instandhaltung-in-der-wohnungswirtschaft-veraendern/>
[326]: <https://vdiv.de/publikationen/magazine/detail/10-tipps-zur-beantragung-von-foerdermitteln-fuer-wohnungseigentuemergemeinschaften>
[327]: <https://www.haufe.de/id/beitrag/foerdermitteleinsatz-beantragung-von-foerdermitteln-zertverwv-HI15287295.html>
[328]: <https://www.softguide.de/funktion/schadensmanagement>
[329]: <https://www.konii.de/news/effiziente-schadenregulierung-setzt-beim-erp-system-an/>
[330]: <https://www.vodafone.de/immobilienwirtschaft/magazin/blog/digitale-schliessanlage.html>
[331]: <https://www.baulinks.de/webplugin/2022/0939.php4>
[332]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/W15%20-%20GModG%20%E2%80%93%20Geb%C3%A4udemodernisierungsgesetz%20-%20Energieausweis.pdf>
[333]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/W16%20-%20GModG%20%E2%80%93%20Geb%C3%A4udemodernisierungsgesetz%20-%20Pflichtangaben%20in%20Immobilienanzeigen.pdf>
[334]: <https://www.gesetze-im-internet.de/heizkostenv/__5.html>
[335]: <https://www.roedl.com/insights/heizkostenverteiler-austausch-frist-2026/>
[336]: <https://www.buzer.de/60b_GModG.htm>
[337]: <https://www.gesetze-im-internet.de/schfhwg/__14.html>
[338]: <https://www.ista.com/de/gewerbe-industrie/dienstleistungen-und-produkte/esg-manager>
[339]: <https://www.vermieter-ratgeber.de/sites/default/files/public/data-fachartikel/IVV_2024_10__KlimaPfadfinder_-erleichtert-den-Weg-zur-CO_-Neutralitaet_34-34.pdf>
[340]: <https://www.baulinks.de/webplugin/2023/1134.php4>
[341]: <https://www.telekom.com/de/medien/medieninformationen/detail/smart-building-bei-stadtsiedlung-heilbronn-1089992>
[342]: <https://vdiv.de/publikationen/magazine/detail/viel-ungenutztes-potenzial-weg-buchhaltung-rechnungserfassung-und-zahlungsverkehr-sind-praedestiniert-fuer-die-digitalisierung-und-automatisierung>
[343]: <https://en.impower.de/blog/haas-rechnungsverarbeitung>
[344]: <https://www.immobilienscout24.de/wissen/ki-wissen/mieterkommunikation-ki.html>
[345]: <https://www.konii.de/news/ki-gezielt-einsetzen-damit-prozesse-einfacher-werden/>
[346]: <https://vdiv.de/publikationen/magazine/detail/ki-anruf-service>
[347]: <https://www.fonio.ai/de/ki-telefonassistenten/ki-telefonassistent-hausverwaltungen>
[348]: <https://www.appfolio.com/newsroom/appfolio-ai-agents>
[349]: <https://www.yardi.com/?p=372456>
[350]: <https://www.haufe.de/immobilien/wirtschaft-politik/ki-kompetenz-neue-pflichten-fuer-die-immobilienbranche_84342_642524.html>
[351]: <https://www.ihk.de/ihklw/produkte/beratung-und-service/ecommerce-und-internet/digital-omnibus-verordnung-zur-ki-tritt-in-kraft-7142858>
[352]: <https://immogenio-landingpage.pages.dev/blog/posts/allgemein/multi-factor-authentication-totp-2fa-hausverwaltung.pdf>
[353]: <https://www.microsoft.com/de-de/security/business/identity-access/microsoft-entra-single-sign-on>
[354]: <https://trusted.de/haussoft>
[355]: <https://www.ninjaone.com/de/blog/on-premise-vs-cloud/>
[356]: <https://www.wko.at/datenschutz/eu-dsgvo-pflichten-auftragsverarbeiter>
[357]: <https://www.hausundgrund.de/verein/muensterdorf/blog/was-ist-ein-auftragsverarbeitungsvertrag>
[358]: <https://www.haufe.de/id/beitrag/datenschutz-bei-der-vermietung-und-bestandsverwaltung-123-loeschung-der-interessentendaten-HI11548958.html>
[359]: <https://vdiv.de/publikationen/magazine/detail/weniger-ist-mehr>
[360]: <https://www.rentvine.com/blog/property-management-software-guide>
[361]: <https://www.drweb.de/buchhaltungssoftware-fuer-immobilienverwaltung-vergleich/>
[362]: <https://www.getapp.com/real-estate-property-software/property-management/f/audit-trail/>
[363]: <https://www.ihk.de/blueprint/servlet/resource/blob/6745706/ed790a1120b65241eac81bc441ca4271/handout-webinar-vom-19-09-2025-data.pdf>
[364]: <https://help.lexware.de/de-form/articles/548239-wie-pruft-der-betriebsprufer>
[365]: <https://datenbank.nwb.de/start/showuniqueid/?uniqueid=96822_147>
[366]: <https://www.ihk-muenchen.de/ihk/documents/Recht-Steuern/Steuerrecht/Einkommensteuer/IHK_Merkblatt_Steuerprüfungen_102025.pdf>
[367]: <https://www.softguide.de/software/immobilienmakler-maklersoftware/artikel/maklersoftware-im-vergleich-cloud-on-premises-oder-hybride-loesung>
[368]: <https://www.enloc.de/entab>
[369]: <https://trusted.de/hausverwaltungssoftware>
[370]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Stammdatenimport.pdf>
[371]: <https://en.impower.de/erp-wechsel-leicht-gemacht>
[372]: <https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/DataAct/Hintergrund/3-Anbieter/artikel.html>
[373]: <https://www.it-recht-kanzlei.de/saas-anbieterwechsel-vertragspflichten-wechselentgelte-ab-2027.html>
[374]: <https://vdiv.de/publikationen/magazine/detail/wenn-die-verwaltung-wechselt>
[375]: <https://www.haufe.de/id/beitrag/verwaltungsunterlagen-aufbewahrung-einsicht-und-herausgabe-41-grundsaetze-HI13046659.html>
[376]: <https://www.immoware24.de/wp-content/uploads/2025/01/7_Liegenschaften.pdf>
[377]: <https://www.ista.com/developer-portal/>
[378]: <https://www.crem-solutions.de/wp-content/uploads/2022/08/iX-Haus-Heizkosten-plus.pdf>
[379]: <https://vdiv.de/partneruebersicht/impower>
[380]: <https://www.immowelt.de/ratgeber/mieten/mietrechtsreform-2026/moeblierungszuschlag>
[381]: <https://www.immobilienscout24.de/wissen/vermieten/mietvertrag-moeblierte-wohnung.html>
[382]: <https://www.captain.legal/de/blog/moeblierungszuschlag-moebliertes-wg-zimmer/>
[383]: <https://www.miet-check.de/Mietblog/2026/10/03/wg-vermieten-mietvertrag-vermieter/>
[384]: <https://www.test.de/Wohngemeinschaften-Das-Wichtigste-fuers-WG-Leben-5915288-0/>
[385]: <https://www.immobilienscout24.de/wissen/vermieten/wg-vermieten.html>
[386]: <https://uploads-ssl.webflow.com/5d684580a5bd60fd32b954e5/62fde440a5e413e84e1f088c_FW_Datenblatt_de.pdf>
[387]: <https://www.immowelt.de/ratgeber/mieten/mietrechtsreform-2026/aenderungen-fuer-vermieter>
[388]: <https://dejure.org/gesetze/BGB/575.html>
[389]: <https://www.softguide.de/ausschreibungen/fachhochschule-sucht-software-zur-verwaltung-von-unterkuenften>
[390]: <https://www.getapp.de/software/2057270/livinsoft>
[391]: <https://www.smoobu.com/de/channelmanager>
[392]: <https://www.lodgify.com/de/vergleiche/channel-manager-software/>
[393]: <https://hackceleration.com/de/labs/vergleich/ferienhaus-software>
[394]: <https://bundesnetzagentur.de/DE/Fachthemen/Digitales/Kurzzeitvermietung/start.html>
[395]: <https://eur-lex.europa.eu/eli/reg/2024/1028/oj/deu>
[396]: <https://www.gesetze-im-internet.de/wobindg/BJNR009540965.html>
[397]: <https://stadt.muenchen.de/service/info/stadtsanierung/1073731/>
[398]: <https://www.gesetze-im-internet.de/bvo_2/BJNR017190957.html>
[399]: <https://www.gesetze-im-internet.de/wobindg/__8a.html>
[400]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Mitgliederverwaltung.pdf>
[401]: <https://www.aareon.de/hubfs/AA-DE-Factsheets/aareon.ai-aava-mitgliederwesen-factsheet-08.26.pdf>
[402]: <https://ovi.at/recht/miete/mietzins-und-betriebskosten>
[403]: <https://www.ris.bka.gv.at/eli/bgbl/1981/520/P21/NOR40008322>
[404]: <https://law.ch/lawinfo/mietzinserhoehung/begruendungspflicht/>
[405]: <https://www.beobachter.ch/wohnen/miete/ein-fehlendes-detail-macht-die-anfangsmiete-ungultig-866665>
[406]: <https://vdiv.de/presse/details/erp-software-wie-zufrieden-und-wechselwillig-sind-immobilienverwaltungen-vdiv-verwalter-monitor>
[407]: <https://vdiv.de/publikationen/magazine/detail/der-erp-markt-im-wandel>
[408]: <https://trusted.de/immoware24>
[409]: <https://vdiv.de/publikationen/magazine/detail/schritt-fuer-schritt-zur-neuen-software>
[410]: <https://vdiv.de/publikationen/magazine/detail/vdiv-verwaler-monitor>
[411]: <https://www.softwareabc24.de/hausverwaltung-software/preise-uebersicht>
[412]: <https://www.softwareabc24.de/vermieter-software/preise-uebersicht>
[413]: <https://omr.com/de/reviews/product/immocloud>
[414]: <https://www.drweb.de/crm-hausverwaltungen-hubspot/>
[415]: <https://mieterbund.de/aktuelles/meldungen/bundestag-beschliesst-reformpaket-fuer-mehr-mieterschutz/>
[416]: <https://www.gleisslutz.com/de/know-how/ueberblick-ueber-das-neue-gebaeudemodernisierungsgesetz>
[417]: <https://www.haufe.de/id/beitrag/synopse-geg-gmodg-71-bis-73-weggefallen-HI17231640.html>
[418]: <https://vdiv.de/news-details/energieausweise-ab-2027-digital-und-deutlich-umfangreicher>
[419]: <https://www.gmodg.bund.de/GModG/DE/ErgaenzendeRegelungen/Mieterschutz/Mieterschutz.html>
[420]: <https://www.haufe.de/immobilien/wirtschaft-politik/co2-preis-inwiefern-muessen-sich-vermieter-beteiligen_84342_525922.html>
[421]: <https://www.gesetze-im-internet.de/tkg_2021/__72.html>
[422]: <https://www.bundestag.de/presse/hib/kurzmeldungen-1210950>
[423]: <https://www.beck-aktuell.de/heute-im-recht/rechtspolitik-gesetzgebung/mietwucher-bericht-expertengruppe-mietrecht-gesetzesaenderung-2026-12-14>
[424]: <https://cms.law/de/deu/legal-updates/mietrechtsreform-2026-was-der-bundestag-beschlossen-hat>
[425]: <https://www.gesetze-im-internet.de/bgb/__551.html>
[426]: <https://bmgev.de/mietrecht/tipps/kaution>
[427]: <https://www.gesetze-im-internet.de/bgb/__557a.html>
[428]: <https://www.bundestag.de/dokumente/textarchiv/2025/kw26-pa-recht-mietpreisbremse-1086914>
[429]: <https://www.haufe.de/immobilien/wirtschaft-politik/gesetzentwurf-mietpreisbremse-wird-nachgebessert_84342_472902.html>
[430]: <https://www.haufe.de/id/beitrag/kuendigung-form-und-inhalt-HI625682.html>
[431]: <https://www.immowelt.de/ratgeber/mieten/untervermietung-vertrag>
[432]: <https://www.buzer.de/578_BGB.htm>
[433]: <https://www.mietrechtsiegen.de/rechtliche-einheit-von-stellplatz-und-wohnraummietvertrag-nicht-isoliert-kuendbar/>
[434]: <https://www.buzer.de/556_BGB.htm>
[435]: <https://www.gesetze-im-internet.de/heizkostenv/__12.html>
[436]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-186-die-kuerzungsrechte-bei-der-heizkostenabrechnung/>
[437]: <https://www.haufe.de/id/beitrag/co2-kostenaufteilung-22-nichtwohngebaeude-HI16461325.html>
[438]: <https://vdiv.de/aktuelles/urteile/details/gewerbemietvertrag-umlage-saemtlicher-betriebskosten-im-sinne-der-betriebskostenverordnung>
[439]: <https://www.haufe.de/immobilien/verwaltung/betriebskostenabrechnung-bei-gewerberaum_258_82528.html>
[440]: <https://www.haufe.de/immobilien/verwaltung/bgh-erwerber-haftet-fuer-abrechnungsspitze_258_82384.html>
[441]: <https://lexetius.com/WEG/23>
[442]: <https://www.etl.de/e-rechnung/pflicht-und-ausnahmen/>
[443]: <https://www.gesetze-im-internet.de/ao_1977/__147.html>
[444]: <https://www.steuerschroeder.de/haushaltsnahe-Dienstleistungen.html>
[445]: <https://www.steuertipps.de/steuern-finanzen-news/steuererklaerung-finanzamt/als-mieter-haushaltsnahe-dienstleistungen-absetzen>
[446]: <https://www.iww.de/gstb/musterfaelle/der-praktische-fall-flaechenbezogener-verzicht-auf-die-steuerfreiheit-rettet-den-vorsteuerabzug-anteilig-f110009>
[447]: <https://rewis.io/urteile/urteil/ksf-10-12-2020-v-r-4119/>
[448]: <https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2023_6820>
[449]: <https://www.commerzbank.de/service/umstellung-von-mt-formaten-auf-camt-formate-in-ebics/>
[450]: <https://gocardless.com/de/handbuch/artikel/wann-wird-ein-sepa-mandat-ungueltig>
[451]: <https://www.ihk.de/schwerin/recht/datenschutz-und-digitalisierung/melde-und-benachrichtigungspflichten-4014306>
[452]: <https://www.ihk.de/koeln/hauptnavigation/recht-steuern/barrierefreiheit-von-dienstleistungen-und-produkten-5921172>
[453]: <https://www.ihk.de/bremen-bremerhaven/branchen/handel/bfsg-pflichten-unternehmen-barrierefreiheit-6497340>
[454]: <https://www.heuking.de/de/news-events/newsletter-fachbeitraege/artikel/ki-omnibus-2026-trilog-einigung-zur-aenderung-des-ai-act-bringt-laengere-fristen-und-weniger-buerokratie.html>
[455]: <https://www.gesetze-im-internet.de/trinkwv_2023/__51.html>
[456]: <https://www.berliner-mieterverein.de/?p=45962>
[457]: <https://www.co2online.de/modernisieren-und-bauen/kaminofen/feuerstaettenschau/>
[458]: <https://www.ohne-makler.net/magazin/e-check-pflicht/>
[459]: <https://www.ista.com/de/blog/vermieten-verwalten/feuerloescher-im-mehrfamilienhaus-pflicht-oder-empfehlung/>
[460]: <https://www.ki-syndikat.de/tools/immocloud/>
[461]: <https://www.buhl.de/produkte/wiso-vermieter>
[462]: <https://www.softguide.de/programm/hellohousing>
[463]: <https://www.softwareabc24.de/vermieter-software/wohnify>
[464]: <https://www.softwareabc24.de/hausverwaltung-software/scalara>
[465]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/powerhaus/final_073_Leistungsbeschreibung_PowerHaus_202605.pdf>
[466]: <https://www.domus-software.de/wordpress/wp-content/uploads/2026/03/DOMUS_Produktbroschuere-2026.pdf>
[467]: <https://www.konii.de/news/aareon-next-2026-ki-wird-zum-digitalen-teamplayer-in-der-immobilienverwaltung/>
[468]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/karthago/final_073_Leistungsbeschreibung_KARTHAGO_202605.pdf>
[469]: <https://www.capterra.com.de/software/1038633/win-casa>
[470]: <https://www.ki-syndikat.de/tools/gfad/>
[471]: <https://a.storyblok.com/f/291603014912326/x/60553c725d/casavi-pressemitteilung-rebranding-2026.pdf>
[472]: <https://www.capterra.com/p/189358/hausify/>
[473]: <https://www.docusign.com/de-de/blog/kundenspotlight-docusign-und-immomio>
[474]: <https://omr.com/de/reviews/product/wegportal24/alternatives>
[475]: <https://www.buildium.com/blog/buildium-vs-appfolio>
[476]: <https://dupple.com/learn/best-property-management-software>
[477]: <https://www.capterra.com/p/133029/tenantcloud/>
[478]: <https://hackceleration.com/de/labs/vergleich/weg-verwalter-software>
[479]: <https://www.capterra.com.de/software/1031163/hellohousing>
[480]: <https://trusted.de/domus>
[481]: <https://trusted.de/beste-immobilienverwaltung-software>
[482]: <https://trusted.de/objego-bewertung>
[483]: <https://erfahrungenscout.de/dienstleistungen/vermietet-bewertungen>
[484]: <https://www.bitkom.org/index%2Ephp/Presse/Presseinformation/Jeder-Fuenfte-fragt-bei-der-Nebenkostenabrechnung-die-KI>
[485]: <https://vdiv.de/news-details/branchenbarometer-2026-digitalisierung-steigt-auf-der-prioritaetenliste>
[486]: <https://vdiv.de/presse/details/vdiv-branchenbarometer-2026-immobilienverwaltungen-zunehmend-ueberlastet-trennung-von-unrentablen-eigentuemergemeinschaften-unvermeidlich>
[487]: <https://www.beck-aktuell.de/heute-im-recht/rechtsprechung/bag-2AZR18425-arbeitsrecht-kuendigungsschutzklage-einwurf-einschreiben-zustellung-anscheinsbeweis-2026-07-10>
[488]: <https://jura-online.de/blog/2026/08/06/ist-das-einwurf-einschreiben-tot-das-bag-verneint-den-anscheinsbeweis-fuer-den-zugang/>
