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
- **Die Mietvertragsverwaltung ist als Kernfunktion gesetzt.** Auf Vorgabe vom 22.12.2026 gehört die Erstellung von Mietverträgen, Untermietverträgen sowie Garagen- und Stellplatzverträgen für alle Vermietergruppen zum Kern. Für Untermietverträge fand sich bei Vermieter-Software kein Beleg, das wäre also ein Unterscheidungsmerkmal.
- **Datenübernahme entscheidet über den Wechsel.** Der Verband VDIV nennt die Übernahme der Altdaten als entscheidendes Auswahlkriterium; Nutzer kritisieren vor allem Migration, intransparente Preise und Support. Import, vollständiger Export und ein Übergabepaket beim Verwalterwechsel sind deshalb Pflicht.

## Über diese Recherche

**Vorgehen.** Acht Recherche-Agenten haben je ein Themenfeld per Websuche bearbeitet (deutsch und englisch). Danach haben drei Faktenprüfer alle 304 rechtlichen Aussagen einzeln nachgeprüft (278 bestätigt, 26 korrigiert; die Korrekturen sind eingearbeitet). Eine Lückenanalyse hat 40 weitere Funktionen ergänzt und Dubletten benannt, die hier zusammengeführt oder per Querverweis verbunden sind. Recherche, Faktenprüfung und Lückenanalyse kamen zusammen auf rund 600 Suchanfragen und gut 700 Quellen; 487 davon sind im Verzeichnis nachgewiesen. Zum Schluss haben vier Gegenleser das fertige Dokument mit den geprüften Aussagen abgeglichen. Am 22.12.2026 kam eine Nachrecherche zu Untermiet- sowie Garagen- und Stellplatzverträgen hinzu (61 Suchanfragen; 63 rechtliche Aussagen geprüft, davon 4 korrigiert).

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

Die Erstellung von Mietverträgen, Untermietverträgen sowie Garagen- und Stellplatzverträgen ist auf Vorgabe vom 22.12.2026 Kernfunktion für alle Vermietergruppen (Privatvermieter, Mietverwaltung, Sondereigentum, Gewerbe). Die Recherche hatte die Vertragserstellung als Soll eingestuft. Garagenverträge bieten einzelne Produkte bereits an, etwa objego als Vorlage und immocloud als eigenen Vertragstyp [13] [14]. Für Untermietverträge fand sich bei Vermieter-Software kein Beleg, nur bei Formularanbietern [15].

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Mietvertragsakte mit Konditionshistorie | Wohnraum-, Gewerbe-, Untermiet-, Stellplatz- und Zeitmietverträge mit mehreren Mietern und Mietbestandteilen. Jede Änderung wird mit Wirksamkeitsdatum historisiert und steuert die Sollstellung. | M | M | – | [6] [16] |
| Mietvertrag aus Vorlagen erstellen | Wohnraum- und Gewerbemietvertrag samt Anlagen (Hausordnung, Datenschutzinformation, Mietpreisbremse-Auskunft, SEPA-Mandat) per Assistent aus Vorlagen mit Stammdaten erzeugen; Varianten für Staffel-, Index- und Zeitmiete. Die Vorlagen müssen bei Rechtsänderungen gepflegt werden. | M | M | – | [17] [14] |
| Untermietvertrag erstellen | Für Nutzer, die selbst Hauptmieter sind: Vertrag mit Bezug auf den Hauptmietvertrag, genauer Bezeichnung der Räume und Mitbenutzungsflächen, Miete, Kaution und Kündigung. Die Variante (möbliertes Zimmer in der selbst bewohnten Wohnung, unmöbliertes Zimmer, ganze Wohnung) bestimmt Kündigungsfrist und Mieterschutz. | M | M | – | [18] [19] |
| Erlaubnis des Hauptvermieters einholen | Für Hauptmieter: Antrag auf Untermieterlaubnis mit Person, Grund und Dauer erzeugen, Status führen und die erteilte Erlaubnis am Untermietvertrag ablegen. Ohne Erlaubnis drohen Abmahnung und Kündigung des Hauptmietvertrags. | S | S | – | [20] [21] |
| Garagen- und Stellplatzvertrag erstellen | Assistent für Garage, Stellplatz, Carport und Duplex-Parker mit Anlagen (Garagenordnung, SEPA-Mandat, Empfangsbestätigung für Schlüssel). Zuerst wird gewählt, ob der Stellplatz eigenständig vermietet wird oder Bestandteil des Wohnraummietvertrags ist; davon hängen Kündigung, Mieterhöhung, Kaution und Umsatzsteuer ab. | M | M | – | [14] [22] |

### Untermiete aus Sicht des Hauptvermieters

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Untermietanfragen und Erlaubnis verwalten | Antrag des Mieters als Vorgang erfassen, Prüfliste abarbeiten (berechtigtes Interesse nach Vertragsschluss, Teil oder ganze Wohnung, Überbelegung, Zumutbarkeit) und Erlaubnis oder Ablehnung erzeugen. Eine pflichtwidrig verweigerte Erlaubnis kann Schadensersatz auslösen. | S | S | – | [21] [23] |
| Untermieter als Bewohner an der Einheit | Untermieter ohne Vertragsbeziehung zum Eigentümer mit Ein- und Auszugsdatum führen, damit die Personenzahl für personenbezogene Umlageschlüssel stimmt. | S | S | – | [24] [25] |
| Untermietzuschlag als Mietbestandteil | Zuschlag als eigene, an das Untermietverhältnis gekoppelte Position am Hauptmietvertrag führen. Er entsteht nicht automatisch, sondern nur, wenn die Erlaubnis dem Vermieter sonst unzumutbar wäre, und muss vereinbart sein. | K | K | – | [26] [27] |
| Gewinn- und Mietpreisprüfung der Untermiete | Untermiete der anteiligen Hauptmiete und den wohnungsbezogenen Aufwendungen gegenüberstellen; Warnung bei Gewinn, weil der nach dem BGH-Urteil vom 28.01.2026 kein berechtigtes Interesse begründet. | K | K | – | [28] [29] |
| Vorgang unerlaubte Untervermietung | Sachverhalt dokumentieren, Abmahnung mit Abhilfefrist erzeugen, Wiedervorlage setzen, Kündigung vorbereiten. | K | K | – | [30] [31] |
| Gewerbliche Zwischenvermietung | Hauptmietvertrag mit dem Zwischenmieter und dessen Endmietverträge an derselben Einheit verknüpfen; bei Ende des Hauptmietvertrags tritt der Eigentümer in die Endmietverträge ein. | – | K | – | [32] [33] |

### Garagen und Stellplätze

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kündigung von Stellplatzverträgen | Beendigungstermin nach § 580a BGB oder nach vertraglicher Frist berechnen und das Kündigungsschreiben erzeugen. Ist der Stellplatz Teil eines einheitlichen Wohnraummietverhältnisses, vor der unzulässigen Teilkündigung warnen. | S | S | – | [34] [35] |
| Kaution und Nebenkosten für Stellplätze | Kaution beim eigenständigen Vertrag ohne Drei-Monatsmieten-Prüfung; Nebenkosten als Pauschale oder mit eigenem Abrechnungskreis, damit Stellplatzkosten nicht auf Mieter ohne Stellplatz umgelegt werden. | S | S | – | [36] [37] |
| Umsatzsteuer je Stellplatzvertrag | Kennzeichen je Vertrag: steuerfreie Nebenleistung (Stellplatz an denselben Mieter wie die Wohnung), steuerpflichtig mit 19 % (Vermietung an Dritte) oder Kleinunternehmer. Die Umsatzgrenzen von 25.000 und 100.000 EUR überwachen. | S | M | – | [38] [39] |
| Mietanpassung für Stellplätze | Beim eigenständigen Vertrag vereinbarte Staffeln oder Anpassungsklauseln ohne Mietspiegel- und Kappungsprüfung; beim einheitlichen Vertrag folgt der gesondert ausgewiesene Stellplatzanteil dem Wohnraumverfahren. | K | S | – | [40] [41] |
| Duplex-Parker: Einweisungsprotokoll | Vom Mieter bestätigtes Einweisungsprotokoll mit Bedienungsanleitung als Vertragsanlage; fehlende Einweisung kann den Vermieter haftbar machen. | K | K | – | [3] [42] |
| Zusatzvereinbarung für Wallbox | Vorlage für die Erlaubnis einer Mieter-Wallbox (Fachbetrieb, Kosten, Sicherheit, Rückbau) und das Abrechnungsmodell für den Ladestrom am Stellplatz. | K | K | – | [43] [44] |

### Mietanpassung, Kaution und Kündigung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Staffelmiete | Staffeln als Geldbeträge mit Stichtag; Prüfung des Mindestabstands von einem Jahr, automatische Anpassung der Sollmiete. | M | M | – | [45] [46] |
| Indexmiete | Verbraucherpreisindex pflegen oder abrufen, Veränderung berechnen, Jahresfrist prüfen, Erklärung in Textform mit altem und neuem Indexstand und neuem Betrag erzeugen; wirksam ab dem übernächsten Monat. | M | M | – | [47] [48] |
| Indexmiete: Dämpfungsregel vorbereiten | Nach der am 17.12.2026 beschlossenen Reform zählt in Gebieten mit abgesenkter Kappungsgrenze der Teil des Indexanstiegs über 3 % pro Jahr nur zur Hälfte (Index plus 5 % ergibt Miete plus 4 %). Dafür braucht es ein Gebietskennzeichen je Objekt und eine Stichtagslogik. Noch nicht in Kraft. | S | S | – | [49] [50] |
| Mieterhöhung bis zur Vergleichsmiete (§ 558 BGB) | Assistent prüft Wartefrist und Kappungsgrenze (20 % bzw. 15 % in drei Jahren), führt durch die Begründung und erzeugt das Verlangen in Textform; Zustimmungsfrist wird überwacht. | S | S | – | [51] [52] |
| Mietspiegel- und Vergleichsmietendaten | Ortsübliche Vergleichsmiete und Einordnungsmerkmale je Einheit hinterlegen und der aktuellen Miete gegenüberstellen. | K | K | – | [53] [54] |
| Modernisierungsmieterhöhung (§§ 559 ff. BGB) | Umlagefähige Kosten nach Abzug von Erhaltungsanteil und Förderung, 8 % Jahresumlage, Kappungsgrenze; Sonderregeln für Heizungstausch (§ 559e) und Wärmepumpen (§ 559f, neu seit 29.07.2026). | K | S | – | [55] [56] |
| Mietpreisbremse-Prüfung bei Neuvermietung | Zulässige Miete (Vergleichsmiete plus 10 %) berechnen, Vormiete und Ausnahmen dokumentieren, vorvertragliche Auskunft in Textform erzeugen. | S | S | – | [57] [58] |
| Kautionsverwaltung | Art (Barkaution, Sparkonto, Bürgschaft), Höhe mit Prüfung gegen drei Nettokaltmieten, Ratenplan, getrennte Anlage, Zinsen und Kautionsabrechnung bei Auszug. | M | M | – | [59] [60] |
| Kündigungserfassung mit Fristberechnung | Kündigung mit Zugangsdatum erfassen, Vertragsende nach Gesetz oder Vertrag berechnen, Bestätigung erzeugen, Sollstellungen beenden. | M | M | – | [61] [17] |
| Mieterwechsel-Ablauf | Geführter Ablauf von der Kündigungsbestätigung über Abnahme, Zwischenablesung und Kautionsabrechnung bis zur Neuvermietung. | S | S | – | [62] [63] |
| Fristen und Wiedervorlagen | Termine aus Vertragsdaten (Staffel, Indexprüfung, Vertragsende, Optionen, Zustimmungsfristen) plus manuelle Wiedervorlagen, mit Erinnerung und Zuständigkeit. | S | M | M | [6] [64] |
| Gewerbemietvertrag | Umsatzsteueroption mit Steuerausweis, Wertsicherungsklausel, Festlaufzeit und Verlängerungsoptionen. Die Indexklausel setzt eine Bindung von mindestens zehn Jahren voraus und unterliegt der AGB-Kontrolle. | – | M | – | [65] [66] |
| Wohnungsgeberbestätigung (§ 19 BMG) | Bestätigung mit den Pflichtangaben aus Vertrags- und Personendaten erzeugen; Frist zwei Wochen nach Einzug. Gesetzliche Pflicht des Vermieters, als Vorlage umsetzbar. Bei Untermiete ist der Hauptmieter Wohnungsgeber. | S | S | – | [67] [68] |
| Versioniertes Regelwerk für Rechtsparameter | Kappungsgrenzen, Fristen, Zinssätze und Stufenmodelle als stichtagsbezogen pflegbare Parameter statt fest im Code; Gebietskulissen mit Kennzeichen je Objekt (Mietpreisbremse, abgesenkte Kappungsgrenze). | S | S | S | [69] [49] |

## 3. Vermietungsprozess

Spezialisten wie Immomio und EverReal decken die ganze Kette von Inserat bis Vertrag ab. Für Privatvermieter reicht meist die Anbindung an ein Portal und eine Vertragsvorlage. Typische Fallstricke sind der Datenschutz bei der Selbstauskunft und das Signaturniveau. Die Vertragserstellung selbst steht als Kernfunktion in [Kategorie 2](#2-mietverträge-und-mietanpassung).

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Leerstandsübersicht | Leerstehende und gekündigte Einheiten mit Beginn, Dauer, Grund, Mietausfall und Vermarktungsstatus; Leerstandsquote je Objekt. | S | S | – | [70] [71] |
| Exposé und Inserat mit Portalschnittstelle | Inserat aus Stammdaten erzeugen und per OpenImmo oder Portal-API übertragen, einschließlich der Pflichtangaben aus dem Energieausweis. | K | S | – | [72] [73] |
| Interessentenverwaltung | Anfragen aus Portalen dem Inserat zuordnen, Dubletten erkennen, Status von Anfrage bis Zusage führen, Sammelabsagen. | K | S | – | [72] [74] |
| Digitale Mieterselbstauskunft | Online-Formular, das je Phase nur zulässige Angaben abfragt (Orientierungshilfe der Datenschutzkonferenz); Übernahme in die Mieterstammdaten bei Vertragsschluss. | K | S | – | [75] [76] |
| Bonitätsprüfung und Nachweise | Bonitäts- und Einkommensnachweise erst in der passenden Phase anfordern und das Ergebnis dokumentieren; optional Schnittstelle zu einer Auskunftei. | K | K | – | [77] [78] |
| Besichtigungstermine | Einzel- und Sammeltermine mit Zeitfenstern, Einladung per Klick, Zu- und Absagen, Erinnerungen. | K | K | – | [79] [72] |
| E-Signatur mit Formprüfung | Verträge und Protokolle digital unterzeichnen. Das System muss warnen, wenn nur die qualifizierte elektronische Signatur oder Papier genügt (Wohnraumvertrag über ein Jahr, Staffel- und Indexmiete, Kündigung). Für Garagen- und Stellplatzverträge über ein Jahr genügt die Textform. | K | K | K | [80] [81] |
| Digitales Wohnungsübergabeprotokoll | Mobile, offlinefähige Erfassung je Raum mit Mängeln, Fotos, Zählerständen, Schlüsseln und Unterschriften; Vorbefüllung aus den Stammdaten. | S | S | – | [82] [83] |

## 4. Buchhaltung und Zahlungsverkehr

Hier liegt der unverzichtbare Kern. Privatvermieter-Tools punkten mit Kontoabruf und automatischer Zuordnung, haben aber teils kein Rechnungswesen und keinen DATEV-Export. Profi-Systeme bieten doppelte Buchführung, EBICS und getrennte Buchungskreise.

### Mietenbuchhaltung und Zahlungsverkehr

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Automatische Sollstellung | Periodische Forderungen je Vertrag (Miete, Vorauszahlungen, Stellplatz, Hausgeld), anteilig bei Ein- und Auszug und bei Mietänderungen. | M | M | M | [84] [85] |
| Mieterkonto mit Verrechnungslogik | Personenkonto je Mietverhältnis mit getrennten Forderungsarten und druckbarem Kontoauszug; Teil- und Überzahlungen nach Tilgungsbestimmung oder gesetzlicher Reihenfolge verrechnen. | M | M | – | [86] [87] |
| Offene-Posten-Verwaltung | Unbezahlte Forderungen und Verbindlichkeiten je Mieter, Eigentümer und Lieferant mit Fälligkeit und Altersstruktur. | M | M | M | [84] [88] |
| Bankanbindung und Umsatzabruf | Umsätze per FinTS/HBCI, EBICS oder PSD2-Schnittstelle abrufen, zusätzlich Dateiimport im Format camt.053. PSD2-Zugriffe müssen alle 180 Tage erneuert werden, EBICS nicht. | M | M | M | [89] [90] |
| Automatischer Zahlungsabgleich | Bankumsätze anhand von Betrag, IBAN, Name und Verwendungszweck den Sollstellungen zuordnen, Regeln lernen, Unklares in eine Klärungsliste legen. | M | M | M | [83] [85] |
| Manuelle Zahlungserfassung | Zahlungen ohne Bankumsatz (bar, Verrechnung) erfassen und quittieren; einfachster Einstieg ohne Bankanbindung. | S | S | – | [83] |
| Abweichende Zahler | Jobcenter, Sozialamt oder Bürgen je Vertrag mit Teilbeträgen hinterlegen, damit der Abgleich Direktzahlungen dem richtigen Mieterkonto zuordnet. | S | S | – | [91] [92] |
| SEPA-Lastschrift mit Mandatsverwaltung | Mandate verwalten, Lastschriftdateien aus den Sollstellungen erzeugen, Vorabankündigung erstellen; bei Rücklastschrift den Posten automatisch wieder öffnen. | K | M | M | [93] [94] |
| Zahlungsläufe mit Freigabe | Zahlungsvorschläge aus fälligen Rechnungen, Eigentümerauszahlungen und Guthaben; Übergabe als Sammelauftrag, Freigabe durch berechtigte Person. | K | M | M | [95] [96] |
| Empfängerüberprüfung im Zahlungsverkehr | Seit 09.10.2025 gleichen Banken Name und IBAN ab. Die Software muss die Prüfergebnisse je Zahlung zurücklesen und Abweichungen vor der Freigabe anzeigen. | K | M | M | [97] [96] |
| Bankkontenabstimmung | Buchsaldo und Banksaldo je Konto gegenüberstellen, nicht abgestimmte Umsätze ausweisen, Anfangs- und Endbestand je Jahr dokumentieren. | – | S | M | [98] [99] |
| Virtuelle Kontonummern und Kontoeröffnung | Virtuelle IBAN je Mieter für nahezu vollständige automatische Zuordnung; Treuhand-, WEG- und Kautionskonten aus der Software eröffnen. | – | K | K | [94] [100] |
| Online-Zahlung im Portal | Offene Posten im Portal über einen Zahlungsdienstleister begleichen, mit Quittung. International Standard, in Deutschland selten. | K | K | – | [101] [102] |

### Mahnwesen und Rückstände

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Mehrstufiges Mahnwesen | Mahnlauf über alle überfälligen Posten mit Stufen, Fristen, Gebühren, Textvorlagen und Mahnsperre je Person. Für Privatvermieter genügt als Muss die einfache Mahnung aus dem Mieterkonto. | M | M | M | [103] [104] |
| Verzugszinsberechnung | Taggenaue Zinsen auf Basis des Basiszinssatzes: fünf Prozentpunkte darüber bei Verbrauchern, neun bei Gewerbe. | K | S | S | [105] [106] |
| Rückstandsüberwachung mit Kündigungsschwelle | Warnung, sobald die gesetzlichen Schwellen für eine Kündigung wegen Zahlungsverzugs erreicht sind; Forderungsaufstellung nach Monaten und Forderungsarten für Anwalt oder Mahnbescheid. | S | S | – | [107] [108] |
| Schonfristzahlung im Kündigungsablauf | Fristlauf und Eingang der Nachzahlung nach einer Verzugskündigung überwachen. Die am 17.12.2026 beschlossene Reform lässt die Schonfristzahlung einmalig auch die ordentliche Kündigung heilen, laut Berichten nicht bei Kleinvermietern mit höchstens drei Wohnungen außerhalb von Gebieten mit abgesenkter Kappungsgrenze. Noch nicht in Kraft. | K | S | – | [109] [110] |
| Übergabe an Inkasso, Anwalt oder Mahnverfahren | Forderungsaufstellung samt Belegen exportieren; Titel, Kosten und Vollstreckungsstand am Konto nachhalten. | K | K | K | [111] [112] |

### Eingangsrechnungen und Buchführung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Eingangsrechnungsbuch mit Umlagezuordnung | Rechnungen mit Belegbild, Objekt, Kostenart, Leistungszeitraum und Kennzeichen umlagefähig oder nicht erfassen, damit sie ohne Doppelerfassung in die Abrechnungen fließen. | M | M | M | [88] [113] |
| E-Rechnungs-Empfang | XRechnung und ZUGFeRD annehmen, prüfen, lesbar darstellen, in die Buchung übernehmen und die Originaldatei unveränderbar archivieren. Für den Empfang genügt rechtlich ein E-Mail-Postfach; aufbewahren müssen auch Privatvermieter die Rechnung im strukturierten Original. | S | M | M | [114] [115] |
| E-Rechnungs-Ausgang | E-Rechnungen und Miet-Dauerrechnungen für optierte Gewerbemieten erzeugen, Neuausstellung bei Änderung der Pflichtangaben; ebenso eigene Rechnungen des Verwalters an unternehmerische Kunden, etwa die Vergütung an die Gemeinschaft. Bei Vermietung nur mit Umsatzsteueroption nötig, dort Muss. | – | M | S | [116] [117] |
| Rechnungsfreigabe im Vier-Augen-Prinzip | Sachliche Prüfung und Freigabe mit Betragsgrenzen und Protokoll; geänderte Bankverbindungen und mögliche Dubletten werden markiert. | – | S | S | [118] [119] |
| Buchführungsart je Buchungskreis | Doppelte Buchführung für professionelle Verwaltung; zahlungsbasierte Sicht (Zufluss und Abfluss) für Privatvermieter und die WEG-Jahresabrechnung, möglichst aus denselben Buchungen. | M | M | M | [120] [121] |
| Musterkontenrahmen und Buchungsvorlagen | Anpassbare Kontenrahmen je Verwaltungsart mit Zuordnung zu SKR 03/04 für den Export; Dauerbuchungen. | – | M | M | [6] [122] |
| Getrennte Buchungskreise und Bankkonten | Eigener Buchungskreis je Objekt, Eigentümer oder WEG mit zugeordneten Konten; Fremdgelder strikt vom Vermögen des Verwalters getrennt. | – | M | M | [123] [124] |
| GoBD-konforme Buchung | Buchungen festschreiben, Korrektur nur per Storno, Änderungen protokollieren, Belege unveränderbar mit der Buchung verknüpfen. | S | M | M | [125] [126] |
| DATEV-Export | Buchungsstapel je Objekt und Zeitraum mit Kontenmapping und Belegbildern; nicht gemappte Konten vor dem Export melden. | K | M | M | [127] [128] |
| Darlehensverwaltung | Darlehen je Objekt mit Tilgungsplan, Trennung in Zins und Tilgung, Restschuld im Zeitverlauf. | K | K | K | [129] [130] |
| Budget- und Liquiditätsplanung | Einnahmen, laufende Kosten und Maßnahmen je Objekt planen, Liquiditätsvorschau, Vergleich Plan gegen Ist. | K | K | S | [131] [132] |

## 5. Steuern und Auswertungen

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Anlage-V-Auswertung je Objekt | Einnahmen und Werbungskosten je Objekt nach Zahlungszeitpunkt in der Struktur der Anlage V, mit Export für Steuersoftware oder Steuerberater. Für Privatvermieter ein zentrales Kaufargument. | M | S | – | [84] [133] |
| AfA- und Anlagenverzeichnis | Anschaffungskosten, Abschreibungsart und Restwerte für Gebäude, Einbauküchen und Möbel; Übernahme der Jahres-AfA in die Anlage-V-Auswertung. | S | K | – | [134] [135] |
| Feststellungserklärung für Grundstücksgemeinschaften | Gemeinschaftliche Einkünfte und Werbungskosten für mehrere Beteiligte aufbereiten, Sonderwerbungskosten einzelnen zuordnen. | K | K | – | [136] [8] |
| Umsatzsteuer bei Gewerbe- und Mischobjekten | Steuerpflicht je Einheit oder Vertrag, Ausweis von Netto, Steuer und Brutto, Steuerschlüssel für Eingangsrechnungen, Auswertung für die Voranmeldung. | – | M | – | [137] [138] |
| Vorsteueraufteilung und Berichtigung | Vorsteuer bei Mischobjekten nach Flächen- oder Umsatzschlüssel aufteilen, Optionsfähigkeit je Mieter prüfen, Berichtigungszeiträume nach § 15a UStG überwachen. | – | K | – | [139] [140] |
| Ausweis nach § 35a EStG | Begünstigte Kostenanteile (Arbeits-, Maschinen- und Fahrtkosten) bei der Rechnungserfassung kennzeichnen und je Mieter oder Eigentümer ausweisen: in der Betriebskostenabrechnung, in der Jahresabrechnung oder als Bescheinigung. | S | S | S | [141] [142] |
| Zinserträge und Kapitalertragsteuer der WEG aufteilen | Erträge aus Rücklagenkonten und einbehaltene Steuer je Eigentümer ausweisen. | – | – | S | [143] [144] |
| Finanz-Dashboard | Cashflow, Einnahmen und Ausgaben, Rendite, Leerstandsquote, Rückstände und Mietausfall je Objekt und Portfolio. | S | S | S | [145] [146] |
| Standardberichte und Eigentümer-Reporting | Sollstellungs- und Mieterliste, Rückstandsliste, Journal, Konten- und Saldenlisten, Einnahmen-Ausgaben-Übersicht; periodische Eigentümerberichte; Export als PDF, Excel, CSV. | M | M | M | [108] [147] |
| Frei konfigurierbare Auswertungen | Eigene Listen aus Stamm- und Bewegungsdaten zusammenstellen und exportieren. | K | S | S | [148] [149] |

## 6. Betriebs- und Heizkostenabrechnung

Fachlich der anspruchsvollste Bereich: regelkonforme Verteilung, formell prüfbares Dokument, Fristenüberwachung. Typische Fehler ohne Software sind falsche Umlageschlüssel, nicht umlagefähige Kosten, vergessene Zeitanteile bei Mieterwechsel und Leerstandskosten, die auf die übrigen Mieter verteilt werden [150].

### Kostenarten und Verteilung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kostenartenkatalog nach § 2 BetrKV | Vorangelegte Kostenarten Nr. 1 bis 17, erweiterbar; jede Buchung trägt das Kennzeichen umlagefähig oder nicht (Verwaltung, Instandhaltung). | M | M | – | [151] [152] |
| Umlagevereinbarung je Mietvertrag | Je Vertrag hinterlegen, welche Kostenarten und Schlüssel vereinbart sind; nicht vereinbarte Positionen werden für diesen Mieter nicht umgelegt. | M | M | – | [153] [154] |
| Periodengerechte Abgrenzung | Je Kostenart Leistungs- oder Abflussprinzip wählbar; für Heiz- und Warmwasserkosten ist das Leistungsprinzip zwingend. | M | M | M | [113] [155] |
| Konfigurierbare Umlageschlüssel | Wohnfläche (gesetzlicher Standard im Mietrecht), Miteigentumsanteile (gesetzlicher Standard in der WEG), Personen, Einheiten, Verbrauch, Festbetrag oder Direktzuordnung, je Kostenart und Objekt. | M | M | M | [156] [157] |
| Vorwegabzug für gemischt genutzte Objekte | Kosten, die Gewerbeeinheiten überproportional verursachen, vorab herausrechnen; Abrechnungskreise für Wohnen und Gewerbe. | K | S | – | [158] [159] |
| Taggenaue Abrechnung bei Mieterwechsel | Zeitabhängige Kosten taggenau, verbrauchsabhängige nach Zwischenständen aufteilen; eigene Abrechnung für Vor- und Nachmieter. | M | M | – | [135] [160] |
| Leerstand als eigene Abrechnungspartei | Leerstehende oder selbstgenutzte Einheiten erhalten ihren Kostenanteil zulasten des Eigentümers; keine Umverteilung auf die übrigen Mieter. | M | M | – | [161] [162] |
| Gewerbliche Nebenkostenabrechnung | Bei Umsatzsteueroption Abrechnung netto mit Umsatzsteuerausweis; frei vereinbarte Kostenarten außerhalb der BetrKV (Verwaltung, Center-Management) mit konkreter Bezeichnung und Kostendeckel. | – | S | – | [163] [164] |

### Zähler und Heizkosten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Heizkostenabrechnung | Eigene Abrechnung mit Grund- und Verbrauchsanteil (50 bis 70 % nach Verbrauch) oder Übernahme der Einzelergebnisse des Messdienstleisters. | M | M | M | [165] [135] |
| Pflichtangaben nach § 6a HeizkostenV | Energieträgermix, Steuern und Abgaben, Entgelte für Messausstattung, witterungsbereinigter Vorjahresvergleich, Vergleich mit einem Durchschnittsnutzer. | M | M | M | [166] [167] |
| Unterjährige Verbrauchsinformation | Monatliche Verbrauchswerte aus fernablesbaren Geräten per Portal, App, E-Mail oder Brief bereitstellen; Nutzer aktiv benachrichtigen und den Zeitpunkt protokollieren. Ab 2027 praktisch flächendeckend. | S | M | S | [168] [166] |
| Zwischenablesung und Ersatzverteilung | Bei Nutzerwechsel Zwischenablesung anstoßen; fehlt sie, nach Gradtagszahlen oder zeitanteilig verteilen; Schätzung bei Geräteausfall kennzeichnen. | S | S | S | [169] [9] |
| Brennstoffbestandsführung | Anfangsbestand, Lieferungen und Endbestand für Heizöl, Pellets oder Flüssiggas; Endbestand wird Anfangsbestand der Folgeperiode. | S | S | S | [170] [171] |
| Wärmepumpen abrechnen | Strom der Wärmepumpe als Heizkostenart führen und über Wärmemengenzähler verteilen. | S | S | S | [172] [173] |
| CO2-Kostenaufteilung | Wohngebäude: Zehn-Stufen-Modell nach CO2-Ausstoß je Quadratmeter. Nichtwohngebäude: hälftige Teilung. Neu: Für Heizungen nach § 43 GModG kommt laut Sekundärquellen ab 2028 ein zweiter Rechenweg mit pauschaler Halbteilung, der auch Gasnetzentgelte erfasst. Ausweis in der Abrechnung, sonst 3 % Kürzungsrecht. | M | M | S | [174] [175] |
| Erstattung für selbstversorgende Mieter | Bei Gasetagenheizung eingereichte Lieferantenrechnungen erfassen, Vermieteranteil berechnen und erstatten; Frist zwölf Monate. | S | S | – | [176] [177] |

### Abrechnung, Versand und Einwendungen

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Abrechnungsdokument mit Mindestangaben | Gesamtkosten je Kostenart, erläuterter Schlüssel, eigener Anteil, Vorauszahlungen und Saldo; Vorwegabzüge und Zeitanteile offen ausgewiesen. | M | M | – | [178] [150] |
| Überwachung der Abrechnungsfrist | Fristende zwölf Monate nach Periodenende je Objekt berechnen und mit Ampel überwachen; maßgeblich ist der Zugang beim Mieter. | M | M | – | [179] [150] |
| Plausibilitätsprüfung vor Freigabe | Vorjahresvergleich je Kostenart, fehlende Zählerstände, Summendifferenzen und nicht vereinbarte Kostenarten melden. | S | S | S | [180] [171] |
| Anpassung der Vorauszahlungen | Vorschlag je Mieter aus dem Abrechnungsergebnis, Erklärung in Textform, Anpassung der Sollstellung; kein pauschaler Sicherheitszuschlag. | S | S | – | [181] [182] |
| Verbuchung im Mieterkonto | Nachzahlungen und Guthaben mit Fälligkeit buchen und mit Zahlungen abgleichen. | S | M | – | [150] [157] |
| Korrekturabrechnung mit Versionierung | Versandte Abrechnungen festschreiben; Korrektur als neue Version mit Differenzbuchung. Warnung, wenn die Nachforderung nach Fristablauf das ursprüngliche Ergebnis übersteigt. | S | S | – | [183] [184] |
| Versand mit Zugangsdokumentation | Stapelversand per Brief, E-Mail oder Portal; Versandart, Datum und Zugangsnachweis je Mieter speichern. Das allgemeine Versandprotokoll für alle übrigen Schreiben steht in [Kategorie 10](#10-dokumente-vorlagen-und-schriftverkehr). | M | M | – | [185] [186] |
| Digitale Belegeinsicht | Belege einer Abrechnung bündeln und auf Anforderung über Portal oder befristeten Link bereitstellen. Seit 2025 bei Wohnraum zulässig; bei Gewerbe nur mit Vereinbarung. | S | S | – | [187] [188] |
| Einwendungsmanagement | Einwendungen als Vorgang mit Eingangsdatum, Kostenart, Status und Antwort; Ende der Zwölf-Monats-Frist berechnen. | K | S | – | [179] [186] |

### Besondere Kostenarten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kabel-TV-Sperre und Glasfaserentgelt | Laufende TV- und Breitbandentgelte sind seit 01.07.2024 nicht mehr umlagefähig. Das Glasfaserbereitstellungsentgelt als eigene Kostenart mit Jahres- und Gesamtobergrenze führen (Werte per Parameter: geltend 60 EUR je Jahr und 540 EUR gesamt; eine Novelle hat der Bundestag am 17.12.2026 beschlossen, sie ist noch nicht verkündet). | S | S | S | [189] [190] |
| Grundsteuer | Bescheide je Objekt und Jahr hinterlegen, Umlage gegen den festgesetzten Betrag prüfen, Nachveranlagungen dem richtigen Jahr zuordnen. | S | S | – | [191] [192] |
| Mieterstrom und Gebäudestrom | Strom aus Photovoltaik außerhalb der Betriebskostenabrechnung als eigenes Abrechnungsverhältnis führen oder per Schnittstelle von Spezialdiensten übernehmen. | K | K | K | [193] [194] |
| Ladeinfrastruktur | Ladepunkte Stellplätzen und Nutzern zuordnen, Verbräuche übernehmen, vom Allgemeinstrom abziehen und nutzerbezogen abrechnen. | K | K | K | [195] [196] |

## 7. WEG-Verwaltung

WEG-Verwaltung ist fachlich ein eigenes Produkt. Der Pflichtkern folgt aus § 28 WEG (Wirtschaftsplan, Jahresabrechnung, Vermögensbericht), § 24 WEG (Einberufung, Niederschrift, Beschluss-Sammlung) und §§ 23, 25 WEG (Versammlung, Umlaufbeschluss, Stimmrecht). Die Priorität gilt hier nur für WEG-Verwalter.

### Stammdaten und Kostenverteilung

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Eigentümer- und Einheitenstamm mit Miteigentumsanteilen | Eigentümer (auch mehrere je Einheit), Miteigentumsanteile, Flächen und Stimmrechte je Sondereigentumseinheit. | M | [197] [198] |
| Teilungserklärung als strukturierte Stammdaten | Miteigentumsanteile, Sondernutzungsrechte, Stimmrechtsregelung und abweichende Kostenverteilung beim Anlegen einer Gemeinschaft übernehmen. | S | [199] |
| Verteilerschlüssel mit Beschlussbezug | Schlüssel je Kostenart, per Beschluss änderbar, mit Beschlussreferenz und Stichtag historisiert. | M | [200] [201] |
| Untergemeinschaften und Abrechnungskreise | Kosten und Rücklagen hausweise führen; trotzdem eine einheitliche Jahresabrechnung der Gesamtgemeinschaft. | S | [202] [203] |
| Eigentümerwechsel-Assistent | Wechsel zum Datum der Grundbuchumschreibung; Sollstellungen, Sonderumlagen und Abrechnungsspitze treffen den Eigentümer, der bei Fälligkeit eingetragen ist. | M | [204] [205] |

### Wirtschaftsplan, Hausgeld und Rücklagen

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Wirtschaftsplan mit Vorschussberechnung | Voraussichtliche Einnahmen und Ausgaben, Anteil je Einheit, Rücklagenzuführung; Beschlussvorlage für die Vorschüsse. | M | [206] [207] |
| Hausgeld-Sollstellung aus dem Beschluss | Periodische Sollstellungen je Eigentümerkonto, getrennt nach Bewirtschaftung und Rücklage. | M | [208] [209] |
| Sonderumlagen | Gesamtbetrag, Schlüssel, Einzelbeträge und Fälligkeit oder Raten; automatische Sollstellung und Ausweis in der Jahresabrechnung. | M | [210] [211] |
| Rücklagenverwaltung mit Soll und Ist | Erhaltungsrücklage und weitere Rücklagen getrennt mit Anfangsbestand, tatsächlichen Zuführungen, Entnahmen und Endbestand; geschuldete Beiträge zusätzlich ausweisen. | M | [212] [213] |
| Eigene Bankkonten je Gemeinschaft | Konten lauten auf die Gemeinschaft als Inhaberin, nicht auf den Verwalter; strikt getrennt gebucht. | M | [124] [123] |
| Forderungsaufstellung für Klage und Zwangsversteigerung | Hausgeldrückstände je Eigentümer nach Zeiträumen aufstellen, für die gerichtliche Durchsetzung und die Anmeldung in der Zwangsversteigerung. | M | [104] [214] |

### Jahresabrechnung und Berichte

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Jahresabrechnung mit Gesamt- und Einzelabrechnung | Reine Einnahmen-Ausgaben-Rechnung des Kalenderjahres; Einzelabrechnungen verteilen nach den hinterlegten Schlüsseln. | M | [206] [215] |
| Abrechnungsspitze als Beschlussvorlage | Differenz zwischen Vorschuss-Soll und Kostenanteil je Einheit; beschlossen werden seit der Reform 2020 nur Nachschüsse oder die Anpassung der Vorschüsse. | M | [216] [217] |
| Vermögensbericht | Stand der Rücklagen und Aufstellung des wesentlichen Gemeinschaftsvermögens, jedem Eigentümer bereitzustellen. | M | [218] [206] |
| Heizkosten in der WEG-Abrechnung | Verbrauchsabhängige Verteilung in den Einzelabrechnungen, tatsächliche Zahlungen in der Gesamtabrechnung; Abgrenzung ausweisen. | M | [219] [220] |
| Kostenzuordnung bei baulichen Veränderungen | Kosten einem abweichenden Kreis kostentragender Eigentümer zuordnen; dafür das Abstimmungsverhalten je Eigentümer speichern. | S | [221] [222] |

### Eigentümerversammlung und Beschlüsse

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Einladungsmanagement | Einladung in Textform mit Tagesordnung und Anlagen; Kontrolle der Einberufungsfrist (soll mindestens drei Wochen betragen), Versanddokumentation. | M | [223] [224] |
| Beschlussvorlagen und Tagesordnungs-Bausteine | Anpassbare Texte für wiederkehrende Punkte; Zahlen aus Wirtschaftsplan und Abrechnung werden eingesetzt. | S | [225] [224] |
| Vollmachten und Vertretung | Stimmrechtsvollmachten in Textform je Versammlung erfassen und bei Anwesenheit und Abstimmung berücksichtigen. | S | [226] [198] |
| Anwesenheit und Abstimmung | Anwesenheit erfassen, Ergebnis je Beschluss nach Kopf-, Objekt- oder Wertprinzip und für qualifizierte Mehrheiten berechnen. | M | [227] [228] |
| Hybride und virtuelle Versammlung | Online-Teilnahme mit Rede- und Stimmrecht; Gestattungsbeschlüsse mit Laufzeit verwalten, Präsenzpflicht der Übergangsregel bis 2028 beachten. | S | [229] [230] |
| Niederschrift mit Unterschriften-Ablauf | Protokoll mit Beschlusswortlaut, Ergebnis und Verkündung; erforderliche Unterschriften digital oder auf Papier einholen. | M | [223] [227] |
| Digitaler Umlaufbeschluss | Abstimmung in Textform über Portal oder E-Mail mit Frist und Ergebnisfeststellung; Allstimmigkeit oder vorab beschlossene Mehrheit für einen einzelnen Gegenstand. | S | [231] [232] |
| Beschluss-Sammlung | Beschlüsse und Urteilsformeln fortlaufend nummeriert mit Wortlaut, Ort und Datum; Vermerke zu Anfechtung und Aufhebung; Einsicht für Eigentümer. | M | [223] [233] |
| Beschlussumsetzung verfolgen | Aus Beschlüssen Aufgaben, Aufträge und Fristen ableiten; Umsetzungsstand für Beirat und Eigentümer sichtbar. | K | [227] [234] |
| Anträge auf bauliche Veränderungen | Anträge auf Balkonkraftwerk, Wallbox, Barriereabbau oder Einbruchschutz mit Status und Auflagen führen und als Tagesordnungspunkt vorschlagen. | S | [235] [236] |

### Beirat und Verwalterorganisation

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Digitale Belegprüfung für den Beirat | Beiräte sehen Rechnungen, Belege und Kontoauszüge online ein und dokumentieren Prüfvermerke. | S | [237] [238] |
| Verwalterbestellung und Vertragslaufzeiten | Bestellungsbeschluss, Zeitraum und Vertrag je Gemeinschaft; Erinnerung an das Ende und das Zeitfenster für die Wiederbestellung. | S | [239] [240] |
| Verwaltervergütung abrechnen | Grundvergütung je Einheit automatisch buchen, Sondervergütungen leistungsbezogen erfassen und bei Bedarf einzelnen Eigentümern zuordnen. | S | [241] [242] |
| Nachweise für Zertifizierung und Weiterbildung | Zertifikate nach § 26a WEG und Weiterbildungsstunden (20 Stunden in drei Jahren) je Person erfassen und an das Fristende erinnern. | K | [243] [244] |

Sollstellung, Lastschrift, Zahlungsabgleich, Mahnwesen und getrennte Buchungskreise stehen mit eigener WEG-Priorität in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr). Das Eigentümerportal steht in [Kategorie 9](#9-kommunikation-portale-und-vorgangsmanagement), der Ausweis nach § 35a EStG in [Kategorie 5](#5-steuern-und-auswertungen).

## 8. Sondereigentumsverwaltung und Eigentümerabrechnung

Bei der Sondereigentumsverwaltung (SEV) verwaltet der Verwalter eine vermietete Eigentumswohnung für deren Eigentümer. Zentral ist die Brücke zwischen der Abrechnung der Gemeinschaft und der Betriebskostenabrechnung des Mieters. Die Priorität gilt für Verwalter, die für Dritte vermieten.

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Kombiniertes WEG- und SEV-Objektmodell | Dieselbe Einheit in der WEG (Eigentümer gegenüber Gemeinschaft) und in der SEV (Eigentümer gegenüber Mieter) führen; Mietkonto, WEG-Konto und Rücklagenkonto bleiben getrennt. | M | [122] [245] |
| Übernahme der WEG-Einzelabrechnung in die Mieterabrechnung | Positionen als umlagefähig oder nicht kennzeichnen, mit dem Mietvertrag abgleichen und, wenn dort nichts anderes vereinbart ist, mit dem Schlüssel der Gemeinschaft an den Mieter weitergeben. Warnung, wenn die WEG-Abrechnung fehlt: Die Zwölf-Monats-Frist läuft trotzdem. | M | [246] [247] |
| Eigentümerabrechnung mit Auszahlung | Mieteinnahmen, Hausgeld, Verwaltervergütung und sonstige Ausgaben je Eigentümer und Zeitraum abrechnen; Überschuss als Auszahlung vorschlagen, Unterdeckung anfordern. | M | [122] [209] |

Getrennte Buchungskreise und Konten je Eigentümer stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr), das Eigentümer-Reporting in [Kategorie 5](#5-steuern-und-auswertungen).

## 9. Kommunikation, Portale und Vorgangsmanagement

Telefon (82 %), Brief (66 %) und E-Mail (58 %) dominieren den Kontakt zwischen Mietern und Verwaltung; Portale und Apps nutzt 1 %, vor allem weil sie nicht angeboten werden [248]. Portal und App gehören bei Software für Verwalter trotzdem zum erwarteten Standard. Weil die meisten Mieter sie nicht nutzen, müssen Telefon, Brief und E-Mail gleichwertig im selben Vorgang landen. In einer Ausschreibung für über 5.000 Einheiten war das Online-Portal im WEG-Teil zwingend [199]; die Lückenanalyse hält das Eigentümerportal deshalb für ein Muss. Die Tabelle führt es als Soll, weil es keine gesetzliche Pflicht gibt.

### Portal und App für Mieter und Eigentümer

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Dokumente im Portal | Abrechnungen, Verträge, Protokolle und Schreiben je Mietverhältnis oder Eigentümer abrufbar; Benachrichtigung bei neuen Dokumenten. | K | S | S | [83] [249] |
| Schadens- und Anliegenmeldung mit Status | Geführte Meldung mit Kategorie, Ort und Fotos; Bearbeitungsstand und Termine sichtbar. Meistgenutzte Portalfunktion. | K | S | S | [1] [250] |
| Mietkonto und Zahlungsübersicht | Kontostand, Sollstellungen, Zahlungen und offene Posten einsehen. | K | S | S | [251] [252] |
| Stammdaten und Anträge selbst pflegen | Kontaktdaten und Bankverbindung ändern, SEPA-Mandat erteilen, Standardanträge stellen; Änderungen laufen über eine Freigabe. | K | S | S | [1] [253] |
| Eigentümer- und Beiratsportal | Verwaltungsunterlagen, Protokolle und Beschluss-Sammlung online; erweiterte Leserechte für Beiräte. | – | S | S | [234] [254] |
| Zählerstand melden | Zählerstand per App mit Foto erfassen; Plausibilisierung, optional Bilderkennung. | K | K | – | [255] [256] |
| Sichtbarkeit der Portalinhalte je Rolle | Je Dokument, Vorgang und Nachricht festlegen, was Mieter, Eigentümer, Beiräte und Dienstleister sehen. Muss, sobald ein Portal angeboten wird. Interne Benutzerrollen und Audit-Log stehen in [Kategorie 14](#14-plattform-sicherheit-und-datenschutz). | M | M | M | [257] [258] |
| Benachrichtigungen | Push und E-Mail bei neuen Dokumenten, Terminen und Statuswechseln; Kanal und Häufigkeit einstellbar. | S | S | S | [1] [83] |
| Barrierefreiheit | Bedienbar mit Tastatur und Screenreader, Erklärung zur Barrierefreiheit. Ob ein Mieterportal unter das Barrierefreiheitsstärkungsgesetz fällt, hängt vom Einzelfall ab (Vertragsabschluss online). | S | S | S | [259] [260] |
| Mehrsprachigkeit | Portal, App und Systembenachrichtigungen in mehreren Sprachen, Sprache je Nutzer. | K | K | K | [261] [262] |
| Eigenes Branding | Logo, Farben und Absender der Verwaltung in Portal, E-Mails und Schreiben. | – | K | K | [263] |

### Vorgangsmanagement

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Zentrales Vorgangs- und Ticketsystem | Jedes Anliegen als Vorgang mit Objekt-, Einheiten- und Personenbezug, Status, Priorität und Verlauf; Vorlagen und Checklisten je Vorgangsart. | K | S | S | [264] [265] |
| Eingang aus allen Kanälen | E-Mail, Portal, Telefon und Messenger landen in einer gemeinsamen Inbox und werden zum Vorgang; Absender werden Kontakt und Einheit zugeordnet. | – | S | S | [266] [1] |
| Regelbasierte Abläufe | Eingang bestätigen, Zuständige informieren, Status setzen, Meldende auf dem Laufenden halten; Überfälliges hervorheben. | – | S | S | [267] [268] |
| Zuständigkeiten und Vertretung | Automatische Zuweisung nach Objekt, Vorgangsart und Team; Vertretung bei Abwesenheit; interne Notizen. | – | S | S | [269] [266] |
| Priorisierung, Notfall-Routing und Eskalation | Dringlichkeitsstufen mit Reaktionsfristen; Notfälle an Bereitschaft oder Notdienst; Eskalation bei Fristüberschreitung. | – | K | K | [234] [270] |
| Kalender mit Terminbuchung | Termine mit Objekt- und Vorgangsbezug, Outlook-Synchronisation, Online-Buchung freier Zeitfenster. | K | K | K | [64] [266] |
| Einwilligung zur Datenweitergabe an Handwerker | Bei der Schadensmeldung abfragen und dokumentieren, ob Telefonnummer und E-Mail an den Handwerker gehen dürfen. | K | S | S | [271] [265] |

### Kanäle

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| E-Mail-Integration mit Team-Postfach | Postfächer anbinden; E-Mails Objekt, Person und Vorgang zuordnen, im Team sichtbar, Antworten mit Textbausteinen. | K | S | S | [266] [85] |
| Telefonie-Integration | Bei eingehenden Anrufen öffnet sich die Kontaktakte; Anrufe werden mit Zeit und Notiz protokolliert. | – | K | K | [272] [273] |
| Direktnachrichten und Chat | Nachrichten im Portal mit Bezug zu Einheit oder Vorgang, abgelegt in der Kontakthistorie. | K | K | K | [274] [275] |
| Messenger-Anbindung | WhatsApp-Nachrichten über die Business-Plattform in der gemeinsamen Inbox; nur mit Einwilligung. | K | K | – | [266] [276] |
| Rundnachrichten bei Störungen | Alle Betroffenen eines Hauses per Push, E-Mail oder SMS informieren, etwa bei Wasserabstellung. | K | K | K | [277] [83] |
| Digitales Schwarzes Brett und Umfragen | Aushänge und Termine je Objekt; Stimmungsbilder per Umfrage, klar getrennt von rechtsverbindlichen Beschlüssen. | K | K | K | [278] [234] |

## 10. Dokumente, Vorlagen und Schriftverkehr

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Strukturierte Dokumentenablage | Digitale Objekt- und Mieterakte mit Dokumentarten, Schlagworten und Mehrfachzuordnung; Upload per Scan, E-Mail oder App-Foto; eigene Ordner. | M | M | M | [279] [280] |
| Vorlagen und Serienbriefe | Vorlagenbibliothek mit Platzhaltern und Briefkopf für Mieterhöhung, Mahnung, Bestätigungen und Ankündigungen; Ablage jedes Schreibens in der Akte. | M | M | M | [281] [282] |
| Bescheinigungen aus dem Mieterkonto | Mietschuldenfreiheit, Mietbescheinigung und Zahlungsbestätigung auf Knopfdruck aus Vertrags- und Kontodaten. | S | S | – | [283] [284] |
| Archiv mit Aufbewahrungsfristen | Unveränderbare, versionierte Ablage mit Frist je Dokumentart (acht Jahre Buchungsbelege, zehn Jahre Bücher und Abschlüsse, sechs Jahre Geschäftsbriefe) und Löschvorschlag. In der WEG-Verwaltung sind Beschluss-Sammlung, Niederschriften und Teilungserklärung dauerhaft aufzubewahren und vom Löschvorschlag auszunehmen. | S | M | M | [285] [286] |
| Versandkanal je Empfänger und Dokumenttyp | Bevorzugten Kanal und Zustimmung zur elektronischen Korrespondenz hinterlegen; Serienversand teilt automatisch auf; Warnung bei Dokumenten mit Schriftform. | S | S | S | [287] [288] |
| Versand- und Zugangsprotokoll | Versandzeit, Kanal, Empfänger und Abruf oder Zustellbeleg unveränderbar speichern; fristgebundene Sendungen ohne Nachweis markieren. Für Betriebskostenabrechnungen ist der Zugangsnachweis Muss, siehe [Kategorie 6](#6-betriebs--und-heizkostenabrechnung). | S | S | S | [289] [290] |
| Hybridpost | Schreiben per Schnittstelle an einen Druck- und Versanddienst übergeben, auch als Einschreiben; Status und Kosten je Sendung. | K | S | S | [291] [292] |
| Texterkennung und Volltextsuche | Eingehende Dokumente per Texterkennung durchsuchbar machen; Volltextsuche über alle Dokumente. Automatische Klassifizierung und Zuordnung stehen in [Kategorie 13](#13-ki-und-automatisierung). | K | K | K | [266] [293] |

## 11. Instandhaltung, Technik und Dienstleister

Rückgrat ist die Kette Meldung → Vorgang → Angebot und Auftrag → Rückmeldung → Rechnung → Abschluss. Professionelle Systeme decken sie ab, oft über Zusatzplattformen; Lösungen für Privatvermieter sind hier dünn [83]. Die Prüfpflichten sind auf viele Regelwerke verteilt und werden oft noch in Excel geführt [294].

### Aufträge und Dienstleister

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Dienstleister- und Handwerkerdatenbank | Stammdaten mit Gewerken, Objektzuordnung, Konditionen und Historie aller Beauftragungen. | S | S | S | [295] [296] |
| Auftragsvergabe aus dem Vorgang | Auftrag mit Objekt, Beschreibung, Fotos und Kontaktdaten erzeugen und elektronisch übermitteln; Status läuft zurück. | K | S | S | [295] [265] |
| Angebotseinholung und Preisspiegel | Anfragen an mehrere Dienstleister, Gegenüberstellung, Übernahme des angenommenen Angebots in den Auftrag. Seit dem BGH-Urteil vom 27.03.2026 nicht starr erzwingen, aber als Entscheidungsgrundlage dokumentieren. | – | S | S | [297] [298] |
| Rechnungseingang zum Auftrag | Rechnungen (PDF und E-Rechnung) dem Auftrag zuordnen; Prüfung, Freigabe und Buchung stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr). | – | S | S | [299] [300] |
| Handwerkerportal oder -App | Dienstleister nehmen Aufträge digital an, melden Termin und Erledigung zurück und reichen die Rechnung im Vorgang ein. | – | K | K | [297] [301] |
| Rahmenverträge und Freigabegrenzen | Regeln, bis zu welcher Auftragshöhe ohne Rückfrage beauftragt wird; optional legen Dienstleister Kleinaufträge selbst an. | – | K | K | [302] [297] |
| Wartungs- und Dienstleisterverträge | Verträge mit Leistungsumfang, Kosten, Laufzeit und Kündigungsfrist; Erinnerung vor Fristablauf. | S | S | S | [303] [304] |

### Wartung, Prüffristen und Betreiberpflichten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Prüf- und Wartungsfristenkalender je Anlage | Jede Pflicht mit Intervall, Fälligkeit, Verantwortlichem und Prüfprotokoll an Objekt oder Anlage; Erinnerung vor Fälligkeit. | K | S | S | [294] [1] |
| Vorkonfigurierter Pflichtenkatalog | Vorlagen mit typischen Pflichten und Intervallen (Legionellen, Aufzug, Rauchwarnmelder, Spielplatz, Feuerstättenschau, Heizungsprüfung), je Objekt aktivierbar; muss bei Rechtsänderungen gepflegt werden. | K | S | S | [305] [306] |
| Trinkwasser- und Legionellenmanagement | Probenahmetermine, Laborbefunde und Folgetermine; beim Erreichen des Maßnahmenwerts Ablauf für Ursachenklärung, Risikoabschätzung und Information von Gesundheitsamt und Bewohnern. | K | S | S | [307] [308] |
| Aufzugsverwaltung | Haupt- und Zwischenprüfung, Prüfberichte, Mängelverfolgung, Wartungsvertrag, Notrufdienst. | – | S | S | [309] [310] |
| Rauchwarnmelder-Verwaltung | Bestand je Einheit und Raum mit Einbaudatum, jährlicher Inspektion und Austausch; Zuständigkeit je Bundesland hinterlegbar. | S | S | S | [311] [312] |
| Verkehrssicherungs-Begehungen | Wiederkehrende Kontrollgänge nach Prüfkatalog planen und als Protokoll archivieren; Ampelstatus je Objekt. | K | S | S | [313] [306] |
| Mobile Objektbegehung | Begehung per Smartphone mit Checklisten, Fotos und Mängelerfassung, auch offline; Mängel erzeugen direkt Vorgänge. | – | S | S | [314] [315] |
| Hausmeister- und Dienstleister-App | Aufgabenlisten und wiederkehrende Tätigkeiten mit Rückmeldung; Leistungsnachweis per QR-Code am Objekt. | – | K | K | [316] [317] |

### Technische Daten, Planung und Versicherung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Technische Anlagenstammdaten | Anlagen je Objekt (Heizung, Aufzug, Lüftung, Trinkwasser, Brandschutz) mit Hersteller, Baujahr, Wartungsfirma, Dokumenten und Störungshistorie. | K | S | S | [318] [319] |
| Gewährleistungsverfolgung | Abnahmedatum, Vertragsgrundlage und Fristende je Auftrag; Erinnerung vor Ablauf. | K | S | S | [320] [321] |
| Mehrjährige Erhaltungsplanung | Maßnahmenplan je Objekt und Bauteil mit Kostenschätzung und Priorität; Abgleich mit Rücklage oder Budget. | K | S | S | [322] [323] |
| Instandhaltungsbudget und Kostenauswertung | Jahresbudget je Objekt mit Vergleich Plan gegen Ist; Auswertung nach Einheit, Gewerk und Dienstleister. | K | S | S | [324] |
| Sanierungs-Projektakte mit Fördermitteln | Größere Maßnahmen als Projekt mit Budget, Gewerken, Beschlüssen und Abnahme; Förderprogramme mit Antragszeitpunkt, Auflagen und Auszahlung nachhalten. | K | K | K | [325] [326] |
| Versicherungsverwaltung | Policen je Objekt mit Versicherer, Sparte, Deckung, Selbstbehalt, Beitrag, Laufzeit und Kündigungsfrist. | S | S | S | [327] [328] |
| Versicherungsschaden mit Schadenakte | Vorgang als Versicherungsfall kennzeichnen, Meldung an Versicherer oder Makler, Regulierungsstand und Erstattungen verfolgen. | K | S | S | [328] [296] |
| Digitale Schließsysteme | Zutrittsrechte für Allgemeinbereiche zentral vergeben, beim Mieterwechsel digital übergeben, Handwerkern befristet Zugang geben. | – | K | K | [329] [330] |

## 12. Energie, Messtechnik und ESG

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Energieausweis-Verwaltung | Art, Ausstellungsdatum, Kennwerte und Ablauf nach zehn Jahren je Gebäude; Erinnerung vor Ablauf, Übernahme der Pflichtangaben ins Inserat, Nachweis der Vorlage. Ab 01.01.2027 gilt für neu ausgestellte Ausweise ein erweiterter Katalog; ältere Ausweise bleiben bis zum Ablauf gültig, deshalb beide Kataloge je nach Ausstellungsdatum vorhalten. | S | S | S | [331] [332] |
| Übersicht der Messausstattung | Je Gerät Einbaudatum, Fernablesbarkeit und Interoperabilität führen und gegen die Stichtage 31.12.2026 und 31.12.2031 prüfen; Warnliste für drohende Kürzungsrechte. | S | S | S | [333] [334] |
| Heizungspflichten verfolgen | Je Heizungsanlage Einbaudatum, Energieträger und Zahl der Einheiten; daraus Fristen für Heizungsprüfung, hydraulischen Abgleich und Termine aus dem Feuerstättenbescheid ableiten. | K | S | S | [335] [336] |
| ESG- und CO2-Monitoring | Verbrauchs- und Emissionskennzahlen je Gebäude, Vergleich mit Zielpfaden, Simulation von Sanierungsmaßnahmen, Export für Berichte. | – | K | K | [337] [338] |
| Heizungsmonitoring und Störmeldungen | Schnittstelle zu Fernüberwachungssystemen; Störungen werden automatisch als Vorgang angelegt. | – | K | K | [339] [340] |

CO2-Kostenaufteilung, Verbrauchsinformation, Mieterstrom und Ladeinfrastruktur stehen in [Kategorie 6](#6-betriebs--und-heizkostenabrechnung).

## 13. KI und Automatisierung

KI ist 2026 ein etabliertes Differenzierungsmerkmal. In Deutschland werben unter anderem Aareon, casavi, DOMUS und Impower damit, in den USA AppFolio, Yardi und DoorLoop mit KI-Agenten. Die meisten Quellen betonen: Vorschläge und Entwürfe bleiben prüf- und freigabepflichtig, rechtlich relevante Themen bleiben beim Menschen. Einzelne Anbieter werben dagegen mit selbstständig handelnder KI.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Belegerkennung mit Kontierungsvorschlag | Rechnungsdaten aus PDF oder Scan auslesen und Objekt, Kostenart und Buchung vorschlagen. Mit der E-Rechnung sinkt der Nutzen reiner Texterkennung. | K | K | K | [119] [118] |
| Automatische Verbuchung von Standardfällen | Wiederkehrende Bankumsätze und Rechnungen regel- und lernbasiert buchen; nur Abweichungen werden vorgelegt. Geht über den Zahlungsabgleich in Kategorie 4 hinaus, weil auch Ausgaben und Rechnungen gebucht werden. | – | K | K | [341] [342] |
| Posteingangs-Triage | Eingehende E-Mails, Briefe und Portalnachrichten nach Anliegen und Dringlichkeit sortieren, Objekt und Vorgang zuordnen, Antwort entwerfen. | K | K | K | [343] [344] |
| Chatbot und Telefonassistent | Standardfragen rund um die Uhr beantworten, Meldungen aufnehmen, Vorgänge anlegen, Notfälle an Menschen oder Notdienst weiterleiten. | – | K | K | [345] [346] |
| Vorqualifizierung von Schadensmeldungen | Meldungen kategorisieren, fehlende Angaben ergänzen, Gewerk und Dringlichkeit vorschlagen. | – | K | K | [1] |
| Assistent und Agenten in natürlicher Sprache | Fragen zu Beständen beantworten, Auswertungen erstellen, Schreiben entwerfen, mehrstufige Abläufe anstoßen; Aktionen bleiben nachvollziehbar. | – | K | K | [347] [348] |
| KI-Kennzeichnung | Assistenten im Kundenkontakt geben sich als KI zu erkennen, erzeugte Inhalte werden gekennzeichnet. Pflicht nach Art. 50 KI-Verordnung seit 02.08.2026, sobald solche Funktionen angeboten werden. | M | M | M | [349] [350] |

## 14. Plattform, Sicherheit und Datenschutz

Die Software gibt Zahlungen frei und enthält Bank- und Personendaten. Hosting in Deutschland oder der EU ist am deutschen Markt faktisch Ausschlusskriterium.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Zwei-Faktor-Anmeldung | Zweiter Faktor per Authenticator-App mit Backup-Codes, erzwingbar je Rolle; Single Sign-on für größere Verwaltungen als Option. | M | M | M | [351] [352] |
| Hosting in Deutschland oder der EU | Datenhaltung und Backups im Europäischen Wirtschaftsraum, belegt durch Zertifikat nach ISO 27001; Standort und Unterauftragnehmer dokumentiert. | M | M | M | [17] [353] |
| Automatische Backups und Wiederherstellung | Tägliche verschlüsselte Sicherungen auf getrennten Servern mit getesteter Wiederherstellung. | M | M | M | [353] [354] |
| Auftragsverarbeitungsvertrag und Datenschutz-Dokumentation | Vertrag nach Art. 28 DSGVO digital abschließbar, Beschreibung der technischen und organisatorischen Maßnahmen, Liste der Unterauftragnehmer, Meldeweg für Datenschutzvorfälle. | M | M | M | [355] [356] |
| Löschkonzept mit Fristen und Sperrung | Regelbasierte Löschung oder Anonymisierung von Interessenten-, Bewerber- und Altmieterdaten; Daten unter Aufbewahrungspflicht werden gesperrt statt gelöscht; Löschprotokoll. | M | M | M | [357] [358] |
| Betroffenenauskunft | Alle Daten zu einer Person auf Knopfdruck zusammenstellen und exportieren; Anfrage und Monatsfrist als Vorgang verfolgen. | S | S | S | [257] |
| Rollen- und Rechtekonzept | Rollen mit Rechten je Funktion und je Objekt oder Mandant; Zahlungsfreigaben getrennt berechtigbar. | K | M | M | [17] [359] |
| Mandantenfähigkeit | Strikte Trennung der Daten je Verwaltungsfirma; der Mandant ist die Verwaltung, der Buchungskreis das Objekt oder die Gemeinschaft. | – | M | M | [263] [360] |
| Audit-Log | Protokoll, wer wann welche Daten angesehen, geändert, exportiert oder freigegeben hat; durchsuchbar und exportierbar. | K | S | S | [351] [361] |
| Verfahrensdokumentation | Technische System- und Betriebsdokumentation des Anbieters und eine ausfüllbare Vorlage für den Anwender. | K | S | S | [126] [362] |
| Datenexport für die Betriebsprüfung | Maschinell auswertbarer Export aller steuerrelevanten Daten eines Zeitraums (Datenträgerüberlassung). | K | M | M | [363] [364] |
| Nur-Lese-Rolle für Prüfer | Unmittelbarer Lesezugriff des Prüfers auf das System als Ergänzung zum Export. | – | S | S | [363] [365] |
| Cloud-Betrieb mit zentralen Updates | Webanwendung ohne lokale Installation; Gesetzesänderungen kommen per Update. Lokale oder hybride Bereitstellung als Option. | S | S | S | [17] [366] |
| Mobile Nutzung mit Offline-Fähigkeit | App oder responsive Oberfläche für Begehung, Übergabe, Zählerstände und Unterschrift, die ohne Netz arbeitet und später synchronisiert. | K | S | S | [367] [315] |
| Skalierbarkeit und Massenoperationen | Gleiche Datenbasis von wenigen bis mehreren tausend Einheiten; Sollstellungen, Abrechnungen und Serienbriefe im Stapel. | K | S | S | [368] [85] |

## 15. Schnittstellen und Datenmigration

Bankanbindung und DATEV stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr), Immobilienportale in [Kategorie 3](#3-vermietungsprozess), Hybridpost in [Kategorie 10](#10-dokumente-vorlagen-und-schriftverkehr).

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Import von Stammdaten und Buchungen | Vorlagenbasierter Import von Objekten, Einheiten, Personen, Verträgen, Salden, Kautionen und Mandaten aus CSV oder Excel mit Prüfung, Fehlerliste und Probelauf; wiederholte Importe aktualisieren über Referenz-IDs. | M | M | M | [369] [370] |
| Vollständiger Export und Anbieterwechsel | Gesamter Datenbestand jederzeit in dokumentierten, maschinenlesbaren Formaten. Der EU Data Act verlangt seit 12.09.2025 beschriebene Wechselverfahren; ab 12.01.2027 sind Wechselentgelte unzulässig. | M | M | M | [371] [372] |
| Übergabepaket bei Verwalterwechsel | Alle Daten und Dokumente eines Objekts oder einer Gemeinschaft als strukturierter Export plus PDF-Archiv mit Übergabeprotokoll. | – | M | M | [373] [374] |
| Datenaustausch mit Messdienstleistern | Liegenschafts-, Nutzer- und Kostendaten exportieren und Abrechnungsergebnisse importieren, nach dem Standard der Arbeitsgemeinschaft Heiz- und Wasserkostenverteilung. | K | S | S | [375] [376] |
| API-Anbindung an Messdienstleister | Direkter Abgleich von Stammdaten, Kosten, Einzelabrechnungen und Verbrauchswerten ohne manuellen Dateiaustausch. | – | K | K | [376] [377] |
| Offene, dokumentierte Programmierschnittstelle | REST-API und Webhooks für Stammdaten, Buchungen, Dokumente und Vorgänge, damit Portale, Banking und Auswertungen angebunden werden können. | K | S | S | [6] [378] |

## 16. Sonderformen der Vermietung und weitere Zielgruppen

Diese Fälle fehlten in der ursprünglichen Recherche und wurden durch die Lückenanalyse ergänzt; welche Produkte sie abdecken, wurde nicht untersucht. Einschätzung dieser Recherche: Möblierte Vermietung, Zimmervermietung und Pauschalmiete gehören nicht zum Kernumfang, das Datenmodell sollte sie aber von Anfang an zulassen (Zimmer als Untereinheit, Zuschlag als eigener Mietbestandteil, Vertrag ohne Abrechnung). Empfehlung aus der Lückenanalyse: Ferienvermietung, Wohnheime, geförderten Wohnraum, Genossenschaften sowie Österreich und Schweiz zunächst außerhalb des Kernumfangs lassen oder per Schnittstelle abdecken.

| Funktion | Zielgruppe | Beschreibung | Prio | Quellen |
|---|---|---|:-:|---|
| Möblierungszuschlag berechnen und ausweisen | möblierte Vermietung | Zuschlag aus dem Zeitwert des Inventars ableiten und getrennt von der Nettokaltmiete ausweisen. Die beschlossene Reform verlangt die Offenlegung vor Vertragsschluss; noch nicht in Kraft. | S | [379] [50] |
| Inventarverzeichnis | möblierte Vermietung | Möbel und Ausstattung mit Anschaffungsjahr, Wert, Zustand und Fotos als Vertragsanlage und Grundlage für Übergabe und Zuschlag. | S | [380] [381] |
| Zimmer als vermietbare Untereinheit | Wohngemeinschaften | Einzelverträge je Zimmer mit Gemeinschaftsflächen oder ein gemeinsamer Vertrag mit gesamtschuldnerischer Haftung; eigenes Mieterkonto und Kaution je Mieter. | S | [382] [383] |
| Pauschal- und Inklusivmiete | Wohngemeinschaften, möbliert | Vertragsmodell ohne Betriebskostenabrechnung; Ausschluss aus dem Abrechnungslauf und Auswertung der tatsächlichen Kosten gegen die Pauschale. | S | [384] [385] |
| Zeit- und Kurzzeitmietverträge | befristete Vermietung | Befristungsgrund (nach § 575 BGB bei Vertragsschluss schriftlich mitzuteilen), Laufzeit und Verlängerungen erfassen und an das Vertragsende erinnern. Die beschlossene Reform begrenzt die Kurzzeitvermietung auf sechs, verlängerbar auf zehn Monate, und verschärft die Dokumentationspflichten; noch nicht in Kraft. | S | [386] [387] |
| Belegungsplan je Zimmer | Wohnheime | Grafischer Belegungsplan und Vertragserstellung für viele Zimmer mit hoher Fluktuation. | K | [388] [389] |
| Belegungskalender mit Channel-Manager | Ferienvermietung | Buchungen, Preise und Verfügbarkeit mit Buchungsportalen synchronisieren; sinnvoller als Schnittstelle zu Spezialsoftware. | K | [390] [391] |
| Meldeschein und Kurtaxe | Ferienvermietung | Gästemeldung und Gästebeitrag je Aufenthalt erfassen und an Meldesysteme übergeben. | K | [392] |
| Registrierungsnummer je Unterkunft | Kurzzeitvermietung | Kommunale Registrierungsnummer nach EU-Verordnung 2024/1028 mit Gültigkeit führen und ins Inserat übernehmen. | K | [393] [394] |
| Bindungsverwaltung mit Wohnberechtigungsschein | geförderter Wohnraum | Förderart, Mietpreis- und Belegungsbindung mit Bindungsende je Wohnung; Nachweis des Mieters dokumentieren. | K | [395] [396] |
| Kostenmiete und Wirtschaftlichkeitsberechnung | geförderter Altbestand | Laufende Aufwendungen den Erträgen gegenüberstellen und Mietanpassungen auf die Kostenmiete stützen. | K | [397] [398] |
| Mitgliederverwaltung mit Geschäftsanteilen | Wohnungsgenossenschaften | Mitgliederliste, Ein- und Austritte, Geschäftsanteile, Dividendenlauf und Auseinandersetzungsguthaben. | K | [399] [400] |
| Österreich-Paket | Österreich | Mietzinsarten nach Mietrechtsgesetz mit Wertsicherung, monatliche Vorschreibung, Abrechnung bis 30. Juni des Folgejahres. Eigenes Regelwerk, kein Parametersatz des deutschen Rechts. | K | [401] [402] |
| Schweiz-Paket | Schweiz | Mietzinsanpassung nach Referenzzinssatz auf amtlichem Formular, QR-Rechnung, Nebenkosten akonto oder pauschal, Stockwerkeigentum. | K | [403] [404] |

## 17. Verwalterbetrieb, Onboarding, Support und Preis

Die VDIV-Quellen stellen Datenübernahme, Schulung und Stabilität des Herstellers über einzelne Funktionen. Laut VDIV-Verwalter-Monitor zweifeln 46 % der Verwaltungen an der Innovationsfähigkeit ihres Systems [405] [406]. Die Priorität gilt für professionelle Verwalter. Für Privatvermieter sind Einrichtungsassistent, Supportmodell, Preismodell, Testphase und Gesetzes-Updates ebenso Soll; die übrigen Zeilen entfallen.

| Funktion oder Kriterium | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Geführter Einrichtungsassistent | Schritt für Schritt Objekt, Einheiten, Mieter und Konten anlegen; kontextbezogene Hilfen; Oberfläche, die auch bei vielen Objekten schnell bleibt. | S | [53] [407] |
| Begleitete Datenübernahme mit Testmigration | Übernahme aus der Altsoftware zuerst als prüfbarer Testlauf, dann abgestimmter Echttermin, optional im Parallelbetrieb. | S | [408] [409] |
| Schulung mit den übernommenen Echtdaten | Schulung nach der Migration am eigenen Bestand, ergänzt um Webinare und Hilfe in der Anwendung. | S | [408] |
| Definiertes Supportmodell | Kanäle, Reaktionszeiten und Angabe, ob Support im Preis enthalten ist oder einen Wartungsvertrag voraussetzt. | S | [353] |
| Transparentes Preismodell | Öffentliche Preise je Einheit oder Staffel; Nutzerlizenzen, aufpreispflichtige Module, Einrichtungskosten und Mindestlaufzeit offenlegen. | S | [410] [411] |
| Testphase oder kostenlose Basisversion | Voller Umfang zeitlich begrenzt (üblich 14 bis 45 Tage) oder kostenloser Grundtarif, ohne automatische kostenpflichtige Verlängerung. | S | [412] [280] |
| Roadmap, Release-Notes und zugesagte Gesetzes-Updates | Nachweis der Weiterentwicklung und der fristgerechten Umsetzung von Rechtsänderungen. | S | [405] [406] |
| Zeit- und Leistungserfassung | Arbeitszeiten auf Objekte und Vorgänge buchen, als Grundlage für Sondervergütungen und die Rentabilität je Mandat. | K | [263] [266] |
| Akquise-CRM für neue Mandate | Anfragen neuer Objekte, Gesprächsnotizen und Angebotsstand bis zur Übernahme führen. | K | [413] [234] |

---

## Rechtlicher Rahmen: geprüfte Regeln und Stichtage

Die Tabellen fassen die Regeln zusammen, die Softwarefunktionen unmittelbar bestimmen. Jede Aussage wurde von einem Faktenprüfer nachgeprüft, überwiegend per Websuche. Ein Teil wurde nur aus dem Kenntnisstand des Prüfers bestätigt und nicht durch Suchtreffer belegt, darunter Leerstand, Eigentümerwechsel, Aufzugsprüfung, Elektroprüfung, Gewährleistung, die DSGVO-Fristen und die Herausgabe beim Verwalterwechsel. Am amtlichen Gesetzestext wurde nichts gegengelesen. Vor einer Umsetzung am Wortlaut prüfen.

### Noch nicht in Kraft oder gerade geändert

| Thema | Stand im Dezember 2026 | Folge für die Software | Quellen |
|---|---|---|---|
| Mietrechtsreform | Am 17.12.2026 vom Bundestag beschlossen; Bundesrat und Verkündung stehen aus. Inhalt laut Berichten: Dämpfung der Indexmiete in Gebieten mit abgesenkter Kappungsgrenze (Anstieg über 3 % zählt nur zur Hälfte), Offenlegung und Begrenzung des Möblierungszuschlags, Kurzzeitvermietung bis sechs, verlängerbar auf zehn Monate, Schonfristzahlung heilt einmalig auch die ordentliche Kündigung (nicht bei Kleinvermietern mit höchstens drei Wohnungen außerhalb dieser Gebiete), Wertgrenze des vereinfachten Modernisierungsverfahrens 20.000 EUR. Geplantes Inkrafttreten gestaffelt: Indexmiete, Schonfrist und Modernisierung am Tag nach der Verkündung, Möblierung und Kurzzeitvermietung am ersten Tag des vierten Folgemonats und nur für Neuverträge. | Indexberechnung, Mietbestandteile, Vertragsarten und Kündigungsablauf parametrierbar halten, mit Stichtag je Regel und Unterscheidung nach Vertragsdatum; nicht vor der Verkündung fest einbauen. | [50] [414] |
| Gebäudemodernisierungsgesetz | Das Gebäudeenergiegesetz wurde zum 29.07.2026 geändert und umbenannt. Die 65-Prozent-Pflicht und das Betriebsverbot für über 30 Jahre alte Kessel sind entfallen; weitere Teile treten 2027, 2028 und 2030 in Kraft. | Pflichtenkatalog für Heizungen und Energieausweise aktualisieren. | [415] [416] |
| Energieausweis ab 2027 | Ab 01.01.2027 digital und maschinenlesbar, erweiterte Pflichtangaben in Anzeigen, Vorlagepflicht auch bei Vertragsverlängerung. Vorhandene Ausweise bleiben bis zum Ablauf gültig. | Inseratsfelder und Stammdaten erweitern. | [417] [331] |
| CO2-Kostenaufteilung | Zum 29.07.2026 erweitert (§§ 5a bis 5d): Für vermietete Wohngebäude mit Heizung nach § 43 GModG tragen Vermieter und Mieter ab 01.01.2028 CO2-Kosten und Gasnetzentgelte je zur Hälfte, unabhängig vom Gebäudezustand, ab 01.01.2029 auch die Mehrkosten des biogenen Brennstoffanteils; Härtefallregel in § 5d. Stichtage nur aus Sekundärquellen. Das Stufenmodell bleibt im Übrigen. | Zweiter Rechenweg je Heizungsart, der auch Netzentgelte und Brennstoffmehrkosten teilt. | [418] [419] |
| Glasfaserbereitstellungsentgelt | Geltend: höchstens 60 EUR je Wohneinheit und Jahr, grundsätzlich längstens fünf Jahre, bei aufwändigen Maßnahmen bis zu neun Jahre, insgesamt höchstens 540 EUR; nur bei freier Anbieterwahl des Mieters und für bis 31.12.2027 errichtete Infrastruktur. Der Bundestag hat am 17.12.2026 eine Novelle mit Änderungen beschlossen; sie ist noch nicht verkündet, die endgültigen Werte sind nicht verifiziert. | Jahres- und Gesamtobergrenze sowie Laufzeit als Parameter; neue Werte erst nach der Verkündung übernehmen. | [190] [420] |
| CO2-Preis | Preiskorridor 55 bis 65 EUR je Tonne gilt auch 2027. | Nur relevant, wenn CO2-Kosten nicht aus der Lieferantenrechnung übernommen werden. | [421] |
| Untermiete: Gewinnverbot | Die Expertenkommission Mietrecht hat am 14.12.2026 empfohlen, gesetzlich klarzustellen, dass Untermiete kein Gewinngeschäft sein darf. Das ist nur eine Empfehlung; die am 17.12.2026 beschlossene Reform ändert die §§ 540 und 553 BGB nach den Quellen nicht. | Gewinnprüfung der Untermiete als Parameter vorsehen. | [422] [423] |

### Mietrecht

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Kaution (§ 551 BGB) | Höchstens drei Monatsmieten ohne Betriebskosten, zahlbar in drei Raten, getrennt vom Vermögen des Vermieters anzulegen; Erträge stehen dem Mieter zu. | Obergrenze prüfen, Ratenplan, getrenntes Kautionskonto, Zinsfortschreibung. | [424] [425] |
| Staffelmiete (§ 557a BGB) | Schriftform, Ausweis als Geldbetrag, jeweils mindestens ein Jahr unverändert; Kündigungsausschluss höchstens vier Jahre. | Staffelplan mit Abstandsprüfung. | [46] [426] |
| Indexmiete (§ 557b BGB) | Vereinbarung in Schriftform; Änderung per Erklärung in Textform mit Indexänderung und neuem Betrag; wirksam ab dem übernächsten Monat; mindestens ein Jahr unverändert. | Indexabruf, Berechnung, Erklärung, Wiedervorlage. | [46] [48] |
| Mieterhöhung (§§ 558 ff. BGB) | Miete seit 15 Monaten unverändert, Verlangen frühestens ein Jahr nach der letzten Erhöhung; Kappungsgrenze 20 % in drei Jahren, 15 % in ausgewiesenen Gebieten; Textform mit Begründung. | Wartefrist- und Kappungsprüfung, Zustimmungsfrist. | [52] [51] |
| Modernisierung (§§ 559 ff. BGB) | 8 % der Kosten pro Jahr, höchstens 3 EUR je Quadratmeter in sechs Jahren (2 EUR bei Mieten unter 7 EUR). Heizungstausch mit Förderung: 10 % abzüglich Förderung, höchstens 0,50 EUR je Quadratmeter in sechs Jahren. | Berechnung mit Kappungsprüfung. | [55] [56] |
| Mietpreisbremse | Neuvertragsmiete höchstens 10 % über der Vergleichsmiete in ausgewiesenen Gebieten; Verordnungen können bis 31.12.2029 gelten; Ausnahmen nur mit Auskunft in Textform vor Vertragsschluss. | Gebietskennzeichen, Vormiete, Auskunftsschreiben. | [427] [428] |
| Kündigung | Schriftform bei Wohnraum; Frist drei Monate, für Vermieter nach fünf und acht Jahren je drei Monate länger. | Fristberechnung, Warnung bei elektronischem Versand. | [61] [429] |
| Schriftform und Signatur | Wohnraumverträge über ein Jahr, Staffel- und Indexvereinbarungen sowie Kündigungen brauchen Schriftform; elektronisch nur mit qualifizierter Signatur. Für Gewerbemietverträge genügt seit 2025 die Textform. | Formprüfung je Dokumenttyp. | [106] [80] |
| Zahlungsverzug | Miete fällig bis zum dritten Werktag (Samstag zählt nicht); fristlose Kündigung bei Verzug an zwei aufeinanderfolgenden Terminen mit mehr als einer Monatsmiete oder bei Rückstand von zwei Monatsmieten. | Fälligkeitslogik, Rückstandswarnung. | [106] [107] |
| Wohnungsgeberbestätigung | Bestätigung des Einzugs binnen zwei Wochen, schriftlich oder elektronisch. | Vorlage mit Frist. | [67] |
| Untermiete: Erlaubnis (§§ 540, 553 BGB) | Untervermietung braucht die Erlaubnis des Vermieters. Bei Wohnraum besteht ein Anspruch darauf, wenn ein Teil überlassen wird und nach Vertragsschluss ein berechtigtes Interesse entstanden ist; Gewinn über die wohnungsbezogenen Aufwendungen hinaus zählt nicht dazu (BGH, 28.01.2026). Ein Untermietzuschlag kommt nur in Betracht, wenn die Erlaubnis sonst unzumutbar wäre. | Antrag, Prüfliste und Erlaubnisschreiben; Untermiethöhe abfragen; Zuschlag nur als vereinbarter Mietbestandteil. | [23] [28] |
| Untermietverhältnis | Eigenes Mietverhältnis zwischen Hauptmieter und Untermieter; die Kautionsgrenze gilt. Beim möblierten Zimmer in der selbst bewohnten Wohnung gelten Kündigungsschutz und Mietpreisbremse in der Regel nicht, gekündigt werden kann bis zum 15. zum Monatsende. Endet der Hauptmietvertrag, kann der Eigentümer die Wohnung auch vom Untermieter herausverlangen; bei gewerblicher Zwischenvermietung tritt er stattdessen in die Endmietverträge ein. | Vertragsvariante bestimmt Fristen und Schutz; Bezug zum Hauptmietvertrag führen. | [430] [19] |
| Garage und Stellplatz als eigener Vertrag | Kündigung bis zum dritten Werktag zum Ablauf des übernächsten Monats (§ 580a BGB), ohne Kündigungsgrund, Frist vertraglich änderbar. Keine Kautionsgrenze, keine Mieterhöhung nach §§ 558 ff. BGB. Formfrei; bei Laufzeit über einem Jahr Textform. | Eigener Fristenrechner; Mietanpassung nur nach Vertrag. | [34] [431] |
| Garage und Stellplatz als Teil des Wohnungsmietvertrags | Bei einheitlichem Mietverhältnis ist eine Teilkündigung unzulässig (BGH, 12.10.2011), und es gilt Wohnraummietrecht, auch für die Erhöhung der gesondert ausgewiesenen Stellplatzmiete (BGH, 22.10.2024). Getrennte Urkunden sprechen für selbständige Verträge; Koppelungsklauseln können das widerlegen. | Vertragsmodus je Stellplatz führen; vor Teilkündigung warnen. | [22] [432] |

### Betriebs- und Heizkosten

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Abrechnungsfrist (§ 556 Abs. 3 BGB) | Abrechnung muss dem Mieter binnen zwölf Monaten nach Ende des Zeitraums zugehen; danach keine Nachforderung. Einwendungen binnen zwölf Monaten nach Zugang. | Fristüberwachung, Zugangsnachweis. | [179] [433] |
| Belegeinsicht (§ 556 Abs. 4 BGB) | Seit 01.01.2025 darf der Vermieter von Wohnraum Belege elektronisch bereitstellen; für Gewerbe gilt das nicht ohne Vereinbarung. | Digitale Belegeinsicht mit Protokoll. | [187] |
| Umlagefähigkeit | 17 Kostenarten nach § 2 BetrKV; Verwaltung und Instandhaltung sind keine Betriebskosten. | Katalog mit Kennzeichen. | [151] [433] |
| Leerstand | Anteilige Kosten leerstehender Wohnungen trägt der Vermieter. | Leerstand als Abrechnungspartei. | [161] |
| Verbrauchsanteil (§ 7 HeizkostenV) | 50 bis 70 % der Heizkosten nach erfasstem Verbrauch. | Parameter je Objekt. | [165] |
| Fernablesbarkeit (§ 5 HeizkostenV) | Bestandsgeräte bis 31.12.2026 nachrüsten oder ersetzen; Interoperabilität und Anbindbarkeit an ein Smart-Meter-Gateway bis 31.12.2031. | Übersicht der Messausstattung. | [333] |
| Verbrauchsinformation (§ 6a HeizkostenV) | Bei fernablesbaren Geräten monatliche Information; sie muss den Nutzer aktiv erreichen. | Bereitstellung mit Benachrichtigung und Nachweis. | [166] [168] |
| Kürzungsrechte (§ 12 HeizkostenV) | 15 % ohne verbrauchsabhängige Abrechnung, je 3 % bei fehlender Fernablesbarkeit und bei fehlender Information; die Rechte addieren sich. | Warnliste je Objekt. | [434] [435] |
| CO2-Kostenaufteilung | Wohngebäude: zehn Stufen nach Kilogramm CO2 je Quadratmeter; Nichtwohngebäude: höchstens 50 % beim Mieter. Ausweis in der Abrechnung, sonst 3 % Kürzung. | Stufenermittlung und Ausweis. | [175] [436] |
| Kabel-TV | Laufende Entgelte für TV und Breitband seit 01.07.2024 nicht mehr umlagefähig; Betriebsstrom und Glasfaserbereitstellungsentgelt bleiben es. | Laufende Entgelte sperren, Betriebsstrom und Glasfaserentgelt als eigene Positionen zulassen. | [189] |
| Vermietete Eigentumswohnung | Ohne Vereinbarung gilt der Schlüssel der Gemeinschaft; abgerechnet werden muss binnen zwölf Monaten auch ohne Beschluss über die Jahresabrechnung. | Brücke WEG zu Mieterabrechnung. | [246] [247] |
| Gewerbe | Die Ausschlussfrist gilt nicht; „sämtliche Betriebskosten“ erfasst die Kostenarten der BetrKV, weitere Positionen müssen konkret benannt sein. | Freie Kostenarten und Fristen je Vertrag. | [437] [438] |
| Stellplatzkosten | Betriebskosten, die für Stellplätze anfallen, dürfen nicht auf Wohnungsmieter ohne Stellplatz umgelegt werden (BGH, 13.12.2011). | Eigener Abrechnungskreis für Garagen und Stellplätze. | [37] |

### Wohnungseigentum

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Wirtschaftsplan, Jahresabrechnung, Vermögensbericht (§ 28 WEG) | Beschlossen werden Vorschüsse sowie Nachschüsse oder die Anpassung der Vorschüsse; der Vermögensbericht ist jedem Eigentümer bereitzustellen. | Beschlussvorlagen auf Vorschüsse und Abrechnungsspitze ausrichten. | [206] [217] |
| Jahresabrechnung | Reine Einnahmen-Ausgaben-Rechnung; Rücklage mit tatsächlichen und geschuldeten Zahlungen darstellen. | Zahlungsbasierte Sicht, Rücklage mit Soll und Ist. | [215] [213] |
| Konten | Inhaberin ist die Gemeinschaft; Treuhandkonten des Verwalters sind unzulässig. | Kontoinhaber je Konto führen. | [123] |
| Eigentümerwechsel | Es schuldet, wer bei Fälligkeit im Grundbuch steht. | Zuordnung nach Fälligkeit. | [204] [439] |
| Einberufung und Niederschrift (§ 24 WEG) | Einberufung in Textform, Frist soll mindestens drei Wochen betragen; Niederschrift unverzüglich mit Unterschriften. | Fristkontrolle, Unterschriften-Ablauf. | [223] |
| Beschluss-Sammlung (§ 24 Abs. 7 WEG) | Fortlaufend nummeriert, mit Vermerken zu Anfechtung und Aufhebung, unverzüglich zu führen. | Eigenes Register mit Status. | [223] |
| Hybride und virtuelle Versammlung (§ 23 WEG) | Online-Teilnahme per Mehrheitsbeschluss; rein virtuelle Versammlung mit mindestens drei Vierteln der abgegebenen Stimmen für höchstens drei Jahre ab Beschlussfassung; bei Beschluss vor dem 01.01.2028 bis einschließlich 2028 jährlich eine Präsenzversammlung, wenn nicht einstimmig verzichtet wird (§ 48 Abs. 6 WEG). | Gestattungsbeschlüsse mit Laufzeit. | [440] [229] |
| Umlaufbeschluss | Zustimmung aller in Textform; Mehrheit genügt nur nach vorherigem Beschluss für einen einzelnen Gegenstand. | Zwei Verfahrensarten. | [222] [231] |
| Stimmrecht und Vollmacht (§ 25 WEG) | Kopfprinzip, abweichend vereinbar; Vollmachten in Textform; jede Versammlung ist beschlussfähig. | Stimmprinzip je Gemeinschaft. | [228] [198] |
| Verwalter | Bestellung höchstens fünf Jahre (drei bei der ersten); Anspruch auf zertifizierten Verwalter seit 01.12.2023; Weiterbildung 20 Stunden in drei Jahren gilt für Verwalter fort. | Fristen und Nachweise. | [240] [243] |
| Vergleichsangebote | Keine starre Drei-Angebote-Regel (BGH, 27.03.2026); der Beschluss braucht aber eine ausreichende Tatsachengrundlage. | Preisspiegel als Option, nicht als Sperre. | [298] |

### Steuern, Buchführung und Zahlungsverkehr

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| E-Rechnung: Empfang | Seit 01.01.2025 müssen alle inländischen Unternehmer empfangen können, auch Vermieter mit steuerfreien Umsätzen und Eigentümergemeinschaften. Ein PDF per E-Mail ist keine E-Rechnung. | Empfang, Prüfung, Archiv des XML. | [114] [441] |
| E-Rechnung: Ausstellung | Pflicht ab 01.01.2027 bei mehr als 800.000 EUR Vorjahresumsatz, ab 01.01.2028 für alle. Ausgenommen: steuerfreie Vermietung, Rechnungen an Privatpersonen, Kleinbeträge bis 250 EUR, Kleinunternehmer. | Nur bei Umsatzsteueroption; Steuerung je Vertrag. | [117] [441] |
| Dauerrechnung | Bei umsatzsteuerpflichtiger Miete genügt eine E-Rechnung für den ersten Zeitraum mit dem Vertrag als Anhang; Neuausstellung bei Änderung der Angaben. | Dauerrechnung je Vertrag. | [116] |
| GoBD | Unveränderbarkeit, Nachvollziehbarkeit, Verfahrensdokumentation; Korrektur nur nachvollziehbar, etwa per Storno. Zertifikate binden die Finanzverwaltung nicht. | Festschreibung, Protokoll. | [125] [362] |
| Aufbewahrung | Buchungsbelege acht Jahre (seit 2025), Bücher und Abschlüsse zehn, Geschäftsbriefe sechs. | Fristen je Dokumentart. | [442] [285] |
| § 35a EStG | 20 % der begünstigten Aufwendungen (Arbeits-, Maschinen- und Fahrtkosten, kein Material), höchstens 4.000 EUR jährlich für haushaltsnahe Dienstleistungen und 1.200 EUR jährlich für Handwerkerleistungen; Rechnung und unbare Zahlung erforderlich; Nachweis über aufgeschlüsselte Abrechnung oder Bescheinigung. | Kennzeichen an der Rechnung, Ausweis je Person. | [443] [444] |
| Umsatzsteueroption (§ 9 UStG) | Nur bei Vermietung an Unternehmer mit vorsteuerunschädlicher Nutzung; Teiloption für abgrenzbare Flächen möglich. | Steuerpflicht je Einheit oder Vertrag. | [138] [445] |
| Umsatzsteuer auf Stellplätze | Stellplatzvermietung ist grundsätzlich umsatzsteuerpflichtig (§ 4 Nr. 12 Satz 2 UStG). Steuerfrei ist sie als Nebenleistung zur steuerfreien Wohnungsvermietung an denselben Mieter, auch bei getrenntem Vertrag (BFH, 10.12.2020). Kleinunternehmer bleiben befreit: Grenze 25.000 EUR im Vorjahr und 100.000 EUR im laufenden Jahr; steuerfreie Wohnungsmieten zählen nicht mit. | Steuerkennzeichen je Stellplatzvertrag; Umsatzgrenzen überwachen. | [446] [39] |
| Empfängerüberprüfung | Seit 09.10.2025 gleichen Banken Name und IBAN bei Überweisungen ab; Firmenkunden können bei Sammelaufträgen verzichten. | Ergebnisse anzeigen, Namen exakt pflegen. | [96] |
| Kontoabruf | PSD2-Zugriffe alle 180 Tage neu autorisieren; EBICS bleibt unbefristet. Das Format MT940 wird durch camt.053 abgelöst, der Termin ist je Bank verschieden. | Erneuerungsstatus je Konto, camt-Import. | [447] [448] |
| SEPA-Lastschrift | Vorabankündigung 14 Tage vor Fälligkeit, sofern nichts anderes vereinbart; Mandat verfällt nach 36 Monaten ohne Einzug. | Mandatsstatus, Ankündigung. | [93] [449] |

### Datenschutz und Plattform

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Auftragsverarbeitung | Vertrag nach Art. 28 DSGVO, sobald der Anbieter das System mit Zugriff auf personenbezogene Daten betreibt. | Vertrag digital abschließbar. | [356] [355] |
| Auskunft und Meldung | Auskunft binnen eines Monats; Datenschutzverletzungen möglichst binnen 72 Stunden melden. | Auskunftsexport, Meldeweg. | [257] [450] |
| Selbstauskunft und Löschung | Fragen nur, soweit für die jeweilige Phase erforderlich; keine feste Löschfrist, in der Praxis bis etwa sechs Monate nach Absage. | Phasenabhängiges Formular, Löschfristen. | [75] [358] |
| Barrierefreiheit | Das Barrierefreiheitsstärkungsgesetz gilt seit 28.06.2025 für Online-Dienste gegenüber Verbrauchern mit Vertragsabschluss; Kleinstunternehmen sind ausgenommen. Ob ein Mieterportal darunterfällt, ist eine Einzelfallfrage. | Portal nach WCAG 2.1 AA auslegen. | [451] [452] |
| KI-Verordnung | Transparenzpflichten nach Art. 50 gelten seit 02.08.2026. | Kennzeichnung von Chatbots und KI-Inhalten. | [350] [453] |
| EU Data Act | Wechselregeln für Cloud-Dienste seit 12.09.2025; ab 12.01.2027 keine Wechselentgelte. | Dokumentierter Export und Wechselverfahren. | [371] [372] |
| Verwalterwechsel | Der ausscheidende Verwalter muss alle Unterlagen herausgeben, auch elektronische Daten. | Übergabepaket je Objekt. | [373] |

### Technik und Betreiberpflichten

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Heizungsprüfung (§ 60b GModG) | Für wassergeführte Heizungen ohne Wärmepumpe in Gebäuden ab sechs Einheiten: vor dem 01.10.2009 eingebaute Anlagen bis 30.09.2027, jüngere innerhalb eines Jahres nach Ablauf von 15 Jahren. | Frist je Anlage ableiten. | [335] |
| Legionellen (§ 31 TrinkwV) | Großanlagen mit Duschen bei Vermietung mindestens alle drei Jahre untersuchen; Maßnahmenwert 100 KBE je 100 ml. Die Anzeige an das Gesundheitsamt erfolgt in erster Linie durch das Labor. | Termine, Befunde, Maßnahmenablauf. | [308] [454] |
| Aufzug | Hauptprüfung spätestens alle zwei Jahre, dazwischen Zwischenprüfung. | Termine je Anlage. | [309] |
| Rauchwarnmelder | Einbau durch den Eigentümer; Inspektion mindestens jährlich; Zuständigkeit für die Betriebsbereitschaft je Bundesland verschieden. | Zuständigkeit konfigurierbar. | [312] [455] |
| Feuerstättenschau | Zweimal in sieben Jahren; der Feuerstättenbescheid legt Fristen fest. | Termine aus dem Bescheid. | [336] [456] |
| Keine allgemeine Pflicht | Für Mietwohnungen gibt es keine gesetzliche Pflicht zur regelmäßigen Prüfung der Elektroanlage; für Feuerlöscher in reinen Wohngebäuden weder Vorhalte- noch Wartungspflicht nach Bundesrecht. | Im Pflichtenkatalog als Empfehlung kennzeichnen, nicht als Pflicht. | [457] [458] |
| Eichfristen | Sechs Jahre für Kalt-, Warmwasser- und Wärmezähler. | Erinnerung je Zähler. | [10] |
| Gewährleistung | Fünf Jahre ab Abnahme bei Bauwerken, vier Jahre nach VOB/B. | Fristende je Auftrag. | [320] |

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
| objego | Privatvermieter mit wenigen Einheiten | Nebenkostenabrechnung, Vorlagen, Suche; kostenlose Basisversion; kein Mieterportal, keine eigenen Ordner | Basis kostenlos; Verwaltung 7,95 EUR pro Monat; Nebenkosten 0,95 EUR je Einheit und Monat | [280] |
| immocloud | Privatvermieter und kleine Verwaltungen | Automatische Mietbuchung, Mieterportal mit Nachrichten (laut Drittquelle erst ab dem zweiten Tarif), Übergabe-App; Testsieger bei trusted.de | Staffel nach Einheiten, etwa 10 EUR pro Monat bis 5 Einheiten, etwa 16 bis 18 EUR bis 15 Einheiten | [459] |
| Vermieten+ (ImmoScout24) | Privatvermieter | Anbindung an ImmoScout24, Einrichtungsassistent; kein Mieterportal, kein DATEV | 9,90 EUR pro Monat plus 0,99 EUR je weitere Einheit | [146] |
| WISO Vermieter und Hausverwalter (Buhl) | Privatvermieter und kleine Verwaltungen | Nähe zur Steuererklärung, Heizkostenabrechnung, niedriger Einstiegspreis | ab 34,99 EUR pro Jahr (bis 5 Einheiten) | [460] |
| hellohousing | Privatvermieter | Stark bei der Nebenkostenabrechnung, Anbindung von Funkzählern; sonst Lücken | ab 4,50 EUR pro Monat | [461] |
| Wohnify | private und kleine gewerbliche Vermieter | Einstiegsprodukt mit Abrechnung und Mietvertragserstellung | ab etwa 8 EUR, nicht vom Anbieter veröffentlicht | [462] |
| Immoware24 | professionelle Miet-, WEG- und SEV-Verwaltung | Alles aus einer Cloud: Buchhaltung, WEG-Paket, Portal, EBICS, DATEV; Kritik an veraltetem Design | abhängig von Einheiten, Nutzern und Modulen | [407] |
| Impower | professionelle Verwaltungen | Automatisierte Buchhaltung, offene Schnittstellen, teilautomatisierte Migration | nicht öffentlich | [378] |
| SCALARA | WEG-, Miet- und SEV-Verwaltung | Buchhaltung mit integriertem Banking, Ticketsystem, unbegrenzte Nutzerzahl | ab 199 EUR laut einem Portal | [463] |
| Haufe PowerHaus und axera (Aareon) | kleine bis mittlere Verwaltungen | PowerHaus lokal mit DATEV-Export; axera als Cloud-System mit offener Schnittstelle | auf Anfrage | [464] |
| DOMUS | kleine bis große Verwaltungen | Buchhaltungsorientiert, eigenes Portal, KI-Assistent ab 2026 | auf Anfrage | [465] |
| Aareon (Wodis Yuneo, RELion) | Wohnungsunternehmen, große Verwaltungen | ERP mit Handwerkerportal und Partnerökosystem, KI-Assistenz für Posteingang und Rechnungen | auf Anfrage | [466] |
| Karthago (Aareon) | mittlere und große Verwaltungen | Modulares ERP mit doppelter Buchhaltung, E-Rechnungs-Import | auf Anfrage | [467] |
| Win-CASA | kleine und mittlere Verwaltungen | Lokal installiert, Kaufmodell, Portale als Module | Kauf ab 398 EUR | [468] |
| GFAD haussoft | Verwaltungen | Modular, lange am Markt; Support nur mit Wartungsvertrag | auf Anfrage | [469] |
| homevoice | professionelle Verwaltungen | Cloud ohne Modul-Baukasten, Datenübernahme und Schulung im Preis | 149 EUR Grundgebühr plus 1 EUR je Einheit und Monat | [85] |
| casavi | Verwaltungen und Wohnungsunternehmen | Kundenportal, Vorgangsmanagement, Dienstleisterplattform; Aufsatz auf bestehende Systeme | nicht öffentlich | [470] |
| facilioo | Verwaltungen mit Fokus Instandhaltung | Vorgänge, Beauftragungen, Ausschreibungen, Fristen | nicht öffentlich | [268] |
| etg24 | WEG- und Mietverwaltungen | Portal, Dokumente, Online-Versammlung und Umlaufbeschluss; kostenlose Basisversion | Basis kostenlos; sonst 0,18 bis 0,24 EUR je Einheit und Monat netto, Mindestgebühr auf Basis von 375 Einheiten | [234] |
| hausify | Verwaltungen und Vermieter | Reines Kommunikationsportal mit Ticketsystem, keine Abrechnung | ab 25 EUR pro Monat | [471] |
| Vulcavo | WEG-Verwaltungen | Spezialsoftware für Präsenz-, Hybrid- und Online-Versammlungen | nicht öffentlich | [224] |
| EverReal | Verwalter, Wohnungsunternehmen | Digitaler Vermietungsprozess mit Anbindung an ERP-Systeme | nicht öffentlich | [74] |
| Immomio | Wohnungsunternehmen, Verwalter | Vermietungsplattform mit digitalem Mietvertrag und Signatur | nicht öffentlich | [472] |
| wegportal24 | selbstverwaltete Gemeinschaften | Webbasierte Selbstverwaltung, Preis je Gemeinschaft | ab 39,95 EUR pro Monat je Gemeinschaft | [473] |
| Buildium (USA) | kleine bis mittlere Verwalter | Buchhaltung, Online-Mietzahlung, Portale; Kritik an Zusatzgebühren | ab 62 USD pro Monat | [474] |
| AppFolio (USA) | größere Portfolios | Komplettplattform mit KI-Assistent und Agenten | etwa 1,40 USD je Einheit und Monat mit Mindestgebühr | [347] |
| DoorLoop (USA) | kleine bis mittlere Vermieter | Komplettlösung mit KI-Agenten je Tarif | ab 2,50 USD je Einheit und Monat | [475] |
| Yardi (USA) | kleine bis sehr große Portfolios | Breeze für kleine, Voyager für große Bestände; KI-Agenten | ab 1 USD je Einheit und Monat mit Mindestgebühr | [348] |
| TenantCloud (USA) | selbstverwaltende Vermieter | Online-Zahlung, Wartungsanfragen, Mieterprüfung | ab 15 USD pro Monat | [476] |

### Preismodelle

- **Privatvermieter:** Staffel nach Einheiten oder Grundpreis plus Einheit, meist 5 bis 40 EUR pro Monat; Freemium oder 14 bis 45 Tage Test sind üblich.
- **Professionelle Verwalter:** Preis je Einheit und Monat mit Grund- oder Mindestgebühr, oft nur auf Anfrage; Zusatzmodule wie das Portal kosten häufig extra.
- **Desktop-Software:** teils Kauf oder Jahreslizenz.
- **USA:** 1 bis 5 USD je Einheit und Monat mit Mindestgebühren, die kleine Portfolios teuer machen.

### Was Nutzer loben und kritisieren

Die Bewertungsbasis ist bei deutschen Produkten dünn, oft nur wenige Bewertungen je Produkt [407]. Vergleichsportale arbeiten mit bezahlten Platzierungen [477].

**Lob**

- Einfache Bedienung, moderne Oberfläche und schneller Einstieg per Assistent [281] [53]
- Automatische Zuordnung der Mietzahlungen und automatischer Kontoabruf [274]
- Mieterportal mit Nachrichtenfunktion [274]
- Schnelle, einfache Nebenkostenabrechnung [478]
- Miete, WEG und Buchhaltung in einem System [407]
- Automatische Aufbereitung für die Anlage V [162]
- Digitale Versammlung: Ergebnis sofort, Protokoll direkt erzeugt [227]

**Kritik**

- Veraltetes, unübersichtliches Design und wenig Nutzerführung (im Test vor allem bei Immoware24) [407]
- Intransparente Preise, Aufpreis-Module und schwer vergleichbare Preismodelle [411]
- Support nur mit Wartungsvertrag oder gegen Aufpreis [479]
- Fehlende Funktionen bei Einsteigerprodukten: kein Mieterportal, keine eigenen Ordner, kein DATEV, kein Rechnungswesen [280] [480]
- Unflexible Kostenverteilung und nicht zugeordnete Summen in der Nebenkostenabrechnung [481] [53]
- Störungen der Bankanbindung und wiederkehrende TAN-Abfragen [482] [89]
- Aufwendige Datenmigration; nicht übernommene Altdaten müssen nachgetragen werden [409]
- Einsteigerlösungen stoßen bei wachsendem Bestand an Grenzen [368]

### Zahlen und Trends

- 82 % der Mieter kontaktieren die Verwaltung per Telefon, 66 % per Brief, 58 % per E-Mail, 1 % über App oder Portal (Bitkom, Januar 2026, 491 Befragte) [248]
- 46 % der Mieter sind dafür, Nebenkostenabrechnungen künftig nur noch digital bereitzustellen (Bitkom, Oktober 2026) [483]
- Die Schadensmeldung ist die meistgenutzte App-Funktion; die Bearbeitung dauert laut einer zitierten Studie 28 statt bis zu 94 Minuten [250]
- 70,3 % der Verwaltungen nennen Digitalisierung als wichtigste Priorität, 77,0 % wollen Prozesse automatisieren, 60,8 % die KI-Nutzung ausbauen; 62,1 % sehen sich überlastet (VDIV-Branchenbarometer 2026) [484] [485]
- Über 70 % der Verwaltungen berichten von Kapazitätsengpässen; die telefonische Erreichbarkeit bindet viel Arbeitszeit [345]
- Trends: KI-Posteingang und KI-Agenten, automatische Verbuchung, Open Banking, Plattform-Ökosysteme mit offenen Schnittstellen, ESG-Monitoring, digitale Eigentümerversammlung

---

## Ableitung: Kernumfang je Zielgruppe

Diese Schnitte sind eine Einschätzung aus der Recherche und der Lückenanalyse, keine Vorgabe. Sie nennen die Muss-Funktionen; mit „(Soll)“ gekennzeichnete Punkte sind marktüblich und sollten früh eingeplant werden.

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
- Der Anscheinsbeweis für den Zugang eines Einwurf-Einschreibens ist zwischen den Gerichten uneinheitlich [486] [487].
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
16. [Berliner Mieterverein Info 18: Zeitmietvertrag][16]
17. [heise: Vergleich Hausverwaltungssoftware][17]
18. [Berliner Mieterverein: Untermietverträge - diese 7 Punkte sollten Sie beachten][18]
19. [ImmoScout24: Kündigungsfrist möblierter Wohnraum][19]
20. [Berliner MieterGemeinschaft (MieterEcho): Untervermietung - was ist erlaubt][20]
21. [Berliner Mieterverein Info 8: Vermieter - Hauptmieter - Untermieter][21]
22. [Bundesgerichtshof, Urteil vom 12.10.2011, Az. VIII ZR 251/10][22]
23. [Haufe: Bundesgerichtshof zum Recht der Untervermietung (VIII ZR 88/22)][23]
24. [ImmoScout24: Wohnungsgeberbestätigung][24]
25. [ImmoScout24: Verteilerschlüssel Personenanzahl / Wohnfläche][25]
26. [Berliner MieterGemeinschaft: Untermietzuschlag][26]
27. [ImmoScout24: BGH-Urteil Untervermietung nach Auszug][27]
28. [LTO: BGH - Untervermietung mit Gewinn ist kein berechtigtes Interesse (VIII ZR 228/23)][28]
29. [Berliner Mieterverein: BGH-Rechtsprechung Untervermietung (VIII ZR 228/23)][29]
30. [Berliner MieterGemeinschaft: Kündigung wegen unerlaubter Untervermietung][30]
31. [ETL Rechtsanwälte: Untervermietung (unbefugt)][31]
32. [Gesetze im Internet: § 565 BGB Gewerbliche Weitervermietung][32]
33. [Berliner Mieterverein Info 110: Zwischenvermietung und Mieterschutz (§ 565 BGB)][33]
34. [ImmoScout24: Kündigungsfrist für den Stellplatz][34]
35. [Berliner Mieterverein: Garagenkündigung (BGH)][35]
36. [ERGO Rechtsportal: Der Garagenmietvertrag][36]
37. [www.anwalt24.de][37]
38. [UStAE Abschnitt 4.12.2 (steuerschroeder.de)][38]
39. [IHK: Kleinunternehmerregelung][39]
40. [Berliner Mieterverein: Stellplatz-Mieterhöhung (BGH)][40]
41. [LG München I, Endurteil v. 21.06.2023 – 14 S 11787/22][41]
42. [AG München, Pressemitteilung 10/2020 (Duplexschaden)][42]
43. [Haufe: Mietermodernisierung – E-Mobilität (§ 554 BGB)][43]
44. [v2charge: Wallbox in der Mietwohnung 2026][44]
45. [Finanztip: Staffelmiete][45]
46. [www.buzer.de][46]
47. [Destatis: Verbraucherpreisindizes – Umbasierung und Wertsicherungsklauseln][47]
48. [Gesetze im Internet: § 557b BGB][48]
49. [beck-aktuell: Mietrechtsreform im Bundestag (17.12.2026)][49]
50. [www.bundestag.de][50]
51. [Berliner Mieterverein Info 20: Mieterhöhungen nach § 558 BGB][51]
52. [www.gesetze-im-internet.de][52]
53. [trusted.de: Vermietet.de][53]
54. [Haufe: Mietspiegelreform – neues Mietspiegelrecht][54]
55. [Finanztip: Modernisierung der Mietwohnung][55]
56. [www.buzer.de][56]
57. [Berliner Mieterverein Info 169: Mietpreisbremse bei Wiedervermietung][57]
58. [LTO: Bundestag verlängert Mietpreisbremse bis 2029][58]
59. [Haufe: Mietkaution – Höhe, Fälligkeit und Zahlung][59]
60. [Berliner Mieterverein: Info 7 – Mietkaution und die Rechte des Mieters][60]
61. [Landeshauptstadt München: Infoblatt Ordentliche Kündigung][61]
62. [Aareon: Erweiterungsoption Wechselmanagement][62]
63. [ista: In 3 Schritten zum erfolgreichen Mieterwechsel][63]
64. [SoftGuide: NOVALIS Immobilienverwaltung mit CRM, DMS und Online-Portal][64]
65. [IHK Rheinhessen: Mietvertrag für gewerblich genutzte Räume][65]
66. [www.gesetze-im-internet.de][66]
67. [IHK Chemnitz: Pflichten für Vermieter nach dem Bundesmeldegesetz][67]
68. [Gesetze im Internet: § 19 BMG Mitwirkung des Wohnungsgebers][68]
69. [Deutscher Bundestag: Bundestag stimmt für Änderungen im Mietrecht (KW 51/2026)][69]
70. [Immoware24 Handbuch: Dashboard][70]
71. [SoftGuide: Funktion Leerstandsmanagement][71]
72. [Aareon: Leistungsbeschreibung Wohnungshelden (08/2025)][72]
73. [wordpress.org][73]
74. [OMR Reviews: EverReal][74]
75. [DSK: Orientierungshilfe Selbstauskünfte Mietinteressenten V2 – Anhang Musterfragebogen][75]
76. [IHK Halle: Datenschutzrechtliche Anforderungen an Mieterselbstauskünfte][76]
77. [ImmoScout24: SCHUFA-BonitätsCheck][77]
78. [EverReal Case Study MIAG][78]
79. [DocuSign Fallstudie: Immomio][79]
80. [Dr. Web: Mietvertrag und E-Signatur in der Hausverwaltung][80]
81. [Noerr: Elektronische Signaturen in der Immobilienwirtschaft][81]
82. [VDIV: Best Practice digitale Wohnungsübergabe][82]
83. [heise: immocloud im Test][83]
84. [Buhl: WISO Hausverwalter 365][84]
85. [Hausverwaltungssoftware Vergleich 2026 (Dr. Web)][85]
86. [Deutsches Mietrecht: Mietrückstände – so verrechnen Vermieter Zahlungen des Mieters][86]
87. [Haufe: Miete – Verzug][87]
88. [Immoware24: Wichtige Einstiegstipps][88]
89. [Banking Software Vergleich 2026 (Dr. Web)][89]
90. [Immoware24 Produktbroschüre][90]
91. [Stadt Gerlingen: Übernahme von Mietrückständen während des Bürgergeld-Bezugs][91]
92. [Buhl Vermieter-Web: Mietschuldenübernahme des Jobcenters][92]
93. [GoCardless: SEPA-Vorabankündigungen][93]
94. [Aareal / First Financial: Mietenmanagement][94]
95. [Immoware24: BAS (Bank Access Server) Informationen][95]
96. [IHK Schwarzwald-Baar-Heuberg: Empfängerprüfung bei Überweisungen][96]
97. [DATEV: Verification of Payee][97]
98. [Buildium: 6 must-have property management accounting tools][98]
99. [www.otto-schmidt.de][99]
100. [VDIV: Treuhandkonten direkt aus Ihrer Hausverwaltungssoftware (Advertorial)][100]
101. [Landager: Miete im Mieterportal bezahlen][101]
102. [HousingAnywhere: Online-Mietzahlung][102]
103. [Software24 (Win-CASA): Mahnen][103]
104. [Haufe: Hausgeldinkasso - Überblick][104]
105. [Deutsches Mietrecht: Mietrückstand – ab wann Zinsen?][105]
106. [www.gesetze-im-internet.de][106]
107. [Haus & Grund: Kündigung wegen Zahlungsverzugs – was ist die Schonfristzahlung?][107]
108. [Rent Manager: Complete Double-Entry Accounting System][108]
109. [LTO: Justizministerium plant große Reform im Mietrecht][109]
110. [www.haufe.de][110]
111. [Haufe: Hausgeld-Mahnwesen, Inkasso][111]
112. [Creditreform: Produktblatt Mahnwesen][112]
113. [ista: Abflussprinzip/Leistungsprinzip][113]
114. [IHK Dresden: Ab 2025 müssen alle Unternehmen E-Rechnungen empfangen][114]
115. [Haufe: E-Rechnung – was Vermieter wissen müssen][115]
116. [ETL: E-Rechnung bei Vermietung und Verpachtung – Option und Dauerrechnung][116]
117. [DIHK: E-Rechnung - 2027 endet für größere Betriebe die allgemeine Übergangsfrist][117]
118. [OMR: Rechnungsfreigabe im Mittelstand][118]
119. [VDIV: KI-Unterstützung beim Rechnungseingang][119]
120. [SoftGuide: Hausverwaltung – Hausverwaltungssoftware][120]
121. [Haufe: Jahresabrechnung – Grundsätze][121]
122. [Immoware24: Handbuch SEV in WEG-Objekten][122]
123. [VDIV: Hausgeld – Treuhandkonten des Verwalters sind verboten][123]
124. [Haufe: Konten im Wohnungseigentum][124]
125. [Lexware: GoBD][125]
126. [BMF-Schreiben GoBD vom 28.11.2019 (LfSt Bayern)][126]
127. [Immoware24: Update-Info Schnittstelle Buchungsexport (DATEV)][127]
128. [DATEV-Community: Hausverwaltungssoftware][128]
129. [SoftGuide: Funktion Darlehensverwaltung][129]
130. [CREM Solutions (iX-Haus): Hypothekenbuchhaltung][130]
131. [Haufe Akademie: Hausverwaltung (Budgetplanung)][131]
132. [Immoware24: Handbuch Abrechnung WEG-Verwaltung][132]
133. [Buhl: Ratgeber Anlage V][133]
134. [Lexware: Anlagenbuchhaltung][134]
135. [Buhl: WISO Hausverwalter 365][135]
136. [Haufe: Feststellungserklärung 2025, Anlage FE-V][136]
137. [Haus & Grund Frankfurt: Gewerbemietverträge][137]
138. [betriebs-berater.ruw.de][138]
139. [iww: Umsatzsteuerliche Brennpunkte bei der Vermietung von Grundstücken][139]
140. [Steuerschroeder: Umsatzschlüssel bei gemischt genutzten Gebäuden][140]
141. [Berliner Mieterverein: Info 117 – § 35a EStG im Mietrecht][141]
142. [Haufe: ABC-Führer Lohnsteuer - Wohnungseigentümergemeinschaft (§ 35a EStG)][142]
143. [Haufe: Zinsabschlagsteuer (WEG)][143]
144. [smartsteuer: Erhaltungsrücklage][144]
145. [Immoware24: Handbuch Dashboard][145]
146. [ImmoScout24: Vermieten+ (Einfach vermieten und verwalten)][146]
147. [AppFolio: Accounting and Reporting][147]
148. [crem solutions: iX-Haus Dynamische Tabellen][148]
149. [Lexware hausverwaltung Datenblatt 2024][149]
150. [Dr. Web: Betriebskostenabrechnung Software Vergleich 2026][150]
151. [BetrKV § 2 Aufstellung der Betriebskosten (Gesetze im Internet)][151]
152. [www.berliner-mieterverein.de][152]
153. [Haufe-Kommentar § 556 BGB: Sonstige Betriebskosten][153]
154. [bmgev.de][154]
155. [IWW: Heizkosten, Abrechnung nach Abflussprinzip unzulässig][155]
156. [BGB § 556a Abrechnungsmaßstab für Betriebskosten][156]
157. [Immoware24 Handbuch: Abrechnung Mietverwaltung][157]
158. [Haufe-Kommentar § 556 BGB: Vorwegabzug Grundsätze][158]
159. [www.haufe.de][159]
160. [immoportal: Nebenkostenabrechnung bei Mieterwechsel][160]
161. [www.immowelt.de][161]
162. [heise: objego im Test][162]
163. [Haufe: Umsatzsteuer in der Nebenkostenabrechnung bei Gewerbemiete][163]
164. [Haufe: BGH, Begriff Center-Management ist unklar][164]
165. [HeizkostenV Gesamttext][165]
166. [HeizkostenV § 6a Abrechnungs- und Verbrauchsinformationen][166]
167. [ista: Abrechnungsinformationen][167]
168. [Haufe: Unterjährige Verbrauchsinformation, Fristen für Verwalter][168]
169. [HeizkostenV § 9a Kostenverteilung in Sonderfällen][169]
170. [Haufe: Heizölverbuchung][170]
171. [vzbv Marktwächter: Checkliste Heizkostenabrechnungen][171]
172. [VDIV: Verbrauchserfassung bei zentralen Wärmepumpen ab Oktober 2025 Pflicht][172]
173. [ista: Heizkostenabrechnung Wärmepumpe][173]
174. [BMWK: Berechnung und Aufteilung der Kohlendioxidkosten][174]
175. [Haufe: CO2-Preis-Aufteilung, die einzelnen Stufen][175]
176. [CO2KostAufG § 6][176]
177. [www.buzer.de][177]
178. [Berliner MieterGemeinschaft: Formelle Anforderungen und Berichtigung nach Fristablauf][178]
179. [Haufe: Betriebskostenabrechnung, die häufigsten Fallen][179]
180. [KI-Syndikat: Use Case Nebenkostenabrechnung][180]
181. [BGB § 560 Veränderungen von Betriebskosten][181]
182. [www.immowelt.de][182]
183. [IWW: Korrektur der Abrechnung auch nach Fristablauf möglich][183]
184. [Haufe-Kommentar § 556 BGB: Berichtigung von Abrechnungen][184]
185. [IWW: Zugang von Abrechnungen dokumentieren][185]
186. [www.gesetze-im-internet.de][186]
187. [Berliner Mieterverein: Digitale Belege für Betriebskosten][187]
188. [Osborne Clarke: Wandel von Betriebskostenbelegen von Papier zu digital][188]
189. [Bundesnetzagentur: Ende des Nebenkostenprivilegs][189]
190. [www.bundesregierung.de][190]
191. [IWW: Grundsteuer bei Mischnutzung, kein Vorwegabzug][191]
192. [rewis.io][192]
193. [EnWG § 42b Gemeinschaftliche Gebäudeversorgung][193]
194. [Solarserver: Solarize integriert Mieterstrom als Nebenbuch][194]
195. [ADAC: Wallbox im Mehrfamilienhaus][195]
196. [Mennekes: Flyer Förderprogramm Mehrparteienhaus][196]
197. [§ 16 Abs. 2 WEG (dejure.org)][197]
198. [www.gesetze-im-internet.de][198]
199. [SoftGuide-Ausschreibung: Immobilienunternehmen sucht Hausverwaltungssoftware (WEG, MV, SEV)][199]
200. [VDIV: Kostenverteilung praxisnah geregelt - Neufassung des § 16 Abs. 2 WEG][200]
201. [Haufe: Kostenverteilung (WEG)][201]
202. [Haufe: Jahresabrechnung für Gesamt-WEG ist auch bei Untergemeinschaften zwingend][202]
203. [vdiv.de][203]
204. [VDIV: Die Fälligkeitstheorie bei unterjährigem Eigentümerwechsel][204]
205. [VDIV: 10 Tipps zum Umgang mit Eigentümerwechseln][205]
206. [§ 28 WEG (gesetze-im-internet.de)][206]
207. [Haufe: Wirtschaftsplan - Grundsätze][207]
208. [content.immoware24.de][208]
209. [Software24 (Win-CASA): SEV-Modul][209]
210. [Haufe: Sonderumlage - Grundsätze][210]
211. [Haufe: Anteile an Sonderumlage müssen (nur) bestimmbar sein][211]
212. [Haufe: Jahresabrechnung - Zuführungen zur Rücklage][212]
213. [BGH, Urteil vom 04.12.2009, V ZR 44/09 (anwalt24.de)][213]
214. [www.gesetze-im-internet.de][214]
215. [BGH V ZR 271/12 (rewis)][215]
216. [BGH, Urteil vom 20.09.2024, V ZR 195/23 (rewis.io)][216]
217. [www.haufe.de][217]
218. [VDIV: 11 Tipps rund um den neuen Vermögensbericht][218]
219. [Haufe: WEG-Heizkostenabrechnung zwingend nach Verbrauch][219]
220. [rewis.io][220]
221. [§ 21 WEG - Nutzungen und Kosten bei baulichen Veränderungen (gesetze-im-internet.de)][221]
222. [www.gesetze-im-internet.de][222]
223. [§ 24 WEG - Einberufung, Vorsitz, Niederschrift (gesetze-im-internet.de)][223]
224. [VDIV-Partnerübersicht: Vulcavo][224]
225. [vdiv.de][225]
226. [VDIV: Umgang mit fehlenden oder fehlerhaften Textform-Stimmrechtsvollmachten][226]
227. [VDIV: Keine Panik! (Anbieterübersicht digitale Eigentümerversammlung)][227]
228. [§ 25 WEG - Beschlussfassung (gesetze-im-internet.de)][228]
229. [VDIV: 1a! - die virtuelle Versammlung ist da][229]
230. [casavi: Hybrid Owners Meeting][230]
231. [VDIV: Der Umlaufbeschluss - die gesetzlich geregelte neue Form][231]
232. [Pantaenius/Fritsch: Virtuelle Eigentümerversammlungen (PDF)][232]
233. [Immoware24 Handbuch: Beschlusssammlung][233]
234. [SoftGuide: etg24][234]
235. [Haufe: Balkonkraftwerke, das gilt für WEG und Vermieter][235]
236. [VDIV: Balkonkraftwerke, was gilt][236]
237. [VDIV: Das Ende der analogen Belegprüfung][237]
238. [§ 29 WEG - Verwaltungsbeirat (gesetze-im-internet.de)][238]
239. [§ 26 WEG - Bestellung und Abberufung des Verwalters (gesetze-im-internet.de)][239]
240. [www.buzer.de][240]
241. [VDIV: Leistung hat ihren Preis (Verwaltervergütung)][241]
242. [Immoware24 Handbuch: Verwalterhonorarabrechnung][242]
243. [IHK Osnabrück: Der zertifizierte Verwalter im Wohnungseigentumsgesetz][243]
244. [IHK Hannover: Weiterbildungspflicht für Immobilienmakler/Verwalter][244]
245. [immoware24.de][245]
246. [Haufe: WEG-Jahresabrechnung und Betriebskostenabrechnung bei vermieteter Wohnung][246]
247. [BGH, Urteil vom 25.01.2017, VIII ZR 249/15 (rewis.io)][247]
248. [Bitkom: Anruf statt App - Kontakt zur Hausverwaltung bleibt analog (23.01.2026)][248]
249. [SoftGuide: Funktion Mieterportal][249]
250. [Vodafone Immobilienwirtschaft: Digitale Mieterkommunikation][250]
251. [App Store: Meine WBG Fürth][251]
252. [Buildium: Using a tenant portal app for easier rent payments and maintenance][252]
253. [App Store: MEAG Mieterportal][253]
254. [SoftGuide: Funktion Eigentümerportal][254]
255. [miet-check: Zählerstand-Manager][255]
256. [Aareon Sustain MeterCollect Factsheet][256]
257. [ista: Datenschutz in der Hausverwaltung][257]
258. [Dr. Datenschutz: Die Hausverwaltung einer WEG und der Datenschutz][258]
259. [VDIV-Magazin 3/2025: Digitale Barrieren müssen fallen][259]
260. [CMS: Barrierefreiheitsstärkungsgesetz - Rechtssicherheit für Unternehmen][260]
261. [App Store: Immosolution (Sprachangaben)][261]
262. [Famulor: KI-Telefonassistent für Hausverwaltungen 2026 - Leitfaden][262]
263. [SoftGuide: SMARTBRIX][263]
264. [Immoware24 Handbuch: Ticketsystem][264]
265. [VDIV-Magazin: Vereinfachte Vorgänge - Workflow-Optimierung durch Ticketsysteme][265]
266. [SoftGuide: Hausverwalter.ai][266]
267. [casavi: Workflow-Beispiele Übersicht (PDF)][267]
268. [VDIV Partnerübersicht: facilioo][268]
269. [casavi: Features][269]
270. [KI-Syndikat: Use Case Handwerker-Beauftragung][270]
271. [Dr. Datenschutz: DSGVO-Problem bei der Weitergabe von Mieterdaten an Handwerker][271]
272. [casavi: Call recognition via telephone connection (CTI)][272]
273. [CREM Solutions (iX-Haus): CTI-Telefonanbindung][273]
274. [immocloud Test (trusted.de)][274]
275. [casavi: Efficient customer communication][275]
276. [WBS Legal: WhatsApp Business und Datenschutz][276]
277. [App Store: HausBuddy][277]
278. [Allthings Case Study Weber Verwaltungen][278]
279. [yagemi: Dokumentenmanagement (DMS) – digitale Ablage][279]
280. [ki-syndikat: objego][280]
281. [trusted.de: objego Test][281]
282. [Immoware24 Handbuch: Mastervorlagen][282]
283. [ImmoScout24: Mietschuldenfreiheitsbescheinigung][283]
284. [Haus & Grund: Mietschuldenfreiheitsbescheinigung][284]
285. [WHK Controlling: GoBD und Aufbewahrungsfristen][285]
286. [Haufe: Verwaltungsunterlagen - Aufbewahrungsfristen (WEG)][286]
287. [casavi: Hybrid letter dispatch][287]
288. [VDIV: Urteil - Einladung an die veraltete E-Mail-Adresse][288]
289. [ERGO Rechtsportal: Nebenkostenabrechnung Frist][289]
290. [Berliner Mieterverein: BGH zum Einwurf-Einschreiben][290]
291. [Immoware24 Handbuch: Postausgang (E-POST-Schnittstelle)][291]
292. [Deutsche Post: E-POSTBUSINESS API für Softwarelösungen][292]
293. [skill-sprinters: KI in der Immobilien- und Hausverwaltung][293]
294. [Dr. Web: BetreiberCockpit (Prüffristen)][294]
295. [connect professional: Aareon Hausverwaltung plus 2026 - Funktionstabelle (PDF)][295]
296. [homeandsmart: casavi - moderne und vernetzte Immobilienverwaltung][296]
297. [Aareon: Leistungsbeschreibung Mareon für Wohnungsunternehmen 02.2026 (PDF)][297]
298. [LTO: BGH zu Erhaltungsmaßnahmen - WEG muss keine Vergleichsangebote einholen][298]
299. [Aareon: Leistungsbeschreibung Rechnungsportal 04/2026 (PDF)][299]
300. [IHK Düsseldorf: Die E-Rechnung - Übergangsfristen][300]
301. [Plentific und facilioo: strategische Partnerschaft][301]
302. [Plentific: Rahmenverträge][302]
303. [HITS Wartungsplaner (pfitconsult)][303]
304. [Aareon: Vortrag Wartungsverträge (PDF)][304]
305. [Aareon: Mobile Verkehrssicherung (PDF)][305]
306. [Plentific: Whitepaper Verkehrssicherheit 2023 (PDF)][306]
307. [Bundesgesundheitsministerium: Trinkwasserverordnung und Legionellen][307]
308. [Stadt Bielefeld: Legionellen - Anzeige- und Untersuchungspflichten (PDF)][308]
309. [TÜV SÜD: Betriebssicherheitsverordnung Aufzug][309]
310. [Haufe: Verkehrssicherung im Wohnungseigentum - Aufzüge][310]
311. [ista: Wie oft muss ich den Rauchwarnmelder prüfen?][311]
312. [www.din.de][312]
313. [Aareon: Infoblatt Mobile Verkehrssicherung (PDF)][313]
314. [Aareon: Referenzkundenbericht Mobile Verkehrssicherung (LEG, PDF)][314]
315. [VDIV: Praxistest (mobile Übergabe-Apps)][315]
316. [App Store: ImmoCheck App][316]
317. [VDIV: Remote-Immobilienverwaltung - Effizienz plus Transparenz][317]
318. [SIB Sachsen: Technisches Anlagenbuch (PDF)][318]
319. [App Store: MyBuilding24][319]
320. [Haufe: Privates Baurecht - unterschiedliche Mängelfristen][320]
321. [Re-Leased: Top Property Management Platforms for Maintenance Operations 2026][321]
322. [Haufe: Erhaltungsplanung (ZertVerwV)][322]
323. [bau.de: Wartung im Wohnungseigentum, WEG 2026][323]
324. [Plentific: Aareon-Yuneo-Integration und Instandhaltung][324]
325. [VDIV-Magazin: 10 Tipps zur Beantragung von Fördermitteln für WEG][325]
326. [Haufe: Fördermitteleinsatz, Beantragung von Fördermitteln][326]
327. [SoftGuide: Funktion Schadensmanagement][327]
328. [konii: Effiziente Schadenregulierung setzt beim ERP-System an (Advertorial)][328]
329. [Vodafone Immobilienwirtschaft: Digitale Schließanlage][329]
330. [Baulinks: Resivo von Dormakaba, Zutrittsverwaltung für Immobilienverwaltungen][330]
331. [Haus & Grund: Infoblatt W15 GModG Energieausweis (PDF)][331]
332. [Haus & Grund: GModG – Pflichtangaben in Immobilienanzeigen][332]
333. [HeizkostenV § 5 Ausstattung zur Verbrauchserfassung][333]
334. [Rödl: Heizkostenverteiler-Austausch, Frist 2026][334]
335. [buzer.de: § 60b GModG][335]
336. [www.gesetze-im-internet.de][336]
337. [ista: ESG-Manager][337]
338. [Vermieter-Ratgeber (IVV 10/2024): KlimaPfadfinder (PDF)][338]
339. [baulinks: Digitaler Heizungskeller - optimierter Heizungsbetrieb durch KI][339]
340. [Telekom: Smart Building bei Stadtsiedlung Heilbronn][340]
341. [VDIV aktuell: Viel ungenutztes Potenzial - WEG-Buchhaltung, Rechnungserfassung und Zahlungsverkehr][341]
342. [Impower Blog: Rechnungsverarbeitung (Praxisbeispiel)][342]
343. [ImmoScout24: Mieterkommunikation mit KI][343]
344. [konii: KI gezielt einsetzen, damit Prozesse einfacher werden (Aareon)][344]
345. [VDIV-Magazin: KI-Anruf-Service][345]
346. [fonio.ai: KI-Telefonassistent für die Hausverwaltung][346]
347. [AppFolio Newsroom: AI Agents (Realm-X Performers)][347]
348. [Yardi: Virtuoso AI Agents (11.09.2025)][348]
349. [Haufe: EU AI Act - neue Transparenzpflicht ab August 2026][349]
350. [www.ihk.de][350]
351. [ImmoGenio: Multi-Faktor-Authentifizierung (TOTP/2FA) in der Hausverwaltung][351]
352. [www.microsoft.com][352]
353. [haussoft Test (trusted.de)][353]
354. [www.ninjaone.com][354]
355. [WKO: DSGVO - Pflichten des Auftragsverarbeiters][355]
356. [Haus & Grund: Was ist ein Auftragsverarbeitungsvertrag][356]
357. [Haufe: Löschung der Interessentendaten][357]
358. [VDIV: Weniger ist mehr (Löschfristen)][358]
359. [www.rentvine.com][359]
360. [Buchhaltungssoftware für Immobilienverwaltung Vergleich 2026 (Dr. Web)][360]
361. [www.getapp.com][361]
362. [IHK-Handout GoBD-Webinar vom 19.09.2025][362]
363. [Lexware Hilfe: Wie prüft der Betriebsprüfer (Z1/Z2/Z3)][363]
364. [datenbank.nwb.de][364]
365. [www.ihk-muenchen.de][365]
366. [SoftGuide: Cloud, On-Premises oder hybride Lösung][366]
367. [enloc: EN.Tab mobile Wohnungsübergabe][367]
368. [trusted.de: Hausverwaltungssoftware im Test][368]
369. [CREM Solutions: Stammdatenimport (iX-Haus)][369]
370. [Impower: ERP-Wechsel leicht gemacht][370]
371. [Bundesnetzagentur: Datenverarbeitungsdienste und Anbieterwechsel (Data Act)][371]
372. [IT-Recht Kanzlei: SaaS-Anbieterwechsel, Wechselentgelte ab 2027][372]
373. [VDIV: Wenn die Verwaltung wechselt][373]
374. [www.haufe.de][374]
375. [Immoware24 Handbuch: Liegenschaften (ARGE-DTA-Versionen)][375]
376. [ista Developer Portal][376]
377. [CREM Solutions: iX-Haus Heizkosten plus][377]
378. [VDIV Partnerübersicht: Impower][378]
379. [immowelt: Mietrechtsreform 2026, Möblierungszuschlag][379]
380. [ImmoScout24: Mietvertrag für möblierte Wohnung][380]
381. [captain.legal: Möblierungszuschlag für möbliertes WG-Zimmer][381]
382. [miet-check: WG vermieten, Mietvertrag für Vermieter][382]
383. [Stiftung Warentest: WG-Mietvertrag, drei Varianten][383]
384. [ImmoScout24: WG vermieten][384]
385. [Fairwalter: Datenblatt][385]
386. [immowelt: Mietrechtsreform 2026, Änderungen für Vermieter][386]
387. [dejure.org][387]
388. [SoftGuide-Ausschreibung: Fachhochschule sucht Software zur Verwaltung von Unterkünften][388]
389. [GetApp: Livinsoft][389]
390. [Smoobu: Channel Manager für Ferienwohnungen][390]
391. [Lodgify: Channel-Manager-Software im Vergleich][391]
392. [hackceleration: Ferienhaus-Software Vergleich 2026][392]
393. [Bundesnetzagentur: Kurzzeitvermietungs-Verordnung][393]
394. [EUR-Lex: Verordnung (EU) 2024/1028][394]
395. [Wohnungsbindungsgesetz (WoBindG)][395]
396. [Stadt München: Ablauf der Mietpreis- und Belegungsbindung][396]
397. [Zweite Berechnungsverordnung (II. BV)][397]
398. [WoBindG § 8a][398]
399. [crem solutions: iX-Haus Mitgliederverwaltung][399]
400. [Aareon: Factsheet Mitgliederwesen][400]
401. [ÖVI: Mietzins und Betriebskosten (MRG)][401]
402. [RIS Österreich: § 21 MRG][402]
403. [law.ch: Mietzinserhöhung, Formular- und Begründungspflicht][403]
404. [Beobachter: Ein fehlendes Detail macht die Anfangsmiete ungültig][404]
405. [VDIV-Verwalter-Monitor: ERP-Software, Zufriedenheit und Wechselbereitschaft][405]
406. [VDIV-Magazin: Der ERP-Markt im Wandel][406]
407. [trusted.de: Immoware24 Test][407]
408. [VDIV aktuell: Schritt für Schritt zur neuen Software][408]
409. [VDIV aktuell: VDIV Verwalter-Monitor][409]
410. [softwareabc24: Wie viel kostet eine Hausverwaltungssoftware?][410]
411. [softwareabc24: Wie viel kostet eine Vermieter Software?][411]
412. [OMR Reviews: immocloud][412]
413. [drweb: CRM für Hausverwaltungen][413]
414. [Deutscher Mieterbund: Bundestag beschliesst Reformpaket für mehr Mieterschutz][414]
415. [www.gleisslutz.com][415]
416. [www.haufe.de][416]
417. [VDIV: Energieausweise ab 2027 digital und deutlich umfangreicher][417]
418. [www.gmodg.bund.de][418]
419. [Haufe: CO2-Kosten - Vermieter zahlen deutlich mehr][419]
420. [TKG § 72 Glasfaserbereitstellungsentgelt][420]
421. [Bundestag hib 692/2026: CO2-Preis 2027][421]
422. [beck-aktuell: Bericht der Expertengruppe Mietrecht (14.12.2026)][422]
423. [CMS: Mietrechtsreform 2026 - was der Bundestag beschlossen hat][423]
424. [www.gesetze-im-internet.de][424]
425. [Berliner MieterGemeinschaft: Kaution][425]
426. [Gesetze im Internet: § 557a BGB][426]
427. [www.bundestag.de][427]
428. [Haufe: Mietpreisbremse läuft weiter bis Ende Dezember 2029][428]
429. [Haufe: Kündigung - Form und Inhalt][429]
430. [immowelt: Untervermietung - Vertrag][430]
431. [www.buzer.de][431]
432. [Rechtliche Einheit von Stellplatz und Wohnraummietvertrag nicht isoliert kündbar][432]
433. [www.buzer.de][433]
434. [HeizkostenV § 12 Kürzungsrecht, Übergangsregelungen][434]
435. [Berliner Mieterverein Info 186: Kürzungsrechte bei der Heizkostenabrechnung][435]
436. [www.haufe.de][436]
437. [vdiv.de][437]
438. [Haufe: Keine Ausschlussfrist bei Gewerberaum][438]
439. [www.haufe.de][439]
440. [lexetius.com][440]
441. [www.etl.de][441]
442. [www.gesetze-im-internet.de][442]
443. [www.steuerschroeder.de][443]
444. [Steuertipps: Als Mieter haushaltsnahe Dienstleistungen absetzen][444]
445. [IWW: Flächenbezogener Verzicht auf die Steuerfreiheit (§ 9 UStG)][445]
446. [Bundesfinanzhof, Urteil vom 10.12.2020, Az. V R 41/19][446]
447. [www.eba.europa.eu][447]
448. [Commerzbank: Umstellung von MT-Formaten auf camt-Formate in EBICS][448]
449. [GoCardless: Wann wird ein SEPA-Mandat ungültig?][449]
450. [IHK Schwerin: Melde- und Benachrichtigungspflichten (Art. 33 DSGVO)][450]
451. [IHK Köln: Barrierefreiheit von Dienstleistungen und Produkten][451]
452. [IHK Bremen: BFSG - Pflichten für Unternehmen][452]
453. [Heuking: KI-Omnibus 2026 - Trilog-Einigung zur Änderung des AI Act][453]
454. [www.gesetze-im-internet.de][454]
455. [Berliner Mieterverein: 20 Fragen und Antworten zu Rauchwarnmeldern][455]
456. [co2online: Feuerstättenschau][456]
457. [ohne-makler.net: E-Check-Pflicht][457]
458. [www.ista.com][458]
459. [immocloud Tool-Profil (KI-Syndikat)][459]
460. [Buhl: WISO Vermieter 365][460]
461. [SoftGuide: hellohousing][461]
462. [softwareabc24: Wohnify][462]
463. [softwareabc24: SCALARA][463]
464. [Aareon: Leistungsbeschreibung PowerHaus (05/2026)][464]
465. [DOMUS Produktbroschüre 2026][465]
466. [konii: Aareon NEXT 2026 - KI wird zum digitalen Teamplayer][466]
467. [Aareon: Leistungsbeschreibung KARTHAGO (05/2026)][467]
468. [Capterra: Win-CASA][468]
469. [KI-Syndikat: GFAD (haussoft, immo4u)][469]
470. [casavi Pressemitteilung Rebranding 2026][470]
471. [Capterra: hausify][471]
472. [Docusign: Kundenspotlight Immomio][472]
473. [omr.com][473]
474. [Buildium: Buildium vs AppFolio][474]
475. [Dupple: Best Property Management Software in 2026][475]
476. [Capterra: TenantCloud][476]
477. [WEG-Verwalter-Software: die 7 besten Programme 2026 (Hackceleration)][477]
478. [Capterra: hellohousing][478]
479. [trusted.de: DOMUS Test][479]
480. [trusted.de: Beste Immobilienverwaltung Software][480]
481. [trusted.de: objego Nutzerbewertung][481]
482. [Vermietet.de Bewertungen (ErfahrungenScout)][482]
483. [Bitkom: Jeder Fünfte fragt bei der Nebenkostenabrechnung die KI][483]
484. [VDIV: Branchenbarometer 2026 - Digitalisierung steigt auf der Prioritätenliste][484]
485. [VDIV Presse: Branchenbarometer 2026 - Immobilienverwaltungen zunehmend überlastet][485]
486. [www.beck-aktuell.de][486]
487. [Jura Online: BAG verneint Anscheinsbeweis beim Einwurf-Einschreiben (06.08.2026)][487]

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
[16]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-18-zeitmietvertrag-das-mietverhaeltnis-auf-bestimmte-zeit.htm>
[17]: <https://www.heise.de/download/specials/Hausverwaltungssoftware-im-Vergleich-7151831>
[18]: <https://www.berliner-mieterverein.de/aktuelles/newsletter/untermietvertraege-diese-7-punkte-sollten-sie-beachten.htm>
[19]: <https://www.immobilienscout24.de/wissen/vermieten/kuendigungsfrist-moeblierter-wohnraum.html>
[20]: <https://bmgev.de/mieterecho/artikel/untervermietung--was-ist-erlaubt>
[21]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-8-untermiete-und-untervermietung-hauptmieter-und-untermieter.htm>
[22]: <https://rewis.io/urteile/urteil/u0a-12-10-2011-viii-zr-25110/>
[23]: <https://www.haufe.de/recht/weitere-rechtsgebiete/miet-immobilienrecht/bgh-urteil-zur-untervermietung_214_615734.html>
[24]: <https://www.immobilienscout24.de/wissen/vermieten/wohnungsgeberbestaetigung.html>
[25]: <https://www.immobilienscout24.de/wissen/vermieten/verteilerschluessel-personenanzahl-wohnflaeche.html>
[26]: <https://bmgev.de/mietrecht/tipps/untermietzuschlag>
[27]: <https://www.immobilienscout24.de/wissen/vermieten/news-bgh-urteil-untervermietung-nach-auszug.html>
[28]: <https://www.lto.de/recht/nachrichten/n/viiizr22823-bgh-untervermietung-gewinn-mietrecht-berechtigtes-interesse>
[29]: <https://www.berliner-mieterverein.de/recht/bgh/untervermietung-15/>
[30]: <https://bmgev.de/mietrecht/urteile/kuendigung-wegen-unerlaubter-untervermietung>
[31]: <https://www.etl-rechtsanwaelte.de/stichworte/kuendigungsgruende-mietwohnung/untervermietung-unbefugt>
[32]: <https://www.gesetze-im-internet.de/bgb/__565.html>
[33]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-110-zwischenvermietung-und-mieterschutz-%C2%A7565-bgb.htm>
[34]: <https://www.immobilienscout24.de/wissen/vermieten/kuendigungsfrist-stellplatz.html>
[35]: <https://www.berliner-mieterverein.de/recht/bgh/garagenkuendigung.htm>
[36]: <https://www.ergo.de/de/rechtsportal/mietrecht/ein-haus-fuers-auto-der-garagenmietvertrag>
[37]: <https://www.anwalt24.de/urteile/bgh/2011-12-13/viii-zr-286_10>
[38]: <https://www.steuerschroeder.de/steuergesetze/ustae/4.12.2>
[39]: <https://www.ihk.de/sbh/unternehmer/recht-steuern/steuern/kleinunternehmerregelung-5678528>
[40]: <https://www.berliner-mieterverein.de/recht/bgh/stellplatz-mieterhoehung.htm>
[41]: <https://www.gesetze-bayern.de/Content/Rtf/Y-300-Z-BECKRS-B-2023-N-31501?all=False>
[42]: <https://www.justiz.bayern.de/gerichte-und-behoerden/amtsgerichte/muenchen/presse/2020/10.php>
[43]: <https://www.haufe.de/id/beitrag/mietermodernisierung-22-e-mobilitaet-HI16777458.html>
[44]: <https://v2charge.com/de/wallbox-mietwohnung/>
[45]: <https://www.finanztip.de/staffelmiete/>
[46]: <https://www.buzer.de/gesetz/6597/b17876.htm>
[47]: <https://www.destatis.de/DE/Themen/Wirtschaft/Preise/Verbraucherpreisindex/Methoden/Erlaeuterungen/informationen-zur-wertsicherungsklauseln.html>
[48]: <https://www.gesetze-im-internet.de/bgb/__557b.html>
[49]: <https://www.beck-aktuell.de/heute-im-recht/rechtspolitik-gesetzgebung/mietrechtsreform-bundestag-mietpreisbremse-mieterschuttz-2026-12-17>
[50]: <https://www.bundestag.de/presse/hib/kurzmeldungen-1245644>
[51]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-20-mieterhoehungen-nach-%C2%A7558-bgb-berliner-mietspiegel-jahressperrfrist-vergleichsmiete-kappungsgrenze-zustimmungserfordernis/>
[52]: <https://www.gesetze-im-internet.de/bgb/__558.html>
[53]: <https://trusted.de/vermietet-de>
[54]: <https://www.haufe.de/immobilien/wirtschaft-politik/mietspiegel-reform-immobilienbranche-gegen-ausweitung_84342_484664.html>
[55]: <https://www.finanztip.de/mietwohnung-modernisierung>
[56]: <https://www.buzer.de/559e_BGB.htm>
[57]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-169-die-mietpreisbremse-bei-wiedervermietung.htm>
[58]: <https://www.lto.de/recht/nachrichten/n/bundestag-verlaengert-mietpreisbremse-bis-2029>
[59]: <https://www.haufe.de/immobilien/verwaltung/mietkaution/hoehe-faelligkeit-und-zahlung_258_159838.html>
[60]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-7-mietkaution-und-die-rechte-des-mieters.htm>
[61]: <https://stadt.muenchen.de/dam/Home/Stadtverwaltung/Sozialreferat/wohnungsamt/Mietberatung/LHM-Infoblatt-Ordentliche-Kuendigung.pdf>
[62]: <https://www.aareon.de/sixcms/media.php/23/Erweiterungsoption%20Wechselmanagement.pdf>
[63]: <https://www.ista.com/de/blog/vermieten-verwalten/in-3-schritten-zum-erfolgreichen-mieterwechsel/>
[64]: <https://www.softguide.de/programm/novalis-haus-und-mietverwaltungsprogramm>
[65]: <https://www.ihk.de/rheinhessen/rechtundsteuern/gewerberecht/gewerberaummietvertrag-1449730>
[66]: <https://www.gesetze-im-internet.de/prkg/__3.html>
[67]: <https://www.ihk.de/chemnitz/recht-und-steuern/rechtsinformationen/gewerberecht/nach-branchen/immobilenwirtschaft/pflichten-vermieter-2994118>
[68]: <https://www.gesetze-im-internet.de/bmg/__19.html>
[69]: <https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-mietrecht-1245302>
[70]: <https://content.immoware24.de/content/manual/4_Dashboard.pdf>
[71]: <https://www.softguide.de/funktion/leerstandsmanagement>
[72]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/Final_073_Leistungsbeschreibung_Wohnungshelden_202508.pdf>
[73]: <https://wordpress.org/plugins/bsdimmo/>
[74]: <https://omr.com/en/reviews/product/everreal>
[75]: <https://www.datenschutzkonferenz-online.de/media/oh/OH_Einholung_von_Selbstauskuenften_Mietinteressenten_V2_Anhang.pdf>
[76]: <https://www.ihk.de/halle/recht/datenschutz/anforderungen-an-mieterselbstauskuenfte-7006304>
[77]: <https://www.immobilienscout24.de/wissen/mieten/bonitaetsauskunft.html>
[78]: <https://uploads-ssl.webflow.com/5f3639fc341cd56ce35e1043/61925e8f6b1636674f40b6b1_CaseStudy_MIAG.pdf>
[79]: <https://www.docusign.com/de-de/fallstudien/prozessoptimierung-durch-digitale-vermietung-und-docusign-esignature-bei-immomio>
[80]: <https://www.drweb.de/mietvertrag-e-signatur-hausverwaltung-acrobat-soda/>
[81]: <https://www.noerr.com/de/insights/elektronische-signaturen-in-der-immobilienwirtschaft---vertraege-rechtssicher-digital-unterzeichnen>
[82]: <https://vdiv.de/publikationen/magazine/detail/hier-greift-eins-ins-andere-best-practice-digitale-wohnungsuebergabe>
[83]: <https://www.heise.de/download/specials/immocloud-im-Test-Immobilienverwaltung-fuer-Vermieter-und-Hausverwalter-11226206>
[84]: <https://www.buhl.de/software/wiso-hausverwalter-365/>
[85]: <https://www.drweb.de/hausverwaltungssoftware-vergleich/>
[86]: <https://deutschesmietrecht.de/betriebskosten/724-mietrueckstaende-zahlungen-verbuchung.html>
[87]: <https://www.haufe.de/id/beitrag/miete-5-verzug-HI923439.html>
[88]: <https://www.immoware24.de/wp-content/uploads/2017/02/3_Wichtige_Einstiegstipps.pdf>
[89]: <https://www.drweb.de/banking-software-vergleich/>
[90]: <https://www.immoware24.de/wp-content/uploads/2022/04/Produktbroschuere_Immoware24.pdf>
[91]: <https://www.gerlingen.de/-/Dienstleistungen/uebernahme-von-mietrueckstaenden-waehrend-des-bezugs-von-buergergeld-beantragen/vbid6025423>
[92]: <https://buhl.de/vermieter-web/tag/mietschulden>
[93]: <https://gocardless.com/de/handbuch/sepa/vorabankuendigungen>
[94]: <https://www.aareal-bank.com/fileadmin/02_Kunden/06_Downloads_PDF/2024/FF_Mietenmanagement.pdf>
[95]: <https://content.immoware24.de/content/manual/BAS_Informationen.pdf>
[96]: <https://www.ihk.de/sbh/unternehmer/recht-steuern/empfaengerpruefung-bei-ueberweisungen-6749238>
[97]: <https://www.datev.de/web/de/berufsgruppenuebergreifend/gesetzliche-themen/payment/verification-of-payee>
[98]: <https://www.buildium.com/blog/6-must-have-property-management-accounting-tools/>
[99]: <https://www.otto-schmidt.de/news/zivil-und-zivilverfahrensrecht/weg-voraussetzungen-fur-eine-schlussige-jahresgesamtabrechnung-2020-11-18.html>
[100]: <https://vdiv.de/aktuelles/advertorials-details/treuhandkonten-direkt-aus-ihrer-hausverwaltungssoftware>
[101]: <https://landager.com/de/docs/tenant-portal/paying-rent-in-the-tenant-portal>
[102]: <https://housinganywhere.com/de/online-mietzahlung>
[103]: <https://www.software24.com/media/pdf/7e/75/3c/Mahnen.pdf>
[104]: <https://www.haufe.de/id/beitrag/9-hausgeldinkasso-i-ueberblick-HI15273702.html>
[105]: <https://deutschesmietrecht.de/mietvertrag/tipps-vermieter-mietvertrag-mietrecht/436-mietrueckstaende-verzugszinsen-berechnen.html>
[106]: <https://www.gesetze-im-internet.de/bgb/BJNR001950896.html>
[107]: <https://www.hausundgrund.de/verein/heide/blog/kuendigung-wegen-zahlungsverzugs-was-ist-die-schonfristzahlung>
[108]: <https://www.rentmanager.com/accounting/>
[109]: <https://www.lto.de/recht/nachrichten/n/reform-mietrecht-index-moeblierung-schonfrist-2026>
[110]: <https://www.haufe.de/immobilien/verwaltung/bgh-nachzahlung-von-miete-heilt-ordentliche-kuendigung-nicht_258_379062.html>
[111]: <https://www.haufe.de/id/beitrag/hausgeld-mahnwesen-zertverwv-4-inkasso-HI15466025.html>
[112]: <https://www.creditreform.de/fileadmin/user_upload/Creditreform_Koeln/docs/NEU_Produktblatt_Creditreform_Mahnwesen.pdf>
[113]: <https://www.ista.com/de/kontakt-service/fachwissen/abflussprinzip/>
[114]: <https://www.ihk.de/dresden/hauptnavigation/recht-steuern/erechnung-6232764>
[115]: <https://haufe.de/id/beitrag/e-rechnung-was-vermieter-wissen-muessen-HI16738255.html>
[116]: <https://www.etl.de/e-rechnung/vermietung-verpachtung/>
[117]: <https://www.dihk.de/de/serviceportal/fuer-gewerbetreibende-unternehmer/recht-regeln-und-sicherheit/e-rechnung-2027-endet-fuer-groessere-betriebe-die-allgemeine-uebergangsfrist--194590>
[118]: <https://omr.com/de/reviews/contenthub/rechnungsfreigabe-mittelstand>
[119]: <https://vdiv.de/publikationen/magazine/detail/ki-unterstuetzung-beim-rechnungseingang>
[120]: <https://www.softguide.de/programm/hausverwaltung>
[121]: <https://www.haufe.de/id/beitrag/jahresabrechnung-1-grundsaetze-HI8888955.html>
[122]: <https://immoware24.de/wp-content/uploads/2025/01/12_SEVinWEG-Objekten.pdf>
[123]: <https://vdiv.de/aktuelles/urteile/details/hausgeld-treuhandkonten-des-verwalters-sind-verboten>
[124]: <https://www.haufe.de/id/beitrag/konten-im-wohnungseigentum-HI636804.html>
[125]: <https://www.lexware.de/wissen/buchhaltung-finanzen/gobd>
[126]: <https://www.lfst.bayern.de/fileadmin/RESSOURCEN/INFORMATIONEN/Steuerinfos/Weitere_Themen/Aussenpruefung/2019-11-28-GoBD-1.pdf>
[127]: <https://www.immoware24.de/wp-content/uploads/2017/02/Update-Info_Schnittstelle_Buchungsexport.pdf>
[128]: <https://www.datev-community.de/t5/Technisches-zu-Software/Hausverwaltungssoftware/m-p/485138>
[129]: <https://www.softguide.de/funktion/darlehensverwaltung>
[130]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Hypothekenbuchhaltung.pdf>
[131]: <https://www.haufe-akademie.de/blog/themen/immobilien-themenbereiche/hausverwaltung/amp/>
[132]: <https://www.immoware24.de/wp-content/uploads/2025/01/11_AbrechnungWEG-Verwaltung.pdf>
[133]: <https://www.buhl.de/steuer/ratgeber/anlage-v/>
[134]: <https://www.lexware.de/funktionen/anlagenverwaltung/>
[135]: <https://www.buhl.de/wiso-hausverwalter/>
[136]: <https://www.haufe.de/id/beitrag/feststellungserklaerung-2025-ueber-einheitliche-und-gesond-11-anlage-fe-v-HI17108196.html>
[137]: <https://www.hausundgrund.de/verein/frankfurtammain/fachwissen/2025071/Gewerbemietvertr%C3%A4ge>
[138]: <https://betriebs-berater.ruw.de/steuerrecht/urteile/Merkmal-ausschliesslich-beim-Verzicht-auf-die-Umsatzsteuerbefreiung-nach--4-Nr.-12-UStG-16474>
[139]: <https://www.iww.de/mbp/steuern-und-bilanzierung-aktuell/umsatzsteuer-aktuelle-umsatzsteuerliche-brennpunkte-bei-der-vermietung-von-grundstuecken-f84671>
[140]: <https://www.steuerschroeder.de/blog/?p=41587>
[141]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-117-haushaltsnahe-dienstleistungen-und-handwerkerleistungen-im-mietrecht-nach-%C2%A735a-estg-steuerbescheinigung-ueber-betriebskosten.htm>
[142]: <https://www.haufe.de/id/beitrag/hilbertwolf-abc-fuehrer-lst-wohnungseigentuemergemeinschaft-HI7473383.html>
[143]: <https://www.haufe.de/id/beitrag/zinsabschlagsteuer-HI637609.html>
[144]: <https://www.smartsteuer.de/online/lexikon/e/erhaltungsruecklage/>
[145]: <https://immoware24.de/wp-content/uploads/2025/01/4_Dashboard.pdf>
[146]: <https://www.immobilienscout24.de/anbieten/private-anbieter/lp/vermietetde.html>
[147]: <https://www.appfolio.com/features/accounting-and-reporting>
[148]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/iX-Haus-Dynamische-Tabellen.pdf>
[149]: <https://lex-blog.de/wp-content/uploads/2023/08/Lexware_hausverwaltung_Datenblatt_2024.pdf>
[150]: <https://www.drweb.de/betriebskostenabrechnung-software-vergleich/>
[151]: <https://www.gesetze-im-internet.de/betrkv/__2.html>
[152]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-85-umlagefaehige-betriebskosten-oder-nebenkosten-das-duerfen-vermieter-abrechnen.htm>
[153]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-526-sonstige-betriebskosten-HI15985791.html>
[154]: <https://bmgev.de/verteilerschluessel-umlagemassstab>
[155]: <https://www.iww.de/mk/wohnraummiete/heizkosten-abrechnung-nach-abflussprinzip-ist-unzulaessig-f56751>
[156]: <https://www.gesetze-im-internet.de/bgb/__556a.html>
[157]: <https://content.immoware24.de/content/manual/10_AbrechnungMietverwaltung.pdf>
[158]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-361-grundsaetze-HI1840845.html>
[159]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-363-vorwegabzug-bei-einzelnen-betriebskosten-HI1840847.html>
[160]: <https://www.immoportal.com/verwalten/immobilienverwaltung/die-nebenkostenabrechnung-bei-mieterwechsel-was-ist-zu-beachten>
[161]: <https://www.immowelt.de/ratgeber/vermieten/betriebskostenabrechnung>
[162]: <https://www.heise.de/download/specials/objego-im-Test-Immobilien-einfach-verwalten-und-vermieten-9163013>
[163]: <https://www.haufe.de/immobilien/verwaltung/bgh-umsatzsteuer-auf-nebenkosten-bei-der-gewerbemiete_258_532154.html>
[164]: <https://www.haufe.de/immobilien/verwaltung/bgh-begriff-center-management-ist-unklar_258_82834.html>
[165]: <https://www.gesetze-im-internet.de/heizkostenv/BJNR002610981.html>
[166]: <https://www.gesetze-im-internet.de/heizkostenv/__6a.html>
[167]: <https://www.ista.com/de/dienstleistungen/heizkostenabrechnung/abrechnungsinformationen/>
[168]: <https://www.haufe.de/immobilien/verwaltung/unterjaehrige-verbrauchsinformation-fristen-fuer-verwalter_258_644426.html>
[169]: <https://www.gesetze-im-internet.de/heizkostenv/__9a.html>
[170]: <https://www.haufe.de/id/beitrag/heizoelverbuchung-weg-HI1241128.html>
[171]: <https://www.vzbv.de/sites/default/files/downloads/2020/01/30/marktwaechter-energie-checkliste-heizkostenabrechnungen.pdf>
[172]: <https://vdiv.de/news-details/uebergangsfrist-endet-verbrauchserfassung-bei-zentralen-waermepumpen-ab-oktober-2025-pflicht>
[173]: <https://www.ista.com/de/loesungen/heizkostenabrechnung-waermepumpe/>
[174]: <https://www.bundeswirtschaftsministerium.de/Redaktion/DE/Artikel/Energie/berechnung-aufteilung-kohlendioxidkosten>
[175]: <https://www.haufe.de/id/beitrag/co2-preis-aufteilung-zwischen-vermieter-und-mieter-21-die-einzelnen-stufen-HI15467905.html>
[176]: <https://www.gesetze-im-internet.de/co2kostaufg/__6.html>
[177]: <https://www.buzer.de/6_CO2KostAufG.htm>
[178]: <https://bmgev.de/mieterecho/artikel/formelle-anforderungen-an-eine-betriebskostenabrechnung-und-inhaltliche-berichtigung-nach-ablauf-der-abrechnungsfrist>
[179]: <https://www.haufe.de/immobilien/verwaltung/betriebskostenabrechnung/die-haeufigsten-fallen_258_295018.html>
[180]: <https://www.ki-syndikat.de/usecases/immobilien/06-nebenkostenabrechnung/>
[181]: <https://www.gesetze-im-internet.de/bgb/__560.html>
[182]: <https://www.immowelt.de/ratgeber/vermieten/betriebskostenvorauszahlung>
[183]: <https://www.iww.de/mk/archiv/betriebskosten-formell-ordnungsgemaesse-abrechnung-korrektur-auch-nach-fristablauf-moeglich-f17664>
[184]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-53-berichtigung-von-abrechnungen-HI1688731.html>
[185]: <https://www.iww.de/fmp/forderungsrecht/zugangsnachweis-zugang-von-abrechnungen-dokumentieren-f112901>
[186]: <https://www.gesetze-im-internet.de/bgb/__556.html>
[187]: <https://www.berliner-mieterverein.de/magazin/online/hintergrund/digitale-belege-fuer-betriebskosten.htm>
[188]: <https://www.osborneclarke.com/de/insights/digitalisierung-der-immobilienwirtschaft-der-wandel-von-betriebskostenbelegen-von-papier>
[189]: <https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Nebenkostenprivileg/artikel.html>
[190]: <https://www.bundesregierung.de/breg-de/aktuelles/digitalisierung-deutschland-telekommunikationsgesetz-2438672>
[191]: <https://www.iww.de/mk/wohnraummiete/betriebskostenabrechnung-grundsteuer-bei-mischnutzung-kein-vorwegabzug-fuer-gewerblich-genutzte-einheiten-f106866>
[192]: <https://rewis.io/urteile/urteil/xcv-10-05-2017-viii-zr-7916/>
[193]: <https://www.gesetze-im-internet.de/enwg_2005/__42b.html>
[194]: <https://www.solarserver.de/2025/11/28/solarize-plattform-integriert-mieterstrom-als-nebenbuch/>
[195]: <https://www.adac.de/rund-ums-fahrzeug/elektromobilitaet/laden/lademoeglichkeiten-mehrfamilienhaeusern/>
[196]: <https://www.mennekes.de/fileadmin/MEN-Deutschland/emobility/01_documents/10_sonstiges/mennekes_flyer_foerderprogramm_mehrparteienhaus_de_0426.pdf>
[197]: <https://dejure.org/gesetze/WEG/16.2.html>
[198]: <https://www.gesetze-im-internet.de/woeigg/WEG.pdf>
[199]: <https://www.softguide.de/ausschreibungen/immobilienunternehmen-sucht-hausverwaltungssoftware-weg-mv-sev>
[200]: <https://vdiv.de/publikationen/magazine/detail/kostenverteilung-praxisnah-geregelt-die-neufassung-des-16-abs-2-weg-loest-16-abs-2-bis-4-weg-a-f-ab-die-regelungen-hatten-sich-als-wenig-praktikabel-erwiesen>
[201]: <https://www.haufe.de/id/beitrag/kostenverteilung-weg-HI636808.html>
[202]: <https://www.haufe.de/immobilien/verwaltung/bgh-jahresabrechnung-bei-untergemeinschaften_258_549376.html>
[203]: <https://vdiv.de/aktuelles/urteile/details/bgh-justiert-seine-rechtsprechung-zur-jahresabrechnung-in-mehrhausanlagen-mit-untergemeinschaften>
[204]: <https://vdiv.de/publikationen/magazine/detail/die-faelligkeitstheorie-zu-den-rechten-und-pflichten-aus-abrechnungsspitzen-bei-unterjaehrigem-eigentuemerwechsel-kurz-wer-kassiert-wer-zahlt-nach>
[205]: <https://vdiv.de/publikationen/magazine/detail/10-tipps-zum-umgang-mit-eigentuemerwechseln>
[206]: <https://www.gesetze-im-internet.de/woeigg/__28.html>
[207]: <https://www.haufe.de/id/beitrag/wirtschaftsplan-31-grundsaetze-HI9021943.html>
[208]: <https://content.immoware24.de/content/manual/3_Wichtige_Einstiegstipps.pdf>
[209]: <https://www.software24.com/media/pdf/2f/35/40/SEV8DK7KuNOZJomG.pdf>
[210]: <https://www.haufe.de/id/beitrag/sonderumlage-1-grundsaetze-HI14943367.html>
[211]: <https://www.haufe.de/immobilien/verwaltung/bgh-anteil-an-sonderumlage-muss-bestimmbar-sein_258_624428.html>
[212]: <https://www.haufe.de/id/beitrag/jahresabrechnung-241-zufuehrungen-HI8888993.html>
[213]: <https://www.anwalt24.de/urteile/bgh/2009-12-04/v-zr-44_09>
[214]: <https://www.gesetze-im-internet.de/zvg/__10.html>
[215]: <https://rewis.io/urteile/urteil/xal-10-10-2013-v-zr-27112/>
[216]: <https://rewis.io/service/pdf/urteile/3pn-20-09-2024-v-zr-19523.pdf>
[217]: <https://www.haufe.de/immobilien/verwaltung/bgh-nur-zahlungsrelevante-fehler-kippen-jahresabrechnung_258_635188.html>
[218]: <https://vdiv.de/publikationen/magazine/detail/11-tipps-rund-um-den-neuen-vermoegensbericht-was-gehoert-rein-und-warum-ist-das-so>
[219]: <https://www.haufe.de/immobilien/verwaltung/bgh-weg-heizkostenabrechnung-zwingend-nach-verbrauch_258_82848.html>
[220]: <https://rewis.io/urteile/urteil/5ii-17-02-2012-v-zr-25110/>
[221]: <https://www.gesetze-im-internet.de/woeigg/__21.html>
[222]: <https://www.gesetze-im-internet.de/woeigg/BJNR001750951.html>
[223]: <https://www.gesetze-im-internet.de/woeigg/__24.html>
[224]: <https://vdiv.de/partneruebersicht/vulcavo>
[225]: <https://vdiv.de/publikationen/magazine/detail/neue-beschluesse-nach-der-weg-reform-2020-vdiv-deutschland-veroeffentlicht-beschlussvorlagensammlung>
[226]: <https://vdiv.de/aktuelles/urteile/details/versammlungsleitung-umgang-mit-fehlenden-oder-fehlerhaften-textform-stimmrechtsvollmachten>
[227]: <https://vdiv.de/publikationen/magazine/detail/keine-panik>
[228]: <https://www.gesetze-im-internet.de/woeigg/__25.html>
[229]: <https://vdiv.de/aktuelles/urteile/details/1a-die-virtuelle-versammlung-ist-da>
[230]: <https://casavi.com/en/software/hybrid-assemblies/>
[231]: <https://vdiv.de/publikationen/magazine/detail/der-umlaufbeschluss-die-gesetzlich-geregelte-neue-form-und-wie-man-sie-umsetzt>
[232]: <https://cdn.pantaenius.com/content/user_upload/Files/SACH/Branchen/Wohnungswirtschaft/5%20Virtuelle%20Eigent%C3%BCmerversammlungen%20-%20R%C3%BCdiger%20Fritsch.pdf>
[233]: <https://immoware24.de/wp-content/uploads/2025/01/16_Beschlussammlung.pdf>
[234]: <https://www.softguide.de/programm/etg24>
[235]: <https://www.haufe.de/immobilien/verwaltung/balkonkraftwerk-das-gilt-fuer-weg-vermieter_258_626800.html>
[236]: <https://vdiv.de/news-details/balkonkraftwerke-was-gilt>
[237]: <https://vdiv.de/publikationen/magazine/detail/das-ende-der-analogen-belegpruefung>
[238]: <https://www.gesetze-im-internet.de/woeigg/__29.html>
[239]: <https://www.gesetze-im-internet.de/woeigg/__26.html>
[240]: <https://www.buzer.de/26_WEG.htm>
[241]: <https://vdiv.de/publikationen/magazine/detail/leistung-hat-ihren-preis>
[242]: <https://content.immoware24.de/content/manual/9_Verwalterhonorarabrechnung.pdf>
[243]: <https://www.ihk.de/osnabrueck/recht-und-fair-play/handel-und-gewerbe/makler-bautraeger-baubetreuer/der-zertifizierte-verwalter-im-wohnungseigentumsgesetz-5066114>
[244]: <https://www.ihk.de/hannover/hauptnavigation/recht/gewerberecht/weiterbildungspflicht-fuer-immobilienmakler-verwalter-5222378>
[245]: <https://immoware24.de/wp-content/uploads/2025/01/Glossar.pdf>
[246]: <https://www.haufe.de/id/beitrag/8-rechnungswesen-und-finanzverwaltung-iv-weg-jahresabrechnung-und-betriebskostenabrechnung-bei-vermieteter-wohnung-HI15273862.html>
[247]: <https://rewis.io/urteile/urteil/wmc-25-01-2017-viii-zr-24915/>
[248]: <https://www.bitkom.org/Presse/Presseinformation/Anruf-statt-App-Kontakt-Hausverwaltung-analog>
[249]: <https://www.softguide.de/funktion/mieterportal>
[250]: <https://www.vodafone.de/immobilienwirtschaft/magazin/blog/digitale-mieterkommunikation.html>
[251]: <https://apps.apple.com/de/app/meine-wbg-f%C3%BCrth/id6748675116>
[252]: <https://www.buildium.com/blog/tenant-portal-app-easy-for-rent-payments-and-maintenance/>
[253]: <https://apps.apple.com/us/app/id1525508080>
[254]: <https://www.softguide.de/funktion/eigentuemerportal>
[255]: <https://www.miet-check.de/zaehlerstand-manager/>
[256]: <https://www.aareon.de/hubfs/AA-DE-Factsheets/aareon-sustain-metercollect-factsheet-04-2025.pdf>
[257]: <https://www.ista.com/de/blog/vermieten-verwalten/datenschutz-in-der-hausverwaltung-so-sind-mieterdaten-sicher/>
[258]: <https://www.dr-datenschutz.de/die-hausverwaltung-einer-weg-und-der-datenschutz/>
[259]: <https://vdiv.de/publikationen/magazine/detail/digitale-barrieren-muessen-fallen>
[260]: <https://cms.law/de/deu/publication/barrierefreiheitsstaerkungsgesetz-bfsg-rechtssicherheit-fuer-unternehmen>
[261]: <https://apps.apple.com/us/app/immosolution/id6752603358>
[262]: <https://www.famulor.io/de/blog/ai-voice-agent-for-property-management-the-2026-guide>
[263]: <https://www.softguide.de/programm/smartbrix>
[264]: <https://immoware24.de/wp-content/uploads/2025/01/23_Ticketsystem.pdf>
[265]: <https://vdiv.de/publikationen/magazine/detail/vereinfachte-vorgaenge-so-gelingt-workflow-optimierung-durch-ticketsysteme>
[266]: <https://www.softguide.de/programm/hausverwalterai>
[267]: <https://a.storyblok.com/f/291603014912326/407682/4c2db4d642/casavi-workflow-beispiele-uebersicht.pdf>
[268]: <https://vdiv.de/partneruebersicht/facilioo>
[269]: <https://casavi.com/en/features/>
[270]: <https://www.ki-syndikat.de/usecases/immobilien/20-handwerker-beauftragung/>
[271]: <https://www.dr-datenschutz.de/dsgvo-problem-bei-der-weitergabe-von-mieterdaten-an-handwerker/>
[272]: <https://casavi.com/en/?p=50253>
[273]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/CTI-Telefonanbindung.pdf>
[274]: <https://trusted.de/immocloud>
[275]: <https://casavi.com/en/?p=50827>
[276]: <https://www.wbs.legal/it-und-internet-recht/datenschutzrecht/whatsapp-business/>
[277]: <https://apps.apple.com/de/app/hausbuddy/id6444334330>
[278]: <https://allthings.me/hubfs/Allthings%20Case%20Studies/Case%20Study%20-%20Weber.%20Allthings%20CTA.pdf>
[279]: <https://www.yagemi.de/dokumentenmanagement-dms-beratung-hannover/>
[280]: <https://www.ki-syndikat.de/tools/objego/>
[281]: <https://trusted.de/objego>
[282]: <https://immoware24.de/wp-content/uploads/2025/01/19_Mastervorlagen.pdf>
[283]: <https://www.immobilienscout24.de/wissen/vermieten/mietschuldenfreiheitsbescheinigung.html>
[284]: <https://www.hausundgrund.de/mietschuldenfreiheitsbescheinigung-was-vermieter-darueber-wissen-sollten>
[285]: <https://www.whk-controlling.de/buchhaltung/gobd>
[286]: <https://www.haufe.de/id/beitrag/verwaltungsunterlagen-aufbewahrung-einsicht-und-herausgabe-22-aufbewahrungsfristen-HI13045087.html>
[287]: <https://casavi.com/en/?p=32>
[288]: <https://vdiv.de/aktuelles/urteile/details/einladung-an-die-veraltete-e-mail-adresse>
[289]: <https://www.ergo.de/de/rechtsportal/mietrecht/mietnebenkosten/nebenkostenabrechnung-frist>
[290]: <https://www.berliner-mieterverein.de/recht/bgh/einwurf-einschreiben.htm>
[291]: <https://immoware24.de/wp-content/uploads/2025/01/21_Postausgang.pdf>
[292]: <https://www.deutschepost.de/de/e/epost/geschaeftskunden/partner/business-api/softwareloesungen.html>
[293]: <https://skill-sprinters.de/blog/branchen/ki-immobilienverwaltung-hausverwaltung/>
[294]: <https://www.drweb.de/betreibercockpit/>
[295]: <https://www.connect-professional.de/filedownload/documents/900635/aareon-hausverwaltung-plus-2026-tabelle-mit-punktverteilung.pdf>
[296]: <https://www.homeandsmart.de/casavi-898578>
[297]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/mareon/Final_Leistungsbeschreibung_Mareon_f%C3%BCr_Wohnungsunternehmen_02.2026.pdf>
[298]: <https://www.lto.de/recht/nachrichten/n/bgh-vzr725-weg-beschluesse-erhaltungsmassnahmen-vergleichsangebote>
[299]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/aareon-rechnungsportal/Leistungsbeschreibung%20Aareon%20Rechnungsportal_gesamt_202604.pdf>
[300]: <https://www.ihk.de/duesseldorf/recht-und-steuern/die-e-rechnung-kommt--6182206>
[301]: <https://www.plentific.com/de-de/ressourcen/einblicke/plentific-und-facilioo-gehen-strategische-partnerschaft-ein>
[302]: <https://www.plentific.com/de-de/verwaltung/rahmenvertraege>
[303]: <https://www.pfitconsult.de/wartungsplaner/>
[304]: <https://www.aareon.de/sixcms/media.php/23/Aareon-Wartungsvertra%CC%88ge-Vortrag-Rainer-Wendt.pdf>
[305]: <https://www.aareon.de/sixcms/media.php/23/Mobile%20Verkehrssicherung.pdf>
[306]: <https://a.storyblok.com/f/233758/x/9213ef488a/verkehrssicherheit-x-plentific-2023.pdf>
[307]: <https://www.bundesgesundheitsministerium.de/service/begriffe-von-a-z/t/trinkwasser/trinkwasserverordnung-und-legionellen.html>
[308]: <https://www.bielefeld.de/sites/default/files/datei/2024/Legionellen-Anzeige-und-UntersuchungspflichtenTVO.pdf>
[309]: <https://www.tuvsud.com/de-de/indust-re/betriebssicherheitsverordnung-info/betriebssicherheitsverordnung-aufzug>
[310]: <https://haufe.de/id/beitrag/verkehrssicherung-im-wohnungseigentum-wemog-52-aufzuege-HI10480867.html>
[311]: <https://www.ista.com/de/infocenter/faq-detail/faq/wie-oft-muss-ich-den-rauchwarnmelder-pruefen>
[312]: <https://www.din.de/resource/blob/313466/b458eef95a82b14de1191f2392143e55/20181116-pi-rauchwarnmelder-data.pdf>
[313]: <https://produkte.aareon.de/sixcms/media.php/23/Infoblatt_Mobile_Verkehrssicherung.pdf>
[314]: <https://produkte.aareon.de/sixcms/media.php/23/Referenzkundenbericht_Mobile_Verkehrssicherung.pdf>
[315]: <https://vdiv.de/publikationen/magazine/detail/praxistest>
[316]: <https://apps.apple.com/de/app/immocheck-app/id1434956561>
[317]: <https://vdiv.de/publikationen/magazine/detail/remote-immobilienverwaltung-effizienz-plus-transparenz>
[318]: <https://www.sib.sachsen.de/download/CAD/Teil_3_CAD_FM_DokuRL_Technisches_Anlagenbuch.pdf>
[319]: <https://apps.apple.com/kw/app/mybuilding24/id1537826636>
[320]: <https://www.haufe.de/id/beitrag/10-privates-baurecht-5-unterschiedliche-maengelfristen-HI17043052.html>
[321]: <https://www.re-leased.com/software/top-property-management-platforms-for-maintenance-operations-2026>
[322]: <https://www.haufe.de/id/beitrag/erhaltungsplanung-zertverwv-HI15287291.html>
[323]: <https://bau.de/text/260311-wohnungseigentum-verwaltung-koeln-wartung>
[324]: <https://www.plentific.com/de-de/ressourcen/einblicke/aareon-yuneo-integration-wie-vernetzte-systeme-die-instandhaltung-in-der-wohnungswirtschaft-veraendern/>
[325]: <https://vdiv.de/publikationen/magazine/detail/10-tipps-zur-beantragung-von-foerdermitteln-fuer-wohnungseigentuemergemeinschaften>
[326]: <https://www.haufe.de/id/beitrag/foerdermitteleinsatz-beantragung-von-foerdermitteln-zertverwv-HI15287295.html>
[327]: <https://www.softguide.de/funktion/schadensmanagement>
[328]: <https://www.konii.de/news/effiziente-schadenregulierung-setzt-beim-erp-system-an/>
[329]: <https://www.vodafone.de/immobilienwirtschaft/magazin/blog/digitale-schliessanlage.html>
[330]: <https://www.baulinks.de/webplugin/2022/0939.php4>
[331]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/W15%20-%20GModG%20%E2%80%93%20Geb%C3%A4udemodernisierungsgesetz%20-%20Energieausweis.pdf>
[332]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/W16%20-%20GModG%20%E2%80%93%20Geb%C3%A4udemodernisierungsgesetz%20-%20Pflichtangaben%20in%20Immobilienanzeigen.pdf>
[333]: <https://www.gesetze-im-internet.de/heizkostenv/__5.html>
[334]: <https://www.roedl.com/insights/heizkostenverteiler-austausch-frist-2026/>
[335]: <https://www.buzer.de/60b_GModG.htm>
[336]: <https://www.gesetze-im-internet.de/schfhwg/__14.html>
[337]: <https://www.ista.com/de/gewerbe-industrie/dienstleistungen-und-produkte/esg-manager>
[338]: <https://www.vermieter-ratgeber.de/sites/default/files/public/data-fachartikel/IVV_2024_10__KlimaPfadfinder_-erleichtert-den-Weg-zur-CO_-Neutralitaet_34-34.pdf>
[339]: <https://www.baulinks.de/webplugin/2023/1134.php4>
[340]: <https://www.telekom.com/de/medien/medieninformationen/detail/smart-building-bei-stadtsiedlung-heilbronn-1089992>
[341]: <https://vdiv.de/publikationen/magazine/detail/viel-ungenutztes-potenzial-weg-buchhaltung-rechnungserfassung-und-zahlungsverkehr-sind-praedestiniert-fuer-die-digitalisierung-und-automatisierung>
[342]: <https://en.impower.de/blog/haas-rechnungsverarbeitung>
[343]: <https://www.immobilienscout24.de/wissen/ki-wissen/mieterkommunikation-ki.html>
[344]: <https://www.konii.de/news/ki-gezielt-einsetzen-damit-prozesse-einfacher-werden/>
[345]: <https://vdiv.de/publikationen/magazine/detail/ki-anruf-service>
[346]: <https://www.fonio.ai/de/ki-telefonassistenten/ki-telefonassistent-hausverwaltungen>
[347]: <https://www.appfolio.com/newsroom/appfolio-ai-agents>
[348]: <https://www.yardi.com/?p=372456>
[349]: <https://www.haufe.de/immobilien/wirtschaft-politik/ki-kompetenz-neue-pflichten-fuer-die-immobilienbranche_84342_642524.html>
[350]: <https://www.ihk.de/ihklw/produkte/beratung-und-service/ecommerce-und-internet/digital-omnibus-verordnung-zur-ki-tritt-in-kraft-7142858>
[351]: <https://immogenio-landingpage.pages.dev/blog/posts/allgemein/multi-factor-authentication-totp-2fa-hausverwaltung.pdf>
[352]: <https://www.microsoft.com/de-de/security/business/identity-access/microsoft-entra-single-sign-on>
[353]: <https://trusted.de/haussoft>
[354]: <https://www.ninjaone.com/de/blog/on-premise-vs-cloud/>
[355]: <https://www.wko.at/datenschutz/eu-dsgvo-pflichten-auftragsverarbeiter>
[356]: <https://www.hausundgrund.de/verein/muensterdorf/blog/was-ist-ein-auftragsverarbeitungsvertrag>
[357]: <https://www.haufe.de/id/beitrag/datenschutz-bei-der-vermietung-und-bestandsverwaltung-123-loeschung-der-interessentendaten-HI11548958.html>
[358]: <https://vdiv.de/publikationen/magazine/detail/weniger-ist-mehr>
[359]: <https://www.rentvine.com/blog/property-management-software-guide>
[360]: <https://www.drweb.de/buchhaltungssoftware-fuer-immobilienverwaltung-vergleich/>
[361]: <https://www.getapp.com/real-estate-property-software/property-management/f/audit-trail/>
[362]: <https://www.ihk.de/blueprint/servlet/resource/blob/6745706/ed790a1120b65241eac81bc441ca4271/handout-webinar-vom-19-09-2025-data.pdf>
[363]: <https://help.lexware.de/de-form/articles/548239-wie-pruft-der-betriebsprufer>
[364]: <https://datenbank.nwb.de/start/showuniqueid/?uniqueid=96822_147>
[365]: <https://www.ihk-muenchen.de/ihk/documents/Recht-Steuern/Steuerrecht/Einkommensteuer/IHK_Merkblatt_Steuerprüfungen_102025.pdf>
[366]: <https://www.softguide.de/software/immobilienmakler-maklersoftware/artikel/maklersoftware-im-vergleich-cloud-on-premises-oder-hybride-loesung>
[367]: <https://www.enloc.de/entab>
[368]: <https://trusted.de/hausverwaltungssoftware>
[369]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Stammdatenimport.pdf>
[370]: <https://en.impower.de/erp-wechsel-leicht-gemacht>
[371]: <https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/DataAct/Hintergrund/3-Anbieter/artikel.html>
[372]: <https://www.it-recht-kanzlei.de/saas-anbieterwechsel-vertragspflichten-wechselentgelte-ab-2027.html>
[373]: <https://vdiv.de/publikationen/magazine/detail/wenn-die-verwaltung-wechselt>
[374]: <https://www.haufe.de/id/beitrag/verwaltungsunterlagen-aufbewahrung-einsicht-und-herausgabe-41-grundsaetze-HI13046659.html>
[375]: <https://www.immoware24.de/wp-content/uploads/2025/01/7_Liegenschaften.pdf>
[376]: <https://www.ista.com/developer-portal/>
[377]: <https://www.crem-solutions.de/wp-content/uploads/2022/08/iX-Haus-Heizkosten-plus.pdf>
[378]: <https://vdiv.de/partneruebersicht/impower>
[379]: <https://www.immowelt.de/ratgeber/mieten/mietrechtsreform-2026/moeblierungszuschlag>
[380]: <https://www.immobilienscout24.de/wissen/vermieten/mietvertrag-moeblierte-wohnung.html>
[381]: <https://www.captain.legal/de/blog/moeblierungszuschlag-moebliertes-wg-zimmer/>
[382]: <https://www.miet-check.de/Mietblog/2026/10/03/wg-vermieten-mietvertrag-vermieter/>
[383]: <https://www.test.de/Wohngemeinschaften-Das-Wichtigste-fuers-WG-Leben-5915288-0/>
[384]: <https://www.immobilienscout24.de/wissen/vermieten/wg-vermieten.html>
[385]: <https://uploads-ssl.webflow.com/5d684580a5bd60fd32b954e5/62fde440a5e413e84e1f088c_FW_Datenblatt_de.pdf>
[386]: <https://www.immowelt.de/ratgeber/mieten/mietrechtsreform-2026/aenderungen-fuer-vermieter>
[387]: <https://dejure.org/gesetze/BGB/575.html>
[388]: <https://www.softguide.de/ausschreibungen/fachhochschule-sucht-software-zur-verwaltung-von-unterkuenften>
[389]: <https://www.getapp.de/software/2057270/livinsoft>
[390]: <https://www.smoobu.com/de/channelmanager>
[391]: <https://www.lodgify.com/de/vergleiche/channel-manager-software/>
[392]: <https://hackceleration.com/de/labs/vergleich/ferienhaus-software>
[393]: <https://bundesnetzagentur.de/DE/Fachthemen/Digitales/Kurzzeitvermietung/start.html>
[394]: <https://eur-lex.europa.eu/eli/reg/2024/1028/oj/deu>
[395]: <https://www.gesetze-im-internet.de/wobindg/BJNR009540965.html>
[396]: <https://stadt.muenchen.de/service/info/stadtsanierung/1073731/>
[397]: <https://www.gesetze-im-internet.de/bvo_2/BJNR017190957.html>
[398]: <https://www.gesetze-im-internet.de/wobindg/__8a.html>
[399]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Mitgliederverwaltung.pdf>
[400]: <https://www.aareon.de/hubfs/AA-DE-Factsheets/aareon.ai-aava-mitgliederwesen-factsheet-08.26.pdf>
[401]: <https://ovi.at/recht/miete/mietzins-und-betriebskosten>
[402]: <https://www.ris.bka.gv.at/eli/bgbl/1981/520/P21/NOR40008322>
[403]: <https://law.ch/lawinfo/mietzinserhoehung/begruendungspflicht/>
[404]: <https://www.beobachter.ch/wohnen/miete/ein-fehlendes-detail-macht-die-anfangsmiete-ungultig-866665>
[405]: <https://vdiv.de/presse/details/erp-software-wie-zufrieden-und-wechselwillig-sind-immobilienverwaltungen-vdiv-verwalter-monitor>
[406]: <https://vdiv.de/publikationen/magazine/detail/der-erp-markt-im-wandel>
[407]: <https://trusted.de/immoware24>
[408]: <https://vdiv.de/publikationen/magazine/detail/schritt-fuer-schritt-zur-neuen-software>
[409]: <https://vdiv.de/publikationen/magazine/detail/vdiv-verwaler-monitor>
[410]: <https://www.softwareabc24.de/hausverwaltung-software/preise-uebersicht>
[411]: <https://www.softwareabc24.de/vermieter-software/preise-uebersicht>
[412]: <https://omr.com/de/reviews/product/immocloud>
[413]: <https://www.drweb.de/crm-hausverwaltungen-hubspot/>
[414]: <https://mieterbund.de/aktuelles/meldungen/bundestag-beschliesst-reformpaket-fuer-mehr-mieterschutz/>
[415]: <https://www.gleisslutz.com/de/know-how/ueberblick-ueber-das-neue-gebaeudemodernisierungsgesetz>
[416]: <https://www.haufe.de/id/beitrag/synopse-geg-gmodg-71-bis-73-weggefallen-HI17231640.html>
[417]: <https://vdiv.de/news-details/energieausweise-ab-2027-digital-und-deutlich-umfangreicher>
[418]: <https://www.gmodg.bund.de/GModG/DE/ErgaenzendeRegelungen/Mieterschutz/Mieterschutz.html>
[419]: <https://www.haufe.de/immobilien/wirtschaft-politik/co2-preis-inwiefern-muessen-sich-vermieter-beteiligen_84342_525922.html>
[420]: <https://www.gesetze-im-internet.de/tkg_2021/__72.html>
[421]: <https://www.bundestag.de/presse/hib/kurzmeldungen-1210950>
[422]: <https://www.beck-aktuell.de/heute-im-recht/rechtspolitik-gesetzgebung/mietwucher-bericht-expertengruppe-mietrecht-gesetzesaenderung-2026-12-14>
[423]: <https://cms.law/de/deu/legal-updates/mietrechtsreform-2026-was-der-bundestag-beschlossen-hat>
[424]: <https://www.gesetze-im-internet.de/bgb/__551.html>
[425]: <https://bmgev.de/mietrecht/tipps/kaution>
[426]: <https://www.gesetze-im-internet.de/bgb/__557a.html>
[427]: <https://www.bundestag.de/dokumente/textarchiv/2025/kw26-pa-recht-mietpreisbremse-1086914>
[428]: <https://www.haufe.de/immobilien/wirtschaft-politik/gesetzentwurf-mietpreisbremse-wird-nachgebessert_84342_472902.html>
[429]: <https://www.haufe.de/id/beitrag/kuendigung-form-und-inhalt-HI625682.html>
[430]: <https://www.immowelt.de/ratgeber/mieten/untervermietung-vertrag>
[431]: <https://www.buzer.de/578_BGB.htm>
[432]: <https://www.mietrechtsiegen.de/rechtliche-einheit-von-stellplatz-und-wohnraummietvertrag-nicht-isoliert-kuendbar/>
[433]: <https://www.buzer.de/556_BGB.htm>
[434]: <https://www.gesetze-im-internet.de/heizkostenv/__12.html>
[435]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-186-die-kuerzungsrechte-bei-der-heizkostenabrechnung/>
[436]: <https://www.haufe.de/id/beitrag/co2-kostenaufteilung-22-nichtwohngebaeude-HI16461325.html>
[437]: <https://vdiv.de/aktuelles/urteile/details/gewerbemietvertrag-umlage-saemtlicher-betriebskosten-im-sinne-der-betriebskostenverordnung>
[438]: <https://www.haufe.de/immobilien/verwaltung/betriebskostenabrechnung-bei-gewerberaum_258_82528.html>
[439]: <https://www.haufe.de/immobilien/verwaltung/bgh-erwerber-haftet-fuer-abrechnungsspitze_258_82384.html>
[440]: <https://lexetius.com/WEG/23>
[441]: <https://www.etl.de/e-rechnung/pflicht-und-ausnahmen/>
[442]: <https://www.gesetze-im-internet.de/ao_1977/__147.html>
[443]: <https://www.steuerschroeder.de/haushaltsnahe-Dienstleistungen.html>
[444]: <https://www.steuertipps.de/steuern-finanzen-news/steuererklaerung-finanzamt/als-mieter-haushaltsnahe-dienstleistungen-absetzen>
[445]: <https://www.iww.de/gstb/musterfaelle/der-praktische-fall-flaechenbezogener-verzicht-auf-die-steuerfreiheit-rettet-den-vorsteuerabzug-anteilig-f110009>
[446]: <https://rewis.io/urteile/urteil/ksf-10-12-2020-v-r-4119/>
[447]: <https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2023_6820>
[448]: <https://www.commerzbank.de/service/umstellung-von-mt-formaten-auf-camt-formate-in-ebics/>
[449]: <https://gocardless.com/de/handbuch/artikel/wann-wird-ein-sepa-mandat-ungueltig>
[450]: <https://www.ihk.de/schwerin/recht/datenschutz-und-digitalisierung/melde-und-benachrichtigungspflichten-4014306>
[451]: <https://www.ihk.de/koeln/hauptnavigation/recht-steuern/barrierefreiheit-von-dienstleistungen-und-produkten-5921172>
[452]: <https://www.ihk.de/bremen-bremerhaven/branchen/handel/bfsg-pflichten-unternehmen-barrierefreiheit-6497340>
[453]: <https://www.heuking.de/de/news-events/newsletter-fachbeitraege/artikel/ki-omnibus-2026-trilog-einigung-zur-aenderung-des-ai-act-bringt-laengere-fristen-und-weniger-buerokratie.html>
[454]: <https://www.gesetze-im-internet.de/trinkwv_2023/__51.html>
[455]: <https://www.berliner-mieterverein.de/?p=45962>
[456]: <https://www.co2online.de/modernisieren-und-bauen/kaminofen/feuerstaettenschau/>
[457]: <https://www.ohne-makler.net/magazin/e-check-pflicht/>
[458]: <https://www.ista.com/de/blog/vermieten-verwalten/feuerloescher-im-mehrfamilienhaus-pflicht-oder-empfehlung/>
[459]: <https://www.ki-syndikat.de/tools/immocloud/>
[460]: <https://www.buhl.de/produkte/wiso-vermieter>
[461]: <https://www.softguide.de/programm/hellohousing>
[462]: <https://www.softwareabc24.de/vermieter-software/wohnify>
[463]: <https://www.softwareabc24.de/hausverwaltung-software/scalara>
[464]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/powerhaus/final_073_Leistungsbeschreibung_PowerHaus_202605.pdf>
[465]: <https://www.domus-software.de/wordpress/wp-content/uploads/2026/03/DOMUS_Produktbroschuere-2026.pdf>
[466]: <https://www.konii.de/news/aareon-next-2026-ki-wird-zum-digitalen-teamplayer-in-der-immobilienverwaltung/>
[467]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/karthago/final_073_Leistungsbeschreibung_KARTHAGO_202605.pdf>
[468]: <https://www.capterra.com.de/software/1038633/win-casa>
[469]: <https://www.ki-syndikat.de/tools/gfad/>
[470]: <https://a.storyblok.com/f/291603014912326/x/60553c725d/casavi-pressemitteilung-rebranding-2026.pdf>
[471]: <https://www.capterra.com/p/189358/hausify/>
[472]: <https://www.docusign.com/de-de/blog/kundenspotlight-docusign-und-immomio>
[473]: <https://omr.com/de/reviews/product/wegportal24/alternatives>
[474]: <https://www.buildium.com/blog/buildium-vs-appfolio>
[475]: <https://dupple.com/learn/best-property-management-software>
[476]: <https://www.capterra.com/p/133029/tenantcloud/>
[477]: <https://hackceleration.com/de/labs/vergleich/weg-verwalter-software>
[478]: <https://www.capterra.com.de/software/1031163/hellohousing>
[479]: <https://trusted.de/domus>
[480]: <https://trusted.de/beste-immobilienverwaltung-software>
[481]: <https://trusted.de/objego-bewertung>
[482]: <https://erfahrungenscout.de/dienstleistungen/vermietet-bewertungen>
[483]: <https://www.bitkom.org/index%2Ephp/Presse/Presseinformation/Jeder-Fuenfte-fragt-bei-der-Nebenkostenabrechnung-die-KI>
[484]: <https://vdiv.de/news-details/branchenbarometer-2026-digitalisierung-steigt-auf-der-prioritaetenliste>
[485]: <https://vdiv.de/presse/details/vdiv-branchenbarometer-2026-immobilienverwaltungen-zunehmend-ueberlastet-trennung-von-unrentablen-eigentuemergemeinschaften-unvermeidlich>
[486]: <https://www.beck-aktuell.de/heute-im-recht/rechtsprechung/bag-2AZR18425-arbeitsrecht-kuendigungsschutzklage-einwurf-einschreiben-zustellung-anscheinsbeweis-2026-07-10>
[487]: <https://jura-online.de/blog/2026/08/06/ist-das-einwurf-einschreiben-tot-das-bag-verneint-den-anscheinsbeweis-fuer-den-zugang/>
