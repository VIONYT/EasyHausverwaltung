# Betrieb, Backup und Wiederherstellung

Teil des Umsetzungsplans, Übersicht in [Plan.md](../Plan.md). Stand: 23.12.2026. Es ist noch nichts umgesetzt.

## Das Wichtigste

- Ausgeliefert wird in Version 1.0 nur über Docker Compose: drei Dauerdienste (`db`, `web`, `worker`), im Regelfall `caddy` als vierter, dazu die Einmal-Läufe `db-pflege` und `migrate`. Die Zugangsdaten von Superuser und Eigentümerrolle liegen nie in `web` oder `worker`.
- Regelfall ist der Betrieb im Internet mit öffentlicher Domain; das hat der Auftraggeber am 23.12.2026 entschieden, gegen die Empfehlung „Heimnetz oder VPN“. TLS-Variante A mit automatischem Zertifikat von Let's Encrypt ist damit der geprüfte Weg in Version 1.0. Die Varianten B, C und D bleiben wählbar und dokumentiert, sind in Version 1.0 aber keine geprüften Wege. Die Anmeldeseite ist im Regelfall für jeden erreichbar; Fehler in Anmeldung, Sitzungsverwaltung oder Websicherheit und verspätete Updates wiegen deshalb schwerer (Abschnitt 5).
- Das unterstützte Minimum sind 2 GB RAM auf einem 64-Bit-System. Alle Speicher- und Plattenwerte in diesem Dokument sind Schätzungen, gemessen wird erst in einem Vorab-Test. Minimum und Compose-Festlegung sind am 22.12.2026 vom Auftraggeber zugestimmt, ebenso die Terminal-Befehle für Installation, Update und Wiederherstellung und 4 GB als Empfehlung; verbindlich wird das Minimum erst nach der Messung.
- PostgreSQL 18 ist festgeschrieben, PostgreSQL 19 wird mitgetestet. Der Wechsel der Hauptversion ist ein fester Befehl (`hv pg-upgrade`) und nutzt denselben Weg wie die Wiederherstellung.
- Ein Backup besteht aus einem Datenbankabzug, der Dokumentenablage und einem signierten Inhaltsverzeichnis. Das Programm restic sichert es verschlüsselt an zwei unabhängige Ziele. Als manipulationsfest belegt ist nur ein `rest-server` im Nur-Anfügen-Betrieb auf einem zweiten Gerät.
- Ein automatischer Wiederherstellungstest läuft monatlich. Die Wiederherstellung auf einem leeren Gerät ist ein Befehl (`hv restore`) und braucht nur das Schlüsselpaket und ein Backup-Ziel.
- Das Schlüsselpaket entsteht auf der Kommandozeile mit dem Programm age. Geht es oder seine Passphrase verloren, sind die Backups unlesbar; die Software kann das nicht ausgleichen. Das Notfallblatt ist deshalb Pflichtschritt der Einrichtung; dem hat der Auftraggeber am 23.12.2026 zugestimmt. Ein Mailserver für Warnmails bleibt freiwillig (ebenfalls am 23.12.2026 zugestimmt).
- Die App wird quelloffen unter der Copyleft-Lizenz AGPL-3.0-only veröffentlicht, also unter der AGPL in Version 3 und nur in dieser Version (Copyleft am 22.12.2026 entschieden, die Variante am 23.12.2026). Die Lizenzprüfung der Pakete läuft ab M1 in der automatischen Prüfung. Jedes vom Projekt veröffentlichte Image ist einem Commit zugeordnet und enthält die Übersicht der Drittlizenzen mit den Lizenztexten; zu jedem Release gibt es ein Quelltextarchiv. Beides entsteht in M17. Quelltext, Images und die Releases mit Bündel und Quelltextarchiv liegen bei GitHub (am 23.12.2026 entschieden); `hv update` lädt das Bündel und das App-Image von dort und die Images von PostgreSQL und Caddy aus den offiziellen Quellen. Veröffentlicht wird jetzt noch nichts; den Zeitpunkt bestimmt der Auftraggeber. Offen ist, wie der Quelltext der GPL- und LGPL-Teile der Image-Basis bereitgestellt wird; das ist vor der ersten Veröffentlichung eines Images festzulegen.
- Ein Teil der Sicherheit liegt beim Betreiber: externes Backup-Ziel, ausgelagertes Schlüsselpaket, Updates und eine jährliche Wiederherstellungsübung. Im Regelfall kommen eine eigene Domain mit DNS-Eintrag auf den Server, die erreichbaren Ports 80 und 443 und ein unveränderter Hostname hinzu. Weil vorerst keine Fachleute beauftragt werden, bestätigt der Betreiber außerdem die Aufbewahrungsfristen selbst, bewertet die offenen Datenschutzfragen selbst und lässt Vertragsvorlagen und Kontenplan in eigener Verantwortung prüfen; wer den Code ändert, bietet den Quelltext seiner Fassung an. Die Pflichten aus diesem Teil stehen als Liste in Abschnitt 13. Die vollständige Liste über alle Planteile steht in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md); die Checkliste des Einrichtungsassistenten verwendet die vollständige Liste.

## 1. Zielbild der Auslieferung

Ein Release ist ein Bündel aus der Compose-Datei `compose.yaml`, der Datei `.env` (Einstellungen `HV_VERSION`, `HV_PROFILE`, Hostname, TLS-Variante), Vorlagen für Caddy, je einer PostgreSQL-Konfiguration pro Hauptversion, dem Shell-Hilfsskript `hv` und den Anleitungen. Docker Compose startet mehrere Container, also voneinander abgeschottete Prozesse mit eigenem Dateisystem, aus einer Beschreibungsdatei. Es ist auf Servern, Mini-PCs und Netzwerkspeichern verbreitet und bündelt eine getestete Kombination aus App, PostgreSQL und Caddy unter einer Versionsangabe.

| Dienst | Art | Image | Aufgabe | Geheimnisse im Container |
|---|---|---|---|---|
| `db` | Dauerdienst | offizielles `postgres`-Image 18, Debian-Variante [1] | Datenbank; der Port wird nie nach außen veröffentlicht. | Superuser-Passwort aus Datei |
| `web` | Dauerdienst | App-Image | Django-Anwendung unter Gunicorn; kein ausgehender Internetzugang. | Passwort von `hv_app`, `SECRET_KEY`, Pepper, Feldschlüssel, Suchschlüssel |
| `worker` | Dauerdienst | App-Image | Hintergrundaufgaben, Zeitsteuerung, Backup, Warnmails. | wie `web`, dazu Signaturschlüssel für Prüfpunkte, restic-Passwörter, Zugang zum Backup-Ziel, Passwörter von `hv_backup` und `hv_restoretest`. Das SMTP-Passwort steht feldverschlüsselt in der Datenbank (Dokument 03). |
| `caddy` | Dauerdienst, abschaltbar | offizielles Caddy-Image, neueste 2.11.x | TLS, Weiterleitung, Komprimierung. | nur in TLS-Variante B ein DNS-Token |
| `db-pflege` | Einmal-Lauf | App-Image | Legt als Superuser Rollen und Rechte an und gleicht sie ab. | Superuser-Passwort |
| `migrate` | Einmal-Lauf | App-Image | Führt als `hv_owner` die Migrationen aus und prüft die Trigger der Änderungshistorie. | Passwort von `hv_owner` |

Der Pepper ist der geheime Zusatzwert der Passwortspeicherung, Feldschlüssel verschlüsseln einzelne Datenbankfelder; beides ist in [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md) ausgeführt. Die Trigger der Änderungshistorie sind Datenbankregeln, die jede Änderung im Schema `protokoll` festhalten (siehe [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md)).

`web` und `worker` starten erst, wenn `db-pflege` und danach `migrate` erfolgreich beendet sind. `migrate` verweigert die Arbeit, solange `web` oder `worker` noch ein Lebenszeichen senden. `web` und `worker` brechen den Start ab, wenn ihre Datenbankrolle Superuser oder Eigentümer ist. Damit liegen die Zugangsdaten, mit denen sich Tabellenstruktur und Trigger ändern ließen, nie in einem dauerhaft laufenden Container.

Es gibt zwei Netze: ein internes ohne Internetzugang (`db`, `web`, `worker`, Einmal-Läufe) und ein äußeres (`caddy`; `worker` zusätzlich für Mailversand, Backup-Ziel, den TLS-Selbsttest gegen die eigene öffentliche Adresse und die einschaltbaren Online-Abfragen). Benannte Volumes, also von Docker verwaltete Datenbereiche, halten Datenbankdaten, Dokumente, die Zwischenablage des Backups und die Caddy-Daten. Verzeichnisse des Wirtsystems werden nur für `./secrets`, `./export` und den lokalen Backup-Datenträger eingehängt. Alle Container laufen ohne root-Rechte, mit schreibgeschütztem Root-Dateisystem, ohne Sonderrechte des Linux-Kerns, mit `no-new-privileges`, einem Speicherlimit je Dienst und Log-Rotation (5 Dateien zu je 10 MB). Unterstützt wird nur Linux auf x86-64 und ARM64 mit 64-Bit-System.

Ein einziges App-Image dient `web`, `worker` und den Einmal-Läufen. Basis ist Python 3.14 (slim) auf Debian trixie für amd64 und arm64; Python 3.15 läuft nur in der automatischen Prüfung, die bei jeder Änderung am Quelltext alle Tests ausführt. Das Image enthält die Abhängigkeiten aus einer uv-Lockdatei mit Hashes, Pango für die PDF-Erzeugung mit WeasyPrint, die PostgreSQL-Clients 18 und 19 aus dem PGDG-Repository sowie restic 0.19.1 [18] und age ab 1.3 [24] als geprüfte Binärdateien. Beide Client-Versionen sind nötig, weil `pg_dump` zur Hauptversion des Servers passen muss und beim Hauptversionswechsel der neue Client den alten Server sichert. Alle Images werden mit Tag und Digest (Prüfsumme des Image-Inhalts) festgeschrieben.

Die App wird quelloffen unter der Copyleft-Lizenz AGPL-3.0-only veröffentlicht, also unter der AGPL in Version 3 und nur in dieser Version (Entscheidung 3 in 07: Copyleft am 22.12.2026 entschieden, die Variante am 23.12.2026). Für die Auslieferung folgt daraus: Beim Bau gleicht eine Lizenzprüfung alle Pakete aus der Lockdatei mit einer Positivliste ab und bricht bei einer unbekannten Lizenz ab; sie läuft ab M1 in der automatischen Prüfung. Jedes vom Projekt veröffentlichte Image ist über Tag und Image-Label genau einem Commit zugeordnet und enthält eine beim Bau erzeugte Übersicht der Drittlizenzen mit allen Lizenztexten. Zu jedem Release gibt es ein Quelltextarchiv. Die Übersicht der Drittlizenzen, die Lizenzdateien und das Quelltextarchiv entstehen in M17 (siehe [06 Meilensteine](06-meilensteine.md)). Für die Teile der Image-Basis unter GPL und LGPL (Debian, Pango) genügen Lizenztexte nach dem Recherchestand nicht; nötig sind ein Weg zum Quelltext und eine Stückliste je Image. Diese Festlegung ist offen und vor der ersten Veröffentlichung eines Images zu treffen; sie steht bei den offenen Resten von Entscheidung 3 in 07 und als Arbeit in M17. Die Pakete und Bibliotheken unter LGPL, hier `psycopg` und Pango, werden unverändert bezogen und weder in das eigene Repository kopiert noch verändert; die Images von PostgreSQL und Caddy kommen unverändert aus den offiziellen Quellen. `psycopg` wird im Image gegen die libpq aus dem PGDG-Repository gebaut und nicht als Paket `psycopg-binary` mit gebündelter libpq bezogen (Empfehlung der Recherche, im Vorab-Test zum Bau der Images mit zu prüfen). Die Lizenz von `django-tasks-db` ist unbelegt und wird vor dem ersten Einsatz des Pakets geprüft. Dass die geplanten Abhängigkeiten mit der AGPL-3.0-only vereinbar sind, gilt nach dem Recherchestand auch für die Variante „nur Version 3“ unverändert und ist nicht rechtlich geprüft; die Lizenzen der einzelnen Pakete führt [05 Fachbausteine und Dateiformate](05-fachbausteine-und-dateiformate.md).

Die Ablage hat der Auftraggeber am 23.12.2026 entschieden (Rest von Entscheidung 3 in 07): Der Quelltext liegt im bestehenden Repository des Projekts auf GitHub, die fertigen Images liegen in der Registry von GitHub, und die Releases mit Bündel und Quelltextarchiv liegen ebenfalls bei GitHub. `hv update` lädt das Bündel und das App-Image von dort; die Images von PostgreSQL und Caddy lädt er unverändert aus den offiziellen Quellen (Abschnitt 11). Das Repository ist heute nicht öffentlich. Veröffentlicht wird jetzt noch nichts; den Zeitpunkt bestimmt der Auftraggeber, und die Lizenzpflichten greifen erst mit der Veröffentlichung oder Weitergabe. Aus der Ablage folgt ohne eigene Entscheidung, dass die automatische Prüfung mit GitHub Actions läuft und Dependabot die Vorschläge für neue Versionen der Abhängigkeiten macht; beides ist vorgesehen und nicht erprobt.

Im öffentlichen Repository liegen nur selbst erzeugte Testdateien. Öffentlich verfügbare Beispieldateien von Banken und Musterabrechnungen von Messdiensten liegen außerhalb des Repositorys in einem lokalen Testverzeichnis; dasselbe gilt für die Schemadateien der Deutschen Kreditwirtschaft, solange ihre Weitergabe nicht geklärt ist (Dokument 05). Die Tests gegen diese Dateien lesen aus diesem Verzeichnis und laufen deshalb nur dort, wo es eingerichtet ist; die Tests mit den selbst erzeugten Dateien laufen bei jeder Änderung in der automatischen Prüfung.

| Baustein | Festlegung | Begründung |
|---|---|---|
| App-Server | Gunicorn 27.0.1 [11], Worker-Klasse `gthread`, `--preload`, `max-requests` 2000 mit Streuung, Timeout 60 s. Sparprofil: 1 Worker mit 4 Threads. Standardprofil: 2 Worker mit je 4 Threads. | Wenige gleichzeitige Nutzer, die Last ist Ein- und Ausgabe. Gunicorn ist der Standard für Django und reines Python. |
| Statische Dateien | WhiteNoise (gefunden: 6.12.0) im Web-Prozess mit gehashten Dateinamen und vorab komprimierten Dateien. Dokumente liefert nur eine Django-View mit Rechteprüfung aus, nie Caddy direkt. | Kein gemeinsames Volume mit Caddy nötig. Die App läuft auch hinter einem fremden Proxy. |
| Hintergrundaufgaben | Tasks-Schnittstelle von Django mit dem Paket `django-tasks-db` [10], Befehl `db_worker`. Ein Prozess, Aufgaben nacheinander, Abfrageintervall 2 s (Sparprofil 5 s). | Kein Redis, kein Celery, nur eine Datenbank. |
| Zeitsteuerung | Planer-Thread im Worker-Prozess, der jede Minute eine Plantabelle prüft. Fälligkeit richtet sich nach der Zeit seit dem letzten erfolgreichen Lauf; verpasste Läufe werden beim Start nachgeholt. | Heimserver und Netzwerkspeicher sind nachts oft aus. Feste Uhrzeiten ließen Backups ausfallen. |
| Verbindungspool | Pool von Django über psycopg 3 [8]: `web` mit `min_size` 1 und `max_size` 4, `CONN_MAX_AGE` 0, kein eigener `check`-Eintrag [9]. `worker` ohne Pool mit zwei festen Verbindungen. | Im Leerlauf bleibt eine statt vier Verbindungen offen. Jede kostet auf der Serverseite mehrere MB [14]. |

Für Aufgaben gelten vier Regeln: Argumente enthalten nur Kennungen und nie Personendaten, Ergebnisse werden nach 14 Tagen gelöscht, die Aufgabentabellen sind von den Triggern der Änderungshistorie ausgenommen, und alle Aufrufe laufen über ein dünnes eigenes Modul. Das Modul begrenzt das Risiko, dass `django-tasks-db` noch eine Version 0.x mit einem einzelnen Betreuer ist; Rückfall ist eine eigene Jobtabelle (geschätzt 150 Zeilen). Schwere Bibliotheken (WeasyPrint, lxml) werden nur im `worker` und erst in der Aufgabe geladen; ein Test prüft, dass sie nach dem Start von `web` nicht geladen sind. Wegen des Pools darf der Nutzer- und Mandantenkontext nur transaktionslokal gesetzt werden, sonst wandern Sitzungswerte in fremde Anfragen (siehe [01 Architektur und Datenmodell](01-architektur-und-datenmodell.md)).

Der Zeitplan in Ortszeit: Prüfpunkt und Prüfung der Prüfketten kurz nach Mitternacht, Backup 01:30, Sollstellung 02:30, Fristen 06:00, Selbstprüfung stündlich, Vollprüfung der Prüfketten (Prüfstufe B aus Dokument 02) und Prüfung der restic-Bestände sonntags, Wiederherstellungstest am ersten Sonntag im Monat, Aufräumen von Sitzungen und Aufgabenergebnissen wöchentlich. Ein eindeutiger Schlüssel aus Aufgabe und Sollzeit verhindert Doppelläufe.

Verworfen wurden Werkzeuge mit eingebundenem `docker.sock` wie Watchtower (root-gleiche Rechte, umgeht die Sicherung vor der Migration), Kubernetes, Redis mit Celery, PgBouncer, eine Alpine-Basis, ein eigener Cron-Dienst und der App-Server Granian (widersprüchliche Speicherangaben, wird im Vorab-Test gegengeprüft). Ein Sammel-Container mit Prozess-Supervisor spart keinen Speicher, weil Prozesse und nicht Container den Speicher kosten, hebt aber die Trennung der Geheimnisse auf. Eine Variante ohne Docker (Debian 13 mit systemd) ist für Version 1.0 nicht vorgesehen.

## 2. Ressourcen und Mindesthardware

Alle Werte dieses Abschnitts sind Schätzungen. Sie stützen sich auf wenige fremde Messungen an Minimal-Anwendungen und einen Aufschlag für eine echte Anwendung; selbst gemessen wurde nichts.

| Posten | Leerlauf (Schätzung) | Anhaltspunkt |
|---|---|---|
| `web` | 90 bis 140 MB mit einem Worker, 150 bis 220 MB mit zwei | Minimal-Django mit Adminfläche: 96 MB je Worker, 58 MB bei anteiliger Zählung geteilter Seiten [12] |
| `worker` | 70 bis 110 MB | kein fremder Messwert |
| `db` | 40 bis 90 MB im Sparprofil | PostgreSQL 18 läuft mit 140 MB Containerlimit [13] |
| `caddy` | 20 bis 40 MB | fremder Bericht: 29 MiB als Heim-Proxy |
| Dienste zusammen | Sparprofil 230 bis 350 MB, Standardprofil 300 bis 450 MB | Summe |
| Docker-Daemon und Betriebssystem | 80 bis 150 MB und 100 bis 200 MB | ungemessen |
| Gerät insgesamt | rund 450 bis 700 MB | Summe |

Spitzen kommen hinzu: eine Anmeldung rund 64 MB (Argon2id), ein PDF-Lauf 100 bis 300 MB, ein restic-Lauf 100 bis 300 MB. PDF-Erzeugung und restic laufen nie gleichzeitig. Plattenbedarf: Images 1,0 bis 1,3 GB und während eines Updates das Doppelte, Datenbank 0,2 bis 1 GB, Dokumente 1 bis 10 GB, Zwischenablage einmal die Datenbankgröße, lokales Backup das 1,5- bis 2-Fache der Daten.

| Merkmal | Unterstütztes Minimum | Empfohlen |
|---|---|---|
| Arbeitsspeicher | 2 GB | 4 GB |
| Prozessor | 2 Kerne, 64 Bit | 2 bis 4 Kerne, 64 Bit |
| Datenträger | 32 GB SSD | 64 GB SSD und ein zweiter Datenträger für das lokale Backup |
| Profil | Sparprofil, Auslagerungsspeicher (Swap oder zram) aktiv | Standardprofil |

Geräte mit 1 GB RAM sind nicht unterstützt: Docker-Daemon und Betriebssystem lassen dort im Leerlauf geschätzt 300 bis 500 MB frei, und eine einzige Spitze führt zum Auslagern oder zum Abbruch. Ein Betrieb auf SD-Karte ist ausgeschlossen. Als empfohlene Geräte gelten ein Raspberry Pi 4 oder 5 mit 4 GB und SSD, ein Mini-PC oder ein Netzwerkspeicher mit mindestens 4 GB. Minimum und Empfehlung sind am 22.12.2026 vom Auftraggeber zugestimmt; verbindlich werden die Mindestwerte erst nach der Messung, und erst dann werden sie veröffentlicht.

„Ressourcenschonend“ heißt bei Django mit PostgreSQL: kein Redis, kein Celery, kein Suchdienst, kein Node und keine dauerhaft laufende Java-Laufzeit; drei bis vier kleine Dienste; Prozessorlast im Leerlauf nahe null; Spitzen werden nacheinander abgearbeitet und sind je Dienst begrenzt. Es heißt nicht, dass die App so sparsam ist wie eine einzelne Go-Binärdatei mit SQLite: Django mit PostgreSQL liegt grob beim Fünf- bis Zehnfachen (Schätzung). Das lässt sich nicht wegoptimieren, nur begrenzen und offen benennen. Die Maßnahmen dafür:

- Ein Gunicorn-Worker mit Threads und `--preload`; Argon2id ist je Web-Prozess auf einen gleichzeitigen Hash begrenzt.
- Schwere Bibliotheken nur im `worker` und erst bei Bedarf; der Aufgaben-Prozess startet sich nach großen Läufen neu, damit Speicher an das System zurückgeht.
- Zeitsteuerung und Zustandsprüfungen der Container ohne Start eines Python-Prozesses; PostgreSQL mit kleinen Puffern, wenigen Hintergrundprozessen und Verbindungspool (Abschnitt 3).
- `MALLOC_ARENA_MAX` 2, restic mit `GOGC` 20 und einem Kern; Stapel-PDFs Dokument für Dokument, schwere Prüfungen nur nachts, `pg_dump` unkomprimiert, damit restic gleiche Blöcke nur einmal speichert.
- Keine Telemetrie und keine ausgehenden Verbindungen außer den eingerichteten.

Spätere Stufen brauchen keinen Umbau: Ein Portal verlangt nur mehr Gunicorn-Worker und höhere Verbindungsgrenzen. Sollte Stufe 2 für Bankzugang oder E-Rechnung einen Java-Helfer brauchen, käme er als eigene Image-Variante und als Kindprozess des `worker`; dessen Speicherlimit stiege um rund 250 MB und das Minimum auf 4 GB RAM (Schätzung). Alle Mandanten liegen in einer Datenbank: ein Backup für alle, die Herausgabe je Mandant läuft über die Exportfunktion der App.

## 3. PostgreSQL

### Version und Anlage

| Punkt | Festlegung | Begründung |
|---|---|---|
| Hauptversion | PostgreSQL 18, festgeschrieben auf die aktuelle Wartungsversion (bei Planungsstand 18.7 vom 12.11.2026 [3]). | PostgreSQL 19.0 ist am 19.11.2026 erschienen und hat noch kein Wartungsrelease [2]. |
| PostgreSQL 19 | Läuft von Anfang an in der automatischen Prüfung mit, wird frühestens nach 19.2 Standard. | Django 6.1 nennt PostgreSQL ab 15, Django 6.2 ab 16 [4][5]. Ein ausdrücklicher Testnachweis für 19 wurde nicht gefunden. |
| Unterstützungsregel | Die App unterstützt immer zwei benachbarte Hauptversionen. Die Adminfläche warnt 12 Monate vor dem Pflegeende der installierten. | PostgreSQL 18 wird voraussichtlich bis November 2030 gepflegt (unbelegt). |
| Datenverzeichnis | Volume auf `/var/lib/postgresql`; die Daten liegen darunter je Hauptversion getrennt. | Ab Image 18 Pflicht. Der alte Pfad führt laut Image-Dokumentation zu Datenverlust beim Neuanlegen des Containers [1]. |
| Zeichensatz und Sortierung | UTF-8 mit eingebautem Locale-Anbieter `C.UTF-8`, Prüfsummen an. Deutsche Sortierung nur zur Abfragezeit über eine ICU-Kollation. | Indizes hängen nicht an Bibliotheksversionen des Basis-Images (unbelegt, im Vorab-Test zu bestätigen). |

### Sparkonfiguration

| Einstellung | Sparprofil | Standardprofil |
|---|---|---|
| `shared_buffers` | 32 MB | 128 MB |
| `work_mem` | 2 MB | 4 MB |
| `maintenance_work_mem` | 16 MB | 64 MB |
| `max_connections` | 12 | 20 |
| `autovacuum_max_workers` | 1 | 2 |

In beiden Profilen gilt: `io_method` auf `sync` (kein Pool aus Ein- und Ausgabeprozessen), `jit` aus, keine parallelen Abfragen, logische Replikation aus, `max_wal_size` 256 MB, `idle_in_transaction_session_timeout` 60 s, `statement_timeout` 30 s für Verbindungen des Dienstes `web` und 10 Minuten für den Dienst `worker` (je Verbindung gesetzt, weil beide die Rolle `hv_app` nutzen), `lock_timeout` 10 s für `hv_app` und ein eigenes `lock_timeout` für Migrationen. Nie angetastet werden `fsync`, `full_page_writes`, `synchronous_commit` und die Prüfsummen; gespart wird an Speicher, nicht an Datensicherheit. Die Werte sind Planwerte und werden im Vorab-Test überprüft. Anhaltspunkte sind ein Bericht über PostgreSQL 18 mit `shared_buffers` 32 MB und 25 Verbindungen unter 140 MB Limit [13] und ein Vortrag, der bis zu 10 MB je neuer Verbindung nennt [14]. Jede Hauptversion bekommt eine eigene Konfigurationsdatei, weil PostgreSQL 19 die Einstellung `io_workers` entfernt hat und laut einem Bericht mit einer 18er-Datei nicht startet [15].

### Rollen

| Rolle | Art | Zweck | Benutzt von |
|---|---|---|---|
| `hv_owner` | Anmelderolle, kein Superuser | Besitzt Datenbank und Objekte; nur für Migrationen. | `migrate` |
| `hv_laufzeit` | Gruppenrolle ohne Anmeldung | Trägt die Laufzeitrechte: keine Strukturänderungen, kein `TRUNCATE`. | niemand direkt |
| `hv_app` | Anmelderolle, Mitglied von `hv_laufzeit` | Laufzeitzugang der Anwendung. | `web`, `worker` |
| `hv_backup` | Anmelderolle | Liest alle Daten über `pg_read_all_data` und erhält zusätzlich das Rollenattribut `BYPASSRLS`, sobald Row-Level-Security eingeschaltet ist, weil `pg_dump` sonst an der ersten Tabelle mit Zeilenregeln abbricht; schreibt nichts. | Backup im `worker` |
| `hv_restoretest` | Anmelderolle | Darf Datenbanken anlegen, hat keinen Zugriff auf die Produktivdatenbank. | Wiederherstellungstest im `worker` |

`db-pflege` legt diese Rollen bei jedem Start an und gleicht sie ab; der Lauf ist wiederholbar, ohne etwas zu verändern, das schon stimmt. Das Recht `CONNECT` wird `PUBLIC` entzogen. Weil die Rollen feste Namen haben und bei jedem Start erzeugt werden, braucht die Wiederherstellung keine Rollen aus dem Backup. Die Init-Skripte des `postgres`-Images laufen nur bei leerem Datenverzeichnis und taugen deshalb nicht für spätere Rollenänderungen [1]. Als Notzugang für den Betreiber dient `psql` im `db`-Container über den lokalen Socket, aufgerufen über einen protokollierten `hv`-Befehl.

### Wechsel der Hauptversion

Der Befehl `hv pg-upgrade` ist ab Version 1.0 fester Bestandteil. Er sichert die Datenbank und spielt sie in die neue Version zurück:

1. Vorprüfung: freier Platz mindestens das 2,5-Fache der Datenbank, frisches Backup vorhanden, App unterstützt die Zielversion.
2. `web` und `worker` stoppen.
3. Sicherung mit dem `pg_dump` der neuen Version an beide Backup-Ziele.
4. Neuer `db`-Container mit neuem Datenverzeichnis im selben Volume.
5. Rollen anlegen (`db-pflege`), Datenbankabzug mit `pg_restore` zurückspielen, `ANALYZE` ausführen.
6. Prüfung: Zeilenzahlen gegen das Manifest, Prüfketten, Trigger vollständig.
7. `web` und `worker` starten.

Das alte Datenverzeichnis bleibt 30 Tage unberührt; der Rückweg ist das Zurücksetzen der Hauptversion in der `.env`. Die Datenbank ist klein (geschätzt Hunderte MB), der Weg dauert Minuten und nutzt denselben Code wie die monatlich geübte Wiederherstellung. Das Programm `pg_upgrade` bleibt ein dokumentierter Expertenweg für Datenbanken über etwa 20 GB, weil es Fremd-Images braucht und mehr Fehlerbilder hat. Dauerhaft auf einer Hauptversion zu bleiben scheidet aus: Die Pflege endet nach fünf Jahren, die Aufbewahrung läuft acht bis zehn Jahre. Der Sprung von 18 nach 19 wird vor Baubeginn geprobt und läuft danach bei jedem Release in der automatischen Prüfung.

## 4. Ersteinrichtung und Geheimnisse

Die Einrichtung hat zwei Teile: den Befehl `hv init` auf der Kommandozeile und einen Assistenten im Browser, der nur mit einem Einmal-Token erreichbar ist. Ohne Token könnte der Erste, der den Port erreicht, die Installation übernehmen. Im Regelfall ist die Installation aus dem Internet erreichbar; das Einmal-Token ist deshalb eine Voraussetzung dieses Betriebs (Abschnitt 5).

1. `hv init` fragt Hostname und TLS-Variante ab (Regelfall ist Variante A, Abschnitt 5), erzeugt alle Geheimnisse als einzelne Dateien in `./secrets`, schreibt die `.env` und erzeugt das Schlüsselpaket in `./export`.
2. `hv init` startet die Dienste und gibt die Einrichtungsadresse mit Einmal-Token aus.
3. Der Assistent führt die Selbstprüfung aus (Abschnitt 12).
4. Der Betreiber legt das Admin-Konto an und richtet den zweiten Faktor ein; er ist Pflicht, Wiederherstellungscodes werden ausgegeben.
5. Der Betreiber bestätigt das Schlüsselpaket, indem er den Prüfcode vom Notfallblatt eintippt; der Assistent nennt die Folgen eines Verlusts im Klartext. Das ist ein Pflichtschritt: Der Assistent geht erst weiter, wenn der Prüfcode bestätigt ist. Dem hat der Auftraggeber am 23.12.2026 zugestimmt (Entscheidung 11 in 07).
6. Der Betreiber richtet die Backup-Ziele ein. Die Zugangsdaten gibt er auf der Kommandozeile über das Skript `hv` ein, weil nur `worker` sie lesen darf; der Assistent prüft die Verbindung und löst sofort ein Erstbackup und eine kleine Probe-Wiederherstellung aus. Weil das Schlüsselpaket aus Schritt 1 den Zugang noch nicht enthält, folgt `hv keys export` mit neuer Bestätigung des Prüfcodes. „Später“ ist möglich, erzeugt aber eine Dauerwarnung.
7. Der Betreiber kann den Mailversand für Warnmails eintragen und eine Testmail auslösen. Ein Mailserver bleibt freiwillig; dem hat der Auftraggeber am 23.12.2026 zugestimmt (Entscheidung 12 in 07). Ohne Mailserver sieht Warnungen nur, wer sich anmeldet.
8. Der Betreiber hakt die Liste der Betreiberpflichten ab; das Datum wird gespeichert. Seit den Entscheidungen vom 22.12.2026 gehören vier Punkte dazu: Er bestätigt die Aufbewahrungsfristen, er nimmt zur Kenntnis, dass er die offenen Datenschutzfragen selbst bewertet, er bestätigt, dass Vertragsvorlagen und Kontenplan ungeprüft sind und er sie in eigener Verantwortung prüfen lässt, und er nimmt zur Kenntnis, dass er bei eigenen Änderungen am Code den Quelltext anbieten muss (Abschnitt 13). Im Modus „einfach“ ist die Bestätigung zum Kontenplan zugleich die einmalige Bestätigung nach Dokument 01.

Geheimnisse liegen als einzelne Dateien in `./secrets` und werden über Compose-Secrets nur in die Dienste eingehängt, die sie brauchen (Tabelle in Abschnitt 1). In der `.env` und in Umgebungsvariablen stehen keine Geheimnisse, weil diese in `docker inspect` und in Prozesslisten sichtbar wären. Eine Passphrase beim Start wurde verworfen, weil sie unbeaufsichtigte Neustarts verhindert. Unsicher ist das Rechteverhalten: Compose bildet Datei-Secrets als eingehängte Datei ab, es gelten die Rechte der Datei auf dem Wirtsystem, und die Optionen `uid`, `gid` und `mode` wirken dort vermutlich nicht [23]. Das Skript `hv` muss deshalb Besitzer und Rechte passend zur Nutzerkennung im Container setzen; ein Vorab-Test klärt das.

| Schlüsselpaket | Festlegung |
|---|---|
| Entstehung | Auf der Kommandozeile mit `hv init`, später mit `hv keys export`; nie im Browser. |
| Form | Eine mit age und Passphrase verschlüsselte Datei und ein Notfallblatt zum Ausdrucken mit Passphrase, Schlüsselpaket als QR-Code, Prüfcode und Wiederherstellungsanleitung (Aufbau in Dokument 03), abgelegt in `./export`. Beides ist nach dem Ausdrucken und Wegkopieren vom Server zu entfernen. |
| Inhalt | Pepper, Feldschlüssel samt noch benötigten Vorgängern, Suchschlüssel, `SECRET_KEY` samt Vorgängern, Signaturschlüssel, restic-Passwörter, Zugang zum Backup-Ziel (erst nach dessen Einrichtung; das Paket gilt danach als veraltet, bis `hv keys export` neu gelaufen und bestätigt ist), Fingerabdruck über alle Schlüsselkennungen, Kurzanleitung zur Wiederherstellung ohne die App. |
| Warnungen | Solange Paket oder Notfallblatt noch auf dem Server liegen, und nach jedem Schlüsselwechsel, bis ein neues Paket bestätigt ist. Die Adminfläche zeigt den Fingerabdruck zum Vergleich mit dem Notfallblatt. |
| Abgrenzung | Die Schlüssel stehen bewusst nicht im restic-Bestand. |

Für eine Erzeugung im Browser müsste der Web-Prozess alle Schlüssel lesen können; das widerspräche der Verteilung der Geheimnisse. age mit Passphrase ist ein symmetrisches Verfahren und lässt sich überall ohne die App entschlüsseln [24]. Weil die Schlüssel außerhalb des Backups liegen, legt ein erbeutetes Backup samt restic-Passwort weder feldverschlüsselte Werte noch den Pepper offen. Der Pepper gehört zur Passwortspeicherung mit Argon2id (64 MiB, 3 Durchläufe, Parallelität 1, 256 Bit Ausgabe, Salt je Passwort); diese Umsetzung ist am 22.12.2026 vom Auftraggeber zugestimmt.

## 5. TLS-Varianten

Caddy übernimmt die Verschlüsselung der Verbindung. Eingesetzt wird die neueste Version der Reihe 2.11.x aus dem offiziellen Image, per Digest festgeschrieben. Caddy spricht TLS 1.3 mit X25519MLKEM768, einem hybriden Schlüsselaustausch, der ein herkömmliches Verfahren mit einem gegen Quantenrechner ausgelegten kombiniert; er ist seit Caddy 2.10 Standard [16]. Die Verwaltungsschnittstelle von Caddy ist abgeschaltet, das Zugriffslog in der Voreinstellung ebenfalls. Die TLS-Variante wird bei `hv init` gewählt.

Regelfall ist der Betrieb im Internet mit öffentlicher Domain, also Variante A. Das hat der Auftraggeber am 23.12.2026 entschieden (Entscheidung 8 in 07), gegen die Empfehlung „Heimnetz oder VPN“. Variante A ist damit der geprüfte Weg in Version 1.0: Anleitung, Abnahme in M17 und Selbsttest des hybriden Schlüsselaustauschs beziehen sich auf sie. Die Varianten B, C und D bleiben bei `hv init` wählbar und dokumentiert, sind in Version 1.0 aber keine geprüften Wege. Wer sie nutzt, tut das auf eigenes Risiko; die Anleitung sagt das.

| Variante | Lage | Lösung | Hinweis |
|---|---|---|---|
| A | Öffentlicher Server mit Domain | Automatisches Zertifikat von Let's Encrypt über Port 80 und 443. | Regelfall und geprüfter Weg in Version 1.0 (am 23.12.2026 entschieden). |
| B | Heimnetz mit eigener Domain, von außen nicht erreichbar | Nachweis über einen DNS-Eintrag (DNS-01) mit eigenem Caddy-Build samt DNS-Modul. | Wählbar und dokumentiert, in Version 1.0 kein geprüfter Weg. Die Erprobung im Vorab-Test entfällt vor M1 (Abschnitt 14). |
| C | Heimnetz ohne Domain | Interne Zertifizierungsstelle von Caddy; das Wurzelzertifikat wird unter fester Adresse angeboten und einmal je Gerät installiert. | Wählbar und dokumentiert, in Version 1.0 kein geprüfter Weg. Nach einem Neuaufbau ohne Caddy-Daten entsteht eine neue Wurzel. |
| D | Vorhandener Proxy oder VPN | Caddy aus; die App vertraut nur dem benannten Proxy. | Wählbar und dokumentiert, in Version 1.0 kein geprüfter Weg. TLS liegt dann beim Betreiber. |

In allen Varianten gilt ein fester Hostname, keine IP-Adresse. Passkeys (Anmeldung mit einem Schlüssel auf dem Gerät) sind an den Hostnamen gebunden; ein späterer Namenswechsel macht sie ungültig, Einmalcodes aus einer Authenticator-App nicht (unbelegt, im Vorab-Test zu prüfen). Im Regelfall funktionieren Passkeys ohne Zusatzschritt, weil das Zertifikat öffentlich vertrauenswürdig ist. Den hybriden Schlüsselaustausch weist ein Selbsttest aus dem `worker` nach, der nur diese Gruppe anbietet. Ob Caddy die ausgehandelte Gruppe an die App weitergeben kann, ist unbelegt. Verworfen wurden TLS direkt in Gunicorn, nginx, das Caddy-Paket von Debian und selbstsignierte Einzelzertifikate.

Für das Zertifikat baut Caddy in Variante A Verbindungen zu Let's Encrypt auf. Das ist eine eingerichtete, notwendige Verbindung und kein Widerspruch dazu, dass die Online-Abfragen der App selbst ausgeschaltet bleiben (Entscheidung 12 in 07). Der Hostname steht mit dem Zertifikat in öffentlichen Zertifikatsverzeichnissen; das ist eigenes Wissen ohne Beleg. Ein Gerät am Heimanschluss erfüllt die Voraussetzungen von Variante A nur mit einer Portfreigabe am Router und einer Adresse, die von außen erreichbar bleibt; an Anschlüssen ohne eigene öffentliche IPv4-Adresse gelingt das nicht ohne Weiteres. Für den Regelfall liegt deshalb ein gemieteter Server nahe; untersucht ist das nicht (eigenes Wissen ohne Beleg).

Der Betrieb im Internet setzt die Härtung voraus, die der Plan schon vorsieht; neue Schutzmechanismen kommen mit der Entscheidung nicht hinzu:

- Der zweite Faktor ist für alle internen Nutzer Pflicht, und die Adminfläche verlangt wie alles andere die Anmeldung mit zweitem Faktor.
- Fehlversuche werden je Konto und je IP-Adresse gedrosselt (Dokument 03).
- Der Einrichtungsassistent ist nur mit Einmal-Token erreichbar (Abschnitt 4).
- Nur die Ports 80 und 443 sind freigegeben, der Datenbank-Port nie (Abschnitte 1 und 13).
- Ohne Anmeldung gibt es keine Versionsangaben (Abschnitt 12).
- Sicherheitsupdates werden binnen 14 Tagen eingespielt, kritische schneller (Abschnitt 13).

Das verbleibende Risiko: Die Anmeldeseite ist im Regelfall für jeden erreichbar. Fehler in Anmeldung, Sitzungsverwaltung oder Websicherheit wiegen damit schwerer, ebenso verspätete Updates. Die Empfehlung, den Sicherheitskern vor Version 1.0 von einer zweiten fachkundigen Person gegenlesen zu lassen, gewinnt dadurch an Gewicht; ein Auftrag dafür besteht nicht, und ob es dafür Budget gibt, ist offen (siehe 07). Die frühere Empfehlung, die App nicht ohne Not aus dem Internet erreichbar zu machen und sonst ein VPN zu bevorzugen, ist keine Regel des Plans mehr. Sie bleibt als Hinweis für Betreiber, die keinen Zugriff von unterwegs brauchen: Variante D mit VPN verkleinert die Angriffsfläche.

## 6. Backup-Ablauf

Das Backup ist eine Aufgabe im `worker`. Sie läuft täglich um 01:30, vor jeder Migration und auf Wunsch stündlich. Das Verlustfenster beträgt damit bis zu 24 Stunden, bei stündlicher Sicherung bis zu einer Stunde.

1. Vorprüfung und Sperre gegen parallele Löschläufe.
2. Signierter Prüfpunkt, also ein unterschriebener Stand der Prüfketten für Daten und Zugriffe (siehe [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md)). Dazu wird das Kettensegment vom Ende des vorigen Segments bis zu diesem Prüfpunkt in ein eigenes Segmentverzeichnis neben der Dokumentenablage geschrieben, das nie geleert wird.
3. Eine Transaktion exportiert einen Snapshot (einen eingefrorenen Lesestand der Datenbank), liest darin Zeilenzahlen und Kettenkopf und startet `pg_dump` mit genau diesem Snapshot: Custom-Format, Komprimierung aus, Rolle `hv_backup`, Client passend zur Hauptversion des Servers.
4. Rollen und Rolleneinstellungen werden ohne Passwörter als Referenzdatei abgelegt.
5. Der Datenbankabzug wird auf Lesbarkeit geprüft (Inhaltsverzeichnis, Größenvergleich zum Vortag).
6. Das Manifest, das Inhaltsverzeichnis der Sicherung, entsteht und wird signiert. Es enthält App-Version, Migrationsstand, PostgreSQL-Version, Hash und Größe des Abzugs, Zeilenzahlen je Tabelle, Anzahl, Gesamtgröße und einen Hash über die sortierte Hashliste der Dokumente, den Prüfpunkt und die Schlüsselkennungen.
7. restic sichert Zwischenablage, Dokumentenablage und Segmentverzeichnis mit festem Hostnamen und Kennzeichnungen, erst an das lokale Ziel und danach unabhängig an das externe Ziel.
8. Das Ergebnis je Ziel wird in einer Tabelle festgehalten, die Zwischenablage geleert, die Warnungen werden aktualisiert.

Durch den exportierten Snapshot passen Manifest und Abzug exakt zusammen. Das Custom-Format komprimiert in der Voreinstellung; komprimierte Abzüge kann restic kaum deduplizieren, deshalb bleibt die Komprimierung aus und restic komprimiert selbst. Dokumente sind unter ihrem Hash abgelegt und werden nie überschrieben, daher genügt die Reihenfolge „erst Datenbank, dann Dateien“. Zwei unabhängige Läufe statt einer Kopie von Ziel zu Ziel verhindern, dass ein Fehler im ersten Bestand in den zweiten wandert. Verworfen wurden eine Dateikopie des Datenverzeichnisses, das Directory-Format, `restic copy` zwischen den Zielen und das Zurückspielen von Rollen aus dem Backup.

Eine Wiederherstellung auf einen beliebigen Zeitpunkt gibt es in Version 1.0 nicht. Ab Stufe 2 ist dafür ein dokumentiertes Zusatzprofil mit pgBackRest vorgesehen (2.60.1 vom 16.11.2026, PostgreSQL 19 seit 2.59 [22]). Als Pflichtbestandteil ist pgBackRest zu unsicher: Das Projekt hatte im April 2026 das Ende der Pflege angekündigt und wird seit Mai 2026 von einem Sponsorenkreis weitergeführt.

## 7. Ziele und Aufräumen

restic 0.19.1 vom 05.07.2026 [18] verschlüsselt alle Daten auf dem gesicherten Gerät, bevor sie es verlassen. Jedes Ziel ist ein eigener verschlüsselter Sicherungsbestand (bei restic „Repository“).

| Ziel | Ort | Einordnung |
|---|---|---|
| A | Lokaler Bestand auf einem zweiten Datenträger | Immer vorgesehen. Gelbe Warnung, wenn er auf demselben Datenträger wie die Daten liegt. |
| B | `rest-server` mit `--append-only` und `--private-repos` auf einem zweiten Gerät, über HTTPS mit eigenem Zugang | Neue Sicherungen sind möglich, Löschen und Ändern nicht [20]. Nur dieses Ziel ist als manipulationsfest belegt. |
| B2 | Zwei Wechselplatten im wöchentlichen Tausch | Schwächere, aber zulässige Ersatzlösung mit gelber Warnung. Die App warnt, wenn länger als 8 Tage nicht getauscht wurde. |

Für Ziel B wird ein zweites kleines Bündel „Backup-Gegenstelle“ geliefert: `rest-server` (neueste gefundene Version 0.14.0) und ein Wartungslauf mit eigenem Schlüssel für den Bestand. Der Nur-Anfügen-Betrieb schützt gegen einen übernommenen App-Server, nicht gegen root-Zugriff auf dem Backup-Gerät. Steht das zweite Gerät im selben Haus, schützt es nicht vor Brand und Diebstahl. S3-Speicher mit Objektsperre wird in Version 1.0 nicht angeboten: Laut restic-Forum unterstützt restic die Sperre nicht, und die Einrichtung von Hand gilt dort als sehr heikel [21].

| Ziel | Wer räumt auf | Tägliche Stände | Wöchentliche Stände | Monatliche Stände |
|---|---|---|---|---|
| A | `worker` | 14 Tage | 3 Monate | 13 Monate |
| B | Wartungslauf auf dem Backup-Gerät, nie der gesicherte Server | 35 Tage | 6 Monate | 13 Monate |

Aufgeräumt wird nur mit zeitbasierten Regeln (`--keep-within` und die Varianten je Tag, Woche und Monat), nie mit Zählregeln: Bei Zählregeln kann ein Angreifer mit Anfüge-Zugriff echte Stände durch neue verdrängen [19]. Sicherungen vor Migrationen bleiben auf Ziel A 90 Tage. Die Obergrenze von 13 Monaten folgt aus dem Datenschutz: Gelöschte Daten müssen auch aus Backups verschwinden. Ob 13 Monate zu den Löschpflichten passen, ist nicht datenschutzrechtlich bestätigt, weil vorerst keine Datenschutzberatung beauftragt wird (Entscheidung vom 22.12.2026); das bleibt ein Risiko und ein Hinweis an den Betreiber (Abschnitt 13). Die gesetzliche Aufbewahrung erfüllt das Archiv in der App, nicht das Backup. Der Wartungslauf prüft wöchentlich einen Teil der Daten und schickt eine Alarm-Mail, wenn die neueste Sicherung älter als 48 Stunden ist; das ist das einzige Signal, das auch bei ausgefallenem Hauptserver ankommt.

## 8. Warnschwellen

Die stündliche Selbstprüfung ermittelt die Warnungen. Sie erscheinen als Banner in der Adminfläche; rote Warnungen gehen zusätzlich per E-Mail hinaus, wenn ein Mailserver eingerichtet ist (er bleibt freiwillig, Abschnitt 4). Auf Wunsch kommt wöchentlich eine Mail „alles in Ordnung“; bleibt sie aus, stimmt etwas nicht.

| Stufe | Auslöser | Schwelle |
|---|---|---|
| Rot | Letztes erfolgreiches Backup je Ziel | älter als 26 Stunden |
| Rot | Wiederherstellungstest | älter als 35 Tage oder fehlgeschlagen |
| Rot | Prüfung der Prüfketten | fehlgeschlagen |
| Rot | Letzter signierter Prüfpunkt | älter als 26 Stunden |
| Gelb | Prüfung vom zweiten Gerät | seit 35 Tagen kein Ergebnis eingetragen |
| Rot | Freier Platz | unter 10 Prozent oder unter dem Zweifachen der Datenbankgröße |
| Rot | Löschvorschlag nach einer Wiederherstellung | noch nicht bestätigt |
| Gelb | Vollprüfung der Prüfketten | älter als 8 Tage |
| Gelb | Prüfung des restic-Bestands | älter als 8 Tage |
| Gelb | Externes Nur-Anfügen-Ziel | fehlt; Dauerwarnung, nicht wegklickbar |
| Gelb | Ziel A | liegt auf demselben Datenträger wie die Daten |
| Gelb | Zertifikat | läuft in weniger als 14 Tagen ab |
| Gelb | Uhrzeit des Geräts | weicht mehr als 60 Sekunden ab |
| Gelb | App-Version | älter als 90 Tage |
| Gelb | Pflegeende der PostgreSQL-Version | in weniger als 12 Monaten |
| Gelb | Schlüsselpaket oder Notfallblatt | liegt noch auf dem Server |

## 9. Wiederherstellungstest

Der Test läuft am ersten Sonntag im Monat nachts im `worker`, abwechselnd aus Ziel A und Ziel B.

1. Platz prüfen, dann Datenbankabzug, Manifest und Signatur aus dem Bestand holen; Signatur und Hash prüfen.
2. `pg_restore` in eine Wegwerf-Datenbank im selben Datenbankserver, mit der Rolle `hv_restoretest` und ohne Eigentümer- und Rechteangaben.
3. Zeilenzahlen gegen das Manifest vergleichen und die Vollprüfung der Prüfketten ausführen (Prüfstufe B aus Dokument 02), einschließlich des Abgleichs von Tabelleninhalt und Journal.
4. 200 zufällig gewählte Dokumente zurückholen und gegen ihre Hashes prüfen.
5. `restic check` über ein wechselndes Zwanzigstel der Daten.
6. Wegwerf-Datenbank löschen und das Ergebnis in der Adminfläche anzeigen.

Der Test beim Betreiber zeigt, dass dessen Daten und Bestand lesbar, vollständig und in sich stimmig sind. Dass das Verfahren samt Rollen auf einer leeren Maschine funktioniert, zeigt die automatische Prüfung des Projekts bei jedem Release. Nicht abgedeckt ist, ob das ausgelagerte Schlüsselpaket des Betreibers noch stimmt und die Passphrase bekannt ist; dafür gibt es die jährliche Übung in den Betreiberpflichten. Verworfen wurden ein eigener Wegwerf-Datenbankserver im `worker` (rund 50 MB mehr Image, Schätzung) und das monatliche Zurückholen aller Dokumente.

## 10. Wiederherstellung auf leerem Gerät

Der Befehl `hv restore` läuft auf einem frischen Gerät mit Docker.

1. Er fragt nach Schlüsselpaket und Passphrase, dem Backup-Ziel und der gewünschten Sicherung (Vorgabe: die neueste).
2. Er stellt die Geheimnisse aus dem Schlüsselpaket her.
3. Er lädt die App-Version und die PostgreSQL-Hauptversion, die im Manifest stehen.
4. Er legt die Rollen an (`db-pflege`) und spielt Datenbankabzug, Dokumente und Segmentverzeichnis zurück. Den Event-Trigger der Änderungshistorie legt `db-pflege` erst danach an (Dokument 02).
5. Er prüft Manifest, Signatur und Zeilenzahlen, führt die Vollprüfung der Prüfketten aus (Prüfstufe B aus Dokument 02), schreibt das Ereignis „Wiederherstellung“ ins Journal und erzeugt sofort einen Prüfpunkt, der den zurückgespielten Kettenkopf als eigene signierte Zeile trägt (Dokument 02).
6. Er erzeugt den fristbasierten Löschvorschlag neu und gibt einen Bericht aus. Gelöscht wird erst, wenn ein Administrator den Vorschlag nach erneuter Anmeldung bestätigt hat (Regel aus 02); bis dahin zeigt die Adminfläche eine rote Warnung.

Feste Rollen und die Versionsangabe im Manifest nehmen die drei üblichen Hürden weg: passende Server-Version, Rollen und der Aufruf von `pg_restore`. Die Anleitung hat drei Abschnitte: was man braucht, der eine Befehl, was danach zu tun ist (Hostnamen beibehalten wegen der Passkeys; im Regelfall den DNS-Eintrag auf das neue Gerät zeigen lassen und die Ports 80 und 443 dort erreichbar machen, damit Caddy das Zertifikat neu ausstellen kann; in Variante C das Wurzelzertifikat neu verteilen). Zwei weitere Seiten beschreiben den Weg ohne die App mit restic, age und `pg_restore` von Hand, damit die Daten erreichbar bleiben, falls das Projekt endet. Einzelne feldverschlüsselte Werte lassen sich ohne die App nur mit einem kleinen Skript nach dokumentiertem Format entschlüsseln.

Ein Backup enthält Daten, die in der App inzwischen gelöscht wurden. Deshalb erzeugt `hv restore` sofort einen neuen Löschvorschlag, den ein Administrator bestätigt; einzelne Löschungen auf Antrag aus der Zeit nach dem Backup muss der Betreiber anhand seiner eigenen Aufzeichnungen wiederholen. Nicht unterstützt werden die Wiederherstellung über die Weboberfläche und das Rückspielen einzelner Mandanten oder Datensätze; dafür gibt es Änderungshistorie und Archiv.

## 11. Updates und Rückweg

Jedes Release schreibt eine getestete Kombination aus App, PostgreSQL-Wartungsversion und Caddy fest; der Betreiber ändert nur `HV_VERSION`. Weil die Digests von PostgreSQL und Caddy, die Konfigurationsvorlagen und das Skript `hv` im Bündel und nicht in der `.env` stehen, holt `hv update` als ersten Schritt das Bündel der neuen Version, prüft dessen Prüfsumme und ersetzt diese Dateien. Der Verteilweg steht seit dem 23.12.2026 fest (Rest von Entscheidung 3 in 07): `hv update` lädt das Bündel aus den Releases des Projekts bei GitHub und das App-Image aus der Registry von GitHub; die Images von PostgreSQL und Caddy lädt er unverändert aus den offiziellen Quellen (Abschnitt 1), nicht von GitHub. Das ist eine ausgehende Verbindung, die nur der Betreiber auslöst, und kein Widerspruch dazu, dass die Online-Abfragen der App ausgeschaltet sind (Entscheidung 12 in 07). Noch festzulegen ist nur, wie das Bündel geprüft wird, also wogegen `hv update` die Prüfsumme vergleicht. Automatische Updates gibt es nicht, die Update-Prüfung im Netz ist in der Voreinstellung aus und lässt sich einschalten (am 23.12.2026 zugestimmt); auf Sicherheitsupdates weisen die Benachrichtigung zu neuen Releases bei GitHub und eine Mailingliste hin; die Warnung zur App-Version erscheint erst nach 90 Tagen (Abschnitt 8) und reicht für die Frist von 14 Tagen nicht aus. Der Befehl `hv update` läuft so:

1. Bündel der neuen Version holen und prüfen, neue Images laden.
2. `web` und `worker` stoppen.
3. Sicherung vor der Migration an beide Ziele, mit eigener Kennzeichnung.
4. `db-pflege` gleicht Rollen und Rechte ab.
5. `migrate` führt die Migrationen aus und prüft die Trigger der Änderungshistorie.
6. Dienste starten, Selbstprüfung ausführen, Ergebnis anzeigen.

Jedes Release nennt die älteste Version, von der direkt aktualisiert werden darf; `migrate` verweigert größere Sprünge. Die Sicherung vor der Migration ist erzwungen, weil ein Update aus mehreren Migrationen halb durchlaufen kann; dann hilft nur der Datenbankabzug. Der Befehl `hv rollback` ist nur unmittelbar nach einem missglückten Update gedacht, denn er verwirft alle seither erfassten Daten:

1. `web` und `worker` stoppen.
2. Die seit dem Update entstandenen Einträge der Änderungshistorie als Datei exportieren.
3. Datenbank aus der Sicherung vor der Migration neu aufbauen (Event-Trigger erst nach `pg_restore`, wie bei `hv restore`), das Segmentverzeichnis auf den Stand dieser Sicherung zurücksetzen (später geschriebene Segmente kommen zum Export aus Schritt 2), alte Version setzen, das Ereignis „Wiederherstellung“ samt Prüfpunkt schreiben (Dokument 02) und starten.

Rückwärtsmigrationen und ein Start-Skript, das beim Containerstart selbst sichert und migriert, wurden verworfen. Alle Releases bleiben dauerhaft abrufbar, weil alte Sicherungen die passende App-Version brauchen; das gilt auch für das Quelltextarchiv, das zu jedem Release gehört (Abschnitt 1). Die automatische Prüfung spielt Neuinstallation, Update, Rückweg, Wiederherstellung auf leerer Maschine und Hauptversionswechsel auf amd64 und arm64 durch, damit dieser selten benutzte Code nicht unbemerkt bricht.

| Komponente | Festlegung |
|---|---|
| Django bis Version 1.0 | Entwicklung auf 6.1.x (bei Planungsstand 6.1.4 vom 02.12.2026 [6]). Ab Januar 2027 läuft die automatische Prüfung zusätzlich gegen Vorabversionen von 6.2. Version 1.0 erscheint auf 6.2 LTS, der Version mit Langzeitpflege (erwartet April 2027, Sicherheitsupdates bis April 2030 [5]). |
| Django danach | Jahrestakt ab Januar 2028 mit drei Jahren Pflege je Release [7]. Wechsel innerhalb von sechs Monaten nach Erscheinen, frühestens nach dem zweiten Wartungsrelease. |
| Python | 3.14 als Basis, 3.15 nur in der automatischen Prüfung. |
| Sicherheitsreleases | Korrekturen von Django, PostgreSQL und Caddy erscheinen innerhalb weniger Tage als App-Patch. |

## 12. Logs und Diagnose

Alle Dienste schreiben auf die Standardausgabe, Docker rotiert die Dateien (Abschnitt 1). Personenbezogene Daten sollen in keinem Log stehen.

| Quelle | Regel |
|---|---|
| App | Zeit, Stufe, Anfrage-Kennung, Routenname, Statuscode und Dauer. Keine Nutzerkennung, keine IP-Adresse, keine Abfrageparameter, keine Formularinhalte. |
| Fehler | Bereinigt (Ausnahmetyp, Stelle, Anfrage-Kennung) in einer Tabelle für die Diagnoseseite. Keine Fehlermails, kein externer Fehlerdienst. |
| Caddy | Zugriffslog aus, bei Bedarf mit gekürzter IP-Adresse. |
| PostgreSQL | Keine Protokollierung von Anweisungen, auch nicht bei Fehlern oder langsamen Abfragen; Parameterausgabe auf Länge 0. Für die Leistungsdiagnose nur `pg_stat_statements` in einem Diagnosemodus. |

Welcher Nutzer zu einer Anfrage-Kennung gehört, steht nur im Zugriffsprotokoll in der Datenbank. Der Grund für die strenge Regel bei PostgreSQL: Django setzt mit psycopg 3 in der Voreinstellung die Werte clientseitig in den Text der Anweisung ein [4]. Ein Log langsamer oder fehlerhafter Anweisungen enthielte dann Namen, IBAN und Beträge im Klartext. Das ist eine Schlussfolgerung und wird im Vorab-Test nachgewiesen.

Die Selbstprüfung hat zwei Stufen. Beim Start bricht sie ab, wenn eine dieser Bedingungen verletzt ist: Ergebnis von `check --deploy`, Geheimnisdateien vorhanden und nicht für alle lesbar, Laufzeitrolle weder Superuser noch Eigentümer, Trigger an allen Tabellen, Migrationen vollständig, PostgreSQL-Version unterstützt, `pg_dump` passend zur Server-Hauptversion, restic und age vorhanden. Stündlich prüft sie die Schwellen aus Abschnitt 8, dazu Speicherabbrüche des eigenen Containers, fehlgeschlagene Aufgaben und Rückstau.

Die Diagnoseseite ist nur für Administratoren nach erneuter Anmeldung erreichbar. Sie zeigt Versionen, Profil, Speicher je Dienst, Datenbankgröße, Verbindungen, den Zeitplan mit letztem und nächstem Lauf, Backup-Läufe, Warnungen und TLS-Angaben und bietet ein Diagnosepaket ohne Personenbezug zum Herunterladen. Auf der Kommandozeile gibt es dafür `hv doctor`; Notbefehle (zweiten Faktor zurücksetzen, Backup jetzt, Kette prüfen) werden bei jedem Aufruf protokolliert. Ohne Anmeldung gibt es nur zwei Adressen ohne Details und ohne Versionsangaben: „Prozess lebt“ und „Datenbank erreichbar und Migrationen vollständig“. Docker prüft `db` über `pg_isready`, `web` über die zweite Adresse im 60-Sekunden-Takt und `worker` über das Alter einer Lebenszeichen-Datei. Einen Metrik-Endpunkt gibt es in Version 1.0 nicht.

Wegen der Lizenz kommen zwei Stellen hinzu, die nicht zur Diagnose gehören: Jede Seite, auch die Anmeldeseite, trägt in der Fußzeile den nicht abschaltbaren Link „Quelltext“, und eine Seite „Über diese Installation“ zeigt Version, Commit, den versionsgenauen Quelltext-Link, Lizenz, den Hinweis auf fehlende Gewährleistung und die Drittlizenzen. Das Ziel des Links in der Fußzeile ist einstellbar; er ist ohne Anmeldung sichtbar und zeigt in der Voreinstellung auf das Repository des Projekts auf GitHub ohne Versionsangabe (Ablage am 23.12.2026 entschieden, Abschnitt 1). Die Seite „Über diese Installation“ ist nur angemeldet erreichbar, dann aber für alle angemeldeten Nutzer, auch für Mieter eines späteren Portals. Es bleibt damit dabei, dass es ohne Anmeldung keine Versionsangaben gibt; das gilt für den Link wie für die beiden Zustandsadressen. Ob das Abschnitt 13 der AGPL genügt, ist Recherchestand und nicht rechtlich geprüft.

## 13. Betreiberpflichten

- Datenträger verschlüsseln (LUKS oder die Verschlüsselung des Netzwerkspeichers), einschließlich Docker-Volumes und lokalem Backup-Datenträger.
- Das ausgedruckte Notfallblatt unter Verschluss und die Schlüsselpaket-Datei an einem zweiten Ort außerhalb des Servers verwahren. Das Notfallblatt trägt laut Dokument 03 die Passphrase und das Schlüsselpaket als QR-Code und öffnet deshalb allein alle Schlüssel; die Passphrase wird nie zusammen mit der Datei digital abgelegt; nach jedem Schlüsselwechsel neu exportieren und die Kopie auf dem Server löschen.
- Ein externes Nur-Anfügen-Ziel auf einem zweiten Gerät einrichten und erreichbar halten, möglichst an einem anderen Ort; ersatzweise Wechselplatten wöchentlich tauschen und außer Haus lagern. Das Backup-Gerät selbst pflegen (Updates, Plattenplatz) und dessen Alarm-Mails lesen.
- Warnungen in der Adminfläche mindestens wöchentlich ansehen oder Warnmails einrichten; auf rote Warnungen innerhalb eines Tages reagieren.
- Einmal im Jahr eine vollständige Wiederherstellung auf einem anderen Gerät üben, nur mit Schlüsselpaket und externem Backup. Mindestens monatlich die Prüfung der Prüfpunkte vom zweiten Gerät ausführen, das Ergebnis eintragen und ältere Prüfpunkte dort aufbewahren; das Einrichtungsprotokoll mit den öffentlichen Signaturschlüsseln getrennt vom Server aufbewahren (Dokument 02). Die Adminfläche warnt bei einem Prüfpunkt älter als 26 Stunden und nach 35 Tagen ohne Prüfung vom zweiten Gerät.
- Sicherheitsupdates der App innerhalb von 14 Tagen einspielen, kritische schneller; Betriebssystem, Docker und Firmware des Netzwerkspeichers monatlich aktualisieren. Im Regelfall ist die Anmeldeseite aus dem Internet erreichbar; verspätete Updates wiegen deshalb schwerer (Abschnitt 5).
- Den Hauptversionswechsel von PostgreSQL ausführen, wenn die App davor warnt (spätestens 12 Monate vor Pflegeende); das alte Datenverzeichnis erst nach Bestätigung löschen.
- Im Regelfall (TLS-Variante A, Abschnitt 5) eine Domain besitzen und ihren DNS-Eintrag auf den Server zeigen lassen; die Ports 80 und 443 erreichbar halten, weil Caddy darüber das Zertifikat erhält und erneuert.
- Nur Port 80 und 443 freigeben, den Datenbank-Port nie; SSH nur mit Schlüssel. Hinweis für Betreiber, die keinen Zugriff von unterwegs brauchen: TLS-Variante D mit VPN verkleinert die Angriffsfläche, ist in Version 1.0 aber kein geprüfter Weg (Abschnitt 5).
- Den Hostnamen nach der Einrichtung nicht mehr ändern, weil ein Wechsel die Passkeys entwertet (Abschnitt 5), und die Zeitsynchronisation des Geräts aktiv halten.
- SSD statt SD-Karte verwenden, den Zustand der Datenträger und den freien Speicherplatz überwachen; eine unterbrechungsfreie Stromversorgung wird empfohlen.
- Für jede Person ein eigenes Konto mit zweitem Faktor führen, Konten ausgeschiedener Personen sperren, mindestens zwei Administratoren haben oder das Notfallverfahren kennen.
- Keine Handeingriffe in die Datenbank; Reparaturen nur über die protokollierten `hv`-Befehle.
- Die Verfahrensdokumentation aus der mitgelieferten Vorlage ausfüllen und aktuell halten, einschließlich Datensicherungskonzept.
- Datenschutz-Unterlagen führen: Verzeichnis der Verarbeitungstätigkeiten, Löschanträge zusätzlich außerhalb des Systems, Vorgehen bei Datenpannen; bei gemietetem Server einen Auftragsverarbeitungsvertrag mit dem Anbieter schließen.
- Die Aufbewahrungsfristen selbst bestätigen. Weil vorerst keine Datenschutzberatung beauftragt wird (Entscheidung vom 22.12.2026), sind die Fristen ohne harte Frist Vorschläge und als „nicht datenschutzrechtlich bestätigt“ gekennzeichnet; die steuerlichen Fristen (Bücher 10 Jahre, Belege 8 Jahre, Geschäftsbriefe 6 Jahre) bleiben wie recherchiert. In der Oberfläche lassen sich Fristen nur verlängern. Eine Verkürzung unter den mitgelieferten Vorschlag gibt es nur für Klassen ohne harte Frist und nur über einen protokollierten Befehl auf der Kommandozeile mit Grund, nie über die Laufzeitrolle (Dokument 02).
- Die offenen Datenschutzfragen selbst bewerten. Zu diesem Teil gehört die Frage, ob 13 Monate Backup-Aufbewahrung zu den Löschpflichten passen (Abschnitt 7). Die Frage, ob aktive Sitzungen die volle IP-Adresse speichern dürfen, steht in Dokument 03; ob ein verbleibender Hashwert ohne Salz als Löschung gilt und ob die Historie je Nutzer eine Beschäftigtenkontrolle ist, steht in Dokument 02. Ungeprüft bleiben alle vier.
- Vertragsvorlagen und Kontenplan in eigener Verantwortung prüfen lassen. Die mitgelieferten Mustertexte sind nicht anwaltlich geprüft, und der Vermieter ist als Verwender für den Text verantwortlich. Der mitgelieferte Kontenplan-Vorschlag ist nicht steuerlich geprüft; die App prüft nur die technische Stimmigkeit, nicht die steuerliche Richtigkeit. Der Hinweis zu den Mustertexten steht auch in den Hinweisen zur Installation.
- Bei eigenen Änderungen am Code den Quelltext der eigenen Fassung anbieten und dafür das Ziel des Links „Quelltext“ anpassen (siehe den folgenden Absatz).

Zur Lizenz, als Recherchestand und nicht als Rechtsauskunft: Wer die App unverändert betreibt, muss wegen der Lizenz nichts weiter tun. Wer den Code ändert und Nutzer oder Mieter über das Netz auf seine Fassung zugreifen lässt, muss ihnen den Quelltext dieser Fassung anbieten; das verlangt Abschnitt 13 der Lizenz AGPL-3.0-only [25][26]. Anpassungen des Betreibers an Vorlagen, Kontenplan und Einstellungen liegen als Daten in der Datenbank und sind keine Änderung am Code.

## 14. Vorab-Tests und offene Entscheidungen

Acht Vorab-Tests gehören zu diesem Teil und laufen vor Baubeginn. Sie sind Wegwerf-Prototypen und damit Programmierung; sie beginnen erst, wenn der Auftraggeber die Programmierung ausdrücklich freigibt. Einordnung und Reihenfolge stehen in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md).

| Vorab-Test | Frage | Fertig, wenn |
|---|---|---|
| Speicher- und Prozessormessung | Wie viel brauchen die Dienste wirklich, und hält das Sparprofil auf 2 GB? | Messwerte von beiden Referenzgeräten (ARM64-Gerät mit 2 GB RAM und x86-64-Mini-PC, wie in 06 und 07 festgelegt) liegen vor. Speicherlimits, Mindesthardware und App-Server sind daraus festgelegt. |
| Aufgaben und Zeitsteuerung | Trägt `django-tasks-db` mit Planer-Thread, auch bei Absturz mitten in einer Aufgabe? | Die Lizenz des Pakets ist vor seinem ersten Einsatz geprüft, belegt und mit der AGPL-3.0-only vereinbar. Die Version ist festgeschrieben und der Wiederanlauf dokumentiert. Es ist entschieden, ob das Paket bleibt oder die eigene Jobtabelle kommt. |
| Backup von Ende zu Ende | Funktioniert der Ablauf samt Nur-Anfügen-Ziel, und scheitert ein Löschversuch dort? | Die Wiederherstellung auf leerer Maschine gelingt nur mit Schlüsselpaket und externem Ziel. Dauer, Speicher und Zuwachs je Tag sind gemessen. |
| Hauptversionswechsel 18 nach 19 | Läuft der Wechsel mit Rollen, Rechten, Triggern und Sortierung sauber, samt Rückweg? | Ein Skriptlauf besteht alle Prüfungen, der Rückweg funktioniert. Die offiziellen Image-Tags sind festgestellt. |
| Rollentrennung und Geheimnisse | Können `web` und `worker` die Geheimnisse von Superuser und Eigentümer wirklich nicht lesen? | Das Rechte-Schema für `./secrets` steht und der Angriffsversuch scheitert. `db-pflege` ist nachweislich wiederholbar. |
| TLS in Variante A | Handelt Caddy aus dem offiziellen Image den hybriden Schlüsselaustausch aus, gelingt der Selbsttest aus dem Container, und funktionieren Passkeys mit öffentlich vertrauenswürdigem Zertifikat? | Für Variante A, den geprüften Weg in Version 1.0, liegt eine geprüfte Anleitung vor. Der Nachweis auf der Diagnoseseite ist geklärt. Die Teile zur internen Zertifizierungsstelle (Variante C) und zu DNS-01 (Variante B) entfallen vor M1 und werden nachgeholt, wenn eine dieser Varianten ein geprüfter Weg werden soll. |
| Personenbezug in Logs | Welche Einstellungen halten Personendaten aus allen Logs? | Die Logs enthalten keinen Testwert. Ein automatischer Test dafür läuft bei jeder Änderung. |
| Update, Rückweg, Netzwerkspeicher | Übersteht das Update einen Fehler mitten in der Migration, und läuft das Bündel auf Synology und QNAP? | Der Rückweg stellt den Stand vor dem Update vollständig her. Eine Liste unterstützter Geräte mit Mindestversionen liegt vor. |

Am 22.12.2026 hat der Auftraggeber zu diesem Teil entschieden (Entscheidungen 3 und 7 in 07):

- 2 GB RAM auf einem 64-Bit-System sind das unterstützte Minimum, 4 GB die Empfehlung, und Docker Compose ist der einzige Auslieferungsweg in Version 1.0. Verbindlich wird das Minimum erst nach der Ressourcenmessung. Welche Netzwerkspeicher sicher laufen müssen, hat die Entscheidung nicht beantwortet: Die Liste liefert der Vorab-Test „Update, Rückweg, Netzwerkspeicher“ (Vorab-Test 11 in 07), und der Auftraggeber kann Modelle jederzeit nennen.
- Installation, Update und Wiederherstellung dürfen einen Befehl im Terminal verlangen.
- Die Software wird quelloffen unter einer Copyleft-Lizenz veröffentlicht. Die Variante der Lizenz hat der Auftraggeber am 23.12.2026 entschieden (siehe die folgende Liste).

Am 23.12.2026 hat der Auftraggeber zu diesem Teil entschieden (Entscheidungen 8, 11 und 12 und zwei Reste von Entscheidung 3 in 07):

- Regelfall ist der Betrieb im Internet mit öffentlicher Domain. Der Auftraggeber hat sich damit gegen die Empfehlung „Heimnetz oder VPN“ entschieden. TLS-Variante A ist der geprüfte Weg in Version 1.0; die Varianten B, C und D bleiben wählbar und dokumentiert, sind aber keine geprüften Wege. Die frühere Frage, ob im Heimnetz ohne Domain die einmalige Installation des Wurzelzertifikats auf jedem Gerät zumutbar ist, ist mit dieser Entscheidung erledigt: Variante C bleibt wählbar, ist in Version 1.0 aber kein geprüfter Weg. Folge und verbleibendes Risiko stehen in Abschnitt 5.
- Das Notfallblatt ist Pflichtschritt der Einrichtung (Abschnitt 4).
- Ein Mailserver bleibt freiwillig. Online-Abfragen der App nach Updates, Regelwerk-Paketen und Indexwerten sind ausgeschaltet und lassen sich einschalten (Abschnitte 4 und 11). Einen Online-Abruf der Indexwerte gibt es in Version 1.0 noch nicht (Dokument 05).
- Die AGPL gilt nur in Version 3 (SPDX-Kennung `AGPL-3.0-only`). Der Auftraggeber hat sich damit gegen die Empfehlung der Recherche („Version 3 oder später“) entschieden. Die Folge: Eine spätere Umstellung auf eine neuere Fassung der AGPL oder auf eine andere Lizenz ist nur möglich, wenn alle Beitragenden zustimmen oder eine Beitragsvereinbarung dem Projekt dieses Recht gibt; solange nur der Auftraggeber Rechte am Code hält, kann er die Lizenz selbst ändern. Die Einzelheiten führt 07.
- Quelltext, Images und die Releases mit Bündel und Quelltextarchiv liegen bei GitHub; `hv update` lädt das Bündel und das App-Image von dort und die Images von PostgreSQL und Caddy aus den offiziellen Quellen (Abschnitte 1 und 11). Veröffentlicht wird jetzt noch nichts; den Zeitpunkt bestimmt der Auftraggeber.

Vor M1 ist zu diesem Teil keine Entscheidung des Auftraggebers mehr offen. Der Auftraggeber muss zu diesem Teil noch entscheiden (Entscheidung 15 in 07, vor den Plattform-Meilensteinen M2 bis M4, und ein Rest von Entscheidung 3):

- Ist ein zweites Gerät mit `rest-server` Pflicht, oder genügen Wechselplatten, und muss das Ziel außer Haus stehen?
- Sind 13 Monate Aufbewahrung der Backups und die tägliche Sicherung als Voreinstellung einverstanden?
- Wie wird der Quelltext der Teile der Image-Basis unter GPL und LGPL (Debian, Pango) bereitgestellt, und wie entsteht die Stückliste je Image? Das ist ein Rest der Lizenzentscheidung; die Festlegung ist vor der ersten Veröffentlichung eines Images zu treffen und als Arbeit in M17 eingeplant (Abschnitt 1). Die übrigen Reste (wer als Hersteller auftritt, die Regel für Beiträge Dritter, die endgültige Lizenz der Mustertexte, ob die bisherige Historie des Repositorys mit veröffentlicht wird) führt 07.

Keine Entscheidung des Auftraggebers, aber noch festzulegen ist, wie das Bündel geprüft wird (Abschnitt 11).

## Grenzen und nicht Geprüftes

- Nichts wurde gebaut oder gemessen. Alle Angaben zu Arbeitsspeicher, Prozessor und Platte sind Schätzungen mit fremden Messungen an Minimal-Anwendungen als Anhaltspunkt. Die Fakten stammen aus Suchtreffern, nicht aus den Volltexten der Dokumentationen.
- Nicht festgestellt sind die genauen Tag-Namen und die Verfügbarkeit der Images (`postgres` 18.7 und 19.0, Python 3.14 slim auf trixie), die PGDG-Pakete für Client 18 und 19 auf trixie und die neueste Version der Reihe Caddy 2.11.x (gefunden wurde 2.11.8 vom 04.11.2026 [17]). Offen ist auch, ob es nach restic 0.19.1 und `rest-server` 0.14.0 neuere Versionen gibt, welche Version von `django-tasks-db` aktuell ist (auf PyPI gefunden: 0.12.0, möglicherweise schon 0.13.0) und welche Versionen von psycopg und `psycopg_pool` gelten.
- Unbelegt und im Vorab-Test zu zeigen: dass `pg_dump` den exportierten Snapshot wie geplant nutzt, dass die Rollenliste ohne Passwörter ohne Superuser-Rechte entsteht, dass der Locale-Anbieter `C.UTF-8` genügt und dass PostgreSQL-Logs bei Djangos Voreinstellung Klartextwerte enthielten.
- Unbelegt sind der Wortlaut der restic-Dokumentation zu Zählregeln im Nur-Anfügen-Betrieb (nur ein Suchauszug lag vor), das Verhalten von Compose-Secrets bei Containern ohne root-Rechte und die Docker-Versionen auf Synology und QNAP.
- Nicht untersucht wurden gemietete Nur-Anfügen-Ziele bei Speicheranbietern. Die rechtliche Bewertung der Backup-Aufbewahrung gegenüber Löschpflichten bräuchte Datenschutzberatung; sie wird nach der Entscheidung vom 22.12.2026 vorerst nicht beauftragt. Ob 13 Monate zu den Löschpflichten passen, bleibt deshalb ungeprüft und steht als Hinweis in den Betreiberpflichten (Abschnitt 13).
- Die Aussagen zur Lizenz sind Recherchestand aus Suchtreffern und keine Rechtsauskunft; der Wortlaut der AGPL in Version 3 wurde nicht gelesen. Nicht gerichtlich geklärt ist, was als Änderung des Programms im Sinn von Abschnitt 13 der AGPL in Version 3 zählt. Offen ist außerdem, wie der Quelltext der GPL- und LGPL-Teile aus der Basis des App-Image (Debian, Pango) bereitgestellt wird: Nach einem Praxisleitfaden übernimmt die Lizenzpflichten für alles im Image, wer es weitergibt [27], und nach der Recherche genügen dafür Lizenztexte allein nicht; nötig sind ein Weg zum Quelltext und eine Stückliste je Image. Die Festlegung ist vor der ersten Veröffentlichung eines Images zu treffen (Abschnitte 1 und 14). Ungeprüft ist auch, ob der Link ohne Versionsangabe für nicht angemeldete Besucher zusammen mit dem versionsgenauen Link für angemeldete Nutzer Abschnitt 13 der AGPL in Version 3 genügt (Abschnitt 12). Unbelegt ist auch die Lizenz von `django-tasks-db`; sie wird vor dem ersten Einsatz des Pakets geprüft.
- Zum Regelfall, dem Betrieb im Internet mit öffentlicher Domain: Die TLS-Varianten B, C und D sind in Version 1.0 dokumentiert, aber nicht geprüft; die Teile des Vorab-Tests zur internen Zertifizierungsstelle und zu DNS-01 entfallen vor M1 (Abschnitt 14). Dass der Hostname mit dem Zertifikat in öffentlichen Zertifikatsverzeichnissen steht, ist eigenes Wissen ohne Beleg. Die Ablage bei GitHub ist entschieden, aber nichts ist veröffentlicht oder eingerichtet: Die automatische Prüfung mit GitHub Actions und die Vorschläge von Dependabot sind vorgesehen und nicht erprobt, ebenso der Abruf von Bündel und Images durch `hv update`. Wie das Bündel geprüft wird, ist noch festzulegen (Abschnitt 11).
- Welcher Lauf bei Wiederherstellung, Hauptversionswechsel und Sicherung vor der Migration welchen Teilschritt ausführt (`db-pflege`, `migrate` oder ein einmaliger Aufruf mit den Geheimnissen des `worker`), ist noch im Detail festzulegen. Festgelegt ist der Lauf für den protokollierten Befehl, der eine Frist ohne harte Frist verkürzt (Abschnitt 13): Er läuft nicht über die Laufzeitrolle, sondern wie eine Migration als Einmal-Lauf mit der Eigentümerrolle (Dokument 02).

## Quellen

1. [Docker Hub: offizielles postgres-Image][1]
2. [PostgreSQL 19 Released (19.11.2026)][2]
3. [PostgreSQL 18.7 Release Notes][3]
4. [Django 6.1: Datenbank-Hinweise (PostgreSQL-Versionen, Bindung, Pool)][4]
5. [Django 6.2 Release Notes (in Entwicklung)][5]
6. [Django 6.1.4 Release Notes][6]
7. [Django wechselt auf einen jährlichen Release-Takt][7]
8. [psycopg 3: Verbindungspools][8]
9. [Django-Ticket 37075: check in den Pool-Optionen][9]
10. [django-tasks-db auf PyPI][10]
11. [Gunicorn: Änderungen 2026][11]
12. [SSD Nodes: Django und Flask auf einem VPS (Speicher je Worker)][12]
13. [Postgres mit weniger als 150 MB Speicher][13]
14. [PGConf.DE 2025: Speicherbedarf von PostgreSQL-Verbindungen][14]
15. [PostgreSQL 18 und 19: Verwaltung der E/A-Worker][15]
16. [Caddy 2.10.0: Versionshinweise][16]
17. [Caddy: Release-Übersicht][17]
18. [restic 0.19.1][18]
19. [restic: Entfernen alter Sicherungen][19]
20. [rest-server: README][20]
21. [restic-Forum: S3-Objektsperre][21]
22. [pgBackRest: Neuigkeiten (2.60.1)][22]
23. [moby-Issue 40046: Compose-Secrets als Bind-Mount][23]
24. [age 1.3.0][24]
25. [GNU Affero General Public License, Version 3][25]
26. [opensource.com: Quelltext-Angebot nach Abschnitt 13 der AGPLv3][26]
27. [FOSSA: Lizenzpflichten bei der Weitergabe von Container-Images][27]

[1]: https://hub.docker.com/_/postgres/?tab=description
[2]: https://postgresql.org/about/news/postgresql-19-released-3449
[3]: https://postgresql.org/docs/current/release-18-7.html
[4]: https://docs.djangoproject.com/en/6.1/ref/databases/
[5]: https://docs.djangoproject.com/en/dev/releases/6.2/
[6]: https://docs.djangoproject.com/en/stable/releases/6.1.4
[7]: https://djangoproject.com/weblog/2026/aug/10/annual-release-cycle
[8]: https://psycopg.org/psycopg3/docs/advanced/pool.html
[9]: https://code.djangoproject.com/ticket/37075
[10]: https://pypi.org/project/django-tasks-db/
[11]: https://gunicorn.org/2026-news/
[12]: https://www.ssdnodes.com/learn/django-vs-flask-on-a-vps
[13]: https://stevenpg.com/posts/postgres-on-less-than-150mb-of-memory/
[14]: https://postgresql.eu/events/pgconfde2025/schedule/session/6297-postgresql-connections-memory-usage-how-much-why-and-when
[15]: https://www.cybrosys.com/research-and-development/postgres/how-to-understand-io-worker-management-in-postgresql-18-vs-postgresql-19
[16]: https://newreleases.io/project/github/caddyserver/caddy/release/v2.10.0
[17]: https://releasebot.io/updates/caddy
[18]: https://restic.net/blog/2026-07-05/restic-0.19.1-released/
[19]: https://restic.readthedocs.io/en/stable/060_forget.html
[20]: https://raw.githubusercontent.com/restic/rest-server/master/README.md
[21]: https://forum.restic.net/t/any-way-to-get-restic-to-work-with-s3-object-locking-or-a-read-only-key/6858
[22]: https://pgbackrest.org/news.html
[23]: https://www.github.com/moby/moby/issues/40046
[24]: https://pkg.go.dev/filippo.io/age@v1.3.0
[25]: https://gnu.org/l/agpl
[26]: https://opensource.com/article/17/1/providing-corresponding-source-agplv3-license
[27]: https://fossa.com/blog/containers-open-source-license-compliance/
