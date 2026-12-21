# Research: Wichtige Funktionen einer Hausverwaltungs- und Mietverwaltungssoftware

Stand: 21.12.2026 · Fokus: Deutschland (Österreich und Schweiz nur am Rand)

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
- **Datenübernahme entscheidet über den Wechsel.** Der Verband VDIV nennt die Übernahme der Altdaten als entscheidendes Auswahlkriterium; Nutzer kritisieren vor allem Migration, intransparente Preise und Support. Import, vollständiger Export und ein Übergabepaket beim Verwalterwechsel sind deshalb Pflicht.

## Über diese Recherche

**Vorgehen.** Acht Recherche-Agenten haben je ein Themenfeld per Websuche bearbeitet (deutsch und englisch). Danach haben drei Faktenprüfer alle 304 rechtlichen Aussagen einzeln nachgeprüft (278 bestätigt, 26 korrigiert; die Korrekturen sind eingearbeitet). Eine Lückenanalyse hat 40 weitere Funktionen ergänzt und Dubletten benannt, die hier zusammengeführt oder per Querverweis verbunden sind. Recherche, Faktenprüfung und Lückenanalyse kamen zusammen auf rund 600 Suchanfragen und gut 700 Quellen; 450 davon sind im Verzeichnis nachgewiesen. Zum Schluss haben vier Gegenleser das fertige Dokument mit den geprüften Aussagen abgeglichen.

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

Die Prioritäten sind eine Einschätzung aus den Quellen, keine Messung. Die Zahlen in der Spalte „Quellen“ verweisen auf das [Quellenverzeichnis](#quellenverzeichnis).

**Wichtigste Einschränkung.** Ein Abruf der Webseiten im Volltext war in der Rechercheumgebung nicht möglich: Alle 60 Versuche scheiterten an der Netzwerkfreigabe. Alle Aussagen stützen sich deshalb auf die Auszüge und Zusammenfassungen der Websuche, auch die Rechtsprüfung. Gesetzeswortlaute wurden nicht am amtlichen Text gegengelesen. Details stehen unter [Grenzen und offene Punkte](#grenzen-und-offene-punkte). Diese Recherche ist keine Rechtsberatung.

---

## 1. Stammdaten und Objektverwaltung

Das Stammdatenmodell (Objekt, Gebäude, Einheit, Fläche, Zähler, Vertrag, Person) ist das Fundament: Abrechnung, Dokumentenzuordnung und Auswertungen greifen darauf zu.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Hierarchische Objektstruktur | Objekt, Gebäude oder Hauseingang und Einheit (Wohnung, Gewerbe, Stellplatz, Nebenraum) als verknüpfte Stammdaten mit Lage, Ausstattung und Zustand. | M | M | M | [1] [2] |
| Stellplätze und Garagen als eigene Einheiten | Unabhängig von der Wohnung anlegen, einzeln oder gekoppelt an einen Wohnraumvertrag vermieten. | S | S | S | [2] [3] |
| Flächenverwaltung mit Flächenarten und Historie | Wohnfläche nach Wohnflächenverordnung, Nutz- und Heizfläche, Miteigentumsanteile, jeweils mit Gültigkeitszeitraum. Vertragsfläche und tatsächliche Fläche getrennt führen, weil Abweichungen Rechtsfolgen haben. | M | M | M | [4] [5] |
| Zentrale Kontaktverwaltung mit Rollen | Jede Person oder Firma einmal anlegen und in Rollen (Mieter, Bürge, Eigentümer, Beirat, Dienstleister, Interessent) mit Objekten und Verträgen verknüpfen, samt Kommunikationshistorie. | M | M | M | [6] [7] |
| Eigentümergemeinschaften mit Beteiligungsquoten | GbR, Erbengemeinschaft oder Bruchteilsgemeinschaft als Eigentümer mit Quoten und Gültigkeitszeitraum; Überschüsse anteilig ausschütten und auswerten. | S | S | – | [8] |
| Zählerverwaltung mit Ablesehistorie | Zähler und Heizkostenverteiler je Einheit mit Nummer, Typ, Ständen, Gerätewechsel und Foto. Die Ablesehistorie ist Pflicht für die Abrechnung, die Überwachung der Eichfrist (sechs Jahre bei Wasser- und Wärmezählern) ist Soll. | M | M | M | [9] [10] |
| Schlüssel- und Schließanlagenverwaltung | Schlüsselbestand je Einheit mit Schließplan, Ausgabe und Rückgabe an Mieter und Handwerker, Verlustfälle. | K | S | S | [11] [3] |

## 2. Mietverträge und Mietanpassung

Das Mietrecht ist stark formalisiert. Den größten Nutzen bringen Assistenten, die Fristen, Formvorschriften und Obergrenzen prüfen. Einfache Vermieter-Tools decken das laut Tests nur teilweise ab.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Mietvertragsakte mit Konditionshistorie | Wohnraum-, Gewerbe-, Stellplatz- und Zeitmietverträge mit mehreren Mietern und Mietbestandteilen. Jede Änderung wird mit Wirksamkeitsdatum historisiert und steuert die Sollstellung. | M | M | – | [6] [12] |
| Staffelmiete | Staffeln als Geldbeträge mit Stichtag; Prüfung des Mindestabstands von einem Jahr, automatische Anpassung der Sollmiete. | M | M | – | [13] [14] |
| Indexmiete | Verbraucherpreisindex pflegen oder abrufen, Veränderung berechnen, Jahresfrist prüfen, Erklärung in Textform mit altem und neuem Indexstand und neuem Betrag erzeugen; wirksam ab dem übernächsten Monat. | M | M | – | [15] [16] |
| Indexmiete: Dämpfungsregel vorbereiten | Nach der am 17.12.2026 beschlossenen Reform zählt in Gebieten mit abgesenkter Kappungsgrenze der Teil des Indexanstiegs über 3 % pro Jahr nur zur Hälfte (Index plus 5 % ergibt Miete plus 4 %). Dafür braucht es ein Gebietskennzeichen je Objekt und eine Stichtagslogik. Noch nicht in Kraft. | S | S | – | [17] [18] |
| Mieterhöhung bis zur Vergleichsmiete (§ 558 BGB) | Assistent prüft Wartefrist und Kappungsgrenze (20 % bzw. 15 % in drei Jahren), führt durch die Begründung und erzeugt das Verlangen in Textform; Zustimmungsfrist wird überwacht. | S | S | – | [19] [20] |
| Mietspiegel- und Vergleichsmietendaten | Ortsübliche Vergleichsmiete und Einordnungsmerkmale je Einheit hinterlegen und der aktuellen Miete gegenüberstellen. | K | K | – | [21] [22] |
| Modernisierungsmieterhöhung (§§ 559 ff. BGB) | Umlagefähige Kosten nach Abzug von Erhaltungsanteil und Förderung, 8 % Jahresumlage, Kappungsgrenze; Sonderregeln für Heizungstausch (§ 559e) und Wärmepumpen (§ 559f, neu seit 29.07.2026). | K | S | – | [23] [24] |
| Mietpreisbremse-Prüfung bei Neuvermietung | Zulässige Miete (Vergleichsmiete plus 10 %) berechnen, Vormiete und Ausnahmen dokumentieren, vorvertragliche Auskunft in Textform erzeugen. | S | S | – | [25] [26] |
| Kautionsverwaltung | Art (Barkaution, Sparkonto, Bürgschaft), Höhe mit Prüfung gegen drei Nettokaltmieten, Ratenplan, getrennte Anlage, Zinsen und Kautionsabrechnung bei Auszug. | M | M | – | [27] [28] |
| Kündigungserfassung mit Fristberechnung | Kündigung mit Zugangsdatum erfassen, Vertragsende nach Gesetz oder Vertrag berechnen, Bestätigung erzeugen, Sollstellungen beenden. | M | M | – | [29] [30] |
| Mieterwechsel-Ablauf | Geführter Ablauf von der Kündigungsbestätigung über Abnahme, Zwischenablesung und Kautionsabrechnung bis zur Neuvermietung. | S | S | – | [31] [32] |
| Fristen und Wiedervorlagen | Termine aus Vertragsdaten (Staffel, Indexprüfung, Vertragsende, Optionen, Zustimmungsfristen) plus manuelle Wiedervorlagen, mit Erinnerung und Zuständigkeit. | S | M | M | [6] [33] |
| Gewerbemietvertrag | Umsatzsteueroption mit Steuerausweis, Wertsicherungsklausel, Festlaufzeit und Verlängerungsoptionen. Die Indexklausel setzt eine Bindung von mindestens zehn Jahren voraus und unterliegt der AGB-Kontrolle. | – | M | – | [34] [35] |
| Wohnungsgeberbestätigung (§ 19 BMG) | Bestätigung mit den Pflichtangaben aus Vertrags- und Personendaten erzeugen; Frist zwei Wochen nach Einzug. Gesetzliche Pflicht des Vermieters, als Vorlage umsetzbar. | S | S | – | [36] [37] |
| Versioniertes Regelwerk für Rechtsparameter | Kappungsgrenzen, Fristen, Zinssätze und Stufenmodelle als stichtagsbezogen pflegbare Parameter statt fest im Code; Gebietskulissen mit Kennzeichen je Objekt (Mietpreisbremse, abgesenkte Kappungsgrenze). | S | S | S | [38] [17] |

## 3. Vermietungsprozess

Spezialisten wie Immomio und EverReal decken die ganze Kette von Inserat bis Vertrag ab. Für Privatvermieter reicht meist die Anbindung an ein Portal und eine Vertragsvorlage. Typische Fallstricke sind der Datenschutz bei der Selbstauskunft und das Signaturniveau.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Leerstandsübersicht | Leerstehende und gekündigte Einheiten mit Beginn, Dauer, Grund, Mietausfall und Vermarktungsstatus; Leerstandsquote je Objekt. | S | S | – | [39] [40] |
| Exposé und Inserat mit Portalschnittstelle | Inserat aus Stammdaten erzeugen und per OpenImmo oder Portal-API übertragen, einschließlich der Pflichtangaben aus dem Energieausweis. | K | S | – | [41] [42] |
| Interessentenverwaltung | Anfragen aus Portalen dem Inserat zuordnen, Dubletten erkennen, Status von Anfrage bis Zusage führen, Sammelabsagen. | K | S | – | [41] [43] |
| Digitale Mieterselbstauskunft | Online-Formular, das je Phase nur zulässige Angaben abfragt (Orientierungshilfe der Datenschutzkonferenz); Übernahme in die Mieterstammdaten bei Vertragsschluss. | K | S | – | [44] [45] |
| Bonitätsprüfung und Nachweise | Bonitäts- und Einkommensnachweise erst in der passenden Phase anfordern und das Ergebnis dokumentieren; optional Schnittstelle zu einer Auskunftei. | K | K | – | [46] [47] |
| Besichtigungstermine | Einzel- und Sammeltermine mit Zeitfenstern, Einladung per Klick, Zu- und Absagen, Erinnerungen. | K | K | – | [48] [41] |
| Mietvertrag aus Vorlagen | Vertrag und Anlagen (Hausordnung, Datenschutzinformation, Mietpreisbremse-Auskunft, SEPA-Mandat) aus Vorlagen mit Stammdaten erzeugen. | S | S | – | [30] [21] |
| E-Signatur mit Formprüfung | Verträge und Protokolle digital unterzeichnen. Das System muss warnen, wenn nur die qualifizierte elektronische Signatur oder Papier genügt (Wohnraumvertrag über ein Jahr, Staffel- und Indexmiete, Kündigung). | K | K | K | [49] [50] |
| Digitales Wohnungsübergabeprotokoll | Mobile, offlinefähige Erfassung je Raum mit Mängeln, Fotos, Zählerständen, Schlüsseln und Unterschriften; Vorbefüllung aus den Stammdaten. | S | S | – | [51] [52] |

## 4. Buchhaltung und Zahlungsverkehr

Hier liegt der unverzichtbare Kern. Privatvermieter-Tools punkten mit Kontoabruf und automatischer Zuordnung, haben aber teils kein Rechnungswesen und keinen DATEV-Export. Profi-Systeme bieten doppelte Buchführung, EBICS und getrennte Buchungskreise.

### Mietenbuchhaltung und Zahlungsverkehr

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Automatische Sollstellung | Periodische Forderungen je Vertrag (Miete, Vorauszahlungen, Stellplatz, Hausgeld), anteilig bei Ein- und Auszug und bei Mietänderungen. | M | M | M | [53] [54] |
| Mieterkonto mit Verrechnungslogik | Personenkonto je Mietverhältnis mit getrennten Forderungsarten und druckbarem Kontoauszug; Teil- und Überzahlungen nach Tilgungsbestimmung oder gesetzlicher Reihenfolge verrechnen. | M | M | – | [55] [56] |
| Offene-Posten-Verwaltung | Unbezahlte Forderungen und Verbindlichkeiten je Mieter, Eigentümer und Lieferant mit Fälligkeit und Altersstruktur. | M | M | M | [53] [57] |
| Bankanbindung und Umsatzabruf | Umsätze per FinTS/HBCI, EBICS oder PSD2-Schnittstelle abrufen, zusätzlich Dateiimport im Format camt.053. PSD2-Zugriffe müssen alle 180 Tage erneuert werden, EBICS nicht. | M | M | M | [58] [59] |
| Automatischer Zahlungsabgleich | Bankumsätze anhand von Betrag, IBAN, Name und Verwendungszweck den Sollstellungen zuordnen, Regeln lernen, Unklares in eine Klärungsliste legen. | M | M | M | [52] [54] |
| Manuelle Zahlungserfassung | Zahlungen ohne Bankumsatz (bar, Verrechnung) erfassen und quittieren; einfachster Einstieg ohne Bankanbindung. | S | S | – | [52] |
| Abweichende Zahler | Jobcenter, Sozialamt oder Bürgen je Vertrag mit Teilbeträgen hinterlegen, damit der Abgleich Direktzahlungen dem richtigen Mieterkonto zuordnet. | S | S | – | [60] [61] |
| SEPA-Lastschrift mit Mandatsverwaltung | Mandate verwalten, Lastschriftdateien aus den Sollstellungen erzeugen, Vorabankündigung erstellen; bei Rücklastschrift den Posten automatisch wieder öffnen. | K | M | M | [62] [63] |
| Zahlungsläufe mit Freigabe | Zahlungsvorschläge aus fälligen Rechnungen, Eigentümerauszahlungen und Guthaben; Übergabe als Sammelauftrag, Freigabe durch berechtigte Person. | K | M | M | [64] [65] |
| Empfängerüberprüfung im Zahlungsverkehr | Seit 09.10.2025 gleichen Banken Name und IBAN ab. Die Software muss die Prüfergebnisse je Zahlung zurücklesen und Abweichungen vor der Freigabe anzeigen. | K | M | M | [66] [65] |
| Bankkontenabstimmung | Buchsaldo und Banksaldo je Konto gegenüberstellen, nicht abgestimmte Umsätze ausweisen, Anfangs- und Endbestand je Jahr dokumentieren. | – | S | M | [67] [68] |
| Virtuelle Kontonummern und Kontoeröffnung | Virtuelle IBAN je Mieter für nahezu vollständige automatische Zuordnung; Treuhand-, WEG- und Kautionskonten aus der Software eröffnen. | – | K | K | [63] [69] |
| Online-Zahlung im Portal | Offene Posten im Portal über einen Zahlungsdienstleister begleichen, mit Quittung. International Standard, in Deutschland selten. | K | K | – | [70] [71] |

### Mahnwesen und Rückstände

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Mehrstufiges Mahnwesen | Mahnlauf über alle überfälligen Posten mit Stufen, Fristen, Gebühren, Textvorlagen und Mahnsperre je Person. Für Privatvermieter genügt als Muss die einfache Mahnung aus dem Mieterkonto. | M | M | M | [72] [73] |
| Verzugszinsberechnung | Taggenaue Zinsen auf Basis des Basiszinssatzes: fünf Prozentpunkte darüber bei Verbrauchern, neun bei Gewerbe. | K | S | S | [74] [75] |
| Rückstandsüberwachung mit Kündigungsschwelle | Warnung, sobald die gesetzlichen Schwellen für eine Kündigung wegen Zahlungsverzugs erreicht sind; Forderungsaufstellung nach Monaten und Forderungsarten für Anwalt oder Mahnbescheid. | S | S | – | [76] [77] |
| Schonfristzahlung im Kündigungsablauf | Fristlauf und Eingang der Nachzahlung nach einer Verzugskündigung überwachen. Die am 17.12.2026 beschlossene Reform lässt die Schonfristzahlung einmalig auch die ordentliche Kündigung heilen, laut Berichten nicht bei Kleinvermietern mit höchstens drei Wohnungen außerhalb von Gebieten mit abgesenkter Kappungsgrenze. Noch nicht in Kraft. | K | S | – | [78] [79] |
| Übergabe an Inkasso, Anwalt oder Mahnverfahren | Forderungsaufstellung samt Belegen exportieren; Titel, Kosten und Vollstreckungsstand am Konto nachhalten. | K | K | K | [80] [81] |

### Eingangsrechnungen und Buchführung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Eingangsrechnungsbuch mit Umlagezuordnung | Rechnungen mit Belegbild, Objekt, Kostenart, Leistungszeitraum und Kennzeichen umlagefähig oder nicht erfassen, damit sie ohne Doppelerfassung in die Abrechnungen fließen. | M | M | M | [57] [82] |
| E-Rechnungs-Empfang | XRechnung und ZUGFeRD annehmen, prüfen, lesbar darstellen, in die Buchung übernehmen und die Originaldatei unveränderbar archivieren. Für den Empfang genügt rechtlich ein E-Mail-Postfach; aufbewahren müssen auch Privatvermieter die Rechnung im strukturierten Original. | S | M | M | [83] [84] |
| E-Rechnungs-Ausgang | E-Rechnungen und Miet-Dauerrechnungen für optierte Gewerbemieten erzeugen, Neuausstellung bei Änderung der Pflichtangaben; ebenso eigene Rechnungen des Verwalters an unternehmerische Kunden, etwa die Vergütung an die Gemeinschaft. Bei Vermietung nur mit Umsatzsteueroption nötig, dort Muss. | – | M | S | [85] [86] |
| Rechnungsfreigabe im Vier-Augen-Prinzip | Sachliche Prüfung und Freigabe mit Betragsgrenzen und Protokoll; geänderte Bankverbindungen und mögliche Dubletten werden markiert. | – | S | S | [87] [88] |
| Buchführungsart je Buchungskreis | Doppelte Buchführung für professionelle Verwaltung; zahlungsbasierte Sicht (Zufluss und Abfluss) für Privatvermieter und die WEG-Jahresabrechnung, möglichst aus denselben Buchungen. | M | M | M | [89] [90] |
| Musterkontenrahmen und Buchungsvorlagen | Anpassbare Kontenrahmen je Verwaltungsart mit Zuordnung zu SKR 03/04 für den Export; Dauerbuchungen. | – | M | M | [6] [91] |
| Getrennte Buchungskreise und Bankkonten | Eigener Buchungskreis je Objekt, Eigentümer oder WEG mit zugeordneten Konten; Fremdgelder strikt vom Vermögen des Verwalters getrennt. | – | M | M | [92] [93] |
| GoBD-konforme Buchung | Buchungen festschreiben, Korrektur nur per Storno, Änderungen protokollieren, Belege unveränderbar mit der Buchung verknüpfen. | S | M | M | [94] [95] |
| DATEV-Export | Buchungsstapel je Objekt und Zeitraum mit Kontenmapping und Belegbildern; nicht gemappte Konten vor dem Export melden. | K | M | M | [96] [97] |
| Darlehensverwaltung | Darlehen je Objekt mit Tilgungsplan, Trennung in Zins und Tilgung, Restschuld im Zeitverlauf. | K | K | K | [98] [99] |
| Budget- und Liquiditätsplanung | Einnahmen, laufende Kosten und Maßnahmen je Objekt planen, Liquiditätsvorschau, Vergleich Plan gegen Ist. | K | K | S | [100] [101] |

## 5. Steuern und Auswertungen

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Anlage-V-Auswertung je Objekt | Einnahmen und Werbungskosten je Objekt nach Zahlungszeitpunkt in der Struktur der Anlage V, mit Export für Steuersoftware oder Steuerberater. Für Privatvermieter ein zentrales Kaufargument. | M | S | – | [53] [102] |
| AfA- und Anlagenverzeichnis | Anschaffungskosten, Abschreibungsart und Restwerte für Gebäude, Einbauküchen und Möbel; Übernahme der Jahres-AfA in die Anlage-V-Auswertung. | S | K | – | [103] [104] |
| Feststellungserklärung für Grundstücksgemeinschaften | Gemeinschaftliche Einkünfte und Werbungskosten für mehrere Beteiligte aufbereiten, Sonderwerbungskosten einzelnen zuordnen. | K | K | – | [105] [8] |
| Umsatzsteuer bei Gewerbe- und Mischobjekten | Steuerpflicht je Einheit oder Vertrag, Ausweis von Netto, Steuer und Brutto, Steuerschlüssel für Eingangsrechnungen, Auswertung für die Voranmeldung. | – | M | – | [106] [107] |
| Vorsteueraufteilung und Berichtigung | Vorsteuer bei Mischobjekten nach Flächen- oder Umsatzschlüssel aufteilen, Optionsfähigkeit je Mieter prüfen, Berichtigungszeiträume nach § 15a UStG überwachen. | – | K | – | [108] [109] |
| Ausweis nach § 35a EStG | Begünstigte Kostenanteile (Arbeits-, Maschinen- und Fahrtkosten) bei der Rechnungserfassung kennzeichnen und je Mieter oder Eigentümer ausweisen: in der Betriebskostenabrechnung, in der Jahresabrechnung oder als Bescheinigung. | S | S | S | [110] [111] |
| Zinserträge und Kapitalertragsteuer der WEG aufteilen | Erträge aus Rücklagenkonten und einbehaltene Steuer je Eigentümer ausweisen. | – | – | S | [112] [113] |
| Finanz-Dashboard | Cashflow, Einnahmen und Ausgaben, Rendite, Leerstandsquote, Rückstände und Mietausfall je Objekt und Portfolio. | S | S | S | [114] [115] |
| Standardberichte und Eigentümer-Reporting | Sollstellungs- und Mieterliste, Rückstandsliste, Journal, Konten- und Saldenlisten, Einnahmen-Ausgaben-Übersicht; periodische Eigentümerberichte; Export als PDF, Excel, CSV. | M | M | M | [77] [116] |
| Frei konfigurierbare Auswertungen | Eigene Listen aus Stamm- und Bewegungsdaten zusammenstellen und exportieren. | K | S | S | [117] [118] |

## 6. Betriebs- und Heizkostenabrechnung

Fachlich der anspruchsvollste Bereich: regelkonforme Verteilung, formell prüfbares Dokument, Fristenüberwachung. Typische Fehler ohne Software sind falsche Umlageschlüssel, nicht umlagefähige Kosten, vergessene Zeitanteile bei Mieterwechsel und Leerstandskosten, die auf die übrigen Mieter verteilt werden [119].

### Kostenarten und Verteilung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kostenartenkatalog nach § 2 BetrKV | Vorangelegte Kostenarten Nr. 1 bis 17, erweiterbar; jede Buchung trägt das Kennzeichen umlagefähig oder nicht (Verwaltung, Instandhaltung). | M | M | – | [120] [121] |
| Umlagevereinbarung je Mietvertrag | Je Vertrag hinterlegen, welche Kostenarten und Schlüssel vereinbart sind; nicht vereinbarte Positionen werden für diesen Mieter nicht umgelegt. | M | M | – | [122] [123] |
| Periodengerechte Abgrenzung | Je Kostenart Leistungs- oder Abflussprinzip wählbar; für Heiz- und Warmwasserkosten ist das Leistungsprinzip zwingend. | M | M | M | [82] [124] |
| Konfigurierbare Umlageschlüssel | Wohnfläche (gesetzlicher Standard im Mietrecht), Miteigentumsanteile (gesetzlicher Standard in der WEG), Personen, Einheiten, Verbrauch, Festbetrag oder Direktzuordnung, je Kostenart und Objekt. | M | M | M | [125] [126] |
| Vorwegabzug für gemischt genutzte Objekte | Kosten, die Gewerbeeinheiten überproportional verursachen, vorab herausrechnen; Abrechnungskreise für Wohnen und Gewerbe. | K | S | – | [127] [128] |
| Taggenaue Abrechnung bei Mieterwechsel | Zeitabhängige Kosten taggenau, verbrauchsabhängige nach Zwischenständen aufteilen; eigene Abrechnung für Vor- und Nachmieter. | M | M | – | [104] [129] |
| Leerstand als eigene Abrechnungspartei | Leerstehende oder selbstgenutzte Einheiten erhalten ihren Kostenanteil zulasten des Eigentümers; keine Umverteilung auf die übrigen Mieter. | M | M | – | [130] [131] |
| Gewerbliche Nebenkostenabrechnung | Bei Umsatzsteueroption Abrechnung netto mit Umsatzsteuerausweis; frei vereinbarte Kostenarten außerhalb der BetrKV (Verwaltung, Center-Management) mit konkreter Bezeichnung und Kostendeckel. | – | S | – | [132] [133] |

### Zähler und Heizkosten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Heizkostenabrechnung | Eigene Abrechnung mit Grund- und Verbrauchsanteil (50 bis 70 % nach Verbrauch) oder Übernahme der Einzelergebnisse des Messdienstleisters. | M | M | M | [134] [104] |
| Pflichtangaben nach § 6a HeizkostenV | Energieträgermix, Steuern und Abgaben, Entgelte für Messausstattung, witterungsbereinigter Vorjahresvergleich, Vergleich mit einem Durchschnittsnutzer. | M | M | M | [135] [136] |
| Unterjährige Verbrauchsinformation | Monatliche Verbrauchswerte aus fernablesbaren Geräten per Portal, App, E-Mail oder Brief bereitstellen; Nutzer aktiv benachrichtigen und den Zeitpunkt protokollieren. Ab 2027 praktisch flächendeckend. | S | M | S | [137] [135] |
| Zwischenablesung und Ersatzverteilung | Bei Nutzerwechsel Zwischenablesung anstoßen; fehlt sie, nach Gradtagszahlen oder zeitanteilig verteilen; Schätzung bei Geräteausfall kennzeichnen. | S | S | S | [138] [9] |
| Brennstoffbestandsführung | Anfangsbestand, Lieferungen und Endbestand für Heizöl, Pellets oder Flüssiggas; Endbestand wird Anfangsbestand der Folgeperiode. | S | S | S | [139] [140] |
| Wärmepumpen abrechnen | Strom der Wärmepumpe als Heizkostenart führen und über Wärmemengenzähler verteilen. | S | S | S | [141] [142] |
| CO2-Kostenaufteilung | Wohngebäude: Zehn-Stufen-Modell nach CO2-Ausstoß je Quadratmeter. Nichtwohngebäude: hälftige Teilung. Neu: Für Heizungen nach § 43 GModG kommt laut Sekundärquellen ab 2028 ein zweiter Rechenweg mit pauschaler Halbteilung, der auch Gasnetzentgelte erfasst. Ausweis in der Abrechnung, sonst 3 % Kürzungsrecht. | M | M | S | [143] [144] |
| Erstattung für selbstversorgende Mieter | Bei Gasetagenheizung eingereichte Lieferantenrechnungen erfassen, Vermieteranteil berechnen und erstatten; Frist zwölf Monate. | S | S | – | [145] [146] |

### Abrechnung, Versand und Einwendungen

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Abrechnungsdokument mit Mindestangaben | Gesamtkosten je Kostenart, erläuterter Schlüssel, eigener Anteil, Vorauszahlungen und Saldo; Vorwegabzüge und Zeitanteile offen ausgewiesen. | M | M | – | [147] [119] |
| Überwachung der Abrechnungsfrist | Fristende zwölf Monate nach Periodenende je Objekt berechnen und mit Ampel überwachen; maßgeblich ist der Zugang beim Mieter. | M | M | – | [148] [119] |
| Plausibilitätsprüfung vor Freigabe | Vorjahresvergleich je Kostenart, fehlende Zählerstände, Summendifferenzen und nicht vereinbarte Kostenarten melden. | S | S | S | [149] [140] |
| Anpassung der Vorauszahlungen | Vorschlag je Mieter aus dem Abrechnungsergebnis, Erklärung in Textform, Anpassung der Sollstellung; kein pauschaler Sicherheitszuschlag. | S | S | – | [150] [151] |
| Verbuchung im Mieterkonto | Nachzahlungen und Guthaben mit Fälligkeit buchen und mit Zahlungen abgleichen. | S | M | – | [119] [126] |
| Korrekturabrechnung mit Versionierung | Versandte Abrechnungen festschreiben; Korrektur als neue Version mit Differenzbuchung. Warnung, wenn die Nachforderung nach Fristablauf das ursprüngliche Ergebnis übersteigt. | S | S | – | [152] [153] |
| Versand mit Zugangsdokumentation | Stapelversand per Brief, E-Mail oder Portal; Versandart, Datum und Zugangsnachweis je Mieter speichern. Das allgemeine Versandprotokoll für alle übrigen Schreiben steht in [Kategorie 10](#10-dokumente-vorlagen-und-schriftverkehr). | M | M | – | [154] [155] |
| Digitale Belegeinsicht | Belege einer Abrechnung bündeln und auf Anforderung über Portal oder befristeten Link bereitstellen. Seit 2025 bei Wohnraum zulässig; bei Gewerbe nur mit Vereinbarung. | S | S | – | [156] [157] |
| Einwendungsmanagement | Einwendungen als Vorgang mit Eingangsdatum, Kostenart, Status und Antwort; Ende der Zwölf-Monats-Frist berechnen. | K | S | – | [148] [155] |

### Besondere Kostenarten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Kabel-TV-Sperre und Glasfaserentgelt | Laufende TV- und Breitbandentgelte sind seit 01.07.2024 nicht mehr umlagefähig. Das Glasfaserbereitstellungsentgelt als eigene Kostenart mit Jahres- und Gesamtobergrenze führen (Werte per Parameter: geltend 60 EUR je Jahr und 540 EUR gesamt; eine Novelle hat der Bundestag am 17.12.2026 beschlossen, sie ist noch nicht verkündet). | S | S | S | [158] [159] |
| Grundsteuer | Bescheide je Objekt und Jahr hinterlegen, Umlage gegen den festgesetzten Betrag prüfen, Nachveranlagungen dem richtigen Jahr zuordnen. | S | S | – | [160] [161] |
| Mieterstrom und Gebäudestrom | Strom aus Photovoltaik außerhalb der Betriebskostenabrechnung als eigenes Abrechnungsverhältnis führen oder per Schnittstelle von Spezialdiensten übernehmen. | K | K | K | [162] [163] |
| Ladeinfrastruktur | Ladepunkte Stellplätzen und Nutzern zuordnen, Verbräuche übernehmen, vom Allgemeinstrom abziehen und nutzerbezogen abrechnen. | K | K | K | [164] [165] |

## 7. WEG-Verwaltung

WEG-Verwaltung ist fachlich ein eigenes Produkt. Der Pflichtkern folgt aus § 28 WEG (Wirtschaftsplan, Jahresabrechnung, Vermögensbericht), § 24 WEG (Einberufung, Niederschrift, Beschluss-Sammlung) und §§ 23, 25 WEG (Versammlung, Umlaufbeschluss, Stimmrecht). Die Priorität gilt hier nur für WEG-Verwalter.

### Stammdaten und Kostenverteilung

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Eigentümer- und Einheitenstamm mit Miteigentumsanteilen | Eigentümer (auch mehrere je Einheit), Miteigentumsanteile, Flächen und Stimmrechte je Sondereigentumseinheit. | M | [166] [167] |
| Teilungserklärung als strukturierte Stammdaten | Miteigentumsanteile, Sondernutzungsrechte, Stimmrechtsregelung und abweichende Kostenverteilung beim Anlegen einer Gemeinschaft übernehmen. | S | [168] |
| Verteilerschlüssel mit Beschlussbezug | Schlüssel je Kostenart, per Beschluss änderbar, mit Beschlussreferenz und Stichtag historisiert. | M | [169] [170] |
| Untergemeinschaften und Abrechnungskreise | Kosten und Rücklagen hausweise führen; trotzdem eine einheitliche Jahresabrechnung der Gesamtgemeinschaft. | S | [171] [172] |
| Eigentümerwechsel-Assistent | Wechsel zum Datum der Grundbuchumschreibung; Sollstellungen, Sonderumlagen und Abrechnungsspitze treffen den Eigentümer, der bei Fälligkeit eingetragen ist. | M | [173] [174] |

### Wirtschaftsplan, Hausgeld und Rücklagen

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Wirtschaftsplan mit Vorschussberechnung | Voraussichtliche Einnahmen und Ausgaben, Anteil je Einheit, Rücklagenzuführung; Beschlussvorlage für die Vorschüsse. | M | [175] [176] |
| Hausgeld-Sollstellung aus dem Beschluss | Periodische Sollstellungen je Eigentümerkonto, getrennt nach Bewirtschaftung und Rücklage. | M | [177] [178] |
| Sonderumlagen | Gesamtbetrag, Schlüssel, Einzelbeträge und Fälligkeit oder Raten; automatische Sollstellung und Ausweis in der Jahresabrechnung. | M | [179] [180] |
| Rücklagenverwaltung mit Soll und Ist | Erhaltungsrücklage und weitere Rücklagen getrennt mit Anfangsbestand, tatsächlichen Zuführungen, Entnahmen und Endbestand; geschuldete Beiträge zusätzlich ausweisen. | M | [181] [182] |
| Eigene Bankkonten je Gemeinschaft | Konten lauten auf die Gemeinschaft als Inhaberin, nicht auf den Verwalter; strikt getrennt gebucht. | M | [93] [92] |
| Forderungsaufstellung für Klage und Zwangsversteigerung | Hausgeldrückstände je Eigentümer nach Zeiträumen aufstellen, für die gerichtliche Durchsetzung und die Anmeldung in der Zwangsversteigerung. | M | [73] [183] |

### Jahresabrechnung und Berichte

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Jahresabrechnung mit Gesamt- und Einzelabrechnung | Reine Einnahmen-Ausgaben-Rechnung des Kalenderjahres; Einzelabrechnungen verteilen nach den hinterlegten Schlüsseln. | M | [175] [184] |
| Abrechnungsspitze als Beschlussvorlage | Differenz zwischen Vorschuss-Soll und Kostenanteil je Einheit; beschlossen werden seit der Reform 2020 nur Nachschüsse oder die Anpassung der Vorschüsse. | M | [185] [186] |
| Vermögensbericht | Stand der Rücklagen und Aufstellung des wesentlichen Gemeinschaftsvermögens, jedem Eigentümer bereitzustellen. | M | [187] [175] |
| Heizkosten in der WEG-Abrechnung | Verbrauchsabhängige Verteilung in den Einzelabrechnungen, tatsächliche Zahlungen in der Gesamtabrechnung; Abgrenzung ausweisen. | M | [188] [189] |
| Kostenzuordnung bei baulichen Veränderungen | Kosten einem abweichenden Kreis kostentragender Eigentümer zuordnen; dafür das Abstimmungsverhalten je Eigentümer speichern. | S | [190] [191] |

### Eigentümerversammlung und Beschlüsse

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Einladungsmanagement | Einladung in Textform mit Tagesordnung und Anlagen; Kontrolle der Einberufungsfrist (soll mindestens drei Wochen betragen), Versanddokumentation. | M | [192] [193] |
| Beschlussvorlagen und Tagesordnungs-Bausteine | Anpassbare Texte für wiederkehrende Punkte; Zahlen aus Wirtschaftsplan und Abrechnung werden eingesetzt. | S | [194] [193] |
| Vollmachten und Vertretung | Stimmrechtsvollmachten in Textform je Versammlung erfassen und bei Anwesenheit und Abstimmung berücksichtigen. | S | [195] [167] |
| Anwesenheit und Abstimmung | Anwesenheit erfassen, Ergebnis je Beschluss nach Kopf-, Objekt- oder Wertprinzip und für qualifizierte Mehrheiten berechnen. | M | [196] [197] |
| Hybride und virtuelle Versammlung | Online-Teilnahme mit Rede- und Stimmrecht; Gestattungsbeschlüsse mit Laufzeit verwalten, Präsenzpflicht der Übergangsregel bis 2028 beachten. | S | [198] [199] |
| Niederschrift mit Unterschriften-Ablauf | Protokoll mit Beschlusswortlaut, Ergebnis und Verkündung; erforderliche Unterschriften digital oder auf Papier einholen. | M | [192] [196] |
| Digitaler Umlaufbeschluss | Abstimmung in Textform über Portal oder E-Mail mit Frist und Ergebnisfeststellung; Allstimmigkeit oder vorab beschlossene Mehrheit für einen einzelnen Gegenstand. | S | [200] [201] |
| Beschluss-Sammlung | Beschlüsse und Urteilsformeln fortlaufend nummeriert mit Wortlaut, Ort und Datum; Vermerke zu Anfechtung und Aufhebung; Einsicht für Eigentümer. | M | [192] [202] |
| Beschlussumsetzung verfolgen | Aus Beschlüssen Aufgaben, Aufträge und Fristen ableiten; Umsetzungsstand für Beirat und Eigentümer sichtbar. | K | [196] [203] |
| Anträge auf bauliche Veränderungen | Anträge auf Balkonkraftwerk, Wallbox, Barriereabbau oder Einbruchschutz mit Status und Auflagen führen und als Tagesordnungspunkt vorschlagen. | S | [204] [205] |

### Beirat und Verwalterorganisation

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Digitale Belegprüfung für den Beirat | Beiräte sehen Rechnungen, Belege und Kontoauszüge online ein und dokumentieren Prüfvermerke. | S | [206] [207] |
| Verwalterbestellung und Vertragslaufzeiten | Bestellungsbeschluss, Zeitraum und Vertrag je Gemeinschaft; Erinnerung an das Ende und das Zeitfenster für die Wiederbestellung. | S | [208] [209] |
| Verwaltervergütung abrechnen | Grundvergütung je Einheit automatisch buchen, Sondervergütungen leistungsbezogen erfassen und bei Bedarf einzelnen Eigentümern zuordnen. | S | [210] [211] |
| Nachweise für Zertifizierung und Weiterbildung | Zertifikate nach § 26a WEG und Weiterbildungsstunden (20 Stunden in drei Jahren) je Person erfassen und an das Fristende erinnern. | K | [212] [213] |

Sollstellung, Lastschrift, Zahlungsabgleich, Mahnwesen und getrennte Buchungskreise stehen mit eigener WEG-Priorität in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr). Das Eigentümerportal steht in [Kategorie 9](#9-kommunikation-portale-und-vorgangsmanagement), der Ausweis nach § 35a EStG in [Kategorie 5](#5-steuern-und-auswertungen).

## 8. Sondereigentumsverwaltung und Eigentümerabrechnung

Bei der Sondereigentumsverwaltung (SEV) verwaltet der Verwalter eine vermietete Eigentumswohnung für deren Eigentümer. Zentral ist die Brücke zwischen der Abrechnung der Gemeinschaft und der Betriebskostenabrechnung des Mieters. Die Priorität gilt für Verwalter, die für Dritte vermieten.

| Funktion | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Kombiniertes WEG- und SEV-Objektmodell | Dieselbe Einheit in der WEG (Eigentümer gegenüber Gemeinschaft) und in der SEV (Eigentümer gegenüber Mieter) führen; Mietkonto, WEG-Konto und Rücklagenkonto bleiben getrennt. | M | [91] [214] |
| Übernahme der WEG-Einzelabrechnung in die Mieterabrechnung | Positionen als umlagefähig oder nicht kennzeichnen, mit dem Mietvertrag abgleichen und, wenn dort nichts anderes vereinbart ist, mit dem Schlüssel der Gemeinschaft an den Mieter weitergeben. Warnung, wenn die WEG-Abrechnung fehlt: Die Zwölf-Monats-Frist läuft trotzdem. | M | [215] [216] |
| Eigentümerabrechnung mit Auszahlung | Mieteinnahmen, Hausgeld, Verwaltervergütung und sonstige Ausgaben je Eigentümer und Zeitraum abrechnen; Überschuss als Auszahlung vorschlagen, Unterdeckung anfordern. | M | [91] [178] |

Getrennte Buchungskreise und Konten je Eigentümer stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr), das Eigentümer-Reporting in [Kategorie 5](#5-steuern-und-auswertungen).

## 9. Kommunikation, Portale und Vorgangsmanagement

Telefon (82 %), Brief (66 %) und E-Mail (58 %) dominieren den Kontakt zwischen Mietern und Verwaltung; Portale und Apps nutzt 1 %, vor allem weil sie nicht angeboten werden [217]. Portal und App gehören bei Software für Verwalter trotzdem zum erwarteten Standard. Weil die meisten Mieter sie nicht nutzen, müssen Telefon, Brief und E-Mail gleichwertig im selben Vorgang landen. In einer Ausschreibung für über 5.000 Einheiten war das Online-Portal im WEG-Teil zwingend [168]; die Lückenanalyse hält das Eigentümerportal deshalb für ein Muss. Die Tabelle führt es als Soll, weil es keine gesetzliche Pflicht gibt.

### Portal und App für Mieter und Eigentümer

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Dokumente im Portal | Abrechnungen, Verträge, Protokolle und Schreiben je Mietverhältnis oder Eigentümer abrufbar; Benachrichtigung bei neuen Dokumenten. | K | S | S | [52] [218] |
| Schadens- und Anliegenmeldung mit Status | Geführte Meldung mit Kategorie, Ort und Fotos; Bearbeitungsstand und Termine sichtbar. Meistgenutzte Portalfunktion. | K | S | S | [1] [219] |
| Mietkonto und Zahlungsübersicht | Kontostand, Sollstellungen, Zahlungen und offene Posten einsehen. | K | S | S | [220] [221] |
| Stammdaten und Anträge selbst pflegen | Kontaktdaten und Bankverbindung ändern, SEPA-Mandat erteilen, Standardanträge stellen; Änderungen laufen über eine Freigabe. | K | S | S | [1] [222] |
| Eigentümer- und Beiratsportal | Verwaltungsunterlagen, Protokolle und Beschluss-Sammlung online; erweiterte Leserechte für Beiräte. | – | S | S | [203] [223] |
| Zählerstand melden | Zählerstand per App mit Foto erfassen; Plausibilisierung, optional Bilderkennung. | K | K | – | [224] [225] |
| Sichtbarkeit der Portalinhalte je Rolle | Je Dokument, Vorgang und Nachricht festlegen, was Mieter, Eigentümer, Beiräte und Dienstleister sehen. Muss, sobald ein Portal angeboten wird. Interne Benutzerrollen und Audit-Log stehen in [Kategorie 14](#14-plattform-sicherheit-und-datenschutz). | M | M | M | [226] [227] |
| Benachrichtigungen | Push und E-Mail bei neuen Dokumenten, Terminen und Statuswechseln; Kanal und Häufigkeit einstellbar. | S | S | S | [1] [52] |
| Barrierefreiheit | Bedienbar mit Tastatur und Screenreader, Erklärung zur Barrierefreiheit. Ob ein Mieterportal unter das Barrierefreiheitsstärkungsgesetz fällt, hängt vom Einzelfall ab (Vertragsabschluss online). | S | S | S | [228] [229] |
| Mehrsprachigkeit | Portal, App und Systembenachrichtigungen in mehreren Sprachen, Sprache je Nutzer. | K | K | K | [230] [231] |
| Eigenes Branding | Logo, Farben und Absender der Verwaltung in Portal, E-Mails und Schreiben. | – | K | K | [232] |

### Vorgangsmanagement

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Zentrales Vorgangs- und Ticketsystem | Jedes Anliegen als Vorgang mit Objekt-, Einheiten- und Personenbezug, Status, Priorität und Verlauf; Vorlagen und Checklisten je Vorgangsart. | K | S | S | [233] [234] |
| Eingang aus allen Kanälen | E-Mail, Portal, Telefon und Messenger landen in einer gemeinsamen Inbox und werden zum Vorgang; Absender werden Kontakt und Einheit zugeordnet. | – | S | S | [235] [1] |
| Regelbasierte Abläufe | Eingang bestätigen, Zuständige informieren, Status setzen, Meldende auf dem Laufenden halten; Überfälliges hervorheben. | – | S | S | [236] [237] |
| Zuständigkeiten und Vertretung | Automatische Zuweisung nach Objekt, Vorgangsart und Team; Vertretung bei Abwesenheit; interne Notizen. | – | S | S | [238] [235] |
| Priorisierung, Notfall-Routing und Eskalation | Dringlichkeitsstufen mit Reaktionsfristen; Notfälle an Bereitschaft oder Notdienst; Eskalation bei Fristüberschreitung. | – | K | K | [203] [239] |
| Kalender mit Terminbuchung | Termine mit Objekt- und Vorgangsbezug, Outlook-Synchronisation, Online-Buchung freier Zeitfenster. | K | K | K | [33] [235] |
| Einwilligung zur Datenweitergabe an Handwerker | Bei der Schadensmeldung abfragen und dokumentieren, ob Telefonnummer und E-Mail an den Handwerker gehen dürfen. | K | S | S | [240] [234] |

### Kanäle

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| E-Mail-Integration mit Team-Postfach | Postfächer anbinden; E-Mails Objekt, Person und Vorgang zuordnen, im Team sichtbar, Antworten mit Textbausteinen. | K | S | S | [235] [54] |
| Telefonie-Integration | Bei eingehenden Anrufen öffnet sich die Kontaktakte; Anrufe werden mit Zeit und Notiz protokolliert. | – | K | K | [241] [242] |
| Direktnachrichten und Chat | Nachrichten im Portal mit Bezug zu Einheit oder Vorgang, abgelegt in der Kontakthistorie. | K | K | K | [243] [244] |
| Messenger-Anbindung | WhatsApp-Nachrichten über die Business-Plattform in der gemeinsamen Inbox; nur mit Einwilligung. | K | K | – | [235] [245] |
| Rundnachrichten bei Störungen | Alle Betroffenen eines Hauses per Push, E-Mail oder SMS informieren, etwa bei Wasserabstellung. | K | K | K | [246] [52] |
| Digitales Schwarzes Brett und Umfragen | Aushänge und Termine je Objekt; Stimmungsbilder per Umfrage, klar getrennt von rechtsverbindlichen Beschlüssen. | K | K | K | [247] [203] |

## 10. Dokumente, Vorlagen und Schriftverkehr

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Strukturierte Dokumentenablage | Digitale Objekt- und Mieterakte mit Dokumentarten, Schlagworten und Mehrfachzuordnung; Upload per Scan, E-Mail oder App-Foto; eigene Ordner. | M | M | M | [248] [249] |
| Vorlagen und Serienbriefe | Vorlagenbibliothek mit Platzhaltern und Briefkopf für Mieterhöhung, Mahnung, Bestätigungen und Ankündigungen; Ablage jedes Schreibens in der Akte. | M | M | M | [250] [251] |
| Bescheinigungen aus dem Mieterkonto | Mietschuldenfreiheit, Mietbescheinigung und Zahlungsbestätigung auf Knopfdruck aus Vertrags- und Kontodaten. | S | S | – | [252] [253] |
| Archiv mit Aufbewahrungsfristen | Unveränderbare, versionierte Ablage mit Frist je Dokumentart (acht Jahre Buchungsbelege, zehn Jahre Bücher und Abschlüsse, sechs Jahre Geschäftsbriefe) und Löschvorschlag. In der WEG-Verwaltung sind Beschluss-Sammlung, Niederschriften und Teilungserklärung dauerhaft aufzubewahren und vom Löschvorschlag auszunehmen. | S | M | M | [254] [255] |
| Versandkanal je Empfänger und Dokumenttyp | Bevorzugten Kanal und Zustimmung zur elektronischen Korrespondenz hinterlegen; Serienversand teilt automatisch auf; Warnung bei Dokumenten mit Schriftform. | S | S | S | [256] [257] |
| Versand- und Zugangsprotokoll | Versandzeit, Kanal, Empfänger und Abruf oder Zustellbeleg unveränderbar speichern; fristgebundene Sendungen ohne Nachweis markieren. Für Betriebskostenabrechnungen ist der Zugangsnachweis Muss, siehe [Kategorie 6](#6-betriebs--und-heizkostenabrechnung). | S | S | S | [258] [259] |
| Hybridpost | Schreiben per Schnittstelle an einen Druck- und Versanddienst übergeben, auch als Einschreiben; Status und Kosten je Sendung. | K | S | S | [260] [261] |
| Texterkennung und Volltextsuche | Eingehende Dokumente per Texterkennung durchsuchbar machen; Volltextsuche über alle Dokumente. Automatische Klassifizierung und Zuordnung stehen in [Kategorie 13](#13-ki-und-automatisierung). | K | K | K | [235] [262] |

## 11. Instandhaltung, Technik und Dienstleister

Rückgrat ist die Kette Meldung → Vorgang → Angebot und Auftrag → Rückmeldung → Rechnung → Abschluss. Professionelle Systeme decken sie ab, oft über Zusatzplattformen; Lösungen für Privatvermieter sind hier dünn [52]. Die Prüfpflichten sind auf viele Regelwerke verteilt und werden oft noch in Excel geführt [263].

### Aufträge und Dienstleister

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Dienstleister- und Handwerkerdatenbank | Stammdaten mit Gewerken, Objektzuordnung, Konditionen und Historie aller Beauftragungen. | S | S | S | [264] [265] |
| Auftragsvergabe aus dem Vorgang | Auftrag mit Objekt, Beschreibung, Fotos und Kontaktdaten erzeugen und elektronisch übermitteln; Status läuft zurück. | K | S | S | [264] [234] |
| Angebotseinholung und Preisspiegel | Anfragen an mehrere Dienstleister, Gegenüberstellung, Übernahme des angenommenen Angebots in den Auftrag. Seit dem BGH-Urteil vom 27.03.2026 nicht starr erzwingen, aber als Entscheidungsgrundlage dokumentieren. | – | S | S | [266] [267] |
| Rechnungseingang zum Auftrag | Rechnungen (PDF und E-Rechnung) dem Auftrag zuordnen; Prüfung, Freigabe und Buchung stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr). | – | S | S | [268] [269] |
| Handwerkerportal oder -App | Dienstleister nehmen Aufträge digital an, melden Termin und Erledigung zurück und reichen die Rechnung im Vorgang ein. | – | K | K | [266] [270] |
| Rahmenverträge und Freigabegrenzen | Regeln, bis zu welcher Auftragshöhe ohne Rückfrage beauftragt wird; optional legen Dienstleister Kleinaufträge selbst an. | – | K | K | [271] [266] |
| Wartungs- und Dienstleisterverträge | Verträge mit Leistungsumfang, Kosten, Laufzeit und Kündigungsfrist; Erinnerung vor Fristablauf. | S | S | S | [272] [273] |

### Wartung, Prüffristen und Betreiberpflichten

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Prüf- und Wartungsfristenkalender je Anlage | Jede Pflicht mit Intervall, Fälligkeit, Verantwortlichem und Prüfprotokoll an Objekt oder Anlage; Erinnerung vor Fälligkeit. | K | S | S | [263] [1] |
| Vorkonfigurierter Pflichtenkatalog | Vorlagen mit typischen Pflichten und Intervallen (Legionellen, Aufzug, Rauchwarnmelder, Spielplatz, Feuerstättenschau, Heizungsprüfung), je Objekt aktivierbar; muss bei Rechtsänderungen gepflegt werden. | K | S | S | [274] [275] |
| Trinkwasser- und Legionellenmanagement | Probenahmetermine, Laborbefunde und Folgetermine; beim Erreichen des Maßnahmenwerts Ablauf für Ursachenklärung, Risikoabschätzung und Information von Gesundheitsamt und Bewohnern. | K | S | S | [276] [277] |
| Aufzugsverwaltung | Haupt- und Zwischenprüfung, Prüfberichte, Mängelverfolgung, Wartungsvertrag, Notrufdienst. | – | S | S | [278] [279] |
| Rauchwarnmelder-Verwaltung | Bestand je Einheit und Raum mit Einbaudatum, jährlicher Inspektion und Austausch; Zuständigkeit je Bundesland hinterlegbar. | S | S | S | [280] [281] |
| Verkehrssicherungs-Begehungen | Wiederkehrende Kontrollgänge nach Prüfkatalog planen und als Protokoll archivieren; Ampelstatus je Objekt. | K | S | S | [282] [275] |
| Mobile Objektbegehung | Begehung per Smartphone mit Checklisten, Fotos und Mängelerfassung, auch offline; Mängel erzeugen direkt Vorgänge. | – | S | S | [283] [284] |
| Hausmeister- und Dienstleister-App | Aufgabenlisten und wiederkehrende Tätigkeiten mit Rückmeldung; Leistungsnachweis per QR-Code am Objekt. | – | K | K | [285] [286] |

### Technische Daten, Planung und Versicherung

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Technische Anlagenstammdaten | Anlagen je Objekt (Heizung, Aufzug, Lüftung, Trinkwasser, Brandschutz) mit Hersteller, Baujahr, Wartungsfirma, Dokumenten und Störungshistorie. | K | S | S | [287] [288] |
| Gewährleistungsverfolgung | Abnahmedatum, Vertragsgrundlage und Fristende je Auftrag; Erinnerung vor Ablauf. | K | S | S | [289] [290] |
| Mehrjährige Erhaltungsplanung | Maßnahmenplan je Objekt und Bauteil mit Kostenschätzung und Priorität; Abgleich mit Rücklage oder Budget. | K | S | S | [291] [292] |
| Instandhaltungsbudget und Kostenauswertung | Jahresbudget je Objekt mit Vergleich Plan gegen Ist; Auswertung nach Einheit, Gewerk und Dienstleister. | K | S | S | [293] |
| Sanierungs-Projektakte mit Fördermitteln | Größere Maßnahmen als Projekt mit Budget, Gewerken, Beschlüssen und Abnahme; Förderprogramme mit Antragszeitpunkt, Auflagen und Auszahlung nachhalten. | K | K | K | [294] [295] |
| Versicherungsverwaltung | Policen je Objekt mit Versicherer, Sparte, Deckung, Selbstbehalt, Beitrag, Laufzeit und Kündigungsfrist. | S | S | S | [296] [297] |
| Versicherungsschaden mit Schadenakte | Vorgang als Versicherungsfall kennzeichnen, Meldung an Versicherer oder Makler, Regulierungsstand und Erstattungen verfolgen. | K | S | S | [297] [265] |
| Digitale Schließsysteme | Zutrittsrechte für Allgemeinbereiche zentral vergeben, beim Mieterwechsel digital übergeben, Handwerkern befristet Zugang geben. | – | K | K | [298] [299] |

## 12. Energie, Messtechnik und ESG

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Energieausweis-Verwaltung | Art, Ausstellungsdatum, Kennwerte und Ablauf nach zehn Jahren je Gebäude; Erinnerung vor Ablauf, Übernahme der Pflichtangaben ins Inserat, Nachweis der Vorlage. Ab 01.01.2027 gilt für neu ausgestellte Ausweise ein erweiterter Katalog; ältere Ausweise bleiben bis zum Ablauf gültig, deshalb beide Kataloge je nach Ausstellungsdatum vorhalten. | S | S | S | [300] [301] |
| Übersicht der Messausstattung | Je Gerät Einbaudatum, Fernablesbarkeit und Interoperabilität führen und gegen die Stichtage 31.12.2026 und 31.12.2031 prüfen; Warnliste für drohende Kürzungsrechte. | S | S | S | [302] [303] |
| Heizungspflichten verfolgen | Je Heizungsanlage Einbaudatum, Energieträger und Zahl der Einheiten; daraus Fristen für Heizungsprüfung, hydraulischen Abgleich und Termine aus dem Feuerstättenbescheid ableiten. | K | S | S | [304] [305] |
| ESG- und CO2-Monitoring | Verbrauchs- und Emissionskennzahlen je Gebäude, Vergleich mit Zielpfaden, Simulation von Sanierungsmaßnahmen, Export für Berichte. | – | K | K | [306] [307] |
| Heizungsmonitoring und Störmeldungen | Schnittstelle zu Fernüberwachungssystemen; Störungen werden automatisch als Vorgang angelegt. | – | K | K | [308] [309] |

CO2-Kostenaufteilung, Verbrauchsinformation, Mieterstrom und Ladeinfrastruktur stehen in [Kategorie 6](#6-betriebs--und-heizkostenabrechnung).

## 13. KI und Automatisierung

KI ist 2026 ein etabliertes Differenzierungsmerkmal. In Deutschland werben unter anderem Aareon, casavi, DOMUS und Impower damit, in den USA AppFolio, Yardi und DoorLoop mit KI-Agenten. Die meisten Quellen betonen: Vorschläge und Entwürfe bleiben prüf- und freigabepflichtig, rechtlich relevante Themen bleiben beim Menschen. Einzelne Anbieter werben dagegen mit selbstständig handelnder KI.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Belegerkennung mit Kontierungsvorschlag | Rechnungsdaten aus PDF oder Scan auslesen und Objekt, Kostenart und Buchung vorschlagen. Mit der E-Rechnung sinkt der Nutzen reiner Texterkennung. | K | K | K | [88] [87] |
| Automatische Verbuchung von Standardfällen | Wiederkehrende Bankumsätze und Rechnungen regel- und lernbasiert buchen; nur Abweichungen werden vorgelegt. Geht über den Zahlungsabgleich in Kategorie 4 hinaus, weil auch Ausgaben und Rechnungen gebucht werden. | – | K | K | [310] [311] |
| Posteingangs-Triage | Eingehende E-Mails, Briefe und Portalnachrichten nach Anliegen und Dringlichkeit sortieren, Objekt und Vorgang zuordnen, Antwort entwerfen. | K | K | K | [312] [313] |
| Chatbot und Telefonassistent | Standardfragen rund um die Uhr beantworten, Meldungen aufnehmen, Vorgänge anlegen, Notfälle an Menschen oder Notdienst weiterleiten. | – | K | K | [314] [315] |
| Vorqualifizierung von Schadensmeldungen | Meldungen kategorisieren, fehlende Angaben ergänzen, Gewerk und Dringlichkeit vorschlagen. | – | K | K | [1] |
| Assistent und Agenten in natürlicher Sprache | Fragen zu Beständen beantworten, Auswertungen erstellen, Schreiben entwerfen, mehrstufige Abläufe anstoßen; Aktionen bleiben nachvollziehbar. | – | K | K | [316] [317] |
| KI-Kennzeichnung | Assistenten im Kundenkontakt geben sich als KI zu erkennen, erzeugte Inhalte werden gekennzeichnet. Pflicht nach Art. 50 KI-Verordnung seit 02.08.2026, sobald solche Funktionen angeboten werden. | M | M | M | [318] [319] |

## 14. Plattform, Sicherheit und Datenschutz

Die Software gibt Zahlungen frei und enthält Bank- und Personendaten. Hosting in Deutschland oder der EU ist am deutschen Markt faktisch Ausschlusskriterium.

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Zwei-Faktor-Anmeldung | Zweiter Faktor per Authenticator-App mit Backup-Codes, erzwingbar je Rolle; Single Sign-on für größere Verwaltungen als Option. | M | M | M | [320] [321] |
| Hosting in Deutschland oder der EU | Datenhaltung und Backups im Europäischen Wirtschaftsraum, belegt durch Zertifikat nach ISO 27001; Standort und Unterauftragnehmer dokumentiert. | M | M | M | [30] [322] |
| Automatische Backups und Wiederherstellung | Tägliche verschlüsselte Sicherungen auf getrennten Servern mit getesteter Wiederherstellung. | M | M | M | [322] [323] |
| Auftragsverarbeitungsvertrag und Datenschutz-Dokumentation | Vertrag nach Art. 28 DSGVO digital abschließbar, Beschreibung der technischen und organisatorischen Maßnahmen, Liste der Unterauftragnehmer, Meldeweg für Datenschutzvorfälle. | M | M | M | [324] [325] |
| Löschkonzept mit Fristen und Sperrung | Regelbasierte Löschung oder Anonymisierung von Interessenten-, Bewerber- und Altmieterdaten; Daten unter Aufbewahrungspflicht werden gesperrt statt gelöscht; Löschprotokoll. | M | M | M | [326] [327] |
| Betroffenenauskunft | Alle Daten zu einer Person auf Knopfdruck zusammenstellen und exportieren; Anfrage und Monatsfrist als Vorgang verfolgen. | S | S | S | [226] |
| Rollen- und Rechtekonzept | Rollen mit Rechten je Funktion und je Objekt oder Mandant; Zahlungsfreigaben getrennt berechtigbar. | K | M | M | [30] [328] |
| Mandantenfähigkeit | Strikte Trennung der Daten je Verwaltungsfirma; der Mandant ist die Verwaltung, der Buchungskreis das Objekt oder die Gemeinschaft. | – | M | M | [232] [329] |
| Audit-Log | Protokoll, wer wann welche Daten angesehen, geändert, exportiert oder freigegeben hat; durchsuchbar und exportierbar. | K | S | S | [320] [330] |
| Verfahrensdokumentation | Technische System- und Betriebsdokumentation des Anbieters und eine ausfüllbare Vorlage für den Anwender. | K | S | S | [95] [331] |
| Datenexport für die Betriebsprüfung | Maschinell auswertbarer Export aller steuerrelevanten Daten eines Zeitraums (Datenträgerüberlassung). | K | M | M | [332] [333] |
| Nur-Lese-Rolle für Prüfer | Unmittelbarer Lesezugriff des Prüfers auf das System als Ergänzung zum Export. | – | S | S | [332] [334] |
| Cloud-Betrieb mit zentralen Updates | Webanwendung ohne lokale Installation; Gesetzesänderungen kommen per Update. Lokale oder hybride Bereitstellung als Option. | S | S | S | [30] [335] |
| Mobile Nutzung mit Offline-Fähigkeit | App oder responsive Oberfläche für Begehung, Übergabe, Zählerstände und Unterschrift, die ohne Netz arbeitet und später synchronisiert. | K | S | S | [336] [284] |
| Skalierbarkeit und Massenoperationen | Gleiche Datenbasis von wenigen bis mehreren tausend Einheiten; Sollstellungen, Abrechnungen und Serienbriefe im Stapel. | K | S | S | [337] [54] |

## 15. Schnittstellen und Datenmigration

Bankanbindung und DATEV stehen in [Kategorie 4](#4-buchhaltung-und-zahlungsverkehr), Immobilienportale in [Kategorie 3](#3-vermietungsprozess), Hybridpost in [Kategorie 10](#10-dokumente-vorlagen-und-schriftverkehr).

| Funktion | Beschreibung | PV | MV | WEG | Quellen |
|---|---|:-:|:-:|:-:|---|
| Import von Stammdaten und Buchungen | Vorlagenbasierter Import von Objekten, Einheiten, Personen, Verträgen, Salden, Kautionen und Mandaten aus CSV oder Excel mit Prüfung, Fehlerliste und Probelauf; wiederholte Importe aktualisieren über Referenz-IDs. | M | M | M | [338] [339] |
| Vollständiger Export und Anbieterwechsel | Gesamter Datenbestand jederzeit in dokumentierten, maschinenlesbaren Formaten. Der EU Data Act verlangt seit 12.09.2025 beschriebene Wechselverfahren; ab 12.01.2027 sind Wechselentgelte unzulässig. | M | M | M | [340] [341] |
| Übergabepaket bei Verwalterwechsel | Alle Daten und Dokumente eines Objekts oder einer Gemeinschaft als strukturierter Export plus PDF-Archiv mit Übergabeprotokoll. | – | M | M | [342] [343] |
| Datenaustausch mit Messdienstleistern | Liegenschafts-, Nutzer- und Kostendaten exportieren und Abrechnungsergebnisse importieren, nach dem Standard der Arbeitsgemeinschaft Heiz- und Wasserkostenverteilung. | K | S | S | [344] [345] |
| API-Anbindung an Messdienstleister | Direkter Abgleich von Stammdaten, Kosten, Einzelabrechnungen und Verbrauchswerten ohne manuellen Dateiaustausch. | – | K | K | [345] [346] |
| Offene, dokumentierte Programmierschnittstelle | REST-API und Webhooks für Stammdaten, Buchungen, Dokumente und Vorgänge, damit Portale, Banking und Auswertungen angebunden werden können. | K | S | S | [6] [347] |

## 16. Sonderformen der Vermietung und weitere Zielgruppen

Diese Fälle fehlten in der ursprünglichen Recherche und wurden durch die Lückenanalyse ergänzt; welche Produkte sie abdecken, wurde nicht untersucht. Einschätzung dieser Recherche: Möblierte Vermietung, Zimmervermietung und Pauschalmiete gehören nicht zum Kernumfang, das Datenmodell sollte sie aber von Anfang an zulassen (Zimmer als Untereinheit, Zuschlag als eigener Mietbestandteil, Vertrag ohne Abrechnung). Empfehlung aus der Lückenanalyse: Ferienvermietung, Wohnheime, geförderten Wohnraum, Genossenschaften sowie Österreich und Schweiz zunächst außerhalb des Kernumfangs lassen oder per Schnittstelle abdecken.

| Funktion | Zielgruppe | Beschreibung | Prio | Quellen |
|---|---|---|:-:|---|
| Möblierungszuschlag berechnen und ausweisen | möblierte Vermietung | Zuschlag aus dem Zeitwert des Inventars ableiten und getrennt von der Nettokaltmiete ausweisen. Die beschlossene Reform verlangt die Offenlegung vor Vertragsschluss; noch nicht in Kraft. | S | [348] [18] |
| Inventarverzeichnis | möblierte Vermietung | Möbel und Ausstattung mit Anschaffungsjahr, Wert, Zustand und Fotos als Vertragsanlage und Grundlage für Übergabe und Zuschlag. | S | [349] [350] |
| Zimmer als vermietbare Untereinheit | Wohngemeinschaften | Einzelverträge je Zimmer mit Gemeinschaftsflächen oder ein gemeinsamer Vertrag mit gesamtschuldnerischer Haftung; eigenes Mieterkonto und Kaution je Mieter. | S | [351] [352] |
| Pauschal- und Inklusivmiete | Wohngemeinschaften, möbliert | Vertragsmodell ohne Betriebskostenabrechnung; Ausschluss aus dem Abrechnungslauf und Auswertung der tatsächlichen Kosten gegen die Pauschale. | S | [353] [354] |
| Zeit- und Kurzzeitmietverträge | befristete Vermietung | Befristungsgrund (nach § 575 BGB bei Vertragsschluss schriftlich mitzuteilen), Laufzeit und Verlängerungen erfassen und an das Vertragsende erinnern. Die beschlossene Reform begrenzt die Kurzzeitvermietung auf sechs, verlängerbar auf zehn Monate, und verschärft die Dokumentationspflichten; noch nicht in Kraft. | S | [355] [356] |
| Belegungsplan je Zimmer | Wohnheime | Grafischer Belegungsplan und Vertragserstellung für viele Zimmer mit hoher Fluktuation. | K | [357] [358] |
| Belegungskalender mit Channel-Manager | Ferienvermietung | Buchungen, Preise und Verfügbarkeit mit Buchungsportalen synchronisieren; sinnvoller als Schnittstelle zu Spezialsoftware. | K | [359] [360] |
| Meldeschein und Kurtaxe | Ferienvermietung | Gästemeldung und Gästebeitrag je Aufenthalt erfassen und an Meldesysteme übergeben. | K | [361] |
| Registrierungsnummer je Unterkunft | Kurzzeitvermietung | Kommunale Registrierungsnummer nach EU-Verordnung 2024/1028 mit Gültigkeit führen und ins Inserat übernehmen. | K | [362] [363] |
| Bindungsverwaltung mit Wohnberechtigungsschein | geförderter Wohnraum | Förderart, Mietpreis- und Belegungsbindung mit Bindungsende je Wohnung; Nachweis des Mieters dokumentieren. | K | [364] [365] |
| Kostenmiete und Wirtschaftlichkeitsberechnung | geförderter Altbestand | Laufende Aufwendungen den Erträgen gegenüberstellen und Mietanpassungen auf die Kostenmiete stützen. | K | [366] [367] |
| Mitgliederverwaltung mit Geschäftsanteilen | Wohnungsgenossenschaften | Mitgliederliste, Ein- und Austritte, Geschäftsanteile, Dividendenlauf und Auseinandersetzungsguthaben. | K | [368] [369] |
| Österreich-Paket | Österreich | Mietzinsarten nach Mietrechtsgesetz mit Wertsicherung, monatliche Vorschreibung, Abrechnung bis 30. Juni des Folgejahres. Eigenes Regelwerk, kein Parametersatz des deutschen Rechts. | K | [370] [371] |
| Schweiz-Paket | Schweiz | Mietzinsanpassung nach Referenzzinssatz auf amtlichem Formular, QR-Rechnung, Nebenkosten akonto oder pauschal, Stockwerkeigentum. | K | [372] [373] |

## 17. Verwalterbetrieb, Onboarding, Support und Preis

Die VDIV-Quellen stellen Datenübernahme, Schulung und Stabilität des Herstellers über einzelne Funktionen. Laut VDIV-Verwalter-Monitor zweifeln 46 % der Verwaltungen an der Innovationsfähigkeit ihres Systems [374] [375]. Die Priorität gilt für professionelle Verwalter. Für Privatvermieter sind Einrichtungsassistent, Supportmodell, Preismodell, Testphase und Gesetzes-Updates ebenso Soll; die übrigen Zeilen entfallen.

| Funktion oder Kriterium | Beschreibung | Prio | Quellen |
|---|---|:-:|---|
| Geführter Einrichtungsassistent | Schritt für Schritt Objekt, Einheiten, Mieter und Konten anlegen; kontextbezogene Hilfen; Oberfläche, die auch bei vielen Objekten schnell bleibt. | S | [21] [376] |
| Begleitete Datenübernahme mit Testmigration | Übernahme aus der Altsoftware zuerst als prüfbarer Testlauf, dann abgestimmter Echttermin, optional im Parallelbetrieb. | S | [377] [378] |
| Schulung mit den übernommenen Echtdaten | Schulung nach der Migration am eigenen Bestand, ergänzt um Webinare und Hilfe in der Anwendung. | S | [377] |
| Definiertes Supportmodell | Kanäle, Reaktionszeiten und Angabe, ob Support im Preis enthalten ist oder einen Wartungsvertrag voraussetzt. | S | [322] |
| Transparentes Preismodell | Öffentliche Preise je Einheit oder Staffel; Nutzerlizenzen, aufpreispflichtige Module, Einrichtungskosten und Mindestlaufzeit offenlegen. | S | [379] [380] |
| Testphase oder kostenlose Basisversion | Voller Umfang zeitlich begrenzt (üblich 14 bis 45 Tage) oder kostenloser Grundtarif, ohne automatische kostenpflichtige Verlängerung. | S | [381] [249] |
| Roadmap, Release-Notes und zugesagte Gesetzes-Updates | Nachweis der Weiterentwicklung und der fristgerechten Umsetzung von Rechtsänderungen. | S | [374] [375] |
| Zeit- und Leistungserfassung | Arbeitszeiten auf Objekte und Vorgänge buchen, als Grundlage für Sondervergütungen und die Rentabilität je Mandat. | K | [232] [235] |
| Akquise-CRM für neue Mandate | Anfragen neuer Objekte, Gesprächsnotizen und Angebotsstand bis zur Übernahme führen. | K | [382] [203] |

---

## Rechtlicher Rahmen: geprüfte Regeln und Stichtage

Die Tabellen fassen die Regeln zusammen, die Softwarefunktionen unmittelbar bestimmen. Jede Aussage wurde von einem Faktenprüfer nachgeprüft, überwiegend per Websuche. Ein Teil wurde nur aus dem Kenntnisstand des Prüfers bestätigt und nicht durch Suchtreffer belegt, darunter Leerstand, Eigentümerwechsel, Aufzugsprüfung, Elektroprüfung, Gewährleistung, die DSGVO-Fristen und die Herausgabe beim Verwalterwechsel. Am amtlichen Gesetzestext wurde nichts gegengelesen. Vor einer Umsetzung am Wortlaut prüfen.

### Noch nicht in Kraft oder gerade geändert

| Thema | Stand am 21.12.2026 | Folge für die Software | Quellen |
|---|---|---|---|
| Mietrechtsreform | Am 17.12.2026 vom Bundestag beschlossen; Bundesrat und Verkündung stehen aus. Inhalt laut Berichten: Dämpfung der Indexmiete in Gebieten mit abgesenkter Kappungsgrenze (Anstieg über 3 % zählt nur zur Hälfte), Offenlegung und Begrenzung des Möblierungszuschlags, Kurzzeitvermietung bis sechs, verlängerbar auf zehn Monate, Schonfristzahlung heilt einmalig auch die ordentliche Kündigung (nicht bei Kleinvermietern mit höchstens drei Wohnungen außerhalb dieser Gebiete), Wertgrenze des vereinfachten Modernisierungsverfahrens 20.000 EUR. Geplantes Inkrafttreten gestaffelt: Indexmiete, Schonfrist und Modernisierung am Tag nach der Verkündung, Möblierung und Kurzzeitvermietung am ersten Tag des vierten Folgemonats und nur für Neuverträge. | Indexberechnung, Mietbestandteile, Vertragsarten und Kündigungsablauf parametrierbar halten, mit Stichtag je Regel und Unterscheidung nach Vertragsdatum; nicht vor der Verkündung fest einbauen. | [18] [383] |
| Gebäudemodernisierungsgesetz | Das Gebäudeenergiegesetz wurde zum 29.07.2026 geändert und umbenannt. Die 65-Prozent-Pflicht und das Betriebsverbot für über 30 Jahre alte Kessel sind entfallen; weitere Teile treten 2027, 2028 und 2030 in Kraft. | Pflichtenkatalog für Heizungen und Energieausweise aktualisieren. | [384] [385] |
| Energieausweis ab 2027 | Ab 01.01.2027 digital und maschinenlesbar, erweiterte Pflichtangaben in Anzeigen, Vorlagepflicht auch bei Vertragsverlängerung. Vorhandene Ausweise bleiben bis zum Ablauf gültig. | Inseratsfelder und Stammdaten erweitern. | [386] [300] |
| CO2-Kostenaufteilung | Zum 29.07.2026 erweitert (§§ 5a bis 5d): Für vermietete Wohngebäude mit Heizung nach § 43 GModG tragen Vermieter und Mieter ab 01.01.2028 CO2-Kosten und Gasnetzentgelte je zur Hälfte, unabhängig vom Gebäudezustand, ab 01.01.2029 auch die Mehrkosten des biogenen Brennstoffanteils; Härtefallregel in § 5d. Stichtage nur aus Sekundärquellen. Das Stufenmodell bleibt im Übrigen. | Zweiter Rechenweg je Heizungsart, der auch Netzentgelte und Brennstoffmehrkosten teilt. | [387] [388] |
| Glasfaserbereitstellungsentgelt | Geltend: höchstens 60 EUR je Wohneinheit und Jahr, grundsätzlich längstens fünf Jahre, bei aufwändigen Maßnahmen bis zu neun Jahre, insgesamt höchstens 540 EUR; nur bei freier Anbieterwahl des Mieters und für bis 31.12.2027 errichtete Infrastruktur. Der Bundestag hat am 17.12.2026 eine Novelle mit Änderungen beschlossen; sie ist noch nicht verkündet, die endgültigen Werte sind nicht verifiziert. | Jahres- und Gesamtobergrenze sowie Laufzeit als Parameter; neue Werte erst nach der Verkündung übernehmen. | [159] [389] |
| CO2-Preis | Preiskorridor 55 bis 65 EUR je Tonne gilt auch 2027. | Nur relevant, wenn CO2-Kosten nicht aus der Lieferantenrechnung übernommen werden. | [390] |

### Mietrecht

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Kaution (§ 551 BGB) | Höchstens drei Monatsmieten ohne Betriebskosten, zahlbar in drei Raten, getrennt vom Vermögen des Vermieters anzulegen; Erträge stehen dem Mieter zu. | Obergrenze prüfen, Ratenplan, getrenntes Kautionskonto, Zinsfortschreibung. | [391] [392] |
| Staffelmiete (§ 557a BGB) | Schriftform, Ausweis als Geldbetrag, jeweils mindestens ein Jahr unverändert; Kündigungsausschluss höchstens vier Jahre. | Staffelplan mit Abstandsprüfung. | [14] [393] |
| Indexmiete (§ 557b BGB) | Vereinbarung in Schriftform; Änderung per Erklärung in Textform mit Indexänderung und neuem Betrag; wirksam ab dem übernächsten Monat; mindestens ein Jahr unverändert. | Indexabruf, Berechnung, Erklärung, Wiedervorlage. | [14] [16] |
| Mieterhöhung (§§ 558 ff. BGB) | Miete seit 15 Monaten unverändert, Verlangen frühestens ein Jahr nach der letzten Erhöhung; Kappungsgrenze 20 % in drei Jahren, 15 % in ausgewiesenen Gebieten; Textform mit Begründung. | Wartefrist- und Kappungsprüfung, Zustimmungsfrist. | [20] [19] |
| Modernisierung (§§ 559 ff. BGB) | 8 % der Kosten pro Jahr, höchstens 3 EUR je Quadratmeter in sechs Jahren (2 EUR bei Mieten unter 7 EUR). Heizungstausch mit Förderung: 10 % abzüglich Förderung, höchstens 0,50 EUR je Quadratmeter in sechs Jahren. | Berechnung mit Kappungsprüfung. | [23] [24] |
| Mietpreisbremse | Neuvertragsmiete höchstens 10 % über der Vergleichsmiete in ausgewiesenen Gebieten; Verordnungen können bis 31.12.2029 gelten; Ausnahmen nur mit Auskunft in Textform vor Vertragsschluss. | Gebietskennzeichen, Vormiete, Auskunftsschreiben. | [394] [395] |
| Kündigung | Schriftform bei Wohnraum; Frist drei Monate, für Vermieter nach fünf und acht Jahren je drei Monate länger. | Fristberechnung, Warnung bei elektronischem Versand. | [29] [396] |
| Schriftform und Signatur | Wohnraumverträge über ein Jahr, Staffel- und Indexvereinbarungen sowie Kündigungen brauchen Schriftform; elektronisch nur mit qualifizierter Signatur. Für Gewerbemietverträge genügt seit 2025 die Textform. | Formprüfung je Dokumenttyp. | [75] [49] |
| Zahlungsverzug | Miete fällig bis zum dritten Werktag (Samstag zählt nicht); fristlose Kündigung bei Verzug an zwei aufeinanderfolgenden Terminen mit mehr als einer Monatsmiete oder bei Rückstand von zwei Monatsmieten. | Fälligkeitslogik, Rückstandswarnung. | [75] [76] |
| Wohnungsgeberbestätigung | Bestätigung des Einzugs binnen zwei Wochen, schriftlich oder elektronisch. | Vorlage mit Frist. | [36] |

### Betriebs- und Heizkosten

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Abrechnungsfrist (§ 556 Abs. 3 BGB) | Abrechnung muss dem Mieter binnen zwölf Monaten nach Ende des Zeitraums zugehen; danach keine Nachforderung. Einwendungen binnen zwölf Monaten nach Zugang. | Fristüberwachung, Zugangsnachweis. | [148] [397] |
| Belegeinsicht (§ 556 Abs. 4 BGB) | Seit 01.01.2025 darf der Vermieter von Wohnraum Belege elektronisch bereitstellen; für Gewerbe gilt das nicht ohne Vereinbarung. | Digitale Belegeinsicht mit Protokoll. | [156] |
| Umlagefähigkeit | 17 Kostenarten nach § 2 BetrKV; Verwaltung und Instandhaltung sind keine Betriebskosten. | Katalog mit Kennzeichen. | [120] [397] |
| Leerstand | Anteilige Kosten leerstehender Wohnungen trägt der Vermieter. | Leerstand als Abrechnungspartei. | [130] |
| Verbrauchsanteil (§ 7 HeizkostenV) | 50 bis 70 % der Heizkosten nach erfasstem Verbrauch. | Parameter je Objekt. | [134] |
| Fernablesbarkeit (§ 5 HeizkostenV) | Bestandsgeräte bis 31.12.2026 nachrüsten oder ersetzen; Interoperabilität und Anbindbarkeit an ein Smart-Meter-Gateway bis 31.12.2031. | Übersicht der Messausstattung. | [302] |
| Verbrauchsinformation (§ 6a HeizkostenV) | Bei fernablesbaren Geräten monatliche Information; sie muss den Nutzer aktiv erreichen. | Bereitstellung mit Benachrichtigung und Nachweis. | [135] [137] |
| Kürzungsrechte (§ 12 HeizkostenV) | 15 % ohne verbrauchsabhängige Abrechnung, je 3 % bei fehlender Fernablesbarkeit und bei fehlender Information; die Rechte addieren sich. | Warnliste je Objekt. | [398] [399] |
| CO2-Kostenaufteilung | Wohngebäude: zehn Stufen nach Kilogramm CO2 je Quadratmeter; Nichtwohngebäude: höchstens 50 % beim Mieter. Ausweis in der Abrechnung, sonst 3 % Kürzung. | Stufenermittlung und Ausweis. | [144] [400] |
| Kabel-TV | Laufende Entgelte für TV und Breitband seit 01.07.2024 nicht mehr umlagefähig; Betriebsstrom und Glasfaserbereitstellungsentgelt bleiben es. | Laufende Entgelte sperren, Betriebsstrom und Glasfaserentgelt als eigene Positionen zulassen. | [158] |
| Vermietete Eigentumswohnung | Ohne Vereinbarung gilt der Schlüssel der Gemeinschaft; abgerechnet werden muss binnen zwölf Monaten auch ohne Beschluss über die Jahresabrechnung. | Brücke WEG zu Mieterabrechnung. | [215] [216] |
| Gewerbe | Die Ausschlussfrist gilt nicht; „sämtliche Betriebskosten“ erfasst die Kostenarten der BetrKV, weitere Positionen müssen konkret benannt sein. | Freie Kostenarten und Fristen je Vertrag. | [401] [402] |

### Wohnungseigentum

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Wirtschaftsplan, Jahresabrechnung, Vermögensbericht (§ 28 WEG) | Beschlossen werden Vorschüsse sowie Nachschüsse oder die Anpassung der Vorschüsse; der Vermögensbericht ist jedem Eigentümer bereitzustellen. | Beschlussvorlagen auf Vorschüsse und Abrechnungsspitze ausrichten. | [175] [186] |
| Jahresabrechnung | Reine Einnahmen-Ausgaben-Rechnung; Rücklage mit tatsächlichen und geschuldeten Zahlungen darstellen. | Zahlungsbasierte Sicht, Rücklage mit Soll und Ist. | [184] [182] |
| Konten | Inhaberin ist die Gemeinschaft; Treuhandkonten des Verwalters sind unzulässig. | Kontoinhaber je Konto führen. | [92] |
| Eigentümerwechsel | Es schuldet, wer bei Fälligkeit im Grundbuch steht. | Zuordnung nach Fälligkeit. | [173] [403] |
| Einberufung und Niederschrift (§ 24 WEG) | Einberufung in Textform, Frist soll mindestens drei Wochen betragen; Niederschrift unverzüglich mit Unterschriften. | Fristkontrolle, Unterschriften-Ablauf. | [192] |
| Beschluss-Sammlung (§ 24 Abs. 7 WEG) | Fortlaufend nummeriert, mit Vermerken zu Anfechtung und Aufhebung, unverzüglich zu führen. | Eigenes Register mit Status. | [192] |
| Hybride und virtuelle Versammlung (§ 23 WEG) | Online-Teilnahme per Mehrheitsbeschluss; rein virtuelle Versammlung mit mindestens drei Vierteln der abgegebenen Stimmen für höchstens drei Jahre ab Beschlussfassung; bei Beschluss vor dem 01.01.2028 bis einschließlich 2028 jährlich eine Präsenzversammlung, wenn nicht einstimmig verzichtet wird (§ 48 Abs. 6 WEG). | Gestattungsbeschlüsse mit Laufzeit. | [404] [198] |
| Umlaufbeschluss | Zustimmung aller in Textform; Mehrheit genügt nur nach vorherigem Beschluss für einen einzelnen Gegenstand. | Zwei Verfahrensarten. | [191] [200] |
| Stimmrecht und Vollmacht (§ 25 WEG) | Kopfprinzip, abweichend vereinbar; Vollmachten in Textform; jede Versammlung ist beschlussfähig. | Stimmprinzip je Gemeinschaft. | [197] [167] |
| Verwalter | Bestellung höchstens fünf Jahre (drei bei der ersten); Anspruch auf zertifizierten Verwalter seit 01.12.2023; Weiterbildung 20 Stunden in drei Jahren gilt für Verwalter fort. | Fristen und Nachweise. | [209] [212] |
| Vergleichsangebote | Keine starre Drei-Angebote-Regel (BGH, 27.03.2026); der Beschluss braucht aber eine ausreichende Tatsachengrundlage. | Preisspiegel als Option, nicht als Sperre. | [267] |

### Steuern, Buchführung und Zahlungsverkehr

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| E-Rechnung: Empfang | Seit 01.01.2025 müssen alle inländischen Unternehmer empfangen können, auch Vermieter mit steuerfreien Umsätzen und Eigentümergemeinschaften. Ein PDF per E-Mail ist keine E-Rechnung. | Empfang, Prüfung, Archiv des XML. | [83] [405] |
| E-Rechnung: Ausstellung | Pflicht ab 01.01.2027 bei mehr als 800.000 EUR Vorjahresumsatz, ab 01.01.2028 für alle. Ausgenommen: steuerfreie Vermietung, Rechnungen an Privatpersonen, Kleinbeträge bis 250 EUR, Kleinunternehmer. | Nur bei Umsatzsteueroption; Steuerung je Vertrag. | [86] [405] |
| Dauerrechnung | Bei umsatzsteuerpflichtiger Miete genügt eine E-Rechnung für den ersten Zeitraum mit dem Vertrag als Anhang; Neuausstellung bei Änderung der Angaben. | Dauerrechnung je Vertrag. | [85] |
| GoBD | Unveränderbarkeit, Nachvollziehbarkeit, Verfahrensdokumentation; Korrektur nur nachvollziehbar, etwa per Storno. Zertifikate binden die Finanzverwaltung nicht. | Festschreibung, Protokoll. | [94] [331] |
| Aufbewahrung | Buchungsbelege acht Jahre (seit 2025), Bücher und Abschlüsse zehn, Geschäftsbriefe sechs. | Fristen je Dokumentart. | [406] [254] |
| § 35a EStG | 20 % der begünstigten Aufwendungen (Arbeits-, Maschinen- und Fahrtkosten, kein Material), höchstens 4.000 EUR jährlich für haushaltsnahe Dienstleistungen und 1.200 EUR jährlich für Handwerkerleistungen; Rechnung und unbare Zahlung erforderlich; Nachweis über aufgeschlüsselte Abrechnung oder Bescheinigung. | Kennzeichen an der Rechnung, Ausweis je Person. | [407] [408] |
| Umsatzsteueroption (§ 9 UStG) | Nur bei Vermietung an Unternehmer mit vorsteuerunschädlicher Nutzung; Teiloption für abgrenzbare Flächen möglich. | Steuerpflicht je Einheit oder Vertrag. | [107] [409] |
| Empfängerüberprüfung | Seit 09.10.2025 gleichen Banken Name und IBAN bei Überweisungen ab; Firmenkunden können bei Sammelaufträgen verzichten. | Ergebnisse anzeigen, Namen exakt pflegen. | [65] |
| Kontoabruf | PSD2-Zugriffe alle 180 Tage neu autorisieren; EBICS bleibt unbefristet. Das Format MT940 wird durch camt.053 abgelöst, der Termin ist je Bank verschieden. | Erneuerungsstatus je Konto, camt-Import. | [410] [411] |
| SEPA-Lastschrift | Vorabankündigung 14 Tage vor Fälligkeit, sofern nichts anderes vereinbart; Mandat verfällt nach 36 Monaten ohne Einzug. | Mandatsstatus, Ankündigung. | [62] [412] |

### Datenschutz und Plattform

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Auftragsverarbeitung | Vertrag nach Art. 28 DSGVO, sobald der Anbieter das System mit Zugriff auf personenbezogene Daten betreibt. | Vertrag digital abschließbar. | [325] [324] |
| Auskunft und Meldung | Auskunft binnen eines Monats; Datenschutzverletzungen möglichst binnen 72 Stunden melden. | Auskunftsexport, Meldeweg. | [226] [413] |
| Selbstauskunft und Löschung | Fragen nur, soweit für die jeweilige Phase erforderlich; keine feste Löschfrist, in der Praxis bis etwa sechs Monate nach Absage. | Phasenabhängiges Formular, Löschfristen. | [44] [327] |
| Barrierefreiheit | Das Barrierefreiheitsstärkungsgesetz gilt seit 28.06.2025 für Online-Dienste gegenüber Verbrauchern mit Vertragsabschluss; Kleinstunternehmen sind ausgenommen. Ob ein Mieterportal darunterfällt, ist eine Einzelfallfrage. | Portal nach WCAG 2.1 AA auslegen. | [414] [415] |
| KI-Verordnung | Transparenzpflichten nach Art. 50 gelten seit 02.08.2026. | Kennzeichnung von Chatbots und KI-Inhalten. | [319] [416] |
| EU Data Act | Wechselregeln für Cloud-Dienste seit 12.09.2025; ab 12.01.2027 keine Wechselentgelte. | Dokumentierter Export und Wechselverfahren. | [340] [341] |
| Verwalterwechsel | Der ausscheidende Verwalter muss alle Unterlagen herausgeben, auch elektronische Daten. | Übergabepaket je Objekt. | [342] |

### Technik und Betreiberpflichten

| Thema | Regel | Folge für die Software | Quellen |
|---|---|---|---|
| Heizungsprüfung (§ 60b GModG) | Für wassergeführte Heizungen ohne Wärmepumpe in Gebäuden ab sechs Einheiten: vor dem 01.10.2009 eingebaute Anlagen bis 30.09.2027, jüngere innerhalb eines Jahres nach Ablauf von 15 Jahren. | Frist je Anlage ableiten. | [304] |
| Legionellen (§ 31 TrinkwV) | Großanlagen mit Duschen bei Vermietung mindestens alle drei Jahre untersuchen; Maßnahmenwert 100 KBE je 100 ml. Die Anzeige an das Gesundheitsamt erfolgt in erster Linie durch das Labor. | Termine, Befunde, Maßnahmenablauf. | [277] [417] |
| Aufzug | Hauptprüfung spätestens alle zwei Jahre, dazwischen Zwischenprüfung. | Termine je Anlage. | [278] |
| Rauchwarnmelder | Einbau durch den Eigentümer; Inspektion mindestens jährlich; Zuständigkeit für die Betriebsbereitschaft je Bundesland verschieden. | Zuständigkeit konfigurierbar. | [281] [418] |
| Feuerstättenschau | Zweimal in sieben Jahren; der Feuerstättenbescheid legt Fristen fest. | Termine aus dem Bescheid. | [305] [419] |
| Keine allgemeine Pflicht | Für Mietwohnungen gibt es keine gesetzliche Pflicht zur regelmäßigen Prüfung der Elektroanlage; für Feuerlöscher in reinen Wohngebäuden weder Vorhalte- noch Wartungspflicht nach Bundesrecht. | Im Pflichtenkatalog als Empfehlung kennzeichnen, nicht als Pflicht. | [420] [421] |
| Eichfristen | Sechs Jahre für Kalt-, Warmwasser- und Wärmezähler. | Erinnerung je Zähler. | [10] |
| Gewährleistung | Fünf Jahre ab Abnahme bei Bauwerken, vier Jahre nach VOB/B. | Fristende je Auftrag. | [289] |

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
| objego | Privatvermieter mit wenigen Einheiten | Nebenkostenabrechnung, Vorlagen, Suche; kostenlose Basisversion; kein Mieterportal, keine eigenen Ordner | Basis kostenlos; Verwaltung 7,95 EUR pro Monat; Nebenkosten 0,95 EUR je Einheit und Monat | [249] |
| immocloud | Privatvermieter und kleine Verwaltungen | Automatische Mietbuchung, Mieterportal mit Nachrichten (laut Drittquelle erst ab dem zweiten Tarif), Übergabe-App; Testsieger bei trusted.de | Staffel nach Einheiten, etwa 10 EUR pro Monat bis 5 Einheiten, etwa 16 bis 18 EUR bis 15 Einheiten | [422] |
| Vermieten+ (ImmoScout24) | Privatvermieter | Anbindung an ImmoScout24, Einrichtungsassistent; kein Mieterportal, kein DATEV | 9,90 EUR pro Monat plus 0,99 EUR je weitere Einheit | [115] |
| WISO Vermieter und Hausverwalter (Buhl) | Privatvermieter und kleine Verwaltungen | Nähe zur Steuererklärung, Heizkostenabrechnung, niedriger Einstiegspreis | ab 34,99 EUR pro Jahr (bis 5 Einheiten) | [423] |
| hellohousing | Privatvermieter | Stark bei der Nebenkostenabrechnung, Anbindung von Funkzählern; sonst Lücken | ab 4,50 EUR pro Monat | [424] |
| Wohnify | private und kleine gewerbliche Vermieter | Einstiegsprodukt mit Abrechnung und Mietvertragserstellung | ab etwa 8 EUR, nicht vom Anbieter veröffentlicht | [425] |
| Immoware24 | professionelle Miet-, WEG- und SEV-Verwaltung | Alles aus einer Cloud: Buchhaltung, WEG-Paket, Portal, EBICS, DATEV; Kritik an veraltetem Design | abhängig von Einheiten, Nutzern und Modulen | [376] |
| Impower | professionelle Verwaltungen | Automatisierte Buchhaltung, offene Schnittstellen, teilautomatisierte Migration | nicht öffentlich | [347] |
| SCALARA | WEG-, Miet- und SEV-Verwaltung | Buchhaltung mit integriertem Banking, Ticketsystem, unbegrenzte Nutzerzahl | ab 199 EUR laut einem Portal | [426] |
| Haufe PowerHaus und axera (Aareon) | kleine bis mittlere Verwaltungen | PowerHaus lokal mit DATEV-Export; axera als Cloud-System mit offener Schnittstelle | auf Anfrage | [427] |
| DOMUS | kleine bis große Verwaltungen | Buchhaltungsorientiert, eigenes Portal, KI-Assistent ab 2026 | auf Anfrage | [428] |
| Aareon (Wodis Yuneo, RELion) | Wohnungsunternehmen, große Verwaltungen | ERP mit Handwerkerportal und Partnerökosystem, KI-Assistenz für Posteingang und Rechnungen | auf Anfrage | [429] |
| Karthago (Aareon) | mittlere und große Verwaltungen | Modulares ERP mit doppelter Buchhaltung, E-Rechnungs-Import | auf Anfrage | [430] |
| Win-CASA | kleine und mittlere Verwaltungen | Lokal installiert, Kaufmodell, Portale als Module | Kauf ab 398 EUR | [431] |
| GFAD haussoft | Verwaltungen | Modular, lange am Markt; Support nur mit Wartungsvertrag | auf Anfrage | [432] |
| homevoice | professionelle Verwaltungen | Cloud ohne Modul-Baukasten, Datenübernahme und Schulung im Preis | 149 EUR Grundgebühr plus 1 EUR je Einheit und Monat | [54] |
| casavi | Verwaltungen und Wohnungsunternehmen | Kundenportal, Vorgangsmanagement, Dienstleisterplattform; Aufsatz auf bestehende Systeme | nicht öffentlich | [433] |
| facilioo | Verwaltungen mit Fokus Instandhaltung | Vorgänge, Beauftragungen, Ausschreibungen, Fristen | nicht öffentlich | [237] |
| etg24 | WEG- und Mietverwaltungen | Portal, Dokumente, Online-Versammlung und Umlaufbeschluss; kostenlose Basisversion | Basis kostenlos; sonst 0,18 bis 0,24 EUR je Einheit und Monat netto, Mindestgebühr auf Basis von 375 Einheiten | [203] |
| hausify | Verwaltungen und Vermieter | Reines Kommunikationsportal mit Ticketsystem, keine Abrechnung | ab 25 EUR pro Monat | [434] |
| Vulcavo | WEG-Verwaltungen | Spezialsoftware für Präsenz-, Hybrid- und Online-Versammlungen | nicht öffentlich | [193] |
| EverReal | Verwalter, Wohnungsunternehmen | Digitaler Vermietungsprozess mit Anbindung an ERP-Systeme | nicht öffentlich | [43] |
| Immomio | Wohnungsunternehmen, Verwalter | Vermietungsplattform mit digitalem Mietvertrag und Signatur | nicht öffentlich | [435] |
| wegportal24 | selbstverwaltete Gemeinschaften | Webbasierte Selbstverwaltung, Preis je Gemeinschaft | ab 39,95 EUR pro Monat je Gemeinschaft | [436] |
| Buildium (USA) | kleine bis mittlere Verwalter | Buchhaltung, Online-Mietzahlung, Portale; Kritik an Zusatzgebühren | ab 62 USD pro Monat | [437] |
| AppFolio (USA) | größere Portfolios | Komplettplattform mit KI-Assistent und Agenten | etwa 1,40 USD je Einheit und Monat mit Mindestgebühr | [316] |
| DoorLoop (USA) | kleine bis mittlere Vermieter | Komplettlösung mit KI-Agenten je Tarif | ab 2,50 USD je Einheit und Monat | [438] |
| Yardi (USA) | kleine bis sehr große Portfolios | Breeze für kleine, Voyager für große Bestände; KI-Agenten | ab 1 USD je Einheit und Monat mit Mindestgebühr | [317] |
| TenantCloud (USA) | selbstverwaltende Vermieter | Online-Zahlung, Wartungsanfragen, Mieterprüfung | ab 15 USD pro Monat | [439] |

### Preismodelle

- **Privatvermieter:** Staffel nach Einheiten oder Grundpreis plus Einheit, meist 5 bis 40 EUR pro Monat; Freemium oder 14 bis 45 Tage Test sind üblich.
- **Professionelle Verwalter:** Preis je Einheit und Monat mit Grund- oder Mindestgebühr, oft nur auf Anfrage; Zusatzmodule wie das Portal kosten häufig extra.
- **Desktop-Software:** teils Kauf oder Jahreslizenz.
- **USA:** 1 bis 5 USD je Einheit und Monat mit Mindestgebühren, die kleine Portfolios teuer machen.

### Was Nutzer loben und kritisieren

Die Bewertungsbasis ist bei deutschen Produkten dünn, oft nur wenige Bewertungen je Produkt [376]. Vergleichsportale arbeiten mit bezahlten Platzierungen [440].

**Lob**

- Einfache Bedienung, moderne Oberfläche und schneller Einstieg per Assistent [250] [21]
- Automatische Zuordnung der Mietzahlungen und automatischer Kontoabruf [243]
- Mieterportal mit Nachrichtenfunktion [243]
- Schnelle, einfache Nebenkostenabrechnung [441]
- Miete, WEG und Buchhaltung in einem System [376]
- Automatische Aufbereitung für die Anlage V [131]
- Digitale Versammlung: Ergebnis sofort, Protokoll direkt erzeugt [196]

**Kritik**

- Veraltetes, unübersichtliches Design und wenig Nutzerführung (im Test vor allem bei Immoware24) [376]
- Intransparente Preise, Aufpreis-Module und schwer vergleichbare Preismodelle [380]
- Support nur mit Wartungsvertrag oder gegen Aufpreis [442]
- Fehlende Funktionen bei Einsteigerprodukten: kein Mieterportal, keine eigenen Ordner, kein DATEV, kein Rechnungswesen [249] [443]
- Unflexible Kostenverteilung und nicht zugeordnete Summen in der Nebenkostenabrechnung [444] [21]
- Störungen der Bankanbindung und wiederkehrende TAN-Abfragen [445] [58]
- Aufwendige Datenmigration; nicht übernommene Altdaten müssen nachgetragen werden [378]
- Einsteigerlösungen stoßen bei wachsendem Bestand an Grenzen [337]

### Zahlen und Trends

- 82 % der Mieter kontaktieren die Verwaltung per Telefon, 66 % per Brief, 58 % per E-Mail, 1 % über App oder Portal (Bitkom, Januar 2026, 491 Befragte) [217]
- 46 % der Mieter sind dafür, Nebenkostenabrechnungen künftig nur noch digital bereitzustellen (Bitkom, Oktober 2026) [446]
- Die Schadensmeldung ist die meistgenutzte App-Funktion; die Bearbeitung dauert laut einer zitierten Studie 28 statt bis zu 94 Minuten [219]
- 70,3 % der Verwaltungen nennen Digitalisierung als wichtigste Priorität, 77,0 % wollen Prozesse automatisieren, 60,8 % die KI-Nutzung ausbauen; 62,1 % sehen sich überlastet (VDIV-Branchenbarometer 2026) [447] [448]
- Über 70 % der Verwaltungen berichten von Kapazitätsengpässen; die telefonische Erreichbarkeit bindet viel Arbeitszeit [314]
- Trends: KI-Posteingang und KI-Agenten, automatische Verbuchung, Open Banking, Plattform-Ökosysteme mit offenen Schnittstellen, ESG-Monitoring, digitale Eigentümerversammlung

---

## Ableitung: Kernumfang je Zielgruppe

Diese Schnitte sind eine Einschätzung aus der Recherche und der Lückenanalyse, keine Vorgabe. Sie nennen die Muss-Funktionen; mit „(Soll)“ gekennzeichnete Punkte sind marktüblich und sollten früh eingeplant werden.

**Privatvermieter (kleinster sinnvoller Umfang)**

- Objekt, Einheit, Mieter und Mietvertrag mit Staffel- und Indexmiete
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
- Der Anscheinsbeweis für den Zugang eines Einwurf-Einschreibens ist zwischen den Gerichten uneinheitlich [449] [450].
- Die elektronische Belegeinsicht bei Gewerbemiete ist ohne Vereinbarung nicht gedeckt; eine höchstrichterliche Entscheidung fehlt.

**Ideen ohne Quellenbeleg**

Die Lückenanalyse nennt weitere sinnvolle Funktionen, für die sich keine Quelle fand. Sie sind deshalb nicht in den Tabellen: Ratenzahlungs- und Stundungsvereinbarung mit Mahnsperre, Mietminderungs- und Untermietverwaltung, Personenzahl-Historie je Einheit für den Personenschlüssel, Erbbaurecht und Pacht, Zwangs- und Insolvenzverwaltung, Umsatzmiete im Gewerbe, globale Suche, Freifelder, Testmandant.

---

## Quellenverzeichnis

Alle Adressen stammen aus den Ergebnissen der Websuche vom 21.12.2026. Viele Quellen sind Herstellerseiten oder Vergleichsportale mit Werbecharakter.

1. [yagemi: Hausverwaltung Software und Mieterportal (Stammdaten als Grundstruktur)][1]
2. [Lexware hausverwaltung Datenblatt][2]
3. [Lexware hausverwaltung Datenblatt 2025][3]
4. [Haus & Grund: Wohnfläche (Infoblatt V11)][4]
5. [dejure.org][5]
6. [SoftGuide: Verwaltio][6]
7. [Software24 (Win-CASA): CRM Beschreibung und Bedienhinweise][7]
8. [Haufe: Anlage V, Grundstücksgemeinschaften][8]
9. [HeizkostenV § 9b Kostenaufteilung bei Nutzerwechsel][9]
10. [ista: Eichfrist Wasserzähler und Wärmezähler][10]
11. [CREM Solutions: iX-Haus Schlüsselverwaltung (PDF)][11]
12. [Berliner Mieterverein Info 18: Zeitmietvertrag][12]
13. [Finanztip: Staffelmiete][13]
14. [www.buzer.de][14]
15. [Destatis: Verbraucherpreisindizes – Umbasierung und Wertsicherungsklauseln][15]
16. [Gesetze im Internet: § 557b BGB][16]
17. [beck-aktuell: Mietrechtsreform im Bundestag (17.12.2026)][17]
18. [www.bundestag.de][18]
19. [Berliner Mieterverein Info 20: Mieterhöhungen nach § 558 BGB][19]
20. [www.gesetze-im-internet.de][20]
21. [trusted.de: Vermieten+ / vermietet.de Test][21]
22. [Haufe: Mietspiegelreform – neues Mietspiegelrecht][22]
23. [Finanztip: Modernisierung der Mietwohnung][23]
24. [www.buzer.de][24]
25. [Berliner Mieterverein Info 169: Mietpreisbremse bei Wiedervermietung][25]
26. [LTO: Bundestag verlängert Mietpreisbremse bis 2029][26]
27. [Haufe: Mietkaution – Höhe, Fälligkeit und Zahlung][27]
28. [Berliner Mieterverein: Info 7 – Mietkaution und die Rechte des Mieters][28]
29. [Landeshauptstadt München: Infoblatt Ordentliche Kündigung][29]
30. [heise: Vergleich Hausverwaltungssoftware][30]
31. [Aareon: Erweiterungsoption Wechselmanagement][31]
32. [ista: In 3 Schritten zum erfolgreichen Mieterwechsel][32]
33. [SoftGuide: NOVALIS Immobilienverwaltung mit CRM, DMS und Online-Portal][33]
34. [IHK Rheinhessen: Mietvertrag für gewerblich genutzte Räume][34]
35. [www.gesetze-im-internet.de][35]
36. [IHK Chemnitz: Pflichten für Vermieter nach dem Bundesmeldegesetz][36]
37. [Gesetze im Internet: § 19 BMG][37]
38. [Deutscher Bundestag: Bundestag stimmt für Änderungen im Mietrecht (KW 51/2026)][38]
39. [Immoware24 Handbuch: Dashboard][39]
40. [SoftGuide: Funktion Leerstandsmanagement][40]
41. [Aareon: Leistungsbeschreibung Wohnungshelden (08/2025)][41]
42. [wordpress.org][42]
43. [OMR Reviews: EverReal][43]
44. [DSK: Orientierungshilfe Selbstauskünfte Mietinteressenten V2 – Anhang Musterfragebogen][44]
45. [IHK Halle: Datenschutzrechtliche Anforderungen an Mieterselbstauskünfte][45]
46. [ImmoScout24: SCHUFA-BonitätsCheck][46]
47. [EverReal Case Study MIAG][47]
48. [DocuSign Fallstudie: Immomio][48]
49. [Dr. Web: Mietvertrag und E-Signatur in der Hausverwaltung][49]
50. [Noerr: Elektronische Signaturen in der Immobilienwirtschaft][50]
51. [VDIV: Best Practice digitale Wohnungsübergabe][51]
52. [heise: immocloud im Test][52]
53. [Buhl: WISO Hausverwalter 365][53]
54. [Hausverwaltungssoftware Vergleich 2026 (Dr. Web)][54]
55. [Deutsches Mietrecht: Mietrückstände – so verrechnen Vermieter Zahlungen des Mieters][55]
56. [Haufe: Miete – Verzug][56]
57. [Immoware24: Wichtige Einstiegstipps][57]
58. [Banking Software Vergleich 2026 (Dr. Web)][58]
59. [Immoware24 Produktbroschüre][59]
60. [Stadt Gerlingen: Übernahme von Mietrückständen während des Bürgergeld-Bezugs][60]
61. [Buhl Vermieter-Web: Mietschuldenübernahme des Jobcenters][61]
62. [GoCardless: SEPA-Vorabankündigungen][62]
63. [Aareal / First Financial: Mietenmanagement][63]
64. [Immoware24: BAS (Bank Access Server) Informationen][64]
65. [IHK Schwarzwald-Baar-Heuberg: Empfängerprüfung bei Überweisungen][65]
66. [DATEV: Verification of Payee][66]
67. [Buildium: 6 must-have property management accounting tools][67]
68. [www.otto-schmidt.de][68]
69. [VDIV: Treuhandkonten direkt aus Ihrer Hausverwaltungssoftware (Advertorial)][69]
70. [Landager: Miete im Mieterportal bezahlen][70]
71. [HousingAnywhere: Online-Mietzahlung][71]
72. [Software24 (Win-CASA): Mahnen][72]
73. [Haufe: Hausgeldinkasso - Überblick][73]
74. [Deutsches Mietrecht: Mietrückstand – ab wann Zinsen?][74]
75. [www.gesetze-im-internet.de][75]
76. [Haus & Grund: Kündigung wegen Zahlungsverzugs – was ist die Schonfristzahlung?][76]
77. [Rent Manager: Complete Double-Entry Accounting System][77]
78. [LTO: Justizministerium plant große Reform im Mietrecht][78]
79. [www.haufe.de][79]
80. [Haufe: Hausgeld-Mahnwesen, Inkasso][80]
81. [Creditreform: Produktblatt Mahnwesen][81]
82. [ista: Abflussprinzip/Leistungsprinzip][82]
83. [IHK Dresden: Ab 2025 müssen alle Unternehmen E-Rechnungen empfangen][83]
84. [Haufe: E-Rechnung – was Vermieter wissen müssen][84]
85. [ETL: E-Rechnung bei Vermietung und Verpachtung – Option und Dauerrechnung][85]
86. [DIHK: E-Rechnung - 2027 endet für größere Betriebe die allgemeine Übergangsfrist][86]
87. [OMR: Rechnungsfreigabe im Mittelstand][87]
88. [VDIV: KI-Unterstützung beim Rechnungseingang][88]
89. [SoftGuide: Hausverwaltung – Hausverwaltungssoftware][89]
90. [Haufe: Jahresabrechnung – Grundsätze][90]
91. [Immoware24: Handbuch SEV in WEG-Objekten][91]
92. [VDIV: Hausgeld – Treuhandkonten des Verwalters sind verboten][92]
93. [Haufe: Konten im Wohnungseigentum][93]
94. [Lexware: GoBD][94]
95. [BMF-Schreiben GoBD vom 28.11.2019 (LfSt Bayern)][95]
96. [Immoware24: Update-Info Schnittstelle Buchungsexport (DATEV)][96]
97. [DATEV-Community: Hausverwaltungssoftware][97]
98. [SoftGuide: Funktion Darlehensverwaltung][98]
99. [CREM Solutions (iX-Haus): Hypothekenbuchhaltung][99]
100. [Haufe Akademie: Hausverwaltung (Budgetplanung)][100]
101. [Immoware24: Handbuch Abrechnung WEG-Verwaltung][101]
102. [Buhl: Ratgeber Anlage V][102]
103. [Lexware: Anlagenbuchhaltung][103]
104. [Buhl: WISO Hausverwalter 365][104]
105. [Haufe: Feststellungserklärung 2025, Anlage FE-V][105]
106. [Haus & Grund Frankfurt: Gewerbemietverträge][106]
107. [betriebs-berater.ruw.de][107]
108. [iww: Umsatzsteuerliche Brennpunkte bei der Vermietung von Grundstücken][108]
109. [Steuerschroeder: Umsatzschlüssel bei gemischt genutzten Gebäuden][109]
110. [Berliner Mieterverein: Info 117 – § 35a EStG im Mietrecht][110]
111. [Haufe: ABC-Führer Lohnsteuer - Wohnungseigentümergemeinschaft (§ 35a EStG)][111]
112. [Haufe: Zinsabschlagsteuer (WEG)][112]
113. [smartsteuer: Erhaltungsrücklage][113]
114. [Immoware24: Handbuch Dashboard][114]
115. [ImmoScout24: Vermieten+ (Einfach vermieten und verwalten)][115]
116. [AppFolio: Accounting and Reporting][116]
117. [crem solutions: iX-Haus Dynamische Tabellen][117]
118. [Lexware hausverwaltung Datenblatt 2024][118]
119. [Dr. Web: Betriebskostenabrechnung Software Vergleich 2026][119]
120. [BetrKV § 2 Aufstellung der Betriebskosten (Gesetze im Internet)][120]
121. [www.berliner-mieterverein.de][121]
122. [Haufe-Kommentar § 556 BGB: Sonstige Betriebskosten][122]
123. [bmgev.de][123]
124. [IWW: Heizkosten, Abrechnung nach Abflussprinzip unzulässig][124]
125. [BGB § 556a Abrechnungsmaßstab für Betriebskosten][125]
126. [Immoware24 Handbuch: Abrechnung Mietverwaltung][126]
127. [Haufe-Kommentar § 556 BGB: Vorwegabzug Grundsätze][127]
128. [www.haufe.de][128]
129. [immoportal: Nebenkostenabrechnung bei Mieterwechsel][129]
130. [www.immowelt.de][130]
131. [heise: objego im Test][131]
132. [Haufe: Umsatzsteuer in der Nebenkostenabrechnung bei Gewerbemiete][132]
133. [Haufe: BGH, Begriff Center-Management ist unklar][133]
134. [HeizkostenV Gesamttext][134]
135. [HeizkostenV § 6a Abrechnungs- und Verbrauchsinformationen][135]
136. [ista: Abrechnungsinformationen][136]
137. [Haufe: Unterjährige Verbrauchsinformation, Fristen für Verwalter][137]
138. [HeizkostenV § 9a Kostenverteilung in Sonderfällen][138]
139. [Haufe: Heizölverbuchung][139]
140. [vzbv Marktwächter: Checkliste Heizkostenabrechnungen][140]
141. [VDIV: Verbrauchserfassung bei zentralen Wärmepumpen ab Oktober 2025 Pflicht][141]
142. [ista: Heizkostenabrechnung Wärmepumpe][142]
143. [BMWK: Berechnung und Aufteilung der Kohlendioxidkosten][143]
144. [Haufe: CO2-Preis-Aufteilung, die einzelnen Stufen][144]
145. [CO2KostAufG § 6][145]
146. [www.buzer.de][146]
147. [Berliner MieterGemeinschaft: Formelle Anforderungen und Berichtigung nach Fristablauf][147]
148. [Haufe: Betriebskostenabrechnung, die häufigsten Fallen][148]
149. [KI-Syndikat: Use Case Nebenkostenabrechnung][149]
150. [BGB § 560 Veränderungen von Betriebskosten][150]
151. [www.immowelt.de][151]
152. [IWW: Korrektur der Abrechnung auch nach Fristablauf möglich][152]
153. [Haufe-Kommentar § 556 BGB: Berichtigung von Abrechnungen][153]
154. [IWW: Zugang von Abrechnungen dokumentieren][154]
155. [www.gesetze-im-internet.de][155]
156. [Berliner Mieterverein: Digitale Belege für Betriebskosten][156]
157. [Osborne Clarke: Wandel von Betriebskostenbelegen von Papier zu digital][157]
158. [Bundesnetzagentur: Ende des Nebenkostenprivilegs][158]
159. [www.bundesregierung.de][159]
160. [IWW: Grundsteuer bei Mischnutzung, kein Vorwegabzug][160]
161. [rewis.io][161]
162. [EnWG § 42b Gemeinschaftliche Gebäudeversorgung][162]
163. [Solarserver: Solarize integriert Mieterstrom als Nebenbuch][163]
164. [ADAC: Wallbox im Mehrfamilienhaus][164]
165. [Mennekes: Flyer Förderprogramm Mehrparteienhaus][165]
166. [§ 16 Abs. 2 WEG (dejure.org)][166]
167. [www.gesetze-im-internet.de][167]
168. [SoftGuide-Ausschreibung: Immobilienunternehmen sucht Hausverwaltungssoftware (WEG, MV, SEV)][168]
169. [VDIV: Kostenverteilung praxisnah geregelt - Neufassung des § 16 Abs. 2 WEG][169]
170. [Haufe: Kostenverteilung (WEG)][170]
171. [Haufe: Jahresabrechnung für Gesamt-WEG ist auch bei Untergemeinschaften zwingend][171]
172. [vdiv.de][172]
173. [VDIV: Die Fälligkeitstheorie bei unterjährigem Eigentümerwechsel][173]
174. [VDIV: 10 Tipps zum Umgang mit Eigentümerwechseln][174]
175. [§ 28 WEG (gesetze-im-internet.de)][175]
176. [Haufe: Wirtschaftsplan - Grundsätze][176]
177. [content.immoware24.de][177]
178. [Software24 (Win-CASA): SEV-Modul][178]
179. [Haufe: Sonderumlage - Grundsätze][179]
180. [Haufe: Anteile an Sonderumlage müssen (nur) bestimmbar sein][180]
181. [Haufe: Jahresabrechnung - Zuführungen zur Rücklage][181]
182. [BGH, Urteil vom 04.12.2009, V ZR 44/09 (anwalt24.de)][182]
183. [www.gesetze-im-internet.de][183]
184. [BGH V ZR 271/12 (rewis)][184]
185. [BGH, Urteil vom 20.09.2024, V ZR 195/23 (rewis.io)][185]
186. [www.haufe.de][186]
187. [VDIV: 11 Tipps rund um den neuen Vermögensbericht][187]
188. [Haufe: WEG-Heizkostenabrechnung zwingend nach Verbrauch][188]
189. [rewis.io][189]
190. [§ 21 WEG - Nutzungen und Kosten bei baulichen Veränderungen (gesetze-im-internet.de)][190]
191. [www.gesetze-im-internet.de][191]
192. [§ 24 WEG - Einberufung, Vorsitz, Niederschrift (gesetze-im-internet.de)][192]
193. [VDIV-Partnerübersicht: Vulcavo][193]
194. [vdiv.de][194]
195. [VDIV: Umgang mit fehlenden oder fehlerhaften Textform-Stimmrechtsvollmachten][195]
196. [VDIV: Keine Panik! (Anbieterübersicht digitale Eigentümerversammlung)][196]
197. [§ 25 WEG - Beschlussfassung (gesetze-im-internet.de)][197]
198. [VDIV: 1a! - die virtuelle Versammlung ist da][198]
199. [casavi: Hybrid Owners Meeting][199]
200. [VDIV: Der Umlaufbeschluss - die gesetzlich geregelte neue Form][200]
201. [Pantaenius/Fritsch: Virtuelle Eigentümerversammlungen (PDF)][201]
202. [Immoware24 Handbuch: Beschlusssammlung][202]
203. [SoftGuide: etg24][203]
204. [Haufe: Balkonkraftwerke, das gilt für WEG und Vermieter][204]
205. [VDIV: Balkonkraftwerke, was gilt][205]
206. [VDIV: Das Ende der analogen Belegprüfung][206]
207. [§ 29 WEG - Verwaltungsbeirat (gesetze-im-internet.de)][207]
208. [§ 26 WEG - Bestellung und Abberufung des Verwalters (gesetze-im-internet.de)][208]
209. [www.buzer.de][209]
210. [VDIV: Leistung hat ihren Preis (Verwaltervergütung)][210]
211. [Immoware24 Handbuch: Verwalterhonorarabrechnung][211]
212. [IHK Osnabrück: Der zertifizierte Verwalter im Wohnungseigentumsgesetz][212]
213. [IHK Hannover: Weiterbildungspflicht für Immobilienmakler/Verwalter][213]
214. [immoware24.de][214]
215. [Haufe: WEG-Jahresabrechnung und Betriebskostenabrechnung bei vermieteter Wohnung][215]
216. [BGH, Urteil vom 25.01.2017, VIII ZR 249/15 (rewis.io)][216]
217. [Bitkom: Anruf statt App - Kontakt zur Hausverwaltung bleibt analog (23.01.2026)][217]
218. [SoftGuide: Funktion Mieterportal][218]
219. [Vodafone Immobilienwirtschaft: Digitale Mieterkommunikation][219]
220. [App Store: Meine WBG Fürth][220]
221. [Buildium: Using a tenant portal app for easier rent payments and maintenance][221]
222. [App Store: MEAG Mieterportal][222]
223. [SoftGuide: Funktion Eigentümerportal][223]
224. [miet-check: Zählerstand-Manager][224]
225. [Aareon Sustain MeterCollect Factsheet][225]
226. [ista: Datenschutz in der Hausverwaltung][226]
227. [Dr. Datenschutz: Die Hausverwaltung einer WEG und der Datenschutz][227]
228. [VDIV-Magazin 3/2025: Digitale Barrieren müssen fallen][228]
229. [CMS: Barrierefreiheitsstärkungsgesetz - Rechtssicherheit für Unternehmen][229]
230. [App Store: Immosolution (Sprachangaben)][230]
231. [Famulor: KI-Telefonassistent für Hausverwaltungen 2026 - Leitfaden][231]
232. [SoftGuide: SMARTBRIX][232]
233. [Immoware24 Handbuch: Ticketsystem][233]
234. [VDIV-Magazin: Vereinfachte Vorgänge - Workflow-Optimierung durch Ticketsysteme][234]
235. [SoftGuide: Hausverwalter.ai][235]
236. [casavi: Workflow-Beispiele Übersicht (PDF)][236]
237. [VDIV Partnerübersicht: facilioo][237]
238. [casavi: Features][238]
239. [KI-Syndikat: Use Case Handwerker-Beauftragung][239]
240. [Dr. Datenschutz: DSGVO-Problem bei der Weitergabe von Mieterdaten an Handwerker][240]
241. [casavi: Call recognition via telephone connection (CTI)][241]
242. [CREM Solutions (iX-Haus): CTI-Telefonanbindung][242]
243. [immocloud Test (trusted.de)][243]
244. [casavi: Efficient customer communication][244]
245. [WBS Legal: WhatsApp Business und Datenschutz][245]
246. [App Store: HausBuddy][246]
247. [Allthings Case Study Weber Verwaltungen][247]
248. [yagemi: Dokumentenmanagement (DMS) – digitale Ablage][248]
249. [ki-syndikat: objego][249]
250. [trusted.de: objego Test][250]
251. [Immoware24 Handbuch: Mastervorlagen][251]
252. [ImmoScout24: Mietschuldenfreiheitsbescheinigung][252]
253. [Haus & Grund: Mietschuldenfreiheitsbescheinigung][253]
254. [WHK Controlling: GoBD und Aufbewahrungsfristen][254]
255. [Haufe: Verwaltungsunterlagen - Aufbewahrungsfristen (WEG)][255]
256. [casavi: Hybrid letter dispatch][256]
257. [VDIV: Urteil - Einladung an die veraltete E-Mail-Adresse][257]
258. [ERGO Rechtsportal: Nebenkostenabrechnung Frist][258]
259. [Berliner Mieterverein: BGH zum Einwurf-Einschreiben][259]
260. [Immoware24 Handbuch: Postausgang (E-POST-Schnittstelle)][260]
261. [Deutsche Post: E-POSTBUSINESS API für Softwarelösungen][261]
262. [skill-sprinters: KI in der Immobilien- und Hausverwaltung][262]
263. [Dr. Web: BetreiberCockpit (Prüffristen)][263]
264. [connect professional: Aareon Hausverwaltung plus 2026 - Funktionstabelle (PDF)][264]
265. [homeandsmart: casavi - moderne und vernetzte Immobilienverwaltung][265]
266. [Aareon: Leistungsbeschreibung Mareon für Wohnungsunternehmen 02.2026 (PDF)][266]
267. [LTO: BGH zu Erhaltungsmaßnahmen - WEG muss keine Vergleichsangebote einholen][267]
268. [Aareon: Leistungsbeschreibung Rechnungsportal 04/2026 (PDF)][268]
269. [IHK Düsseldorf: Die E-Rechnung - Übergangsfristen][269]
270. [Plentific und facilioo: strategische Partnerschaft][270]
271. [Plentific: Rahmenverträge][271]
272. [HITS Wartungsplaner (pfitconsult)][272]
273. [Aareon: Vortrag Wartungsverträge (PDF)][273]
274. [Aareon: Mobile Verkehrssicherung (PDF)][274]
275. [Plentific: Whitepaper Verkehrssicherheit 2023 (PDF)][275]
276. [Bundesgesundheitsministerium: Trinkwasserverordnung und Legionellen][276]
277. [Stadt Bielefeld: Legionellen - Anzeige- und Untersuchungspflichten (PDF)][277]
278. [TÜV SÜD: Betriebssicherheitsverordnung Aufzug][278]
279. [Haufe: Verkehrssicherung im Wohnungseigentum - Aufzüge][279]
280. [ista: Wie oft muss ich den Rauchwarnmelder prüfen?][280]
281. [www.din.de][281]
282. [Aareon: Infoblatt Mobile Verkehrssicherung (PDF)][282]
283. [Aareon: Referenzkundenbericht Mobile Verkehrssicherung (LEG, PDF)][283]
284. [VDIV: Praxistest (mobile Übergabe-Apps)][284]
285. [App Store: ImmoCheck App][285]
286. [VDIV: Remote-Immobilienverwaltung - Effizienz plus Transparenz][286]
287. [SIB Sachsen: Technisches Anlagenbuch (PDF)][287]
288. [App Store: MyBuilding24][288]
289. [Haufe: Privates Baurecht - unterschiedliche Mängelfristen][289]
290. [Re-Leased: Top Property Management Platforms for Maintenance Operations 2026][290]
291. [Haufe: Erhaltungsplanung (ZertVerwV)][291]
292. [bau.de: Wartung im Wohnungseigentum, WEG 2026][292]
293. [Plentific: Aareon-Yuneo-Integration und Instandhaltung][293]
294. [VDIV-Magazin: 10 Tipps zur Beantragung von Fördermitteln für WEG][294]
295. [Haufe: Fördermitteleinsatz, Beantragung von Fördermitteln][295]
296. [SoftGuide: Funktion Schadensmanagement][296]
297. [konii: Effiziente Schadenregulierung setzt beim ERP-System an (Advertorial)][297]
298. [Vodafone Immobilienwirtschaft: Digitale Schließanlage][298]
299. [Baulinks: Resivo von Dormakaba, Zutrittsverwaltung für Immobilienverwaltungen][299]
300. [Haus & Grund: Infoblatt W15 GModG Energieausweis (PDF)][300]
301. [Haus & Grund: GModG – Pflichtangaben in Immobilienanzeigen][301]
302. [HeizkostenV § 5 Ausstattung zur Verbrauchserfassung][302]
303. [Rödl: Heizkostenverteiler-Austausch, Frist 2026][303]
304. [buzer.de: § 60b GModG][304]
305. [www.gesetze-im-internet.de][305]
306. [ista: ESG-Manager][306]
307. [Vermieter-Ratgeber (IVV 10/2024): KlimaPfadfinder (PDF)][307]
308. [baulinks: Digitaler Heizungskeller - optimierter Heizungsbetrieb durch KI][308]
309. [Telekom: Smart Building bei Stadtsiedlung Heilbronn][309]
310. [VDIV aktuell: Viel ungenutztes Potenzial - WEG-Buchhaltung, Rechnungserfassung und Zahlungsverkehr][310]
311. [Impower Blog: Rechnungsverarbeitung (Praxisbeispiel)][311]
312. [ImmoScout24: Mieterkommunikation mit KI][312]
313. [konii: KI gezielt einsetzen, damit Prozesse einfacher werden (Aareon)][313]
314. [VDIV-Magazin: KI-Anruf-Service][314]
315. [fonio.ai: KI-Telefonassistent für die Hausverwaltung][315]
316. [AppFolio Newsroom: AI Agents (Realm-X Performers)][316]
317. [Yardi: Virtuoso AI Agents (11.09.2025)][317]
318. [Haufe: EU AI Act - neue Transparenzpflicht ab August 2026][318]
319. [www.ihk.de][319]
320. [ImmoGenio: Multi-Faktor-Authentifizierung (TOTP/2FA) in der Hausverwaltung][320]
321. [www.microsoft.com][321]
322. [haussoft Test (trusted.de)][322]
323. [www.ninjaone.com][323]
324. [WKO: DSGVO - Pflichten des Auftragsverarbeiters][324]
325. [Haus & Grund: Was ist ein Auftragsverarbeitungsvertrag][325]
326. [Haufe: Löschung der Interessentendaten][326]
327. [VDIV: Weniger ist mehr (Löschfristen)][327]
328. [www.rentvine.com][328]
329. [Buchhaltungssoftware für Immobilienverwaltung Vergleich 2026 (Dr. Web)][329]
330. [www.getapp.com][330]
331. [IHK-Handout GoBD-Webinar vom 19.09.2025][331]
332. [Lexware Hilfe: Wie prüft der Betriebsprüfer (Z1/Z2/Z3)][332]
333. [datenbank.nwb.de][333]
334. [www.ihk-muenchen.de][334]
335. [SoftGuide: Cloud, On-Premises oder hybride Lösung][335]
336. [enloc: EN.Tab mobile Wohnungsübergabe][336]
337. [trusted.de: Hausverwaltungssoftware im Test][337]
338. [CREM Solutions: Stammdatenimport (iX-Haus)][338]
339. [Impower: ERP-Wechsel leicht gemacht][339]
340. [Bundesnetzagentur: Datenverarbeitungsdienste und Anbieterwechsel (Data Act)][340]
341. [IT-Recht Kanzlei: SaaS-Anbieterwechsel, Wechselentgelte ab 2027][341]
342. [VDIV: Wenn die Verwaltung wechselt][342]
343. [www.haufe.de][343]
344. [Immoware24 Handbuch: Liegenschaften (ARGE-DTA-Versionen)][344]
345. [ista Developer Portal][345]
346. [CREM Solutions: iX-Haus Heizkosten plus][346]
347. [VDIV Partnerübersicht: Impower][347]
348. [immowelt: Mietrechtsreform 2026, Möblierungszuschlag][348]
349. [ImmoScout24: Mietvertrag für möblierte Wohnung][349]
350. [captain.legal: Möblierungszuschlag für möbliertes WG-Zimmer][350]
351. [miet-check: WG vermieten, Mietvertrag für Vermieter][351]
352. [Stiftung Warentest: WG-Mietvertrag, drei Varianten][352]
353. [ImmoScout24: WG vermieten][353]
354. [Fairwalter: Datenblatt][354]
355. [immowelt: Mietrechtsreform 2026, Änderungen für Vermieter][355]
356. [dejure.org][356]
357. [SoftGuide-Ausschreibung: Fachhochschule sucht Software zur Verwaltung von Unterkünften][357]
358. [GetApp: Livinsoft][358]
359. [Smoobu: Channel Manager für Ferienwohnungen][359]
360. [Lodgify: Channel-Manager-Software im Vergleich][360]
361. [hackceleration: Ferienhaus-Software Vergleich 2026][361]
362. [Bundesnetzagentur: Kurzzeitvermietungs-Verordnung][362]
363. [EUR-Lex: Verordnung (EU) 2024/1028][363]
364. [Wohnungsbindungsgesetz (WoBindG)][364]
365. [Stadt München: Ablauf der Mietpreis- und Belegungsbindung][365]
366. [Zweite Berechnungsverordnung (II. BV)][366]
367. [WoBindG § 8a][367]
368. [crem solutions: iX-Haus Mitgliederverwaltung][368]
369. [Aareon: Factsheet Mitgliederwesen][369]
370. [ÖVI: Mietzins und Betriebskosten (MRG)][370]
371. [RIS Österreich: § 21 MRG][371]
372. [law.ch: Mietzinserhöhung, Formular- und Begründungspflicht][372]
373. [Beobachter: Ein fehlendes Detail macht die Anfangsmiete ungültig][373]
374. [VDIV-Verwalter-Monitor: ERP-Software, Zufriedenheit und Wechselbereitschaft][374]
375. [VDIV-Magazin: Der ERP-Markt im Wandel][375]
376. [trusted.de: Immoware24 Test][376]
377. [VDIV aktuell: Schritt für Schritt zur neuen Software][377]
378. [VDIV aktuell: VDIV Verwalter-Monitor][378]
379. [softwareabc24: Wie viel kostet eine Hausverwaltungssoftware?][379]
380. [softwareabc24: Wie viel kostet eine Vermieter Software?][380]
381. [OMR Reviews: immocloud][381]
382. [drweb: CRM für Hausverwaltungen][382]
383. [Deutscher Mieterbund: Bundestag beschliesst Reformpaket für mehr Mieterschutz][383]
384. [www.gleisslutz.com][384]
385. [www.haufe.de][385]
386. [VDIV: Energieausweise ab 2027 digital und deutlich umfangreicher][386]
387. [www.gmodg.bund.de][387]
388. [Haufe: CO2-Kosten - Vermieter zahlen deutlich mehr][388]
389. [TKG § 72 Glasfaserbereitstellungsentgelt][389]
390. [Bundestag hib 692/2026: CO2-Preis 2027][390]
391. [www.gesetze-im-internet.de][391]
392. [Berliner MieterGemeinschaft: Kaution][392]
393. [Gesetze im Internet: § 557a BGB][393]
394. [www.bundestag.de][394]
395. [Haufe: Mietpreisbremse läuft weiter bis Ende Dezember 2029][395]
396. [Haufe: Kündigung - Form und Inhalt][396]
397. [www.buzer.de][397]
398. [HeizkostenV § 12 Kürzungsrecht, Übergangsregelungen][398]
399. [Berliner Mieterverein Info 186: Kürzungsrechte bei der Heizkostenabrechnung][399]
400. [www.haufe.de][400]
401. [vdiv.de][401]
402. [Haufe: Keine Ausschlussfrist bei Gewerberaum][402]
403. [www.haufe.de][403]
404. [lexetius.com][404]
405. [www.etl.de][405]
406. [www.gesetze-im-internet.de][406]
407. [www.steuerschroeder.de][407]
408. [Steuertipps: Als Mieter haushaltsnahe Dienstleistungen absetzen][408]
409. [IWW: Flächenbezogener Verzicht auf die Steuerfreiheit (§ 9 UStG)][409]
410. [www.eba.europa.eu][410]
411. [Commerzbank: Umstellung von MT-Formaten auf camt-Formate in EBICS][411]
412. [GoCardless: Wann wird ein SEPA-Mandat ungültig?][412]
413. [IHK Schwerin: Melde- und Benachrichtigungspflichten (Art. 33 DSGVO)][413]
414. [IHK Köln: Barrierefreiheit von Dienstleistungen und Produkten][414]
415. [IHK Bremen: BFSG - Pflichten für Unternehmen][415]
416. [Heuking: KI-Omnibus 2026 - Trilog-Einigung zur Änderung des AI Act][416]
417. [www.gesetze-im-internet.de][417]
418. [Berliner Mieterverein: 20 Fragen und Antworten zu Rauchwarnmeldern][418]
419. [co2online: Feuerstättenschau][419]
420. [ohne-makler.net: E-Check-Pflicht][420]
421. [www.ista.com][421]
422. [immocloud Tool-Profil (KI-Syndikat)][422]
423. [Buhl: WISO Vermieter 365][423]
424. [SoftGuide: hellohousing][424]
425. [softwareabc24: Wohnify][425]
426. [softwareabc24: SCALARA][426]
427. [Aareon: Leistungsbeschreibung PowerHaus (05/2026)][427]
428. [DOMUS Produktbroschüre 2026][428]
429. [konii: Aareon NEXT 2026 - KI wird zum digitalen Teamplayer][429]
430. [Aareon: Leistungsbeschreibung KARTHAGO (05/2026)][430]
431. [Capterra: Win-CASA][431]
432. [KI-Syndikat: GFAD (haussoft, immo4u)][432]
433. [casavi Pressemitteilung Rebranding 2026][433]
434. [Capterra: hausify][434]
435. [Docusign: Kundenspotlight Immomio][435]
436. [omr.com][436]
437. [Buildium: Buildium vs AppFolio][437]
438. [Dupple: Best Property Management Software in 2026][438]
439. [Capterra: TenantCloud][439]
440. [WEG-Verwalter-Software: die 7 besten Programme 2026 (Hackceleration)][440]
441. [Capterra: hellohousing][441]
442. [trusted.de: DOMUS Test][442]
443. [trusted.de: Beste Immobilienverwaltung Software][443]
444. [trusted.de: objego Nutzerbewertung][444]
445. [Vermietet.de Bewertungen (ErfahrungenScout)][445]
446. [Bitkom: Jeder Fünfte fragt bei der Nebenkostenabrechnung die KI][446]
447. [VDIV: Branchenbarometer 2026 - Digitalisierung steigt auf der Prioritätenliste][447]
448. [VDIV Presse: Branchenbarometer 2026 - Immobilienverwaltungen zunehmend überlastet][448]
449. [www.beck-aktuell.de][449]
450. [Jura Online: BAG verneint Anscheinsbeweis beim Einwurf-Einschreiben (06.08.2026)][450]

[1]: <https://www.yagemi.de/blog/digitalisierung/hausverwaltung-software-mieterportal/>
[2]: <https://partner.haufe-lexware.com/fileadmin/user_upload/Lexware_hausverwaltung_Datenblatt.pdf>
[3]: <https://lex-blog.de/wp-content/uploads/2024/06/20240606_2025_Lexware_hausverwaltung_Datenblatt.pdf>
[4]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/V11%20-%20Wohnfla%CC%88che.pdf>
[5]: <https://dejure.org/dienste/vernetzung/rechtsprechung?Text=BGHZ+208%2C+18>
[6]: <https://www.softguide.de/programm/verwaltio>
[7]: <https://www.software24.com/media/pdf/17/ca/11/CRM-Beschreibung-und-Bedienhinweise.pdf>
[8]: <https://www.haufe.de/id/beitrag/anlagen-v-einkuenfte-aus-vermietung-und-verpachtung-v-61-grundstuecksgemeinschaften-HI16887062.html>
[9]: <https://www.gesetze-im-internet.de/heizkostenv/__9b.html>
[10]: <https://www.ista.com/de/kontakt-service/fachwissen/eichfrist-wasserzaehler-waermezaehler>
[11]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/iX-Haus-Schluesselverwaltung.pdf>
[12]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-18-zeitmietvertrag-das-mietverhaeltnis-auf-bestimmte-zeit.htm>
[13]: <https://www.finanztip.de/staffelmiete/>
[14]: <https://www.buzer.de/gesetz/6597/b17876.htm>
[15]: <https://www.destatis.de/DE/Themen/Wirtschaft/Preise/Verbraucherpreisindex/Methoden/Erlaeuterungen/informationen-zur-wertsicherungsklauseln.html>
[16]: <https://www.gesetze-im-internet.de/bgb/__557b.html>
[17]: <https://www.beck-aktuell.de/heute-im-recht/rechtspolitik-gesetzgebung/mietrechtsreform-bundestag-mietpreisbremse-mieterschuttz-2026-12-17>
[18]: <https://www.bundestag.de/presse/hib/kurzmeldungen-1245644>
[19]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-20-mieterhoehungen-nach-%C2%A7558-bgb-berliner-mietspiegel-jahressperrfrist-vergleichsmiete-kappungsgrenze-zustimmungserfordernis/>
[20]: <https://www.gesetze-im-internet.de/bgb/__558.html>
[21]: <https://trusted.de/vermietet-de>
[22]: <https://www.haufe.de/immobilien/wirtschaft-politik/mietspiegel-reform-immobilienbranche-gegen-ausweitung_84342_484664.html>
[23]: <https://www.finanztip.de/mietwohnung-modernisierung>
[24]: <https://www.buzer.de/559e_BGB.htm>
[25]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-169-die-mietpreisbremse-bei-wiedervermietung.htm>
[26]: <https://www.lto.de/recht/nachrichten/n/bundestag-verlaengert-mietpreisbremse-bis-2029>
[27]: <https://www.haufe.de/immobilien/verwaltung/mietkaution/hoehe-faelligkeit-und-zahlung_258_159838.html>
[28]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-7-mietkaution-und-die-rechte-des-mieters.htm>
[29]: <https://stadt.muenchen.de/dam/Home/Stadtverwaltung/Sozialreferat/wohnungsamt/Mietberatung/LHM-Infoblatt-Ordentliche-Kuendigung.pdf>
[30]: <https://www.heise.de/download/specials/Hausverwaltungssoftware-im-Vergleich-7151831>
[31]: <https://www.aareon.de/sixcms/media.php/23/Erweiterungsoption%20Wechselmanagement.pdf>
[32]: <https://www.ista.com/de/blog/vermieten-verwalten/in-3-schritten-zum-erfolgreichen-mieterwechsel/>
[33]: <https://www.softguide.de/programm/novalis-haus-und-mietverwaltungsprogramm>
[34]: <https://www.ihk.de/rheinhessen/rechtundsteuern/gewerberecht/gewerberaummietvertrag-1449730>
[35]: <https://www.gesetze-im-internet.de/prkg/__3.html>
[36]: <https://www.ihk.de/chemnitz/recht-und-steuern/rechtsinformationen/gewerberecht/nach-branchen/immobilenwirtschaft/pflichten-vermieter-2994118>
[37]: <https://www.gesetze-im-internet.de/bmg/__19.html>
[38]: <https://www.bundestag.de/dokumente/textarchiv/2026/kw51-de-mietrecht-1245302>
[39]: <https://content.immoware24.de/content/manual/4_Dashboard.pdf>
[40]: <https://www.softguide.de/funktion/leerstandsmanagement>
[41]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/Final_073_Leistungsbeschreibung_Wohnungshelden_202508.pdf>
[42]: <https://wordpress.org/plugins/bsdimmo/>
[43]: <https://omr.com/en/reviews/product/everreal>
[44]: <https://www.datenschutzkonferenz-online.de/media/oh/OH_Einholung_von_Selbstauskuenften_Mietinteressenten_V2_Anhang.pdf>
[45]: <https://www.ihk.de/halle/recht/datenschutz/anforderungen-an-mieterselbstauskuenfte-7006304>
[46]: <https://www.immobilienscout24.de/wissen/mieten/bonitaetsauskunft.html>
[47]: <https://uploads-ssl.webflow.com/5f3639fc341cd56ce35e1043/61925e8f6b1636674f40b6b1_CaseStudy_MIAG.pdf>
[48]: <https://www.docusign.com/de-de/fallstudien/prozessoptimierung-durch-digitale-vermietung-und-docusign-esignature-bei-immomio>
[49]: <https://www.drweb.de/mietvertrag-e-signatur-hausverwaltung-acrobat-soda/>
[50]: <https://www.noerr.com/de/insights/elektronische-signaturen-in-der-immobilienwirtschaft---vertraege-rechtssicher-digital-unterzeichnen>
[51]: <https://vdiv.de/publikationen/magazine/detail/hier-greift-eins-ins-andere-best-practice-digitale-wohnungsuebergabe>
[52]: <https://www.heise.de/download/specials/immocloud-im-Test-Immobilienverwaltung-fuer-Vermieter-und-Hausverwalter-11226206>
[53]: <https://www.buhl.de/software/wiso-hausverwalter-365/>
[54]: <https://www.drweb.de/hausverwaltungssoftware-vergleich/>
[55]: <https://deutschesmietrecht.de/betriebskosten/724-mietrueckstaende-zahlungen-verbuchung.html>
[56]: <https://www.haufe.de/id/beitrag/miete-5-verzug-HI923439.html>
[57]: <https://www.immoware24.de/wp-content/uploads/2017/02/3_Wichtige_Einstiegstipps.pdf>
[58]: <https://www.drweb.de/banking-software-vergleich/>
[59]: <https://www.immoware24.de/wp-content/uploads/2022/04/Produktbroschuere_Immoware24.pdf>
[60]: <https://www.gerlingen.de/-/Dienstleistungen/uebernahme-von-mietrueckstaenden-waehrend-des-bezugs-von-buergergeld-beantragen/vbid6025423>
[61]: <https://buhl.de/vermieter-web/tag/mietschulden>
[62]: <https://gocardless.com/de/handbuch/sepa/vorabankuendigungen>
[63]: <https://www.aareal-bank.com/fileadmin/02_Kunden/06_Downloads_PDF/2024/FF_Mietenmanagement.pdf>
[64]: <https://content.immoware24.de/content/manual/BAS_Informationen.pdf>
[65]: <https://www.ihk.de/sbh/unternehmer/recht-steuern/empfaengerpruefung-bei-ueberweisungen-6749238>
[66]: <https://www.datev.de/web/de/berufsgruppenuebergreifend/gesetzliche-themen/payment/verification-of-payee>
[67]: <https://www.buildium.com/blog/6-must-have-property-management-accounting-tools/>
[68]: <https://www.otto-schmidt.de/news/zivil-und-zivilverfahrensrecht/weg-voraussetzungen-fur-eine-schlussige-jahresgesamtabrechnung-2020-11-18.html>
[69]: <https://vdiv.de/aktuelles/advertorials-details/treuhandkonten-direkt-aus-ihrer-hausverwaltungssoftware>
[70]: <https://landager.com/de/docs/tenant-portal/paying-rent-in-the-tenant-portal>
[71]: <https://housinganywhere.com/de/online-mietzahlung>
[72]: <https://www.software24.com/media/pdf/7e/75/3c/Mahnen.pdf>
[73]: <https://www.haufe.de/id/beitrag/9-hausgeldinkasso-i-ueberblick-HI15273702.html>
[74]: <https://deutschesmietrecht.de/mietvertrag/tipps-vermieter-mietvertrag-mietrecht/436-mietrueckstaende-verzugszinsen-berechnen.html>
[75]: <https://www.gesetze-im-internet.de/bgb/BJNR001950896.html>
[76]: <https://www.hausundgrund.de/verein/heide/blog/kuendigung-wegen-zahlungsverzugs-was-ist-die-schonfristzahlung>
[77]: <https://www.rentmanager.com/accounting/>
[78]: <https://www.lto.de/recht/nachrichten/n/reform-mietrecht-index-moeblierung-schonfrist-2026>
[79]: <https://www.haufe.de/immobilien/verwaltung/bgh-nachzahlung-von-miete-heilt-ordentliche-kuendigung-nicht_258_379062.html>
[80]: <https://www.haufe.de/id/beitrag/hausgeld-mahnwesen-zertverwv-4-inkasso-HI15466025.html>
[81]: <https://www.creditreform.de/fileadmin/user_upload/Creditreform_Koeln/docs/NEU_Produktblatt_Creditreform_Mahnwesen.pdf>
[82]: <https://www.ista.com/de/kontakt-service/fachwissen/abflussprinzip/>
[83]: <https://www.ihk.de/dresden/hauptnavigation/recht-steuern/erechnung-6232764>
[84]: <https://haufe.de/id/beitrag/e-rechnung-was-vermieter-wissen-muessen-HI16738255.html>
[85]: <https://www.etl.de/e-rechnung/vermietung-verpachtung/>
[86]: <https://www.dihk.de/de/serviceportal/fuer-gewerbetreibende-unternehmer/recht-regeln-und-sicherheit/e-rechnung-2027-endet-fuer-groessere-betriebe-die-allgemeine-uebergangsfrist--194590>
[87]: <https://omr.com/de/reviews/contenthub/rechnungsfreigabe-mittelstand>
[88]: <https://vdiv.de/publikationen/magazine/detail/ki-unterstuetzung-beim-rechnungseingang>
[89]: <https://www.softguide.de/programm/hausverwaltung>
[90]: <https://www.haufe.de/id/beitrag/jahresabrechnung-1-grundsaetze-HI8888955.html>
[91]: <https://immoware24.de/wp-content/uploads/2025/01/12_SEVinWEG-Objekten.pdf>
[92]: <https://vdiv.de/aktuelles/urteile/details/hausgeld-treuhandkonten-des-verwalters-sind-verboten>
[93]: <https://www.haufe.de/id/beitrag/konten-im-wohnungseigentum-HI636804.html>
[94]: <https://www.lexware.de/wissen/buchhaltung-finanzen/gobd>
[95]: <https://www.lfst.bayern.de/fileadmin/RESSOURCEN/INFORMATIONEN/Steuerinfos/Weitere_Themen/Aussenpruefung/2019-11-28-GoBD-1.pdf>
[96]: <https://www.immoware24.de/wp-content/uploads/2017/02/Update-Info_Schnittstelle_Buchungsexport.pdf>
[97]: <https://www.datev-community.de/t5/Technisches-zu-Software/Hausverwaltungssoftware/m-p/485138>
[98]: <https://www.softguide.de/funktion/darlehensverwaltung>
[99]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Hypothekenbuchhaltung.pdf>
[100]: <https://www.haufe-akademie.de/blog/themen/immobilien-themenbereiche/hausverwaltung/amp/>
[101]: <https://www.immoware24.de/wp-content/uploads/2025/01/11_AbrechnungWEG-Verwaltung.pdf>
[102]: <https://www.buhl.de/steuer/ratgeber/anlage-v/>
[103]: <https://www.lexware.de/funktionen/anlagenverwaltung/>
[104]: <https://www.buhl.de/wiso-hausverwalter/>
[105]: <https://www.haufe.de/id/beitrag/feststellungserklaerung-2025-ueber-einheitliche-und-gesond-11-anlage-fe-v-HI17108196.html>
[106]: <https://www.hausundgrund.de/verein/frankfurtammain/fachwissen/2025071/Gewerbemietvertr%C3%A4ge>
[107]: <https://betriebs-berater.ruw.de/steuerrecht/urteile/Merkmal-ausschliesslich-beim-Verzicht-auf-die-Umsatzsteuerbefreiung-nach--4-Nr.-12-UStG-16474>
[108]: <https://www.iww.de/mbp/steuern-und-bilanzierung-aktuell/umsatzsteuer-aktuelle-umsatzsteuerliche-brennpunkte-bei-der-vermietung-von-grundstuecken-f84671>
[109]: <https://www.steuerschroeder.de/blog/?p=41587>
[110]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-117-haushaltsnahe-dienstleistungen-und-handwerkerleistungen-im-mietrecht-nach-%C2%A735a-estg-steuerbescheinigung-ueber-betriebskosten.htm>
[111]: <https://www.haufe.de/id/beitrag/hilbertwolf-abc-fuehrer-lst-wohnungseigentuemergemeinschaft-HI7473383.html>
[112]: <https://www.haufe.de/id/beitrag/zinsabschlagsteuer-HI637609.html>
[113]: <https://www.smartsteuer.de/online/lexikon/e/erhaltungsruecklage/>
[114]: <https://immoware24.de/wp-content/uploads/2025/01/4_Dashboard.pdf>
[115]: <https://www.immobilienscout24.de/anbieten/private-anbieter/lp/vermietetde.html>
[116]: <https://www.appfolio.com/features/accounting-and-reporting>
[117]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/iX-Haus-Dynamische-Tabellen.pdf>
[118]: <https://lex-blog.de/wp-content/uploads/2023/08/Lexware_hausverwaltung_Datenblatt_2024.pdf>
[119]: <https://www.drweb.de/betriebskostenabrechnung-software-vergleich/>
[120]: <https://www.gesetze-im-internet.de/betrkv/__2.html>
[121]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-85-umlagefaehige-betriebskosten-oder-nebenkosten-das-duerfen-vermieter-abrechnen.htm>
[122]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-526-sonstige-betriebskosten-HI15985791.html>
[123]: <https://bmgev.de/verteilerschluessel-umlagemassstab>
[124]: <https://www.iww.de/mk/wohnraummiete/heizkosten-abrechnung-nach-abflussprinzip-ist-unzulaessig-f56751>
[125]: <https://www.gesetze-im-internet.de/bgb/__556a.html>
[126]: <https://content.immoware24.de/content/manual/10_AbrechnungMietverwaltung.pdf>
[127]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-361-grundsaetze-HI1840845.html>
[128]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-363-vorwegabzug-bei-einzelnen-betriebskosten-HI1840847.html>
[129]: <https://www.immoportal.com/verwalten/immobilienverwaltung/die-nebenkostenabrechnung-bei-mieterwechsel-was-ist-zu-beachten>
[130]: <https://www.immowelt.de/ratgeber/vermieten/betriebskostenabrechnung>
[131]: <https://www.heise.de/download/specials/objego-im-Test-Immobilien-einfach-verwalten-und-vermieten-9163013>
[132]: <https://www.haufe.de/immobilien/verwaltung/bgh-umsatzsteuer-auf-nebenkosten-bei-der-gewerbemiete_258_532154.html>
[133]: <https://www.haufe.de/immobilien/verwaltung/bgh-begriff-center-management-ist-unklar_258_82834.html>
[134]: <https://www.gesetze-im-internet.de/heizkostenv/BJNR002610981.html>
[135]: <https://www.gesetze-im-internet.de/heizkostenv/__6a.html>
[136]: <https://www.ista.com/de/dienstleistungen/heizkostenabrechnung/abrechnungsinformationen/>
[137]: <https://www.haufe.de/immobilien/verwaltung/unterjaehrige-verbrauchsinformation-fristen-fuer-verwalter_258_644426.html>
[138]: <https://www.gesetze-im-internet.de/heizkostenv/__9a.html>
[139]: <https://www.haufe.de/id/beitrag/heizoelverbuchung-weg-HI1241128.html>
[140]: <https://www.vzbv.de/sites/default/files/downloads/2020/01/30/marktwaechter-energie-checkliste-heizkostenabrechnungen.pdf>
[141]: <https://vdiv.de/news-details/uebergangsfrist-endet-verbrauchserfassung-bei-zentralen-waermepumpen-ab-oktober-2025-pflicht>
[142]: <https://www.ista.com/de/loesungen/heizkostenabrechnung-waermepumpe/>
[143]: <https://www.bundeswirtschaftsministerium.de/Redaktion/DE/Artikel/Energie/berechnung-aufteilung-kohlendioxidkosten>
[144]: <https://www.haufe.de/id/beitrag/co2-preis-aufteilung-zwischen-vermieter-und-mieter-21-die-einzelnen-stufen-HI15467905.html>
[145]: <https://www.gesetze-im-internet.de/co2kostaufg/__6.html>
[146]: <https://www.buzer.de/6_CO2KostAufG.htm>
[147]: <https://bmgev.de/mieterecho/artikel/formelle-anforderungen-an-eine-betriebskostenabrechnung-und-inhaltliche-berichtigung-nach-ablauf-der-abrechnungsfrist>
[148]: <https://www.haufe.de/immobilien/verwaltung/betriebskostenabrechnung/die-haeufigsten-fallen_258_295018.html>
[149]: <https://www.ki-syndikat.de/usecases/immobilien/06-nebenkostenabrechnung/>
[150]: <https://www.gesetze-im-internet.de/bgb/__560.html>
[151]: <https://www.immowelt.de/ratgeber/vermieten/betriebskostenvorauszahlung>
[152]: <https://www.iww.de/mk/archiv/betriebskosten-formell-ordnungsgemaesse-abrechnung-korrektur-auch-nach-fristablauf-moeglich-f17664>
[153]: <https://www.haufe.de/id/kommentar/kinneschachbieber-bgb-556-vereinbarungen-ueber-betri-53-berichtigung-von-abrechnungen-HI1688731.html>
[154]: <https://www.iww.de/fmp/forderungsrecht/zugangsnachweis-zugang-von-abrechnungen-dokumentieren-f112901>
[155]: <https://www.gesetze-im-internet.de/bgb/__556.html>
[156]: <https://www.berliner-mieterverein.de/magazin/online/hintergrund/digitale-belege-fuer-betriebskosten.htm>
[157]: <https://www.osborneclarke.com/de/insights/digitalisierung-der-immobilienwirtschaft-der-wandel-von-betriebskostenbelegen-von-papier>
[158]: <https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Nebenkostenprivileg/artikel.html>
[159]: <https://www.bundesregierung.de/breg-de/aktuelles/digitalisierung-deutschland-telekommunikationsgesetz-2438672>
[160]: <https://www.iww.de/mk/wohnraummiete/betriebskostenabrechnung-grundsteuer-bei-mischnutzung-kein-vorwegabzug-fuer-gewerblich-genutzte-einheiten-f106866>
[161]: <https://rewis.io/urteile/urteil/xcv-10-05-2017-viii-zr-7916/>
[162]: <https://www.gesetze-im-internet.de/enwg_2005/__42b.html>
[163]: <https://www.solarserver.de/2025/11/28/solarize-plattform-integriert-mieterstrom-als-nebenbuch/>
[164]: <https://www.adac.de/rund-ums-fahrzeug/elektromobilitaet/laden/lademoeglichkeiten-mehrfamilienhaeusern/>
[165]: <https://www.mennekes.de/fileadmin/MEN-Deutschland/emobility/01_documents/10_sonstiges/mennekes_flyer_foerderprogramm_mehrparteienhaus_de_0426.pdf>
[166]: <https://dejure.org/gesetze/WEG/16.2.html>
[167]: <https://www.gesetze-im-internet.de/woeigg/WEG.pdf>
[168]: <https://www.softguide.de/ausschreibungen/immobilienunternehmen-sucht-hausverwaltungssoftware-weg-mv-sev>
[169]: <https://vdiv.de/publikationen/magazine/detail/kostenverteilung-praxisnah-geregelt-die-neufassung-des-16-abs-2-weg-loest-16-abs-2-bis-4-weg-a-f-ab-die-regelungen-hatten-sich-als-wenig-praktikabel-erwiesen>
[170]: <https://www.haufe.de/id/beitrag/kostenverteilung-weg-HI636808.html>
[171]: <https://www.haufe.de/immobilien/verwaltung/bgh-jahresabrechnung-bei-untergemeinschaften_258_549376.html>
[172]: <https://vdiv.de/aktuelles/urteile/details/bgh-justiert-seine-rechtsprechung-zur-jahresabrechnung-in-mehrhausanlagen-mit-untergemeinschaften>
[173]: <https://vdiv.de/publikationen/magazine/detail/die-faelligkeitstheorie-zu-den-rechten-und-pflichten-aus-abrechnungsspitzen-bei-unterjaehrigem-eigentuemerwechsel-kurz-wer-kassiert-wer-zahlt-nach>
[174]: <https://vdiv.de/publikationen/magazine/detail/10-tipps-zum-umgang-mit-eigentuemerwechseln>
[175]: <https://www.gesetze-im-internet.de/woeigg/__28.html>
[176]: <https://www.haufe.de/id/beitrag/wirtschaftsplan-31-grundsaetze-HI9021943.html>
[177]: <https://content.immoware24.de/content/manual/3_Wichtige_Einstiegstipps.pdf>
[178]: <https://www.software24.com/media/pdf/2f/35/40/SEV8DK7KuNOZJomG.pdf>
[179]: <https://www.haufe.de/id/beitrag/sonderumlage-1-grundsaetze-HI14943367.html>
[180]: <https://www.haufe.de/immobilien/verwaltung/bgh-anteil-an-sonderumlage-muss-bestimmbar-sein_258_624428.html>
[181]: <https://www.haufe.de/id/beitrag/jahresabrechnung-241-zufuehrungen-HI8888993.html>
[182]: <https://www.anwalt24.de/urteile/bgh/2009-12-04/v-zr-44_09>
[183]: <https://www.gesetze-im-internet.de/zvg/__10.html>
[184]: <https://rewis.io/urteile/urteil/xal-10-10-2013-v-zr-27112/>
[185]: <https://rewis.io/service/pdf/urteile/3pn-20-09-2024-v-zr-19523.pdf>
[186]: <https://www.haufe.de/immobilien/verwaltung/bgh-nur-zahlungsrelevante-fehler-kippen-jahresabrechnung_258_635188.html>
[187]: <https://vdiv.de/publikationen/magazine/detail/11-tipps-rund-um-den-neuen-vermoegensbericht-was-gehoert-rein-und-warum-ist-das-so>
[188]: <https://www.haufe.de/immobilien/verwaltung/bgh-weg-heizkostenabrechnung-zwingend-nach-verbrauch_258_82848.html>
[189]: <https://rewis.io/urteile/urteil/5ii-17-02-2012-v-zr-25110/>
[190]: <https://www.gesetze-im-internet.de/woeigg/__21.html>
[191]: <https://www.gesetze-im-internet.de/woeigg/BJNR001750951.html>
[192]: <https://www.gesetze-im-internet.de/woeigg/__24.html>
[193]: <https://vdiv.de/partneruebersicht/vulcavo>
[194]: <https://vdiv.de/publikationen/magazine/detail/neue-beschluesse-nach-der-weg-reform-2020-vdiv-deutschland-veroeffentlicht-beschlussvorlagensammlung>
[195]: <https://vdiv.de/aktuelles/urteile/details/versammlungsleitung-umgang-mit-fehlenden-oder-fehlerhaften-textform-stimmrechtsvollmachten>
[196]: <https://vdiv.de/publikationen/magazine/detail/keine-panik>
[197]: <https://www.gesetze-im-internet.de/woeigg/__25.html>
[198]: <https://vdiv.de/aktuelles/urteile/details/1a-die-virtuelle-versammlung-ist-da>
[199]: <https://casavi.com/en/software/hybrid-assemblies/>
[200]: <https://vdiv.de/publikationen/magazine/detail/der-umlaufbeschluss-die-gesetzlich-geregelte-neue-form-und-wie-man-sie-umsetzt>
[201]: <https://cdn.pantaenius.com/content/user_upload/Files/SACH/Branchen/Wohnungswirtschaft/5%20Virtuelle%20Eigent%C3%BCmerversammlungen%20-%20R%C3%BCdiger%20Fritsch.pdf>
[202]: <https://immoware24.de/wp-content/uploads/2025/01/16_Beschlussammlung.pdf>
[203]: <https://www.softguide.de/programm/etg24>
[204]: <https://www.haufe.de/immobilien/verwaltung/balkonkraftwerk-das-gilt-fuer-weg-vermieter_258_626800.html>
[205]: <https://vdiv.de/news-details/balkonkraftwerke-was-gilt>
[206]: <https://vdiv.de/publikationen/magazine/detail/das-ende-der-analogen-belegpruefung>
[207]: <https://www.gesetze-im-internet.de/woeigg/__29.html>
[208]: <https://www.gesetze-im-internet.de/woeigg/__26.html>
[209]: <https://www.buzer.de/26_WEG.htm>
[210]: <https://vdiv.de/publikationen/magazine/detail/leistung-hat-ihren-preis>
[211]: <https://content.immoware24.de/content/manual/9_Verwalterhonorarabrechnung.pdf>
[212]: <https://www.ihk.de/osnabrueck/recht-und-fair-play/handel-und-gewerbe/makler-bautraeger-baubetreuer/der-zertifizierte-verwalter-im-wohnungseigentumsgesetz-5066114>
[213]: <https://www.ihk.de/hannover/hauptnavigation/recht/gewerberecht/weiterbildungspflicht-fuer-immobilienmakler-verwalter-5222378>
[214]: <https://immoware24.de/wp-content/uploads/2025/01/Glossar.pdf>
[215]: <https://www.haufe.de/id/beitrag/8-rechnungswesen-und-finanzverwaltung-iv-weg-jahresabrechnung-und-betriebskostenabrechnung-bei-vermieteter-wohnung-HI15273862.html>
[216]: <https://rewis.io/urteile/urteil/wmc-25-01-2017-viii-zr-24915/>
[217]: <https://www.bitkom.org/Presse/Presseinformation/Anruf-statt-App-Kontakt-Hausverwaltung-analog>
[218]: <https://www.softguide.de/funktion/mieterportal>
[219]: <https://www.vodafone.de/immobilienwirtschaft/magazin/blog/digitale-mieterkommunikation.html>
[220]: <https://apps.apple.com/de/app/meine-wbg-f%C3%BCrth/id6748675116>
[221]: <https://www.buildium.com/blog/tenant-portal-app-easy-for-rent-payments-and-maintenance/>
[222]: <https://apps.apple.com/us/app/id1525508080>
[223]: <https://www.softguide.de/funktion/eigentuemerportal>
[224]: <https://www.miet-check.de/zaehlerstand-manager/>
[225]: <https://www.aareon.de/hubfs/AA-DE-Factsheets/aareon-sustain-metercollect-factsheet-04-2025.pdf>
[226]: <https://www.ista.com/de/blog/vermieten-verwalten/datenschutz-in-der-hausverwaltung-so-sind-mieterdaten-sicher/>
[227]: <https://www.dr-datenschutz.de/die-hausverwaltung-einer-weg-und-der-datenschutz/>
[228]: <https://vdiv.de/publikationen/magazine/detail/digitale-barrieren-muessen-fallen>
[229]: <https://cms.law/de/deu/publication/barrierefreiheitsstaerkungsgesetz-bfsg-rechtssicherheit-fuer-unternehmen>
[230]: <https://apps.apple.com/us/app/immosolution/id6752603358>
[231]: <https://www.famulor.io/de/blog/ai-voice-agent-for-property-management-the-2026-guide>
[232]: <https://www.softguide.de/programm/smartbrix>
[233]: <https://immoware24.de/wp-content/uploads/2025/01/23_Ticketsystem.pdf>
[234]: <https://vdiv.de/publikationen/magazine/detail/vereinfachte-vorgaenge-so-gelingt-workflow-optimierung-durch-ticketsysteme>
[235]: <https://www.softguide.de/programm/hausverwalterai>
[236]: <https://a.storyblok.com/f/291603014912326/407682/4c2db4d642/casavi-workflow-beispiele-uebersicht.pdf>
[237]: <https://vdiv.de/partneruebersicht/facilioo>
[238]: <https://casavi.com/en/features/>
[239]: <https://www.ki-syndikat.de/usecases/immobilien/20-handwerker-beauftragung/>
[240]: <https://www.dr-datenschutz.de/dsgvo-problem-bei-der-weitergabe-von-mieterdaten-an-handwerker/>
[241]: <https://casavi.com/en/?p=50253>
[242]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/CTI-Telefonanbindung.pdf>
[243]: <https://trusted.de/immocloud>
[244]: <https://casavi.com/en/?p=50827>
[245]: <https://www.wbs.legal/it-und-internet-recht/datenschutzrecht/whatsapp-business/>
[246]: <https://apps.apple.com/de/app/hausbuddy/id6444334330>
[247]: <https://allthings.me/hubfs/Allthings%20Case%20Studies/Case%20Study%20-%20Weber.%20Allthings%20CTA.pdf>
[248]: <https://www.yagemi.de/dokumentenmanagement-dms-beratung-hannover/>
[249]: <https://www.ki-syndikat.de/tools/objego/>
[250]: <https://trusted.de/objego>
[251]: <https://immoware24.de/wp-content/uploads/2025/01/19_Mastervorlagen.pdf>
[252]: <https://www.immobilienscout24.de/wissen/vermieten/mietschuldenfreiheitsbescheinigung.html>
[253]: <https://www.hausundgrund.de/mietschuldenfreiheitsbescheinigung-was-vermieter-darueber-wissen-sollten>
[254]: <https://www.whk-controlling.de/buchhaltung/gobd>
[255]: <https://www.haufe.de/id/beitrag/verwaltungsunterlagen-aufbewahrung-einsicht-und-herausgabe-22-aufbewahrungsfristen-HI13045087.html>
[256]: <https://casavi.com/en/?p=32>
[257]: <https://vdiv.de/aktuelles/urteile/details/einladung-an-die-veraltete-e-mail-adresse>
[258]: <https://www.ergo.de/de/rechtsportal/mietrecht/mietnebenkosten/nebenkostenabrechnung-frist>
[259]: <https://www.berliner-mieterverein.de/recht/bgh/einwurf-einschreiben.htm>
[260]: <https://immoware24.de/wp-content/uploads/2025/01/21_Postausgang.pdf>
[261]: <https://www.deutschepost.de/de/e/epost/geschaeftskunden/partner/business-api/softwareloesungen.html>
[262]: <https://skill-sprinters.de/blog/branchen/ki-immobilienverwaltung-hausverwaltung/>
[263]: <https://www.drweb.de/betreibercockpit/>
[264]: <https://www.connect-professional.de/filedownload/documents/900635/aareon-hausverwaltung-plus-2026-tabelle-mit-punktverteilung.pdf>
[265]: <https://www.homeandsmart.de/casavi-898578>
[266]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/mareon/Final_Leistungsbeschreibung_Mareon_f%C3%BCr_Wohnungsunternehmen_02.2026.pdf>
[267]: <https://www.lto.de/recht/nachrichten/n/bgh-vzr725-weg-beschluesse-erhaltungsmassnahmen-vergleichsangebote>
[268]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/aareon-rechnungsportal/Leistungsbeschreibung%20Aareon%20Rechnungsportal_gesamt_202604.pdf>
[269]: <https://www.ihk.de/duesseldorf/recht-und-steuern/die-e-rechnung-kommt--6182206>
[270]: <https://www.plentific.com/de-de/ressourcen/einblicke/plentific-und-facilioo-gehen-strategische-partnerschaft-ein>
[271]: <https://www.plentific.com/de-de/verwaltung/rahmenvertraege>
[272]: <https://www.pfitconsult.de/wartungsplaner/>
[273]: <https://www.aareon.de/sixcms/media.php/23/Aareon-Wartungsvertra%CC%88ge-Vortrag-Rainer-Wendt.pdf>
[274]: <https://www.aareon.de/sixcms/media.php/23/Mobile%20Verkehrssicherung.pdf>
[275]: <https://a.storyblok.com/f/233758/x/9213ef488a/verkehrssicherheit-x-plentific-2023.pdf>
[276]: <https://www.bundesgesundheitsministerium.de/service/begriffe-von-a-z/t/trinkwasser/trinkwasserverordnung-und-legionellen.html>
[277]: <https://www.bielefeld.de/sites/default/files/datei/2024/Legionellen-Anzeige-und-UntersuchungspflichtenTVO.pdf>
[278]: <https://www.tuvsud.com/de-de/indust-re/betriebssicherheitsverordnung-info/betriebssicherheitsverordnung-aufzug>
[279]: <https://haufe.de/id/beitrag/verkehrssicherung-im-wohnungseigentum-wemog-52-aufzuege-HI10480867.html>
[280]: <https://www.ista.com/de/infocenter/faq-detail/faq/wie-oft-muss-ich-den-rauchwarnmelder-pruefen>
[281]: <https://www.din.de/resource/blob/313466/b458eef95a82b14de1191f2392143e55/20181116-pi-rauchwarnmelder-data.pdf>
[282]: <https://produkte.aareon.de/sixcms/media.php/23/Infoblatt_Mobile_Verkehrssicherung.pdf>
[283]: <https://produkte.aareon.de/sixcms/media.php/23/Referenzkundenbericht_Mobile_Verkehrssicherung.pdf>
[284]: <https://vdiv.de/publikationen/magazine/detail/praxistest>
[285]: <https://apps.apple.com/de/app/immocheck-app/id1434956561>
[286]: <https://vdiv.de/publikationen/magazine/detail/remote-immobilienverwaltung-effizienz-plus-transparenz>
[287]: <https://www.sib.sachsen.de/download/CAD/Teil_3_CAD_FM_DokuRL_Technisches_Anlagenbuch.pdf>
[288]: <https://apps.apple.com/kw/app/mybuilding24/id1537826636>
[289]: <https://www.haufe.de/id/beitrag/10-privates-baurecht-5-unterschiedliche-maengelfristen-HI17043052.html>
[290]: <https://www.re-leased.com/software/top-property-management-platforms-for-maintenance-operations-2026>
[291]: <https://www.haufe.de/id/beitrag/erhaltungsplanung-zertverwv-HI15287291.html>
[292]: <https://bau.de/text/260311-wohnungseigentum-verwaltung-koeln-wartung>
[293]: <https://www.plentific.com/de-de/ressourcen/einblicke/aareon-yuneo-integration-wie-vernetzte-systeme-die-instandhaltung-in-der-wohnungswirtschaft-veraendern/>
[294]: <https://vdiv.de/publikationen/magazine/detail/10-tipps-zur-beantragung-von-foerdermitteln-fuer-wohnungseigentuemergemeinschaften>
[295]: <https://www.haufe.de/id/beitrag/foerdermitteleinsatz-beantragung-von-foerdermitteln-zertverwv-HI15287295.html>
[296]: <https://www.softguide.de/funktion/schadensmanagement>
[297]: <https://www.konii.de/news/effiziente-schadenregulierung-setzt-beim-erp-system-an/>
[298]: <https://www.vodafone.de/immobilienwirtschaft/magazin/blog/digitale-schliessanlage.html>
[299]: <https://www.baulinks.de/webplugin/2022/0939.php4>
[300]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/W15%20-%20GModG%20%E2%80%93%20Geb%C3%A4udemodernisierungsgesetz%20-%20Energieausweis.pdf>
[301]: <https://www.hausundgrund.de/sites/default/files/secure_downloads/W16%20-%20GModG%20%E2%80%93%20Geb%C3%A4udemodernisierungsgesetz%20-%20Pflichtangaben%20in%20Immobilienanzeigen.pdf>
[302]: <https://www.gesetze-im-internet.de/heizkostenv/__5.html>
[303]: <https://www.roedl.com/insights/heizkostenverteiler-austausch-frist-2026/>
[304]: <https://www.buzer.de/60b_GModG.htm>
[305]: <https://www.gesetze-im-internet.de/schfhwg/__14.html>
[306]: <https://www.ista.com/de/gewerbe-industrie/dienstleistungen-und-produkte/esg-manager>
[307]: <https://www.vermieter-ratgeber.de/sites/default/files/public/data-fachartikel/IVV_2024_10__KlimaPfadfinder_-erleichtert-den-Weg-zur-CO_-Neutralitaet_34-34.pdf>
[308]: <https://www.baulinks.de/webplugin/2023/1134.php4>
[309]: <https://www.telekom.com/de/medien/medieninformationen/detail/smart-building-bei-stadtsiedlung-heilbronn-1089992>
[310]: <https://vdiv.de/publikationen/magazine/detail/viel-ungenutztes-potenzial-weg-buchhaltung-rechnungserfassung-und-zahlungsverkehr-sind-praedestiniert-fuer-die-digitalisierung-und-automatisierung>
[311]: <https://en.impower.de/blog/haas-rechnungsverarbeitung>
[312]: <https://www.immobilienscout24.de/wissen/ki-wissen/mieterkommunikation-ki.html>
[313]: <https://www.konii.de/news/ki-gezielt-einsetzen-damit-prozesse-einfacher-werden/>
[314]: <https://vdiv.de/publikationen/magazine/detail/ki-anruf-service>
[315]: <https://www.fonio.ai/de/ki-telefonassistenten/ki-telefonassistent-hausverwaltungen>
[316]: <https://www.appfolio.com/newsroom/appfolio-ai-agents>
[317]: <https://www.yardi.com/?p=372456>
[318]: <https://www.haufe.de/immobilien/wirtschaft-politik/ki-kompetenz-neue-pflichten-fuer-die-immobilienbranche_84342_642524.html>
[319]: <https://www.ihk.de/ihklw/produkte/beratung-und-service/ecommerce-und-internet/digital-omnibus-verordnung-zur-ki-tritt-in-kraft-7142858>
[320]: <https://immogenio-landingpage.pages.dev/blog/posts/allgemein/multi-factor-authentication-totp-2fa-hausverwaltung.pdf>
[321]: <https://www.microsoft.com/de-de/security/business/identity-access/microsoft-entra-single-sign-on>
[322]: <https://trusted.de/haussoft>
[323]: <https://www.ninjaone.com/de/blog/on-premise-vs-cloud/>
[324]: <https://www.wko.at/datenschutz/eu-dsgvo-pflichten-auftragsverarbeiter>
[325]: <https://www.hausundgrund.de/verein/muensterdorf/blog/was-ist-ein-auftragsverarbeitungsvertrag>
[326]: <https://www.haufe.de/id/beitrag/datenschutz-bei-der-vermietung-und-bestandsverwaltung-123-loeschung-der-interessentendaten-HI11548958.html>
[327]: <https://vdiv.de/publikationen/magazine/detail/weniger-ist-mehr>
[328]: <https://www.rentvine.com/blog/property-management-software-guide>
[329]: <https://www.drweb.de/buchhaltungssoftware-fuer-immobilienverwaltung-vergleich/>
[330]: <https://www.getapp.com/real-estate-property-software/property-management/f/audit-trail/>
[331]: <https://www.ihk.de/blueprint/servlet/resource/blob/6745706/ed790a1120b65241eac81bc441ca4271/handout-webinar-vom-19-09-2025-data.pdf>
[332]: <https://help.lexware.de/de-form/articles/548239-wie-pruft-der-betriebsprufer>
[333]: <https://datenbank.nwb.de/start/showuniqueid/?uniqueid=96822_147>
[334]: <https://www.ihk-muenchen.de/ihk/documents/Recht-Steuern/Steuerrecht/Einkommensteuer/IHK_Merkblatt_Steuerprüfungen_102025.pdf>
[335]: <https://www.softguide.de/software/immobilienmakler-maklersoftware/artikel/maklersoftware-im-vergleich-cloud-on-premises-oder-hybride-loesung>
[336]: <https://www.enloc.de/entab>
[337]: <https://trusted.de/hausverwaltungssoftware>
[338]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Stammdatenimport.pdf>
[339]: <https://en.impower.de/erp-wechsel-leicht-gemacht>
[340]: <https://www.bundesnetzagentur.de/DE/Fachthemen/Digitales/DataAct/Hintergrund/3-Anbieter/artikel.html>
[341]: <https://www.it-recht-kanzlei.de/saas-anbieterwechsel-vertragspflichten-wechselentgelte-ab-2027.html>
[342]: <https://vdiv.de/publikationen/magazine/detail/wenn-die-verwaltung-wechselt>
[343]: <https://www.haufe.de/id/beitrag/verwaltungsunterlagen-aufbewahrung-einsicht-und-herausgabe-41-grundsaetze-HI13046659.html>
[344]: <https://www.immoware24.de/wp-content/uploads/2025/01/7_Liegenschaften.pdf>
[345]: <https://www.ista.com/developer-portal/>
[346]: <https://www.crem-solutions.de/wp-content/uploads/2022/08/iX-Haus-Heizkosten-plus.pdf>
[347]: <https://vdiv.de/partneruebersicht/impower>
[348]: <https://www.immowelt.de/ratgeber/mieten/mietrechtsreform-2026/moeblierungszuschlag>
[349]: <https://www.immobilienscout24.de/wissen/vermieten/mietvertrag-moeblierte-wohnung.html>
[350]: <https://www.captain.legal/de/blog/moeblierungszuschlag-moebliertes-wg-zimmer/>
[351]: <https://www.miet-check.de/Mietblog/2026/10/03/wg-vermieten-mietvertrag-vermieter/>
[352]: <https://www.test.de/Wohngemeinschaften-Das-Wichtigste-fuers-WG-Leben-5915288-0/>
[353]: <https://www.immobilienscout24.de/wissen/vermieten/wg-vermieten.html>
[354]: <https://uploads-ssl.webflow.com/5d684580a5bd60fd32b954e5/62fde440a5e413e84e1f088c_FW_Datenblatt_de.pdf>
[355]: <https://www.immowelt.de/ratgeber/mieten/mietrechtsreform-2026/aenderungen-fuer-vermieter>
[356]: <https://dejure.org/gesetze/BGB/575.html>
[357]: <https://www.softguide.de/ausschreibungen/fachhochschule-sucht-software-zur-verwaltung-von-unterkuenften>
[358]: <https://www.getapp.de/software/2057270/livinsoft>
[359]: <https://www.smoobu.com/de/channelmanager>
[360]: <https://www.lodgify.com/de/vergleiche/channel-manager-software/>
[361]: <https://hackceleration.com/de/labs/vergleich/ferienhaus-software>
[362]: <https://bundesnetzagentur.de/DE/Fachthemen/Digitales/Kurzzeitvermietung/start.html>
[363]: <https://eur-lex.europa.eu/eli/reg/2024/1028/oj/deu>
[364]: <https://www.gesetze-im-internet.de/wobindg/BJNR009540965.html>
[365]: <https://stadt.muenchen.de/service/info/stadtsanierung/1073731/>
[366]: <https://www.gesetze-im-internet.de/bvo_2/BJNR017190957.html>
[367]: <https://www.gesetze-im-internet.de/wobindg/__8a.html>
[368]: <https://www.crem-solutions.de/wp-content/uploads/2022/02/Mitgliederverwaltung.pdf>
[369]: <https://www.aareon.de/hubfs/AA-DE-Factsheets/aareon.ai-aava-mitgliederwesen-factsheet-08.26.pdf>
[370]: <https://ovi.at/recht/miete/mietzins-und-betriebskosten>
[371]: <https://www.ris.bka.gv.at/eli/bgbl/1981/520/P21/NOR40008322>
[372]: <https://law.ch/lawinfo/mietzinserhoehung/begruendungspflicht/>
[373]: <https://www.beobachter.ch/wohnen/miete/ein-fehlendes-detail-macht-die-anfangsmiete-ungultig-866665>
[374]: <https://vdiv.de/presse/details/erp-software-wie-zufrieden-und-wechselwillig-sind-immobilienverwaltungen-vdiv-verwalter-monitor>
[375]: <https://vdiv.de/publikationen/magazine/detail/der-erp-markt-im-wandel>
[376]: <https://trusted.de/immoware24>
[377]: <https://vdiv.de/publikationen/magazine/detail/schritt-fuer-schritt-zur-neuen-software>
[378]: <https://vdiv.de/publikationen/magazine/detail/vdiv-verwaler-monitor>
[379]: <https://www.softwareabc24.de/hausverwaltung-software/preise-uebersicht>
[380]: <https://www.softwareabc24.de/vermieter-software/preise-uebersicht>
[381]: <https://omr.com/de/reviews/product/immocloud>
[382]: <https://www.drweb.de/crm-hausverwaltungen-hubspot/>
[383]: <https://mieterbund.de/aktuelles/meldungen/bundestag-beschliesst-reformpaket-fuer-mehr-mieterschutz/>
[384]: <https://www.gleisslutz.com/de/know-how/ueberblick-ueber-das-neue-gebaeudemodernisierungsgesetz>
[385]: <https://www.haufe.de/id/beitrag/synopse-geg-gmodg-71-bis-73-weggefallen-HI17231640.html>
[386]: <https://vdiv.de/news-details/energieausweise-ab-2027-digital-und-deutlich-umfangreicher>
[387]: <https://www.gmodg.bund.de/GModG/DE/ErgaenzendeRegelungen/Mieterschutz/Mieterschutz.html>
[388]: <https://www.haufe.de/immobilien/wirtschaft-politik/co2-preis-inwiefern-muessen-sich-vermieter-beteiligen_84342_525922.html>
[389]: <https://www.gesetze-im-internet.de/tkg_2021/__72.html>
[390]: <https://www.bundestag.de/presse/hib/kurzmeldungen-1210950>
[391]: <https://www.gesetze-im-internet.de/bgb/__551.html>
[392]: <https://bmgev.de/mietrecht/tipps/kaution>
[393]: <https://www.gesetze-im-internet.de/bgb/__557a.html>
[394]: <https://www.bundestag.de/dokumente/textarchiv/2025/kw26-pa-recht-mietpreisbremse-1086914>
[395]: <https://www.haufe.de/immobilien/wirtschaft-politik/gesetzentwurf-mietpreisbremse-wird-nachgebessert_84342_472902.html>
[396]: <https://www.haufe.de/id/beitrag/kuendigung-form-und-inhalt-HI625682.html>
[397]: <https://www.buzer.de/556_BGB.htm>
[398]: <https://www.gesetze-im-internet.de/heizkostenv/__12.html>
[399]: <https://www.berliner-mieterverein.de/recht/infoblaetter/info-186-die-kuerzungsrechte-bei-der-heizkostenabrechnung/>
[400]: <https://www.haufe.de/id/beitrag/co2-kostenaufteilung-22-nichtwohngebaeude-HI16461325.html>
[401]: <https://vdiv.de/aktuelles/urteile/details/gewerbemietvertrag-umlage-saemtlicher-betriebskosten-im-sinne-der-betriebskostenverordnung>
[402]: <https://www.haufe.de/immobilien/verwaltung/betriebskostenabrechnung-bei-gewerberaum_258_82528.html>
[403]: <https://www.haufe.de/immobilien/verwaltung/bgh-erwerber-haftet-fuer-abrechnungsspitze_258_82384.html>
[404]: <https://lexetius.com/WEG/23>
[405]: <https://www.etl.de/e-rechnung/pflicht-und-ausnahmen/>
[406]: <https://www.gesetze-im-internet.de/ao_1977/__147.html>
[407]: <https://www.steuerschroeder.de/haushaltsnahe-Dienstleistungen.html>
[408]: <https://www.steuertipps.de/steuern-finanzen-news/steuererklaerung-finanzamt/als-mieter-haushaltsnahe-dienstleistungen-absetzen>
[409]: <https://www.iww.de/gstb/musterfaelle/der-praktische-fall-flaechenbezogener-verzicht-auf-die-steuerfreiheit-rettet-den-vorsteuerabzug-anteilig-f110009>
[410]: <https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2023_6820>
[411]: <https://www.commerzbank.de/service/umstellung-von-mt-formaten-auf-camt-formate-in-ebics/>
[412]: <https://gocardless.com/de/handbuch/artikel/wann-wird-ein-sepa-mandat-ungueltig>
[413]: <https://www.ihk.de/schwerin/recht/datenschutz-und-digitalisierung/melde-und-benachrichtigungspflichten-4014306>
[414]: <https://www.ihk.de/koeln/hauptnavigation/recht-steuern/barrierefreiheit-von-dienstleistungen-und-produkten-5921172>
[415]: <https://www.ihk.de/bremen-bremerhaven/branchen/handel/bfsg-pflichten-unternehmen-barrierefreiheit-6497340>
[416]: <https://www.heuking.de/de/news-events/newsletter-fachbeitraege/artikel/ki-omnibus-2026-trilog-einigung-zur-aenderung-des-ai-act-bringt-laengere-fristen-und-weniger-buerokratie.html>
[417]: <https://www.gesetze-im-internet.de/trinkwv_2023/__51.html>
[418]: <https://www.berliner-mieterverein.de/?p=45962>
[419]: <https://www.co2online.de/modernisieren-und-bauen/kaminofen/feuerstaettenschau/>
[420]: <https://www.ohne-makler.net/magazin/e-check-pflicht/>
[421]: <https://www.ista.com/de/blog/vermieten-verwalten/feuerloescher-im-mehrfamilienhaus-pflicht-oder-empfehlung/>
[422]: <https://www.ki-syndikat.de/tools/immocloud/>
[423]: <https://www.buhl.de/produkte/wiso-vermieter>
[424]: <https://www.softguide.de/programm/hellohousing>
[425]: <https://www.softwareabc24.de/vermieter-software/wohnify>
[426]: <https://www.softwareabc24.de/hausverwaltung-software/scalara>
[427]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/powerhaus/final_073_Leistungsbeschreibung_PowerHaus_202605.pdf>
[428]: <https://www.domus-software.de/wordpress/wp-content/uploads/2026/03/DOMUS_Produktbroschuere-2026.pdf>
[429]: <https://www.konii.de/news/aareon-next-2026-ki-wird-zum-digitalen-teamplayer-in-der-immobilienverwaltung/>
[430]: <https://www.aareon.de/hubfs/Aareon%20-%20Documentencenter/karthago/final_073_Leistungsbeschreibung_KARTHAGO_202605.pdf>
[431]: <https://www.capterra.com.de/software/1038633/win-casa>
[432]: <https://www.ki-syndikat.de/tools/gfad/>
[433]: <https://a.storyblok.com/f/291603014912326/x/60553c725d/casavi-pressemitteilung-rebranding-2026.pdf>
[434]: <https://www.capterra.com/p/189358/hausify/>
[435]: <https://www.docusign.com/de-de/blog/kundenspotlight-docusign-und-immomio>
[436]: <https://omr.com/de/reviews/product/wegportal24/alternatives>
[437]: <https://www.buildium.com/blog/buildium-vs-appfolio>
[438]: <https://dupple.com/learn/best-property-management-software>
[439]: <https://www.capterra.com/p/133029/tenantcloud/>
[440]: <https://hackceleration.com/de/labs/vergleich/weg-verwalter-software>
[441]: <https://www.capterra.com.de/software/1031163/hellohousing>
[442]: <https://trusted.de/domus>
[443]: <https://trusted.de/beste-immobilienverwaltung-software>
[444]: <https://trusted.de/objego-bewertung>
[445]: <https://erfahrungenscout.de/dienstleistungen/vermietet-bewertungen>
[446]: <https://www.bitkom.org/index%2Ephp/Presse/Presseinformation/Jeder-Fuenfte-fragt-bei-der-Nebenkostenabrechnung-die-KI>
[447]: <https://vdiv.de/news-details/branchenbarometer-2026-digitalisierung-steigt-auf-der-prioritaetenliste>
[448]: <https://vdiv.de/presse/details/vdiv-branchenbarometer-2026-immobilienverwaltungen-zunehmend-ueberlastet-trennung-von-unrentablen-eigentuemergemeinschaften-unvermeidlich>
[449]: <https://www.beck-aktuell.de/heute-im-recht/rechtsprechung/bag-2AZR18425-arbeitsrecht-kuendigungsschutzklage-einwurf-einschreiben-zustellung-anscheinsbeweis-2026-07-10>
[450]: <https://jura-online.de/blog/2026/08/06/ist-das-einwurf-einschreiben-tot-das-bag-verneint-den-anscheinsbeweis-fuer-den-zugang/>
