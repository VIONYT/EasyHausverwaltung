# Stack: Vorschlag für die self-hosted Web-App

Stand: 22.12.2026 · Status: Vorschlag, noch nicht entschieden

## Empfehlung in Kürze

- **Vorschlag:** ein Go-Programm mit eingebetteter SQLite-Datenbank und servergerendertem HTML (htmx). PDFs erzeugt Typst, Backups macht restic. Ab Stufe 2 kommt ein Java-Hilfsprogramm für Bankzugang und E-Rechnungs-Prüfung dazu, das nur bei Bedarf startet.
- **Warum:** Dieser Entwurf erfüllt die Vorgaben am besten, die du genannt hast: wenig Ressourcen, hoher Datenschutz, lückenlose Änderungshistorie, revisionssichere Speicherung und Backups. Im Leerlauf läuft ein einziger Prozess mit geschätzt 25 bis 50 MB RAM.
- **Preis dafür:** der höchste Entwicklungsaufwand der vier Entwürfe. Go bringt keine fertige Adminfläche und kein Formular-Framework mit, und Dateiformate wie camt, SEPA und DATEV werden Eigenbau.
- **Alternative:** Django mit PostgreSQL. Das entwickelt sich deutlich schneller und trägt Mandanten und Portal ohne Datenbankwechsel, braucht aber geschätzt 250 bis 400 MB RAM im Leerlauf und vier Container.
- **Vor der Festlegung nötig:** Messungen und Prototypen, siehe [Vor der Festlegung zu klären](#vor-der-festlegung-zu-klären). Alle RAM-Werte in diesem Dokument sind Schätzungen, gemessen wurde nichts.

## Vorgaben und Annahmen

Vorgaben vom 22.12.2026:

1. Ressourcenschonend: wenig RAM, CPU und Speicher, soweit technisch möglich.
2. Höchste Datenschutzanforderungen.
3. Passwörter über Post-Quantum-Hashes mit eigenem Salt je Nutzer.
4. Änderungshistorie aller Änderungen je Nutzer, in der Adminfläche einsehbar.
5. Revisionssichere Speicherung und revisionssichere Backups.

Annahmen, die nicht bestätigt sind und das Ergebnis beeinflussen:

- Entwicklung durch eine Person oder ein sehr kleines Team mit KI-Unterstützung.
- Eine Installation je Betreiber mit einigen bis einigen hundert Einheiten und wenigen gleichzeitigen Nutzern.
- Betrieb auf kleinem Server, Heimserver, NAS oder Mini-PC, auch durch technisch wenig versierte Betreiber.

## Wie der Vorschlag entstanden ist

Zwei Agenten haben die Grundlagen recherchiert: Sicherheit und Revisionssicherheit sowie die Fachbibliotheken je Programmiersprache. Darauf haben vier Agenten unabhängig je einen Stack entworfen, jeder aus einem anderen Blickwinkel. Drei Bewerter haben die Entwürfe verglichen, jeder mit einem Schwerpunkt, und dabei Sachfehler in den Entwürfen benannt. Die Korrekturen sind in diesen Vorschlag eingearbeitet.

| Entwurf | Sicherheit und Datenschutz | Betrieb und Ressourcen | Umsetzbarkeit | RAM im Leerlauf (Schätzung) |
|---|:-:|:-:|:-:|---|
| **Go-Kern mit SQLite, Java-Helfer nur bei Bedarf** | 48 von 60 | 50 von 60 | 24 von 50 | 25 bis 50 MB |
| Go mit SQLite ohne Helfer | 46 von 60 | 49 von 60 | 22 von 50 | 25 bis 45 MB |
| Java-Monolith mit SQLite | 39 von 60 | 37 von 60 | 34 von 50 | 150 bis 220 MB |
| Django mit PostgreSQL | 43 von 60 | 21 von 60 | 37 von 50 | 250 bis 400 MB |

Die Bewerter sind sich nicht einig: Zwei setzen den Go-Kern auf Platz 1, der dritte (Umsetzbarkeit) setzt Django auf Platz 1 und beide Go-Entwürfe ans Ende. Der Vorschlag folgt deinen Vorgaben, und die betreffen Sicherheit und Betrieb. Wenn schnelle Lieferung wichtiger ist als der Ressourcenbedarf, kippt die Empfehlung zu Django.

## Empfohlener Stack

| Baustein | Wahl | Begründung |
|---|---|---|
| Sprache | Go 1.27, statische Binärdatei für x86-64 und ARM64 | Kleiner Speicherbedarf, ein Prozess, Kompatibilitätsversprechen über viele Jahre. Die Standardbibliothek bringt TLS 1.3 mit Post-Quanten-Schlüsselaustausch und ML-DSA-Signaturen mit [7] [14]. |
| Web | Standardbibliothek (`net/http`, `html/template`), kein Framework | Kleine Lieferkette und Angriffsfläche. Sitzungen, Rechte und Formulare sind dafür Eigenbau. |
| Datenbank | SQLite im selben Prozess, eine Schreibverbindung | Kein Datenbankserver, Backup und Wiederherstellung sind eine Datei. Nötig ist SQLite ab 3.51.3, weil ältere Versionen einen seltenen Fehler mit stillem Datenverlust haben [10]. |
| Datenbanktreiber | `modernc.org/sqlite` (reines Go) | Kein C-Compiler nötig. Ausweichtreiber ist `mattn/go-sqlite3`, falls der Dauerlasttest Probleme zeigt [16]. |
| Oberfläche | Servergerendertes HTML mit htmx 2.x, eigenes CSS | Kein Build-Schritt, keine externen Schriften oder Dienste. htmx 4.0 ist erschienen, läuft aber noch nicht als Standardversion [15]. |
| PDF | Typst als Hilfsprogramm | Erzeugt PDF/A ohne Browser-Engine [18]. Typst ist noch Version 0.x, deshalb Version festlegen und Vorlagen gegen Referenz-PDFs testen. |
| Backup | restic 0.19.1 | Verschlüsselt auf dem eigenen Server, bevor Daten das Gerät verlassen [26] [13]. |
| Hintergrundjobs | Jobtabelle in SQLite, Zeitsteuerung im selben Prozess | Kein Redis, kein Cron. Schwere Jobs laufen nacheinander. |
| Bank und E-Rechnung (ab Stufe 2) | Java-Hilfsprogramm mit hbci4java, ebics-java-client, Mustang und KoSIT-Validator | In Go gibt es dafür nichts Fertiges. Der Helfer startet nur für einen Bankdialog oder eine Rechnungsprüfung, hat keinen Netzwerk-Port und keinen Zugriff auf Datenbank und Schlüssel [19] [20] [21]. |
| Auslieferung | Eine Binärdatei mit systemd-Unit oder ein Container-Image | Variante ohne Java für Stufe 1, Variante mit Java für Stufe 2. Im Heimnetz zusätzlich Caddy für das Zertifikat, weil die eingebaute Zertifikatsautomatik nur für öffentlich erreichbare Server funktioniert. |

Stufe 1 arbeitet beim Banking mit Dateien: Kontoauszüge im Format camt.053 importieren, Überweisungen und Lastschriften als SEPA-Datei exportieren. Das braucht weder Java noch eine Registrierung bei der Deutschen Kreditwirtschaft, die für den direkten Bankzugang per FinTS nötig ist [22].

## Umsetzung der Vorgaben

### Wenig Ressourcen

- Dauerhaft läuft ein Prozess. Typst, restic und der Java-Helfer starten nur für die jeweilige Aufgabe und beenden sich danach.
- Geschätzte Spitzen: Anmeldung plus 64 MB für Sekundenbruchteile, Typst 50 bis 150 MB je Dokument, restic 100 bis 300 MB, Java-Helfer 120 bis 250 MB.
- Mindesthardware nach Einschätzung der Bewerter: 1 GB RAM, auch für Stufe 1. Die Entwürfe nannten 512 MB; das geht nur, wenn nie zwei schwere Aufgaben gleichzeitig laufen.
- Datensparsamkeit: keine Telemetrie, keine externen Dienste, gekürzte IP-Adressen in Protokollen.

### Passwörter und die Vorgabe „Post-Quantum-Hashes“

Einen genormten Post-Quantum-Passwort-Hash gibt es nicht. Die Post-Quanten-Standards des NIST betreffen Schlüsselaustausch und Signaturen [4]. Passwort-Hashes sind anders gebaut: Ein Quantencomputer kann das Durchprobieren höchstens quadratisch beschleunigen, und speicherintensive Verfahren erschweren selbst das [5]. Mit 256 Bit Ausgabe bleibt ein Sicherheitsniveau von rund 128 Bit. Der Schwachpunkt ist in der Praxis das Passwort selbst.

Vorschlag, der die Absicht der Vorgabe erfüllt:

- **Verfahren:** Argon2id, die erste Wahl von OWASP und seit 2020 vom BSI empfohlen [1] [3] [25].
- **Salt:** 16 zufällige Bytes je Passwort, also je Nutzer ein eigener.
- **Parameter:** 64 MB Speicher, 3 Durchläufe, 256 Bit Ausgabe. Beim Einrichten wird auf die Hardware abgestimmt, aber nie unter das OWASP-Minimum von 19 MB und 2 Durchläufen.
- **Pepper:** zusätzlicher geheimer Schlüssel, der außerhalb der Datenbank liegt. Wer nur die Datenbank erbeutet, kann die Hashes damit nicht angreifen.
- **Passwortregeln nach NIST:** mindestens 15 Zeichen ohne zweiten Faktor, keine Zeichenregeln, kein Wechselzwang, Abgleich gegen eine mitgelieferte Sperrliste [2].
- **Anmeldung:** Passkeys als bevorzugtes Verfahren, TOTP als Rückfall, zweiter Faktor für alle internen Nutzer Pflicht.

Echte Post-Quanten-Verfahren setzt der Vorschlag dort ein, wo sie wirken:

- **Verbindung:** TLS 1.3 mit dem hybriden Schlüsselaustausch X25519MLKEM768. Das schützt mitgeschnittene Verbindungen vor späterer Entschlüsselung und ist in Go ohne Zusatzcode Standard [6] [7]. Das BSI empfiehlt, Post-Quanten-Verfahren so mit klassischen zu kombinieren [8].
- **Änderungshistorie:** Die Prüfpunkte werden doppelt signiert, klassisch und mit ML-DSA.
- **Schlüsselsicherung:** Das Schlüsselpaket wird mit einem hybriden Verfahren verschlüsselt.

Für `Features.md` und die Dokumentation schlagen die Grundlagen diese Formulierung vor: „quantenresistente Passwortspeicherung nach Stand der Technik (Argon2id, 256 Bit Ausgabe, eigener Salt je Nutzer, Pepper)“.

### Änderungshistorie je Nutzer in der Adminfläche

- **Erfassung in der Datenbank:** Für jede Fachtabelle werden Auslöser erzeugt, die bei jedem Anlegen, Ändern und Löschen den Zustand vorher und nachher protokollieren. Ein Test im Build prüft, dass keine Tabelle ohne diese Auslöser existiert.
- **Kein Schreiben ohne Nutzer:** Es gibt genau einen Schreibweg im Programm. Fehlt der handelnde Nutzer, bricht der Schreibvorgang ab.
- **Auch Zugriffe:** Anmeldungen, Fehlversuche, Exporte, Dokumentabrufe, Rechteänderungen und der Aufruf der Historie selbst werden protokolliert. Die Protokollierung lässt sich in der Oberfläche nicht abschalten.
- **Adminfläche:** Filter nach Nutzer, Objekt, Aktion und Zeitraum, Vergleich Feld für Feld, Reiter „Verlauf“ an jedem Datensatz, Export, Schaltfläche „Kette prüfen“.
- **Nicht im Protokoll:** Passwort-Hashes und Schlüssel erscheinen nie im Klartext, nur der Vermerk „geändert“.

Zwei Punkte, die die Bewerter als Fehler in den Entwürfen gefunden haben und die deshalb fest zum Vorschlag gehören:

- SQLite protokolliert das Überschreiben per `REPLACE` nur, wenn die Einstellung `recursive_triggers` eingeschaltet ist. Sie muss an sein, oder `REPLACE` wird verboten [9].
- Änderungen am Datenbankschema selbst erfasst kein Auslöser. Sie laufen nur über nummerierte Migrationen, vor denen automatisch ein Schnappschuss entsteht.

Löschpflichten nach der DSGVO und eine unveränderbare Historie widersprechen sich. Der Vorschlag löst das so: In der Prüfkette steht nur ein Fingerabdruck der Inhalte. Die Inhalte selbst liegen getrennt und werden nach Ablauf der Aufbewahrungsfrist in einem protokollierten Löschlauf entfernt, ohne dass die Kette bricht.

### Revisionssichere Speicherung

- **Nur anfügen:** Historie, Buchungen und Dokument-Metadaten lassen sich in der Datenbank nicht ändern oder löschen. Buchungen werden je Periode festgeschrieben, Korrekturen laufen über Storno und Gegenbuchung.
- **Prüfkette:** Jeder Eintrag enthält den Fingerabdruck des vorigen. Eine nachträgliche Änderung bricht die Kette.
- **Signierte Prüfpunkte:** Täglich und bei jedem Backup wird der Stand der Kette signiert und nach außen gegeben, in jedes Backup und auf Wunsch per E-Mail.
- **Prüfung von einem zweiten Gerät:** Ein eigener Prüfbefehl vergleicht ein Backup mit einem älteren, ausgelagerten Prüfpunkt.
- **Dokumente:** Jede Datei wird einmal unter ihrem Fingerabdruck abgelegt und nie überschrieben. Eine neue Fassung ist eine neue Datei. Aufbewahrungsfrist und Löschsperre stehen in den Metadaten.

Die ehrliche Grenze: SQLite kennt keine getrennten Datenbankrollen. Wer vollen Zugriff auf den Server und den Signaturschlüssel hat, kann alles neu versiegeln. Erreichbar ist deshalb Erkennung von Manipulation, keine Verhinderung, und auch die Erkennung nur, wenn Prüfpunkte den Server verlassen. Eine amtliche GoBD-Zertifizierung gibt es nicht; die Software kann einen GoBD-konformen Betrieb unterstützen, und der Betreiber muss eine Verfahrensdokumentation führen [23]. Eine Vorlage dafür gehört zum Lieferumfang.

### Revisionssichere Backups

- **Ablauf:** konsistenter Schnappschuss der Datenbank, Integritätsprüfung, Verzeichnis aller Dokument-Fingerabdrücke mit signiertem Prüfpunkt, dann verschlüsselt an zwei Ziele.
- **Unveränderbar:** Das zweite Ziel nimmt nur neue Daten an und erlaubt kein Löschen. Die App selbst hat keine Löschrechte auf die Backups.
- **Wiederherstellungstest:** monatlich automatisch, mit Ergebnis in der Adminfläche. Warnung, wenn das letzte Backup älter als 26 Stunden oder der letzte Test älter als 35 Tage ist.
- **Dauerwarnung**, solange kein externes Ziel eingerichtet ist.
- **Schlüsselpaket:** Beim Einrichten werden die Schlüssel als verschlüsselte Datei und als druckbares Notfallblatt exportiert. Ohne Bestätigung geht die Einrichtung nicht weiter, denn ohne Schlüssel sind Backups und verschlüsselte Felder verloren.
- **Wiederherstellung ohne die App:** restic und die SQLite-Datei genügen.

Zwei Korrekturen der Bewerter:

- S3-Speicher mit Objektsperre nennen alle Entwürfe als gleichwertiges Ziel. Das ist für restic nicht belegt und laut Forum schwierig einzurichten. Belastbar ist ein zweites Gerät mit `rest-server --append-only` [12].
- Alte Stände dürfen nur nach Zeit gelöscht werden, nicht nach Anzahl, und nie von dem Server aus, der gesichert wird. Sonst kann ein Angreifer echte Stände durch gefälschte verdrängen [11].

### Weitere Datenschutztechnik

- Sitzungen liegen serverseitig, in der Datenbank nur als Fingerabdruck. Erneute Anmeldung vor Bankauftrag, Export und Rechteänderung.
- Feldverschlüsselung für Bankzugangsdaten, TOTP-Geheimnisse, Steuer-ID und IBAN. Für den Zahlungsabgleich wird zur IBAN ein Suchwert geführt, der keinen Rückschluss erlaubt.
- Verschlüsselung des Datenträgers bleibt Aufgabe des Betreibers und wird in einer Betriebs-Checkliste abgefragt.
- Hochgeladene Dateien werden am Inhalt geprüft und nur als Anhang ausgeliefert.

## Fachfunktionen: was fertig ist und was Eigenbau wird

| Anforderung | Lösung | Reife |
|---|---|---|
| Kontoauszug importieren (camt.053) | Eigener Leser in Go mit Testdateien der Banken | Eigenbau |
| SEPA-Dateien erzeugen (pain.001, pain.008) | Eigenbau in Go, Prüfung gegen die offiziellen Schemata | Eigenbau |
| DATEV-Export | Eigener Schreiber nach DATEV-Formatbeschreibung; eine zertifizierte Bibliothek gibt es in keiner Sprache [24] | Eigenbau |
| PDF und PDF/A | Typst | brauchbar |
| Vorlagen und Vertragserstellung | Mitgelieferte Typst-Vorlagen, Textbausteine mit festen Platzhaltern; die Vertragstexte brauchen juristische Prüfung | Eigenbau |
| CSV-Import und -Export | Standardbibliothek | reif |
| Direkter Bankzugang per FinTS (Stufe 2) | hbci4java im Java-Helfer; die Anbindung ist Eigenbau und unerprobt | brauchbar |
| EBICS (Stufe 2) | ebics-java-client im Java-Helfer; kaum mit deutschen Banken belegt | brauchbar |
| E-Rechnung prüfen und lesen (Stufe 2) | Mustang und KoSIT-Validator im Java-Helfer | brauchbar |
| E-Rechnung ausstellen (später) | XML in Go erzeugen, Typst rendert PDF/A-1b, Mustang bettet ein [17] | Eigenbau |
| Fachlogik (Sollstellung, Abrechnungen, Mahnwesen) | Eigenbau in jedem Stack | Eigenbau |

## Risiken

- **Entwicklungsaufwand.** Die vielen Verwaltungsmasken sind ohne Framework Handarbeit, geschätzt das 1,5- bis 2-Fache von Django. Sicherheitsbausteine wie Sitzungen und Rechteprüfung müssen selbst gebaut und getestet werden.
- **Zwei Sprachen ab Stufe 2.** Go für den Kern, Java für den Helfer, dazu Typst und restic als Zusatzprogramme. Das sind mehrere Pfade für Build und Updates.
- **Bankanbindung unerprobt.** Wie sich hbci4java ohne Oberfläche steuern lässt, auch mit TAN-Freigabe und Empfängerüberprüfung, hat keine Quelle belegt.
- **Formate selbst pflegen.** Änderungen an camt, SEPA, DATEV und E-Rechnung muss das Projekt selbst nachziehen, etwa halbjährlich.
- **Mandanten und Portal.** Eine Datenbankdatei je Mandant passt für getrennte Firmen, aber schlecht, wenn Sachbearbeiter täglich über viele Eigentümer hinweg arbeiten. Ein Portal mit vielen gleichzeitigen Schreibern würde den Wechsel auf PostgreSQL erzwingen, und der ist eine echte Portierung.
- **Betreiberpflichten bleiben.** Datenträger verschlüsseln, externes Backup-Ziel einrichten, Schlüsselpaket sicher verwahren, Verfahrensdokumentation führen.

## Vor der Festlegung zu klären

Die Bewerter machen ihre Empfehlung von diesen Tests abhängig:

1. **Speicher messen** auf Geräten mit 512 MB und 1 GB RAM: Leerlauf, Anmeldung, Typst, restic und Java-Helfer.
2. **Absturztest für SQLite** mit dem Go-Treiber: Dauerlast und Stromausfall, ohne Datenverlust.
3. **Prototyp des Java-Helfers** mit hbci4java gegen zwei bis drei echte Banken: Umsatzabruf, Lastschrift, Überweisung mit Empfängerüberprüfung. Scheitert das, ist der Java-Monolith die Rückfallwahl.
4. **Kette Typst zu Mustang** für die E-Rechnung prüfen.
5. **camt.053 mit echten Bankdateien** und ein DATEV-Probeimport bei einer Steuerkanzlei.
6. **Registrierung bei der Deutschen Kreditwirtschaft** klären: je Betreiber oder für das Projekt.

## Alternative: Django mit PostgreSQL

Django wäre die bessere Wahl, wenn eine dieser Bedingungen zutrifft:

- Schnelle Lieferung ist wichtiger als der Ressourcenbedarf.
- Die professionelle Verwaltung mit mehreren Mitarbeitern, Mandanten und Portal ist von Anfang an das Hauptziel.

Was Django besser kann: Anmeldung, Rechte, Formulare, Migrationen und Adminfläche sind fertig. PostgreSQL kann als einziger Kandidat die Historie mit getrennten Datenbankrollen schützen, sodass das Programm selbst sie nicht ändern kann. Mandanten und Portal gehen ohne Datenbankwechsel.

Was dagegen spricht: geschätzt 250 bis 400 MB RAM im Leerlauf, vier Container, empfohlen 2 GB RAM. Der Wechsel auf eine neue PostgreSQL-Hauptversion ist für Selbstbetreiber eine Hürde, und die Wiederherstellung braucht Fachwissen. Ein freier EBICS-Client fehlt in Python.

Für den Go-Vorschlag bleibt PostgreSQL mit Rollentrennung als festgeschriebener Ausbaupfad, falls die professionelle Verwaltung zur Hauptzielgruppe wird.

## Offene Entscheidungen

1. **Go mit SQLite oder Django mit PostgreSQL?** Das ist die Abwägung zwischen Ressourcenbedarf und Entwicklungsgeschwindigkeit.
2. **Passwortspeicherung:** Ist Argon2id mit eigenem Salt und Pepper als Umsetzung der Vorgabe „Post-Quantum-Hashes“ in Ordnung?
3. **Zielhardware:** Reicht 1 GB RAM als Mindestanforderung, oder soll die App auch auf kleineren Geräten laufen?
4. **Direkter Bankzugang:** Schon in Stufe 1 nötig, oder reicht dort der Import und Export von Dateien?

## Grenzen dieses Vorschlags

- Nichts wurde gebaut oder gemessen. Alle Angaben zu RAM, Plattenbedarf und Aufwand sind Schätzungen.
- Die Recherche lief über Websuche. Seiten konnten nicht im Volltext abgerufen werden.
- Versionsstände stammen aus Suchtreffern vom Dezember 2026 und sind vor dem Baubeginn zu prüfen.
- Nicht geprüft: die Empfängerüberprüfung in hbci4java, das Zusammenspiel von restic mit S3-Objektsperre und die Lauffähigkeit von hbci4java und Mustang unter Java 25.

## Quellen

[1]: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
[2]: <https://pages.nist.gov/800-63-4/sp800-63b.html>
[3]: <https://www.rfc-editor.org/rfc/rfc9106>
[4]: <https://csrc.nist.gov/projects/post-quantum-cryptography/publications>
[5]: <https://arxiv.org/pdf/2110.04191>
[6]: <https://datatracker.ietf.org/doc/rfc10024/>
[7]: <https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/index.md>
[8]: <https://postquantum.com/security-pqc/bsi-tr-02102-cryptographic-guideline-update/>
[9]: <https://sqlite.org/lang_conflict.html>
[10]: <https://sqlite.org/releaselog/3_53_0.html>
[11]: <https://restic.readthedocs.io/en/stable/060_forget.html>
[12]: <https://forum.restic.net/t/any-way-to-get-restic-to-work-with-s3-object-locking-or-a-read-only-key/6858>
[13]: <https://restic.net/blog/2026-07-05/restic-0.19.1-released/>
[14]: <https://go.dev/doc/go1.27>
[15]: <https://four.htmx.org/announcements/2026-08-28-htmx-4.0.0-is-released>
[16]: <https://pkg.go.dev/modernc.org/sqlite@v1.64.0>
[17]: <https://github.com/ZUGFeRD/mustangproject/discussions/386>
[18]: <https://typst.app/docs/reference/pdf/>
[19]: <https://github.com/hbci4j/hbci4java>
[20]: <https://github.com/ebics-java/ebics-java-client>
[21]: <https://github.com/ZUGFeRD/mustangproject/releases>
[22]: <https://python-fints.readthedocs.io/en/stable/upgrading_3_4.html>
[23]: <https://www.spendesk.com/de/blog/gobd-konforme-software/>
[24]: <https://developer.datev.de/datev/platform/en/dtvf/formate/header>
[25]: <https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.pdf>
[26]: <https://restic.readthedocs.io/en/latest/design.html>

1. [OWASP: Password Storage Cheat Sheet][1]
2. [NIST SP 800-63B-4: Passwortregeln][2]
3. [RFC 9106: Argon2][3]
4. [NIST: Post-Quanten-Standards FIPS 203, 204, 205][4]
5. [Forschung zu Quantenangriffen auf speicherintensive Hashverfahren][5]
6. [RFC 10024: hybrider Schlüsselaustausch für TLS 1.3][6]
7. [Cloudflare: Unterstützung für Post-Quanten-TLS][7]
8. [Zusammenfassung der BSI TR-02102, Fassung 2026][8]
9. [SQLite: Konfliktauflösung und Auslöser][9]
10. [SQLite 3.53.0: Versionshinweise][10]
11. [restic: Regeln für das Entfernen alter Stände][11]
12. [restic-Forum: S3-Objektsperre][12]
13. [restic 0.19.1][13]
14. [Go 1.27: Versionshinweise][14]
15. [htmx 4.0.0: Ankündigung][15]
16. [modernc.org/sqlite][16]
17. [Mustang: Diskussion zur PDF/A-Eingabe][17]
18. [Typst: PDF-Ausgabe][18]
19. [hbci4java][19]
20. [ebics-java-client][20]
21. [Mustangproject: Versionen][21]
22. [python-fints: Produktregistrierung für FinTS][22]
23. [Übersicht zu GoBD-konformer Software][23]
24. [DATEV: Formatbeschreibung Buchungsstapel][24]
25. [BSI TR-02102-1: Kryptographische Verfahren][25]
26. [restic: Aufbau und Verschlüsselung][26]
