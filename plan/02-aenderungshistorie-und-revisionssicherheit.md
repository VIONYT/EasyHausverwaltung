# Änderungshistorie und Revisionssicherheit

Teil des Umsetzungsplans, Übersicht in [Plan.md](../Plan.md). Stand: 23.12.2026. Es ist noch nichts umgesetzt.

## Das Wichtigste

- Die Datenbank selbst schreibt jede Änderung an Fach- und Anmeldedaten in ein Journal, in derselben Transaktion wie die Änderung. Die Anwendung darf das Journal lesen, aber weder ändern noch löschen.
- Eine Prüfkette verbindet alle Einträge über Prüfsummen. Signierte Prüfpunkte verlassen den Server, und ein Prüfprogramm auf einem zweiten Gerät erkennt, ob ein früherer Stand nachträglich verändert wurde.
- Löschung nach Fristablauf entfernt Inhalte, ohne die Kette zu brechen. Vorzeitiges oder unprotokolliertes Löschen meldet die Prüfung.
- Buchungen und die Datenbankzeilen archivierter Dokumente kann die Anwendung nicht ändern, weil ihr in der Datenbank das Änderungsrecht fehlt. Die Dateien selbst kann der Anwendungsprozess überschreiben oder löschen; das verhindert die Software nicht, sie erkennt es im Prüflauf, und ein Löschereignis vor Fristende zählt dort als Fehler, außer in den vorzeitig löschbaren Klassen. Eine Korrektur ist ein Storno oder eine neue Version.
- Zugesagt wird die Erkennung von Manipulation, nicht ihre Verhinderung. Wer Root-Rechte auf dem Server oder Superuser-Rechte in der Datenbank hat, kann die Historie fälschen; das fällt nur auf, wenn Prüfpunkte vorher ausgelagert wurden. Der Auftraggeber hat dieser Produktaussage am 22.12.2026 zugestimmt.
- Der Kern ist ein sicherheitskritischer Eigenbau mit dem einheitlichen Namen `protokoll` für Django-App und Datenbankschema, weil keine der vier geprüften Bibliotheken genügt. Er muss vor den Fachfunktionen entstehen. Schätzung: 400 bis 600 Zeilen Datenbankcode, 1200 bis 1800 Zeilen Python und mindestens ebenso viel Testcode.

## Wie die Erfassung funktioniert

Die Anwendung speichert ihre Daten in PostgreSQL. An jeder Tabelle mit Fach- oder Anmeldedaten hängt ein Trigger, also eine in der Datenbank hinterlegte Regel, die bei jeder Änderung einer Zeile automatisch ausgeführt wird. Der Trigger schreibt auf, was sich geändert hat, wer es war und wann. Das geschieht in derselben Transaktion, also in demselben Bündel von Änderungen, das ganz oder gar nicht gespeichert wird. Es gibt deshalb keine gespeicherte Änderung ohne Journaleintrag und keinen Journaleintrag ohne gespeicherte Änderung.

Der Trigger sitzt unterhalb der Anwendung. Er erfasst damit auch Änderungen, die an der üblichen Programmlogik vorbeigehen, zum Beispiel Massenänderungen, direkte SQL-Befehle und Importe. Die Anwendung meldet sich mit einer Datenbankrolle an, die das Journal nur lesen darf; sie heißt im Folgenden Laufzeitrolle. Tabellen und Funktionen gehören einer zweiten Rolle, der Eigentümerrolle `hv_owner`, die nur für Migrationen verwendet wird, also für Änderungen am Datenbankschema bei Installation und Update. Ein Programmfehler oder ein Angreifer, der die Anwendung übernimmt, kann Journaleinträge deshalb nicht ändern oder entfernen. Eine Änderung läuft so ab:

1. Ein Nutzer speichert in der Oberfläche zum Beispiel eine neue Miethöhe.
2. Die Anwendung öffnet eine Transaktion und teilt der Datenbank mit, welcher Nutzer handelt und aus welcher Quelle die Änderung stammt.
3. Die Anwendung ändert die Zeile. Der Trigger schreibt den Journaleintrag mit altem und neuem Wert.
4. Der Eintrag erhält die nächste laufende Nummer und eine Prüfsumme, in die die Prüfsumme des vorherigen Eintrags eingeht. So entsteht die Prüfkette: Wer einen alten Eintrag ändert oder entfernt, macht alle folgenden Prüfsummen ungültig.
5. Mindestens täglich signiert der Hintergrunddienst den aktuellen Stand der Kette. Diese kleine Datei heißt Prüfpunkt und verlässt den Server mit dem Backup und, wenn ein Mailserver eingerichtet ist, per E-Mail.
6. Ein Prüfprogramm auf einem zweiten Gerät vergleicht neue Prüfpunkte mit den dort gesammelten älteren.

| Zugesagt | Nicht zugesagt |
|---|---|
| Jede Änderung der Anwendung erzeugt einen Journaleintrag, auch bei Massenänderungen, direktem SQL und Importen. | Lesezugriffe werden nicht vollständig protokolliert, sondern nur nach Kategorie. |
| Die Anwendung und ein Angreifer, der sie übernimmt, können Einträge nicht ändern oder löschen. Einzige Ausnahme ist der protokollierte Löschlauf: nach Ablauf der Mindestfrist, in den Klassen „vorzeitig löschbar“ auch davor. | Ein Root-Nutzer des Servers oder ein Datenbank-Superuser kann Trigger abschalten und die Kette neu berechnen. |
| Manipulation an Journal, Buchungen und archivierten Dokumenten wird erkannt, sofern Prüfpunkte den Server verlassen haben. Für Buchungen und andere Fachzeilen gilt das erst mit der Vollprüfung (Prüfstufe B), die den Tabelleninhalt mit dem Journal abgleicht. | Die Datenbank stellt nicht selbst fest, welcher Mensch handelt. Die Zuordnung zum Nutzer liefert die Anwendung. |
| Vorzeitiges Löschen von Inhalten fällt bei der Prüfung auf. | Die Software ist nicht „GoBD-zertifiziert“, „unveränderbar“ oder „fälschungssicher“. GoBD sind die Grundsätze der Finanzverwaltung zur ordnungsmäßigen Führung und Aufbewahrung von Büchern und Unterlagen in elektronischer Form. |

## Erfassungsschicht: Eigenbau statt Bibliothek

Der Kern besteht aus der Django-App `protokoll` und aus Datenbankfunktionen in PL/pgSQL, der Programmiersprache innerhalb von PostgreSQL. Die Funktionen liegen als versionierte SQL-Dateien im Quelltext und werden über Django-Migrationen ausgeliefert. Der Kern braucht keine PostgreSQL-Erweiterung und nutzt nur Funktionen, die es seit PostgreSQL 13 gibt. Er ist damit unabhängig davon, ob das festgeschriebene PostgreSQL 18 oder das mitgetestete PostgreSQL 19 läuft. Ebenfalls verworfen wurden `pgaudit`, das in das Serverprotokoll statt in prüfbare Tabellen schreibt, und Event Sourcing, also das Speichern aller Daten nur als Ereignisfolge, das für einen einzelnen Entwickler zu aufwendig ist.

| Verworfene Bibliothek | Stand laut Recherche | Grund |
|---|---|---|
| `django-auditlog` | 3.4.2 laut Debian; die Dokumentation nennt Django 4.2 bis 5.2 [1] | Arbeitet über Signale der Anwendung. Massenänderungen, direktes SQL und Eingriffe über die Datenbankkonsole sieht es nicht. |
| `django-simple-history` | 3.13.0 vom 22.07.2026; Django 6.1 seit 3.12.0 (laut PyPI) | Gleiche Lücke wie bei `django-auditlog`. |
| `django-pghistory` | 3.9.2 vom 17.02.2026; Freigabe für Django 6 nicht gefunden [2] | Arbeitet mit Triggern, legt aber eine Ereignistabelle je Modell an und kennt weder Kette noch Rollentrennung. Es baut auf `django-pgtrigger` auf. |
| `django-pgtrigger` | 4.17.0 vom 04.12.2025; nennt Django 4.2 bis 6.0 | Die Trigger lassen sich über die Einstellung `pgtrigger.ignore` für eine Transaktion abschalten [3]. Das kann jede Sitzung der Laufzeitrolle. |

## Aufbau des Journals

Jeder Journaleintrag besteht aus drei Zeilen in drei Tabellen mit demselben Schlüssel aus `kette_id` und `seq`, der laufenden Nummer. Die Trennung erlaubt es, Inhalte nach Fristablauf zu löschen, ohne die Kette anzufassen. Die Kette allein enthält nur gesalzene Prüfsummen und Nummern, keine lesbaren Inhalte. Solange Kopf, Nutzlast und Salz auf dem Server liegen, sind diese Prüfsummen für den Betreiber einem Eintrag zuordenbar und damit allenfalls pseudonym; ob sie außerhalb des Servers als personenbezogen gelten, ist ungeklärt und bleibt es vorerst, weil nach der Entscheidung des Auftraggebers vom 22.12.2026 keine Datenschutzberatung beauftragt wird. Der Punkt steht bei den Risiken; der Betreiber bewertet ihn selbst, bevor er Kettensegmente an Dritte gibt.

| Tabelle im Schema `protokoll` | Inhalt | Lebensdauer |
|---|---|---|
| `kette` | laufende Nummer, Prüfsumme des Vorgängers, Prüfsumme des Kopfes, Prüfsumme der Nutzlast, eigene Prüfsumme, Formatversion | dauerhaft |
| `eintrag_kopf` | Zeit, Akteur, Akteursart, Quelle, Datenbankrolle, Anwendungsname, Vorgangskennung, Sitzungs-Hash, Tabelle, Objektkennung als Text, Aktion, Namen der geänderten Felder, Mandant, Aufbewahrungsklasse, Salz | bis zum Fristablauf |
| `eintrag_nutzlast` | Text mit alten und neuen Werten, Salz | bis zum Fristablauf |
| `loeschlauf`, `loesch_position` | Protokoll jedes Löschlaufs und der dabei entfernten Positionen | dauerhaft |
| `pruefpunkt`, `pruefung_lauf` | signierte Prüfpunkte und Ergebnisse der Prüfläufe | dauerhaft |
| `aufbewahrungsklasse` | Mindestfrist je Klasse und Kennzeichen „harte Frist“ und „vorzeitig löschbar“ | Änderung durch eine Migration; Verlängern einer Frist über eine Kernfunktion, Verkürzen nur im Einmal-Lauf der Eigentümerrolle |

Das Salz ist ein Zufallswert, der in die Prüfsumme eingeht. Als Aktion sind Einfügen, Ändern, Löschen, Leeren einer Tabelle, Schemaänderung und Ereignis vorgesehen. Als Ereignis stehen im Journal auch Bestätigungen des Nutzers, jeweils mit Akteur und Zeit; sie sind gewöhnliche Datenänderungen in der Kette für Daten, und ihre Frist zählt ab dem Ablauf des Kalenderjahres des Eintrags. Die Übernahme mitgelieferter Mustertexte (Verträge und Schreiben) als eigene Vorlagen samt Bestätigung des Hinweises auf den ungeprüften Mustertext trägt die Aufbewahrungsklasse `VERTRAG`; der Betreiber kann eine Vorlage einzeln oder alle mitgelieferten Vorlagen in einem Schritt mit einer Bestätigung übernehmen. Die Klasse `BUCH` tragen zwei Bestätigungen zur Buchhaltung: im Modus „doppelt“ die Bestätigung des Buchungsschemas (Vorschau gesehen, Datum, optional „geprüft durch“), ohne die der erste Buchungslauf eines Buchungskreises nicht startet, und im Modus „einfach“ die einmalige Bestätigung des Hinweises bei der Einrichtung, dass der mitgelieferte Kontenplan-Vorschlag nicht steuerlich geprüft ist. Änderungen an Vorlagen, Kontenplan, Kontenfunktionen und Kontenfindung erfasst der Trigger wie jede andere Fachänderung. Verworfen wurden eine einzige Tabelle, deren Nutzlastspalte beim Löschen geleert wird (das weicht „nur anfügen“ auf), eine Tabelle je Modell und ein Merkle-Baum nach RFC 6962, der für diese Größe unnötig ist. Für den Kern gelten diese Regeln:

- Auf allen Kerntabellen außer der Klassentabelle `aufbewahrungsklasse` gibt es nur Einfügen und Löschen, nie Ändern; deren Fristwert ändern nur eine Migration, die Kernfunktion zum Verlängern und der Einmal-Lauf der Eigentümerrolle zum Verkürzen. Gelöscht wird nur an Kopf und Nutzlast und nur über die Redaktionsfunktion aus dem Abschnitt zur Löschung.
- Das Journal hat keine Fremdschlüssel auf Fachtabellen. Version 1 verzichtet auf Partitionierung.
- Der Kopf erhält drei Indizes: nach Tabelle, Objektkennung und Nummer, nach Akteur und Nummer sowie einen BRIN-Index auf die Zeit, also einen platzsparenden Index für zeitlich geordnete Daten.
- `kette_id` ist von Anfang an vorhanden: 1 steht für Daten, 2 für Zugriffe. In Stufe 1 gibt es genau diese beiden Ketten; die Spalte hält den Weg zu einer Kette je Mandant offen.

## Erfassung

Eine einzige, allgemeine Triggerfunktion hängt an jeder erfassten Tabelle und läuft nach jedem Einfügen, Ändern und Löschen einmal je Zeile. Sie ist mit `SECURITY DEFINER` angelegt, läuft also mit den Rechten ihres Eigentümers, sodass die Laufzeitrolle kein Schreibrecht auf das Journal braucht. Der Trigger ist im Modus `ENABLE ALWAYS` angebracht und feuert damit auch, wenn eine Sitzung `session_replication_role` auf `replica` stellt [4]. Verworfen wurden Anweisungstrigger mit Übergangstabellen (schneller bei Massenläufen, aber komplexer; erst nach einer Messung) und volle Vorher- und Nachher-Zeilen bei jeder Änderung (Platzbedarf).

| Regel | Festlegung |
|---|---|
| Nutzlast | Beim Einfügen die vollständige neue Zeile, beim Ändern nur die geänderten Spalten mit altem und neuem Wert, beim Löschen die vollständige alte Zeile |
| Ignorierte Spalten | Je Tabelle festgelegt, zum Beispiel `last_login`. Ändern sich nur solche Spalten, entsteht kein Eintrag. |
| Maskierte und verschlüsselte Spalten | Bei Passwort-Hash und Geheimnissen steht nur der Vermerk „geändert“ im Journal. Feldverschlüsselte Spalten stehen als Chiffretext darin. |
| Triggerargumente und Einstellungen | Schlüsselspalten, Aufbewahrungsklasse, ignorierte und maskierte Spalten je Tabelle; Suchpfad und Zeitzone UTC fest an der Funktion |
| Erfasste Systemtabellen | Nutzer, Gruppen, Rechte, Tabellen von `django-allauth`, `django_migrations`, `django_admin_log` |

`TRUNCATE` ist der Befehl, der eine Tabelle in einem Schritt leert. Zeilentrigger feuern dabei nicht; Trigger für `TRUNCATE` gibt es nur je Anweisung [4]. Deshalb gelten zwei Maßnahmen zugleich. Die Laufzeitrolle erhält auf keiner Tabelle das Recht `TRUNCATE`, ebenso wenig `REFERENCES` und `TRIGGER`. Zusätzlich hängt an jeder erfassten Tabelle ein Anweisungstrigger vor `TRUNCATE`, ebenfalls im Modus `ENABLE ALWAYS`: Er bricht für Mitglieder der Laufzeitrolle ab und schreibt für andere Rollen ein Ereignis mit Tabelle, Rolle und Zeilenzahl ins Journal. Der Rechteentzug verhindert also, und der Trigger macht ein `TRUNCATE` durch die Eigentümerrolle sichtbar. Für alle Rollen abzubrechen scheidet aus, weil Djangos Testlauf Tabellen auf diesem Weg leert. Auf den Kerntabellen selbst bricht ein Schutztrigger Ändern, Löschen und `TRUNCATE` für alle Rollen ab, ausgenommen den Fristwert der Klassentabelle `aufbewahrungsklasse` auf den drei genannten Wegen; Löschen an Kopf und Nutzlast ist nur aus der Redaktionsfunktion heraus möglich.

Zeilentrigger sehen keine Schemaänderungen, also keine Befehle, die Tabellen, Spalten, Trigger oder Funktionen anlegen, ändern oder entfernen. Dafür gibt es drei Ebenen:

1. Verhindern: Die Laufzeitrolle besitzt nichts und darf in keinem Schema Objekte anlegen.
2. Protokollieren: Ein Event-Trigger, also ein Trigger, der auf Schemabefehle statt auf Zeilen reagiert, hängt an `ddl_command_end` und `sql_drop`. Er schreibt Befehlsart und Objektkennung jeder Schemaänderung als Journaleintrag. Er gehört dem Superuser, wird im Einmal-Lauf `db-pflege` angelegt und kann von `hv_owner` nicht abgeschaltet werden.
3. Erkennen: Nach jedem Migrationslauf wird ein Schema-Fingerabdruck als Ereignis geschrieben und in jeden Prüfpunkt aufgenommen. Er ist eine Prüfsumme über Tabellen, Spalten, Trigger samt Aktivzustand, Funktionsrümpfe und Rechte. Die tägliche Prüfung und die Prüfung nach einer Wiederherstellung rechnen ihn nach.

Laut Dokumentation zu PostgreSQL 17 darf nur ein Superuser Event-Trigger anlegen [5]. Ein Vorschlag, das auch Datenbank-Eigentümern zu erlauben, wurde 2025 auf der Entwicklerliste kontrovers diskutiert; der Stand für PostgreSQL 18 und 19 ist unbelegt. Ein zusätzlicher Betriebsschritt entsteht nicht, weil `db-pflege` für die Rollenanlage ohnehin Superuser-Rechte braucht. Angewandte Migrationen stehen zusätzlich im Journal, weil `django_migrations` erfasst ist. Verworfen wurde ein Event-Trigger, der die Erfassungstrigger selbst anbringt, weil das mit `pg_restore` und der Ausnahmeliste kollidiert.

Der Befehl `protokoll_abgleich` läuft als letzter Schritt jedes Migrationslaufs unter `hv_owner`. Er ist idempotent, kann also beliebig oft ohne Nebenwirkung laufen, und dient Neuinstallation, Update und Reparatur zugleich. Er bringt Zeilen- und `TRUNCATE`-Trigger an jeder Tabelle des Anwendungsschemas an, die nicht auf der Ausnahmeliste steht, erneuert Trigger bei geänderten Regeln, setzt die Rechte der Laufzeitrolle nach einer zentralen Rechtematrix und schreibt den Schema-Fingerabdruck. Hat eine neu erfasste Tabelle schon Zeilen, schreibt er einen Bestandseintrag mit Zeilenzahl und Prüfsumme; das schließt die Lücke zwischen dem Anlegen der Tabelle und dem Anbringen der Trigger. Die Ausnahmeliste ist eine Konstante im Code mit Begründung je Eintrag: Sitzungen, Aufgabenwarteschlange von `django-tasks-db`, Cache und Ratenzähler. Derselbe Vollständigkeitstest läuft in der automatischen Prüfung und beim Start von `web` und `worker`; schlägt er fehl, startet die Anwendung nicht.

## Nutzerbezug und Verhalten ohne Kontext

Der Trigger kennt von sich aus nur die Datenbankrolle, nicht den angemeldeten Menschen. Die Anwendung übergibt deshalb einen Kontext: Akteur, Akteursart (`nutzer`, `system`, `anonym`), Quelle (`web`, `worker`, `cli`), Vorgangskennung, Sitzungs-Hash und optional einen Auftragsnamen. Die Werte werden mit `set_config` und `is_local = true` gesetzt, gelten also nur für die laufende Transaktion und verschwinden mit ihrem Ende. Genau eine Stelle setzt den Kontext: ein Baustein, der eine äußere Transaktion öffnet und darin eine Datenbankfunktion aufruft. Ihn verwenden eine Middleware (die Zwischenschicht, die jede Web-Anfrage umschließt) nach Djangos `AuthenticationMiddleware`, ein Dekorator für Hintergrundaufgaben und eine Basisklasse für Management-Befehle. Auch der Mandantenkontext aus [01 Architektur und Datenmodell](01-architektur-und-datenmodell.md) wird dort gesetzt, damit es bei einer einzigen Stelle bleibt.

Zwei Transaktionsebenen sind nötig. Djangos Einstellung `ATOMIC_REQUESTS` umschließt laut Dokumentation nur die View, also die Funktion, die eine Anfrage fachlich beantwortet [6]. Die Middleware läuft außerhalb; ein Kontext aus einer gewöhnlichen Middleware wäre vor der View wieder verschwunden. Die äußere Transaktion allein genügt aber auch nicht: Django wandelt Ausnahmen der View in Antworten um, bevor die Middleware sie sieht, sodass Teiländerungen einer fehlgeschlagenen View gespeichert würden (unbelegt, Teil eines Vorab-Tests). Deshalb bleibt `ATOMIC_REQUESTS` eingeschaltet. Die View läuft dann als Sicherungspunkt innerhalb der äußeren Transaktion und wird bei einer Ausnahme zurückgerollt.

- Nach erfolgreicher Anmeldung setzt ein Signal-Handler den Kontext in derselben Transaktion neu.
- Ereignisse über abgelehnte Zugriffe schreibt die Middleware nach der View im äußeren Block, damit sie das Zurückrollen der View überstehen.
- Ein selbst definierter Parameter bleibt nach lokalem Setzen für die Verbindung als leere Zeichenkette bestehen [7]. Der Trigger behandelt leere Zeichenketten deshalb wie „nicht gesetzt“.

Verworfen wurden sitzungsweites Setzen (der Kontext würde über den Verbindungspool in fremde Anfragen wandern), das Anhängen des Kontexts an jede einzelne Anweisung wie bei `django-pghistory` und Djangos `process_view`, das vor der Transaktion der View läuft. Fehlt der Kontext, bricht der Trigger die Änderung für die Laufzeitrolle ab. Ein vergessener Kontext wird so zum lauten Fehler statt zur unzugeordneten Änderung.

| Situation | Verhalten des Triggers |
|---|---|
| Anmelderolle ist Mitglied von `hv_laufzeit`, Quelle fehlt oder ist ungültig | Abbruch |
| Quelle `web` ohne Akteur | Abbruch, außer auf einer kurzen Liste von Tabellen für anonyme Abläufe wie Anmeldung und Passwort-Rücksetzung |
| Quelle `worker` | Akteur ist der auslösende Nutzer oder ein benannter Systemakteur mit Auftragsname |
| Quelle `cli` | Nur über einen Unterbefehl der Anwendung, der einen benannten Nutzer und einen Grund verlangt und den Eingriff protokolliert. Eine Datenbankkonsole der Laufzeitrolle kann nur schreiben, wenn sie den Kontext von Hand setzt; das kann jeder, der das Passwort von `hv_app` kennt, auch mit frei gewähltem Akteur und frei gewählter Quelle. Die Regel schützt vor versehentlichem Schreiben ohne Kontext, nicht vor absichtlichem. |
| `hv_owner` oder Superuser ohne Kontext | Erlaubt. Der Eintrag erhält die Quelle `migration` (erkannt am Anwendungsnamen des Migrationslaufs) oder `db-direkt`. |

Datenbankrolle und Anwendungsname zeichnet der Trigger unabhängig vom Kontext auf. Berechtigungsentscheidungen stützen sich nie auf Kontextwerte, sondern nur auf die Anmelderolle (`session_user`) und ihre Rollenmitgliedschaft; der Kontext dient ausschließlich der Zuordnung.

Der Verbindungspool von psycopg 3 in Django (Option `pool`, verlangt `CONN_MAX_AGE = 0`) ist zulässig, weil der Kontext nur für die Transaktion gilt [8]. Ein automatischer Test verbietet sitzungsweites `SET` und `set_config` mit `is_local = false` im Anwendungscode. Hintergrundaufgaben laufen über `django-tasks-db`. Jede Aufgabe öffnet den Kontext selbst, und die Kennung des auslösenden Nutzers reist als Aufgabenargument mit. Massenläufe schließen in Blöcken von etwa 500 bis 1000 Zeilen ab, jeder Block mit eigenem Kontext. Langsame Arbeit wie PDF-Erzeugung und Netzwerkzugriffe findet nie innerhalb einer Schreibtransaktion statt. Für Argon2id gilt: Alle Endpunkte, die ein Passwort prüfen oder setzen (Anmeldung, erneute Anmeldung, Passwort ändern, Passwort setzen über Einrichtungs- oder Rücksetzlink), nehmen die Kettensperre nicht früh, sondern erst im Trigger nach der Hash-Berechnung; sonst hielte eine Anfrage die Sperre für die Dauer des Hashs und der Wartezeit am Semaphor. Als Zeitlimits gelten `lock_timeout` 10 Sekunden, `idle_in_transaction_session_timeout` 60 Sekunden und `statement_timeout` 30 Sekunden im Dienst `web` sowie 10 Minuten im Dienst `worker`.

## Rollentrennung

| Rolle | Aufgabe | Bezug zum Journal |
|---|---|---|
| `postgres` (Superuser) | Nur im Dienst `db` und im Einmal-Lauf `db-pflege` | Besitzt den Event-Trigger. |
| `hv_owner` | Besitzt Schemata, Tabellen und Funktionen und führt nur Migrationen aus. Ohne `SUPERUSER`, `CREATEROLE`, `CREATEDB` und `BYPASSRLS`. | Schreibt ohne Kontext und wird als `migration` oder `db-direkt` markiert. |
| `hv_laufzeit` | Gruppenrolle ohne Anmeldung, trägt alle Laufzeitrechte | Nur Lesen auf Kerntabellen; Ausführungsrecht nur auf die wenigen aufrufbaren Kernfunktionen. |
| `hv_app` | Anmelderolle von `web` und `worker`, Mitglied von `hv_laufzeit`, mit Verbindungslimit | Wie `hv_laufzeit`. |
| `hv_backup`, `hv_restoretest` | Sicherung und Wiederherstellungstest, siehe [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md) | Keine Mitglieder von `hv_laufzeit`. Ihre Rechte am Schema `protokoll` legt Dokument 04 fest. |

Die Gruppenrolle erlaubt später weitere Anmelderollen, etwa für ein Portal, ohne neue Rechtepflege. Die Startreihenfolge in Docker Compose trennt die Zugangsdaten:

1. `db` startet.
2. `db-pflege` läuft als Superuser und ist idempotent: Rollen, Passwörter aus Geheimnisdateien, Datenbank in UTF-8, Event-Trigger.
3. `migrate` läuft als `hv_owner`: Migrationen, `protokoll_abgleich`, Selbsttest.
4. `web` und `worker` starten als `hv_app`.

Das Geheimnis von `hv_owner` ist nur in `migrate` eingehängt, das des Superusers nur in `db` und `db-pflege`. Im Selbsttest verweigert `migrate` die Arbeit als Laufzeitrolle, und `web` und `worker` verweigern den Start, wenn ihre Rolle etwas besitzt oder Eigentümerrechte hat. Ein übernommener Web-Prozess findet damit keine Zugangsdaten, mit denen er das Journal ändern könnte. `db-pflege` muss auch vor einer Wiederherstellung laufen, weil `pg_dump` keine Rollen enthält; zurückgespielt wird nur in eine leere Datenbank. In diesem Fall legt `db-pflege` zunächst nur Rollen und Datenbank an; den Event-Trigger legt es erst nach `pg_restore` an oder schaltet ihn erst dann ein, weil er sonst bei jedem Schemabefehl der Wiederherstellung in die Kette schriebe, die gerade zurückgespielt wird. Der Event-Trigger-Eintrag des Abzugs wird beim Zurückspielen ausgelassen, auch im Wiederherstellungstest unter `hv_restoretest`.

| Tabellenart | Rechte von `hv_laufzeit` |
|---|---|
| Fachtabellen | Lesen, Einfügen, Ändern, Löschen |
| Nur-Anfüge-Fachtabellen (Buchungen, Dokumentzeilen) | Lesen und Einfügen |
| Kerntabellen im Schema `protokoll` | nur Lesen |
| Alle Tabellen | kein `TRUNCATE`, `REFERENCES`, `TRIGGER`, kein Besitz, kein Anlegen von Objekten |

Für alle Funktionen mit `SECURITY DEFINER` gelten feste Regeln, weil ein Aufrufer sonst eigene Objekte unterschieben könnte, die mit Eigentümerrechten laufen [9]. Der Suchpfad ist an der Funktion festgelegt (nur `pg_catalog` und das Kernschema, `pg_temp` zuletzt). Alle Objektnamen tragen den Schemanamen. Das Ausführungsrecht ist allen entzogen und nur gezielt an `hv_laufzeit` vergeben. Dynamisches SQL kommt nur mit sicher maskierten Bezeichnern vor, und Argumente werden geprüft. Ein automatischer Test liest den Systemkatalog und schlägt fehl, wenn eine solche Funktion ohne festen Suchpfad oder mit Ausführungsrecht für alle existiert. Verworfen wurden ein Startskript, das im Anwendungscontainer als `hv_owner` migriert, das zeitweise Sperren von `hv_owner` (braucht `CREATEROLE`) und eine dritte Besitzerrolle nur für das Journal (Nutzen gering, solange der Event-Trigger dem Superuser gehört).

## Prüfkette

Je Kette gibt es eine lückenlose laufende Nummer. Als Prüfsumme dient SHA-256. Das Anfügen läuft so ab:

1. Die Anfügefunktion nimmt eine Advisory-Sperre, also eine frei vergebbare Sperre der Datenbank, die an keine Zeile gebunden ist. Sie gilt für die Transaktion und hat zwei Schlüssel: eine feste Klassenkonstante und die `kette_id`.
2. In einer eigenen Anweisung liest die Funktion das letzte Glied der Kette über den Primärschlüssel.
3. Sie fügt das Glied mit der nächsten Nummer an. Seine Prüfsumme ist SHA-256 über die Prüfsumme des Vorgängers, die Nummer, die Prüfsumme des Kopfes und die Prüfsumme der Nutzlast.
4. Die Sperre gilt bis zum Abschluss der Transaktion. Die Reihenfolge der Nummern ist damit die Reihenfolge der Abschlüsse.

Eine Sequenz, der Zähler der Datenbank, scheidet aus: Sie hinterlässt beim Zurückrollen Lücken, die von gelöschten Einträgen nicht zu unterscheiden wären. Der Primärschlüssel aus `kette_id` und `seq` ist die zweite Sicherung. Schreibende Transaktionen müssen in der Isolationsstufe `READ COMMITTED` laufen, sonst bricht der Trigger mit klarer Meldung ab. Sperren und Lesen müssen getrennte Anweisungen sein, weil der gelesene Stand sonst veraltet wäre (unbelegt, Teil eines Vorab-Tests).

Angemeldete Anfragen mit schreibender HTTP-Methode und schreibende Hintergrundaufgaben nehmen die Sperre schon beim Setzen des Kontexts; Endpunkte für Anmeldung und Zwei-Faktor-Prüfung sowie alle Endpunkte, die ein Passwort prüfen oder setzen (erneute Anmeldung, Passwort ändern, Passwort setzen), tun das nicht. Der Trigger nimmt die Sperre in jedem Fall erneut. Das frühe Sperren verhindert Verklemmungen zwischen Zeilensperren und Kettensperre. Die Folge ist, dass Schreibtransaktionen nacheinander laufen. Bei wenigen gleichzeitigen Nutzern ist das vertretbar, aber ungemessen. Zeigt die Messung Engpässe, ist der Rückfall das Versiegeln erst beim Abschluss der Transaktion. Verworfen wurde eine ständig aktualisierte Kopfzeile mit Zeilensperre, weil sie sich während langer Sicherungsläufe aufbläht.

| Teil | Was in die Prüfsumme eingeht |
|---|---|
| Nutzlast | Der Trigger erzeugt den Text einmal (JSON-Ausgabe der Datenbank mit UTC und ISO-Datum) und speichert genau diese Bytes. Die Prüfsumme ist SHA-256 über Salz und gespeicherte UTF-8-Bytes. |
| Kopf | Feste Feldreihenfolge, jedes Feld mit Längenangabe (Bytezahl, Trennzeichen, Bytes), fehlende Werte mit eigener Marke, Zeit als ganze Mikrosekunden seit 1970. Die Prüfsumme ist SHA-256 über Salz und diese Bytes. |
| Kettenglied | Feste Binärfolge aus Prüfsumme des Vorgängers, Nummer als 8 Byte und beiden Prüfsummen |
| Salz | Je 32 Byte aus zwei eingebauten Zufalls-UUIDs (244 Zufallsbit), ohne Erweiterung |
| Formatversion | In jeder Zeile; die Datenbankkodierung UTF-8 erzwingt `db-pflege` |

Der Prüfer verarbeitet damit nur gespeicherte Bytes und muss die JSON-Ausgabe von PostgreSQL nicht nachbilden. Die Kette bleibt so über Hauptversionen von PostgreSQL und im eigenständigen Python-Prüfer stabil. Verworfen wurden eine JSON-Kanonisierung nach RFC 8785 auf beiden Seiten (zwei Implementierungen müssten bitgenau übereinstimmen) und eine Prüfsumme über neu erzeugten JSON-Text (versionsabhängig).

## Löschung nach DSGVO

Löschen heißt im Journal: Kopfzeile, Nutzlastzeile oder beide werden samt Salz entfernt, das Kettenglied bleibt. Ohne Salz lässt sich aus der verbleibenden Prüfsumme auch ein kurzer Inhalt nicht erraten. Ob die verbleibende Prüfsumme rechtlich als gelöscht gilt, ist nicht abschließend geklärt und bleibt offen, weil vorerst keine Datenschutzberatung beauftragt wird (Entscheidung des Auftraggebers vom 22.12.2026); der Punkt steht bei den Risiken und als Hinweis bei den Pflichten des Betreibers. Löschen darf nur die Redaktionsfunktion, und sie prüft die Fristen selbst:

1. Jede Tabelle hat eine Aufbewahrungsklasse mit Mindestfrist und den Kennzeichen „harte Frist“ und „vorzeitig löschbar“.
2. Bei harter Frist (Buchungen, Belege) lehnt die Funktion ab, solange das Ende des Kalenderjahres des Eintrags zuzüglich der Frist nicht erreicht ist.
3. Auch bei Klassen ohne harte Frist prüft die Funktion die Mindestfrist der Klasse selbst und löscht nur innerhalb eines vorher eröffneten, protokollierten Löschlaufs. Vor Ablauf der Mindestfrist entfernt sie Inhalte nur in Klassen, die in der Klassentabelle als „vorzeitig löschbar“ gekennzeichnet sind (Interessenten und Stammdaten nach Vertragsende, für Löschanträge); `SYSTEM`, `ZUGRIFF` und `BRIEF` gehören nie dazu. Die Grenze bleibt: In den vorzeitig löschbaren Klassen kann ein übernommener Anwendungsprozess einen Löschlauf eröffnen und Inhalte entfernen; das steht dann als Löschlauf in der Kette.
4. Jeder Lauf schreibt Löschpositionen (Nummer und Lauf) und einen Journaleintrag mit Klasse, Stichtag, Anzahl und Prüfsumme über die Positionsliste.

Die Kettenprüfung wendet danach eine einfache Regel an. Für jedes Kettenglied gilt entweder „Kopf und Nutzlast vorhanden und Prüfsumme stimmt“ oder „Löschposition vorhanden, der Lauf steht in der Kette, die Prüfsumme der Positionsliste stimmt und die Frist war erfüllt oder die Klasse ist vorzeitig löschbar“. Alles andere meldet sie als „vorzeitig oder unprotokolliert gelöscht“. Während einer laufenden Frist werden Daten gesperrt statt gelöscht; die Ausnahme sind Löschanträge in den vorzeitig löschbaren Klassen. Verworfen wurde das Löschen durch Vernichten eines Schlüssels je Person, weil es eine Schlüsselverwaltung verlangt und seine Anerkennung offen ist.

## Zugriffsprotokoll

Zugriffs- und Sicherheitsereignisse laufen über denselben Mechanismus in der zweiten Kette (`kette_id` 2): dieselbe Anfügefunktion, dieselben Tabellen, derselbe Rechteentzug. Einträge entstehen nur über eine aufrufbare Kernfunktion. Das Protokoll lässt sich in der Oberfläche nicht abschalten. Verworfen wurden das Protokollieren jeder Leseanfrage (Vollüberwachung der Nutzer, Speicherbedarf) und das Mischen von Zugriffen in die Datenkette (andere Fristen, mehr Konkurrenz um die Sperre).

- Erfasst wird nach Kategorie: Anmeldung, Fehlversuch, Abmeldung, Ereignisse der Zwei-Faktor-Anmeldung, erneute Anmeldung, Dokumentabruf, Exporte (CSV, DATEV, Prüferzugang), Einsicht in Bank- und Personenstammdaten, Aufruf der Historie, abgelehnte Zugriffe und der Start von Hintergrundaufträgen.
- Die IP-Adresse wird gekürzt gespeichert.
- Die Aufbewahrungsklasse `ZUGRIFF` hat die Voreinstellung 12 Monate, einstellbar von 6 bis 24: in der Oberfläche nur verlängerbar, kürzer als 12 Monate nur über den protokollierten Befehl auf der Kommandozeile aus dem Abschnitt „Aufbewahrungsklassen“. Danach entfernt der Löschlauf Kopf und Nutzlast; die Kettenglieder bleiben.
- Die Middleware sammelt Zugriffsereignisse während der Anfrage und schreibt sie unmittelbar vor dem Abschluss der Transaktion. Schlägt das fehl, wird die Antwort nicht ausgeliefert. Die Sperre der zweiten Kette wird so nur kurz gehalten.

## Prüfpunkte und Prüfung vom zweiten Gerät

Ein Prüfpunkt ist eine kleine Textdatei mit festen Zeilen: Formatversion, Installationskennung, je Kette Nummer und Prüfsumme, Zeit, Version der Anwendung, Schema-Fingerabdruck, Wurzel-Prüfsumme des Dokumentmanifests, Prüfsumme des vorigen Prüfpunkts und Schlüsselkennungen; nach einer Wiederherstellung zusätzlich Nummer und Prüfsumme des zurückgespielten Kettenkopfs.

| Punkt | Festlegung |
|---|---|
| Signaturen | Zwei getrennte Signaturen über genau diese Bytes: Ed25519 als klassisches Verfahren und ML-DSA-65 als Verfahren, das auch Quantencomputern standhalten soll. Gültig ist ein Prüfpunkt nur, wenn beide stimmen. |
| Zeitpunkte | Bei jedem Backup, mindestens täglich, vor und nach jeder Migration sowie nach jeder Wiederherstellung |
| Erzeuger | Nur der Dienst `worker`. Die Datenbank nimmt einen Prüfpunkt nur an, wenn Nummer und Prüfsumme zur Kette passen. |
| Schlüssel | Entstehen mit `hv init` auf der Kommandozeile, liegen als Dateien mit Modus 0600 vor und sind nur in `worker` eingehängt. Öffentliche Schlüssel und Fingerabdrücke stehen im Einrichtungsprotokoll und in der Adminfläche. Ein Schlüsselwechsel ist ein Journalereignis, das der alte Schlüssel gegenzeichnet. |
| Bibliothek | `cryptography` 51.0.0 (Changelog-Eintrag vom 01.12.2026) [10]. Rückfall ist die OpenSSL-Kommandozeile ab 3.5 im Image [11]. |

`cryptography` enthält ML-DSA seit 47.0.0, damals nur mit AWS-LC oder BoringSSL, und seit 49.0.0 auch mit OpenSSL ab 3.5 [10]. Ob die auf PyPI verteilten Pakete der Version 51.0.0 die Schnittstelle tatsächlich freischalten, ist unbelegt und Gegenstand eines Vorab-Tests. Das Format trägt Algorithmus- und Schlüsselkennung, ein Wechsel braucht also keine Datenmigration. Die Wahl von ML-DSA-65 und die Kombination aus klassischem und neuem Verfahren folgen der Linie des Bundesamts für Sicherheit in der Informationstechnik (unbelegt). Verworfen wurden Ed25519 allein, HMAC (der Prüfer bräuchte das Geheimnis), die kombinierten Schlüssel aus ML-DSA-44 und Ed25519 in `cryptography` 51.0.0 (für OpenSSH gedacht, niedrigere Sicherheitsstufe) sowie zusätzliche Bibliotheken wie liboqs. Das Schlüsselpaket beschreibt [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md).

Signaturen schützen die ausgelagerten Kopien, nicht gegen Root auf dem Server. Erkennung entsteht erst beim Vergleich mit einem älteren Prüfpunkt, den der Server nicht mehr ändern kann. Das Fenster für eine unbemerkte Umschreibung ist der Abstand zwischen zwei ausgelagerten Prüfpunkten. Jeder Prüfpunkt verlässt den Server deshalb auf bis zu drei Wegen:

1. In jedes Backup, zusammen mit den Kettensegmenten. Ein Segment ist der Export der Tabelle `kette` vom Ende des vorigen Segments bis zum Prüfpunkt des Backups als Datei, die nach dem Schreiben nicht mehr geändert wird. Alle Segmente bleiben in einem eigenen Verzeichnis neben der Dokumentenablage liegen, das nie geleert wird, und jedes Backup sichert sie vollständig mit; sonst gingen beim Ausdünnen der Backups (Dokument 04, Abschnitt 7) Segmente verloren, und Prüfstufe A könnte die Kette nicht lückenlos fortsetzen. Dokument 04 nimmt den Export als Schritt in den Backup-Ablauf auf.
2. Per E-Mail an eine einstellbare Adresse, wöchentlich als Sammelmail und sofort bei Fehlern. Dieser Weg setzt einen Mailserver voraus; der bleibt nach der Entscheidung des Auftraggebers vom 23.12.2026 freiwillig (Entscheidung 12 in Dokument 07).
3. Optional mit einem Zeitstempel nach RFC 3161, dem Standard für Zeitstempel eines externen Dienstes.

| Prüfstufe | Voraussetzung | Was geprüft wird |
|---|---|---|
| A | Zweites Gerät ohne Datenbank; eigenständiges Prüfskript in einer Datei (Python mit `cryptography` oder nur OpenSSL-Kommandozeile) | Signaturen, Fortsetzung der Kette über alle Segmente und vor allem, dass früher gesehene Prüfpunkte im aktuellen Stand unverändert enthalten sind. Nach `hv restore` oder `hv rollback` gilt das für Prüfpunkte aus der Zeit nach dem zurückgespielten Stand nicht mehr; der Lauf schreibt deshalb das Ereignis „Wiederherstellung“ ins Journal und erzeugt sofort einen Prüfpunkt, der Nummer und Prüfsumme des zurückgespielten Kettenkopfs als eigene signierte Zeile trägt, und das Prüfskript meldet die Abzweigung gesondert als „Wiederherstellung, vom Betreiber zu bestätigen“ |
| B (Vollprüfung) | Datenbank: wöchentlich auf dem Server, im monatlichen Wiederherstellungstest und auf Wunsch auf dem zweiten Gerät mit dem Anwendungsimage. Die Laufzeit ist ungemessen. | Zusätzlich Prüfsummen von Kopf und Nutzlast, Löschregeln, Schema-Fingerabdruck und Dokument-Prüfsummen. Dazu der Abgleich des aktuellen Tabelleninhalts mit dem letzten Journalstand je Zeile, bei Nur-Anfüge-Tabellen mit dem Einfüge-Eintrag, soweit das Journal den Inhalt führt. Nur dieser Abgleich erkennt eine Zeile, die bei abgeschaltetem Trigger geändert wurde. |

Das zweite Gerät führt eine eigene Sammlung gesehener Prüfpunkte und die bei der Einrichtung festgehaltenen öffentlichen Schlüssel. Der Betreiber trägt das Ergebnis der Prüfung als Ereignis ein; nach 35 Tagen ohne Eintrag warnt die Adminfläche. Solange kein externes Ziel eingerichtet ist, das nur Anfügen erlaubt, zeigt sie eine Dauerwarnung. Verworfen wurden die Prüfung nur auf dem Server gegen dort liegende Prüfpunkte und ein öffentliches Transparenzprotokoll (Datenabfluss, Betriebsaufwand).

Der Zeitstempel nach RFC 3161 ist eine abschaltbare Zusatzfunktion mit Voreinstellung „aus“, weil er eine ausgehende Verbindung und bei qualifizierten Diensten Geld kostet. Vorgesehen ist `rfc3161-client` ab 1.0.9, mindestens 1.0.3 wegen der Sicherheitslücke CVE-2025-52556 [12]. Übertragen wird nur die Prüfsumme des Prüfpunkts. Der Zeitstempel liegt als Datei neben dem Prüfpunkt und im Backup; das Prüfpunktformat sieht den Anhang von Anfang an vor. Ein qualifizierter Zeitstempel begründet nach der eIDAS-Verordnung die Vermutung für Zeit und Unversehrtheit [13] und ist der einzige Anker, den auch ein Angreifer mit Root-Rechten nicht rückdatieren kann. Die Umsetzung folgt nach dem Kern.

## Festschreibung von Buchungen

Unveränderbarkeit entsteht über Rechte statt über Zustandslogik. Ein fehlendes Änderungsrecht lässt sich nicht über Sitzungsvariablen umgehen und braucht keinen Zustandsautomaten. Hier ist nur das Muster festgelegt; die Fachtabellen beschreibt [05 Fachbausteine und Dateiformate](05-fachbausteine-und-dateiformate.md).

- Buchung und Buchungszeile sind Nur-Anfüge-Tabellen: Die Laufzeitrolle darf lesen und einfügen. Eine Buchung ist mit dem Buchen festgeschrieben. Davor liegt eine frei bearbeitbare Vorerfassung in einer eigenen Tabelle, die normal im Journal erfasst wird.
- Eine Korrektur ist eine Stornobuchung mit Verweis auf das Original und eine neue Buchung.
- Die Buchungsnummer ist lückenlos je Buchungskreis und Jahr. Der Trigger vergibt sie unter der ohnehin gehaltenen Kettensperre.
- Ein Trigger lehnt Buchungen in abgeschlossene Perioden ab. Abschluss und eine eventuelle Wiederöffnung sind anfügende Ereignisse mit Grund.
- Ausgleich offener Posten, Belegverknüpfung und Löschvermerke sind eigene Nur-Anfüge-Tabellen, keine änderbaren Spalten an der Buchung.
- Die Anwendung erinnert, wenn Vorerfassungen älter als 10 Tage sind oder eine Periode am Ende des Folgemonats noch offen ist. Vorerfassungen bucht sie nie von selbst.
- Versandte Abrechnungen, Mahnungen und erzeugte Verträge werden beim Versand festgeschrieben. Eine Korrektur ist eine neue Version.

Die GoBD nennen Festschreibung, Sperren, Löschmerker und Protokollierung als Mittel der Software und verlangen zeitnahes Buchen [14]. „Bis zum Ablauf des Folgemonats“ ist die verbreitete, aber umstrittene Auslegung aus Sekundärquellen [15]. Verworfen wurden eine Statusspalte „festgeschrieben“ mit Trigger (mehr Logik, Änderungsrecht nötig) und der Schutz über `django-pgtrigger` (abschaltbar).

## Dokumentenarchiv

| Punkt | Festlegung |
|---|---|
| Ablage | Im Dateisystem, der Pfad ergibt sich aus der SHA-256-Prüfsumme des Inhalts. Geschrieben wird über eine temporäre Datei, `fsync` und Verknüpfen ohne Überschreiben; danach ist die Datei nur lesbar. |
| Tabellen | `dokument_inhalt` (Prüfsumme als Schlüssel, Größe, erkannter Typ) und `dokument_version` sind Nur-Anfüge-Tabellen. Das logische Dokument trägt Aufbewahrungsklasse, Fristende und Sperrvermerk. |
| Neue Fassung | Neue Datei und neue Versionszeile. Eine Löschung ist ein eigenes anfügendes Ereignis. |
| Verankerung | Das Einfügen läuft durch den Zeilentrigger, die Prüfsumme jedes Dokuments steht damit in der Kette. Zusätzlich geht eine Wurzel-Prüfsumme über das sortierte Manifest in jeden Prüfpunkt. |
| Abruf | Nur über eine View mit Rechteprüfung und Zugriffsereignis |
| Prüflauf | Rechnet täglich ein Siebtel der Dateien nach. Eine fehlende Datei ist nur mit protokolliertem Löschereignis zulässig. Ein Löschereignis vor dem Fristende des Dokuments meldet der Prüflauf als Fehler, außer das Dokument gehört zu einer vorzeitig löschbaren Klasse (`INTERESSENT`, `STAMM`) und das Ereignis stammt aus einem protokollierten Löschlauf. |
| Formate und Abgrenzung | Eingehende E-Rechnungen unverändert im Original; erzeugte Dokumente als PDF/A mit Verweis auf die Vorlagenversion. Dateiverschlüsselung und Virenscanner gehören nicht zur Anwendung. |

Es gilt derselbe Grundsatz wie beim Journal: vorhanden und Prüfsumme stimmt, oder protokolliert gelöscht. Das Dateisystem allein genügt den GoBD nicht; Kette, Prüflauf und ein Backup-Ziel, das nur Anfügen erlaubt, liefern die zusätzlichen Maßnahmen. Gegen den eigenen Prozess lässt sich eine Datei technisch nicht unveränderbar machen, deshalb Erkennung statt Verhinderung. Verworfen wurden Dokumente als Binärdaten in der Datenbank (bläht Sicherungen auf), ein S3-Dienst mit Objektsperre (zusätzlicher Dienst, Speicherbedarf) und das Dateiattribut „unveränderlich“ (braucht Sonderrechte im Container).

## Aufbewahrungsklassen

| Klasse | Inhalt | Voreinstellung | Stand |
|---|---|---|---|
| `BUCH` | Bücher, Journale, Abschlüsse | 10 Jahre, harte Frist | belegt [16] |
| `BELEG` | Rechnungen, Kontoauszüge, Buchungsbelege | 8 Jahre, harte Frist | belegt [16] |
| `BRIEF` | Geschäftsbriefe | 6 Jahre | belegt [16] |
| `SYSTEM` | Nutzer, Rollen, Rechte, Konfiguration | 10 Jahre | eigener Vorschlag, einstellbar, nicht datenschutzrechtlich bestätigt |
| `VERTRAG`, `STAMM` | Verträge und Stammdaten | 3 Jahre ab Vertragsende (Verjährung); Tabellen mit steuerlichem Bezug tragen die Klasse `BELEG` | eigener Vorschlag, einstellbar, nicht datenschutzrechtlich bestätigt |
| `INTERESSENT` | Daten von Mietinteressenten | 6 Monate nach Absage | Vorschlag aus der Fachrecherche [17], einstellbar, nicht datenschutzrechtlich bestätigt |
| `ZUGRIFF` | Zugriffs- und Sicherheitsereignisse | 12 Monate; in der Oberfläche bis 24 verlängerbar, kürzer (mindestens 6) nur per protokolliertem Befehl | eigener Vorschlag, nicht datenschutzrechtlich bestätigt |
| `DAUERHAFT` | Beschluss-Sammlung der Wohnungseigentümergemeinschaft (Stufe 3) | unbegrenzt | vorgesehen |

Als „vorzeitig löschbar“ sind nur `INTERESSENT` und `STAMM` gekennzeichnet, damit Löschanträge erfüllbar sind; Tabellen mit Stammdaten, die steuerlichen Bezug haben, tragen deshalb die Klasse `BELEG` und nicht `STAMM`; in allen anderen Klassen entfernt die Redaktionsfunktion Inhalte erst nach Ablauf der Mindestfrist. Die Frist beginnt jeweils mit dem Ablauf des Kalenderjahres. Fristen lassen sich in der Oberfläche nur verlängern. Eine Verkürzung unter den mitgelieferten Vorschlag gibt es nur für Klassen ohne harte Frist und nur über einen protokollierten Befehl auf der Kommandozeile mit Grund, nie über die Laufzeitrolle; so kann ein übernommener Anwendungsprozess keine Frist verkürzen. Harte Fristen lassen sich nicht verkürzen. Die Klassen und ihre Kennzeichen werden nach der Entscheidung des Auftraggebers vom 22.12.2026 ohne vorherige Bestätigung durch eine Steuer- oder Datenschutzberatung gebaut; eine solche Bestätigung ist keine Voraussetzung mehr. Die Fristen ohne harte Frist (`SYSTEM`, `VERTRAG`, `STAMM`, `INTERESSENT`, `ZUGRIFF`) sind Vorschläge, nach dieser Regel einstellbar und in der Oberfläche als „nicht datenschutzrechtlich bestätigt“ gekennzeichnet; der Betreiber bestätigt sie bei der Einrichtung in der Checkliste der Betreiberpflichten. Die steuerlichen Fristen für Bücher (10 Jahre), Belege (8 Jahre) und Geschäftsbriefe (6 Jahre) bleiben wie recherchiert; die Klasse `BRIEF` bleibt unverändert und zählt nicht zu den einstellbaren Vorschlägen. Fachlich geprüft sind die Vorschläge damit nicht; die Klasse einer Tabelle lässt sich später per Migration ändern. Der Löschlauf arbeitet so:

1. Monatlich entsteht ein Löschvorschlag nach Regeln: Frist abgelaufen, kein Sperrvermerk, keine offenen Posten.
2. Ein Administrator bestätigt den Vorschlag mit erneuter Anmeldung. Automatisches Löschen ohne Bestätigung gibt es nicht.
3. Der protokollierte Lauf löscht oder anonymisiert Fachzeilen, entfernt Dateien und entfernt die Journal-Inhalte der betroffenen Objekte, einschließlich des Löscheintrags selbst.
4. Das Ergebnis steht als Journaleintrag und als Löschprotokoll bereit.

Nutzerkonten werden deaktiviert und nicht gelöscht, solange Journal-Köpfe auf sie verweisen. Nach dem Zurückspielen eines älteren Backups wird der regelbasierte Vorschlag erneut erzeugt und nach Bestätigung durch einen Administrator ausgeführt, weil das Backup bereits gelöschte Daten wieder enthält.

## Adminfläche

Die Historie erscheint als schreibgeschützte Ansichten in `django.contrib.admin`, der mitgelieferten Verwaltungsoberfläche von Django. Sie zeigt Kopf, Nutzlast, Prüfpunkte, Prüfläufe und Löschläufe. Anlegen, Ändern, Löschen und Massenaktionen außer dem Export gibt es nicht; die Ansicht könnte auch nichts ändern, weil die Laufzeitrolle es in der Datenbank nicht darf.

| Bereich | Festlegung |
|---|---|
| Liste und Detail | Zeit, Nutzer, Quelle, Objektart, Objekt, Aktion, geänderte Felder; Gruppierung nach Vorgang, also nach einer Anfrage. Im Detail Feldvergleich alt und neu; entfernte Inhalte mit dem Vermerk „Inhalt am ... gelöscht, Löschlauf Nr. ...“. |
| Einstiege | Reiter „Verlauf“ an jedem Datensatz und „Alle Änderungen dieses Nutzers“ am Nutzer |
| Filter | Nutzer, Zeitraum, Objektart, Objektkennung (exakt), Aktion, Quelle, Feldname, Vorgang, Kette |
| Technik | Blättern über die laufende Nummer statt über Seitenzahlen, keine Gesamtzählung, keine Volltextsuche in Nutzlasten |
| Export | Gefilterter Bereich als CSV oder JSON-Zeilen samt Kettengliedern, nächstem Prüfpunkt und öffentlichen Schlüsseln (Prüfpaket); nur nach erneuter Anmeldung |
| Statusleiste | Letzter Prüfpunkt, letzte Vollprüfung, letzte Prüfung vom zweiten Gerät, externes Ziel, Schaltfläche „Kette prüfen“ (startet eine Hintergrundaufgabe) |
| Warnschwellen | Prüfpunkt älter als 26 Stunden, Vollprüfung älter als 8 Tage, 35 Tage ohne Prüfung vom zweiten Gerät |
| Schutz | Recht „Historie einsehen“ und getrenntes Recht „Inhalte einsehen“; Zwei-Faktor-Anmeldung ist Pflicht; jeder Aufruf mit Filter erzeugt ein Zugriffsereignis. Verschlüsselte Felder werden nur mit eigenem Recht entschlüsselt angezeigt, Passwort-Hashes nie. |

Die Einsicht in die Historie ist selbst ein Zugriff auf Personendaten und wird deshalb eingeschränkt und protokolliert. Der Auftraggeber hat dem am 23.12.2026 zugestimmt (Entscheidung 10 in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md)): Die Historie sehen nur Inhaber der beiden Rechte, und jede Einsicht wird protokolliert. Nach [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md) gehört „Historie einsehen“ zur Rolle Administrator und „Inhalte einsehen“ zur Rolle Verwalter; alte und neue Werte sieht also nur, wer beide Rollen hat. Verworfen wurden Djangos eingebautes `LogEntry` als Historie (erfasst nur Aktionen in der Adminfläche), eine eigene Oberfläche außerhalb der Adminfläche in Stufe 1 und eine Rückgängig-Funktion aus der Historie.

## Pflichttests

Nur Tests auf Datenbankebene belegen die Zusagen. Sie laufen gegen ein echtes PostgreSQL mit Eigentümer- und Laufzeitrolle. Die Tests 1 und 2 laufen zusätzlich als Selbsttest bei jedem Start und täglich.

| Nr. | Test | Erwartung |
|---|---|---|
| 1 | Vollständigkeit | Jede Tabelle hat beide Trigger im Modus `ENABLE ALWAYS` oder steht auf der Ausnahmeliste. Die Liste in der Datenbank ist gleich der Konstante im Code. |
| 2 | Rechtematrix | Die Laufzeitrolle hat kein `TRUNCATE`, `REFERENCES`, `TRIGGER`, kein Ändern und Löschen auf Nur-Anfüge-Tabellen, kein Schreibrecht auf den Kern und keinen Besitz. |
| 3 | Erfassung | `save`, `update()`, `bulk_create`, `bulk_update`, `delete()`, direktes SQL und `COPY` erzeugen je Zeile einen Eintrag mit Akteur. |
| 4 | Verbotene Wege als Laufzeitrolle | Schreiben ohne Kontext, Ändern und Löschen am Journal, `TRUNCATE`, Schemaänderung, Verkürzen einer Aufbewahrungsfrist und Löschen vor Fristende außerhalb der vorzeitig löschbaren Klassen schlagen fehl; in `INTERESSENT` und `STAMM` gelingt es nur innerhalb eines eröffneten Löschlaufs. |
| 5 | Kettenprüfung | Sie erkennt geänderte Nutzlast, gelöschtes Kettenglied, vorzeitig entfernte Nutzlast und abgeschalteten Trigger. Die Vollprüfung erkennt außerdem eine Buchungszeile, die bei abgeschaltetem Trigger geändert wurde, auch wenn der Trigger danach wieder läuft. |
| 6 | Unabhängiger Prüfer | Der Prüfer in Python kommt auf dieselben Prüfsummen wie die Datenbank. |
| 7 | Statische Prüfung | Kein sitzungsweites Setzen von Parametern, keine Funktion mit `SECURITY DEFINER` ohne festen Suchpfad, kein Feld mit geheimnistypischem Namen ohne Maskierung. |

Vor Baubeginn stehen neun Vorab-Tests an Wegwerfprojekten. Sie sind Programmierung und beginnen erst, wenn der Auftraggeber die Programmierung ausdrücklich freigibt. Ihre Einordnung steht in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md).

| Vorab-Test | Frage | Fertig, wenn |
|---|---|---|
| Kern-Prototyp auf PostgreSQL 18 | Erfasst der Trigger mit zwei Rollen jede Änderung, und hält die Rechtetrennung? | Alle erlaubten Wege erzeugen je Zeile einen Eintrag mit Akteur. Alle verbotenen Wege scheitern mit Rechte- oder Kontextfehler. |
| Kontext und Transaktionsgrenzen in Django 6.1 | Trägt die äußere Transaktion mit `ATOMIC_REQUESTS` bei Anmeldung, Ausnahme, abgelehntem Zugriff, Datei-Download, Pool, Hintergrunddienst und Management-Befehl? | Kein Eintrag ohne Akteur, vollständiges Zurückrollen bei Ausnahme, kein Kontext wandert über den Pool. Die Liste der nötigen Ausnahmen steht. |
| Durchsatz und Sperrverhalten | Wie stark bremst die Kettensperre auf einem Gerät am geplanten Minimum bei 4 bis 8 gleichzeitigen Schreibern und 10.000 Zeilen im Massenlauf? | Messwerte liegen vor, eine Einzeländerung bleibt unter dem Zielwert (Vorschlag: 5 Millisekunden Zusatz), keine Verklemmung in 30 Minuten Mischlast. Andernfalls fällt die Entscheidung für das Versiegeln beim Abschluss. |
| Darstellung und unabhängiger Prüfer | Kommt ein Python-Prüfer ohne Datenbank bitgenau auf dieselben Prüfsummen? | Null Abweichungen bei 100.000 Zufallseinträgen, vor und nach Sicherung und Wiederherstellung nach PostgreSQL 19. |
| ML-DSA in Python | Liefern die PyPI-Pakete von `cryptography` 51.0.0 ML-DSA-65 auf amd64 und arm64? | Die Bibliothek funktioniert auf beiden Architekturen und ist mit OpenSSL gegengeprüft, oder der Rückfall über die Kommandozeile ist festgelegt. |
| Backup, Wiederherstellung und Testlauf | Überstehen Rechte, Trigger, Event-Trigger und Kette `pg_dump` und `pg_restore`, und läuft Djangos Testlauf mit dem Kern? | Die wiederhergestellte Datenbank besteht Selbsttest und Vollprüfung ohne Handarbeit. Die Schrittliste steht, und die Testsuite läuft fehlerfrei. |
| Löschlauf von Anfang bis Ende | Funktioniert Löschen ohne Kettenbruch, und erkennt die Prüfung vorzeitiges Löschen? | Der reguläre Lauf prüft fehlerfrei. Ein Löschversuch vor Fristende und ein direktes Entfernen als Superuser werden gemeldet. |
| Prüfung vom zweiten Gerät | Kann ein wenig versierter Betreiber die Prüfung auf einem gewöhnlichen Windows- oder Mac-Rechner ausführen? | Eine Testperson kommt mit der Anleitung in unter 15 Minuten zum richtigen Ergebnis. Eine eingespielte Manipulation wird erkannt. |
| Adminansicht unter Last | Bleibt die Historie mit 2 bis 5 Millionen Einträgen bedienbar? | Listenaufruf unter 500 Millisekunden auf der Zielhardware. Der Export von 100.000 Zeilen läuft als Hintergrundaufgabe ohne Speicherspitze. |

## Ehrliche Grenzen und Produktaussage

In `Features.md`, Dokumentation und Oberfläche wird für die Vorgaben „Änderungshistorie aller Änderungen je Nutzer“ und „Revisionssichere Speicherung“ zugesagt: „manipulationserkennende, nur anfügbare Historie; unterstützt GoBD-konformen Betrieb“. Nicht zugesagt wird „GoBD-zertifiziert“, „unveränderbar“ oder „fälschungssicher“. Der Auftraggeber hat dieser Zusage am 22.12.2026 zugestimmt (Entscheidung 2 in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md)), einschließlich der Protokollierung von Lesezugriffen nur nach Kategorie. Eine amtliche GoBD-Zertifizierung gibt es nicht, und Testate Dritter binden die Finanzverwaltung nicht [18]. Die Datenbank ist keine Vertrauensgrenze gegenüber dem Betreiber. Der Schutz wirkt gegen Programmfehler, eingeschleuste SQL-Befehle und einen übernommenen Anwendungscontainer, nicht gegen Root oder Superuser.

1. Superuser und Root können Trigger abschalten und die Kette neu versiegeln. Erkennung gibt es nur über ausgelagerte Prüfpunkte; das Fenster ist der Abstand zwischen zwei Auslagerungen. Ändern sie bei abgeschaltetem Trigger nur eine Fachzeile, bleibt die Kette gültig; das erkennt erst der Abgleich von Tabelleninhalt und Journal in der Vollprüfung.
2. Die Datenbank kann den handelnden Nutzer nicht selbst feststellen. Ein übernommener Anwendungsprozess kann einen falschen Akteur setzen, aber keine Einträge ändern oder löschen, außer über einen protokollierten Löschlauf in den vorzeitig löschbaren Klassen. Datenbankrolle, Anwendungsname und Sitzungs-Hash erlauben einen Abgleich mit dem Zugriffsprotokoll.
3. Die Eigentümerrolle kann Trigger an Fachtabellen entfernen. Das wird protokolliert und über den Schema-Fingerabdruck erkannt, nicht verhindert. Weil ihr auch die Kerntabellen und Kernfunktionen gehören, kann sie zudem deren Schutztrigger abschalten, Einträge ändern und die Kette neu berechnen, einschließlich des Eintrags über die eigene Schemaänderung. Wer das Geheimnis von `hv_owner` kennt, steht für die Historie einem Superuser gleich; auch das fällt nur über ausgelagerte Prüfpunkte auf.
4. Lesezugriffe sind nur nach Kategorie protokolliert.
5. Backups enthalten gelöschte Daten bis zum Ablauf ihrer eigenen Haltefrist.
6. Die Uhr des Servers ist ohne externen Zeitstempel nicht vertrauenswürdig.

Die Zusage hängt an Pflichten des Betreibers, die [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md) ausführt:

- Ein externes Backup-Ziel einrichten, das nur Anfügen erlaubt, und mindestens einen Weg wählen, auf dem Prüfpunkte den Server verlassen.
- Mindestens monatlich vom zweiten Gerät prüfen, das Ergebnis eintragen und ältere Prüfpunkte dort aufbewahren.
- Das Einrichtungsprotokoll mit den öffentlichen Signaturschlüsseln getrennt vom Server aufbewahren und die Signaturschlüssel sichern. Ohne sie lassen sich neue Prüfpunkte nicht an die alten anschließen.
- Root- und Superuser-Zugang auf wenige Personen beschränken, Datenträger verschlüsseln, Updates einspielen und die Uhr des Servers synchron halten.
- Die Verfahrensdokumentation ausfüllen, die Fristen der Klassen bei der Einrichtung in der Checkliste der Betreiberpflichten selbst bestätigen, Löschvorschläge monatlich prüfen, Buchungen zeitnah festschreiben und Perioden abschließen. Die Fristen ohne harte Frist sind Vorschläge ohne datenschutzrechtliche Bestätigung; ob der Betreiber dafür eigene Beratung hinzuzieht, entscheidet er selbst.
- Nach Wiederherstellung oder Datenbank-Upgrade die automatische Vollprüfung abwarten und bei Fehlern nicht weiterarbeiten.
- Beschäftigte über die Protokollierung informieren und die Historie nur zweckgebunden einsehen.
- Selbst bewerten, was datenschutzrechtlich offen ist: ob eine verbleibende Prüfsumme ohne Salz als Löschung gilt, ob Prüfsummen außerhalb des Servers als personenbezogen gelten und ob die Historie je Nutzer eine Beschäftigtenkontrolle ist. Das Projekt hat dazu keine Beratung eingeholt. Die offene Frage zur vollen IP-Adresse in der Sitzungsliste steht in [03 Anmeldung, Rechte und Kryptografie](03-anmeldung-rechte-kryptografie.md), die zu 13 Monaten Backup-Aufbewahrung in [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md); die vollständige Liste der Betreiberpflichten steht in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md).

## Risiken und offene Fragen

| Risiko | Gegenmaßnahme |
|---|---|
| Die Kettensperre lässt Schreibtransaktionen nacheinander laufen. Eine hängende Anfrage blockiert alle anderen Schreiber. | Frühes Sperren, Massenläufe in kleinen Blöcken, Zeitlimits. Rückfall ist das Versiegeln beim Abschluss. |
| Ein Fehler im Trigger blockiert jeden Schreibvorgang oder erzeugt eine falsche Kette. | Kleiner Kern, Tests mit beiden Rollen, unabhängiger Prüfer als Gegenprobe. Änderungen am Kern nur über Migrationen mit Prüfpunkt davor und danach. |
| Der Abbruch ohne Kontext trifft fremde Pakete wie `django-allauth` oder `django-tasks-db`. | Im Vorab-Test alle Schreibwege der Pakete durchlaufen. Begründete Ausnahmeliste für reine Betriebstabellen. |
| Der Betreiber richtet kein externes Ziel ein oder prüft nie vom zweiten Gerät. Dann ist die Kette gegen Root wertlos. | Dauerwarnung, wöchentliche Prüfpunkt-Mail als niedrigste Hürde (nur mit eingerichtetem Mailserver), Warnung nach 35 Tagen, klarer Hinweis bei der Einrichtung. |
| Die Signaturschlüssel liegen auf demselben Server wie die Daten. | Nur in `worker` eingehängt. Der Schutz entsteht durch ausgelagerte Prüfpunkte, nicht durch den Schlüssel. |
| Journal und Ketten wachsen dauerhaft. | Nur geänderte Spalten, Lesezugriffe nur nach Kategorie, Größenanzeige in der Adminfläche. Das Kürzen der Zugriffskette bis zu einem signierten Prüfpunkt bleibt eine spätere Option. |
| Die Historie je Nutzer ermöglicht Verhaltens- und Leistungskontrolle von Beschäftigten. | Getrennte Rechte, protokollierte Einsicht, Zweckbindung in der Verfahrensdokumentation. Der Hinweis auf Mitbestimmung bei Betriebsrat ist unbelegt. Ob die Historie datenschutzrechtlich als Beschäftigtenkontrolle zu werten ist, bleibt ohne Datenschutzberatung offen und steht als Hinweis bei den Pflichten des Betreibers. |
| Die Fristen ohne harte Frist sind nicht datenschutzrechtlich bestätigt, und ungeklärt ist, ob eine verbleibende Prüfsumme ohne Salz als Löschung gilt und ob Prüfsummen außerhalb des Servers als personenbezogen gelten. Nach der Entscheidung des Auftraggebers vom 22.12.2026 wird dazu vorerst keine Beratung beauftragt. | Die Fristen sind in der Oberfläche gekennzeichnete Vorschläge, die sich dort nur verlängern lassen, die der Betreiber in der Checkliste der Betreiberpflichten bestätigt. Gelöscht wird nur nach Bestätigung durch einen Administrator. Die Klasse einer Tabelle lässt sich per Migration ändern. Die offenen Rechtsfragen stehen als Hinweis bei den Pflichten des Betreibers; erledigt sind sie damit nicht. |
| Ein Schlüsselwechsel der Feldverschlüsselung macht alte Journalwerte unlesbar. | Alte Schlüssel bleiben bis zum Ende der längsten Aufbewahrungsfrist hinterlegt. Die Schlüsselkennung steht im Chiffretext. |

Dieser Planteil richtet neun Fragen an den Auftraggeber. Die Fragen 1 und 9 sind am 22.12.2026 entschieden (Entscheidung 2 in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md)), Frage 6 am 23.12.2026 (Entscheidung 10 dort). Die Fragen 2 bis 5, 7 und 8 sind offen; sie gehören dort zu den Entscheidungen 14 (Fragen 2, 7 und 8), 15 (Fragen 3 und 4) und 16 (Frage 5), und dort steht auch, vor welchem Meilenstein sie fällig sind:

1. Reicht die Protokollierung von Lesezugriffen nach Kategorie, oder soll jeder Lesezugriff erfasst werden? Entschieden am 22.12.2026: Lesezugriffe werden nur nach Kategorie protokolliert.
2. Wie lange bleiben Zugriffsprotokoll (Vorschlag: 12 Monate) und die Angabe „wer hat wann was geändert“ erhalten, nachdem die Inhalte gelöscht sind?
3. Gibt es beim typischen Betreiber ein zweites Gerät, und soll die wöchentliche Prüfpunkt-Mail an eine dritte Stelle, etwa die Steuerberatung des Betreibers, der Standardweg sein?
4. Sind qualifizierte Zeitstempel gewünscht, oder genügt die Option für später?
5. Ist „mit dem Buchen sofort festgeschrieben, Korrektur nur per Storno, davor freie Vorerfassung“ für private Vermieter annehmbar, und darf eine abgeschlossene Periode mit Begründung wieder geöffnet werden?
6. Wer darf die Historie sehen, und dürfen Sachbearbeiter den Verlauf ihrer eigenen Datensätze mit Inhalten sehen? Entschieden am 23.12.2026: Der Auftraggeber hat dem Vorschlag zugestimmt. Es gibt vier feste Rollen (Administrator, Verwalter, Buchhaltung, Lesend), und der Administrator hat von sich aus keine Fachrechte. Die Historie sehen nur Inhaber der getrennten Rechte „Historie einsehen“ und „Inhalte einsehen“; das gilt auch für den Verlauf eigener Datensätze. Jede Einsicht wird protokolliert. Die Zuordnung steht in Dokument 03: „Historie einsehen“ gehört zur Rolle Administrator, „Inhalte einsehen“ zur Rolle Verwalter; alte und neue Werte sieht also nur, wer beide Rollen hat.
7. Soll der Löschlauf eine zweite Person zur Freigabe verlangen, was bei Einzelnutzern nicht möglich ist?
8. Sollen Eingriffe über die Kommandozeile möglich sein (protokolliert, mit Grund) oder ganz gesperrt werden? Unabhängig davon festgelegt ist der protokollierte Befehl zur Verkürzung einer Frist aus dem Abschnitt „Aufbewahrungsklassen“.
9. Ist „Erkennung statt Verhinderung gegenüber Root, und nur mit ausgelagerten Prüfpunkten“ als Erfüllung von „revisionssicher“ angenommen, und ist der Mehraufwand für den Kern akzeptiert? Entschieden am 22.12.2026: Der Auftraggeber hat der Produktaussage mit ihren benannten Grenzen zugestimmt. Zum Mehraufwand für den Kern sagt die Entscheidung nichts Gesondertes; die Schätzung steht unter „Das Wichtigste“.

## Grenzen und nicht Geprüftes

- Es wurde nichts gebaut, ausgeführt oder gemessen. Alle Aussagen zu Durchsatz, Speicher und Zeilenzahlen sind Schätzungen.
- Unbelegt ist, ob die PyPI-Pakete von `cryptography` 51.0.0 ML-DSA bereitstellen und ob 51.0.0 auf PyPI veröffentlicht ist. Gefunden wurde nur der Changelog-Eintrag vom 01.12.2026.
- Unbelegt ist, ob PostgreSQL 18 oder 19 Event-Trigger ohne Superuser erlauben. Belegt ist die Superuser-Pflicht nur für die Dokumentation zu Version 17.
- Eigenes Wissen ohne Beleg und deshalb Teil der Vorab-Tests: Ausnahmen der View erreichen die Middleware nicht; das Ausführungsrecht einer Triggerfunktion wird beim Anlegen des Triggers geprüft; `pg_restore` stellt Event-Trigger zuletzt her; Djangos `flush` lässt nicht verwaltete Modelle aus; in `READ COMMITTED` sieht jede Anweisung einen neuen Stand.
- Nicht geprüft sind die Freigabe von Django für PostgreSQL 19, die Debian-Basis und OpenSSL-Version des Images `python:3.14-slim` sowie die aktuelle Version von `django-tasks-db` (0.12.0 oder 0.13.0) und der Name seines Worker-Befehls.
- Die Vorab-Tests sind für Django 6.1 formuliert. Weil Version 1.0 auf Django 6.2 LTS erscheint, müssen die Pflichttests dort erneut bestehen.
- Der Wortlaut der GoBD-Randziffern und des PostgreSQL-Abschnitts zu `SECURITY DEFINER` wurde nur über Sekundärquellen erfasst.
- Rechtlich offen und nur mit fachlicher Beratung zu klären: ob eine Prüfsumme ohne Salz als Löschung gilt, welche Fristen für Verträge, Stammdaten und Nutzeraktivität gelten, ob die GoBD für private Vermieter greifen, ob die Historie je Nutzer eine Beschäftigtenkontrolle ist, Fragen der Mitbestimmung sowie Auswahl und Preise von Zeitstempeldiensten. Nach der Entscheidung des Auftraggebers vom 22.12.2026 wird vorerst keine Kanzlei, Steuerberatung oder Datenschutzberatung beauftragt; diese Punkte bleiben deshalb ungeprüft und stehen als Risiko und als Hinweis an den Betreiber im Plan, nicht als erledigt.
- Festgelegt ist, wie sich Fristen einstellen lassen (Abschnitt „Aufbewahrungsklassen“): in der Oberfläche nur verlängern; verkürzen unter den mitgelieferten Vorschlag nur für Klassen ohne harte Frist und nur über einen protokollierten Befehl auf der Kommandozeile mit Grund, nie über die Laufzeitrolle. Die Redaktionsfunktion prüft die Frist weiter selbst, und die Laufzeitrolle kann den Wert, gegen den sie prüft, erhöhen, aber nie senken; ein übernommener Anwendungsprozess kann deshalb keine Frist verkürzen. Die Grenze der vorzeitig löschbaren Klassen aus dem Abschnitt „Löschung nach DSGVO“ bleibt davon unberührt. Die eingestellte Frist steht in der Klassentabelle des Schemas `protokoll`. Verlängert wird sie über eine Kernfunktion, die nur größere Werte annimmt; verkürzt wird sie nur über einen `hv`-Befehl, der wie eine Migration als Einmal-Lauf mit der Eigentümerrolle arbeitet und den Grund als Journalereignis festhält.
- Nur als Schnittstelle berührt sind Backup-Transport, Schlüsselpaket, Feldverschlüsselung, Sitzungen und das Fachmodell der Buchhaltung; sie stehen in den Dokumenten 03, 04 und 05.

## Quellen

1. [django-auditlog: Installation][1]
2. [django-pghistory 3.9.2: Release Notes][2]
3. [django-pgtrigger 4.17.0: runtime.py (Debian-Quellen)][3]
4. [PostgreSQL 18: CREATE TRIGGER][4]
5. [PostgreSQL 17: CREATE EVENT TRIGGER][5]
6. [Django: Database transactions][6]
7. [pgsql: Transaction-local custom settings set to '' after transaction ends][7]
8. [Django 6.1: Databases (Pool, PostgreSQL-Versionen)][8]
9. [Cybertec: Abusing SECURITY DEFINER functions][9]
10. [pyca/cryptography: CHANGELOG am Tag 51.0.0][10]
11. [OpenSSL 3.5: EVP_PKEY-ML-DSA][11]
12. [rfc3161-client auf PyPI][12]
13. [eIDAS Art. 41: Zeitstempel][13]
14. [Haufe: GoBD, Unveränderbarkeit und Protokollierung][14]
15. [IWW: GoBD, Argumente gegen die Auffassung der Finanzverwaltung][15]
16. [IHK Freiburg: Aufbewahrung von Geschäftsunterlagen][16]
17. [Datenschutzzentrum Schleswig-Holstein, Sommerakademie 2023: Datenschutz im Mietverhältnis][17]
18. [Übersicht GoBD-konforme Software, keine Zertifizierung][18]

[1]: https://django-auditlog.readthedocs.io/en/latest/installation.html
[2]: https://django-pghistory.readthedocs.io/en/3.9.2/release_notes/
[3]: https://sources.debian.org/src/python-django-pgtrigger/4.17.0-1/pgtrigger/runtime.py
[4]: https://postgresql.org/docs/18/sql-createtrigger.html
[5]: https://www.postgresql.org/docs/17/sql-createeventtrigger.html
[6]: https://docs.djangoproject.com/en/dev/topics/db/transactions/?from=olddocs
[7]: https://www.postgresql.org/message-id/CA%2BQ86ij0KDCB0G45G509-8q0DNR611gcKG-sSM83GA1EBL7boA%40mail.gmail.com
[8]: https://docs.djangoproject.com/en/6.1/ref/databases/
[9]: https://cybertec-postgresql.com/en/?p=8278
[10]: https://raw.githubusercontent.com/pyca/cryptography/51.0.0/CHANGELOG.rst
[11]: https://docs.openssl.org/3.5/man7/EVP_PKEY-ML-DSA
[12]: https://pypi.org/project/rfc3161-client
[13]: https://gesetze.legal/eu/vo_eu_2014_910/41
[14]: https://www.haufe.de/id/norm/grundsaetze-zur-ordnungsmaessigen-fuehrung-und-aufbewahrung-8-unveraenderbarkeit-protokollierung-von-aenderungen-HI16886309_p8.html
[15]: https://www.iww.de/bbp/unternehmensberatung/buchfuehrung-abwehrberatung-gobd-argumente-gegen-die-auffassung-der-finanzverwaltung-f91894?save
[16]: https://www.ihk.de/freiburg/unternehmen-beraten/recht-steuern/steuerrecht/aufbewahrung-von-geschaeftsunterlagen-6784604
[17]: https://www.datenschutzzentrum.de/uploads/sommerakademie/2023/SAK2023_IB03_Datenschutz_im_Mietverhaeltnis_Dierks_web.pdf
[18]: https://www.spendesk.com/de/blog/gobd-konforme-software/
