# Stack: Django mit PostgreSQL

Stand: 23.12.2026 · Status: entschieden, noch nichts umgesetzt

## Entscheidung

Am 22.12.2026 ist die Entscheidung gefallen: Die App wird mit Django auf PostgreSQL gebaut. Zur Wahl standen vier Entwürfe, siehe [Verworfene Entwürfe](#verworfene-entwürfe).

Was die Entscheidung bringt:

- **Schnellere Entwicklung.** Anmeldung, Rechte, Formulare, Migrationen und eine Adminfläche bringt Django mit.
- **Historie unterhalb der Anwendung geschützt.** PostgreSQL kennt getrennte Datenbankrollen. Das Programm selbst kann die Änderungshistorie und das Buchungsjournal lesen und ergänzen, aber nicht ändern.
- **Mandanten und Portal ohne Datenbankwechsel.**

Was sie kostet:

- **Mehr Ressourcen.** Geschätzt 230 bis 350 MB RAM im Leerlauf für die App, auf dem Gerät mit Betriebssystem und Docker 450 bis 700 MB. Das Minimum sind 2 GB RAM (am 22.12.2026 zugestimmt, verbindlich nach der Messung). Der Go-Entwurf lag bei geschätzt 25 bis 50 MB.
- **Mehr Dienste.** Im Regelfall laufen vier Container dauerhaft, einer davon für das Zertifikat; hinter einem vorhandenen Proxy sind es drei.
- **Datenbankpflege.** Der Wechsel auf eine neue PostgreSQL-Hauptversion braucht einen geführten Ablauf, der zum Lieferumfang gehört.

Der ausgearbeitete Plan steht in [Plan.md](Plan.md) und im Ordner `plan/`.

## Bausteine

Die Versionsstände stammen aus der Websuche vom Dezember 2026 und werden vor dem Baubeginn geprüft.

| Baustein | Wahl | Anmerkung |
|---|---|---|
| Sprache | Python 3.14 | 3.15 läuft in der automatischen Prüfung mit. |
| Framework | Django 6.1 für die Entwicklung, Version 1.0 auf Django 6.2 LTS | 6.2 wird für April 2027 erwartet und bekommt als Langzeitversion drei Jahre Sicherheitsupdates [9]. |
| Datenbank | PostgreSQL 18 | Version 19 ist im November 2026 erschienen und wird von Anfang an mitgetestet [10]. Treiber ist psycopg 3 mit Verbindungspool. |
| App-Server | Gunicorn | Ein Prozess mit vier Threads im Sparprofil (2 GB RAM), zwei Prozesse mit je vier Threads im Standardprofil ab 4 GB RAM. Statische Dateien liefert WhiteNoise [11]. |
| Hintergrundaufgaben | Djangos Aufgaben-Schnittstelle mit `django-tasks-db` | Die Aufgaben liegen in der Datenbank. Kein Redis, kein Celery, kein Cron [12]. |
| Oberfläche | Django-Templates mit htmx 2.x | Kein Build-Schritt, keine externen Schriften oder Dienste. Djangos Adminfläche dient nur Betreiberaufgaben. |
| Anmeldung | `django-allauth` mit zweitem Faktor | TOTP und Passkeys, eigenes Nutzermodell, zweiter Faktor für alle internen Nutzer Pflicht [13]. |
| Passwortspeicherung | Argon2id mit Salt je Passwort und Pepper | Am 22.12.2026 zugestimmt, siehe [Passwörter](#passwörter-und-die-vorgabe-post-quantum-hashes). |
| Änderungshistorie | Eigener Kern in PostgreSQL | Auslöser in der Datenbank, getrennte Rollen, Prüfkette. Keine fertige Bibliothek erfüllt die Vorgabe [14]. |
| PDF | WeasyPrint | Erzeugt PDF/A aus denselben Vorlagen wie die Oberfläche, nur im Hintergrunddienst [15]. |
| Bankdateien | Eigener Leser für camt.053, `mt-940` für MT940 | Direkter Bankzugang kommt erst in Stufe 2, mit `python-fints` [16]. |
| Verbindung | Caddy 2.11 | TLS 1.3 mit dem Post-Quanten-Schlüsselaustausch X25519MLKEM768 [6] [7]. Regelfall ist seit dem 23.12.2026 der Betrieb im Internet mit eigener Domain und automatischem Zertifikat. |
| Backup | `pg_dump` und restic | Zweites Ziel ist ein Gerät, das nur neue Daten annimmt [17]. |
| Auslieferung | Docker Compose | Dienste `db`, `web`, `worker` und im Regelfall `caddy`; Migrationen laufen als getrennter Einmal-Lauf. |
| Abhängigkeiten | `uv` mit Sperrdatei und Prüfsummen | Das Image wird nur aus der Sperrdatei gebaut. |
| Lizenz | AGPL-3.0-only | Am 22. und 23.12.2026 entschieden: Copyleft, nur Version 3; Quelltext und Images liegen später auf GitHub. Die geplanten Bibliotheken sind nach dem Recherchestand damit vereinbar; ab dem ersten Meilenstein prüft die automatische Prüfung die Lizenzen aller Pakete. Einzelheiten in Dokument 05 des Plans. |

Erst in Stufe 2 kommen dazu: `sepaxml` für SEPA-Dateien, `python-fints` für den direkten Bankzugang, `factur-x` für E-Rechnungen und, nur wahlweise und frühestens im Paket Umsatzsteuer und Gewerbe, ein Java-Hilfsprogramm für die amtliche E-Rechnungs-Prüfung und als Rückfall für den Bankzugang, das nur bei Bedarf startet. EBICS wird in Stufe 1 und 2 nicht eingebaut. Mit dem Java-Helfer stiege das Minimum auf geschätzt 4 GB RAM.

## Umsetzung der Vorgaben

Die Details stehen in den Plandokumenten. Hier die Kurzfassung.

### Ressourcen

- Drei kleine Dienste und im Regelfall Caddy, im Leerlauf nahe null CPU. Schwere Aufgaben wie PDF-Erzeugung und Backup laufen nacheinander im Hintergrunddienst.
- Zwei Profile: ein Sparprofil für 2 GB RAM und ein Standardprofil ab 4 GB.
- Alle Werte sind Schätzungen. Ein Messlauf auf zwei Referenzgeräten gehört zu den Vorab-Tests.

### Passwörter und die Vorgabe „Post-Quantum-Hashes“

Einen genormten Post-Quantum-Passwort-Hash gibt es nicht. Die Post-Quanten-Standards betreffen Schlüsselaustausch und Signaturen [4]. Ein Quantencomputer kann das Durchprobieren von Passwörtern höchstens quadratisch beschleunigen, und speicherintensive Verfahren erschweren selbst das [5].

Die Umsetzung, der du am 22.12.2026 zugestimmt hast: Argon2id, die erste Wahl von OWASP [1] [3], mit 64 MiB Speicher, drei Durchläufen, Parallelität 1 und 256 Bit Ausgabe. Jedes Passwort bekommt einen eigenen zufälligen Salt. Dazu kommt ein Pepper, ein geheimer Schlüssel außerhalb der Datenbank. Die Passwortregeln folgen NIST [2].

Echte Post-Quanten-Verfahren setzt der Plan bei der Verbindung ein (TLS mit X25519MLKEM768) und bei den Signaturen der Prüfpunkte (ML-DSA neben Ed25519). Das BSI empfiehlt, solche Verfahren mit klassischen zu kombinieren [8].

### Änderungshistorie

Auslöser in der Datenbank protokollieren jedes Anlegen, Ändern und Löschen mit Zustand vorher und nachher, auch bei Massenänderungen und direkten Datenbankzugriffen. Ohne die Angabe, wer handelt (Nutzer oder benannter Systemauftrag), bricht jeder Schreibvorgang des Programms ab. Die Adminfläche zeigt den Verlauf je Nutzer, Objekt und Zeitraum.

### Revisionssichere Speicherung und Backups

Historie und Buchungen lassen sich nur ergänzen. Die Einträge sind über eine Prüfkette verbunden, deren Stand täglich signiert das Gerät verlässt. Backups gehen verschlüsselt an zwei Ziele, monatlich läuft ein automatischer Wiederherstellungstest.

Die Grenze bleibt: Wer vollen Zugriff auf den Server hat, kann Manipulation nicht unmöglich gemacht bekommen, nur erkennbar, und auch das nur, wenn die Prüfpunkte ausgelagert werden. Zugesagt wird deshalb „manipulationserkennende, nur anfügbare Historie; unterstützt GoBD-konformen Betrieb“, nicht „unveränderbar“ oder „zertifiziert“.

## Verworfene Entwürfe

Vier Agenten haben unabhängig je einen Stack entworfen, drei Bewerter haben sie verglichen. Der frühere Stand dieses Dokuments empfahl den Go-Entwurf, weil er bei Ressourcen und Betrieb vorn lag.

| Entwurf | Sicherheit und Datenschutz | Betrieb und Ressourcen | Umsetzbarkeit | RAM im Leerlauf (Schätzung) |
|---|:-:|:-:|:-:|---|
| Go mit SQLite, Java-Helfer nur bei Bedarf | 48 von 60 | 50 von 60 | 24 von 50 | 25 bis 50 MB |
| Go mit SQLite ohne Helfer | 46 von 60 | 49 von 60 | 22 von 50 | 25 bis 45 MB |
| Java-Monolith mit SQLite | 39 von 60 | 37 von 60 | 34 von 50 | 150 bis 220 MB |
| **Django mit PostgreSQL (gewählt)** | 43 von 60 | 21 von 60 | 37 von 50 | 250 bis 400 MB |

Die niedrige Bewertung im Betrieb hatte vier Gründe: vier Container, kein Einrichtungsassistent, der ungelöste Wechsel der PostgreSQL-Hauptversion und eine Wiederherstellung, die Fachwissen verlangt. Der Plan geht alle vier an: getrennte Einmal-Läufe statt eines komplizierten Startskripts, ein Einrichtungsbefehl mit Assistent, ein geführter Versionswechsel und eine Wiederherstellung mit einem Befehl auf einem leeren Gerät. Ob das trägt, zeigen erst die Vorab-Tests.

## Grenzen

- Nichts wurde gebaut oder gemessen. Alle Angaben zu RAM und Plattenbedarf sind Schätzungen.
- Die Recherche lief über Websuche. Seiten konnten nicht im Volltext abgerufen werden.
- Ob die Signaturbibliothek ML-DSA in den fertigen Paketen tatsächlich bereitstellt, ist unbestätigt und Teil der Vorab-Tests.

## Quellen

[1]: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
[2]: <https://pages.nist.gov/800-63-4/sp800-63b.html>
[3]: <https://www.rfc-editor.org/rfc/rfc9106>
[4]: <https://csrc.nist.gov/projects/post-quantum-cryptography/publications>
[5]: <https://arxiv.org/pdf/2110.04191>
[6]: <https://datatracker.ietf.org/doc/rfc10024/>
[7]: <https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/index.md>
[8]: <https://postquantum.com/security-pqc/bsi-tr-02102-cryptographic-guideline-update/>
[9]: <https://www.djangoproject.com/download/>
[10]: <https://postgresql.org/about/news/postgresql-19-released-3449>
[11]: <https://gunicorn.org/2026-news/>
[12]: <https://pypi.org/project/django-tasks-db/>
[13]: <https://tracker.debian.org/pkg/django-allauth>
[14]: <https://django-pgtrigger.readthedocs.io/en/stable/ignoring_triggers/>
[15]: <https://tracker.debian.org/weasyprint>
[16]: <https://pypi.org/project/fints/>
[17]: <https://restic.net/blog/2026-07-05/restic-0.19.1-released/>

1. [OWASP: Password Storage Cheat Sheet][1]
2. [NIST SP 800-63B-4: Passwortregeln][2]
3. [RFC 9106: Argon2][3]
4. [NIST: Post-Quanten-Standards FIPS 203, 204, 205][4]
5. [Forschung zu Quantenangriffen auf speicherintensive Hashverfahren][5]
6. [RFC 10024: hybrider Schlüsselaustausch für TLS 1.3][6]
7. [Cloudflare: Unterstützung für Post-Quanten-TLS][7]
8. [Zusammenfassung der BSI TR-02102, Fassung 2026][8]
9. [Django: Versionen und Unterstützungszeiträume][9]
10. [PostgreSQL 19: Veröffentlichung][10]
11. [Gunicorn: Neuigkeiten 2026][11]
12. [django-tasks-db][12]
13. [django-allauth im Debian-Paketverzeichnis][13]
14. [django-pgtrigger: Auslöser abschalten][14]
15. [WeasyPrint im Debian-Paketverzeichnis][15]
16. [python-fints][16]
17. [restic 0.19.1][17]
