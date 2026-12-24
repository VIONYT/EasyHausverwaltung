# Fachbausteine und Dateiformate

Teil des Umsetzungsplans, Übersicht in [Plan.md](../Plan.md). Stand: 23.12.2026. Es ist noch nichts umgesetzt.

## Das Wichtigste

- Stufe 1 kommt mit fünf Fachpaketen aus: `lxml` 6.2.1, `mt-940` 5.1.3, `WeasyPrint` 70.0, `holidays` 0.111 und `django-import-export` 4.4.8, dazu die beiden kleinen Hilfspakete `python-stdnum` 2.2 und `pypdf` 7.4.2. Es gibt kein Java und keine zweite Laufzeitumgebung.
- Im Eigenbau entstehen in Stufe 1 der Leser für camt-Kontoauszüge, der Zahlungsabgleich, die logikfreien, vom Betreiber bearbeitbaren Vorlagen mit Platzhaltern wie `[Mieter]`, die selbst geschriebenen Mustertexte für Verträge, das Regelwerk mit Gültigkeitszeiträumen, die Verteil- und Rundungsfunktion, die Fristenfunktion, die Anlage-V-Auswertung, der Import des Kontenplans und die Übernahme der Messdienst-Abrechnung.
- Der Auftraggeber hat am 22.12.2026 entschieden: Die App liefert vollständige, selbst geschriebene Mustertexte mit, deutlich als ungeprüft gekennzeichnet. Der Nutzer kann mit seinem Steuerberater seinen eigenen Kontenplan und sein eigenes Buchungsschema verwenden. Vorerst wird keine Kanzlei und keine Steuerberatung beauftragt. Die App wird quelloffen unter einer Copyleft-Lizenz veröffentlicht.
- Am 23.12.2026 hat der Auftraggeber die Variante der Lizenz und die Ablage entschieden: Es gilt die AGPL in Version 3, nur diese Version (SPDX-Kennung `AGPL-3.0-only`), und Quelltext, Images und Releases liegen bei GitHub; veröffentlicht wird noch nichts. Die Online-Abfrage nach Regelwerk-Paketen ist ausgeschaltet und lässt sich einschalten; einen Online-Abruf der Indexwerte gibt es in Version 1.0 nicht, er kommt erst später und ist dann ausgeschaltet und einschaltbar.
- Die Bank ist in Stufe 1 nur über Dateien angebunden. E-Rechnungen werden in Stufe 1 nur unverändert archiviert; das Auslesen mit `factur-x` 7.10 ist das erste Paket von Stufe 2.
- Stufe 2 bringt außerdem `sepaxml` 2.7.0 für SEPA-Dateien, `fints` 5.0.1 für den direkten Bankzugang, einen eigenen DATEV-Schreiber und einen optionalen Java-Helfer.
- Zwei frühere Unsicherheiten sind am Paketinhalt geklärt: `fints` 5.0.1 und `hbci4j-core` 4.1.19 enthalten die Empfängerüberprüfung. Tests gegen echte Banken fehlen für beide. In `sepaxml` 2.7.0 steckt ein Fehler bei der Auftraggeber-Adresse, den der Plan umgeht.
- Die größten offenen Punkte sind fachlich: Die Mustertexte für Verträge sind nicht anwaltlich geprüft, und der Kontenplan-Vorschlag, das Buchungsschema und die Zuordnung zur Anlage V sind nicht steuerlich geprüft. Die Weitergabe einer Produkt-ID der Deutschen Kreditwirtschaft mit quelloffener Software ist unbelegt. Echte Testdateien von Banken, Messdiensten und DATEV fehlen, weil es noch keinen Pilotnutzer gibt; Bankformate gelten deshalb nur als gegen Beispieldateien geprüft.
- Die Angaben zu den Paketen stammen aus Paketmetadaten, Paketinhalten und Dokumentation. Es wurde nichts installiert, ausgeführt oder gemessen; Speicher- und Zeitangaben sind Schätzungen. Die Aussagen zu Vertragstexten, Kontenplan und Lizenz sind Recherchestand vom 22.12.2026 aus Websuche mit Gegenprüfung; nichts davon ist am Gesetzestext oder an Volltexten von Urteilen geprüft.

## Anforderungen und Lösungen im Überblick

Die Stufen sind die Ausbaustufen aus `Features.md`: Stufe 1 enthält die Kernfunktionen für alle Vermietergruppen, Stufe 2 die Erweiterungen für die Mietverwaltung. „Eigenbau“ bedeutet eigener Code ohne Fachbibliothek, in der Regel nur mit der Standardbibliothek von Python.

| Anforderung | Lösung | Stufe |
|---|---|---|
| Kontoauszug als camt.053 und camt.052 lesen | Eigenbau auf `lxml` 6.2.1 | 1 |
| Kontoauszug als MT940 lesen | `mt-940` 5.1.3 | 1 |
| Kontoauszug als CSV lesen | Eigenbau mit Importprofilen | 1, nur wenn die Beispieldateien es verlangen |
| Zahlungsabgleich | Eigenbau, regelbasiert | 1 |
| IBAN und Gläubiger-Identifikationsnummer prüfen | `python-stdnum` 2.2 | 1 |
| Mandats- und Zahlungsauftragsmodell | Eigenbau, nur Datenmodell | 2 |
| SEPA-Dateien pain.001 und pain.008 erzeugen | `sepaxml` 2.7.0 hinter eigenem Adaptermodul | 2 |
| Direkter Bankzugang über FinTS | `fints` 5.0.1 | 2 |
| Rückfall für FinTS, Rechnungsprüfung, später EBICS | optionaler Java-Helfer: `hbci4j-core` 4.1.19, KoSIT-Validator 1.6.x, Mustang 2.27.0, `ebics-java-client` 2.2.1 | 2, nur bei Bedarf |
| E-Rechnung unverändert archivieren | Eigenbau, Ablage im Dokumentenarchiv | 1 |
| E-Rechnung auslesen | `factur-x` 7.10 hinter eigenem Adaptermodul | 2, erstes Paket |
| E-Rechnung prüfen und ausstellen | KoSIT-Validator, Mustang, `factur-x`, `WeasyPrint` | 2 |
| PDF erzeugen | `WeasyPrint` 70.0 | 1 |
| Sammeldruck | `pypdf` 7.4.2 | 1 |
| Archivformat | PDF/A-2u; PDF/A-3 nur für ausgehende E-Rechnungen | 1; PDF/A-3 in 2 |
| Vorlagen mit Platzhaltern | Eigenbau, logikfrei; Platzhalter in eckigen Klammern wie `[Mieter]`; vom Betreiber als eigene Kopie bearbeitbar | 1 |
| Vertragstexte | selbst geschriebene Mustertexte mit dem Kennzeichen „ungeprüfter Mustertext“; vorerst kein Auftrag an eine Kanzlei | 1; anwaltliche Prüfung offen |
| DATEV-Buchungsstapel | Eigenbau mit dem Modul `csv` | 2; Journalfelder ab 1 |
| Kontenplan je Buchungskreis | eigener, kleiner Kontenplan-Vorschlag statt SKR 03 oder SKR 04; Import und Export als CSV im Eigenbau, mit dem Importlauf in M11 | 1; DATEV-Format „Kontenbeschriftungen“ in 2 |
| CSV-Import und -Export flacher Stammdaten | `django-import-export` 4.4.8 | 1 |
| Fachimporte und vollständiger Export | Eigenbau: Stufenimport und Exportkommando | 1 |
| Anlage-V-Auswertung | Eigenbau als Auswertung; Zuordnung an Forderungs- und Kostenart je Veranlagungsjahr, nie am Sachkonto, als Vorschlag mitgeliefert und vom Nutzer änderbar | 1 |
| Geld, Rundung, Verteilung | Eigenbau mit `decimal.Decimal` und `NUMERIC` | 1 |
| Stichtage, Fristen, Feiertage | Eigenbau; Feiertage aus `holidays` 0.111 | 1 |
| Verbraucherpreisindex | mitgelieferte Zeitreihe und manuelle Pflege | 1 |
| Regelwerk für Rechtsparameter | Eigenbau als Daten | 1 (Kern) |
| Heizkosten | Eigenbau: Übernahme der Messdienst-Abrechnung, danach einfache eigene Berechnung | 1; Datenaustausch mit Messdiensten in 2 |

## Kontoauszug-Import

Ein Kontoauszug kommt in Stufe 1 ausschließlich als Datei in die App, die der Betreiber im Online-Banking exportiert. camt ist das XML-Format für Kontoinformationen nach ISO 20022 (camt.053 ist der Tagesauszug, camt.052 der untertägige Umsatzbericht); MT940 ist das ältere Textformat aus dem SWIFT-Umfeld. Gebaut wird in dieser Reihenfolge: zuerst camt, dann MT940, CSV-Profile nur, wenn die gesammelten Beispieldateien es verlangen.

| Format | Lösung | Einordnung |
|---|---|---|
| camt.053 und camt.052, jeweils in den Versionen `.001.08` und `.001.02`, auch als ZIP-Sammeldatei | eigenes Lesemodul auf `lxml` 6.2.1 (BSD-3-Clause, 29.11.2026) [3] | Stufe 1, zuerst |
| MT940 | `mt-940` 5.1.3 (BSD-3-Clause, 28.10.2026, Status „Mature“) [4] | Stufe 1 |
| CSV | Importprofile mit dem Modul `csv` der Standardbibliothek: Spaltenzuordnung, Trennzeichen, Datums- und Dezimalformat, Kodierung. Das Profil wird gewählt, nicht geraten. | Stufe 1, nur bei Bedarf |

Alle Leser schreiben in dasselbe formatneutrale Auszugsmodell aus Auszug, Salden, Umsatz und Einzeltransaktion; später schreibt auch der direkte Bankzugang dorthin. Der XML-Parser wird gehärtet: Entity-Auflösung aus, kein Netzzugriff, keine DTD, `huge_tree` aus, feste Grenzen für Dateigröße und ZIP-Inhalt. Die Prüfung gegen das XML-Schema (XSD) erzeugt nur eine Warnung, weil Banken vom Standard abweichen. Jeder Import durchläuft diese Pflichtschritte:

1. Saldenkette: Der Anfangssaldo muss dem Endsaldo des Vorauszugs entsprechen; fehlende Auszüge werden gemeldet.
2. Dubletten: Erkennung über Konto und Bankreferenz (Feld `AcctSvcrRef`), ersatzweise über einen Hash des Inhalts.
3. Sammelbuchungen werden in Einzeltransaktionen aufgeteilt.
4. Rücklastschriften werden am Rückgabegrund und am Geschäftsvorfallcode erkannt.
5. Die Originaldatei geht unverändert ins Archiv, damit nach einer Parserkorrektur ein Neuimport möglich bleibt.

Begründung: Die Formatspezifikation der Deutschen Kreditwirtschaft (Anlage 3 des DFÜ-Abkommens) gilt seit 05.10.2025 in Version 3.9 [1]. Banken liefern camt in Version 08, Version 02 bleibt als Export verbreitet [2]. Gebraucht werden rund 30 Felder; das ist klein und an Dateien testbar, während die vorhandenen Python-Bibliotheken klein oder unfertig sind. Die Feldunterschiede zwischen Version 02 und 08 (zum Beispiel die Partei-Ebene `Pty` und der Status als Code) sind eigenes Wissen und nicht belegt. Eine frühere Aufwandsschätzung von 200 bis 300 Zeilen ist wegen camt.052, ZIP-Dateien und möglicher CSV-Profile zu niedrig.

MT940 läuft je Bank unterschiedlich aus: Die Commerzbank nennt November 2025 bis November 2027 [5], die apoBank hält es bis auf Weiteres vor. Privatvermieter erhalten aus dem Online-Banking häufig nur CSV oder MT940; ob Portale für Privatkunden camt anbieten, ist nicht belegt. Deshalb entscheidet der Vorab-Test „Kontoauszug-Korpus“ über die CSV-Profile. `mt-940` ist ohnehin eine Abhängigkeit von `fints`.

Einen Pilotnutzer gibt es noch nicht. Echte Kontoauszüge eines Betreibers stehen deshalb nicht zur Verfügung; der Korpus besteht aus öffentlich verfügbaren Beispieldateien und selbst erzeugten Testdateien. Im öffentlichen Repository liegen nur die selbst erzeugten Testdateien; die öffentlich verfügbaren Beispieldateien von Banken liegen außerhalb des Repositorys in einem lokalen Testverzeichnis. Die Bankformate gelten damit nur als gegen Beispieldateien geprüft, nicht gegen die Abweichungen einzelner Banken. Das steht als kurze Notiz in Klammern am Status der Funktion „Bankanbindung und Umsatzabruf“ in `Features.md`, wie sie dort bei jedem Status zulässig ist, und als Risiko in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md). Sobald ein Pilotnutzer benannt ist, wird der Test mit echten, anonymisierten Auszügen wiederholt.

| Verworfen | Grund |
|---|---|
| `pycamt` 1.1.1 | MIT, eine Datei, ein Betreuer, Versionsabdeckung nicht dokumentiert |
| `bankstatementparser` 0.0.37 | Versionsstand 0.0.x |
| `camt053` von S. Rousseau | laut eigener Roadmap nicht auf PyPI |
| camt-Parser in `fints` | generische Wörterbuch-Umsetzung; würde Stufe 1 an `fints` koppeln |
| `xsdata` 26.12 | erzeugt je Schemaversion sehr viel Bindungscode; erst bei Vollabdeckung sinnvoll |
| `fintech` 8.0.2 | proprietär |
| automatische CSV-Formaterkennung | fehleranfällig |
| nur camt ohne MT940 | schließt Nutzer aus, deren Bank kein camt exportiert |

## Zahlungsabgleich

Der Zahlungsabgleich ordnet importierte Umsätze den offenen Forderungen zu. Er wird ohne Bibliothek gebaut, regelbasiert und erklärbar, ohne maschinelles Lernen.

1. Der Import ist idempotent: Derselbe Umsatz wird auch bei wiederholtem Einlesen nur einmal angelegt.
2. IBAN, Name und Verwendungszweck werden normalisiert.
3. Kandidaten werden in fester Rangfolge gesucht: (a) eigene Referenzen, also End-to-End-ID und Mandatsreferenz eigener Lastschriften sowie Rücklastschriften über den Rückgabegrund; (b) Zahlungsreferenz mit Prüfziffer im Verwendungszweck, die auf Vertrag, Sollstellung und Mahnung gedruckt wird; (c) gelernte Zuordnung von Gegenkonto zu Vertrag; (d) Betrag gleich der offenen Sollstellung genau eines Vertrags im Buchungskreis des Bankkontos innerhalb eines Zeitfensters; (e) Namensähnlichkeit mit `difflib` aus der Standardbibliothek, nur als Vorschlag.
4. Automatisch gebucht wird nur bei genau einem Kandidaten aus (a), aus (b) oder aus (c) zusammen mit (d). Alles andere ist ein Vorschlag zur Bestätigung; nach dem Namen allein wird nie gebucht.
5. Die Zahlung wird in einstellbarer Reihenfolge auf offene Posten verrechnet: zuerst nach der Tilgungsbestimmung des Zahlers, sonst nach der gesetzlichen Reihenfolge.
6. Bestätigt der Nutzer eine Zuordnung, entsteht eine Regel aus Gegenkonto, optionalem Textmuster und Ziel (ein Vertrag oder eine Aufteilung auf mehrere Verträge für abweichende Zahler) mit Trefferzähler und Ende bei Vertragsende. Widersprüchliche Regeln führen zur Rückfrage.
7. Jede Zuordnung speichert die auslösende Regel, ist stornierbar und steht in der Änderungshistorie.

Die Sollstellung ist die regelmäßig erzeugte Forderung aus dem Mietvertrag, der Buchungskreis die getrennt geführte Buchhaltung eines Eigentümers oder Objekts. Die IBAN liegt feldverschlüsselt vor. Gesucht wird über einen Blindindex, also einen mit geheimem Schlüssel berechneten Prüfwert (HMAC), der Gleichheit erkennen lässt, ohne den Klartext zu speichern; Einzelheiten stehen in [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md). Begründung: Bei wenigen hundert Buchungen im Monat zählt Nachvollziehbarkeit mehr als Trefferquote. Verworfen wurden maschinelles Lernen und Fuzzy-Bibliotheken wie `rapidfuzz` (C-Erweiterung ohne Bedarf), die automatische Buchung nach Name oder Betrag allein und die Suche über eine Klartext-IBAN.

## SEPA

SEPA-Dateien sind die XML-Aufträge an die Bank nach ISO 20022: pain.001 für Überweisungen, pain.008 für Lastschriften. Erzeugt werden sie erst in Stufe 2, weil `Features.md` Lastschrift und Zahlungsläufe dort führt. Erst in Stufe 2 wird das Mandats- und Zahlungsauftragsmodell angelegt, weil Dokument 01 das Mandat als bewusst nicht gebaut führt und kein Meilenstein der Stufe 1 es enthält; Stufe 1 hält nur Mandatsreferenz und Ende-zu-Ende-Kennung am Kontoumsatz. Vorgesehen sind dann: Mandatsreferenz, Unterschriftsdatum, Lastschriftart (CORE oder B2B), Sequenztyp (Angabe, ob die Lastschrift einmalig oder wiederkehrend ist) und Gläubiger-Identifikationsnummer. IBAN und Gläubiger-Identifikationsnummer prüft `python-stdnum` 2.2.

Für die Dateien wird `sepaxml` 2.7.0 (MIT, 02.09.2025) [6] in den Formatständen pain.001.001.09 und pain.008.001.08 verwendet, gekapselt in einem eigenen Adaptermodul mit diesen Regeln:

| Regel im Adaptermodul | Grund |
|---|---|
| `clean=False` setzen und Zeichen selbst bereinigen | `sepaxml` schreibt Namen sonst mit `text-unidecode` um. Das stört die Empfängerüberprüfung, die den Namen vergleicht. |
| Innerhalb des Europäischen Wirtschaftsraums keine Postadresse senden, sonst nur strukturiert (Straße, Hausnummer, Postleitzahl, Ort, Land) | Die Regel umgeht den Adressfehler in 2.7.0. Völlig unstrukturierte Adressen nehmen Banken seit November 2026 nicht mehr an [7]. |
| Zusätzliche Prüfung gegen die Schemata `pain.001.001.09_GBIC_5` und `pain.008.001.08_GBIC_5` in der automatischen Prüfung | Dem Paket liegen nur die allgemeinen ISO-Schemata bei, nicht die Varianten der Deutschen Kreditwirtschaft. Deren Schemadateien kommen nicht ins Repository, bis die Weitergabe geklärt ist; die Prüfung liest sie aus einem Verzeichnis außerhalb des Repositorys. |
| Beträge als ganze Cent übergeben | An der Schnittstelle entstehen keine Gleitkommawerte. |
| Ausführungstag nur an Bankarbeitstagen | Bankarbeitstage führt die Fristenfunktion getrennt von Werktagen. |

Am Paketinhalt nachgesehen: Es liegen die Schemata pain.001.001.03, .09, .10 und .11 sowie pain.008.001.02, .08, .09 und .10 bei. Strukturierte Adressen werden über ein Wörterbuch `address` unterstützt (`AdrTp`, `Dept`, `SubDept`, `StrtNm`, `BldgNb`, `PstCd`, `TwnNm`, `CtrySubDvsn`, `Ctry`, dazu `lines` als `AdrLine`). `fints` 5 verlangt `sepaxml~=2.7`, beide Pakete teilen also einen Stand. Der Fehler in 2.7.0 liegt in `transfer.py`, Zeilen 120 bis 129: Die Auftraggeber-Adresse wird nur geschrieben, wenn die einzelne Zahlung eine Adresse hat; die freien Adresszeilen werden aus der obersten Konfigurationsebene statt aus dem Eintrag `address` gelesen; hat die Zahlung eine Adresse, der Auftraggeber aber keine, bricht die Erzeugung mit einem `KeyError` ab.

Verworfen wurden der Eigenbau mit `lxml` (bleibt Rückfall, falls `sepaxml` nicht weiter gepflegt wird: die letzte Version ist 15 Monate alt, die MIT-Lizenz erlaubt die Übernahme in den eigenen Code), `fintech` (proprietär) und das Altformat pain.001.001.03 (läuft aus).

## Direkter Bankzugang und Produktregistrierung

FinTS ist das Online-Banking-Protokoll der deutschen Banken (früher HBCI). Der direkte Zugang kommt erst in Stufe 2, weil Registrierung, TAN-Dialoge, Empfängerüberprüfung und Banktests in Stufe 1 keinen Mehrwert gegenüber dem Dateiweg bringen. Der Dateiweg bleibt dauerhaft als Rückfall bestehen.

| Punkt | Festlegung |
|---|---|
| Bibliothek | `fints` 5.0.1 (Projekt python-fints) vom 09.10.2026, LGPL-3.0-or-later, Python ab 3.11; 5.0.0 erschien am 06.01.2026 [8] |
| Einbindung | nur im Dienst `worker` importiert |
| Umsatzabruf | als camt-XML über `get_transactions_xml` (Geschäftsvorfall `HKCAZ`); das Ergebnis läuft durch denselben camt-Leser wie der Dateiimport |
| Weitere Funktionen | Salden, Überweisung und Lastschrift mit TAN, einschließlich Freigabe in der Banking-App (Decoupled-Verfahren) und Empfängerüberprüfung |
| Dialogzustand | zwischen zwei Anfragen (TAN oder Empfängerüberprüfung offen) verschlüsselt und kurzlebig gespeichert |
| PIN | in der Voreinstellung nicht gespeichert |

Die Empfängerüberprüfung (Verification of Payee, kurz VoP) ist der Abgleich von Empfängername und IBAN vor einer Überweisung. Im Paket 5.0.1 sind dafür die Segmente `HKVPP1` und `HKVPA1`, die Klasse `NeedVOPResponse`, die Methode `approve_vop_response` und die Auswertung der Ergebniscodes `RVMC`, `RVNM`, `RVNA` und `RCVC` enthalten. Lücken laut Paketbeschreibung und Dokumentation: Die Bibliothek wird mit begrenzter Kapazität gepflegt, unterstützt nur FinTS 3.0 mit PIN und TAN und Zahlungen nur mit bestimmten TAN-Verfahren. Die Liste getesteter Banken nennt für die Reihe 3.x nur Postbank und BBBank [10]; die Empfängerüberprüfung wurde laut Pull Request nur mit Einzelzahlungen bei comdirect getestet [9]. Verworfen wurden Dienstleister, die Kontodaten über die Schnittstellen der Zahlungsdiensterichtlinie PSD2 abrufen: Die Kontodaten lägen bei Dritten, es entstehen Kosten, und das Lizenzmodell widerspricht der Datenschutzvorgabe.

Jedes FinTS-Produkt muss seit 14.09.2019 bei der Deutschen Kreditwirtschaft registriert sein; die Produkt-ID wird bei jeder Dialoginitialisierung übermittelt. Geplant ist dieser Ablauf:

1. Das Projekt registriert das Produkt einmal als Hersteller mit dem kostenlosen PDF-Formular (Produktname, Version, Hersteller) und stößt das früh an. Wer als Hersteller auftritt, ist noch offen.
2. Vor der Auslieferung fragt es schriftlich an, ob die ID in öffentlich einsehbarem Quelltext oder Image stehen darf. Die Anfrage bleibt nötig, auch nachdem die Lizenz entschieden ist.
3. Die ID steht nicht im öffentlichen Repository bei GitHub. Sie ist eine Einstellung je Installation, die der Betreiber überschreiben kann.
4. Ob offizielle Images die Einstellung vorbelegt mitbringen, wird erst nach der schriftlichen Antwort festgelegt, weil auch ein in der Registry von GitHub veröffentlichtes Image öffentlich einsehbar ist. Die ID wird dann beim Bau offizieller Images eingesetzt und nicht aus dem Repository gelesen.
5. Rückfall: Jeder Betreiber registriert selbst; eine Anleitung liegt bei.

Die Zuteilung dauert laut Dokumentation von python-fints bis zu zwei Wochen, laut dem Projekt php-fints null bis über acht Wochen. python-fints liefert seit Version 4 auf Wunsch der Deutschen Kreditwirtschaft keine eigene ID mehr mit, weil eine Bibliothek kein Produkt ist [11]. Quelloffene Produkte sind registriert, zum Beispiel KMyMoney. Bedingungen zur Weitergabe der ID wurden nicht gefunden; dieser Teil des Plans ist deshalb unsicher. Seit der Entscheidung vom 22.12.2026 steht fest, dass die App quelloffen unter einer Copyleft-Lizenz erscheint; seit dem 23.12.2026 stehen auch die Variante (`AGPL-3.0-only`) und die Ablage fest (Repository und Registry bei GitHub, noch nicht öffentlich). Die Frage der Weitergabe stellt sich damit in jedem Fall; nach dem Recherchestand vom 22.12.2026 fehlt dazu eine verbindliche Aussage der Deutschen Kreditwirtschaft. Verworfen wurden die Ablage der ID im öffentlichen Repository, die Verwendung einer fremden Produkt-ID oder der Kennung einer Bibliothek und die reine Betreiber-Registrierung von Anfang an (Hürde für wenig versierte Betreiber).

## Java-Helfer

Stufe 1 enthält kein Java. Der Kern bekommt zwei schmale Schnittstellen, an die später ein Java-Programm andocken kann: den Bankkanal (Datei, FinTS, später EBICS) und den Rechnungsprüfer. EBICS ist das Bankprotokoll für Firmenkunden, das eine gesonderte Vereinbarung mit der Bank voraussetzt.

| Punkt | Festlegung |
|---|---|
| Form | kurzlebiger Kindprozess des Dienstes `worker`; keine dauerhaft laufende Java-Laufzeit, kein zusätzlicher Container |
| Kommunikation | JSON-Zeilen über Standardeingabe und Standardausgabe, kein Netzwerk-Port |
| Geheimnisse | nie über Argumente oder Umgebungsvariablen |
| Speicher | eigenes Speicherlimit |
| Auslieferung | optionale Variante des Container-Images (eigener Image-Tag) |
| Lizenz | Der eigene Code des Helfers stünde unter Apache-2.0, und der Helfer bliebe ein getrenntes Programm (Recherchestand vom 22.12.2026, keine Rechtsauskunft). |
| Inhalt bei Bedarf | KoSIT-Validator 1.6.x, Mustang 2.27.0 (10.12.2026), `hbci4j-core` 4.1.19 (LGPL-2.1 laut Projekt; eine Paketquelle nennt zusätzlich GPL-2.0-only, vor einer Bündelung an der Lizenzdatei zu prüfen) als FinTS-Rückfall, `ebics-java-client` 2.2.1 (LGPL-2.1, 19.10.2026) |

`hbci4j-core` 4.1.19 liegt seit 21.12.2026 auf Maven Central; im Archiv finden sich die Klassen `GVVoP`, `GVVoPAuth`, `GVVoPOptOut`, `GVRVoP` und `VoPParameter` [12]. Die Empfängerüberprüfung ist damit im Code vorhanden, Banktests sind nicht belegt. EBICS wird in Stufe 1 und 2 nicht eingebaut: Professionelle Verwalter nutzen zunächst ihre Banksoftware für den Transport und tauschen Dateien aus. Einen freien EBICS-Client für Python gibt es nicht; `fintech` 8.0.2 ist ohne Lizenz eingeschränkt und wird nicht gebündelt. Dass EBICS für Privatvermieter kaum relevant ist, ist eigenes Wissen. Verworfen wurden eine dauerhaft laufende Java-Laufzeit, ein Zusatz-Container mit Dateiaustausch, EBICS im Eigenbau in Python und `fintech` als feste Abhängigkeit.

## E-Rechnung

Eine E-Rechnung ist eine Rechnung in einem strukturierten Format nach der Norm EN 16931: entweder reines XML (XRechnung in den Schreibweisen UBL oder CII) oder ein PDF mit eingebettetem XML (ZUGFeRD, international Factur-X). Empfangen und im strukturierten Original aufbewahren müssen sie seit 01.01.2025 alle Unternehmer, auch Privatvermieter [14].

| Schritt | Umfang | Werkzeug | Stufe |
|---|---|---|---|
| Archivieren | Die Datei wird an der Eingangsrechnung angenommen und unverändert inhaltsadressiert abgelegt, bei ZUGFeRD das ganze PDF. Die Rechnungsdaten erfasst der Nutzer von Hand. | keine Bibliothek | 1 |
| Auslesen | Eingebettetes XML herauslösen, gegen das XML-Schema prüfen, Kernfelder lesen (Nummer, Datum, Aussteller, Beträge, Steueraufteilung, IBAN, Fälligkeit), Eingangsrechnung vorbelegen, einfache HTML-Ansicht | `factur-x` 7.10 (BSD, 19.11.2026) [13] hinter eigenem Adaptermodul | 2, erstes Paket |
| Prüfen | Geschäftsregeln; der Prüfbericht wird mit archiviert | KoSIT-Validator 1.6.x mit XRechnung-Konfiguration (Bundle 3.0.2) [15] und Mustang 2.27.0 für ZUGFeRD im Java-Helfer | 2 |
| Ausstellen | nur bei Umsatzsteueroption: CII-XML aus einem Wörterbuch mit EN-16931-Schlüsseln, PDF als PDF/A-3, Einbettung und Metadaten | `factur-x` und `WeasyPrint` | 2 |

Solange nur das Format und nicht die Geschäftsregeln geprüft sind, zeigt die Oberfläche genau das an: „Format geprüft, Geschäftsregeln nicht geprüft“. `factur-x` wird nur im Dienst `worker` importiert, und es wird nie die Adresse eines Saxon-Servers gesetzt, damit keine Verbindung nach außen entsteht: Seit Version 6.0 prüft das Paket Geschäftsregeln (Regelsprache Schematron) nur über einen solchen externen Server per HTTP. Die automatische Prüfung schickt jede ausgehende Beispielrechnung durch Mustang, den KoSIT-Validator und veraPDF.

Begründung und Lücken: `factur-x` liest seit 7.0 (29.09.2026) CII und UBL in ein Wörterbuch, bringt die Schemata mit (Stand Factur-X 1.0.9 laut Changelog) und erzeugt seit 5.0 selbst CII und UBL; eine Bibliothek genügt also für beide Richtungen. Sie zieht `lxml`, `pypdf`, `python-stdnum`, `iso4217` und `requests` nach. Die Änderungsrate ist sehr hoch (7.0 bis 7.10 zwischen 29.09. und 19.11.2026, Methoden in 7.1 umbenannt), und die Lesefunktion ist erst drei Monate alt. `drafthorse` 2025.2.0 (15.09.2025) enthält nur die Schemata Factur-X 1.0.07, das entspricht ZUGFeRD 2.3, und ist seit 15 Monaten ohne neue Version. Unsicher ist der genaue Stand der Prüfwerkzeuge: Die Quellen nennen für den KoSIT-Validator 1.6.2 und 1.6.3 und für die XRechnung-Konfiguration zwei Daten (31.01.2026 und 31.08.2026). XRechnung 4.0 ist zu beobachten.

Verworfen wurden ein eigener XPath-Leser für rund 25 Felder (bleibt Rückfall, falls die Schnittstelle von `factur-x` unruhig bleibt), `drafthorse` (liest keine PDFs), der KoSIT-Validator oder Mustang schon in Stufe 1 und Mustang als Erzeuger (Java im Pflichtpfad), Schematron über einen dauerhaft laufenden Saxon-Server sowie der völlige Verzicht auf E-Rechnungen in Stufe 1 (Aufbewahrungspflicht).

## PDF und Archivformat

| Punkt | Festlegung |
|---|---|
| Bibliothek | `WeasyPrint` 70.0 (BSD, 08.09.2026, Python ab 3.10, braucht die Systembibliothek Pango) [16]; nie älter als 69.0 |
| Einbindung | nur im Dienst `worker` |
| Lastbegrenzung | ein Dokument je Empfänger, nacheinander; der Prozess des Dienstes `worker` startet nach einer festen Zahl von Dokumenten neu |
| Nachladen | eigener URL-Abruf, der nur ein internes Verzeichnis (Logo, Schriften, Druck-CSS) erlaubt und `http`, `https` und `file` sperrt |
| Gestaltung | mitgelieferte, eingebettete Schriften nur unter OFL-1.1 oder Apache-2.0, unverändert und mit Lizenzdatei; Logo nur als geprüftes Rasterbild, kein SVG; kleines eigenes Druck-CSS ohne Framework |
| Sammeldruck | Einzel-PDFs mit `pypdf` 7.4.2 zusammenführen, nur als Arbeitskopie |
| Archivformat | PDF/A-2u für Verträge, Abrechnungen, Mahnungen und Briefe; PDF/A-3 nur für ausgehende E-Rechnungen |
| Ablage | jedes PDF einmal erzeugen, mit SHA-256 inhaltsadressiert ablegen, nie neu rendern |
| Metadaten je Dokument | Vorlagenversion, Version des Feldkatalogs, gewählte Varianten, Datenschnappschuss als JSON, Erzeugerversion |
| Weitere Regeln | Die unterschriebene Fassung (Scan) ist eine eigene Dokumentversion. Eingehende Dokumente bleiben im Original und werden nicht konvertiert. Das Prüfprogramm veraPDF läuft nur in der automatischen Prüfung. |

PDF/A ist die Normenreihe ISO 19005 für langzeitarchivierbare PDF-Dateien. Die Variante 2u (ISO 19005-2 mit Unicode-Zuordnung) macht Text durchsuchbar und entnehmbar und ist breit unterstützt; PDF/A-3 braucht nur, wer Dateien einbettet. Im Quelltext von `WeasyPrint` 70.0 stehen die Varianten PDF/A-1a, 1b, 2a, 2b, 2u, 3a, 3b, 3u, 4e, 4f und 4u sowie PDF/UA-1 und UA-2. HTML und CSS sind dieselbe Vorlagensprache wie in der Oberfläche. Vor Version 69.0 gelangten HTML-Attributwerte ungefiltert ins CSS, was eine Sicherheitslücke war [17]. Ein erneutes Rendern mit einer neueren Bibliothek ergäbe ein anderes Dokument; deshalb wird gespeichert statt neu erzeugt.

Der Speicherbedarf ist nicht gemessen. Ältere Berichte nennen rund 3 GB für 1.500 Seiten und 1,4 GB für 360 Seiten, weil das ganze Dokument im Speicher bleibt [18]; daraus folgt die Regel der kleinen Einzeldokumente. Für eine Abrechnung mit 10 bis 20 Seiten lautet die Schätzung 100 bis 300 MB Spitzenbedarf. Ob das zum geplanten Minimum von 2 GB RAM passt, klärt der Vorab-Test „PDF-Messung“.

Verworfen wurden Typst 0.15.1 (sparsamer und kann alle PDF/A-Varianten, aber zweite Vorlagensprache und Versionsstand 0.x; bleibt Rückfall, falls die Messung scheitert), ReportLab 5.2.0 (programmierte Layouts statt HTML-Vorlagen), Chromium-Lösungen (RAM-Bedarf, Imagegröße) und LibreOffice mit DOCX. Beim Archivformat verworfen: PDF/A-1b (alt, keine Transparenz), PDF/A-4 (PDF 2.0, Unterstützung bei Empfängern noch dünn), PDF/A-3 für alles und zusätzlich PDF/UA (erst mit Portal und Barrierefreiheit zu prüfen).

## Vorlagen mit sicheren Platzhaltern

Vorlagen für Verträge, Mahnungen, Abrechnungsanschreiben und Serienbriefe sind ein Eigenbau ohne jede Logik im Text. Nutzertexte werden nie an die Vorlagensprache von Django, an Jinja2 oder an `str.format` übergeben, weil diese Werkzeuge Ausdrücke auswerten und damit Angriffsfläche bieten. Nach der Entscheidung des Auftraggebers vom 22.12.2026 sind die Vorlagen bearbeitbar, und die Platzhalter stehen in eckigen Klammern wie `[Mieter]`.

| Element | Festlegung |
|---|---|
| Vorlage | geordnete Liste von Bausteinen: Überschrift, Text als reiner Text mit Absätzen, optionale Bedingung, optionale Variantengruppe |
| Platzhalter | eckige Klammern mit deutschem Namen, nur aus einem festen, versionierten Feldkatalog, zum Beispiel `[Mieter]`, `[Mietbeginn]`, `[Kaltmiete]` oder `[Anschrift der Mietsache]`. Der Feldkatalog ordnet jedem Namen intern ein Feld zu. Die frühere Form mit doppelten geschweiften Klammern und technischem Feldnamen entfällt. |
| Einfügen | über eine Auswahlliste im Editor oder durch Tippen |
| Eckige Klammern als gewöhnlicher Text | mit vorangestelltem Rückstrich |
| Bedingung | Auswahl aus einem festen Schalterkatalog je Baustein, zum Beispiel „Staffelmiete vereinbart“ oder „Stellplatz mitvermietet“ |
| Wiederholung | Mieterliste, Staffeln, Zähler und Schlüssel über fertige Systemplatzhalter, die vertrauenswürdige Tabellen ausgeben |
| Layout | mitgeliefert und nicht bearbeitbar: Briefkopf, Ränder, Unterschriftsfelder |
| Serienbrief | Vorlage mal Empfängermenge, mit einem archivierten PDF je Empfänger |
| Editor | Der Betreiber kann eine mitgelieferte Vorlage kopieren und ändern, eine leere Vorlage anlegen, eigenen Vertragstext einfügen und nachträglich Platzhalter setzen, Bausteine hinzufügen, entfernen und umsortieren und eine Vorschau mit einem Beispielvertrag ansehen. Editor und Freigabe liegen in der Fachoberfläche (App `oberflaeche`), nicht in Djangos Adminfläche. Das Funktionsrecht „Vorlagen bearbeiten und freigeben“ gehört zur Rolle Verwalter; der Administrator hat es nicht von sich aus. |
| Systemvorlagen | Mitgelieferte Vorlagen bleiben schreibgeschützt; „Bearbeiten“ legt eine eigene Kopie an, die sich die Herkunftsversion merkt. |
| Übernahme eines Mustertexts | mit einem Klick als eigene Vorlage. Der Betreiber kann auch alle mitgelieferten Vorlagen in einem Schritt übernehmen, mit einer Bestätigung des Hinweises. Bei der Übernahme bestätigt der Nutzer den Hinweis „ungeprüft“, und die Bestätigung steht in der Änderungshistorie mit der Aufbewahrungsklasse `VERTRAG`. Eine gesonderte Bestätigung vor jeder Vertragserstellung gibt es nicht. |
| Verwendung | Verträge entstehen nur aus eigenen, vom Betreiber freigegebenen Vorlagen. Das gilt für alle Vorlagen: Auch Schreiben (Mahnung, Kündigungsbestätigung, Indexerklärung, Abrechnungsanschreiben) entstehen nur aus eigenen, freigegebenen Vorlagen. Die Vorschau direkt aus einer Systemvorlage trägt den Aufdruck „Entwurf“. |

1. Beim Speichern einer Vorlage werden alle Namen in eckigen Klammern gegen den Feldkatalog geprüft. Ein unbekannter Name führt zur Ablehnung, mit einer Liste der unbekannten Namen und der ähnlichsten gültigen Namen (`difflib`).
2. Beim Erzeugen entsteht ein flaches Wörterbuch bereits formatierter Zeichenketten (Datum als TT.MM.JJJJ, Betrag mit Dezimalkomma); der Feldkatalog ordnet dabei jedem Platzhalternamen sein Feld zu.
3. Schalter und Varianten bestimmen, welche Bausteine erscheinen.
4. Genau ein regulärer Ausdruck ersetzt die Platzhalter durch Nachschlagen im Wörterbuch; eckige Klammern mit vorangestelltem Rückstrich bleiben gewöhnlicher Text.
5. Der Text wird HTML-maskiert und als Variable in das Layout eingesetzt.
6. `WeasyPrint` erzeugt das PDF, das mit seinen Metadaten archiviert wird.

Begründung: Das Verfahren hat die kleinste Angriffsfläche, Platzhalter sind vor dem Erzeugen prüfbar, und Laien können die Texte bedienen. Tests mit Angriffsmustern sichern Platzhalter, Maskierung und den gesperrten URL-Abruf ab. Zustände, Kennzeichnung und Hinweis der Vorlagen stehen im Abschnitt „Herkunft und Kennzeichnung der Vertragstexte“. Verworfen wurden eine abgespeckte Instanz der Django-Vorlagensprache, Jinja2 mit Sandbox (keine verlässliche Sicherheitsgrenze), `docxtpl` 0.20.2 (LGPL-2.1-only, Jinja2 in Word-Dateien, braucht LibreOffice für PDF), frei eingegebenes HTML mit Filter und `chevron` (letzte Version 2021). Stufe 1 plant reinen Text mit Absätzen. Eine kleine Formatierungsauswahl mit HTML-Bereinigung durch `nh3` kommt nur, wenn Entscheidung 18 Hervorhebungen verlangt.

## Herkunft und Kennzeichnung der Vertragstexte

Der Auftraggeber hat am 22.12.2026 entschieden: Die App liefert vollständige, selbst geschriebene Mustertexte mit, deutlich als ungeprüft gekennzeichnet, und vorerst wird keine Kanzlei beauftragt. Die frühere Planung (Auftrag an eine Fachkanzlei für Mietrecht, bis dahin Auslieferung ohne Klauseltexte) gilt nicht mehr. Ungeprüft bleibt dadurch, ob die einzelnen Texte wirksam und aktuell sind.

| Punkt | Festlegung |
|---|---|
| Zustände | Entwurf, Freigegeben, Zurückgezogen; eine Version ist unveränderbar, sobald sie freigegeben oder verwendet wurde. Die Freigabe erteilt der Betreiber selbst. |
| Angaben je Systemvorlage | Vertragsart, Rechtsstand als Datum, Gültig-ab, Paketversion, das Kennzeichen „ungeprüfter Mustertext“ und ein leeres Feld Prüfvermerk (wer, wann, Umfang) |
| Prüfvermerk | Das Feld bleibt, damit eine spätere Prüfung eingetragen werden kann, auch die Prüfung einer Betreiberkopie durch den Anwalt des Betreibers. |
| Kennzeichnungspflicht | Die frühere Auslieferungssperre (ohne Prüfvermerk keine Systemvorlage mit Klauseltext) entfällt. Ein Test beim Bau des Auslieferungspakets erzwingt, dass jede Systemvorlage ohne Prüfvermerk das Kennzeichen „ungeprüfter Mustertext“ trägt. |
| Hinweis „ungeprüft“ | Wortlaut (Vorschlag): „Mustertext ohne anwaltliche Prüfung. Keine Rechtsberatung. Der Vermieter ist Verwender des Textes und für dessen Inhalt verantwortlich.“ |
| Ort des Hinweises | dauerhaft sichtbar und nicht abschaltbar an jeder Systemvorlage, in der Vorlagenliste und an jeder Kopie, solange deren Prüfvermerk leer ist; zusätzlich in der Dokumentation, im Repository beim Vorlagenverzeichnis und in den Hinweisen zur Installation. Im erzeugten Vertragsdokument steht er nicht. |
| Betreiberkopien | Systemvorlagen bleiben schreibgeschützt; Betreiber bearbeiten nur Kopien. Die Kopie merkt sich die Herkunftsversion und zeigt den Hinweis, solange ihr Prüfvermerk leer ist. |
| Neue Systemversion | Die Fachoberfläche zeigt den Textvergleich zur eigenen Kopie (`difflib`); nichts wird automatisch übernommen. |
| Zurückgezogene Version | Eine zurückgezogene Vorlagenversion wird den Betreibern mitgeteilt: Zustand „Zurückgezogen“, Hinweis in der Adminfläche und Nachricht über die Mailingliste. Von den Vorlagen zeigt die Adminfläche nur diesen Hinweis. |
| Herkunft je Baustein | Das Repository hält Verfasser, Datum und die Erklärung „ohne fremde Vorlage“ fest. |
| Nachweis je Dokument | Vorlagenversion, gewählte Varianten und Datenschnappschuss |
| Formhinweise | Prüfliste aus dem Regelwerk, nicht im Vertragstext; zum Beispiel Schriftform bei einer Bindung über ein Jahr und Textform bei einem eigenständigen Garagen- oder Stellplatzvertrag über ein Jahr. Die Liste steht unten. |
| Nicht mitgelieferte Klauselthemen | leere, abgeschaltete Bausteine statt eigener Klauseln; die Themenliste liegt als Daten im Regelwerk (Thema, ein Satz Begründung, Quelle, Rechtsstand) |
| Lizenz der Mustertexte | eigenes Verzeichnis mit eigener Lizenz, vorgesehen CC0-1.0; die endgültige Festlegung ist offen und muss vor M7 feststehen |
| Vertragsarten in Stufe 1 | Wohnraummietvertrag mit den Varianten Staffel und Index, Untermietvertrag, Garagen- und Stellplatzvertrag |
| Schreiben in Stufe 1 | unverändert: Mahnung, Kündigungsbestätigung, Indexerklärung, Abrechnungsanschreiben. Auch sie entstehen nur aus eigenen, freigegebenen Vorlagen. |

Herkunft: Für die Texte selbst gibt es keine frei weiterverteilbare, belastbare Quelle. Das Projekt schreibt die Mustertexte deshalb selbst; Verbandsformulare und Verlagsformulare werden weder übernommen noch nachgebaut. Ob und wie KI-Hilfe beim Formulieren zulässig ist, ist offen, weil ein Sprachmodell Formulierungen aus fremden Formularen wiedergeben kann; die Frage gehört zu Entscheidung 20 in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md). Wer die Mustertexte schreibt und ob KI-Hilfe beim Formulieren zulässig ist, muss vor M7 feststehen. Betreiber, die einen eigenen Vertragstext verwenden wollen, fügen ihn als eigene Vorlage ein und setzen nachträglich Platzhalter. Der frühere Behelf, ein gekauftes Formular als Datei anzuhängen und nur ein Vertragsdatenblatt aus den Stammdaten zu erzeugen, entfällt. Wer ein gekauftes Formular nutzt, legt die unterschriebene Fassung als Dokument in der Vertragsakte ab oder fügt den Text als eigene Vorlage ein. Die Bedienhilfe sagt, dass der Vermieter als Verwender für den Text verantwortlich ist.

Inhalt der Mustertexte: Die Texte bleiben eng am Gesetz. Sie enthalten nur Parteien, Mietsache, Mietbeginn, Miete und Vorauszahlungen, Zahlungsweise, Kaution im gesetzlichen Rahmen, Betriebskosten per Verweis auf die Betriebskostenverordnung mit einem Eingabefeld für einzeln benannte sonstige Betriebskosten, Anlagen und Unterschriften. Die Staffel ist eine Tabelle aus Beträgen und Daten, der Index ein kurzer Verweis auf § 557b BGB.

Nicht mitgelieferte Klauselthemen: Zu Themen, bei denen Gerichte Klauseln häufig für unwirksam erklären, enthält der Mustertext keine eigene Klausel, sondern lässt das Thema weg oder verweist auf die gesetzliche Regelung. Das sind Schönheitsreparaturen, Kleinreparaturen, Tierhaltung, Kündigungsverzicht, Besichtigungsrecht, Vertragsstrafen und Pauschalen, zusätzliche Betriebs- und Verwaltungskosten, Haftungsausschlüsse sowie Aufrechnungs- und Schriftformklauseln. Dafür gibt es leere, abgeschaltete Bausteine mit dem Vermerk, dass ohne eigene Regelung das Gesetz gilt und ein eigener Text fachlich geprüft werden sollte.

Die Prüfliste der Formhinweise enthält nach dem Recherchestand vom 22.12.2026 diese Punkte; sie sind nicht anwaltlich geprüft:

- Staffel- und Indexvereinbarung brauchen Schriftform.
- Eine Bindung über ein Jahr braucht Schriftform, sonst gilt der Vertrag als unbefristet.
- Ein eigenständiger Garagen- oder Stellplatzvertrag über ein Jahr braucht Textform.
- Die Kündigung braucht Schriftform.
- Die Auskunft zur Mietpreisbremse (§ 556g Abs. 1a BGB) gehört vor den Vertragsschluss und in Textform.
- Bei Vertragsschluss im Fernabsatz ohne Besichtigung kann ein Widerrufsrecht bestehen.
- Anlagen werden im Vertrag eindeutig bezeichnet (Anlagenverzeichnis).

Zulässigkeit: Der Bundesgerichtshof hat einen Vertragsgenerator nicht als unerlaubte Rechtsdienstleistung gewertet (Urteil vom 09.09.2021, I ZR 113/20) [26]. Die Grenze wäre berührt, wenn die App einen konkreten Vertrag oder eine Klausel des Nutzers rechtlich bewertet oder „für Ihren Fall“ eine Klausel empfiehlt. Deshalb fragt der Vertragsassistent nur Tatsachen ab; es gibt keine Klauselempfehlung, keine Klauselbewertung und keine KI-Funktion dafür. Das Projekt beurteilt im Fehlerverzeichnis oder Forum keine konkreten Verträge. Geworben wird nicht mit „rechtssicher“, „geprüft“, „aktuell“ oder „Anwaltsqualität“; das Landgericht Köln hat vergleichbare Aussagen als irreführend untersagt [27]. Beide Entscheidungen sind über Berichte belegt und nicht am Volltext geprüft; dass das Urteil des Bundesgerichtshofs auch für Vorlagen mit Platzhaltern gilt, ist eine Schlussfolgerung der Recherche.

Urheberrecht: Vertragsformulare können als Sprachwerke urheberrechtlich geschützt sein; der Bundesgerichtshof verlangt bei Gebrauchstexten ein deutliches Überragen des Durchschnitts. Berichtigung: Eine frühere Fassung dieses Dokuments gab das Urteil des Oberlandesgerichts Brandenburg (6 U 50/09, 16.03.2010) umgekehrt wieder. Das Gericht hat den Schutz für Vertragsformulare nach üblichen Mustern verneint, nicht bejaht [19]. Das Oberlandesgericht Köln (6 U 193/08, 27.02.2009) hat Schutz für Allgemeine Geschäftsbedingungen bejaht, die sich von Standardformulierungen abheben [28]. Ob ein bestimmtes Verbandsformular geschützt ist, bleibt eine Einzelfallfrage; deshalb werden fremde Formulare weder übernommen noch Klausel für Klausel nachgebaut. Formulare des Haus-&-Grund-Verlags tragen laut einem Suchtreffer den Vermerk, dass Nachdruck und Vervielfältigung verboten sind; die genaue Zuordnung des Vermerks ist nicht geprüft. Kostenlose Muster (PDF des Deutschen Mieterbunds, Paket von ista gegen Newsletter-Anmeldung) sind abrufbar, eine Lizenz zur Weiterverbreitung in Software ist nicht erkennbar; das Muster des Mieterbunds ist zudem aus Mietersicht geschrieben. Eigenes Wissen ohne Beleg: Gesetzestexte sind gemeinfrei, und Formularklauseln unterliegen der Inhaltskontrolle für Allgemeine Geschäftsbedingungen zulasten des Vermieters.

Risiko: Ein Mustertext kann unwirksame oder veraltete Klauseln enthalten. Der Hinweis ändert daran nichts, und die Verantwortung liegt beim Vermieter. Der Hinweis beseitigt auch ein zweites Risiko nicht: Wer ein Vertragsmuster herausgibt, kann nach dem Unterlassungsklagengesetz von eingetragenen Verbraucherverbänden auf Unterlassung und Widerruf der Empfehlung unwirksamer Klauseln in Anspruch genommen werden; ein Verschulden ist nicht nötig (Bundesgerichtshof, 20.01.1993, VIII ZR 10/92, gegen den Herausgeber eines Mustermietvertrags) [29]. Ob der Hinweis „ungeprüft“ daran etwas ändert, sagt keine Quelle. Gegenmaßnahmen sind: riskante Klauseln gar nicht mitliefern, eine Kontaktadresse für Rechtshinweise nennen und eine zurückgezogene Vorlagenversion den Betreibern mitteilen.

Rechtsstand: Die am 17.12.2026 beschlossene Mietrechtsreform ist noch nicht verkündet und nicht in Kraft; die Texte brauchen danach eine Aktualisierung. Nach Berichten gilt die Dämpfung der Indexmiete nur in Gebieten, die eine Verordnung bestimmt. Nach der Verkündung braucht die Indexberechnung deshalb voraussichtlich ein Gebietskennzeichen und der Möblierungszuschlag ein eigenes Vertragsfeld. Bis dahin bleibt es bei Parametern und einem Warnhinweis an der Index-Variante. Wer die Texte pflegt, ist offen (Entscheidung 20).

Lizenz und Haftung: Die Mustertexte liegen in einem eigenen Verzeichnis mit eigener Lizenz. Vorgesehen ist CC0-1.0, damit erzeugte Verträge keiner Lizenzauflage unterliegen; dazu kommt die ausdrückliche Erklärung, dass mit der App erzeugte Dokumente nicht unter die AGPL fallen. Die endgültige Festlegung ist offen, muss vor M7 feststehen und gehört zu den offenen Resten der Lizenzentscheidung (Entscheidung 3 in Dokument 07). Eine Rechteeinräumung durch eine Kanzlei ist nicht mehr nötig, weil das Projekt die Texte selbst schreibt. Anpassungen des Betreibers an Vorlagen liegen als Daten in der Datenbank und sind keine Änderung am Code. Bei kostenloser Überlassung gilt nach verbreiteter Ansicht Schenkungsrecht mit Haftung nur für Vorsatz und grobe Fahrlässigkeit; das und die Ausnahme quelloffener Software von der neuen Produkthaftung hängen an der Unentgeltlichkeit. Vor jeder Geschäftstätigkeit rund um die App (bezahlter Betrieb, Support) ist die Haftungsfrage neu zu stellen. Das ist Recherchestand vom 22.12.2026, keine Rechtsauskunft.

Folgen für `Features.md`: Die drei Vertragsfunktionen und „Vorlagen und Serienbriefe“ hängen nicht mehr an einer Kanzlei. Sie erhalten den Status „fertiggestellt“, wenn M7 mit Mustertexten und Hinweis abgenommen ist; abgespalten wird dann die Zeile „Anwaltlich geprüfte Vertragstexte“ mit dem Status „nicht begonnen“. Neu in Stufe 1 ist die Funktion „Bearbeitbare Vertragsvorlagen mit Platzhaltern und Mustertexten“; sie gehört zu M7. Ungeprüft bleibt auch, was die Kanzlei außerdem durchsehen sollte: die Tabelle der Kündigungsfristen, das Mahnschreiben, der Aufbau der Betriebskostenabrechnung, die Prüfliste der Mindestangaben sowie die Fristen- und Verrechnungsregeln. Diese Regeln stammen weiter nur aus der Recherche. Abgenommen werden sie an von Hand nachgerechneten Referenzfällen mit Quelle aus der Recherche, die ausdrücklich als nicht anwaltlich geprüft benannt sind.

Verworfen wurden die Übernahme oder der Nachbau von Verbandsformularen, eine Lizenz je Vertragsabschluss beim Verlag (nicht in ein selbst betriebenes Produkt einbettbar, höchstens spätere Betreiber-Option), im Netz gefundene Muster, eigene Klauseln zu den oben genannten Klauselthemen, direkt bearbeitbare Systemvorlagen (sie bleiben schreibgeschützt und werden als Kopie bearbeitet) und Vorlagen als Dateien ohne Versionen. Nicht mehr verworfen sind selbst geschriebene Mustertexte ohne anwaltliche Prüfung: Die frühere Ablehnung „von KI erzeugte Texte ohne anwaltliche Prüfung“ ist angepasst, weil der Auftraggeber ungeprüfte, selbst geschriebene Mustertexte am 22.12.2026 ausdrücklich entschieden hat. Offen bleibt daran nur die Frage der KI-Hilfe (Entscheidung 20).

## DATEV

DATEV ist die in Steuerkanzleien verbreitete Buchhaltungssoftware; der Buchungsstapel ist ihr CSV-Importformat für Buchungen. Der Export kommt in Stufe 2 als eigener Schreiber mit dem Modul `csv` der Standardbibliothek.

| Merkmal | Wert |
|---|---|
| Format | EXTF, Header-Version 700, Datenkategorie 21 (Buchungsstapel), Formatversion 13 [20] |
| Aufbau | CSV-Datei mit 31 Kopffeldern und 125 Spalten |
| Kodierung und Zeichen | Windows-1252, Zeilenende CRLF, Semikolon, Dezimalkomma |
| Feldprüfung | Feldlängen prüfen und mit Warnung kürzen, nicht abbildbare Zeichen ersetzen |
| Vor dem Export | Kontenzuordnung eigenes Konto zu DATEV-Konto je Buchungskreis, Meldung nicht zugeordneter Konten, Prüfung Soll gleich Haben, Festschreibekennzeichen |
| Objektbezug | Das Objekt geht als Kostenstelle mit. |
| Kontenplan | Das DATEV-Format „Kontenbeschriftungen“ kommt als eigenes Importprofil für den Kontenplan erst mit diesem Export in Stufe 2. |
| Später | Debitoren- und Kreditorenstammdaten, Belegbilder |

Schon in Stufe 1 führt das Buchungsjournal je Buchung mindestens zwei Zeilen mit Konto und vorzeichenbehaftetem Betrag (nach dem Muster eine Zeile gegen mehrere in Soll- und Habenkonto zerlegbar), Belegnummer, Belegdatum, Buchungstext, ein leeres, reserviertes Feld für den Steuerschlüssel an der Buchungszeile und den Objektbezug, damit der Export später ohne Umbau möglich ist. Eine zertifizierte Bibliothek gibt es nicht, und DATEV prüft beim Hochladen nur den Kopf; deshalb zählt der Probeimport bei einer Steuerkanzlei. Eine Steuerkanzlei ist nach der Entscheidung vom 22.12.2026 vorerst nicht beauftragt. Der Probeimport bleibt vorgesehen und wartet, bis es eine Kanzlei gibt; bis dahin gilt der Export nur als gegen die Formatbeschreibung geprüft. Verworfen wurden `pydatev` (nur auf GitHub, Pflegestand unklar), `fintech` (proprietär) und die Online-Schnittstellen von DATEV (Partnervertrag nötig).

Kontenplan: Der Auftraggeber hat am 22.12.2026 entschieden, dass der Nutzer mit seinem Steuerberater seinen eigenen Kontenplan und sein eigenes Buchungsschema verwenden kann. Der Kontenplan je Buchungskreis ist deshalb frei, und er lässt sich schon in Stufe 1 als CSV importieren und exportieren, mit dem Importlauf in M11 (siehe Abschnitt „CSV“). Mitgeliefert wird ein selbst geschriebener, kleiner Kontenplan-Vorschlag für die Vermietung mit eigenen Nummern und Bezeichnungen (Größenordnung 30 bis 50 Konten), gekennzeichnet „Vorschlag, nicht steuerlich geprüft“. Die DATEV-Kontenrahmen SKR 03 und SKR 04 und der Kontenrahmen der Wohnungswirtschaft werden nicht mitgeliefert, weil die Rechtslage zur Übernahme nach dem Recherchestand vom 22.12.2026 offen ist; der Vorschlag führt diese Kürzel nicht im Namen. Die frühere offene Frage, ob sich der Kontenplan an SKR 03 oder SKR 04 anlehnt, ist damit beantwortet: nicht anlehnen, sondern den Kontenplan des Steuerberaters importierbar machen. Nummer und Bezeichnung eines Kontos bleiben auch nach der ersten Buchung änderbar, und die Änderung steht in der Änderungshistorie; gesperrt sind nur Löschen, Kontoart und Kontenfunktion. So lässt sich ein Bestand später auf den Kontenplan des Steuerberaters umschlüsseln, ohne Buchungen zu ändern. Der Modus „einfach“ arbeitet mit dem eingestellten Kontenplan, in der Voreinstellung dem Vorschlag, ohne Konten zu zeigen; Kontenplan und Zuordnungen sind nur im Modus „doppelt“ sichtbar und änderbar. Kontenplan, Kontenfunktionen und Kontenfindung liegen in der Fachoberfläche (App `oberflaeche`), nicht in Djangos Adminfläche; die Funktionsrechte „Kontenplan und Kontenfindung ändern“ und „Buchungsschema bestätigen“ gehören zu den Rollen Buchhaltung und Verwalter, der Administrator hat sie nicht von sich aus. Im Modus „doppelt“ zeigt die App vor dem ersten Lauf eine Vorschau der Buchungssätze je Geschäftsvorfall mit dem gewählten Kontenplan, druckbar für den Steuerberater. Der erste Buchungslauf eines Buchungskreises startet dort erst, nachdem der Nutzer das Schema bestätigt hat (Vorschau gesehen, Datum, optional „geprüft durch“). Im Modus „einfach“ gibt es keine Vorschau mit Konten; der Nutzer bestätigt bei der Einrichtung einmal den Hinweis, dass der mitgelieferte Kontenplan-Vorschlag nicht steuerlich geprüft ist. Beide Bestätigungen stehen in der Änderungshistorie mit der Aufbewahrungsklasse `BUCH`. Die App prüft nur die technische Stimmigkeit (Summe null, Vollständigkeit der Kontenfunktionen, Sperren), nicht die steuerliche Richtigkeit; eine Zusage „steuerlich geprüft“ gibt es nicht. Kontenfunktionen und Kontenfindung beschreibt [01 Architektur und Datenmodell](01-architektur-und-datenmodell.md). Die Buchungsmuster je Vorgang stehen dort im Abschnitt zur Buchhaltung in der Tabelle „Buchungsmuster in Stufe 1“; sie ist ein fachlich ungeprüfter Vorschlag und die Grundlage der Vorschau der Buchungssätze. Zu den Meilensteinen: M8 liefert den Kontenplan-Editor, den mitgelieferten Vorschlag, die Kontenfunktionen mit Vollständigkeitsprüfung, die Kontenfindung je Forderungsart sowie Vorschau und Bestätigung. Die Kautionsbuchung auf die gewählten Konten wird in M9 abgenommen, Import und Export des Kontenplans entstehen in M11, und die Kontenfindung je Kostenart entsteht in M12.

## CSV

| Aufgabe | Lösung |
|---|---|
| Flache Stammdaten (Kontakte, Objekte, Einheiten, Zähler, Zählerstände) und Listen-Exporte | `django-import-export` 4.4.8 (BSD, 17.12.2026, zieht `tablib` nach) [21], nur in der Adminfläche, mit Probelauf und Vorschau |
| Fachimporte (Mietverträge mit Konditionen, Kautionen, Eröffnungssalden und offene Posten zum Übernahmestichtag, Altdaten aus anderer Software; keine Buchungshistorie) | eigener Stufenimport nach dem Ablauf unten |
| Kontenplan je Buchungskreis | Import über den eigenen Stufenimport nach dem Ablauf unten; Export als CSV mit denselben Spalten: Nummer, Bezeichnung, Kontoart, Kontenfunktion. Import und Export entstehen mit dem Importlauf in M11 und nutzen dessen Probelauf; in M8 wird der zweite, fremde Kontenplan für die Abnahme als Testdaten geladen. Für den Import genügt eine Datei mit Nummer und Bezeichnung, so liefert es eine Kanzlei typischerweise; Kontoart und Kontenfunktion ergänzt der Nutzer im Zuordnungsschritt. Kontonummern sind Text, führende Nullen bleiben erhalten, die Länge ist je Buchungskreis einstellbar (4 bis 9 Stellen). |
| Export | UTF-8 mit Byte-Order-Marke, Semikolon, Dezimalkomma wählbar; Formelschutz für Zellen, die mit `=`, `+`, `-` oder `@` beginnen; jeder Export steht im Zugriffsprotokoll |
| Vollständiger Export (Anbieterwechsel, Art. 20 DSGVO, Übergabepaket) | eigenes Kommando: ZIP mit einer CSV je Tabelle, Dokumenten, Hash-Manifest und Feldbeschreibung |

1. Die Datei wird hochgeladen.
2. Die Rohzeilen landen in einer Zwischentabelle (Staging-Tabelle).
3. Der Nutzer ordnet Spalten zu und erhält einen Prüfbericht.
4. Die Übernahme läuft in einer Transaktion über dieselbe Fachlogik wie die Oberfläche.
5. Jeder Importlauf hat eine Kennung und ist nachvollziehbar und stornierbar.

Begründung: Das Changelog der Reihe 4.4 von `django-import-export` enthält Korrekturen für Django 6.1 und 6.2, und getestet wird gegen den Hauptzweig von Django; die Paketangaben nennen offiziell aber nur Django bis 5.2. Das ist zu beobachten, weil auf Django 6.1.x entwickelt und Version 1.0 auf Django 6.2 LTS ausgeliefert wird. Die Änderungshistorie im Schema `protokoll` greift unabhängig vom Importweg über Datenbank-Trigger, siehe [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md). Verworfen wurden der vollständige Eigenbau (mehr Masken ohne Gewinn), `django-import-export` auch für Buchungen (umgeht Fachregeln), Excel-Import in Stufe 1 und die automatische Kodierungserkennung.

## Anlage V

Die Anlage V ist das Formular der Einkommensteuererklärung für Einkünfte aus Vermietung und Verpachtung. Die App erzeugt dafür eine Auswertung je Objekt im Eigenbau, ohne Bibliothek und ohne elektronische Übermittlung. Die Zuordnung zu einer Zeilengruppe des Formulars hängt an der Forderungs- und Kostenart je Veranlagungsjahr, nie am Sachkonto. Sie liegt als versionierte Daten je Veranlagungsjahr im Regelwerk, wird als Vorschlag mitgeliefert und ist vom Nutzer änderbar. Gerechnet wird nach Zahlungsdatum (Zufluss und Abfluss); die Zehn-Tage-Regel für wiederkehrende Zahlungen um den Jahreswechsel ist ein Parameter. Vereinnahmte Umlagen sind Einnahmen, gezahlte Betriebskosten Werbungskosten, die Kaution ist keine Einnahme. Kautionszinsen stehen dem Mieter zu und sind nie Ertrag des Vermieters; sie erhöhen die Kautionsverbindlichkeit. Die Abschreibung wird in Stufe 1 als von Hand gepflegter Jahresbetrag je Objekt geführt; Eigentumsanteile je Eigentümer werden im Modell vorbereitet. Die Ausgabe erfolgt als PDF und CSV für den Steuerberater oder zum Übertragen in ELSTER. Sie ist eine Auswertung zur Vorbereitung der Steuererklärung, keine fertige Anlage V.

Weil die Auswertung an Zahlung sowie Forderungs- und Kostenart hängt, bleibt sie vom Kontenplan des Nutzers unberührt. Sie ändert sich auch nicht dadurch, ob Vorauszahlungen auf einem Erlöskonto oder bis zur Abrechnung auf einem Verbindlichkeitskonto stehen; das entscheidet der Nutzer über das Zielkonto der Forderungsart in der Kontenfindung.

Begründung: Das Formular ändert sich jährlich; als Daten gepflegt braucht es dafür kein Programm-Update. Die aktuelle Zeilenstruktur ist nicht geprüft. Die mitgelieferte Zuordnung ist nicht steuerlich geprüft, weil nach der Entscheidung vom 22.12.2026 vorerst keine Steuerberatung beauftragt wird. An die Stelle einer Abnahme durch die Steuerberatung treten von Hand nachgerechnete Referenzfälle, die ausdrücklich als „nicht steuerlich geprüft“ benannt sind. Verworfen wurden die Anbindung an ELSTER (eigene Bibliothek der Finanzverwaltung mit Lizenz- und Zertifikatsaufwand) und feste Zeilennummern im Code.

## Geld und Rundung

Gerechnet wird nur mit `decimal.Decimal` in Python und `NUMERIC` in PostgreSQL, nie mit Gleitkommazahlen. Eine Währungsspalte gibt es nicht (Dokument 01). In Stufe 1 gibt es nur Euro; dem hat der Auftraggeber am 23.12.2026 zugestimmt (Entscheidung 13 in Dokument 07).

| Größe | Darstellung |
|---|---|
| Beträge | `NUMERIC(14,2)` |
| Flächen | `NUMERIC(9,2)` |
| Verbräuche | `NUMERIC(14,3)` |
| Miteigentumsanteile und Umlageschlüssel | ganzzahliger Zähler und Nenner |
| Zins- und Indexwerte | 4 bis 6 Nachkommastellen |

Gerundet wird nur an festgelegten Stellen (Endbetrag je Partei, Steuerbetrag je Steuersatz), kaufmännisch mit `ROUND_HALF_UP` über genau eine Hilfsfunktion; Zwischenwerte bleiben als Brüche ungerundet. Verteilt wird nach dem Größte-Reste-Verfahren:

1. Die exakten Anteile werden berechnet.
2. Jeder Anteil wird auf ganze Cent abgerundet.
3. Die fehlenden Cent gehen an die Parteien mit den größten Nachkommaresten.
4. Bei Gleichstand entscheidet eine feste Reihenfolge der Einheiten.

Die Summe der Teile ist damit immer gleich dem Gesamtbetrag, und die Abweichung je Partei liegt unter einem Cent. Leerstand ist eine Partei wie jede andere; Zeitanteile werden taggenau als Bruch gerechnet. Abgesichert wird das durch eigenschaftsbasierte Tests (Tests mit zufällig erzeugten Eingaben, hier mit `hypothesis`), eine Summenprüfung vor der Freigabe jeder Abrechnung und eine Datenbankprüfung auf Soll gleich Haben je Buchung.

Begründung: `NUMERIC` rechnet exakt, während die eingebaute Funktion `round` von Python zur geraden Zahl rundet und für Abrechnungen ungeeignet ist. Ein einziges, deterministisches Verfahren macht Abrechnungen reproduzierbar und gegenüber Mietern erklärbar. Verworfen wurden Cent als Ganzzahl (mit `NUMERIC` unnötig), `django-money` 3.6.2 (nennt nur Django bis 5.2, hängt an `py-moneyed` von 2022, Mehrwährung wird nicht gebraucht), der Rest an den Vermieter oder an die größte Einheit (willkürlich) und das Runden in jedem Zwischenschritt.

## Stichtage und Fristen

| Punkt | Festlegung |
|---|---|
| Zeitstempel | in UTC (`timestamptz`); Anzeige und Tagesgrenze in `Europe/Berlin` |
| Stichtage | reine Datumsfelder: Vertragsbeginn, Fälligkeit, Buchungs- und Wertstellungsdatum, Zugang. Das heutige Datum wird immer in Ortszeit bestimmt. |
| Zeiträume | zwei Datumsspalten mit einschließendem Ende, intern wie in der Oberfläche (Festlegung in Dokument 01); gezählt wird nur über das Wertobjekt Zeitraum |
| Überschneidungen | Die Datenbank verhindert sie über Ausschluss-Constraints auf Datumsbereichen: zwei Mietverträge je Einheit, zwei Konditionen je Zeitraum, zwei Parameterwerte je Stichtag. |
| Fristen | eigene kleine Funktion nach §§ 187 bis 193 BGB |
| Werktage | `holidays` 0.111 (MIT, 15.12.2026) [22] je Bundesland des Objekts, ergänzt um eine Betreiber-Tabelle für örtliche Feiertage |
| Samstag | Ob er als Werktag zählt, ist ein Parameter je Regel. |
| Bankarbeitstage | getrennt von den Werktagen geführt |
| Zeitgesteuerte Läufe | rechnen in Ortszeit; Tests laufen mit eingefrorener Zeit und über die Zeitumstellung |

Begründung: Ein Stichtag aus einem UTC-Zeitstempel kann um Mitternacht einen Tag danebenliegen und damit eine Frist verfälschen. Feiertage je Bundesland selbst zu pflegen lohnt nicht, wenn ein gepflegtes Paket existiert. Verworfen wurden Stichtage als Zeitstempel, `workalendar` (letzte Version Januar 2023) und von Hand gepflegte Feiertage.

## Verbraucherpreisindex

Der Verbraucherpreisindex (VPI) des Statistischen Bundesamts ist die Bezugsgröße der Indexmiete. Quelle ist die Datenbank GENESIS-Online, Tabelle 61111-0002 mit Monatswerten zur Basis 2020 gleich 100; die Werte werden mit Quellenangabe mitgeliefert. Es gibt drei Wege in die App:

1. Die Zeitreihe liegt jedem Release und jedem Regelwerk-Paket bei.
2. Der Betreiber pflegt Werte von Hand oder importiert sie als CSV in der Adminfläche.
3. Ein Online-Abruf kommt erst später. Er ist dann ausgeschaltet und lässt sich vom Betreiber einschalten, mit dessen eigenem Zugang; so hat es der Auftraggeber am 23.12.2026 entschieden (Entscheidung 12 in Dokument 07).

Das Datenmodell führt je Reihe das Basisjahr und je Wert Monat, Wert, Kennzeichen „vorläufig“, Stand und Herkunft. Gerechnet wird die prozentuale Veränderung innerhalb derselben Basisreihe. Jede Indexmieterhöhung speichert Basisjahr, beide Indexstände und den Datenstand als Schnappschuss. Die App warnt, wenn der jüngste Wert älter als 60 Tage ist. Zur Umstellung auf die Basis 2025 wird die neue Reihe zusätzlich geladen, die alte bleibt erhalten.

Begründung: GENESIS-Online steht unter der Datenlizenz Deutschland, Namensnennung, Version 2.0 [23]. Die Schnittstelle arbeitet mit JSON (Dokumentation Version 5.1 vom 01.06.2026); die ältere SOAP-Schnittstelle ist abgeschaltet, Abrufe mit Zugangsdaten laufen nur noch per POST, und ein Token setzt laut einer Drittquelle ein Konto voraus. Ein Pflichtabruf widerspräche der Vorgabe, ohne ausgehende Verbindungen auszukommen, und ein Wert im Monat ist auch von Hand zumutbar. Die Umstellung auf die Basis 2025 ist für Januar 2028 angekündigt; dabei werden Werte ab Januar 2025 neu berechnet [24]. Ohne Schnappschuss wären frühere Erhöhungen dann nicht mehr nachrechenbar. Die Anmeldedetails der Schnittstelle sind nicht im Volltext geprüft. Verworfen wurden der Pflicht-Onlineabruf, `pygenesis` 1.1.0 (letzte Version März 2024) und Landesindizes statt des Bundesindex.

## Regelwerk für Rechtsparameter

Das Regelwerk hält alle Werte, die sich durch Gesetz oder Zeitablauf ändern, als Daten mit Gültigkeitszeitraum statt als Konstanten im Code. Der Kern entsteht in Stufe 1 im Eigenbau.

| Feld eines Rechtsparameters | Inhalt |
|---|---|
| Schlüssel | eindeutiger Name des Parameters |
| Geltungsbereich | Bund, Land, Gemeinde oder Gebietskennzeichen am Objekt |
| Gültig ab, gültig bis | Zeitraum; Überschneidungen verhindert die Datenbank |
| Wert | typisiertes JSON: Zahl, Prozentsatz, Frist oder Stufentabelle |
| Rechtsgrundlage und Quelle | Fundstelle und Quellen-URL; die Quelle ist Pflicht |
| Status | in Kraft; beschlossen, noch nicht in Kraft; Entwurf |
| Paketversion und Herkunft | ausgeliefert oder vom Betreiber gepflegt |

Daneben stehen Zeitreihen für Verbraucherpreisindex, Basiszinssatz, CO2-Preis und Gradtagszahlen (Maß für den Heizbedarf eines Zeitraums). Der Zugriff läuft nur über eine Funktion mit Schlüssel, Stichtag und Gebiet. Fehlt ein Wert, bricht die Berechnung mit klarer Meldung ab, statt den jüngsten Wert zu nehmen. Welcher Stichtag gilt, legt die jeweilige Berechnung fest; jedes Ergebnis speichert die verwendeten Werte als Schnappschuss. Neue Rechenlogik bleibt Code und wird über einen Parameter mit Inkrafttreten geschaltet.

Ausgeliefert wird auf zwei Wegen. Mit jedem Release kommen mit ihrer Quelle abgeglichene Datendateien im Repository, je Wert mit Quelle, eingespielt durch einen wiederholbaren Ladebefehl. Zwischen Releases gibt es ein signiertes Regelwerk-Paket (JSON mit Ed25519-Signatur des Projekts), das der Betreiber als Datei hochlädt; die Online-Abfrage nach neuen Paketen ist ausgeschaltet und lässt sich einschalten (am 23.12.2026 vom Auftraggeber entschieden, Entscheidung 12 in Dokument 07). Datenpakete werden vor der Veröffentlichung im Vier-Augen-Prinzip geprüft. Das ist ein Abgleich mit der Quelle, keine anwaltliche oder steuerliche Prüfung: Nach der Entscheidung vom 22.12.2026 wird vorerst weder eine Kanzlei noch eine Steuerberatung beauftragt, und die Werte stammen nur aus der Recherche. Betreiberwerte liegen getrennt und werden nie überschrieben. Korrekturen vergangener Werte zeigt die Adminfläche zusammen mit den betroffenen Dokumenten. Die App warnt, wenn der Paketstand älter als sechs Monate ist.

Inhalt in Stufe 1: Basiszinssatz und Aufschläge für den Verzugszins, CO2-Stufenmodell und CO2-Preise, Kündigungsfristen, Abrechnungsfrist, Kautionsgrenze, Jahresfrist der Indexmiete, Verbrauchsanteil der Heizkosten, Aufbewahrungsfristen nur als Vorschlagswerte mit Quelle (maßgeblich ist die eingestellte Frist in der Klassentabelle des Schemas `protokoll`, Dokument 02), Samstagsregeln, die Formularzuordnung der Anlage V als änderbarer Vorschlag, die Prüfliste der Formhinweise und die Themenliste der nicht mitgelieferten Klauselthemen. Aufbewahrungsfristen ohne harte Frist sind Vorschläge und als „nicht datenschutzrechtlich bestätigt“ gekennzeichnet. In der Oberfläche lassen sich Aufbewahrungsfristen nur verlängern; eine Verkürzung unter den mitgelieferten Vorschlag gibt es nur für Klassen ohne harte Frist und nur über einen protokollierten Befehl auf der Kommandozeile mit Grund, nie über die Laufzeitrolle (siehe Dokument 02). Gebietskulissen wie Mietpreisbremse oder abgesenkte Kappungsgrenze werden in Stufe 1 als Kennzeichen je Objekt von Hand gesetzt. Nach der Verkündung der Mietrechtsreform kommt voraussichtlich ein Gebietskennzeichen für die Dämpfung der Indexmiete hinzu.

Begründung: Mehrere Funktionen der Stufe 1 (Indexmiete, CO2-Aufteilung, Kündigungsfristen, Mahnung) hängen an Werten, die sich ändern; 2026 gab es mehrere Rechtsänderungen, und eine Reform ist beschlossen, aber noch nicht in Kraft. Der Abbruch bei fehlendem Wert verhindert stille Fehlberechnungen. Verworfen wurden Konstanten im Code, eine Regel-Engine oder eigene Regelsprache, `django-constance` (keine Gültigkeitszeiträume), ein Pflicht-Onlineupdate und vollständige Gebietslisten aller Gemeinden schon in Stufe 1. Offen ist, wer das Regelwerk dauerhaft pflegt und wer die Pakete signiert.

## Heizkosten

`Features.md` verlangt eine eigene Heizkostenabrechnung oder die Übernahme einer fremden. Stufe 1 liefert beides in zwei Schritten:

1. Übernahme der Abrechnung des Messdienstes (des Unternehmens, das Verbräuche erfasst und Heizkosten verteilt): je Abrechnungszeitraum die Gesamtkosten für Heizung und Warmwasser, je Einheit und Nutzer das Einzelergebnis, optional Verbrauchswerte. Erfasst wird von Hand oder per CSV; die Abrechnung des Messdienstes liegt als Beleg im Archiv. Die Summe der Einzelergebnisse wird zwingend gegen die Gesamtkosten abgestimmt, und das Ergebnis geht als extern verteilte Kostenart in die Betriebskostenabrechnung. Die Angaben nach § 6a HeizkostenV und die CO2-Werte sind eigene Felder, übernommen oder mit dem Stufenmodell aus dem Regelwerk berechnet.
2. Einfache eigene Berechnung für kleine Häuser ohne Messdienst: ein Heizkreis, Brennstoffkosten mit Anfangs- und Endbestand, Grund- und Verbrauchsanteil als Parameter, Warmwasseranteil gemessen oder nach der Formel der Heizkostenverordnung, Nutzerwechsel nach Gradtagszahlen.

Der elektronische Datenaustausch mit Messdiensten nach dem ARGE-Standard kommt erst in Stufe 2; das Importmodell ist formatneutral, damit er später nur ein weiterer Leser ist. Begründung: Die Übernahme deckt die meisten Fälle mit dem kleinsten Rechen- und Rechtsrisiko. Zum ARGE-Standard ist belegt, dass Verwaltersoftware die Versionen 3.05 bis 3.10 anbietet [25], dass die Version mit dem Messdienst abzustimmen ist und dass ab 3.10 die CO2-Kosten im sogenannten K-Satz stehen. Die Spezifikation selbst war öffentlich nicht auffindbar. Verworfen wurden der ARGE-Import schon in Stufe 1, eine vollständige Heizkostenabrechnung mit Nutzergruppen, Wärmepumpen und Sonderfällen in Stufe 1 und die direkte Anbindung an Schnittstellen der Messdienste.

Echte Messdienst-Abrechnungen eines Betreibers stehen nicht zur Verfügung, weil es noch keinen Pilotnutzer gibt. Die Feldliste der Übernahme entsteht deshalb aus öffentlich verfügbaren Musterabrechnungen und selbst erzeugten Testdateien und gilt nur als gegen diese geprüft. Im öffentlichen Repository liegen nur die selbst erzeugten Testdateien; die Musterabrechnungen der Messdienste liegen außerhalb des Repositorys in einem lokalen Testverzeichnis. Die Wiederholung mit echten Abrechnungen ist ein offener Punkt.

## Paketliste und Pflegeregeln

| Paket | Version | Lizenz | Stufe | Zieht nach |
|---|---|---|---|---|
| `lxml` | 6.2.1 | BSD-3-Clause | 1 | keine genannt |
| `mt-940` | 5.1.3 | BSD-3-Clause | 1 | keine genannt |
| `WeasyPrint` | 70.0 | BSD | 1 | `pydyf`, `tinycss2`, `tinyhtml5`, `cssselect2`, `Pyphen`, `Pillow`, `fonttools` |
| `holidays` | 0.111 | MIT | 1 | keine genannt |
| `django-import-export` | 4.4.8 | BSD | 1 | `tablib` |
| `python-stdnum` | 2.2 | LGPL-2.1-or-later | 1 | keine genannt |
| `pypdf` | 7.4.2 | BSD-3-Clause | 1 | keine genannt |
| `factur-x` | 7.10 | BSD | 2 | `lxml`, `pypdf`, `python-stdnum`, `iso4217`, `requests` |
| `sepaxml` | 2.7.0 | MIT | 2 | `xmlschema`, `text-unidecode` |
| `fints` | 5.0.1 | LGPL-3.0-or-later | 2 | `bleach`, `enum-tools`, `requests`, dazu `mt-940` und `sepaxml` |

Nur für Entwicklung und automatische Prüfung kommen `hypothesis`, ein Paket zum Einfrieren der Zeit, veraPDF, Mustang und der KoSIT-Validator hinzu. `python-stdnum` und `pypdf` sind in Stufe 1 direkte Abhängigkeiten, weil `factur-x`, das beide mitbringt, erst in Stufe 2 dazukommt. Für `lxml`, `Pillow`, `cffi` und `fonttools` liegen vorkompilierte Installationspakete (Wheels) für Python 3.13 bis 3.15 auf x86-64 und ARM64 vor (manylinux und musllinux); das deckt die Basis Python 3.14 ab.

Lizenz: Der Auftraggeber hat am 22.12.2026 entschieden, die App quelloffen unter einer Copyleft-Lizenz zu veröffentlichen. Am 23.12.2026 hat er die Variante entschieden: Es gilt die AGPL in Version 3, nur diese Version (SPDX-Kennung `AGPL-3.0-only`). Die Recherche hatte „Version 3 oder später“ (`AGPL-3.0-or-later`) empfohlen; das ist nicht übernommen. Folge: Eine spätere Umstellung auf eine neuere Fassung der AGPL oder auf eine andere Lizenz ist nur möglich, wenn alle Beitragenden zustimmen oder eine Beitragsvereinbarung dem Projekt dieses Recht gibt. Die offene Regel für Beiträge Dritter (Teil von Entscheidung 20 in Dokument 07) entscheidet deshalb auch, ob sich das Projekt diesen Weg offenhält. Solange nur der Auftraggeber Rechte am Code hält, kann er die Lizenz selbst ändern; bis zur Festlegung der Regel werden keine fremden Beiträge übernommen.

Ablage: Ebenfalls am 23.12.2026 entschieden ist GitHub. Der Quelltext liegt im bestehenden Repository des Projekts bei GitHub, die fertigen Images liegen in der Registry von GitHub, und die Releases mit Bündel und Quelltextarchiv liegen ebenfalls bei GitHub. Der Link „Quelltext“ zeigt in der Voreinstellung auf dieses Repository. Das Repository ist heute nicht öffentlich, und veröffentlicht wird jetzt noch nichts; den Zeitpunkt bestimmt der Auftraggeber, und die Lizenzpflichten greifen erst mit der Veröffentlichung oder Weitergabe. Wo dieses Dokument vom öffentlichen Repository spricht, ist dieses Repository gemeint; weil das bestehende Repository später öffentlich geschaltet wird, gelten die Regeln dafür schon jetzt.

Offen bleiben aus der Lizenzentscheidung: wer als Hersteller auftritt, die Regel für Beiträge Dritter und die Frage, ob die bisherige Historie des Repositorys mit veröffentlicht wird (beides vor der ersten Veröffentlichung des Quelltexts), die endgültige Lizenz der Mustertexte (vor M7) sowie der Weg zum Quelltext und die Stückliste für die Basis der Images (vor der ersten Veröffentlichung eines Images). Vor M1 ist daraus nichts mehr offen. Die frühere Aussage, alle Lizenzen der Pakete seien BSD, MIT oder LGPL, stimmt nicht und ist hiermit berichtigt. Nach dem Recherchestand vom 22.12.2026 sind die geplanten Abhängigkeiten mit der AGPL in Version 3 vereinbar; daran ändert die Variante nichts:

- Unkritisch sind die Pakete unter BSD, MIT und Apache-2.0. Die Lizenzliste des GNU-Projekts führt diese Lizenzen und die LGPL Version 3 als mit der GPL Version 3 vereinbar [30]; dass dasselbe für die AGPL in Version 3 gilt, ist eine Schlussfolgerung der Recherche.
- Unter LGPL stehen `fints` (LGPL-3.0-or-later), `python-stdnum` (LGPL-2.1-or-later) [31], der Datenbanktreiber `psycopg` (LGPL-3.0-only) und die Systembibliothek Pango, die `WeasyPrint` braucht. Pakete unter LGPL-3.0-or-later, LGPL-3.0-only und LGPL-2.1-or-later vertragen sich nach dem Recherchestand mit Version 3 der AGPL, auch wenn die App nur unter dieser Version steht. Sie werden unverändert bezogen und nicht in das eigene Repository kopiert oder verändert. `psycopg` wird im Image gegen die libpq des Systems gebaut und nicht als `psycopg-binary` bezogen (Dokument 04).
- Nachgezogene Pakete mit Mehrfachlizenz (`text-unidecode` über `sepaxml`, `Pyphen` über `WeasyPrint`) und `certifi` (MPL-2.0, über `requests`) stehen in der Übersicht der Drittlizenzen.
- Die Lizenz von `django-tasks-db`, dem Paket für den Aufgaben-Worker, ist unbelegt und wird vor dem ersten Einsatz des Pakets geprüft.

Die Lizenzangaben stammen aus Suchtreffern; die Lizenzdateien der Pakete sind nicht gelesen. Das ist Recherchestand, keine Rechtsauskunft. Es gelten diese Pflegeregeln:

- Exakte Versionen stehen mit Hashes im Lockfile.
- Aus der Ablage bei GitHub folgt ohne eigene Entscheidung: Die automatische Prüfung läuft mit GitHub Actions, und Vorschläge für neue Versionen der Abhängigkeiten macht Dependabot. Beides ist vorgesehen, nicht erprobt.
- Jede Fachbibliothek liegt hinter genau einem eigenen Adaptermodul.
- Schwere Pakete werden nur im Dienst `worker` und erst in der jeweiligen Aufgabe importiert.
- Je Format gibt es Tests mit festen Referenzdateien. Im öffentlichen Repository liegen nur selbst erzeugte Testdateien; öffentlich verfügbare Beispieldateien von Banken und Musterabrechnungen von Messdiensten liegen außerhalb des Repositorys in einem lokalen Testverzeichnis.
- Die Formatstände (Formatspezifikation der Deutschen Kreditwirtschaft, ZUGFeRD und XRechnung, DATEV, Anlage V) werden an zwei festen Terminen im Jahr geprüft.
- Ab M1 prüft ein Schritt der automatischen Prüfung die Lizenzen aller Pakete aus dem Lockfile gegen eine Positivliste und bricht bei einer unbekannten Lizenz ab. Vorschlag für die Positivliste: MIT, BSD, 0BSD, Apache-2.0, PostgreSQL, HPND, LGPL, MPL-2.0 und Mehrfachlizenzen, von denen eine mit der GPL vereinbar ist.
- Jedes Image enthält eine erzeugte Übersicht der Drittlizenzen mit allen Lizenztexten. Zu jedem Release gibt es ein Quelltextarchiv, das mit dem Bündel bei GitHub liegt, und jedes Image ist einem Commit zugeordnet. Die Übersicht der Drittlizenzen, die Lizenzdateien und das Quelltextarchiv entstehen in M17.
- Für die Teile der Image-Basis unter GPL und LGPL (Debian, Pango) genügen Lizenztexte nach dem Recherchestand nicht; nötig sind ein Weg zum Quelltext und eine Stückliste je Image. Die Festlegung ist offen und vor der ersten Veröffentlichung eines Images zu treffen; sie steht bei den offenen Resten von Entscheidung 3 in Dokument 07 und als Arbeit in M17.
- Schemadateien und Spezifikationen der Deutschen Kreditwirtschaft kommen nicht ins Repository, bis die Weitergabe geklärt ist.

Verworfen wurden `schwifty` 2026.11.4 (die IBAN-Prüfung leistet `python-stdnum`), `pikepdf` und `pyHanko` (erst mit E-Signatur) und `xmlschema` als eigene Wahl (kommt nur über `sepaxml`).

## Vorab-Tests und Betreiberpflichten

Diese Tests müssen vor dem Bau der jeweiligen Stufe abgeschlossen sein; ausgenommen sind die vier Fachdaten-Tests der Stufe 1, die Dokument 07 als Vorab-Test 12 begleitend führt: VPI-Datensatz und Regelwerk-Erstbefüllung vor M7, Kontoauszug-Korpus vor M10, Messdienst-Abrechnungen vor M15. Die Zeile „Vertragstexte und Rechte“ ist seit der Entscheidung vom 22.12.2026 kein Auftrag an Dritte mehr, sondern eine eigene Vorarbeit vor M7. Wo ein Test einen Prototyp verlangt, ist das Programmierung; sie beginnt erst, wenn der Auftraggeber die Programmierung ausdrücklich freigibt. Einordnung, Reihenfolge und Risiken stehen in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md) und [06 Meilensteine](06-meilensteine.md).

Einen Pilotnutzer gibt es noch nicht; Dateien eines Pilotnutzers stehen deshalb für keinen dieser Tests zur Verfügung. Die Tests zu Kontoauszügen und Messdienst-Abrechnungen arbeiten mit öffentlich verfügbaren Beispieldateien, Musterabrechnungen und selbst erzeugten Testdateien. Im öffentlichen Repository liegen nur die selbst erzeugten Testdateien; die Beispieldateien von Banken und die Musterabrechnungen von Messdiensten liegen außerhalb des Repositorys in einem lokalen Testverzeichnis. Sobald ein Pilotnutzer benannt ist, werden die Tests mit echten Daten wiederholt; die Frage nach dem Pilotnutzer hält den Baubeginn nicht auf. Die Vorläufe für Stufe 2, die Dritte brauchen (DATEV-Probeimport bei einer Steuerkanzlei, SEPA-Datei-Annahme und FinTS-Banktest bei Banken), bleiben vorgesehen und warten, bis es eine Kanzlei oder Bankzugänge gibt.

| Vorab-Test | Vor Stufe | Vorgehen | Fertig, wenn |
|---|---|---|---|
| Kontoauszug-Korpus | 1 | Öffentlich verfügbare Beispieldateien sammeln und Testdateien selbst erzeugen, nach Möglichkeit zu mindestens fünf Banken (camt.053 und camt.052 in Version 08 und 02, ZIP, MT940, CSV). Echte Auszüge eines Betreibers stehen ohne Pilotnutzer nicht zur Verfügung. Feldliste und Abweichungen je Bank dokumentieren, danach einen Leser-Prototyp dagegen prüfen. | Für jede Datei stimmen Anzahl der Umsätze, Vorzeichen, Betrag, Datum, Gegenkonto, Referenzen und Saldenkette. Die selbst erzeugten Dateien liegen als Referenztests im Repository vor, die öffentlich verfügbaren Beispieldateien in einem lokalen Testverzeichnis außerhalb des Repositorys, und der Bedarf an CSV-Profilen ist entschieden. Die Bankformate gelten damit nur als gegen Beispieldateien geprüft; die Wiederholung mit echten, anonymisierten Auszügen ist ein offener Punkt. |
| PDF-Messung | 1 | Auf einem ARM64-Gerät mit 2 GB RAM messen: Mietvertrag mit 5 Seiten, Abrechnung mit 15 Seiten und Tabellen, 300 Abrechnungen nacheinander in einem Prozess. Ausgabe als PDF/A-2u mit veraPDF prüfen. | Spitzenwert und Wachstum des Speichers sind gemessen, die Regel für den Neustart ist festgelegt, veraPDF meldet keine Fehler. Andernfalls fällt die Entscheidung für Typst. |
| Vertragstexte und Rechte | 1, vor M7 | Angebote von Fachkanzleien für Mietrecht werden nicht eingeholt, weil vorerst keine Kanzlei beauftragt wird. Stattdessen die Herkunftsregel je Baustein festlegen (Verfasser, Datum, Erklärung „ohne fremde Vorlage“, Umgang mit KI-Hilfe), die Lizenz des Vorlagenverzeichnisses festlegen (vorgesehen CC0-1.0) und die Themenliste der nicht mitgelieferten Klauselthemen sowie die Formhinweise mit Quelle aus der Recherche zusammenstellen. | Herkunftsregel und Lizenz sind festgelegt; Themenliste und Formhinweise liegen mit Quelle und Rechtsstand vor. Eine anwaltliche Prüfung liegt nicht vor; jede Systemvorlage trägt deshalb das Kennzeichen „ungeprüfter Mustertext“. |
| VPI-Datensatz | 1 | Tabelle 61111-0002 über die Weboberfläche herunterladen, Lizenztext und Namensnennung prüfen, Dateiformat für die Auslieferung festlegen. Schnittstelle mit einem Testzugang ausprobieren und fünf Beispielrechnungen mit dem Rechner des Statistischen Bundesamts vergleichen. | Datensatz und Aktualisierungsweg sind beschrieben; die fünf Beispiele stimmen überein. |
| Messdienst-Abrechnungen | 1 | Drei öffentlich verfügbare Musterabrechnungen verschiedener Messdienste auswerten und um selbst erzeugte Testfälle ergänzen; echte Abrechnungen eines Betreibers stehen ohne Pilotnutzer nicht zur Verfügung. Feldliste ableiten, CO2-Angaben nachrechnen. Spezifikation des ARGE-Datenaustauschs in Version 3.10 anfragen. | Die Feldliste deckt alle drei Abrechnungen ab, die CO2-Werte lassen sich abstimmen, die Bezugsfrage der Spezifikation ist geklärt. Die Wiederholung mit echten Abrechnungen ist ein offener Punkt. |
| Regelwerk-Erstbefüllung | 1 | Liste der Parameter der Stufe 1 mit Schlüssel, Wert, Gültigkeit, Rechtsgrundlage und Quelle erstellen und gegen `Research.md` prüfen. Zuständigkeit und Prüfweg festlegen. | Die Liste ist vollständig, jeder Wert hat eine Quelle, eine verantwortliche Person ist benannt. Die Werte sind damit gegen die Recherche abgeglichen, aber nicht anwaltlich oder steuerlich geprüft. |
| E-Rechnungs-Beispiele | 2 | Offizielle Beispiele für ZUGFeRD und XRechnung durch Herauslösen, Schemaprüfung und Feldauslesen schicken und zehn Rechnungen von Hand nachprüfen. Ausgehende Verbindungen überwachen, Importzeit und Speicher messen. | Alle Beispiele werden gelesen, die zehn Stichproben stimmen, es gibt keine ausgehende Verbindung. |
| SEPA-Datei-Annahme | 2 | Je eine Überweisungs- und Lastschriftdatei erzeugen, gegen die Schemata der Deutschen Kreditwirtschaft prüfen und bei zwei Banken im Portal hochladen, ohne freizugeben. Den Adressfehler in `sepaxml` nachstellen. | Beide Banken melden keinen Formatfehler. Die Zeichenregel (Umlaute erhalten oder umschreiben) ist entschieden, und der Umgang mit dem Adressfehler steht fest. |
| Produktregistrierung | 2, früh anstoßen | Formular einreichen und die Frage zur Weitergabe der ID schriftlich an die Registrierungsstelle richten. | Produkt-ID und schriftliche Antwort liegen vor; das Auslieferungsmodell für die ID ist festgelegt. |
| FinTS-Banktest | 2 | Mit eigener Produkt-ID gegen zwei bis drei Banken testen (eine Sparkasse, eine Volksbank, eine Direktbank). Fälle: Abruf als camt, Einzelüberweisung mit Übereinstimmung, Teilübereinstimmung und Abweichung, Sammelauftrag, Lastschrift, Decoupled-Freigabe. | Alle Fälle laufen bei mindestens zwei Banken. Sonst folgt ein Prototyp des Java-Helfers mit `hbci4j-core` und denselben Fällen. |
| DATEV-Probeimport | 2 | Stapel mit 50 Buchungen einschließlich Umlauten, Storno und Kostenstellen erzeugen und von einer Steuerkanzlei in DATEV einlesen lassen. Eine Steuerkanzlei ist vorerst nicht beauftragt; der Test steht bis dahin aus. | Import ohne Fehler und Warnungen, die Salden stimmen überein. Schon vorher gilt: Das Journalmodell aus Stufe 1 enthält alle Pflichtfelder. |

Aus den Fachbausteinen folgen Pflichten für den Betreiber:

- Kontoauszüge regelmäßig bei der Bank exportieren und importieren; im Banking das Format camt in Version 08 wählen, wenn es angeboten wird.
- Releases und Regelwerk-Pakete einspielen und bei der Warnung zu veraltetem Regelwerk oder altem Indexstand handeln.
- Vertragstexte verantworten: Die mitgelieferten Mustertexte sind nicht anwaltlich geprüft, und der Vermieter ist als Verwender für den Text verantwortlich, auch für eigene Änderungen. Der Betreiber übernimmt die mitgelieferten Vorlagen für Verträge und Schreiben als eigene Vorlagen, einzeln oder alle in einem Schritt, bestätigt dabei den Hinweis, gibt die Vorlagen selbst frei und beachtet die Formhinweise der Prüfliste. Unterschriebene Verträge werden als Scan abgelegt.
- Kontenplan und Buchungsschema verantworten: Der mitgelieferte Kontenplan-Vorschlag und die Zuordnung zur Anlage V sind nicht steuerlich geprüft. Im Modus „doppelt“ bestätigt der Nutzer das Schema vor dem ersten Buchungslauf anhand der Vorschau der Buchungssätze, auch wenn er den mitgelieferten Vorschlag verwendet; einen eigenen Kontenplan stimmt er mit dem eigenen Steuerberater ab; im Modus „einfach“ bestätigt der Nutzer bei der Einrichtung einmal den Hinweis, dass der Kontenplan-Vorschlag nicht steuerlich geprüft ist. Die App prüft nur die technische Stimmigkeit.
- Für Lastschriften eine Gläubiger-Identifikationsnummer bei der Bundesbank beantragen und Mandate einholen.
- Für den direkten Bankzugang (Stufe 2) ein TAN-Verfahren einrichten und, falls nötig, eine eigene Produkt-ID registrieren.
- Für den DATEV-Export Berater- und Mandantennummer sowie die Kontenzuordnung mit dem Steuerberater abstimmen.
- Eingehende E-Rechnungen im Original in die App geben, nicht nur als Ausdruck oder Bild.
- Die Abrechnung des Messdienstes als Beleg hochladen und die Summenabstimmung prüfen.
- Bundesland und Gebietskennzeichen je Objekt pflegen (Feiertage, Mietpreisbremse, abgesenkte Kappungsgrenze) und örtliche Feiertage ergänzen.

## Grenzen und nicht Geprüftes

- GitHub war nicht abrufbar. Changelogs und Issues von python-fints, `sepaxml`, `WeasyPrint`, KoSIT-Validator, Mustang und Typst sind nicht gelesen; Versionen und Inhalte stammen aus PyPI, Maven Central und Suchtreffern.
- Paketarchive wurden nur lesend durchsucht. Nichts wurde installiert, ausgeführt oder gemessen; das gilt auch für `django-import-export` 4.4.8 mit Django 6.1 und für den Speicher- und Zeitbedarf von `WeasyPrint` und `factur-x`.
- Die Registrierungsbedingungen der Deutschen Kreditwirtschaft und die Seite fints.org waren nicht abrufbar. Die Frage zur Weitergabe der Produkt-ID ist offen.
- Nicht im Original geprüft sind die Formatspezifikation der Deutschen Kreditwirtschaft in Version 3.9, die dort erlaubten Zeichen (Umlaute) und die Lizenz ihrer Schemata für die Weitergabe.
- Nicht geprüft sind die GENESIS-Dokumentation 5.1 im Volltext, Anmeldepflicht und Token sowie der Aufbau der Tabelle 61111-0002.
- Die Spezifikation des ARGE-Datenaustauschs wurde nicht gefunden.
- Offen sind die Nutzungsbedingungen der kostenlosen Mustermietverträge. Die Kosten anwaltlicher Vertragstexte sind nicht ermittelt, weil nach der Entscheidung vom 22.12.2026 vorerst keine Kanzlei beauftragt wird.
- Die Rechercheergebnisse vom 22.12.2026 zu Mustertexten, Kontenplan und Lizenz stammen aus Websuche und wurden gegengeprüft. Nichts davon ist am Gesetzestext oder an Volltexten von Urteilen geprüft; die Urteile sind über Berichte und Zusammenfassungen belegt, und die Lizenzdateien der Pakete sind nicht gelesen.
- Nicht anwaltlich geprüft sind die Mustertexte, die Formhinweise, die Themenliste der nicht mitgelieferten Klauselthemen, die Tabelle der Kündigungsfristen, das Mahnschreiben, der Aufbau der Betriebskostenabrechnung, die Prüfliste der Mindestangaben sowie die Fristen- und Verrechnungsregeln. Nicht steuerlich geprüft sind der Kontenplan-Vorschlag, das Buchungsschema und die Zuordnung zur Anlage V.
- Ob der Hinweis „ungeprüft“ etwas am Risiko nach dem Unterlassungsklagengesetz ändert, sagt keine Quelle. Nicht geprüft ist, ob CC0-1.0 und die Erklärung zu erzeugten Dokumenten nach deutschem Recht wie beabsichtigt wirken. Offen ist auch die Rechtslage zur Übernahme der Kontenrahmen SKR 03 und SKR 04.
- Ohne Pilotnutzer sind Bankformate und die Übernahme der Messdienst-Abrechnung nur gegen Beispieldateien und Musterabrechnungen prüfbar, nicht gegen echte Dateien eines Betreibers.
- Unklar sind der aktuelle Stand von KoSIT-Validator und XRechnung-Konfiguration, das Verhältnis von `factur-x` 7.10 (Schemata 1.0.9) zum aktuellen ZUGFeRD-Stand und Typst nach 0.15.1.
- Bei python-fints sind die aktuelle Liste getesteter Banken, die Empfängerüberprüfung bei Sammelaufträgen und das Verhalten bei den einzelnen TAN-Verfahren ungeprüft. Bei `hbci4j-core` wurde die Empfängerüberprüfung nur als Klassen im Archiv gesehen.
- Unbelegt ist, ob Online-Banking-Portale für Privatkunden camt exportieren und wie die CSV-Formate der Banken aussehen.
- Bei `WeasyPrint` sind die Kombination von PDF/A und PDF/UA in einem Dokument und die eingebaute Factur-X-Unterstützung ungeprüft, bei `holidays` die Vollständigkeit der Feiertage je Bundesland und der Bankarbeitstage.
- Für das Regelwerk ist nur die Struktur vorgeschlagen. Die inhaltlichen Werte (CO2-Stufen, Gradtagszahlen, Basiszinssatz, Fristen) und die aktuelle Zeilenstruktur der Anlage V sind nicht geprüft.
- Mehrere Rechtsaussagen sind eigenes Wissen ohne Beleg (Inhaltskontrolle von Formularklauseln, Samstag als Werktag, Fristenregeln). Sie gehörten in eine anwaltliche Prüfung; die ist vorerst nicht beauftragt, die Aussagen bleiben also ungeprüft. Die Zulässigkeit von Vertragsgeneratoren ist inzwischen über Berichte zum Urteil des Bundesgerichtshofs belegt [26].
- Eine E-Rechnung, die nur als XML vorliegt, wird in Stufe 1 archiviert, aber nicht lesbar dargestellt; die Ansicht kommt mit dem Auslesen in Stufe 2.
- Der Auftraggeber hat am 22.12.2026 entschieden: Vorerst wird keine Kanzlei, keine Steuerberatung und keine Datenschutzberatung beauftragt, die App erscheint quelloffen unter einer Copyleft-Lizenz, und einen Pilotnutzer gibt es noch nicht. Am 23.12.2026 hat er entschieden: Die Lizenz ist die AGPL in Version 3, nur diese Version (`AGPL-3.0-only`); Quelltext, Images und Releases liegen bei GitHub, veröffentlicht ist noch nichts; die Online-Abfrage nach Regelwerk-Paketen ist ausgeschaltet und lässt sich einschalten, und einen Online-Abruf der Indexwerte gibt es in Version 1.0 nicht (er kommt später und ist dann ausgeschaltet und einschaltbar). Die automatische Prüfung mit GitHub Actions und die Vorschläge von Dependabot sind vorgesehen, nicht erprobt. Entscheidungen stehen weiter aus zum Weg zum Quelltext und zur Stückliste für die Image-Basis (vor der ersten Veröffentlichung eines Images), zur Lizenz der Mustertexte (vor M7), zum Hersteller gegenüber der Deutschen Kreditwirtschaft, zur Regel für Beiträge Dritter (vor der ersten Veröffentlichung des Quelltexts), zur Pflege der Mustertexte und des Regelwerks samt Signatur, zum Umfang der Heizkosten in Stufe 1, zum Startjahr der Anlage V und zur Steuerkanzlei für den Probeimport. Offen bleibt auch, wer Pilotnutzer wird und welche Banken und Messdienste er mitbringt. Die Punkte sind in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md) gesammelt.

## Quellen

1. [Bundesbank: Verfahrensregeln SEPA-Überweisung (Anlage 3 Version 3.9 ab 05.10.2025)][1]
2. [Deutsche Bank: camt FactSheet][2]
3. [PyPI: lxml 6.2.1][3]
4. [PyPI: mt-940 5.1.3][4]
5. [Commerzbank: Umstellung von MT-Formaten auf camt in HBCI][5]
6. [PyPI: sepaxml 2.7.0 (Metadaten und Paketinhalt)][6]
7. [Commerzbank: ISO 20022, Änderungen der Adressformate][7]
8. [PyPI: fints 5.0.1 (Metadaten und Paketinhalt)][8]
9. [python-fints: Pull Request 199 (VoP)][9]
10. [python-fints: Tested banks][10]
11. [python-fints: Upgrading 3.x to 4.x (Produktregistrierung)][11]
12. [Maven Central: hbci4j-core 4.1.19 (JAR)][12]
13. [PyPI: factur-x 7.10 (Metadaten, Changelog, Paketinhalt)][13]
14. [Haufe: E-Rechnung, was Vermieter wissen müssen][14]
15. [KoSIT: Validator-Konfiguration XRechnung][15]
16. [PyPI: WeasyPrint 70.0 (Metadaten und Paketinhalt)][16]
17. [Debian-Paketverfolgung: weasyprint (70.0, Sicherheitshinweis zu 69.0)][17]
18. [WeasyPrint: Issue 671 (Speicherbedarf großer Dokumente)][18]
19. [OLG Brandenburg 6 U 50/09: Urheberrecht an Vertragsformularen][19]
20. [DATEV: Formatbeschreibung Header][20]
21. [PyPI: django-import-export 4.4.8 (Metadaten und Changelog)][21]
22. [PyPI: holidays][22]
23. [Destatis: Open Data GENESIS-Online, Schnittstelle und Lizenz][23]
24. [Statistik Berlin-Brandenburg: VPI-Revision erklärt (Basis 2025 ab Januar 2028)][24]
25. [Immoware24 Handbuch: Liegenschaften (ARGE-Versionen 3.05 bis 3.10)][25]
26. [LTO: BGH I ZR 113/20, Vertragsgenerator ist keine unzulässige Rechtsdienstleistung][26]
27. [LTO: LG Köln 33 O 35/19 zum Vertragsgenerator und zu Werbeaussagen][27]
28. [Ferner Alsdorf: Urheberrechtlicher Schutz von Allgemeinen Geschäftsbedingungen][28]
29. [anwalt24: BGH VIII ZR 10/92 vom 20.01.1993 (Mustermietvertrag)][29]
30. [GNU-Projekt: Liste der Lizenzen und ihre Vereinbarkeit mit der GPL][30]
31. [Debian: Lizenzangaben zu python-stdnum][31]

[1]: https://www.bundesbank.de/resource/blob/965758/29e758805a74a13eb51cfec4727a31f0/472B63F073F071307366337C94F8C870/2025-10-05-verfahrensregeln-sepa-ueberweisung-data.pdf
[2]: https://www.deutsche-bank.de/dam/deutschebank/de/shared/pdf/ub/camt_FactSheet.pdf
[3]: https://pypi.org/pypi/lxml/json
[4]: https://pypi.org/pypi/mt-940/json
[5]: https://www.commerzbank.de/service/umstellung-von-mt-formaten-auf-camt-formate-in-hbci/
[6]: https://pypi.org/pypi/sepaxml/json
[7]: https://www.commerzbank.com/ms/documents/en/iso20022-changes-to-address-formats.pdf
[8]: https://pypi.org/pypi/fints/json
[9]: https://github.com/raphaelm/python-fints/pull/199/files
[10]: https://python-fints.readthedocs.io/en/stable/tested.html
[11]: https://python-fints.readthedocs.io/en/stable/upgrading_3_4.html
[12]: https://repo1.maven.org/maven2/com/github/hbci4j/hbci4j-core/4.1.19/hbci4j-core-4.1.19.jar
[13]: https://pypi.org/pypi/factur-x/json
[14]: https://haufe.de/id/beitrag/e-rechnung-was-vermieter-wissen-muessen-HI16738255.html
[15]: https://github.com/itplr-kosit/validator-configuration-xrechnung
[16]: https://pypi.org/pypi/weasyprint/json
[17]: https://tracker.debian.org/weasyprint
[18]: https://github-redirect.dependabot.com/Kozea/WeasyPrint/issues/671
[19]: https://gerichtsentscheidungen.brandenburg.de/gerichtsentscheidung/13742
[20]: https://developer.datev.de/datev/platform/en/dtvf/formate/header
[21]: https://pypi.org/pypi/django-import-export/json
[22]: https://pypi.org/pypi/holidays/json
[23]: https://www.destatis.de/DE/Service/OpenData/genesis-api-webservice-oberflaeche.html
[24]: https://www.statistik-berlin-brandenburg.de/news/2026/verbraucherpreise-revision-erklaert
[25]: https://www.immoware24.de/wp-content/uploads/2025/01/7_Liegenschaften.pdf
[26]: https://www.lto.de/recht/juristen/b/bgh-urteil-izr11320-vertragsgenerator-smartlaw-keine-unzulaessige-rechtsdienstleistung-rak-hamburg-rdg-legal-tech
[27]: https://www.lto.de/recht/juristen/b/lg-koeln-urteil-33o3519-smartlaw-vertragsgenerator-legal-tech-modell-verboten-rdg
[28]: https://www.ferner-alsdorf.de/agb-urheberrecht-schutz-rechtsanwalt/
[29]: https://www.anwalt24.de/urteile/bgh/1993-01-20/viii-zr-10_92
[30]: https://www.gnu.org/l/license-list.html
[31]: https://sources.debian.org/src/python-stdnum/2.1-3/debian/copyright
