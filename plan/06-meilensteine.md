# Meilensteine

Teil des Umsetzungsplans, Übersicht in [Plan.md](../Plan.md). Stand: 22.12.2026. Es ist noch nichts umgesetzt.

## Das Wichtigste

- Der Plan besteht aus einer Phase 0 ohne Programmierung und danach aus 17 Meilensteinen mit den Kennungen M1 bis M17 in fester Reihenfolge. Er nennt weder Kalenderdaten noch Aufwand in Tagen; die Größenangaben sind relative Schätzungen.
- M1 bis M4 bauen die Plattform: Anmeldung, getrennte Datenbankrollen, Änderungshistorie, revisionssichere Ablage sowie Backup und Wiederherstellung. Das ist nach Schätzung grob ein Drittel des Gesamtumfangs und folgt direkt aus den Vorgaben des Auftraggebers.
- M5 bis M16 liefern die Fachfunktionen in zwölf Scheiben von den Stammdaten bis zur Heizkostenabrechnung. M17 ist die Auslieferung von Version 1.0 auf Django 6.2 LTS.
- Alle 46 Funktionen aus den Abschnitten „Stufe 1“ und „Plattform, Sicherheit und Datenschutz“ in `Features.md` sind genau einem Meilenstein zugeordnet.
- Drei Zwischenstände arbeiten mit echten Daten: die Plattform-Abnahme nach M4, Pilotstand A nach M11 (Mietenbuchhaltung) und Pilotstand B nach M14 (Betriebskostenabrechnung).
- Vor M1 stehen sechs Entscheidungen und Bestätigungen des Auftraggebers, drei Aufträge an Dritte (Fachkanzlei, Steuerberater, Datenschutzberatung), die Beschaffung von Testmaterial und sechs Vorab-Tests. Ein Vorab-Test ist ein Wegwerf-Versuch, dessen Code nicht ins Produkt übernommen wird.
- Die größten Risiken für die Reihenfolge sind fehlende Vertragstexte der Kanzlei zu M7, der selbst gebaute Kern der Änderungshistorie in M2, dessen Sperre die Massenläufe in M8 bremsen kann, und der Umfang von Stufe 1 für eine einzelne Person.

## Grundsätze

| Grundsatz | Bedeutung |
|---|---|
| Erst klären, dann bauen | Vor M1 wird nicht programmiert. Phase 0 endet mit bestätigten Entscheidungen des Auftraggebers, bestandenen Vorab-Tests und einer freigegebenen Entscheidungsliste. |
| Plattform vor Fach | M1 bis M4 liefern Anmeldung, Rollentrennung, Änderungshistorie, revisionssichere Ablage und Backup. Ab M2 ist jede neue Tabelle automatisch in der Änderungshistorie erfasst. Die automatische Prüfung, die bei jeder Codeänderung läuft, lässt keine Fachtabelle ohne Erfassung, Rechteeintrag, Einstufung des Personenbezugs und Aufnahme in den Export zu. |
| Senkrechte Scheiben | Jeder Meilenstein liefert etwas von der Datenbank bis zur Oberfläche Benutzbares. Er endet mit einer Abnahme auf einer frischen Installation aus dem Auslieferungspaket, nicht auf dem Entwicklungsrechner, und mit einer Vorführung beim Auftraggeber. |
| Eindeutige Zuordnung | Jede Funktion steht in genau einem Meilenstein, nämlich in dem, der ihren Hauptteil liefert. Erreicht sie den vollen Umfang von Stufe 1 erst später, nennt der spätere Meilenstein das als Abnahmekriterium, und die Funktion bleibt bis dahin auf ⚠️ mit Notiz. |
| Kleinster Umfang, der die Vorgabe erfüllt | Stufe 1 hat einen Mandanten (einen getrennt geführten Verwaltungsbestand), einen Buchungskreis, einen Betriebsweg (Docker Compose), Bank nur per Datei, kein Java, kein Portal und keinen E-Mail-Versand von Fachdokumenten. Was darüber hinausgeht, wird als eigene Zeile in `Features.md` geführt und nicht stillschweigend weggelassen. |
| Keine Sackgassen, aber nur im Datenmodell | Für Stufe 2 und 3 sind vorbereitet: Mandanten- und Buchungskreisspalte in allen Fachtabellen, Nutzerart Portal, Kettenkennung, formatneutrales Auszugsmodell, Schnittstelle Bankkanal, Steuerschlüssel an der Buchung und ein Personenkonto ohne Mietwissen. Dafür wird keine Oberfläche gebaut. |
| Rechenregeln getrennt von der Datenbank | Rechenregeln sind reine Funktionen mit Stichtag und ohne Datenbankzugriff. Rechtswerte sind Daten im Regelwerk mit Quelle und Gültigkeit. Freigegebene Ergebnisse speichern ihre Eingaben als Schnappschuss. |
| Fremdbibliotheken gekapselt | Jede Fremdbibliothek sitzt hinter genau einem eigenen Adaptermodul. Sie kommt erst in dem Meilenstein in das Lockfile (die Datei mit den exakt festgeschriebenen Paketversionen), der sie braucht. |
| Reihenfolge statt Termine | Die Meilensteine laufen für einen Einzelentwickler nacheinander von M1 bis M17. Die Spalte „Baut auf“ nennt die technischen Abhängigkeiten, damit eine Umstellung (zum Beispiel M12 vor M11) geprüft werden kann. Parallel laufen nur Aufträge an Dritte. |
| Messen statt schätzen | Jeder Meilenstein protokolliert Arbeitsspeicher und Laufzeiten auf zwei Referenzgeräten (ein ARM64-Gerät mit 2 GB RAM, ein x86-64-Gerät). Überschreitet ein Wert das Budget aus dem Mess-Test der Phase 0, wird das vor dem nächsten Meilenstein behoben. |
| Status sofort pflegen | `Features.md` wird nach jeder bearbeiteten Funktion im selben Änderungssatz aktualisiert. Der Entwickler schlägt den Status vor, der Auftraggeber bestätigt ✅ bei der Abnahme des Meilensteins. |

Die technische Basis ist festgelegt. Entwickelt wird auf Django 6.1.x (Stand der Planung: 6.1.4 vom 02.12.2026 [1]), Version 1.0 erscheint nur auf Django 6.2 LTS (erwartet April 2027). Python 3.14 ist die Basis, Python 3.15 läuft nur in der automatischen Prüfung mit; Django 6.1 unterstützt ab 6.1.3 die Python-Versionen 3.12 bis 3.15 [2]. PostgreSQL 18 ist festgeschrieben, PostgreSQL 19 wird mitgetestet; Django 6.2 verlangt mindestens PostgreSQL 16 [3]. Aus den Fachplänen übernommen und für dieses Dokument nicht nachgeprüft sind psycopg 3 mit Verbindungspool, `django-allauth` 65.23.3, `django-tasks-db` 0.12.x [4], WeasyPrint 70.0, restic 0.19.1 und Caddy in der neuesten Version 2.11.x, per Digest festgeschrieben. Alle Versionen werden beim Anlegen des Lockfiles erneut geprüft; Einzelheiten stehen in [01 Architektur und Datenmodell](01-architektur-und-datenmodell.md).

## Phase 0: Was vor M1 geklärt sein muss

Phase 0 enthält keine Programmierung am Produkt. Die zwischen den Fachplänen aufgelösten Widersprüche (unter anderem Python-Basis, Dienste und Datenbankrollen, Schlüsselpaket, Bank per Datei, E-Rechnung, Zahl der Ketten und Rollen) stehen als verbindliche Festlegungen in der Übersicht [Plan.md](../Plan.md) und werden hier nicht wiederholt. Phase 0 ist erst abgeschlossen, wenn diese Festlegungen als Entscheidungsliste freigegeben und die folgenden 16 Punkte erledigt sind. Die Vorab-Tests und ihre Risiken sind in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md) ausgeführt.

Die Tabelle verwendet einige Fachbegriffe. Ein Trigger ist eine Datenbankregel, die bei jeder Änderung einer Zeile automatisch mitläuft; ein Event-Trigger reagiert auf Änderungen am Schema. Die Kette ist die Form der Änderungshistorie: Jeder Eintrag enthält den Prüfwert (Hash) seines Vorgängers, sodass eine nachträgliche Änderung auffällt. Die Advisory-Sperre ist eine Sperre in PostgreSQL, mit der alle Schreibvorgänge an der Kette hintereinander gereiht werden. Der Kontext sind die Angaben zu Akteur, Quelle, Vorgang und Mandant, ohne die keine Transaktion schreiben darf. Die Laufzeitrolle ist die Datenbankrolle, unter der die Anwendung arbeitet (`hv_app` als Mitglied von `hv_laufzeit`); die Eigentümerrolle `hv_owner` führt nur Migrationen aus. Row-Level-Security ist ein Zeilenschutz von PostgreSQL, bei dem die Datenbank selbst nur die Zeilen des eigenen Mandanten herausgibt. Ein Prüfpunkt ist ein signierter Stand der Kette, der den Server verlässt.

Zur Anmeldung und Kryptografie: Der Pepper ist ein geheimer Schlüssel außerhalb der Datenbank, ohne den sich kein Passwort-Hash prüfen lässt. TOTP sind zeitabhängige Einmalcodes aus einer Authenticator-App, ein Passkey ist ein an ein Gerät gebundener Anmeldeschlüssel. Die Content Security Policy ist eine Vorgabe an den Browser, nur eigene Skripte auszuführen. ML-DSA-65 ist ein genormtes Signaturverfahren, das auch Angriffen mit Quantenrechnern standhalten soll. Das Schlüsselpaket ist die mit dem Programm `age` verschlüsselte Sammlung aller Geheimnisse, die für eine Wiederherstellung nötig sind. GoBD sind die Grundsätze der Finanzverwaltung zur ordnungsmäßigen elektronischen Buchführung und Aufbewahrung.

| Punkt | Warum zuerst | Erledigt wenn |
|---|---|---|
| 1. Entscheidung zum Passwortverfahren: Argon2id mit 64 MiB, 3 Durchläufen, Parallelität 1 und 256 Bit Ausgabe, Salt je Passwort, Pepper außerhalb der Datenbank, als Umsetzung der Vorgabe „Post-Quantum-Hashes“. | M1 baut das Verfahren ein, und ein späterer Wechsel betrifft alle gespeicherten Hashes. Einen genormten Post-Quanten-Passwort-Hash gibt es nicht, deshalb muss die Produktaussage vorab stimmen. | Die schriftliche Zustimmung liegt vor. Die Formulierung für `Features.md` ist festgelegt (Vorschlag: „quantenresistente Passwortspeicherung nach Stand der Technik“). |
| 2. Entscheidung zu Produktaussagen und Grenzen: „manipulationserkennende, nur anfügbare Historie; unterstützt GoBD-konformen Betrieb“ statt „unveränderbar“ oder „zertifiziert“. | Die Aussage bestimmt den Umfang von M2 bis M4 und verhindert ein falsches Sicherheitsversprechen. Gegen den Systemverwalter des Servers und den Datenbank-Superuser gibt es nur Erkennung über ausgelagerte Prüfpunkte; Lesezugriffe werden nach Kategorie protokolliert, nicht pauschal. | Der Auftraggeber hat die Formulierungen und die sechs benannten Grenzen aus [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md) bestätigt. |
| 3. Entscheidung zur Statusregel und zu den Schnittlinien von Stufe 1: Eine Funktion erhält ✅, wenn der im Meilenstein beschriebene Umfang abgenommen ist und der Rest als eigene Zeile mit ❌ abgespalten wird. | Ohne diese Regel bleiben viele Kernfunktionen dauerhaft auf ⚠️, und die Abnahmekriterien sind nicht eindeutig. Betroffen sind Bank (nur Dateiimport), Versand (nur Brief), Berichte (kein Excel, kein Bericht an fremde Eigentümer), Vertragserstellung (ohne Gewerbe und Zeitmiete), Import (nur CSV), Dokumentenablage (nur Upload im Browser) und Zwei-Faktor-Anmeldung (Pflicht für alle statt je Rolle). | Die Liste der Schnittlinien je Funktion ist bestätigt oder geändert. |
| 4. Entscheidung zu Mindesthardware und Betriebsweg: 2 GB RAM und 64 Bit als unterstütztes Minimum (1 GB wird nicht unterstützt), in Version 1.0 nur Docker Compose. | Die Entscheidung bestimmt Profile, Speicherlimits, Messziele und die Referenzgeräte für alle Abnahmen. | Die Zustimmung liegt nach dem Mess-Test vor. Zwei Referenzgeräte (ARM64 mit 2 GB RAM, x86-64-Mini-PC) stehen bereit. |
| 5. Entscheidung zur Produktlizenz und zum Verteilweg (quelloffen oder nicht, eigene Ablage für die Images). | Die Lizenz bestimmt die Nutzungsrechte an den Vertragstexten, die Mitverteilung der Schemadateien der Deutschen Kreditwirtschaft, die spätere Produktkennung für den Bankzugang und die zulässigen Abhängigkeiten. Sie muss vor dem Vertrag mit der Kanzlei stehen. | Die Lizenz ist festgelegt und in der Entscheidungsliste vermerkt. |
| 6. Annahmen bestätigen und Pilotumfeld benennen: Einzelentwickler, Größe der Installationen, mindestens ein Pilotnutzer mit seinen Banken, Messdiensten und Bundesländern. | Testmaterial, CSV-Profile, Feiertage und die Pilotstände hängen daran. | Die Liste liegt vor, und mindestens ein Pilotnutzer hat zugesagt, am besten der Auftraggeber mit eigenen Objekten. |
| 7. Fachkanzlei für Mietrecht beauftragen: Wohnraummietvertrag mit den Varianten Staffel und Index, Untermietvertrag, Garagen- und Stellplatzvertrag, schriftliches Recht zur Weiterverbreitung passend zur Lizenz und Pflegevereinbarung. Dazu die Durchsicht der Tabelle der Kündigungsfristen, des Mahnschreibens und des Aufbaus der Betriebskostenabrechnung. | Die Vorlaufzeit ist lang. Ohne geprüfte Texte ist die Kernfunktion Vertragserstellung nur ein Gerüst. | Der Auftrag ist vor M1 erteilt. Texte mit Prüfvermerk liegen spätestens zur Abnahme von M7 vor; sonst liefert M7 nur die Technik, und die drei Vertragsfunktionen bleiben ⚠️. |
| 8. Steuerberater einbinden: Kontenplan, Buchungsschema (Sollstellung, Vorauszahlungen, Kaution, Storno), Anlage-V-Zuordnung, Reichweite der GoBD für Privatvermieter. | Das Buchungsjournal ist ab M8 unveränderbar. Ein falsches Buchungsschema lässt sich danach nur über Storno und Migration korrigieren. | Die schriftliche Abnahme des Buchungsschemas liegt vor M8 vor, die der Anlage-V-Zuordnung vor M12. |
| 9. Datenschutzberatung einbinden: Aufbewahrungsklassen und Fristen (Verträge, Stammdaten nach Vertragsende, Zugriffsprotokoll, Nutzeraktivität), Anerkennung des verbleibenden Prüfwerts als Löschung, Historie je Nutzer als mögliche Beschäftigtenkontrolle. | Die Aufbewahrungsklasse ist ab M2 Bestandteil jedes Triggers. Die Fristwerte steuern den Löschlauf in M11. | Die Klassenstruktur mit dem Kennzeichen „harte Frist“ ist vor M2 bestätigt, die Fristwerte vor M11. |
| 10. Testmaterial beschaffen und anonymisieren: Kontoauszüge der Pilotbanken (camt.053, camt.052, MT940, CSV), zwei bis drei Abrechnungen von Messdiensten, zwei bis drei reale Betriebskostenabrechnungen mit allen Eingangsdaten als Referenzfälle. | Bankdialekte und Abrechnungsregeln lassen sich nur an echten Daten prüfen, und die Beschaffung dauert. | Die Kontoauszüge liegen vor M10 vor, die Abrechnungen vor M13, die Messdienst-Abrechnungen vor M15. Die Ablage liegt außerhalb eines öffentlichen Repositories. |
| 11. Vorab-Test Änderungshistorie mit einem Mini-Kern der Buchhaltung auf PostgreSQL 18: generischer Zeilentrigger, zwei Rollen, Abbruch ohne Kontext, Erfassung von `TRUNCATE` und Schemaänderungen, Kette mit Advisory-Sperre, Löschlauf von Anfang bis Ende, Summe-null-Prüfung, Nur-Anfügen, lückenlose Buchungsnummern unter Gleichzeitigkeit, Ausschluss-Constraints mit zwei Datumsspalten in Django-Migrationen. | Der Test bestimmt die Architektur. Die Kettensperre reiht alle Schreibvorgänge hintereinander; ist der Durchsatz untragbar, muss der Entwurf vor M2 geändert werden. | Ein Testprotokoll mit Messwerten auf dem Referenzgerät liegt vor: Sollstellung für 300 Verträge, 20 parallele Schreiber ohne Verklemmung, Adminabfrage auf 2 Mio. Einträgen. Daraus sind die Schwellen für M2 und M8 festgelegt. |
| 12. Vorab-Test Kontext und Transaktionen in Django 6.1.x: äußere Transaktion der Middleware mit `ATOMIC_REQUESTS` und Verbindungspool, die Abläufe von `django-allauth` und `django-tasks-db` unter der Regel „kein Schreiben ohne Kontext“, Absturzverhalten des Dienstes `worker`, Djangos Testlauf mit Eigentümer- und Laufzeitrolle, Row-Level-Security mit und ohne Kontext. | Ein Gutachten hat genau hier einen Sachfehler im Django-Entwurf gefunden. Jede spätere Zeile Code hängt an diesem Mechanismus. | Alle Abläufe laufen (Web, Anmeldung ohne Nutzer, Hintergrundaufgabe, Kommandozeile, Migration, Test). Entschieden ist, ob Row-Level-Security ab M2 aktiv ist oder nur vorbereitet wird. |
| 13. Vorab-Test Anmeldung: Sitzungs-Hash zusammen mit `allauth.usersessions`, die Abläufe von `django-allauth` (Pflicht zum zweiten Faktor, TOTP, Passkey, Wiederherstellungscodes, erneute Anmeldung, Admin-Anmeldung) unter durchsetzender Content Security Policy und ohne Mailserver, Passkeys mit öffentlichem Zertifikat und mit interner Zertifizierungsstelle, Rechteprüfung mit Objektbezug in Listen und Adminfläche. | Der Sitzungs-Hash greift in die Sitzungsverwaltung von Django ein. Ob Passkeys im Heimnetz zuverlässig funktionieren, ist unbelegt. | Das Testprotokoll liegt vor. Die Rückfallwege sind entschieden: eigenes Sitzungsmodell, TOTP als empfohlener Faktor im Heimnetz. |
| 14. Vorab-Test Kryptografie und unabhängiger Prüfer: ML-DSA-65 in den fertig gebauten Paketen von `cryptography` für amd64 und arm64, kanonische Darstellung in PL/pgSQL (der Programmiersprache innerhalb von PostgreSQL) gegen einen Python-Prüfer ohne Datenbank. | Die Quellen zu ML-DSA in den fertig gebauten Paketen widersprechen sich. Das Format der Prüfpunkte wird in M3 festgeschrieben. | Entschieden ist `cryptography` oder die Kommandozeile von OpenSSL ab 3.5. Der Prüfer rechnet einen Testbestand von 10.000 Einträgen bitgenau nach. |
| 15. Mess-Test Ressourcen auf beiden Referenzgeräten: Arbeitsspeicher je Dienst im Leerlauf, Dauer und Speicher von Argon2 bei parallelen Anmeldungen, WeasyPrint (erzeugt PDF aus HTML) mit 50 Dokumenten samt Prüfung des Archivformats PDF/A, das Sicherungsprogramm restic, `pg_dump`, Gunicorn gegen Granian. | Alle Speicherwerte der Fachpläne sind Schätzungen. Die Zusage „ressourcenschonend“ und die Mindesthardware brauchen Messwerte. | Die Messtabelle liegt vor. Mindesthardware, Argon2-Parameter und Speicherlimits je Dienst sind festgelegt. |
| 16. Vorab-Test Betrieb: Compose mit getrennten Einmal-Läufen und Geheimnissen als Dateien für Container ohne Root-Rechte, Backup und Wiederherstellung auf leerem Gerät nur mit Schlüsselpaket, `rest-server` im Nur-Anfügen-Modus, `pg_dump` und `pg_restore` mit Rollen, Triggern und Event-Triggern, Sprung von PostgreSQL 18 nach 19, hybrider Schlüsselaustausch mit Caddy, Lauf auf einem verbreiteten NAS-Modell. | Wiederherstellung und Hauptversionswechsel sind laut Gutachten die schwächste Stelle des Django-Entwurfs. Sie dürfen den Kern der Änderungshistorie nicht beschädigen. | Die Wiederherstellung auf leerem Gerät besteht die Kettenprüfung. Der Dienst `web` kann das Geheimnis der Eigentümerrolle nachweislich nicht lesen, und die ausgehandelte TLS-Gruppe ist aus dem Container feststellbar. |

Neben diesen Punkten braucht der Plan vor einzelnen Meilensteinen Antworten des Auftraggebers, die in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md) gesammelt sind. Vor M8 und M13 ist die Tageszählung bei anteiliger Miete und Abrechnung zu entscheiden (tatsächliche Tage oder 30-Tage-Monat), dazu die Rückfallregeln ohne Zwischenablesung und ohne Zahlungsdatum einer Rechnung. Vor M12 ist zu klären, ob PDF und CSV ohne Excel-Format genügen und was „Eigentümer-Reporting“ für Privatvermieter enthalten soll. Vor M14 ist zu klären, ob der Versand als Druck und Brief mit erfasstem Zugangsnachweis genügt. Offen ist außerdem, ob M16 zu Version 1.0 gehört, wer beauftragt und bezahlt (Kanzlei, Steuerberater, Datenschutzberatung, zweite Person für die Durchsicht des Sicherheitskerns), ob 12 Monate Aufbewahrung für das Zugriffsprotokoll in Ordnung sind und wer nach Version 1.0 Rechtsparameter, Indexwerte, Anlage-V-Zuordnung und Vertragsvorlagen pflegt.

## Übersicht aller Meilensteine

Die Größe ist eine relative Schätzung ohne Beleg (mittel, groß, sehr groß) und keine Zeitangabe. Die Funktionsnamen sind wörtlich aus `Features.md` übernommen und durch Semikolon getrennt.

| Kennung | Titel | Größe | Baut auf | Funktionen aus `Features.md` |
|---|---|---|---|---|
| M1 | Grundgerüst, Rollentrennung und Anmeldung | groß | Phase 0 | Passwortspeicherung mit eigenem Salt je Nutzer; Zwei-Faktor-Anmeldung |
| M2 | Änderungshistorie | sehr groß | M1 | Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar |
| M3 | Revisionssichere Speicherung: Prüfpunkte, Zweitgerät-Prüfung, Dokumentenarchiv | groß | M2 | Revisionssichere Speicherung |
| M4 | Backup, Wiederherstellung und Einrichtungsassistent | groß | M3 | Revisionssichere Backups mit Wiederherstellung |
| M5 | Stammdaten und Akten | groß | M4 | Hierarchische Objektstruktur; Stellplätze und Garagen als eigene Einheiten; Flächenverwaltung mit Flächenarten und Historie; Zentrale Kontaktverwaltung mit Rollen; Zählerverwaltung mit Ablesehistorie; Strukturierte Dokumentenablage |
| M6 | Vertragsakte | mittel | M5 | Mietvertragsakte mit Konditionshistorie; Staffelmiete |
| M7 | Vorlagen, PDF und Vertragserstellung | sehr groß | M6, M3 | Vorlagen und Serienbriefe; Mietvertrag aus Vorlagen erstellen; Untermietvertrag erstellen; Garagen- und Stellplatzvertrag erstellen; Kündigungserfassung mit Fristberechnung; Indexmiete |
| M8 | Buchhaltungskern, Sollstellung und Mieterkonto | sehr groß | M6, M7, M3 | Buchführungsart je Buchungskreis; Automatische Sollstellung; Mieterkonto mit Verrechnungslogik; Offene-Posten-Verwaltung |
| M9 | Kaution und Mahnung | mittel | M8, M7 | Kautionsverwaltung; Mahnung aus dem Mieterkonto |
| M10 | Kontoauszug-Import und Zahlungsabgleich | groß | M8, M9 | Bankanbindung und Umsatzabruf; Automatischer Zahlungsabgleich |
| M11 | Datenübernahme, Vollexport und Löschkonzept (Pilotstand A) | groß | M9, M10 | Import von Stammdaten und Buchungen; Vollständiger Export und Anbieterwechsel; Löschkonzept mit Fristen und Sperrung |
| M12 | Kostenbelege, Anlage V und Berichte | groß | M8, M10, M5 | Eingangsrechnungsbuch mit Umlagezuordnung; Kostenartenkatalog nach § 2 BetrKV; Anlage-V-Auswertung je Objekt; Standardberichte und Eigentümer-Reporting |
| M13 | Betriebskostenabrechnung: Rechenkern | groß | M12, M6, M5 | Umlagevereinbarung je Mietvertrag; Konfigurierbare Umlageschlüssel; Periodengerechte Abgrenzung; Taggenaue Abrechnung bei Mieterwechsel; Leerstand als eigene Abrechnungspartei |
| M14 | Abrechnung freigeben, Dokument, Frist und Versand (Pilotstand B) | mittel | M13, M7 | Abrechnungsdokument mit Mindestangaben; Überwachung der Abrechnungsfrist; Versand mit Zugangsdokumentation |
| M15 | Heizkosten: Übernahme vom Messdienst, § 6a und CO2 | mittel | M14, M12 | Pflichtangaben nach § 6a HeizkostenV; CO2-Kostenaufteilung |
| M16 | Eigene Heizkostenberechnung | groß | M15 | Heizkostenabrechnung |
| M17 | Auslieferung 1.0 | groß | M4, M11, M14, M15, M16; Django 6.2 LTS ist erschienen | Self-Hosted-Betrieb mit geringem Ressourcenbedarf |

Die Reihenfolge der Fachscheiben ist eine Planungsentscheidung. Der Plan liefert Anlage V und Berichte (M12) vor der Betriebskostenabrechnung (M13, M14). Soll die Abrechnung Vorrang haben, lassen sich wegen der Abhängigkeit von M13 nur die Anlage-V-Auswertung und die Berichte nach hinten legen, denn Kostenbelege und Kostenartenkatalog aus M12 braucht M13. Version 1.0 verschiebt sich nach Einschätzung des Plans vor allem durch M7, M8 und M16.

## Die Meilensteine im Einzelnen

Jeder Abschnitt nennt Ziel, Funktionen, technische Arbeiten, Abnahmekriterien und Hauptrisiken. Ein Kriterium, das mit „Umfang in Stufe 1“ beginnt, nennt, was bewusst nicht enthalten ist. Namen in Schreibmaschinenschrift sind Dienste, Datenbankrollen, Befehle, Pakete oder Django-Apps. Die technischen Einzelheiten stehen für M1 in [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md), für M2 und M3 in [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md), für M4 und M17 in [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md) und für M5 bis M16 in [05 Fachbausteine und Dateiformate](05-fachbausteine-und-dateiformate.md).

### M1 Grundgerüst, Rollentrennung und Anmeldung

- **Ziel:** Ein Betreiber installiert das Auslieferungspaket mit einem Befehl, legt das erste Konto an und meldet sich mit Passwort und zweitem Faktor an. Die Datenbankrollen sind getrennt, die automatische Prüfung und die Leitplanken stehen. Es gibt noch keine Fachfunktion.
- **Funktionen:** Passwortspeicherung mit eigenem Salt je Nutzer; Zwei-Faktor-Anmeldung.
- **Technische Arbeiten:**
  - Repository, Lockfile mit Prüfsummen (Werkzeug `uv`) und ein Anwendungs-Image auf Python 3.14 für amd64 und arm64. Die automatische Prüfung umfasst `ruff`, `pytest-django` gegen PostgreSQL 18 und 19, `pip-audit`, Djangos `check --deploy`, einen Schichtenvertrag mit `import-linter` und die Prüfung der HTML-Vorlagen auf eingebettete Skripte.
  - Compose-Paket mit `db` (PostgreSQL 18, Sparprofil für Geräte mit 2 GB RAM), dem Einmal-Lauf `db-pflege` (als Superuser: Rollen anlegen, Kodierung UTF-8, Verbindungsrecht entziehen), dem Einmal-Lauf `migrate` (als `hv_owner`), `web` (Gunicorn mit Threads, WhiteNoise für statische Dateien, Anmeldung an der Datenbank als `hv_app`) und optional `caddy` (TLS 1.3; Betriebsarten öffentlich, interne Zertifizierungsstelle, vorhandener Proxy). Geheimnisse liegen nur als Dateien je Dienst vor; die Container laufen ohne Root-Rechte, schreibgeschützt und mit Speicherlimit.
  - Befehl `hv init` (Hostname, TLS-Betriebsart, Geheimnisse, Schlüsselbund, Schlüsselpaket mit `age`) und Selbstprüfung beim Start mit Abbruch. Apps `kern` (Mandant, Basisklasse mit Mandantenspalte, Arbeitskontext) und `nutzer` (eigenes Nutzermodell ab der ersten Migration, Anmeldung mit E-Mail-Adresse, Nutzerart intern oder Portal); genau ein Mandant entsteht per Datenmigration.
  - Kontext-Middleware: äußere Transaktion um jede Anfrage mit transaktionslokalen Werten für Akteur, Quelle, Vorgang, Sitzungs-Hash und Mandant. Dieselbe Funktion gilt für die Kommandozeile, und eine Stilprüfung verbietet das sitzungsweite Setzen dieser Werte.
  - Anmeldung: Hasher-Klasse `argon2id_p1` mit Unicode-Normalisierung NFKC, Pepper als HMAC-Schlüssel, Begrenzung gleichzeitiger Berechnungen und Kalibrierbefehl; Passwortregeln (12 Zeichen, lokale Sperrliste, kein Wechselzwang). `django-allauth` mit den Teilen `account`, `mfa` und `usersessions`: Pflicht zum zweiten Faktor, TOTP, Passkeys, einmalig angezeigte Wiederherstellungscodes, erneute Anmeldung vor heiklen Aktionen, Admin-Anmeldung über denselben Weg, Einrichtungslink statt Admin-Passwort, Ratenbegrenzung über den Datenbank-Cache, Sitzungs-Hash, Sitzungsgrenzen von 30 Minuten und 12 Stunden, Notbefehl zum Zurücksetzen des zweiten Faktors.
  - Feldverschlüsselung als Modellfeld (AES-256-GCM) samt Anschluss an `django-allauth`, durchsetzende Content Security Policy, Sicherheits-Header, Cookies mit dem Präfix `__Host-`, Protokolldateien ohne Personenbezug, zwei Adressen für die Zustandsabfrage. Vier feste Rollen, Rollenzuweisung mit optionalem Objektbezug, Rechteprüfung und ein Baustein für Ansichten. Einrichtungsassistent Teil 1: Selbstprüfung, Admin-Konto, zweiter Faktor, Bestätigung des Schlüsselpakets über den Prüfcode.
- **Abnahmekriterien:**
  - Auf einem frischen Gerät mit Docker führt `hv init` ohne manuelle Dateibearbeitung bis zur Anmeldung mit TOTP und mit Passkey. Ohne zweiten Faktor ist keine interne Seite erreichbar (Test über alle Adressen der Anwendung).
  - Jeder Passwort-Hash in der Datenbank beginnt mit `argon2id_p1`, enthält die Parameter `m=65536`, `t=3`, `p=1` und einen je Konto verschiedenen Salt; ohne Pepper-Datei lässt sich kein Hash prüfen. Kein Datenbankwert gleicht dem Sitzungs-Cookie, und kein TOTP-Geheimnis steht im Klartext in der Datenbank (Suche im Text eines `pg_dump`).
  - `web` startet nicht, wenn `hv_app` Superuser ist oder ein Datenbankobjekt besitzt. `hv_app` kann weder Schemaänderungen noch `TRUNCATE` ausführen, und der Container `web` kann die Geheimnisse der Eigentümerrolle und des Superusers nicht lesen.
  - Die Dauer von Argon2 liegt auf dem Referenzgerät im Ziel von 250 bis 500 ms oder die Abweichung ist begründet; fünf gleichzeitige Anmeldungen überschreiten das Speicherlimit von `web` nicht. Die TLS-Prüfung gegen den mitgelieferten Caddy zeigt den hybriden Schlüsselaustausch X25519MLKEM768, und alle Anmeldeabläufe laufen ohne Verstoß gegen die Content Security Policy (Test im Browser).
  - Die automatische Prüfung ist auf PostgreSQL 18 und 19 fehlerfrei; der Arbeitsspeicher aller Dienste im Leerlauf ist gemessen und protokolliert.
- **Hauptrisiken:** Sitzungs-Hash oder Pflicht zum zweiten Faktor vertragen sich nicht mit `django-allauth`; der Rückfall ist ein eigenes Sitzungsmodell. Passkeys funktionieren im Heimnetz nicht zuverlässig, und ein Wechsel des Hostnamens entwertet sie. Verlorene Faktoren sperren den Betreiber aus, deshalb muss der Notbefehl von Anfang an getestet sein. Viel Infrastruktur ohne sichtbaren Fachnutzen verleitet zu Zusatzumfang; alles außerhalb der Liste wird verschoben.

### M2 Änderungshistorie

- **Ziel:** Jede Änderung an jeder Tabelle wird in derselben Transaktion mit Nutzer protokolliert, ist nur anfügbar und verkettet und lässt sich in der Adminfläche je Nutzer und je Datensatz einsehen. Ab hier ist jede neue Tabelle automatisch erfasst.
- **Funktionen:** Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar.
- **Technische Arbeiten:**
  - App `protokoll` mit dem gleichnamigen Datenbankschema: Kette, Kopf, Nutzlast, Löschlauf, Löschposition und Aufbewahrungsklasse, ausgeliefert als versionierte SQL-Dateien über Django-Migrationen.
  - Generischer Zeilentrigger, der mit den Rechten seines Eigentümers läuft und immer aktiv ist, mit Schlüssel-, Ignorier- und Maskenlisten; dazu ein Trigger für `TRUNCATE`, Schutztrigger auf den Kerntabellen, ein Event-Trigger für Schemaänderungen und ein Schema-Fingerabdruck. Die Anfügefunktion arbeitet mit Advisory-Sperre, lückenloser Folgenummer, kanonischer Darstellung und gesalzenen Prüfwerten. Für die Laufzeitrolle bricht sie ohne Kontext ab; Schreibvorgänge während der Anmeldung laufen unter dem festen Akteur „Anmeldung“.
  - Ein Abgleichbefehl der App `protokoll` als letzter Schritt jedes Migrationslaufs (Trigger, Rechtematrix als Soll-Liste der Datenbankrechte je Rolle und Tabelle, je nach Vorab-Test Row-Level-Security, Fingerabdruck). Die Ausnahmeliste ist eine Konstante im Code mit Begründung; die Vollständigkeit wird in der automatischen Prüfung und beim Start geprüft.
  - Zugriffs- und Sicherheitsprotokoll als zweite Kette: Signale von `django-allauth` und Django, und die Middleware sammelt Zugriffsereignisse und schreibt sie vor dem Abschluss der Transaktion. Redaktionsfunktion (Entfernen von Inhalten nach Fristablauf) mit eigener Fristprüfung und der Prüfregel „Inhalt vorhanden oder protokolliert gelöscht“; hier entstehen nur Mechanik und Tests, der Löschlauf über Fachdaten folgt in M11.
  - Schreibgeschützte Adminansichten: Liste, Feldvergleich alt gegen neu, Gruppierung nach Vorgang, Reiter „Verlauf“ am Datensatz, „Alle Änderungen dieses Nutzers“, Filter, Blättern über die Folgenummer, Export als Prüfpaket, getrennte Rechte für Historie und Inhalte. Dazu Zeitlimits je Rolle (Sperren, Anweisungen, offene Transaktionen), der unabhängige Prüfer als einzelne Python-Datei und die Kettenprüfung zunächst als Befehl.
- **Abnahmekriterien:**
  - Erfassungstest: `save`, `update()`, `bulk_create`, `bulk_update`, `delete()`, direktes SQL und `COPY` erzeugen je Zeile genau einen Eintrag mit richtigem Akteur. Änderungen an Nutzern, Rollen, Rechten und Faktoren sind enthalten; der Passwort-Hash erscheint nur als „geändert“.
  - Negativtests als Laufzeitrolle schlagen fehl: Schreiben ohne Kontext, `UPDATE` und `DELETE` am Protokoll, `TRUNCATE`, Schemaänderung, Redaktion vor Fristende. Vollständigkeitstest: Jede Tabelle hat beide Trigger im Modus „immer“ oder steht mit Begründung auf der Ausnahmeliste; die Anwendung startet nicht, wenn eine Tabelle fehlt.
  - Die Kettenprüfung erkennt in Tests geänderte Nutzlast, gelöschtes Glied, vorzeitig entfernte Nutzlast und abgeschalteten Trigger. Der unabhängige Prüfer kommt bitgenau auf dieselben Prüfwerte.
  - Adminfläche: Der Filter nach Nutzer und Zeitraum liefert auf 2 Mio. Einträgen die erste Seite innerhalb der im Vorab-Test festgelegten Schwelle. Jeder Aufruf erzeugt ein Zugriffsereignis; Anlegen, Ändern und Löschen sind nicht möglich.
  - Alle Anmeldeabläufe aus M1 laufen weiter, auch Passwort-Rücksetzung und verbrauchter Wiederherstellungscode. Ein Lasttest mit 20 parallelen Schreibanfragen endet ohne Verklemmung; der Durchsatz ist protokolliert.
- **Hauptrisiken:** Der Kern ist sicherheitskritischer Eigenbau in PL/pgSQL; ein Fehler blockiert jeden Schreibvorgang oder erzeugt eine falsche Kette. Die Kettensperre reiht alle Schreibtransaktionen hintereinander, sodass eine hängende Anfrage alle anderen blockiert. Die Regel „kein Schreiben ohne Kontext“ trifft fremde Pakete (`django-allauth`, Aufgabenwarteschlange, Aufräumbefehle). Ist die Masken- oder Ausnahmeliste falsch gepflegt, landen Geheimnisse im Protokoll oder eine Tabelle bleibt unerfasst.

### M3 Revisionssichere Speicherung: Prüfpunkte, Zweitgerät-Prüfung, Dokumentenarchiv

- **Ziel:** Kettenstände verlassen signiert den Server und lassen sich von einem zweiten Gerät prüfen. Dateien liegen unveränderbar unter ihrem Prüfwert im Archiv. Hintergrundaufgaben und Zeitsteuerung laufen.
- **Funktionen:** Revisionssichere Speicherung.
- **Technische Arbeiten:**
  - Dienst `worker` mit `django-tasks-db` hinter einem eigenen Modul, Kontext für jede Aufgabe, Planer mit Plantabelle und Nachholen verpasster Läufe, Lebenszeichen; App `betrieb`.
  - Prüfpunkt als kleine Textdatei mit zwei getrennten Signaturen (Ed25519 und ML-DSA-65). Die Schlüssel liegen nur im `worker`, und die Datenbank nimmt nur Prüfpunkte an, die zu ihrem Kettenstand passen. Dazu kommen der Export der Kettensegmente und eine Sammelmail an den Betreiber, sofern ein Mailserver eingerichtet ist.
  - Eigenständiges Prüfskript für das zweite Gerät mit eigener Sammlung gesehener Prüfpunkte, Anleitung für Laien, Eintrag der Zweitgerät-Prüfung und Warnung nach 35 Tagen.
  - App `dokumente`: Ablage unter dem SHA-256-Prüfwert, Schreiben über eine temporäre Datei ohne Überschreiben, Inhalts- und Versionstabelle nur anfügbar, Dokumentart mit Aufbewahrungsklasse, Sperrvermerk, Löschung als eigenes Ereignis. Upload-Prüfung (Erlaubnisliste je Zweck, Dateianfang, Größe); Auslieferung nur über eine Ansicht mit Rechteprüfung, als Anhang, mit Sandbox-Richtlinie und Zugriffsereignis.
  - Rechteklasse „nur anfügen“ in der Rechtematrix (in M8 für Buchungen genutzt) und Aufbewahrungsklassen als Daten. Tägliche Kettenprüfung, Archiv-Prüflauf über ein Siebtel der Dateien je Tag, Statusleiste und Warnbanner in der Adminfläche, Schaltfläche „Kette prüfen“. Nicht enthalten sind Zeitstempel nach RFC 3161; das Format der Prüfpunkte sieht den Anhang vor.
- **Abnahmekriterien:**
  - Täglich sowie vor und nach jeder Migration entsteht ein Prüfpunkt mit zwei gültigen Signaturen; die Datenbank lehnt einen Prüfpunkt mit falschem Prüfwert ab. Die Adminfläche warnt, wenn der letzte Prüfpunkt älter als 26 Stunden ist oder kein externer Anker eingerichtet ist.
  - Manipulationsprobe: Als Superuser werden Trigger abgeschaltet, eine Zeile geändert und die Kette neu versiegelt; das Prüfskript auf dem zweiten Gerät meldet die Abweichung gegen einen älteren Prüfpunkt. Eine unbeteiligte Person führt die Zweitgerät-Prüfung allein nach der Anleitung aus (Protokoll).
  - Ein zweiter Upload gleichen Inhalts erzeugt keine zweite Datei; Überschreiben und Löschen durch die Laufzeitrolle scheitert; eine fehlende oder veränderte Datei wird vom Prüflauf gemeldet; ein Abruf ohne Recht ergibt den Statuscode 403 und ein Zugriffsereignis. Die Laufzeitrolle hat auf Nur-Anfüge-Tabellen weder `UPDATE` noch `DELETE` (Test der Rechtematrix).
  - Nach einem Absturz des `worker` mitten in einer Aufgabe wird die Aufgabe erkannt und nicht doppelt ausgeführt.
- **Hauptrisiken:** ML-DSA ist in den fertig gebauten Paketen von `cryptography` nicht nutzbar; der Rückfall ist die Kommandozeile von OpenSSL. `django-tasks-db` trägt eine Versionsnummer 0.x und hat laut Fachplan einen einzelnen Betreuer; der Rückfall ist eine eigene Aufgabentabelle. Prüft der Betreiber nie vom zweiten Gerät, ist die Kette gegen den Systemverwalter des Servers wertlos. Die Signaturschlüssel liegen auf demselben Server wie die Daten.

### M4 Backup, Wiederherstellung und Einrichtungsassistent

- **Ziel:** Es gibt eine tägliche verschlüsselte Sicherung an zwei Ziele, davon eines nur anfügbar, eine Wiederherstellung mit einem Befehl auf einem leeren Gerät und einen automatischen Wiederherstellungstest. Damit ist die Plattform vollständig (Plattform-Abnahme).
- **Funktionen:** Revisionssichere Backups mit Wiederherstellung.
- **Technische Arbeiten:**
  - Backup-Aufgabe im `worker`: Prüfpunkt, Datenbankabzug mit exportiertem Snapshot (Custom-Format, unkomprimiert, Rolle `hv_backup`), Referenzdatei der Rollen, signiertes Manifest, Übertragung mit restic an ein lokales und ein externes Ziel. Sicherung vor jeder Migration; `hv update` in einfacher Form (Sicherung, Migration, Abgleich, Selbstprüfung).
  - Zweites Paket „Backup-Gegenstelle“: `rest-server` im Nur-Anfügen-Modus mit eigenem Wartungslauf (nur zeitbasierte Aufräumregeln, Teilprüfung, Alarm nach 48 Stunden). Die schwächere Variante arbeitet mit zwei Wechselplatten und gelber Warnung.
  - Befehl `hv restore` auf frischem Gerät nur mit Schlüsselpaket und Passphrase; zweiseitige Anleitung „ohne die App“ mit restic, `age` und `pg_restore`. Monatlicher Wiederherstellungstest in eine Wegwerf-Datenbank (Rolle `hv_restoretest`): Signatur, Zeilenzahlen, Kette, Schema-Fingerabdruck, 200 Dokument-Prüfwerte; rotierende Prüfung des Sicherungsbestands.
  - Warnschwellen mit Banner und E-Mail, nicht wegklickbare Dauerwarnung ohne externes Nur-Anfügen-Ziel, Befehl `hv doctor`, Diagnoseseite. Einrichtungsassistent Teil 2: Backup-Ziele mit Erstbackup und Mini-Wiederherstellung, Mailserver mit Testmail, Betreiber-Checkliste (Datenträgerverschlüsselung, zweites Gerät). Schlüsselrotation für Feldschlüssel, `SECRET_KEY` und Pepper-Nachfolger mit Pflicht zu einem neuen Schlüsselpaket über `hv keys export`.
- **Abnahmekriterien:**
  - Von Anfang bis Ende in der automatischen Prüfung und einmal auf dem Referenzgerät: Installation, Testdaten, Backup, Gerät löschen, `hv restore` auf leerem Gerät nur mit Schlüsselpaket. Danach sind Kette, Zeilenzahlen, Dokument-Prüfwerte und die Anmeldung mit dem vorhandenen zweiten Faktor in Ordnung. Auch die Wiederherstellung von Hand nur mit restic, `age` und `pg_restore` gelingt nach der Kurzanleitung (Protokoll).
  - Mit dem Zugang des gesicherten Servers lassen sich Sicherungen auf dem externen Ziel weder löschen noch überschreiben; der Versuch wird abgewiesen.
  - Der Monatstest läuft automatisch und zeigt sein Ergebnis in der Adminfläche; ein künstlich beschädigter Datenbankabzug und ein fehlendes Dokument werden rot gemeldet. Warnungen erscheinen bei: Backup älter als 26 Stunden, Test älter als 35 Tage, kein externes Ziel, lokales Ziel auf demselben Datenträger, Schlüsselpaket noch auf dem Server.
  - Backup und Wiederherstellungstest laufen im Sparprofil auf dem Referenzgerät mit 2 GB RAM ohne Speicherabbruch (Messprotokoll). Nach einer Rotation des Feldschlüssels sind alle verschlüsselten Felder lesbar, und die Wiederherstellung mit dem neuen Schlüsselpaket gelingt.
- **Hauptrisiken:** Der Betreiber richtet nie ein externes Ziel ein oder verliert das Schlüsselpaket. Der Monatstest ist fehlerfrei, aber das ausgelagerte Schlüsselpaket ist veraltet oder die Passphrase vergessen. Selten benutzter Betriebscode (Wiederherstellung, Rotation) bricht unbemerkt; deshalb läuft der vollständige Ablauf in der Prüfung jeder Auslieferung. restic und der Wiederherstellungstest brauchen mehr Arbeitsspeicher als geschätzt.

### M5 Stammdaten und Akten

- **Ziel:** Objekte, Einheiten, Personen, Zähler und Dokumente lassen sich anlegen, mit Stichtagswerten pflegen und Akten zuordnen. Die Bedienmuster der Fachoberfläche stehen.
- **Funktionen:** Hierarchische Objektstruktur; Stellplätze und Garagen als eigene Einheiten; Flächenverwaltung mit Flächenarten und Historie; Zentrale Kontaktverwaltung mit Rollen; Zählerverwaltung mit Ablesehistorie; Strukturierte Dokumentenablage.
- **Technische Arbeiten:**
  - `kern`: Wertobjekte Zeitraum und Geld, eine einzige Rundungsfunktion, Verteilungsrechner nach dem Größte-Reste-Verfahren, Nummernkreis, Feldregister (das Verzeichnis, das jedes Datenfeld nach Personenbezug einstuft) mit dem Test „jedes Feld eingestuft“. Grundgerüst der App `regelwerk` als vorgezogener Teil der Soll-Funktion „Versioniertes Regelwerk für Rechtsparameter“: Parameter mit Geltungsbereich und Gültigkeit, wiederholbarer Ladebefehl, Zugriffsfunktion, die bei fehlendem Wert abbricht.
  - `personen`: Person (natürlich, juristisch), Adressen und Kontaktwege mit Gültigkeit, Bankverbindung mit verschlüsselter IBAN, Blindindex (ein Suchwert, über den sich die IBAN finden lässt, ohne dass sie im Klartext gespeichert ist) und maskierter Anzeige.
  - `objekte`: Objekt, Gebäude, Einheit einschließlich Stellplatztypen und Zimmer als Untereinheit, Bezugsgrößen mit Gültigkeit und Ausschluss-Constraint (eine Datenbankregel gegen überlappende Zeiträume), Vertragsfläche getrennt von tatsächlicher Fläche, Eigentumsverhältnis, Bundesland und Gebietskennzeichen. `zaehler`: Messstelle, Gerät mit Gerätewechsel, Ablesungen, Verbrauchsermittlung als reine Regel. `akten`: Mehrfachzuordnung von Dokumenten zu Objekt, Einheit und Person mit Dokumentart und Schlagworten.
  - `oberflaeche`: Grundlayout, Navigation, Listen mit Suche und Filter, Formularmuster „Korrigieren“ gegen „Ändern ab Datum“, die Bibliothek htmx 2.x lokal ausgeliefert, deutsches Zahlen- und Datumsformat, Sichtbereich „sichtbar für Nutzer“ je Modell; ein Buchungskreis entsteht per Datenmigration.
- **Abnahmekriterien:**
  - Ein Objekt mit Gebäude, Wohnungen, Garage, Tiefgaragenstellplatz und Zimmer als Untereinheit lässt sich anlegen; der Stellplatz ist eine eigene Einheit mit Typ und Nummer. Nach einer Änderung der Wohnfläche ab Datum liefert die Stichtagsabfrage den alten oder den neuen Wert; überlappende Zeiträume lehnt die Datenbank ab.
  - Eine Person wird einmal angelegt und als Eigentümer verknüpft. Die IBAN steht weder im `pg_dump` noch im Protokoll im Klartext; die Suche nach der IBAN findet die Person; den Klartext sieht nur, wer das Recht hat, und der Abruf wird protokolliert.
  - Zähler mit Ablesungen und Gerätewechsel: Der Verbrauch über den Wechsel stimmt mit einem von Hand gerechneten Beispiel. Ein Dokument lässt sich hochladen, Objekt und Person zuordnen und über Dokumentart und Schlagwort finden; ein Nutzer ohne Objektrecht sieht weder Objekt noch Dokument.
  - Jeder Datensatz zeigt den Reiter „Verlauf“ mit Nutzer; Vollständigkeitstest und Feldregister-Test sind fehlerfrei. Der Eigenschaftstest der Verteilung (ein Test, der eine Regel mit vielen zufällig erzeugten Eingaben prüft) zeigt: Summe der Teile gleich Gesamtbetrag, Abweichung je Teil unter einem Cent.
  - Umfang in Stufe 1: Upload nur über den Browser, keine Ordnerbäume, kein Merkmalskatalog. Die Rollen Mieter und Bürge erscheinen mit M6, die Rolle Interessent erst mit dem Vermietungsprozess.
- **Hauptrisiken:** Die Bedienmuster werden in allen späteren Masken wiederverwendet, Fehler vervielfachen sich also. Ausschluss-Constraints mit Datumsbereichen verhalten sich in Migrationen anders als erwartet. Stammdaten werden überfrachtet (Ausstattung, Zustand); alles ohne Abnehmer in Stufe 1 bleibt draußen.

### M6 Vertragsakte

- **Ziel:** Wohnraum-, Untermiet- und Stellplatzverträge sind als Datenbestand mit Parteien, Gegenständen und Konditionshistorie geführt. Die Stichtagswerte steuern später die Sollstellung.
- **Funktionen:** Mietvertragsakte mit Konditionshistorie; Staffelmiete.
- **Technische Arbeiten:**
  - `vertraege`: Vertrag (Wohnraum, Untermiete, Stellplatz oder Garage; Gewerbe nur reserviert) mit eigener Seite, optionalem Hauptvertrag und Stellplatzmodus, Parteien mit Gültigkeit (mehrere Mieter, Bürge), Vertragsgegenstände und Belegung. Der Vertrag wird weiteres Zuordnungsziel der Akte; die Rollen Mieter, Bürge und Untermieter an der Person ergeben sich aus den Beziehungen.
  - Konditionen als Gültigkeitszeilen je Mietbestandteil (Nettokaltmiete, Vorauszahlungen, Stellplatz, Zuschläge) mit Forderungsart aus dem Regelwerk; Überschneidungsverbot je Einheit und Überlassungsebene. Staffelplan als Geldbeträge mit Stichtag und Mindestabstand aus dem Regelwerk; Staffeln erzeugen Konditionszeilen.
  - Kautionsvereinbarung (Art, Höhe, Raten) als Stammdaten am Vertrag; die Buchungen folgen in M9. Warnregeln: getrennter Stellplatzvertrag auf demselben Grundstück, Kautionsobergrenze bei Wohnraum und Untermiete.
- **Abnahmekriterien:**
  - Wohnraumvertrag mit zwei Mietern, Stellplatz als Vertragsgegenstand und Konditionsänderung ab Datum: Die Stichtagsabfrage liefert für jeden Monat die richtigen Bestandteile. Der Verlauf zeigt jede Konditionsänderung mit Nutzer und Wirksamkeitsdatum.
  - Zwei sich überschneidende Verträge für dieselbe Einheit lehnt die Datenbank ab; Wohnung und Zimmer derselben Wohnung gleichzeitig lehnt die Anwendung ab. Ein Untermietvertrag mit Bezug auf den Hauptvertrag und ein eigenständiger Stellplatzvertrag sind anlegbar; die Kautionsgrenze wird bei Wohnraum und Untermiete geprüft, beim eigenständigen Stellplatz nicht.
  - Ein Staffelplan mit Abstand unter einem Jahr wird abgelehnt; ein gültiger Plan ergibt die Sollmiete je Monat laut Referenztabelle. Die Person zeigt die Rolle Mieter; damit ist „Zentrale Kontaktverwaltung mit Rollen“ im Umfang von Stufe 1 vollständig.
- **Hauptrisiken:** Das eine Vertragsmodell trägt Untermiete, gekoppelte Stellplätze oder später Gewerbe nicht sauber. Nutzer verwechseln „Korrigieren“ und „Ändern ab Datum“ und verfälschen die Historie.

### M7 Vorlagen, PDF und Vertragserstellung

- **Ziel:** Aus den Vertragsdaten entstehen Mietvertrag, Untermietvertrag und Garagen- oder Stellplatzvertrag als archivierte Dokumente im Format PDF/A. Kündigung, Indexerhöhung und Serienbriefe nutzen dieselbe Vorlagenmechanik.
- **Funktionen:** Vorlagen und Serienbriefe; Mietvertrag aus Vorlagen erstellen; Untermietvertrag erstellen; Garagen- und Stellplatzvertrag erstellen; Kündigungserfassung mit Fristberechnung; Indexmiete.
- **Technische Arbeiten:**
  - Vorlagen: geordnete Bausteine, logikfreie Platzhalter aus einem versionierten Feldkatalog, Schalter aus festem Katalog, Systemplatzhalter für Tabellen. Unbekannte Platzhalter werden beim Speichern abgelehnt, und erlaubtes HTML wird mit `nh3` bereinigt. Vorlagenversionen haben die Zustände Entwurf, Freigegeben und Zurückgezogen; die Systemvorlage trägt Rechtsstand und Prüfvermerk, die Betreiberkopie ihre Herkunft und einen Textvergleich zur neuen Systemversion.
  - PDF-Erzeugung im `worker`: WeasyPrint mit eigenem Ressourcenlader, mitgelieferte Schriften, festes Brieflayout, PDF/A-2u, ein Dokument je Empfänger, Ablage im Archiv mit Vorlagenversion und Datenschnappschuss; veraPDF (ein Prüfprogramm für PDF/A) in der automatischen Prüfung; `pypdf` für den Sammeldruck.
  - Vertragsassistent für Wohnraum (Varianten Staffel und Index), Untermiete und Garage oder Stellplatz, Formhinweise als Prüfliste aus dem Regelwerk, statische Beilagen; die unterschriebene Fassung ist eine eigene Dokumentversion. Serienbrief: Vorlage mal Empfängermenge, je Empfänger ein archiviertes PDF mit Aktenzuordnung.
  - Fristenfunktion nach §§ 187 bis 193 BGB mit Feiertagen je Bundesland (Paket `holidays`) und Samstagsregel je Regel. Kündigung mit Erklärungs- und Zugangsdatum, Fristtabellen aus dem Regelwerk, abweichendem Enddatum mit Begründung, Bestätigungsschreiben sowie Ende von Konditionen und Belegung.
  - Indexreihe (Verbraucherpreisindex, mitgeliefert mit Quelle; Handpflege und CSV-Import), Berechnung, Jahresfristprüfung, Erklärung mit beiden Indexständen, Wirksamkeit ab dem übernächsten Monat, Schnappschuss, neue Konditionszeile.
- **Abnahmekriterien:**
  - Aus einem angelegten Vertrag entsteht je Vertragsart ein PDF/A-2u ohne Befund von veraPDF, das im Archiv liegt, die Vorlagenversion nennt und sich nach späterer Änderung der Stammdaten nicht ändert. Ein Serienbrief an 50 Empfänger erzeugt 50 archivierte PDFs auf dem Referenzgerät ohne Speicherabbruch (Messwert protokolliert).
  - Injektionstests: Vorlagensyntax, HTML, Skript und fremde Adressen in Stammdaten oder Vorlagentext erscheinen maskiert; WeasyPrint lädt keine fremde Ressource (Test ohne Netz).
  - Eine Systemvorlage mit Klauseltext ohne Prüfvermerk lässt sich nicht ausliefern (Test beim Bau des Auslieferungspakets); jede ausgelieferte Vertragsvorlage nennt Kanzlei, Datum und Rechtsstand. Ohne Texte der Kanzlei ist nur die Technik abgenommen, und die drei Vertragsfunktionen bleiben ⚠️ mit der Notiz „Klauseltexte ohne juristische Freigabe“.
  - Die Fristentabelle mit mindestens 30 Fällen (Monatsende, Februar, Schaltjahr, Samstag, Feiertag je Bundesland, dritter Werktag, Mietdauer über fünf und acht Jahre, Stellplatz, möbliertes Zimmer) stimmt mit den von der Kanzlei durchgesehenen Ergebnissen. Indexmiete: Rechenbeispiele mit veröffentlichten Indexwerten ergeben Prozentsatz und neuen Betrag; eine Erhöhung vor Ablauf der Jahresfrist wird abgelehnt; die Erklärung nennt alten und neuen Indexstand.
  - Umfang in Stufe 1: kein Gewerbemietvertrag, keine Zeitmiete, Auskunft zur Mietpreisbremse und SEPA-Mandat nur als statische Beilage, kein Layout-Editor.
- **Hauptrisiken:** Vertragstexte fehlen oder enthalten unwirksame Klauseln. WeasyPrint braucht bei Stapelläufen zu viel Speicher für 2 GB RAM. Die Fristenregeln sind rechtlich falsch umgesetzt; sie stammen bisher nur aus der Recherche. Die laut Fachplan am 17.12.2026 beschlossene Mietrechtsreform (Dämpfung der Indexmiete) ist nicht verkündet; sie bleibt Parameter und wird nicht fest eingebaut.

### M8 Buchhaltungskern, Sollstellung und Mieterkonto

- **Ziel:** Ein doppeltes, unveränderbares Buchungsjournal mit Nebenbuch trägt die Mietenbuchhaltung: nächtliche Sollstellung, Mieterkonto mit Verrechnung, offene Posten und manuelle Zahlungen.
- **Funktionen:** Buchführungsart je Buchungskreis; Automatische Sollstellung; Mieterkonto mit Verrechnungslogik; Offene-Posten-Verwaltung.
- **Technische Arbeiten:**
  - `buchhaltung`: Buchungskreis mit Modus EINFACH oder DOPPELT, abgenommener Kontenplan, Kontenfindung, Vorerfassung, Buchung und Buchungszeile nur anfügbar, Summe-null-Prüfung in der Datenbank, lückenlose Buchungsnummer je Kreis und Jahr, Storno mit Verweis, Periodensperre per Trigger; Felder für Belegnummer, Belegdatum, Steuerschlüssel und Objekt. Nebenbuch: Personenkonto, Posten (Fälligkeit, Forderungsart, Leistungsmonat), Ausgleich als eigene Nur-Anfüge-Tabelle.
  - `forderungen`: Vertragskonto, Sollstellungslauf als Differenzverfahren mit Vorschau, anteilig bei Ein- und Auszug, Abschluss der Transaktion je Vertrag, Fälligkeit aus dem Regelwerk, nächtlicher Lauf.
  - Verrechnung: Tilgungsbestimmung des Zahlers, sonst Rangfolge aus dem Regelwerk, jederzeit manuelle Zuordnung; eine Überzahlung bleibt als Guthaben-Posten. Zahlungserfassung von Hand mit Quittung (vorgezogene Soll-Funktion „Manuelle Zahlungserfassung“); freie Buchung als einfache Maske im Modus DOPPELT.
  - Ansichten: Mieterkonto mit druckbarem Kontoauszug, Liste offener Posten mit Fälligkeit und Altersstruktur, Journal, Konten und Salden, zahlungsbasierte Einnahmensicht. Tägliches Konsistenzkommando (Posten gegen Sammelkonto, Sollstellung gegen Konditionen) mit Ergebnis in der Adminfläche.
- **Abnahmekriterien:**
  - Eigenschaftstests: Jede Buchung summiert zu null; ein zweiter Sollstellungslauf ohne Datenänderung bucht nichts; eine rückwirkende Konditionsänderung bucht genau die Differenz; die Summe der Ausgleiche übersteigt keinen Posten.
  - Referenzfälle von Hand: Einzug am 15., Auszug am 20., Staffel- und Indexänderung mitten im Jahr sowie ein gekündigter Vertrag ergeben die erwarteten Sollbeträge. Teilzahlung, Überzahlung und Zahlung mit Tilgungsbestimmung werden laut Referenztabelle verrechnet; jeder Ausgleich nennt seine Grundlage.
  - Die Laufzeitrolle kann Buchungen und Zeilen weder ändern noch löschen; eine Buchung in eine gesperrte Periode scheitert; eine Korrektur erzeugt Storno plus Neubuchung; Buchungsnummern bleiben unter 20 parallelen Läufen lückenlos. Das Umschalten zwischen EINFACH und DOPPELT ändert keine Buchung, und beide Modi erzeugen für denselben Ablauf identische Buchungen.
  - Die Sollstellung für 300 Verträge läuft auf dem Referenzgerät innerhalb der im Vorab-Test festgelegten Zeit, und die Weboberfläche bleibt dabei bedienbar. Die Liste offener Posten stimmt mit dem Saldo des Sammelkontos überein (Konsistenzkommando ohne Befund).
  - Offen bis M12: Verbindlichkeiten je Lieferant in „Offene-Posten-Verwaltung“ und die Ausgabenseite der zahlungsbasierten Sicht.
- **Hauptrisiken:** Das Buchungsschema ist nicht vom Steuerberater abgenommen; eine spätere Korrektur geht nur über Storno und Migration. Die Kettensperre bremst Massenläufe oder blockiert die Oberfläche. Tageszählmethode und Verrechnungsrangfolge sind fachlich nicht entschieden. Für eine Person ist M8 zusammen mit M7 der größte Fachblock.

### M9 Kaution und Mahnung

- **Ziel:** Kautionen werden getrennt von den Mieteinnahmen geführt und bei Auszug abgerechnet. Überfällige Posten eines Mieterkontos lassen sich mit einem archivierten Schreiben anmahnen.
- **Funktionen:** Kautionsverwaltung; Mahnung aus dem Mieterkonto.
- **Technische Arbeiten:**
  - Personenkonto der Art Kaution mit eigenen Sachkonten, Ratenplan als Sollstellung, Anlageform und getrennte Anlage als Stammdaten und Dokument, Zinsgutschrift als manuelle Buchung. Kautionsabrechnung bei Auszug: Verrechnung mit offenen Posten nur über diesen Vorgang, Auszahlungsposten, Schreiben aus Vorlage.
  - Mahnung: Auswahl überfälliger Posten eines Mieterkontos zum Stichtag, Mahnsperre je Person oder Posten, Schreiben mit Forderungsaufstellung, Schnappschuss, Festschreibung beim Versand, Mahnstufe als Zähler.
  - Zahlungsreferenz mit Prüfziffer auf dem Mahnschreiben; der Abgleich in M10 liest sie.
- **Abnahmekriterien:**
  - Eine Kaution über drei Nettokaltmieten löst bei Wohnraum die Prüfmeldung aus; drei Raten erscheinen als Sollstellungen; die Kaution erscheint in keiner Einnahmensicht. Kautionsabrechnung: Verrechnung mit einem Mietrückstand und Auszahlung des Rests ergeben Saldo null auf dem Kautionskonto (Referenzfall, mit dem Steuerberater abgestimmt).
  - Die Mahnung enthält genau die überfälligen, nicht gesperrten Posten zum Stichtag, und das PDF liegt in der Mieterakte. Eine versandte Mahnung ist nicht änderbar, eine erneute Mahnung ist eine neue Version. Ein Posten, der laut Fälligkeitsregel noch nicht überfällig ist, wird nicht gemahnt (Fristtest).
  - Umfang in Stufe 1: keine Zinsberechnung, keine Kapitalertragsteuer, keine Mahngebühren, keine Verzugszinsen, kein Mahnlauf über alle Konten.
- **Hauptrisiken:** Das Buchungsschema der Kaution ist steuerlich nicht abgenommen. Nutzer erwarten Mahngebühren und Verzugszinsen; beides ist nicht Teil von Stufe 1.

### M10 Kontoauszug-Import und Zahlungsabgleich

- **Ziel:** Kontoauszüge werden als Datei importiert, die Umsätze nach erklärbaren Regeln den offenen Posten zugeordnet und nach Bestätigung gebucht.
- **Funktionen:** Bankanbindung und Umsatzabruf; Automatischer Zahlungsabgleich.
- **Technische Arbeiten:**
  - `bank`: Bankkonto mit verschlüsselter IBAN, formatneutrales Auszugsmodell (Auszug, Salden, Umsatz, Einzeltransaktion), Schnittstelle Bankkanal mit dem einen Kanal Datei.
  - Leser für camt (das XML-Format der Banken für Kontoauszüge) auf `lxml` für camt.053 und camt.052 in den Versionen .001.08 und .001.02, auch als ZIP: gehärteter Parser, Saldenkette, Dubletten über Bankreferenz oder Prüfwert des Inhalts, Aufteilung von Sammelbuchungen, Erkennung von Rücklastschriften, Original unverändert im Archiv. MT940 (das ältere Textformat) wird über das Paket `mt-940` gelesen; CSV-Importprofile entstehen nur, wenn die Testdateien der Pilotbanken es verlangen.
  - Abgleich: Normalisierung, Kandidaten in fester Rangfolge (eigene Referenz, Zahlungsreferenz mit Prüfziffer, gelernte Zuordnung, eindeutiger Betrag, Namensähnlichkeit nur als Vorschlag), automatische Buchung nur in den festgelegten Fällen, Vorschlags- und Klärungsliste. Gelernte Regeln entstehen aus bestätigten Zuordnungen mit Trefferzähler, enden bei Vertragsende und können auf mehrere Verträge aufteilen; jede Zuordnung nennt ihre Regel und ist stornierbar.
  - Abstimmung des Geldkontos gegen den Auszugssaldo im täglichen Konsistenzkommando.
- **Abnahmekriterien:**
  - Alle Testdateien (mindestens zwei Banken, beide camt-Versionen) werden vollständig gelesen: Anzahl der Umsätze und Salden stimmen mit dem Auszug, und ein fehlender Auszug in der Saldenkette wird gemeldet. Ein zweiter Import derselben Datei erzeugt weder Umsatz noch Buchung.
  - Härtetests: XML mit externer Entity, XML mit DTD, eine übergroße Datei und eine ZIP-Bombe werden abgelehnt, ohne dass ein Netzzugriff stattfindet. Die IBAN des Gegenkontos steht nirgends im Klartext in der Datenbank; die Suche über den Blindindex funktioniert.
  - Abgleich eines Testmonats mit bekannten Zuordnungen: Automatisch gebucht werden nur eindeutige Fälle laut Regel, keiner allein nach Namen; es gibt keine Fehlzuordnung; Trefferquote und Klärungsliste sind protokolliert. Nach Bestätigung einer Zuordnung wird die nächste Zahlung desselben Gegenkontos vorgeschlagen, widersprüchliche Regeln führen zur Rückfrage, und eine Rücklastschrift öffnet den ausgeglichenen Posten wieder.
  - Umfang in Stufe 1: nur Dateiimport. Der direkte Abruf (FinTS, EBICS, PSD2) folgt in Stufe 2; ob „Bankanbindung und Umsatzabruf“ damit ✅ mit abgespaltener Zeile oder ⚠️ erhält, entscheidet die Statusregel aus Phase 0.
- **Hauptrisiken:** Bankdialekte weichen vom Standard ab, sodass Umsätze falsch oder gar nicht gelesen werden. Echte Testdateien fehlen zum Start. Eine falsche automatische Zuordnung verfälscht Mieterkonten; deshalb ist die Automatik eng gefasst.

### M11 Datenübernahme, Vollexport und Löschkonzept (Pilotstand A)

- **Ziel:** Ein Bestand lässt sich aus CSV übernehmen, vollständig exportieren und nach Fristen sperren oder löschen. Damit ist die Mietenbuchhaltung für einen Pilotnutzer mit Echtdaten nutzbar.
- **Funktionen:** Import von Stammdaten und Buchungen; Vollständiger Export und Anbieterwechsel; Löschkonzept mit Fristen und Sperrung.
- **Technische Arbeiten:**
  - `austausch`: `django-import-export` in der Adminfläche für flache Stammdaten (Personen, Objekte, Einheiten, Zähler, Zählerstände) mit Probelauf und Vorschau. Stufenimport für Verträge mit Konditionen, Kautionen sowie Salden und offene Posten als Eröffnungsbuchungen zum Stichtag: Rohzeilen in eine Zwischentabelle, Prüfbericht, Übernahme in einer Transaktion über dieselben Dienste wie die Oberfläche, Referenzspalte je Datensatz, Importlauf mit Kennung und Storno.
  - Vollexport als Kommando und Adminaktion: ZIP mit einer CSV je Tabelle (generisch über alle Modelle), Dokumenten, Manifest der Prüfwerte und versionierter Schemabeschreibung; Formelschutz; nur nach erneuter Anmeldung; Test „jede Tabelle im Export oder begründet ausgenommen“.
  - `datenschutz`: Löschregeln je Datenklasse aus dem Feldregister, Zustände aktiv, gesperrt und anonymisiert, monatlicher Löschvorschlag, Bestätigung mit erneuter Anmeldung, protokollierter Lauf über Fachzeilen, Dateien und Inhalte des Protokolls, Löschprotokoll, erneute Ausführung nach einer Wiederherstellung. Die Fristwerte aus Datenschutz- und Steuerberatung sind Daten im Regelwerk.
  - Pilotinstallation mit den Daten eines Pilotnutzers.
- **Abnahmekriterien:**
  - Beispielbestand (etwa 3 Objekte, 30 Einheiten, 25 Verträge, Salden): Der Probelauf zeigt die Fehlerliste; der Echtlauf übernimmt alles oder nichts; eine Wiederholung aktualisiert über Referenzkennungen ohne Dubletten; die Summe der Eröffnungsposten gleicht der Saldenliste. Importierte Daten durchlaufen dieselben Prüfungen wie die Oberfläche (ungültige IBAN und überlappender Vertrag werden abgelehnt) und stehen mit der Kennung des Importlaufs in der Historie.
  - Vollexport: Jede Tabelle ist enthalten, die Prüfwerte im Manifest stimmen, die Zeilenzahlen gleichen der Datenbank, und der Export steht im Zugriffsprotokoll.
  - Löschlauf: Ein Altmieter wird nach Fristablauf vorgeschlagen, mit offenem Posten oder Sperrvermerk nicht; Daten unter harter Frist werden gesperrt statt gelöscht. Nach dem Lauf sind Fachzeilen anonymisiert und Inhalte des Protokolls entfernt; die Kettenprüfung bleibt ohne Befund und meldet vorzeitiges Entfernen als Fehler. Nach der Wiederherstellung eines älteren Backups wird der Löschvorschlag erneut erzeugt.
  - Pilotstand A: Ein Pilotnutzer betreibt Stammdaten, Verträge, Sollstellung, Bankimport und Mahnung mit eigenen Daten über mindestens einen Monatswechsel; die Befundliste ist abgearbeitet.
  - Umfang in Stufe 1: nur CSV, kein Excel; keine Mandate und keine Buchungshistorie im Import; ein Rückimport des Vollexports wird nicht zugesichert; Interessentendaten existieren noch nicht.
- **Hauptrisiken:** Altdaten sind von schlechter Qualität, und der Import wird zum Dauerprojekt. Die Löschfristen sind rechtlich nicht geklärt. Ein fehlerhafter Löschlauf zerstört zu viel; jeder Test endet deshalb mit einer Wiederherstellungsprobe.

### M12 Kostenbelege, Anlage V und Berichte

- **Ziel:** Eingangsrechnungen werden einmal mit Kostenart, Objekt und Leistungszeitraum erfasst und speisen Abrechnung und Steuerauswertung. Der Privatvermieter erhält die Anlage-V-Auswertung und die Standardlisten.
- **Funktionen:** Eingangsrechnungsbuch mit Umlagezuordnung; Kostenartenkatalog nach § 2 BetrKV; Anlage-V-Auswertung je Objekt; Standardberichte und Eigentümer-Reporting.
- **Technische Arbeiten:**
  - `regelwerk`: Kostenarten Nr. 1 bis 17, erweiterbar, mit Kennzeichen umlagefähig, gesperrten Arten und Abgrenzungsprinzip je Kostenart.
  - `rechnungen`: Kostenbeleg mit Positionen (Kostenart, Objekt oder Einheit, Leistungszeitraum, umlagefähig, Felder für Brennstoff und CO2), Belegbild oder Original der E-Rechnung unverändert im Archiv, Lieferant als Person, Verbindlichkeit als Posten, Zahlung über Bankabgleich oder von Hand; Belegarten für Bankgebühren und Bescheide. Konsistenzprüfung: Die Positionen eines Belegs ergeben 100 Prozent des Rechnungsbetrags.
  - `auswertung`: zahlungsbasierte Einnahmen-Ausgaben-Sicht je Objekt aus dem Journal, Anlage-V-Zuordnung je Veranlagungsjahr als Daten im Regelwerk, Zehn-Tage-Regel als Parameter, Abschreibung als von Hand gepflegter Jahresbetrag, Klärungsliste nicht zugeordneter Zahlungen, Ausgabe als PDF und CSV.
  - Standardberichte: Sollstellungs-, Mieter- und Rückstandsliste, Journal, Konten- und Saldenliste, Einnahmen-Ausgaben-Übersicht, Objektbericht als PDF; CSV mit Formelschutz und Zugriffsereignis.
- **Abnahmekriterien:**
  - Eine Rechnung mit drei Positionen auf zwei Kostenarten und zwei Objekten lässt sich erfassen; das Belegbild liegt im Archiv und ist mit der Buchung verknüpft; eine Positionssumme ungleich dem Rechnungsbetrag wird abgelehnt. Der Katalog enthält die 17 Kostenarten mit Rechtsgrundlage; Verwaltung und Instandhaltung lassen sich nicht als umlagefähig buchen.
  - Die Liste offener Posten zeigt Verbindlichkeiten je Lieferant mit Fälligkeit, und die Zahlung per Bankabgleich gleicht sie aus. Damit ist „Offene-Posten-Verwaltung“ abgeschlossen.
  - Anlage V für ein Musterjahr mit vom Steuerberater geprüften Zahlen: Die Summen je Zeilengruppe stimmen; Kaution und Umbuchungen fehlen; eine Zahlung Anfang Januar für Dezember folgt der Zehn-Tage-Regel laut Parameter. Jeder Bericht stimmt mit dem Journal überein (Summenprobe als Test), und die zahlungsbasierte Sicht enthält Einnahmen und Ausgaben.
  - Eine XML- oder ZUGFeRD-Rechnung wird als Original unverändert archiviert (Prüfwert gleich Upload). Umfang in Stufe 1: kein Auslesen von E-Rechnungen, kein Excel-Format, keine periodischen Berichte an fremde Eigentümer, keine Abschreibungsrechnung, kein Ausweis nach § 35a EStG.
- **Hauptrisiken:** Die Anlage-V-Zuordnung muss jedes Jahr gepflegt werden; wer das tut, ist offen. Fehlt das Zahlungsdatum einer Rechnung, fehlt die Grundlage für das Abflussprinzip; eine Rückfallregel muss entschieden werden. Der Berichtsumfang wächst unbemerkt; es gilt nur die genannte Liste.

### M13 Betriebskostenabrechnung: Rechenkern

- **Ziel:** Aus Kostenbelegen, Flächen, Zählerständen und Vertragsdaten entsteht ein prüfbarer Abrechnungsentwurf mit dem Anteil jeder Partei je Kostenart, einschließlich Mieterwechsel und Leerstand.
- **Funktionen:** Umlagevereinbarung je Mietvertrag; Konfigurierbare Umlageschlüssel; Periodengerechte Abgrenzung; Taggenaue Abrechnung bei Mieterwechsel; Leerstand als eigene Abrechnungspartei.
- **Technische Arbeiten:**
  - `abrechnung`: Umlageschlüssel (Wohnfläche, Miteigentumsanteile, Personen, Einheiten, Verbrauch, Festbetrag, Direktzuordnung), Umlageregel je Kostenart und Objekt mit Gültigkeit, Umlagevereinbarung je Vertrag, Abrechnungskreis mit eigenem Kreis für Stellplätze.
  - Abrechnungslauf als Entwurf: Kosten aus den Belegpositionen nach Leistungs- oder Abflussprinzip, Partei je Einheit und Tag (Mieter, Leerstand oder Eigennutzung), Zeitanteile taggenau als Bruch, Verbrauchsanteile aus Zählerständen, Verteilung mit Restcent, Vorauszahlungen aus dem Mieterkonto.
  - Regeln als reine Funktionen auf Wertobjekten; Tageszählmethode und Rückfallregeln (kein Zwischenstand, kein Zahlungsdatum) als entschiedene Parameter. Prüfansicht und CSV des Entwurfs: Kosten je Kostenart, Schlüsselwerte, Zeitanteile, Anteile je Partei.
- **Abnahmekriterien:**
  - Zwei bis drei reale, anonymisierte Abrechnungen (Referenzfälle aus Phase 0) werden centgenau nachgerechnet; jede Abweichung ist erklärt und dokumentiert.
  - Eigenschaftstests: Die Summe aller Parteianteile je Kostenart gleicht den Gesamtkosten; jede Einheit ist an jedem Tag genau einer Partei zugeordnet; der Leerstandsanteil wird nie auf Mieter umverteilt.
  - Mieterwechsel am 17. eines Monats: Vor- und Nachmieter erhalten taggenaue Anteile; verbrauchsabhängige Kosten folgen den Zwischenständen; ohne Zwischenstand greift die dokumentierte Rückfallregel mit Kennzeichnung.
  - Eine nicht vereinbarte Kostenart erscheint beim betroffenen Mieter nicht; ihr Anteil bleibt beim Eigentümer. Eine Kostenart mit Abflussprinzip nimmt Rechnungen nach Zahlungsdatum, eine mit Leistungsprinzip nach Leistungszeitraum (Referenzfall über den Jahreswechsel). Kosten eines Abrechnungskreises für Stellplätze erscheinen nicht bei Wohnungsmietern ohne Stellplatz.
- **Hauptrisiken:** Rechenfehler machen Abrechnungen rechtlich angreifbar. Beim Pilotnutzer fehlen Zählerstände, oder Belege sind unvollständig. Offene Fachentscheidungen (Tageszählung, Rückfallregeln) verzögern die Abnahme.

### M14 Abrechnung freigeben, Dokument, Frist und Versand (Pilotstand B)

- **Ziel:** Der Entwurf wird als unveränderbare Version freigegeben, als formell vollständiges Dokument je Mieter erzeugt, fristüberwacht und mit Zugangsnachweis versandt.
- **Funktionen:** Abrechnungsdokument mit Mindestangaben; Überwachung der Abrechnungsfrist; Versand mit Zugangsdokumentation.
- **Technische Arbeiten:**
  - Freigabe: nummerierte Version mit Schnappschuss aller Eingaben, Parameterstände und Ergebnisse, unveränderbar. Eine Korrektur ist eine neue Version mit Verweis; das ist die Grundstruktur der Soll-Funktion „Korrekturabrechnung mit Versionierung“.
  - Einzelabrechnung als PDF/A je Partei: Gesamtkosten je Kostenart, erläuterter Schlüssel, Anteil, Zeitanteile, Vorauszahlungen, Saldo; Anschreiben aus Vorlage; Durchsicht des Aufbaus durch die Kanzlei.
  - Frist: Fristende je Abrechnungskreis nach der Regel aus dem Regelwerk, Ampel, tägliche Prüfung im Zeitplan, Warnung in der Oberfläche und per E-Mail an den Betreiber. Versand: Sammeldruck als Arbeitskopie, Einzel-PDF im Archiv, je Mieter Versandart, Datum, Zugangsdatum und Nachweisdokument als anfügende Ereignisse; Abrechnungen ohne Zugangsnachweis vor Fristende werden markiert.
- **Abnahmekriterien:**
  - Eine freigegebene Version ändert sich nicht, wenn danach Kostenbelege, Flächen oder Zählerstände geändert werden; eine Korrektur erzeugt Version 2 mit Verweis auf Version 1.
  - Das Dokument enthält alle Mindestangaben laut Prüfliste der Kanzlei (je Punkt ein Test auf den Dokumentinhalt), und veraPDF meldet keinen Befund. Die Fristampel wechselt zu den festgelegten Abständen; die Referenzfälle für das Fristende stimmen mit der von der Kanzlei geprüften Tabelle; maßgeblich ist das erfasste Zugangsdatum.
  - Stapel für 30 Parteien: Es entstehen 30 archivierte Einzel-PDFs; je Mieter sind Versandart, Datum und Zugangsnachweis erfassbar; ein Versandereignis lässt sich nicht ändern, nur ergänzen.
  - Pilotstand B: Ein Pilotnutzer erstellt eine echte Betriebskostenabrechnung des Vorjahres und vergleicht sie mit seiner bisherigen. Umfang in Stufe 1: Versand als Druck und Brief; E-Mail- und Portalversand sowie die Verbuchung des Saldos im Mieterkonto sind nicht enthalten.
- **Hauptrisiken:** Formelle Fehler im Dokument machen Nachforderungen unwirksam. Nutzer erwarten E-Mail-Versand und die automatische Verbuchung des Saldos.

### M15 Heizkosten: Übernahme vom Messdienst, § 6a und CO2

- **Ziel:** Die Einzelergebnisse des Messdienstes fließen geprüft in die Mieterabrechnung. Pflichtangaben und CO2-Aufteilung werden ausgewiesen.
- **Funktionen:** Pflichtangaben nach § 6a HeizkostenV; CO2-Kostenaufteilung.
- **Technische Arbeiten:**
  - Heizanlage und Abrechnungszeitraum; Übernahme der Gesamtkosten für Heizung und Warmwasser und des Einzelergebnisses je Einheit und Nutzer, von Hand oder per CSV; Abrechnung des Messdienstes als Beleg im Archiv; Summenabstimmung; Ergebnis als extern verteilte Kostenart in der Betriebskostenabrechnung.
  - Datensatz für die Pflichtangaben: Energieträgermix, Steuern und Abgaben, Entgelte der Messausstattung, Vorjahresvergleich, Vergleichsnutzer; Übernahme oder Handeingabe; Ausweis im Abrechnungsdokument.
  - CO2: Brennstoffmenge, Emissionsfaktor und CO2-Kosten aus der Belegposition, Stufenmodell und Preise als Daten im Regelwerk mit Gültigkeit, Stufe aus Kilogramm CO2 je Quadratmeter, Nichtwohngebäude hälftig, Sonderfälle als Kennzeichen mit Handwert, Ausweis in der Abrechnung. Eine Regelkennung mit eigener Gültigkeit für den zweiten Rechenweg ab 2028 wird vorgesehen, aber nicht gebaut.
- **Abnahmekriterien:**
  - Zwei bis drei echte Abrechnungen von Messdiensten werden übernommen: Die Summe der Einzelergebnisse gleicht den Gesamtkosten, sonst erscheint eine Fehlermeldung mit Differenz; das Einzelergebnis steht in der Mieterabrechnung.
  - CO2-Stufe und Vermieteranteil stimmen für Referenzfälle aus allen zehn Stufen und an den Stufengrenzen mit der Stufentabelle des Gesetzes (Tabellentest mit Quelle); ein Nichtwohngebäude ergibt 50 Prozent. Bei einem Parameterwechsel mit Stichtag rechnen Zeiträume vor und nach dem geänderten Wert jeweils mit dem gültigen Wert und speichern ihn im Schnappschuss.
  - Eine Abrechnung ohne CO2-Ausweis oder ohne Pflichtangaben wird vor der Freigabe als unvollständig gemeldet, mit Hinweis auf das Kürzungsrecht. Umfang in Stufe 1: Vorjahresvergleich und Vergleichsnutzer nur als Übernahme oder Handeingabe; Sonderfälle (Fernwärme, selbstversorgende Mieter, Kürzung des Vermieteranteils) nur als Handwert.
- **Hauptrisiken:** Abrechnungen der Messdienste sind je Anbieter verschieden aufgebaut. Die CO2-Sonderfälle und die Änderung ab 2028 sind nur aus Sekundärquellen belegt. Stufenwerte im Regelwerk können falsch oder veraltet sein.

### M16 Eigene Heizkostenberechnung

- **Ziel:** Kleine Häuser ohne Messdienst rechnen Heiz- und Warmwasserkosten selbst ab, mit Grund- und Verbrauchsanteil.
- **Funktionen:** Heizkostenabrechnung.
- **Technische Arbeiten:**
  - Fachliche Durchrechnung der Formeln und Abnahme durch eine fachkundige Person vor der Umsetzung.
  - Einfacher Fall: ein Gebäude mit einem Heizkreis, Brennstoffkosten mit Anfangs- und Endbestand, Betriebsnebenkosten der Anlage, Trennung von Heizung und Warmwasser (gemessen oder nach der Formel der HeizkostenV). Grund- und Verbrauchsanteil als Parameter je Objekt (50 bis 70 Prozent Verbrauch), Verteilung nach Fläche und Verbrauchseinheiten, Nutzerwechsel nach Zwischenablesung oder Gradtagszahlen (Zeitreihe im Regelwerk).
  - Warnliste der Kürzungsrechte je Objekt. Beide Wege (Übernahme aus M15, eigene Berechnung) speisen dasselbe Abrechnungsdokument und denselben Datensatz für Pflichtangaben und CO2.
- **Abnahmekriterien:**
  - Mindestens drei von Hand oder aus veröffentlichten Musterabrechnungen nachgerechnete Fälle stimmen centgenau: einer mit Nutzerwechsel, einer mit Warmwasser nach Formel, einer mit Brennstoffbestand.
  - Ein Verbrauchsanteil außerhalb von 50 bis 70 Prozent wird abgelehnt oder als Ausnahme mit Begründung geführt. Eigenschaftstest: Die Summe aller Nutzeranteile gleicht den Gesamtkosten; der Leerstand trägt seinen Grundkostenanteil.
  - Die fertige Heizkostenabrechnung erscheint als Kostenart in der Betriebskostenabrechnung aus M14. Umfang in Stufe 1: keine mehreren Heizkreise, keine Wärmepumpen, kein Datenaustausch nach dem Standard der Messdienste.
- **Hauptrisiken:** Der Rechenweg ist fachlich noch nicht durchgerechnet. Fehler sind rechtlich leicht angreifbar (Kürzungsrecht). Der Umfang ist für eine Person groß; der Meilenstein lässt sich auf Wunsch des Auftraggebers hinter Version 1.0 legen, dann bleibt die Funktion ⚠️.

### M17 Auslieferung 1.0

- **Ziel:** Version 1.0 läuft auf Django 6.2 LTS, ist gemessen ressourcenschonend, von Laien installierbar und hat Update, Rückweg und Wechsel der PostgreSQL-Hauptversion. Hier wird die Vorgabe zum Self-Hosted-Betrieb abgenommen; die Grundlagen stammen aus M1 und M4.
- **Funktionen:** Self-Hosted-Betrieb mit geringem Ressourcenbedarf.
- **Technische Arbeiten:**
  - Umstieg auf Django 6.2 LTS, sobald es erschienen ist. Die automatische Prüfung läuft ab den Vorabversionen mit und behandelt Hinweise auf auslaufende Funktionen als Fehler.
  - `hv update` mit Prüfung der ältesten zulässigen Ausgangsversion, `hv rollback` und `hv pg-upgrade` (von 18 nach 19 über Datenbankabzug und Wiedereinspielen; das alte Datenverzeichnis bleibt 30 Tage). Auslieferungspaket mit Versionskennung und Digest aller Images. Sparprofil und Standardprofil endgültig, Speicherlimits je Dienst, Regel „PDF-Lauf und restic nie gleichzeitig“, Messlauf auf beiden Referenzgeräten.
  - TLS-Selbsttest in der Adminfläche, Diagnosepaket ohne Personenbezug, Hinweis auf das Alter der installierten Version, keine Telemetrie. Dokumentation: Installation, Wiederherstellung, Zweitgerät-Prüfung, Sicherheitsdokumentation mit den benannten Grenzen, Betreiber-Checkliste, Grundfassung einer Vorlage für die Verfahrensdokumentation.
  - Prüfung jeder Auslieferung auf leerer Maschine: Installation, Daten, Backup, Löschen, Wiederherstellung, Update von der Vorversion, PostgreSQL-Upgrade. Durchsicht des PL/pgSQL-Kerns und der Anmeldung durch eine zweite fachkundige Person. Nicht in Version 1.0: Variante ohne Docker, DNS-01-Modus als geprüfter Weg, Zeitstempel nach RFC 3161, Wiederherstellung auf einen beliebigen Zeitpunkt.
- **Abnahmekriterien:**
  - Gemessen auf dem Referenzgerät mit 2 GB RAM im Sparprofil: Der Arbeitsspeicher aller Dienste im Leerlauf liegt im zugesagten Bereich (Planwert 230 bis 350 MB als Schätzung, verbindlich erst nach dem Mess-Test). Es gibt keinen Speicherabbruch bei fünf Anmeldungen, Serienbrief mit 50 Dokumenten, Sollstellung für 300 Verträge, Backup und Wiederherstellungstest.
  - Eine unbeteiligte, wenig versierte Person installiert nach Anleitung auf einem Mini-PC oder NAS, richtet die Backup-Ziele ein und stellt auf einem zweiten Gerät wieder her (Protokoll mit Stolperstellen).
  - `hv update` von Pilotstand B auf 1.0 mit Daten gelingt; eine künstlich fehlgeschlagene Migration lässt sich mit `hv rollback` zurücksetzen; `hv pg-upgrade` besteht Kettenprüfung und Zeilenzahlvergleich. Dauerhaft laufen höchstens vier Container, und es gibt keine ausgehenden Verbindungen außer den eingerichteten (Netzmitschnitt im Test).
  - Alle 46 Funktionen der beiden Abschnitte tragen in `Features.md` ✅ oder ⚠️ mit einer vom Auftraggeber bestätigten Notiz. Es gibt keinen offenen Befund der Klassen falscher Betrag, Datenverlust oder Sicherheitslücke.
- **Hauptrisiken:** Der reale Bedarf an Arbeitsspeicher liegt über den Schätzungen. `django-allauth` oder ein anderes Paket ist beim Erscheinen von Django 6.2 noch nicht kompatibel. NAS-Geräte haben Eigenheiten (alte Docker-Versionen, Ruhezustand, 32-Bit-ARM). Die Installation durch Laien scheitert an TLS im Heimnetz oder am zweiten Gerät.

## Teststrategie

| Bereich | Vorgehen |
|---|---|
| Aufbau | Regeln jeder Fachapp sind reine Funktionen ohne Datenbank und werden mit Tabellen- und Eigenschaftstests geprüft. Dienste laufen gegen echtes PostgreSQL mit Eigentümer- und Laufzeitrolle. Ansichten prüft der Testclient von Django; eine kleine Browser-Suite deckt nur Anmeldung, zweiten Faktor, Content Security Policy und je Meilenstein einen Hauptablauf ab. |
| Rechenregeln | Jede Regel hat Referenzfälle mit Rechtsquelle und von Hand gerechnetem Ergebnis. Regeln mit Stichtag bekommen je einen Fall vor und nach dem Inkrafttreten. Fehlt ein Rechtsparameter, muss die Berechnung abbrechen (Test). |
| Verteilung und Rundung | Eigenschaftstests mit `hypothesis`: Summe der Teile gleich Gesamtbetrag, Abweichung je Teil unter einem Cent, Ergebnis unabhängig von der Eingabereihenfolge, feste Reihenfolge bei Gleichstand. Gerundet wird nur über die eine Hilfsfunktion, was eine Stilprüfung durchsetzt. |
| Betriebskosten | Zwei bis drei reale, anonymisierte Abrechnungen werden von Anfang bis Ende als Zahlenvergleich geprüft, nicht als Vergleich der PDF-Bytes. Eigenschaftstests: jede Einheit an jedem Tag genau eine Partei, Leerstand nie umverteilt, Summe je Kostenart gleich Gesamtkosten. Sonderfälle als Tabelle: Mieterwechsel, nicht vereinbarte Kostenart, Jahreswechsel bei Abfluss- und Leistungsprinzip. |
| Heizkosten und CO2 | Für die Übernahme dienen echte Abrechnungen von Messdiensten mit Summenabstimmung, für die eigene Berechnung mindestens drei nachgerechnete Musterfälle. CO2 wird als Tabellentest über alle zehn Stufen und die Stufengrenzen mit Quelle geprüft. Die Formeln nimmt vorher eine fachkundige Person ab. |
| Fristen | Tabellentest mit mindestens 30 Fällen, von der Kanzlei durchgesehen (Fälle siehe M7, dazu verlängerte Vermieterfristen). Alle Zeittests laufen mit eingefrorener Zeit (Paket `time-machine`), auch über die Zeitumstellung und den Jahreswechsel. |
| Buchhaltung | Eigenschaftstests für Summe null je Buchung, Wiederholbarkeit der Sollstellung ohne Doppelbuchung, Differenzbuchung bei rückwirkender Änderung und Obergrenze der Ausgleiche. Gleichzeitigkeitstest für lückenlose Buchungsnummern. Das tägliche Konsistenzkommando läuft auch in der automatischen Prüfung gegen den Testbestand. |
| Dateiformate | Je Format liegen feste Referenzdateien im Repository, die echten Bankdateien außerhalb des öffentlichen Repositories; camt und später pain (die SEPA-Zahlungsdateien der Stufe 2) werden gegen die Schemadateien der Deutschen Kreditwirtschaft geprüft. Dazu kommen Härtetests für XML (externe Entity, DTD, Größe) und ZIP, PDF/A mit veraPDF sowie CSV-Export mit Formelschutz und Kodierungsprobe. Der Vollexport wird über die Prüfwerte im Manifest und die Zeilenzahlen geprüft. |
| Änderungshistorie | Es gelten die sieben Pflichttests aus [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md): Vollständigkeit, Rechtematrix, Erfassung über alle Schreibwege, Negativtests als Laufzeitrolle, Manipulationserkennung, unabhängiger Prüfer, Stilprüfung. Dazu kommt je Meilenstein der Vollständigkeitstest über alle neuen Tabellen und ein Test, dass maskierte und verschlüsselte Felder nie im Klartext im Protokoll stehen. |
| Sicherheit | Rechte-Matrix-Test über alle Adressen der Anwendung (anonym, ohne zweiten Faktor, jede Rolle, mit und ohne Objektrecht). Suche nach bekannten Testwerten (IBAN, TOTP-Geheimnis, Sitzungs-Cookie, Personennamen) in `pg_dump` und in allen Protokolldateien. Injektionstests für Vorlagen und Uploads, Prüfung der Vorlagen auf eingebettete Skripte sowie `check --deploy`, `pip-audit` und Lockfile-Prüfung in jedem Lauf. |
| Betrieb | Je Auslieferung gibt es einen vollständigen Lauf auf leerer Maschine (Installation, Daten, Backup, Löschen, Wiederherstellung, Update von der Vorversion, PostgreSQL-Upgrade). Der monatliche Wiederherstellungstest ist selbst getestet, indem Datenbankabzug und Dokument absichtlich beschädigt werden. |
| Ressourcen | Feste Messläufe auf beiden Referenzgeräten je Meilenstein: Leerlauf, fünf Anmeldungen, 50 PDFs, Sollstellung für 300 Verträge, Backup. Ein Test prüft, dass schwere Bibliotheken nach dem Start von `web` nicht geladen sind. |
| Prüfmatrix | PostgreSQL 18 und 19, Django 6.1 und ab Verfügbarkeit die Vorabversionen von 6.2, Python 3.14 und 3.15. Tests laufen als Laufzeitrolle, Migrationen als Eigentümerrolle. Der Bau für arm64 läuft mindestens wöchentlich. |
| Rechtliche Inhalte | Vertragstexte, Fristentabellen, Abrechnungsaufbau, Kontenplan und Anlage-V-Zuordnung sind kein Softwaretest, sondern brauchen einen Prüfvermerk von Kanzlei oder Steuerberater mit Datum. Ein Test beim Bau des Auslieferungspakets verlangt diesen Vermerk an jeder ausgelieferten Systemvorlage. |

Die Abnahme eines Meilensteins läuft immer gleich ab:

1. Die Abnahmekriterien stehen als ausführbare Prüfliste im Repository.
2. Das Auslieferungspaket wird auf einem frischen Gerät installiert, nicht auf dem Entwicklungsrechner.
3. Die Prüfliste und die Messläufe auf den Referenzgeräten werden abgearbeitet und protokolliert.
4. Das Ergebnis wird dem Auftraggeber vorgeführt; er bestätigt den Status jeder Funktion in `Features.md`.
5. Befunde, auch aus den Pilotständen, werden als Regressionstests aufgenommen.

## Fertig-Definition für die Statuszeichen in `Features.md`

| Zeichen | Bedeutung in `Features.md` | Vergabe nach diesem Plan |
|---|---|---|
| ✅ | fertiggestellt | Nur wenn alle zehn Kriterien der folgenden Tabelle erfüllt sind und der Auftraggeber den Status bei der Abnahme bestätigt hat. |
| ⚠️ | unklar oder nicht vollständig fertiggestellt, mit Notiz | Sobald an der Funktion gearbeitet wurde und mindestens ein Kriterium fehlt. Die Notiz nennt genau den fehlenden Punkt. |
| ❌ | noch nicht begonnen oder nicht bearbeitet | Solange nichts begonnen wurde. Abgespaltene Restumfänge kommen als neue Zeile mit ❌ in die Liste. |

| Kriterium | Erfüllt wenn |
|---|---|
| Umfang | Der im Meilenstein beschriebene Umfang von Stufe 1 ist umgesetzt. Was die Beschreibung in `Research.md` darüber hinaus nennt, steht als eigene Zeile mit ❌ in `Features.md`. Das setzt voraus, dass der Auftraggeber die Statusregel aus Phase 0 bestätigt; sonst bleibt die Funktion ⚠️. |
| Abnahme | Alle Abnahmekriterien des Meilensteins sind auf einer frischen Installation aus dem Auslieferungspaket bestanden und dem Auftraggeber vorgeführt. |
| Tests | Rechenregeln haben Referenz- und Eigenschaftstests, Dateiformate haben Referenzdateien. Die automatische Prüfung ist fehlerfrei, einschließlich Vollständigkeit der Trigger, Rechtematrix, Feldregister und Vollständigkeit des Exports. |
| Rechte | Jede Ansicht der Funktion prüft Recht und Sichtbereich, und der Rechte-Matrix-Test deckt sie ab. |
| Änderungshistorie | Alle Tabellen der Funktion sind erfasst, und der Verlauf am Datensatz zeigt die Änderungen mit Nutzer. Heikle Lesezugriffe und Exporte erzeugen Zugriffsereignisse. |
| Datenschutz | Alle Felder sind im Feldregister eingestuft, haben eine Aufbewahrungsklasse und sind in Vollexport und Löschlauf berücksichtigt. Sensible Felder sind verschlüsselt oder maskiert. |
| Unveränderbarkeit | Was festgeschrieben sein muss (Buchungen, versandte Schreiben, freigegebene Abrechnungen, Dokumentversionen), kann die Laufzeitrolle nachweislich nicht ändern. |
| Sicherung | Die Daten und Dateien der Funktion sind in Backup und Wiederherstellungstest enthalten. Der Wiederherstellungslauf ist nach dem Meilenstein fehlerfrei. |
| Rechtliche Inhalte | Texte, Fristen, Zuordnungen und Parameter tragen eine Quelle und, wo vorgesehen, einen Prüfvermerk von Kanzlei oder Steuerberater. Ohne Vermerk bleibt die Funktion ⚠️ mit der Notiz „juristische oder steuerliche Freigabe fehlt“. |
| Qualität und Ressourcen | Es gibt keinen offenen Befund der Klassen falscher Betrag, Datenverlust oder Sicherheitslücke. Die Messläufe auf den Referenzgeräten bleiben im Budget. |

`Features.md` wird im selben Änderungssatz wie die Funktion aktualisiert. Eine Funktion mit ✅ fällt auf ⚠️ zurück, wenn ein späterer Meilenstein, ein Befund aus dem Pilotbetrieb oder eine Rechtsänderung eine Lücke zeigt.

## Ausblick: Stufe 2, Stufe 3 und Soll-Funktionen

Für die späteren Stufen gibt es noch keine Meilensteine, nur eine Reihenfolge von Paketen. Einige Funktionen sind in Stufe 1 bereits angelegt und müssen später nur abgeschlossen werden: „GoBD-konforme Buchung“ (Festschreibung und Storno aus M8), „Archiv mit Aufbewahrungsfristen“ (M3, M11), „Korrekturabrechnung mit Versionierung“ (M14), „Manuelle Zahlungserfassung“ (M8), „Versioniertes Regelwerk für Rechtsparameter“ (Grundgerüst aus M5) und Teile von „Geführter Einrichtungsassistent“ (M1, M4).

| Paket der Stufe 2 | Funktionen aus `Features.md` | Hinweis |
|---|---|---|
| 1, klein, direkt nach Version 1.0 | Verbuchung im Mieterkonto; Fristen und Wiedervorlagen; E-Rechnungs-Empfang; Datenexport für die Betriebsprüfung | Der E-Rechnungs-Empfang liest die Rechnungen mit dem Paket `factur-x` aus und belegt die Erfassung vor. |
| 2, Rechte und Mandanten | Rollen- und Rechtekonzept; Mandantenfähigkeit; Getrennte Buchungskreise und Bankkonten; Musterkontenrahmen und Buchungsvorlagen | Dazu gehören frei definierbare Rollen mit getrennter Zahlungsfreigabe, das Einschalten von Row-Level-Security, die Mandantenverwaltung und eine Kette je Mandant. |
| 3, Zahlungsverkehr | SEPA-Lastschrift mit Mandatsverwaltung; Zahlungsläufe mit Freigabe; Mehrstufiges Mahnwesen mit Mahnlauf; Empfängerüberprüfung im Zahlungsverkehr | Danach folgt der direkte Bankzugang über FinTS. Der Vorlauf beginnt schon während Stufe 1: Produktregistrierung bei der Deutschen Kreditwirtschaft samt Anfrage zur Verteilung der Produktkennung, Banktest für FinTS, Annahmetest der SEPA-Dateien. |
| 4, Umsatzsteuer und Gewerbe | Umsatzsteuer je Stellplatzvertrag; Gewerbemietvertrag; Umsatzsteuer bei Gewerbe- und Mischobjekten; E-Rechnungs-Ausgang; DATEV-Export | Der DATEV-Export braucht einen Probeimport bei einer Steuerkanzlei. Ein optionaler Java-Helfer für die Prüfung von E-Rechnungen (KoSIT, Mustang) kommt frühestens hier. |
| 5, Sondereigentum | Kombiniertes WEG- und SEV-Objektmodell; Übernahme der WEG-Einzelabrechnung in die Mieterabrechnung; Eigentümerabrechnung mit Auszahlung; Übergabepaket bei Verwalterwechsel; Unterjährige Verbrauchsinformation | Die unterjährige Verbrauchsinformation entsteht zusammen mit der Soll-Funktion „Datenaustausch mit Messdienstleistern“. |

| Block der Stufe 3 | Funktionen aus `Features.md` |
|---|---|
| 1, Stamm und Konten | Eigentümer- und Einheitenstamm mit Miteigentumsanteilen; Verteilerschlüssel mit Beschlussbezug; Eigene Bankkonten je Gemeinschaft; Bankkontenabstimmung |
| 2, Planung und Hausgeld | Wirtschaftsplan mit Vorschussberechnung; Hausgeld-Sollstellung aus dem Beschluss; Sonderumlagen; Rücklagenverwaltung mit Soll und Ist |
| 3, Abrechnung | Jahresabrechnung mit Gesamt- und Einzelabrechnung; Abrechnungsspitze als Beschlussvorlage; Vermögensbericht; Heizkosten in der WEG-Abrechnung; Eigentümerwechsel-Assistent; Forderungsaufstellung für Klage und Zwangsversteigerung |
| 4, Versammlung | Einladungsmanagement; Anwesenheit und Abstimmung; Niederschrift mit Unterschriften-Ablauf; Beschluss-Sammlung |

Hausgeld- und Eigentümerkonten der Stufe 3 nutzen das Nebenbuch aus M8 ohne Umbau. Für die Soll-Funktionen gilt:

| Gruppe | Funktionen aus `Features.md` | Voraussetzung |
|---|---|---|
| Geringer Zusatzaufwand, sobald die Grundlage steht | Abweichende Zahler; Rückstandsüberwachung mit Kündigungsschwelle; Verzugszinsberechnung; Bescheinigungen aus dem Mieterkonto; Plausibilitätsprüfung vor Freigabe; Anpassung der Vorauszahlungen; Zwischenablesung und Ersatzverteilung; Brennstoffbestandsführung; Betroffenenauskunft; Mieterwechsel-Ablauf; Wohnungsgeberbestätigung (§ 19 BMG); Leerstandsübersicht | Die ersten beiden nach M10, die Verzugszinsen mit dem Basiszinssatz im Regelwerk, Plausibilitätsprüfung und Vorauszahlungen nach M14, Zwischenablesung und Brennstoffbestand nach M16, die Betroffenenauskunft nach M11. |
| Abhängig von Rechtsänderungen | Indexmiete: Dämpfungsregel vorbereiten; Möblierungszuschlag berechnen und ausweisen; Zeit- und Kurzzeitmietverträge | Erst nach der Verkündung der Reform. Der zweite Rechenweg der CO2-Aufteilung wird vor seinem Inkrafttreten 2028 gebaut. |
| Abhängig von Fremddaten | Mieterhöhung bis zur Vergleichsmiete (§ 558 BGB); Mietpreisbremse-Prüfung bei Neuvermietung | Beide brauchen Gebiets- und Mietspiegeldaten. |

Portal und Vorgangsmanagement (Kategorie 9 in `Features.md`) folgen erst nach Mandantenfähigkeit und freiem Rollenkonzept; das Portal nutzt die Nutzerart Portal und einen eigenen Adressbereich. Instandhaltung, Energie und KI (Kategorien 11 bis 13) folgen danach nach Bedarf der Pilotnutzer. Für den Betrieb sind nach Version 1.0 vorgesehen: eine Variante ohne Docker für Debian, ein geprüfter DNS-01-Modus, Zeitstempel nach RFC 3161, Wiederherstellung auf einen beliebigen Zeitpunkt mit pgBackRest für professionelle Betreiber und eine Prüfung der Formatstände zweimal im Jahr.

## Grenzen und nicht Geprüftes

- Es wurde nichts gebaut, gemessen oder getestet. Alle Werte zu Arbeitsspeicher, Laufzeiten und Durchsatz sind Planwerte oder Schätzungen; verbindlich werden sie erst durch die Vorab-Tests der Phase 0.
- Schnitt, Reihenfolge und relative Größe der Meilensteine beruhen auf Planungserfahrung und sind nicht belegt. Aufwand in Zeit wurde bewusst nicht geschätzt.
- Alle Rechtsregeln stammen aus `Research.md` und sind nicht am Gesetzestext geprüft. Das gilt auch für die Angabe zur Mietrechtsreform vom 17.12.2026 und für die CO2-Änderung ab 2028.
- Durch Recherche belegt sind nur der Stand von Django 6.1.4 [1], die Python-Unterstützung von Django 6.1 [2], die PostgreSQL-Mindestversion von Django 6.2 [3] und die Version von `django-tasks-db` [4]. Die Termine der Vorabversionen von Django 6.2 stammen nur aus einer Drittquelle [5] und sind unsicher. Eine Freigabe von Django für PostgreSQL 19 wurde nicht gefunden. Die übrigen Versionsangaben der Fachpläne sowie die aktuellen Versionen von `import-linter`, `pytest-django` und `hypothesis` wurden nicht nachgeprüft.
- Stufe 1 ist für eine Person sehr groß. Ohne die Entscheidungen des Auftraggebers zu den Schnittlinien verschiebt sich Version 1.0 vor allem durch M7, M8 und M16.
- Noch nicht zugestimmt hat der Auftraggeber dem Passwortverfahren, der Mindesthardware von 2 GB RAM mit 64 Bit, der Auslieferung nur über Docker Compose und der Statusregel. Jede dieser Entscheidungen kann Meilensteine verändern.

## Quellen

1. [Django-Dokumentation: Versionshinweise zu Django 6.1.4][1]
2. [Django-Dokumentation: Versionshinweise zu Django 6.1.3][2]
3. [Django-Dokumentation: Versionshinweise zu Django 6.2 (Entwicklungsstand)][3]
4. [PyPI: Paketseite von django-tasks-db][4]
5. [ecorpit.com: Artikel zum Umstieg auf Django 6.2 LTS (Drittquelle)][5]

[1]: https://docs.djangoproject.com/en/stable/releases/6.1.4
[2]: https://docs.djangoproject.com/en/6.1/releases/6.1.3/
[3]: https://docs.djangoproject.com/en/dev/releases/6.2/
[4]: https://pypi.org/project/django-tasks-db/
[5]: https://ecorpit.com/django-6-2-lts-upgrade-from-5-2-2027/
