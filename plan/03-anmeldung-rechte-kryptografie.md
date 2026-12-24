# Anmeldung, Rechte und Kryptografie

Teil des Umsetzungsplans, Übersicht in [Plan.md](../Plan.md). Stand: 23.12.2026. Es ist noch nichts umgesetzt.

## Das Wichtigste

- Einen genormten Post-Quanten-Passwort-Hash gibt es nicht. Verwendet wird das Verfahren Argon2id mit 64 MiB Speicher, 3 Durchläufen, Parallelität 1 und 256 Bit Ausgabe, dazu ein Zufallswert je Passwort (Salt) und ein geheimer Zusatzschlüssel außerhalb der Datenbank (Pepper). Diese Umsetzung der Vorgabe „Post-Quantum-Hashes“ ist am 22.12.2026 vom Auftraggeber zugestimmt.
- Echte Post-Quanten-Verfahren kommen dort zum Einsatz, wo ein Quantenrechner tatsächlich etwas brechen würde: im Schlüsselaustausch der Transportverschlüsselung. Der mitgelieferte Webserver Caddy 2.11.x handelt das hybride Verfahren X25519MLKEM768 standardmäßig aus, und die Adminfläche soll das täglich prüfen.
- Anmeldung, zweiter Faktor und Passkeys kommen aus einer einzigen Bibliothek, `django-allauth`. Ein zweiter Faktor ist für alle internen Nutzer Pflicht, auch beim Zugang zur Adminfläche.
- Drei Lücken der Standardwerkzeuge werden gezielt geschlossen: Sitzungsschlüssel liegen nur als Hash in der Datenbank, die Geheimnisse des zweiten Faktors werden verschlüsselt gespeichert, und die IBAN wird verschlüsselt und bleibt über einen Suchwert auffindbar.
- Vier feste Rollen mit Rollenzuweisung und optionalem Objektbezug gelten ab dem ersten Meilenstein. Mandantenspalte und Datenbankkontext sind ebenfalls von Anfang an vorhanden; ob die Zeilenregeln der Datenbank (Row-Level-Security) sofort eingeschaltet werden, entscheidet ein Vorab-Test.
- Alle Schlüssel liegen als einzelne Dateien außerhalb der Datenbank, und jeder Dienst sieht nur die, die er braucht. Der Befehl `hv init` erzeugt sie auf der Kommandozeile zusammen mit einem verschlüsselten Schlüsselpaket und einem Notfallblatt; ohne diese Sicherung sind nach einem Serververlust verschlüsselte Felder, zweite Faktoren und Backups verloren.
- Regelfall ist der Betrieb im Internet mit öffentlicher Domain und automatischem Zertifikat (TLS-Variante A); das hat der Auftraggeber am 23.12.2026 entschieden. Die Anmeldeseite ist damit für jeden erreichbar. Anmelderegeln, Sitzungsgrenzen, Rollen, die Auswahl der verschlüsselten Felder und das Notfallblatt als Pflichtschritt sind am selben Tag zugestimmt.
- Nichts in diesem Dokument ist gemessen oder getestet. Vor Baubeginn stehen neun der zehn Vorab-Tests an; S6 entfällt vor M1. Von den dreizehn Fragen an den Auftraggeber ist keine mehr offen; ohne Beratung offen bleibt die datenschutzrechtliche Seite der vollen IP-Adresse in der Sitzungsliste.

## Die Vorgabe „Post-Quantum-Hashes“

Die Vorgabe verlangt, Passwörter mit „Post-Quantum-Hashes“ und eigenem Salt je Nutzer zu speichern. Wörtlich lässt sie sich nicht erfüllen. Dieser Abschnitt erklärt den Grund, die am 22.12.2026 vom Auftraggeber zugestimmte Umsetzung und die Stellen, an denen die App echte Post-Quanten-Verfahren einsetzt.

**Warum es keinen genormten Post-Quanten-Passwort-Hash gibt.** Ein ausreichend großer Quantenrechner würde die heute üblichen Verfahren mit öffentlichem und privatem Schlüssel brechen, also den Schlüsselaustausch beim Verbindungsaufbau und digitale Signaturen. Genau dafür hat die US-Normungsbehörde NIST die Post-Quanten-Normen FIPS 203, 204 und 205 veröffentlicht; sie ersetzen Schlüsselaustausch und Signaturen [1]. Ein Passwort-Hash ist ein anderes Werkzeug: eine Einwegfunktion, die aus dem Passwort einen nicht umkehrbaren Prüfwert berechnet und keinen privaten Schlüssel hat, den ein Quantenrechner ausrechnen könnte. Deshalb enthält keine dieser Normen einen Passwort-Hash, und „Post-Quantum-Hash“ ist kein Normbegriff.

**Was ein Quantenrechner gegen einen Passwort-Hash ausrichten könnte.** Er könnte das Durchprobieren von Passwörtern höchstens quadratisch beschleunigen und müsste dafür das gesamte Hash-Verfahren samt 64 MiB Arbeitsspeicher im Quantenrechner selbst ausführen [2]. Bei 256 Bit Ausgabe bleiben auch dann rund 128 Bit Sicherheit. Der Schwachpunkt ist das Passwort selbst: Ein kurzes oder häufig benutztes Passwort wird erraten, mit oder ohne Quantenrechner. Dagegen wirken Mindestlänge, Sperrliste, Pepper und der verpflichtende zweite Faktor.

**Was stattdessen gilt.** Die Vorgabe wird als „quantenresistente Passwortspeicherung nach Stand der Technik (Argon2id, 256 Bit Ausgabe, eigener Salt je Passwort, Pepper)“ umgesetzt und in der Sicherheitsdokumentation so benannt; `Features.md` vermerkt das Verfahren an der Funktion. Argon2id ist das in RFC 9106 beschriebene speicherharte Verfahren: Jeder Rateversuch kostet den Angreifer Rechenzeit und Arbeitsspeicher [3]. Mit „Post-Quantum-Hash“ zu werben wäre ein falsches Versprechen, und eine exotische Eigenkonstruktion wäre schlechter geprüft als das Standardverfahren. Die Gegenprüfung der Entwürfe hat diese Einordnung als fachlich richtig bestätigt.

**Wo echte Post-Quanten-Verfahren eingesetzt werden.** Die Tabelle ordnet alle kryptografischen Stellen der App ein.

| Einsatzort | Verfahren | Einordnung |
|---|---|---|
| Verbindung zwischen Browser und Server | hybrider Schlüsselaustausch X25519MLKEM768 in TLS 1.3 | Echtes Post-Quanten-Verfahren: das klassische X25519 kombiniert mit ML-KEM-768 aus FIPS 203 [4]. Es schützt mitgeschnittene Verbindungen vor späterer Entschlüsselung. |
| Passwörter | Argon2id, 256 Bit Ausgabe, Salt, Pepper | Ein Post-Quanten-Verfahren ist weder genormt noch nötig. |
| Verschlüsselte Datenbankfelder, Suchwerte, Pepper | AES-256-GCM und HMAC-SHA-256 | Symmetrisch mit 256 Bit; auch gegen Quantenrechner bleiben rund 128 Bit [5]. |
| Schlüsselpaket | `age` mit Passphrase | Rein symmetrisch und damit ohne Post-Quanten-Lücke [6]. |
| Passkeys und TLS-Zertifikate | klassische Signaturen | Bei der Anmeldung kann nichts mitgeschnitten und später entschlüsselt werden, deshalb ist das unkritisch. Post-Quanten-Zertifikate gibt es im Web noch nicht. Die Dokumentation nennt beides offen. |

**Entscheidung des Auftraggebers.** Diese Umsetzung ist am 22.12.2026 vom Auftraggeber zugestimmt (Entscheidung 1 in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md)): Argon2id mit 64 MiB Speicher, 3 Durchläufen, Parallelität 1 und 256 Bit Ausgabe, Salt je Passwort und Pepper außerhalb der Datenbank. Festgelegt ist damit das Verfahren; gebaut und gemessen ist nichts, und in `Features.md` bleibt die Funktion als noch nicht begonnen markiert.

## Versionen und Bibliotheken

| Baustein | Festlegung | Hinweis |
|---|---|---|
| Django | Entwicklung auf 6.1.x, Version 1.0 auf 6.2 LTS (erwartet April 2027) | Sicherheitsupdates gibt es für 6.1 bis Dezember 2027, für 6.2 LTS bis April 2030 [7][8]. Aktuell ist 6.1.4 vom 02.12.2026; ältere 6.1-Stände sind wegen einer SQL-Injection hoher Schwere ausgeschlossen [9]. |
| Python | 3.14 als Basis, 3.15 nur in der automatischen Prüfung | Django 6.2 unterstützt Python 3.12 bis 3.15 [8]. |
| PostgreSQL | 18 festgeschrieben, 19 wird mitgetestet | Django 6.2 verlangt mindestens PostgreSQL 16 [8]. |
| Datenbanktreiber | `psycopg` 3 (Stand 3.3.10) mit dem Extra `pool`, im Image gegen die libpq des Systems gebaut statt als `psycopg-binary` (Dokument 04) | Kein `psycopg2`; die Django-Dokumentation führt es als Abkündigungskandidaten. |
| Anmeldung, zweiter Faktor | `django-allauth` 65.23.3 mit Extra `mfa` | Zieht `fido2` 2.3.0 und `qrcode` 8.3.1 nach [10]. |
| Passwort-Hash | `argon2-cffi` 25.1.0 mit `argon2-cffi-bindings` 26.2.0 | Bindet Argon2 an Django an. |
| Feldverschlüsselung | `cryptography` 51.0.1 | Liefert AES-256-GCM für das eigene Modellfeld. |
| HTML-Bereinigung | `nh3` 0.3.8 | Nur, wenn Entscheidung 18 in 07 Hervorhebungen in Nutzervorlagen verlangt. Stufe 1 plant reinen Text mit Absätzen. |
| PDF-Erzeugung | WeasyPrint mindestens 70.0 | Ältere Stände hatten Lücken im Ressourcenlader [11]. |
| Webserver | Caddy, neueste 2.11.x, offizielles Image, per Digest festgeschrieben | Stand der Recherche ist 2.11.9. |
| Schlüsselpaket | Programm `age` | Gelesen wurde die Dokumentation zu Version 1.3.0 [6]. |

Die Tabelle nennt, was dieser Planteil braucht; Dienste und Images stehen in [01 Architektur und Datenmodell](01-architektur-und-datenmodell.md) und [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md). LTS bezeichnet eine Langzeitversion mit verlängerter Versorgung mit Sicherheitsupdates. Die 6er-Reihe von Django wird gebraucht, weil sie seit 6.0 die Middleware für die Content Security Policy und eine Schnittstelle für Hintergrundaufgaben mitbringt und seit 6.1 Einmalwerte (Nonces) in den Vorlagen der Adminfläche unterstützt. Laut Release-Prozess fallen in einer LTS-Version keine Übergangshilfen weg, der Wechsel von 6.1 auf 6.2 ist also klein. Sobald Vorabversionen von 6.2 erscheinen, läuft die Testsuite zusätzlich dagegen. 6.2 ist die letzte LTS-Version nach altem Schema; danach erscheint eine Version pro Jahr mit je drei Jahren Sicherheitsupdates, und das Projekt wechselt planmäßig 2029 auf die dann aktuelle Jahresversion. Verworfen wurden: auf 6.2 warten (Monate Stillstand ohne Gewinn), 5.2 LTS (keine eingebaute Content Security Policy, Ende April 2028) und dauerhaft 6.1.

Nutzer- und Mandantenkontext werden in der Datenbank ausschließlich transaktionslokal gesetzt, also so, dass sie mit dem Ende der Transaktion verfallen. Bei wiederverwendeten Verbindungen würden sitzungsweite Einstellungen sonst in die nächste Anfrage durchsickern [12]. Djangos Verbindungspool setzt `psycopg` mit dem Extra `pool` und `CONN_MAX_AGE=0` voraus.

## Passwortspeicherung

| Merkmal | Festlegung |
|---|---|
| Verfahren | Argon2id |
| Speicher | 65536 KiB (64 MiB) |
| Durchläufe | 3 |
| Parallelität | 1 |
| Ausgabe | 32 Byte (256 Bit) |
| Salt | je Passwort neu, 128 Bit Entropie; Django erzeugt ihn bei jedem Setzen eines Passworts und speichert ihn mit allen Parametern im Hash-Text |
| Pepper | 32 Byte, liegt im Schlüsselbund außerhalb der Datenbank |
| Kennung im Hash-Text | `argon2id_p1`; p1 steht für Pepper Nummer 1 |

Eine eigene, kleine Hasher-Klasse erweitert Djangos `Argon2PasswordHasher` und ist der einzige Eintrag in `PASSWORD_HASHERS`; Altbestände gibt es nicht. Djangos Standardwerte für Argon2 sind 2 Durchläufe, 102400 KiB und Parallelität 8, also 100 MiB und 8 Threads je Anmeldung [13]. Das ist für kleine Server zu schwer. 64 MiB mit 3 Durchläufen entspricht dem sparsameren Profil aus RFC 9106, dort mit Parallelität 4 [3], und liegt deutlich über dem Minimum von OWASP, einer Organisation für Websicherheit [14]. Die Forderung „eigener Salt je Nutzer“ erfüllt Django ohne eigenen Code. Bei jeder erfolgreichen Anmeldung vergleicht Django Kennung und Parameter und speichert den Hash bei Abweichung neu; so wirken spätere Parameteränderungen ohne Zutun der Nutzer. Verworfen wurden Djangos Standardparameter, die Verfahren scrypt, bcrypt und PBKDF2 (schwächer oder nicht speicherhart) und eine eigene Argon2-Anbindung an Django vorbei.

Ziel sind 250 bis 500 ms je Hash; gemessen ist das nicht. Ein Kalibrierbefehl misst bei der Einrichtung die Dauer und meldet eine Abweichung vom Ziel; die am 22.12.2026 vom Auftraggeber zugestimmten Parameter (64 MiB, 3 Durchläufe, Parallelität 1) ändert er nicht. Andere Werte wären eine neue Entscheidung des Auftraggebers (Entscheidung 1 in 07). Verfehlt die Messung in Vorab-Test 7 aus 07 (hier S2) das Ziel von 250 bis 500 ms je Hash deutlich, werden die Parameter dem Auftraggeber erneut vorgelegt. Ein Systemcheck verweigert den Start unter 19456 KiB, 2 Durchläufen und Parallelität 1, dem Minimum von OWASP. Ein eigenes Sparprofil der Passwortspeicherung mit genau diesen Werten war nur für Systeme unter 1 GB RAM gedacht und wird nicht gebaut: Das Minimum von 2 GB RAM ist am 22.12.2026 vom Auftraggeber zugestimmt (Entscheidung 7 in 07) und wird erst nach der Ressourcenmessung verbindlich.

**Pepper.** Dieselbe Klasse normalisiert das Passwort nach Unicode NFKC und bildet vor Argon2 eine schlüsselabhängige Prüfsumme (HMAC-SHA-256) mit dem Pepper; das Ergebnis geht als Hex-Text in Argon2. Wer nur die Datenbank oder ein Datenbank-Backup erbeutet, kann die Hashes ohne Pepper nicht angreifen. NIST empfiehlt eine solche zusätzliche Schlüsselschicht, und der OWASP-Leitfaden zur Passwortspeicherung behandelt sie [14]. Zwei Grenzen gehören dazu: Der Pepper lässt sich nicht ohne Mitwirkung der Nutzer wechseln, und sein Verlust erzwingt das Zurücksetzen aller Passwörter, was per Kommandozeile möglich ist. Verworfen wurden der Geheimnis-Parameter von Argon2 (in `argon2-cffi` nicht bequem erreichbar), eine zusätzlich verschlüsselte Hash-Spalte (deutlich mehr Eigenbau) und der Verzicht auf den Pepper.

**Schutz des Arbeitsspeichers.** Django berechnet auch für unbekannte Anmeldenamen einen Hash, damit die Antwortzeit nichts verrät. Jeder anonyme Besucher kann also 64 MiB belegen lassen. Eine Sperre (Semaphor) in der Hasher-Klasse lässt deshalb je Prozess des Dienstes `web` genau einen Hash gleichzeitig zu; wartet eine Anfrage länger als 10 Sekunden, antwortet die App mit dem Status 503 und `Retry-After`. Die Spitze liegt damit bei 64 MiB je Prozess, bei zwei Prozessen bei 128 MiB. Der Durchsatz von zwei bis drei Anmeldungen pro Sekunde ist eine Schätzung und reicht für die Zielgröße, solange nur die eigenen Nutzer sich anmelden. Im Regelfall, dem Betrieb im Internet, teilen sie ihn mit jedem, der die Anmeldeseite von außen aufruft: Die Ratenbegrenzung je IP-Adresse begrenzt das nur je Absender, sodass Anmeldeversuche von vielen Adressen echte Anmeldungen verzögern oder in den Status 503 laufen lassen können. Ein zusätzlicher Schutz dagegen ist nicht vorgesehen. Die Parameter zu senken, statt die Gleichzeitigkeit zu begrenzen, würde alle Hashes dauerhaft schwächen.

**Passwortregeln.** Die Regeln folgen der NIST-Richtlinie SP 800-63B-4 [15]. Am 23.12.2026 vom Auftraggeber zugestimmt (Entscheidung 9 in 07) sind daraus die Mindestlänge von 12 Zeichen bei Pflicht zum zweiten Faktor und die Drosselung statt einer harten Kontosperre; die Werte sind unverändert.

| Regel | Festlegung |
|---|---|
| Mindestlänge für interne Nutzer | 12 Zeichen, weil der zweite Faktor Pflicht ist |
| Mindestlänge ohne zweiten Faktor | 15 Zeichen; betrifft später das Portal |
| Obergrenze | keine unter 64 Zeichen, keine Kürzung |
| Zusammensetzung | keine Zeichenregeln; Djangos Prüfung gegen rein numerische Passwörter entfällt |
| Wechsel | kein Wechselzwang; nur bei Verdacht, auslösbar durch den Administrator |
| Sperrliste | Djangos mitgelieferte Liste mit 20.000 Einträgen und Prüfung auf Ähnlichkeit zu E-Mail und Namen; kein Online-Abgleich |
| Komfort | Einfügen aus Passwortmanagern erlaubt, keine Sicherheitsfragen |
| Fehlversuche | Drosselung auf 5 je 5 Minuten und Konto, keine harte Sperre |

NIST verlangt 15 Zeichen bei Anmeldung mit nur einem Faktor und mindestens 8 mit zweitem Faktor; 12 liegt bewusst darüber. Ein Online-Dienst für geleakte Passwörter widerspräche der Datensparsamkeit. In einem Punkt weicht der Plan ab: NIST begrenzt aufeinanderfolgende Fehlversuche je Konto auf höchstens 100. Geplant und am 23.12.2026 zugestimmt ist Drosselung statt Sperre, weil eine Sperre Angreifern erlaubt, den Administrator auszusperren.

## Anmeldung, zweiter Faktor und Passkeys

`django-allauth` deckt in einem Paket Anmeldung, zeitbasierte Einmalcodes aus einer Authenticator-App (TOTP), Wiederherstellungscodes, Passkeys, erneute Anmeldung, Ratenbegrenzung und Sitzungsliste ab. Ein Passkey ist ein an Gerät oder Passwortmanager gebundener Schlüssel nach dem Standard WebAuthn, den der Nutzer per Fingerabdruck, Gesicht oder Geräte-PIN freigibt. Installiert werden nur die Teile `allauth`, `allauth.account`, `allauth.mfa` und `allauth.usersessions`, nicht `socialaccount`, `headless` und `idp`; die meisten Sicherheitsmeldungen des Jahres 2026 betreffen die nicht installierten Teile. Der Preis sind sehr häufige Releases mit Sicherheitshinweisen, vier allein im Dezember 2026, die zeitnah eingespielt werden müssen [10]. Verworfen wurden `django-two-factor-auth` 1.18.1 (letztes Release September 2025, nur bis Django 5.2 deklariert, kein Passkey-Login), `django-mfa2` 3.2.2 (nur bis Django 5.2 deklariert) und ein Eigenbau. `django-otp` 1.8.1 mit `django-otp-webauthn` 0.10.3 ist gepflegt, besteht aber aus zwei Paketen, das zweite im Beta-Status; das wäre der Rückfall, falls `django-allauth` ausfällt.

| Einstellung | Festlegung |
|---|---|
| Anmeldename | E-Mail-Adresse, kein Benutzername |
| Selbstregistrierung (`ACCOUNT_SIGNUP_ENABLED`), Anmeldung per E-Mail-Code, „angemeldet bleiben“, „diesem Browser vertrauen“ | aus |
| Schutz vor dem Ausforschen vorhandener Konten | an |
| Anmeldepflicht | Djangos `LoginRequiredMiddleware`; jede Ansicht ist standardmäßig geschützt |
| Zweiter Faktor | Pflicht für alle internen Nutzer; Wiederherstellungscodes allein zählen nicht |
| Faktorarten (`MFA_SUPPORTED_TYPES`) | `totp` mit 6 Stellen, 30 Sekunden und Toleranz 1 Zeitschritt; `webauthn`; `recovery_codes` |
| Passkey-Login | an (`MFA_PASSKEY_LOGIN_ENABLED`); Passkey-Registrierung ohne Konto aus |
| Nutzerverifikation bei WebAuthn | als zweiter Faktor „preferred“, beim Passkey-Login immer |
| Wiederherstellungscodes | 10 Codes mit 8 Ziffern, Anzeige genau einmal (`MFA_RECOVERY_CODES_SHOW_ONCE`) |
| Erneute Anmeldung vor heiklen Aktionen | Frist 300 Sekunden, mit Passwort oder zweitem Faktor, nicht per E-Mail-Code |
| Ratenbegrenzung je IP-Adresse | 30 Anmeldungen, 10 Fehlversuche und 10 Passkey-Logins je Minute |
| Ratenbegrenzung je Konto oder Nutzer | 5 Fehlversuche je 5 Minuten; 10 erneute Anmeldungen je Minute |

Aus dieser Tabelle hat der Auftraggeber am 23.12.2026 zugestimmt (Entscheidung 9 in 07): der Pflicht zum zweiten Faktor, der Anmeldung per Passkey ohne zusätzliches Passwort und der Drosselung auf 5 Fehlversuche je 5 Minuten und Konto zusammen mit der Ratenbegrenzung je IP-Adresse. Die Werte sind unverändert; sie stammen aus dem Vorschlag, der vor der Entscheidung zur Erreichbarkeit entstand, und ob sie für den Betrieb im Internet passen, ist nicht untersucht (der frühere Planstand machte die Schärfe der Drosselung von dieser Entscheidung abhängig). Im Regelfall, dem Betrieb im Internet mit öffentlicher Domain (Entscheidung 8 in 07), sind der zweite Faktor und die Drosselung je Konto und je IP-Adresse Voraussetzungen, weil die Anmeldeseite für jeden erreichbar ist.

`django-allauth` kennt keine eingebaute Pflicht zum zweiten Faktor. Eine eigene Middleware von geschätzt 15 Zeilen leitet interne Nutzer ohne TOTP oder Passkey auf die Einrichtung um; sie prüft auch die Absolutgrenze der Sitzung und die Nutzerart. Für den Notfall gibt es die Administrator-Aktion „zweiten Faktor zurücksetzen“ mit erneuter Anmeldung und einen Kommandozeilenbefehl für den Fall, dass der einzige Administrator alle Faktoren verloren hat; beides wird protokolliert. Ein Mailserver bleibt freiwillig, und Konten entstehen über einen Einrichtungslink auch ohne E-Mail; dem hat der Auftraggeber am 23.12.2026 zugestimmt (Entscheidung 12 in 07). Konten entstehen so:

1. Der Administrator legt das Konto mit E-Mail-Adresse und Rollenzuweisung an. Die Adresse gilt als bestätigt, damit die App ohne E-Mail-Versand funktioniert.
2. Die App erzeugt einen einmaligen, befristeten Einrichtungslink auf Basis von Djangos Token zum Zurücksetzen des Passworts. Er wird angezeigt oder per E-Mail verschickt.
3. Die Person setzt über den Link ihr Passwort selbst. Der Administrator setzt nie ein Passwort.
4. Nach der ersten Anmeldung richtet die Person einen zweiten Faktor ein. Empfohlen sind zwei Faktoren je Nutzer, ein Passkey und TOTP.
5. Die App zeigt die Wiederherstellungscodes genau einmal an.

**Passkey und TOTP.** Der Passkey ist das empfohlene Verfahren, weil NIST ihn als resistent gegen Phishing einstuft und TOTP nicht. Passkeys brauchen aber HTTPS mit einem Zertifikat, dem das Gerät vertraut, und einen Domainnamen; IP-Adressen sind als Kennung nicht erlaubt, und ein Wechsel des Hostnamens entwertet alle Passkeys [16]. Im Regelfall, dem Betrieb im Internet mit öffentlicher Domain und automatischem Zertifikat von Let's Encrypt (TLS-Variante A in Dokument 04, am 23.12.2026 vom Auftraggeber entschieden, Entscheidung 8 in 07), funktionieren Passkeys ohne Zusatzschritt, weil das Zertifikat öffentlich vertrauenswürdig ist; geprüft wird das in Vorab-Test S5. Im Heimnetz mit interner Zertifizierungsstelle (Variante C, wählbar, in Version 1.0 aber kein geprüfter Weg) funktionieren sie nur, wenn die Geräte dieser Stelle vertrauen. Deshalb bleibt TOTP immer verfügbar, und der Hostname wird bei der Einrichtung festgelegt und als unveränderlich dokumentiert. Die Toleranz von einem Zeitschritt verhindert, dass ein verspätet getippter Code das Limit für Fehlversuche aufzehrt; die Wiederverwendung eines Codes verhindert `django-allauth` über einen Eintrag im Zwischenspeicher. Verworfen wurden nur TOTP (anfällig für Phishing), nur Passkeys (scheitern in den Heimnetz-Varianten und schließen Nutzer ohne passendes Gerät aus) sowie SMS oder E-Mail als zweiter Faktor.

**Geheimnisse des zweiten Faktors.** `django-allauth` bietet zwei Einhängepunkte zum Ver- und Entschlüsseln, die im Standard den Text unverändert zurückgeben; ohne Eigenleistung lägen TOTP-Geheimnisse im Klartext in der Datenbank [10]. Ein eigener Adapter ruft dort die Feldverschlüsselung der App auf, und ein Test prüft, dass in der Tabelle der Faktoren kein Geheimnis im Klartext steht. Öffentliche Schlüssel von Passkeys brauchen keine Verschlüsselung. Als Restrisiko liegt das noch nicht aktivierte Geheimnis während der TOTP-Einrichtung kurz in den Sitzungsdaten.

**Wiederherstellungscodes.** `django-allauth` speichert keine Einzelcodes, sondern leitet sie per HMAC aus einem Startwert (Seed) ab und merkt verbrauchte Codes in einer Bitmaske [10]. Der Seed wird wie das TOTP-Geheimnis mit AES-256-GCM verschlüsselt. Das weicht bewusst von der Forderung „nur gehasht speichern“ ab und wird in der Sicherheitsdokumentation ausgewiesen; der Auftraggeber hat der Abweichung am 23.12.2026 zugestimmt (Entscheidung 9 in 07). Eine Ablage als Hash wäre ein Eingriff in fremden Sicherheitscode mit dauerhafter Pflege. Gegen einen Angreifer mit Datenbankzugriff schützt der verschlüsselte Seed gleich gut, und wer Datenbank und Schlüsselbund hat, kann ohnehin jedes TOTP-Geheimnis entschlüsseln. Fehlversuche bei Codes zählen auf das Limit für fehlgeschlagene Anmeldungen.

**Ratenbegrenzung.** Es gelten nur die eingebauten Limits von `django-allauth` mit ihren Standardwerten. Sie brauchen einen Zwischenspeicher, den alle Prozesse des Dienstes `web` teilen; der prozesslokale Standard würde bei zwei Prozessen die Limits und den Schutz gegen wiederverwendete TOTP-Codes aushebeln. Verwendet wird Djangos Datenbank-Cache in einer eigenen Tabelle, die von Änderungshistorie und Mandantentrennung ausgenommen ist. `ALLAUTH_TRUSTED_PROXY_COUNT` steht im mitgelieferten Aufbau auf 1 und ist einstellbar, falls ein weiterer Proxy davor sitzt; sonst sieht die App nur die Adresse des Proxys oder vertraut einer fälschbaren Angabe. Größen- und Zeitlimits für Anfragen setzen Caddy und der Anwendungsserver Gunicorn im Dienst `web`. Verworfen wurden `django-axes` 9.1.1 (doppelt zu `django-allauth`), `django-ratelimit` 4.1.0 (letztes Release 2023), ein Redis-Dienst und die Ratenbegrenzung von Caddy, die ein Zusatzmodul braucht.

**Erneute Anmeldung.** Eine gekaperte Sitzung allein darf keine folgenschweren Aktionen auslösen. Die erneute Anmeldung ist Pflicht vor Änderungen an Passwort, E-Mail-Adresse und Faktoren, vor Nutzer- und Rollenverwaltung, vor dem Zurücksetzen eines zweiten Faktors, vor dem Export von Massendaten, vor Löschläufen und später vor Bankaufträgen und Zahlungsfreigaben. Eigene Ansichten nutzen dafür die vorhandene Funktion von `django-allauth`.

## Sitzungen

Django legt den Sitzungsschlüssel im Klartext in der Datenbank ab [17], und `allauth.usersessions` speichert ihn zusätzlich im Klartext in einer eigenen Tabelle samt IP-Adresse und Browserkennung [10]. Ein Datenbank- oder Backup-Leck würde damit übernehmbare Sitzungen liefern. Geplant ist deshalb: Im Cookie steht ein Zufallswert aus Djangos Erzeuger mit rund 165 Bit, und serverseitig wird überall nur dessen SHA-256 verwendet, gekürzt auf 40 Hex-Zeichen (160 Bit). Die Umsetzung besteht aus zwei kleinen Teilen von zusammen geschätzt 25 Zeilen. Eine Unterklasse der Datenbank-Sitzungsablage erzeugt bei neuen Sitzungen den Zufallswert, merkt ihn sich und liefert den Hash als Schlüssel. Eine Unterklasse der Sitzungs-Middleware hasht den Cookie-Wert beim Eingang und setzt beim Schreiben des Cookies wieder den Zufallswert ein. Weil der Hash vor der Ablage entsteht, sehen Django, `django-allauth`, die Aufräumbefehle und die Änderungshistorie nur den Hash, und er dient dort als Sitzungskennung.

Dieser Entwurf greift in Djangos Sitzungs-Middleware ein und gilt als unsicher, bis Vorab-Test S1 bestanden ist. Tests prüfen bei jedem Update, dass kein Datenbankwert dem Cookie gleicht und dass Schlüsselwechsel bei der Anmeldung, Abmelden, Widerruf und Aufräumen funktionieren. Der Rückfall ist ein eigenes Sitzungsmodell mit eigener Sitzungsliste anstelle von `allauth.usersessions`. Verworfen wurden signierte Cookie-Sitzungen (kein serverseitiger Widerruf) und Sitzungen im Zwischenspeicher (kein Redis vorgesehen).

| Merkmal | Festlegung |
|---|---|
| Cookie | `__Host-sessionid` mit `Secure`, `HttpOnly`, `SameSite=Lax`, Pfad `/`, ohne Domain; endet mit dem Schließen des Browsers |
| Leerlaufgrenze | 30 Minuten (`SESSION_COOKIE_AGE` 1800, Speichern bei jeder Anfrage) |
| Absolutgrenze | 12 Stunden ab der Anmeldung |
| Schlüsselwechsel | neuer Sitzungsschlüssel bei jeder Anmeldung (Django-Standard) |
| Widerruf | Nutzer beenden eigene Sitzungen über die Sitzungsliste. Der Administrator hat die Aktion „alle Sitzungen dieses Nutzers beenden“. Ein Passwortwechsel beendet alle anderen Sitzungen. |
| Aufräumen | täglich mit `clearsessions` und `clear_usersessions` |

Der Auftraggeber hat der Leerlaufgrenze von 30 Minuten und der Absolutgrenze von 12 Stunden am 23.12.2026 zugestimmt (Entscheidung 9 in 07). Beide Grenzen sind in engen Schranken einstellbar; die Zahlen sind Erfahrungswerte. Rechte werden je Anfrage frisch ermittelt und nicht in der Sitzung zwischengespeichert, deshalb wirken eine Rollenänderung und das Deaktivieren eines Kontos ab der nächsten Anfrage. `Lax` statt `Strict` ist nötig, damit Links aus E-Mails funktionieren; alle zustandsändernden Anfragen laufen als POST mit Schutz gegen untergeschobene Anfragen. Die App enthält keine Seiten, die sich selbst regelmäßig neu laden, weil die Leerlaufgrenze sonst nie greift. Die Sitzungsliste zeigt die volle IP-Adresse nur für die Lebensdauer der Sitzung, das Protokoll der Sicherheitsereignisse speichert gekürzte Adressen. Dass die volle IP-Adresse nur in der Liste aktiver Sitzungen steht, ist am 23.12.2026 vom Auftraggeber zugestimmt (Entscheidung 9 in 07). Ob aktive Sitzungen die volle IP-Adresse speichern dürfen, bleibt ohne Beratung datenschutzrechtlich offen; die Frage steht als Risiko im Abschnitt „Grenzen und nicht Geprüftes“.

## Rollen und Rechte mit Objektbezug

**Nutzermodell.** Die App verwendet von der ersten Migration an ein eigenes Nutzermodell, weil Django den Tausch später praktisch nicht mehr zulässt. Es enthält die E-Mail-Adresse als Anmeldename, die Art (intern oder Portal), den Mandanten, eine optionale Verknüpfung zum Kontakt und ein optionales Ablaufdatum, das später die Nur-Lese-Rolle für Prüfer trägt. Das Django-Merkmal `is_superuser` umgeht jede Rechteprüfung und wird im Normalbetrieb nicht vergeben. Es bleibt einem per Kommandozeile angelegten Notfallkonto vorbehalten, und der Selbstprüfbefehl warnt, wenn solche Konten existieren.

**Rollen.** Stufe 1 hat vier feste Rollen. Sie sind als Django-Gruppen angelegt und werden per Datenmigration mit Rechten gefüllt; eine Person kann mehrere Rollen haben, und der erste Nutzer erhält Administrator und Verwalter. Der Auftraggeber hat dem am 23.12.2026 zugestimmt (Entscheidung 10 in 07): vier feste Rollen, der Administrator von sich aus ohne Fachrechte, der erste Nutzer mit Administrator und Verwalter.

| Rolle | Umfang |
|---|---|
| Administrator | Nutzer und Rollen, Einstellungen, Backup- und Schlüsselstatus, Änderungshistorie, Löschläufe, Zugang zur Adminfläche. Von sich aus keine Fachrechte. |
| Verwalter | Alle Fachfunktionen einschließlich Verträgen, Vorlagen, Abrechnung und Buchhaltung; dazu das Recht „Inhalte einsehen“ für die Änderungshistorie. |
| Buchhaltung | Buchungen, Zahlungsverkehr, Mahnungen, Auswertungen, Kontenplan und Kontenfindung, Bestätigung des Buchungsschemas. Stammdaten und Verträge nur lesend. |
| Lesend | Alles Fachliche ansehen, nichts ändern. |

Zu Djangos Rechten je Modell (ansehen, anlegen, ändern, löschen) kommen wenige Funktionsrechte: Massendaten exportieren, Bankdaten im Klartext sehen, Periode festschreiben, Historie einsehen, Inhalte einsehen, Nutzer verwalten, Vorlagen bearbeiten und freigeben, Kontenplan und Kontenfindung ändern sowie Buchungsschema bestätigen. „Vorlagen bearbeiten und freigeben“ gehört zur Rolle Verwalter; „Kontenplan und Kontenfindung ändern“ und „Buchungsschema bestätigen“ gehören zu den Rollen Buchhaltung und Verwalter. Der Administrator hat diese drei Rechte nicht von sich aus. Mit der Zustimmung vom 23.12.2026 (Entscheidung 10 in 07) gilt diese Zuordnung. Zugestimmt ist auch die Regel zur Einsicht: Die Änderungshistorie sehen nur Inhaber der Rechte „Historie einsehen“ und „Inhalte einsehen“ aus Dokument 02, und jede Einsicht wird protokolliert. „Historie einsehen“ gehört zur Rolle Administrator und zeigt, wer wann welchen Datensatz geändert hat; „Inhalte einsehen“ gehört zur Rolle Verwalter und zeigt zusätzlich alte und neue Werte. Wer nur Administrator ist, sieht damit keine Fachinhalte, und der erste Nutzer sieht mit beiden Rollen alles. Für Stufe 2 ist „Zahlung freigeben“ getrennt vom Erfassen vorbereitet, als Grundlage für das Vier-Augen-Prinzip. Frei definierbare Rollen folgen in Stufe 2; ein Rolleneditor in Stufe 1 und das Zweierschema „Administrator und Nutzer“ wurden verworfen.

**Objektbezug.** Objekt meint hier das verwaltete Haus oder die Liegenschaft. Eine Tabelle Rollenzuweisung mit Nutzer, Rolle und optionalem Objekt ersetzt die direkte Gruppenmitgliedschaft; ein leeres Objekt bedeutet alle Objekte. Ein eigenes Authentifizierungs-Backend beantwortet Djangos Rechteprüfung aus diesen Zuweisungen, und jedes Fachmodell nennt den Weg zu seinem Objekt. Listen holen ihre Daten über eine einzige Funktion „sichtbar für Nutzer“, und alle Ansichten nutzen denselben Baustein für Recht und Sichtbereich. Die Oberfläche in Stufe 1 bietet „alle Objekte“ oder eine Auswahl. Ein Test geht alle Ansichten durch und schlägt fehl, wenn eine kein Recht deklariert. Weil alle Zugriffe über diese zwei Stellen laufen, ändern spätere Erweiterungen wie Mandanten, Buchungskreise und Portal nur das Backend und die Sichtbarkeitsfunktion. Verworfen wurden `django-guardian` 3.5.4 (eine Rechtezeile je Objekt und Nutzer), `rules` 3.5 (letztes Release 2024) und globale Gruppen ohne Objektbezug.

**Adminfläche.** Sie dient nur Betreiberaufgaben: Nutzer, Rollen, Änderungshistorie, Sicherheitsereignisse, Backup- und Schlüsselstatus, Löschläufe. Ihre Anmeldung wird auf die normale Anmeldung umgeleitet, damit Pflicht zum zweiten Faktor und Ratenbegrenzung auch dort gelten; Djangos eigener Admin-Login wäre sonst gegen Durchprobieren ungeschützt [10]. Zugang hat nur die Rolle Administrator. Historie und Sicherheitsereignisse sind schreibgeschützte Ansichten, und Fachdaten lassen sich dort nicht löschen. Vorlageneditor, Vorlagenfreigabe, Kontenplan, Kontenfunktionen und Kontenfindung liegen in der Fachoberfläche (App `oberflaeche`), nicht in der Adminfläche; sie zeigt dazu nur den Hinweis auf zurückgezogene Vorlagenversionen. Die Startseite zeigt Warnungen: kein externes Backup-Ziel, Schlüsselpaket veraltet, Selbstprüfung fehlgeschlagen, TLS-Prüfung rot. Das Zusatzmodul `admindocs` wird nicht installiert.

## Vorbereitung auf Mandanten und Portal

Mandant bedeutet die Verwaltungsfirma; der Buchungskreis ist die abgeschlossene Vermögenseinheit eines Rechtsträgers (Eigentümer, später die Gemeinschaft), nicht das einzelne Objekt (Dokument 01). Mandantentrennung und Objektbezug der Rollen sind deshalb zwei getrennte Mechanismen. Stufe 1 legt genau einen Mandanten und genau einen Buchungskreis je Installation an (am 23.12.2026 vom Auftraggeber zugestimmt, Entscheidung 13 in 07), bereitet die Trennung aber ab dem ersten Meilenstein vor. Jede Fachtabelle und die Tabellen der Änderungshistorie erhalten eine Pflichtspalte Mandant, die die Datenbank aus dem Kontext füllt; eindeutige Schlüssel schließen sie ein. Eine Middleware nach der Authentifizierung öffnet selbst die Transaktion um die Anfrage und setzt darin transaktionslokal Nutzer, Mandant und Quelle; Djangos Einstellung `ATOMIC_REQUESTS` reicht dafür nicht, weil sie die Middleware nicht umschließt. Der Dienst `worker` und die Kommandozeile setzen denselben Kontext über dieselbe Funktion.

Row-Level-Security bedeutet, dass die Datenbank selbst je Zeile prüft, ob sie zum Mandanten des Kontexts gehört. Geplant ist je Fachtabelle eine Regel für Lesen und Schreiben, erzeugt im selben Schritt wie die Auslöser der Änderungshistorie; ohne Kontext sieht die Anmelderolle `hv_app` nichts. Ausgenommen sind Nutzer-, Sitzungs-, Zwischenspeicher-, Anmelde- und Framework-Tabellen, weil sie vor der Anmeldung gebraucht werden. Der Selbstprüfbefehl stellt sicher, dass `hv_app` weder Eigentümerin der Tabellen noch Superuser ist und die Regeln nicht umgehen darf, denn für Eigentümer und Superuser gelten sie nicht [12]. Der Nutzen: Die App braucht keinen Mandantenfilter in jeder Abfrage, und auch handgeschriebene Abfragen sind erfasst. Ob die Regeln sofort eingeschaltet werden, entscheidet Vorab-Test S4. Fällt er negativ aus, bleiben Spalte und Kontext, und die Regeln folgen in Stufe 2. Verworfen wurden eine Datenbank je Mandant, das Paket `django-rls` 2.0.1 (Beta, nur bis Django 6.0 deklariert) und reine Filter in der Anwendung, bei denen ein vergessener Filter ein Datenleck ist.

Portalnutzer werden später dasselbe Nutzermodell mit der Art „Portal“ verwenden. Schon jetzt verlangen alle internen Ansichten die Art „intern“, geprüft in derselben Middleware wie die Pflicht zum zweiten Faktor. Das Portal bekommt einen eigenen Adressbereich mit eigenen Ansichtsklassen, deren Datenzugriff zwingend über Kontakt und Vertrag läuft. Portalnutzer erhalten nie Zugang zur Adminfläche und nie interne Rollen. Ob das Portal einen zweiten Faktor verlangt, wird mit dem Portal entschieden; ohne ihn gilt die Mindestlänge von 15 Zeichen. Mehr wird in Stufe 1 nicht gebaut. Verworfen wurden eine eigene Portal-Anwendung mit eigener Datenbank und Portal-Rechte über die internen Rollen.

## Feldverschlüsselung und Schlüsselverwaltung

Ein eigenes Modellfeld von geschätzt 40 Zeilen verschlüsselt einzelne Spalten mit AES-256-GCM und zufälligem 96-Bit-Einmalwert. Gespeichert werden Formatversion, Schlüsselnummer, Einmalwert und Chiffrat; der Name von Tabelle und Spalte wird als Zusatzdaten eingebunden, damit ein Chiffrat nicht unbemerkt in eine andere Spalte verschoben werden kann.

| Daten | Behandlung |
|---|---|
| IBAN bei Kontakten, Bankkonten, Mandaten und als Gegenkonto importierter Umsätze | verschlüsselt, mit Suchwert und maskierter Anzeige |
| Steuer-ID und Steuernummer von Personen; TOTP-Geheimnisse und Seed der Wiederherstellungscodes | verschlüsselt |
| Zugangsdaten in der Datenbank (SMTP-Passwort, in Stufe 2 Bankzugang) | verschlüsselt; eine Bank-PIN wird standardmäßig gar nicht gespeichert |
| Besonders sensible Daten aus Selbstauskünften | später verschlüsselt |
| Namen, Anschriften, Telefon, E-Mail | Klartext, weil danach gesucht und sortiert wird |
| Ausweisnummern | werden nicht gespeichert |
| Archivierte Originaldateien wie Kontoauszüge | Klartext; ihr Schutz hängt an Platten- und Backup-Verschlüsselung |

Der Auftraggeber hat dieser Auswahl am 23.12.2026 zugestimmt (Entscheidung 11 in 07): Verschlüsselt werden IBAN, Steuer-ID und Steuernummer, gespeicherte Zugangsdaten und die Geheimnisse des zweiten Faktors; Namen, Anschriften, Telefon und E-Mail bleiben im Klartext. Die Feldverschlüsselung schützt bei einem Datenbank-Leck, bei SQL-Injection und bei einem entwendeten Datenbankabzug. Gegen einen Angreifer mit Zugriff auf Server und Schlüsselbund schützt sie nicht. Verworfen wurden Fernet aus `cryptography` (nur AES-128), die Verschlüsselung der ganzen Datenbank in der App, die Datenbankerweiterung pgcrypto (der Schlüssel wandert in Abfragen und Protokolle) und Fremdpakete für verschlüsselte Felder.

**IBAN mit Suchwert.** Neben der verschlüsselten IBAN stehen zwei Spalten: ein Suchwert, auch Blindindex genannt, als HMAC-SHA-256 der normalisierten IBAN mit eigenem Schlüssel (32 Byte, indiziert), und eine maskierte Anzeige mit den letzten vier Stellen. Der Zahlungsabgleich berechnet den Suchwert der Gegenkonto-IBAN und sucht auf Gleichheit. Ohne den Suchschlüssel lässt der Suchwert keinen Rückschluss zu; sichtbar bleibt nur, dass zwei Zeilen dieselbe IBAN haben. Den Klartext sieht nur, wer das Recht „Bankdaten im Klartext sehen“ hat, und jeder Abruf wird protokolliert.

**Schlüsselbund.** Alle Schlüssel liegen außerhalb der Datenbank als einzelne Dateien je Zweck in `./secrets`. Sie werden als Compose-Secrets nur in die Dienste eingehängt, die sie brauchen (Verteilung in Dokument 04; Signaturschlüssel, Backup-Passwörter und Zugang zum Backup-Ziel nur in `worker`), sind nur für den Nutzer der App lesbar und stehen nie in Umgebungsvariablen oder Protokollen. „Schlüsselbund“ bezeichnet im Folgenden die Gesamtheit dieser Dateien. Es sind voneinander unabhängige Zufallsschlüssel je Zweck mit Nummer: Pepper, Feldschlüssel, Suchschlüssel, Djangos `SECRET_KEY` samt Vorgängern, dazu der Signaturschlüssel der Prüfpunkte und das Backup-Passwort aus den anderen Planteilen. Getrennte Schlüssel lassen sich einzeln wechseln. Ein Passwort beim Start gibt es nicht, weil es unbeaufsichtigte Neustarts nach einem Stromausfall verhindern würde; der Schutz der Dateien ist Aufgabe der Plattenverschlüsselung. Der Schlüsselbund liegt nicht im Backup, weil das Backup-Passwort selbst darin steht. Verworfen wurden ein Hauptschlüssel mit abgeleiteten Unterschlüsseln, Schlüssel in der Datenbank, Umgebungsvariablen und ein externer Schlüsseldienst.

**Schlüsselpaket und Notfallblatt.** Das Notfallblatt ist Pflichtschritt der Einrichtung; der Auftraggeber hat dem am 23.12.2026 zugestimmt (Entscheidung 11 in 07). Die einzige weitere Kopie des Schlüsselbunds entsteht so:

1. Der Betreiber führt auf dem Server `hv init` aus. Der Befehl erzeugt den Schlüsselbund mit allen Geheimnissen; nichts davon entsteht stillschweigend beim Start oder im Browser.
2. Der Befehl erstellt mit dem Programm `age` das Schlüsselpaket: den Schlüsselbund als Datei im age-Format, verschlüsselt mit einer erzeugten Passphrase aus mindestens 8 Wörtern. Die Datei ist im Notfall ohne die App lesbar [6].
3. Der Befehl gibt das Notfallblatt aus, eine Druckseite mit Installationsname, Datum, Schlüsselnummern, Passphrase, dem Schlüsselpaket als QR-Code, der Wiederherstellungsanleitung und einem Prüfcode.
4. Der Einrichtungsassistent im Browser lässt sich nur diesen Prüfcode bestätigen und geht ohne Bestätigung nicht weiter.
5. Nach jeder Schlüsseländerung erzeugt `hv keys export` ein neues Paket. Bis dahin zeigt die Adminfläche eine Dauerwarnung; sie nennt auch das Datum des letzten Exports.

Die Einrichtung sagt klar, was ein Verlust bedeutet: Ohne Feldschlüssel sind verschlüsselte Felder verloren und alle Nutzer müssen den zweiten Faktor neu einrichten, ohne Pepper müssen alle Passwörter zurückgesetzt werden, ohne Backup-Passwort sind die Backups unlesbar. Papier im Tresor ist für wenig versierte Betreiber die robusteste Sicherung; die Datei allein ist ohne Passphrase wertlos und kann digital verwahrt werden. Verworfen wurden ein eigenes Dateiformat, nur Datei oder nur Papier und die Verschlüsselung an einen öffentlichen Schlüssel. Der weitere Ablauf steht in [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md).

**Schlüsselwechsel.** Gewechselt wird bei Anlass, etwa bei Verdacht oder wenn eine Person mit Serverzugriff ausscheidet, nicht nach Kalender. Jedes Chiffrat und jeder Hash trägt seine Schlüsselnummer, deshalb können alter und neuer Schlüssel nebeneinander bestehen. Jeder Wechsel wird protokolliert und verlangt einen neuen Export des Schlüsselpakets. Der Befehl zum Neuverschlüsseln muss nach einem Abbruch wiederaufnehmbar sein und hat einen eigenen Test.

| Schlüssel | Ablauf des Wechsels |
|---|---|
| Feldschlüssel | Neue Nummer anlegen; ein Befehl verschlüsselt alle Felder in kleinen Schritten neu. Der alte Schlüssel wird danach nicht mehr zum Verschlüsseln benutzt, bleibt aber zum Entschlüsseln im Schlüsselbund und im Schlüsselpaket, solange das Journal Chiffretext mit seiner Nummer enthält oder ein Backup aus der Zeit vor dem Wechsel aufbewahrt wird (Dokumente 02 und 04). Suchwerte werden nur beim Wechsel des Suchschlüssels neu berechnet. |
| Suchschlüssel | Neue Nummer anlegen; ein Befehl berechnet alle Suchwerte aus den entschlüsselten Werten neu. |
| Pepper | Neue Hasher-Klasse `argon2id_p2` an erster Stelle, die alte bleibt in der Liste. Umgehasht wird je Nutzer bei der nächsten Anmeldung; die Adminfläche zeigt die verbleibenden Konten, und Nachzügler müssen nach einer Frist ihr Passwort wechseln. |
| `SECRET_KEY` | Über Djangos `SECRET_KEY_FALLBACKS`; laufende Sitzungen bleiben gültig. |

## Websicherheit

**Content Security Policy.** Das ist eine Vorgabe an den Browser, welche Skripte und Ressourcen eine Seite laden darf; sie begrenzt den Schaden eingeschleuster Inhalte. Verwendet wird Djangos eingebaute Middleware, von Anfang an durchsetzend und nicht nur beobachtend, ohne Berichts-Endpunkt.

| Bereich | Regel |
|---|---|
| Standard | nichts erlaubt |
| Skripte und Stile | nur eigene Herkunft und Einmalwert (Nonce) |
| Bilder | eigene Herkunft und `data:` für den QR-Code der TOTP-Einrichtung |
| Schriften, Verbindungen, Formularziele | nur eigene Herkunft |
| Einbettung durch fremde Seiten, Basis-URL, Plugins | nicht erlaubt |
| Ausgelieferte Uploads | eigene Richtlinie „nichts, Sandbox“ |

Eigene Vorlagen enthalten keine Inline-Skripte, keine Inline-Ereignisattribute und keine `style`-Attribute; die automatische Prüfung kontrolliert das. Die Vorlagen von `django-allauth` werden durch eigene ersetzt, weil sie zwei `style`-Attribute enthalten. Die Oberflächenbibliothek htmx 2.x wird lokal ausgeliefert und läuft mit abgeschaltetem `eval`, ohne eingefügte Inline-Stile und ohne Skriptausführung in nachgeladenen Fragmenten. Das Zwischenspeichern ganzer Seiten verträgt sich nicht mit Einmalwerten und wird nicht verwendet. Verworfen wurden `django-csp` 4.0 (durch die eingebaute Lösung überflüssig) und eine Richtlinie nur im Proxy, die keine Einmalwerte kann.

| Maßnahme | Festlegung |
|---|---|
| Schutz gegen untergeschobene Anfragen (CSRF) | Cookie `__Host-csrftoken` mit `Secure`, `HttpOnly`, `SameSite=Lax`; htmx sendet das Token aus der Seite als Kopfzeile |
| Hostname | `ALLOWED_HOSTS` und `CSRF_TRUSTED_ORIGINS` enthalten nur den eingerichteten Hostnamen |
| Proxy | Der Dienst `web` ist nur über den Proxy erreichbar; nur dann vertraut die App dessen Angabe zu HTTPS. |
| HSTS | ein Jahr, ohne Preload; für die weiter wählbaren Heimnetz-Varianten wäre Preload ungeeignet, und für den Regelfall im Internet ist es nicht vorgesehen, weil mit der Entscheidung vom 23.12.2026 keine neuen Schutzmechanismen hinzukommen |
| Weitere Kopfzeilen | `nosniff`, `Referrer-Policy: same-origin`, `Cross-Origin-Opener-Policy: same-origin`, `X-Frame-Options: DENY`, feste `Permissions-Policy` (alles aus, WebAuthn für die eigene Herkunft), `Cache-Control: no-store` für alle angemeldeten Seiten |
| Betrieb | `DEBUG` ist in der Auslieferung fest aus. Protokolle enthalten keine personenbezogenen Inhalte und nur gekürzte IP-Adressen. Djangos `check --deploy` und eigene Prüfungen laufen bei jedem Start. |
| CSV-Exporte | Zellen, die mit Formelzeichen beginnen, werden entschärft |

Das CSRF-Token liegt im Cookie und nicht in der Sitzung, weil sonst jeder anonyme Aufruf der Anmeldeseite eine Sitzungszeile anlegen würde. Die Kopfzeilen kommen aus Django und nicht aus Caddy, weil Betreiber einen eigenen Proxy einsetzen können. Das Paket `django-permissions-policy` 4.35.0 wurde verworfen, weil es eine einzige feste Zeile ersetzen würde.

**Quelltext-Link und Versionsangaben.** Weil die App quelloffen unter der AGPL in Version 3 erscheint (nur diese Version, SPDX-Kennung `AGPL-3.0-only`, am 23.12.2026 vom Auftraggeber entschieden), trägt jede Seite in der Fußzeile den nicht abschaltbaren Link „Quelltext“, auch die Anmeldeseite und ein späteres Mieterportal. Der Link ist ohne Anmeldung sichtbar und zeigt in der Voreinstellung auf das Repository des Projekts auf GitHub (Ablage am 23.12.2026 entschieden), ohne Versionsangabe. Das Repository ist heute nicht öffentlich; veröffentlicht wird jetzt noch nichts, und die Lizenzpflichten greifen erst mit der Veröffentlichung oder Weitergabe. Es bleibt bei der Regel „ohne Anmeldung keine Versionsangaben“ aus Dokument 04. Version, Commit, versionsgenauer Quelltext-Link, Lizenz, Hinweis auf fehlende Gewährleistung und Drittlizenzen stehen auf der Seite „Über diese Installation“. Sie ist nur angemeldet erreichbar, auch für Mieter eines späteren Portals. Ob das Abschnitt 13 der AGPL genügt, ist Recherchestand und keine Rechtsauskunft.

**Uploads.** Je Zweck gilt eine Erlaubnisliste: PDF, JPEG und PNG für Dokumente, XML für E-Rechnung und Kontoauszug, CSV für Importe. Geprüft werden Dateiendung, Dateianfang anhand einer eigenen kleinen Tabelle von Signaturen und Größe (Standard 25 MB je Datei, zusätzlich ein Limit im Proxy). XML wird nur mit abgeschalteter Entity-Auflösung und ohne Netzzugriff gelesen; E-Rechnungen werden in Stufe 1 ohnehin nur unverändert archiviert, siehe [05 Fachbausteine und Dateiformate](05-fachbausteine-und-dateiformate.md). Dateien liegen außerhalb des Webverzeichnisses unter ihrem Fingerabdruck, nie unter dem vom Nutzer vergebenen Namen. Ausgeliefert wird nur über eine Ansicht mit Rechteprüfung, als Anhang, mit festem Typ aus der Erlaubnisliste, `nosniff` und Sandbox-Richtlinie; jeder Abruf wird protokolliert. Stufe 1 enthält keine serverseitige Bildverarbeitung und keinen Virenscanner, weil dieser nach Schätzung rund 1 GB RAM braucht; das Restrisiko von Schadsoftware für das Endgerät in einer hochgeladenen Datei wird dokumentiert. Verworfen wurden `python-magic` 0.4.27 und `filetype` 1.2.0, beide seit 2022 ohne Release.

**Nutzervorlagen.** Von Nutzern bearbeitete Vertrags- und Brieftexte sind Daten und gehen nie durch Djangos Vorlagensprache, durch Jinja2 oder durch `str.format`, weil diese sonst zum Einfallstor für eingeschleuste Befehle würden. Das gilt auch für die bearbeitbaren Vertragsvorlagen, also für Kopien der mitgelieferten Mustertexte und für eingefügten eigenen Vertragstext. Erlaubt sind in Stufe 1 reiner Text mit Absätzen und Platzhalter in eckigen Klammern mit deutschem Namen aus einem festen, versionierten Feldkatalog, zum Beispiel `[Mieter]` oder `[Mietbeginn]`. Eine eigene Ersetzungsfunktion kennt nur diese Platzhalter, maskiert die eingesetzten Werte und weist unbekannte Platzhalter beim Speichern ab, mit einer Liste der unbekannten Namen und der ähnlichsten gültigen Namen. Eckige Klammern als gewöhnlicher Text werden mit vorangestelltem Rückstrich geschrieben. Bedingungen, Schleifen, Filter und Attributzugriffe gibt es nicht; wahlweise Textbausteine werden im Formular an- oder abgewählt. Eine kleine Formatierungsauswahl mit HTML-Bereinigung durch `nh3` kommt nur, wenn Entscheidung 18 in 07 Hervorhebungen verlangt; dann reduziert `nh3` erlaubtes HTML beim Speichern und vor dem Rendern auf eine Erlaubnisliste ohne Attribute, Links und Bilder. Rahmen, Layout und Stile sind Entwicklervorlagen im Repository. WeasyPrint erhält einen eigenen Ressourcenlader, der nur App-eigene Ressourcen zulässt, und läuft im Dienst `worker`, möglichst ohne ausgehendes Netz. Diese Schichten sind nötig, weil WeasyPrint 2025 und 2026 mehrere Lücken hatte, über die fremdes HTML lokale Dateien lesen oder Anfragen ins Netz auslösen konnte [11]. Über den Inhalt der Vertragstexte sagen diese Schichten nichts. Eine Kanzlei wird nach der Entscheidung vom 22.12.2026 vorerst nicht beauftragt: Die mitgelieferten Mustertexte sind selbst geschrieben, tragen das Kennzeichen „ungeprüfter Mustertext“ und können unwirksame oder veraltete Klauseln enthalten, und der Vermieter ist als Verwender für den Text verantwortlich (siehe [05 Fachbausteine und Dateiformate](05-fachbausteine-und-dateiformate.md)).

## Post-Quanten-TLS und seine Prüfung

TLS ist die Transportverschlüsselung hinter HTTPS. Sie endet im Caddy aus dem offiziellen Image. Die Liste der Schlüsselaustausch-Gruppen wird nicht konfiguriert, damit der Standard gilt: X25519MLKEM768, X25519 und P-256, eingeführt mit Caddy 2.10 [18]. Das Protokoll wird auf TLS 1.3 beschränkt, weil es den hybriden Schlüsselaustausch nur dort gibt [4]. Der Standard lautet also „hybrid bevorzugt, klassischer Rückfall erlaubt“. Ein strenger Modus nur mit X25519MLKEM768 wird als Option für Betreiber dokumentiert, die alle Endgeräte kontrollieren; als Standard würde er ältere Geräte aussperren. Die Strecken von Caddy zum Dienst `web` und von der App zur Datenbank laufen nur im internen Docker-Netz. Setzt der Betreiber einen eigenen Proxy ein (Variante D), hängt Post-Quanten-TLS an diesem. Ein Forenbericht meldet ein Distributionspaket von Caddy ohne Hybridgruppe, deshalb nennt die Anleitung nur das offizielle Image. Verworfen wurden TLS im Anwendungsserver und nginx, das OpenSSL ab 3.5 und Handkonfiguration braucht.

Regelfall ist der Betrieb im Internet mit öffentlicher Domain: TLS-Variante A aus Dokument 04 mit automatischem Zertifikat von Let's Encrypt über die Ports 80 und 443. Das hat der Auftraggeber am 23.12.2026 entschieden (Entscheidung 8 in 07), gegen die Empfehlung „Heimnetz oder VPN“. Variante A ist der geprüfte Weg in Version 1.0; Anleitung, Abnahme in M17 und Selbsttest des hybriden Schlüsselaustauschs beziehen sich auf sie. Die Varianten B (Heimnetz mit eigener Domain, DNS-01), C (Heimnetz ohne Domain, interne Zertifizierungsstelle) und D (vorhandener Proxy oder VPN) bleiben bei `hv init` wählbar und dokumentiert, sind in Version 1.0 aber keine geprüften Wege. Wer sie nutzt, tut das auf eigenes Risiko; die Anleitung sagt das. Für das Zertifikat baut Caddy Verbindungen zu Let's Encrypt auf. Das ist eine eingerichtete, notwendige Verbindung und kein Widerspruch dazu, dass die Online-Abfragen der App selbst ausgeschaltet sind und sich einschalten lassen (am 23.12.2026 zugestimmt, Entscheidung 12 in 07). Der Hostname steht mit dem Zertifikat in öffentlichen Zertifikatsverzeichnissen; das ist eigenes Wissen ohne Beleg.

Der Betreiber kann den hybriden Schlüsselaustausch auf drei Wegen prüfen, und die Installationsanleitung beschreibt alle drei:

1. In der Adminfläche: Die App baut aus dem Container eine Verbindung zur eigenen öffentlichen Adresse auf, bietet nur X25519MLKEM768 an und zeigt das Ergebnis grün oder rot. Die Prüfung läuft bei der Einrichtung, täglich und auf Knopfdruck. Im Regelfall ist die öffentliche Adresse die Domain der Installation.
2. Im Browser: Die Sicherheitsanzeige der Entwicklerwerkzeuge nennt die ausgehandelte Gruppe und zeigt damit zugleich, ob das eigene Endgerät hybrid verbindet.
3. Auf der Kommandozeile: `openssl s_client` ab OpenSSL 3.5 mit der Gruppe X25519MLKEM768; erwartet wird die Zeile zur ausgehandelten TLS-1.3-Gruppe [19].

Eine Diagnoseseite, die jedem Nutzer die Gruppe seiner eigenen Verbindung zeigt, ist mit Caddy nicht möglich: Die Platzhalter, über die Caddy Verbindungsdaten an die App weitergeben kann, liefern Protokollversion, Chiffre und Servername, aber nicht die Schlüsselaustausch-Gruppe [20]. Die Selbstprüfung belegt deshalb die Fähigkeit des Servers, nicht die jedes Endgeräts. Offen ist ihre Bauweise: Die Python-Standardbibliothek kann erst ab Python 3.15 die angebotenen Gruppen einschränken und die ausgehandelte Gruppe auslesen [21], die Basis ist aber Python 3.14. Naheliegend ist der Aufruf des Programms `openssl` aus dem Basis-Image, das dafür OpenSSL ab 3.5 enthalten muss; das ist erwartet, aber ungeprüft. Vorab-Test S5 klärt beides.

## Lieferkette

| Maßnahme | Festlegung |
|---|---|
| Paketverwaltung | `uv` 0.14.0; die Sperrdatei `uv.lock` mit Prüfsummen liegt im Repository. Das Image wird nur daraus gebaut, und bei Abweichung bricht der Bau ab. |
| Direkte Abhängigkeiten dieses Planteils | Django, `psycopg` mit `pool`, `django-allauth` mit `mfa`, `argon2-cffi`, `cryptography`; `nh3` nur, wenn Entscheidung 18 in 07 Hervorhebungen in Vorlagen verlangt |
| Karenzzeit | Neue Paketversionen werden erst nach 7 Tagen übernommen (Zeitgrenze von `uv`), Sicherheitskorrekturen sofort und von Hand. Vorschläge für neue Versionen der Abhängigkeiten macht Dependabot, das Werkzeug der Ablage auf GitHub; das ist vorgesehen, nicht erprobt. |
| Automatische Prüfung | `pip-audit` 2.10.1 gegen die Sperrdatei, der Malware-Abgleich von `uv`, Djangos `check --deploy`, `ruff` mit Sicherheitsregeln, ab M1 die Lizenzprüfung gegen die Positivliste. Sie läuft mit GitHub Actions, dem Dienst der Ablage; auch das ist vorgesehen, nicht erprobt. |
| Lizenzen | Weil die App quelloffen unter der AGPL in Version 3 erscheint (nur diese Version, `AGPL-3.0-only`, am 23.12.2026 vom Auftraggeber entschieden), gleicht eine Lizenzprüfung die Lizenzen aller Pakete aus der Sperrdatei mit einer Positivliste ab und bricht bei einer unbekannten Lizenz ab; sie läuft ab M1 in der automatischen Prüfung. Die Recherche hatte „Version 3 oder später“ empfohlen; mit „nur Version 3“ braucht eine spätere Umstellung auf eine neuere Fassung der AGPL oder auf eine andere Lizenz die Zustimmung aller Beitragenden oder eine Beitragsvereinbarung. Die Vereinbarkeit der geplanten Abhängigkeiten mit Version 3 gilt nach dem Recherchestand unverändert; das ist keine Rechtsauskunft. Die Lizenz von `django-tasks-db` wird vor dem ersten Einsatz des Pakets geprüft. Die erzeugte Übersicht der Drittlizenzen mit allen Lizenztexten in jedem Image, die Lizenzdateien und das Quelltextarchiv entstehen in M17. Für die Teile der Image-Basis unter GPL und LGPL (Debian, Pango) genügen Lizenztexte nach dem Recherchestand nicht; die Festlegung dazu ist weiter offen und fällt vor der ersten Veröffentlichung eines Images (Rest von Entscheidung 3 in 07). |
| Basis-Images | per Digest festgeschrieben, wöchentlicher Neubau für Systemkorrekturen |
| Sicherheitsmeldungen | Meldungen von Django und `django-allauth` abonnieren; Ziel sind Korrektur-Releases binnen einer Woche |

Prüfsummen verhindern untergeschobene Pakete, und die Karenzzeit fängt die meisten kurzlebigen Schadveröffentlichungen ab. `pip-audit` ist ausgereift; `uv audit` ist seit Juni 2026 nur eine Vorschau. Jede neue Abhängigkeit braucht eine Begründung im Änderungstext. Verworfen wurden pip mit einer Anforderungsdatei ohne Prüfsummen, Poetry und pip-tools sowie das automatische Einspielen neuer Versionen ohne Sichtung; Dependabot schlägt deshalb nur vor, übernommen wird nach Sichtung. Trotz Framework entsteht eigener Sicherheitscode: Hasher-Klasse, Sitzungs-Hash, Feldverschlüsselung, Rechte-Backend, Kontext-Middleware, Platzhalter-Ersetzung und Upload-Prüfung. Jeder Baustein bleibt klein (zusammen geschätzt wenige hundert Zeilen) und bekommt eigene Tests. Das Gegenlesen durch eine zweite fachkundige Person oder einen externen Prüfer vor der ersten Auslieferung (vor M17) bleibt eine Empfehlung ohne Auftrag; ob es dafür Budget gibt, ist offen. Mit dem Betrieb im Internet als Regelfall (Entscheidung 8 in 07) gewinnt die Empfehlung an Gewicht, weil die Anmeldeseite für jeden erreichbar ist.

## Zusammenspiel mit der Änderungshistorie

Die Änderungshistorie liegt in der Django-App und im Datenbankschema `protokoll` und ist in [02 Änderungshistorie und Revisionssicherheit](02-aenderungshistorie-und-revisionssicherheit.md) beschrieben. Dieser Planteil stellt fünf Anforderungen an sie:

1. Passwort-Hash, Daten der Faktoren-Tabelle und gespeicherte Zugangsdaten (SMTP-Passwort, später Bankzugang) erscheinen in Einträgen nur als „geändert“, nie mit Inhalt. Die übrigen feldverschlüsselten Spalten (IBAN, Steuer-ID, Steuernummer) stehen als Chiffretext im Journal, nie im Klartext, damit Änderungen an Bankverbindungen nachvollziehbar bleiben; so legt es Dokument 02 fest.
2. Sitzungs-, Zwischenspeicher- und Sitzungslisten-Tabelle sind von den Auslösern ausgenommen.
3. Für Schreibvorgänge während der Anmeldung gibt es einen definierten Akteur „Anmeldung“ mit Bezug auf das Zielkonto. Die Anmeldung schreibt in überwachte Tabellen, bevor ein Nutzer angemeldet ist (Umhashen, Zeitpunkt der letzten Faktornutzung, verbrauchter Wiederherstellungscode); ohne diesen Akteur scheitert jede Anmeldung an der Regel „kein Schreiben ohne Akteur“.
4. Die Ereignisse Anmeldung, Fehlversuch, Abmeldung, Passwort geändert, Faktor hinzugefügt, entfernt oder zurückgesetzt und erneute Anmeldung werden mit gekürzter IP-Adresse in der Kette für Zugriffe protokolliert.
5. Als Sitzungskennung dient der gespeicherte Sitzungs-Hash.

## Vorab-Tests

Diese Tests laufen vor Baubeginn; S6 entfällt vor M1 und behält seine Zeile, damit die Nummern stimmen. Die Tests sind Wegwerf-Prototypen und damit Programmierung; sie beginnen erst, wenn der Auftraggeber die Programmierung ausdrücklich freigibt. Die Einordnung in den Gesamtplan steht in [07 Vorab-Klärungen und Risiken](07-vorab-klaerungen-und-risiken.md).

| Nr. | Frage | Fertig, wenn |
|---|---|---|
| S1 | Funktioniert der Sitzungs-Hash mit Django 6.1.x und `allauth.usersessions`, ohne dass irgendwo der Cookie-Wert gespeichert wird? | Anmeldung, zweiter Faktor, Abmelden, Sitzungsliste, Widerruf und Aufräumen funktionieren, und kein Tabellenwert gleicht dem Cookie. Die Tests laufen auch gegen eine Vorabversion von 6.2; sonst gilt der Rückfall. |
| S2 | Wie lange dauert ein Hash mit den geplanten Parametern, und wie hoch ist der Speicherbedarf bei 1, 5 und 20 gleichzeitigen Anmeldungen? | Gemessen ist auf beiden Referenzgeräten (ARM64-Gerät mit 2 GB RAM und x86-64-Mini-PC), wenn verfügbar zusätzlich auf einem NAS mit schwacher x86-CPU. Die am 22.12.2026 zugestimmten Parameter sind bestätigt und die Wartegrenze steht fest, oder die Mindesthardware wird angepasst. Verfehlt die Messung das Ziel von 250 bis 500 ms je Hash deutlich, werden die Parameter dem Auftraggeber erneut vorgelegt. |
| S3 | Laufen Pflicht zum zweiten Faktor, TOTP, Passkey-Login, einmalige Code-Anzeige, erneute Anmeldung und Admin-Login ohne E-Mail-Versand und mit durchsetzender Content Security Policy? | Alle Abläufe laufen in Chrome, Firefox und Safari ohne Verstoß. Dokumentiert ist, ob der Passkey-Login die zweite Stufe überspringt und welche Vorlagen anzupassen sind. |
| S4 | Tragen transaktionslokaler Kontext und Row-Level-Security durch Web, Pool, Worker, Migrationen, Backup mit `pg_dump`, Tests und Adminfläche, auch bei der Anmeldung ohne Nutzer? | Mit zwei Mandanten und den getrennten Rollen `hv_owner` und `hv_app` gibt es keinen Zugriff über Mandantengrenzen und kein Durchsickern zwischen Anfragen. Sonst folgen die Regeln erst in Stufe 2. |
| S5 | Handelt Caddy 2.11.x im offiziellen Image X25519MLKEM768 aus, kann die App das aus dem Container auf Python 3.14 feststellen, und funktionieren Passkeys mit öffentlich vertrauenswürdigem Zertifikat? Geprüft wird vor M1 nur TLS-Variante A (öffentliche Domain, Zertifikat von Let's Encrypt). | Die Selbstprüfung zeigt die Gruppe korrekt und erkennt einen absichtlich klassisch konfigurierten Proxy als rot. Die OpenSSL-Version des Basis-Images und der Wortlaut der `openssl`-Ausgabe stehen in der Anleitung. Passkeys lassen sich mit dem öffentlich vertrauenswürdigen Zertifikat einrichten und zur Anmeldung nutzen, und die Folgen eines Hostnamen-Wechsels sind dokumentiert. |
| S6 | Unter welchen Zertifikats- und Namensbedingungen funktionieren Passkeys ohne öffentliche Erreichbarkeit? | Entfällt vor M1, weil der Regelfall seit der Entscheidung vom 23.12.2026 der Betrieb mit öffentlicher Domain ist (Entscheidung 8 in 07). Der Test wird nachgeholt, wenn eine Heimnetz-Variante (B oder C) ein geprüfter Weg werden soll; dann gilt: Die empfohlene Variante für die Anleitung steht fest, und die Grenzen sind dokumentiert. |
| S7 | Funktionieren Modellfeld, Suche über den Suchwert und Neuverschlüsselung, auch nach Wiederherstellung mit dem Schlüsselbund aus dem Schlüsselpaket? | Die Neuverschlüsselung ist nach einem Abbruch wiederaufnehmbar, und die Suche trifft. Die Wiederherstellung gelingt nur mit dem richtigen Schlüsselbund und meldet einen falschen verständlich. |
| S8 | Lässt sich das Schlüsselpaket mit `age` erzeugen, auf einem zweiten Rechner ohne die App öffnen und vom gedruckten QR-Code zurücklesen? | Der Rundlauf gelingt einer nicht eingeweihten Person nur mit der Anleitung auf dem Blatt. Die Größe des QR-Codes mit allen Schlüsseln ist geprüft. |
| S9 | Baut das Image für x86-64 und ARM64 reproduzierbar aus der Sperrdatei, und laufen die Prüfwerkzeuge? | Eine absichtlich verfälschte Prüfsumme bricht den Bau ab, und beide Images starten. Die Prüfungen laufen automatisch. |
| S10 | Trägt das Rechte-Backend mit Rollenzuweisung und Objektbezug Listen, Einzelansichten und Adminfläche ohne Zusatzpaket? | Mit vier Rollen, zwei Objekten und drei Nutzern gibt es keinen Zugriff außerhalb der Zuweisung, auch nicht über eine geratene Kennung. Der Test schlägt bei einer Ansicht ohne Recht fehl. |

## Offene Fragen an den Auftraggeber

Alle dreizehn Fragen sind entschieden und behalten ihre Nummern: Frage 1 am 22.12.2026, die Fragen 2 bis 13 am 23.12.2026. Offen ist keine Frage an den Auftraggeber mehr. Zu Frage 12 bleibt die datenschutzrechtliche Seite ohne Beratung offen.

1. Entschieden: „Argon2id mit 256 Bit Ausgabe, eigenem Salt je Passwort und Pepper“ ist als Umsetzung der Vorgabe „Post-Quantum-Hashes“ am 22.12.2026 vom Auftraggeber zugestimmt (Entscheidung 1 in 07).
2. Entschieden am 23.12.2026: Die Mindestlänge für Passwörter beträgt 12 Zeichen bei Pflicht zum zweiten Faktor, nicht 15 für alle (Entscheidung 9 in 07).
3. Entschieden am 23.12.2026: Ein Passkey genügt allein zur Anmeldung; ein zusätzliches Passwort wird dabei nicht verlangt (Entscheidung 9 in 07).
4. Entschieden am 23.12.2026: Wiederherstellungscodes werden nicht einzeln gehasht, sondern aus einem verschlüsselt gespeicherten Seed abgeleitet (Entscheidung 9 in 07).
5. Entschieden am 23.12.2026: Regelfall ist der Betrieb im Internet mit öffentlicher Domain (TLS-Variante A), gegen die Empfehlung „Heimnetz oder VPN“; die Varianten für Heimnetz, vorhandenen Proxy und VPN bleiben wählbar, sind in Version 1.0 aber keine geprüften Wege (Entscheidung 8 in 07).
6. Entschieden am 23.12.2026: Sitzungen enden nach 30 Minuten ohne Aktivität und spätestens nach 12 Stunden (Entscheidung 9 in 07).
7. Entschieden am 23.12.2026: Es bleibt bei der Drosselung auf 5 Fehlversuche je 5 Minuten und Konto, dazu die Ratenbegrenzung je IP-Adresse; eine harte Kontosperre gibt es nicht (Entscheidung 9 in 07).
8. Entschieden am 23.12.2026: Ein Mailserver bleibt freiwillig, und Konten entstehen über einen Einrichtungslink auch ohne E-Mail (Entscheidung 12 in 07).
9. Entschieden am 23.12.2026: Es gelten die vier festen Rollen Administrator, Verwalter, Buchhaltung und Lesend, und der Administrator hat von sich aus keine Fachrechte (Entscheidung 10 in 07).
10. Entschieden am 23.12.2026: Die Auswahl verschlüsselter Felder reicht; Namen, Anschriften, Telefon und E-Mail bleiben durchsuchbar im Klartext (Entscheidung 11 in 07).
11. Entschieden am 23.12.2026: Das ausgedruckte Notfallblatt mit allen Schlüsseln ist Pflichtschritt der Einrichtung (Entscheidung 11 in 07).
12. Entschieden am 23.12.2026: Die volle IP-Adresse steht nur in der Liste aktiver Sitzungen, das Protokoll führt gekürzte Adressen (Entscheidung 9 in 07). Die datenschutzrechtliche Frage dazu bleibt offen, weil vorerst keine Datenschutzberatung beauftragt wird; sie steht als Risiko im Abschnitt „Grenzen und nicht Geprüftes“.
13. Entschieden am 23.12.2026: Der Quelltext liegt im bestehenden Repository des Projekts auf GitHub, das später öffentlich geschaltet wird, und die fertigen Images liegen in der Registry von GitHub; veröffentlicht wird jetzt noch nichts (Rest von Entscheidung 3 in 07). Vorschläge für neue Versionen der Abhängigkeiten macht damit Dependabot, das Werkzeug der Ablage; das ist vorgesehen, nicht erprobt. Am selben Tag ist die Variante der Lizenz entschieden: AGPL in Version 3, nur diese Version (`AGPL-3.0-only`).

## Grenzen und nicht Geprüftes

Keine der Schutzmaßnahmen wirkt gegen jemanden mit Root-Zugriff auf den Server; das gilt für Passwort-Hash, Feldverschlüsselung und Sitzungs-Hash gleichermaßen. Die Sicherheitsdokumentation und die Einrichtung sagen das ausdrücklich. Daraus folgen Pflichten des Betreibers, die [04 Betrieb, Backup und Wiederherstellung](04-betrieb-backup-wiederherstellung.md) ausführt: Datenträger verschlüsseln, Notfallblatt getrennt vom Server verwahren und nach jeder Schlüsseländerung erneuern, Hostnamen nicht ändern, Sicherheitsupdates der App binnen 14 Tagen einspielen, kritische schneller, Serveruhr synchron halten, persönliche Konten statt geteilter Zugänge vergeben und mindestens zwei Administratoren einrichten oder das Notfallverfahren kennen. Im Regelfall, dem Betrieb im Internet mit öffentlicher Domain (am 23.12.2026 vom Auftraggeber entschieden, Entscheidung 8 in 07), kommt dazu: eine Domain besitzen und ihren DNS-Eintrag auf den Server zeigen lassen, die Ports 80 und 443 erreichbar halten und nur diese freigeben, den Datenbank-Port nie, und bei einem gemieteten Server einen Auftragsverarbeitungsvertrag mit dem Anbieter schließen. Die frühere Regel, die App nicht ohne Not aus dem Internet erreichbar zu machen und sonst ein VPN zu bevorzugen, entfällt. Sie bleibt als Hinweis für Betreiber, die keinen Zugriff von unterwegs brauchen: Variante D mit VPN verkleinert die Angriffsfläche.

| Risiko | Gegenmaßnahme |
|---|---|
| Im Regelfall ist die Anmeldeseite für jeden im Internet erreichbar. Fehler in Anmeldung, Sitzungsverwaltung oder Websicherheit wiegen damit schwerer, ebenso verspätete Updates. | Voraussetzungen des Regelfalls, soweit der Plan sie schon vorsieht: zweiter Faktor für alle internen Nutzer, auch an der Adminfläche; Drosselung je Konto und je IP-Adresse; Einrichtungsassistent nur mit Einmal-Token (Dokument 04); nur die Ports 80 und 443 freigegeben, der Datenbank-Port nie; ohne Anmeldung keine Versionsangaben; Sicherheitsupdates binnen 14 Tagen, kritische schneller. Neue Schutzmechanismen kommen mit der Entscheidung nicht hinzu. Das Gegenlesen des Sicherheitskerns bleibt eine Empfehlung ohne Auftrag. |
| Aussperren durch verlorene Faktoren oder durch gezielte Fehlversuche eines Angreifers | Wiederherstellungscodes, zwei Faktoren je Nutzer, Zurücksetzen durch den Administrator, Notfallbefehl auf dem Server. Der Passkey-Login ist vom Konto-Limit für Passwörter getrennt. |
| `django-allauth` ist eine zentrale Abhängigkeit mit sehr häufigen Sicherheits-Releases | Nur vier Teile installieren, Version festschreiben, Meldungen abonnieren, gegen Vorabversionen von Django 6.2 testen. |
| Argon2id mit 64 MiB kann auf schwacher ARM-Hardware über eine Sekunde dauern | Vorab-Test S2, Kalibrierbefehl, Sperre mit Wartegrenze, schwere Aufgaben im Dienst `worker` nacheinander. |
| Mit fremdem Proxy oder alten Endgeräten wird unbemerkt klassisch verbunden | Tägliche TLS-Prüfung mit Warnung in der Adminfläche, strenger Modus als Option. |
| Der Datenbank-Cache schreibt in der Transaktion der Anfrage; bei einem Abbruch werden Zähler der Ratenbegrenzung zurückgerollt | Test, dass Fehlversuche gezählt werden; falls nötig eine eigene Datenbankverbindung für den Zwischenspeicher außerhalb der Anfrage-Transaktion. |
| Die Sitzungsliste speichert für aktive Sitzungen die volle IP-Adresse; der Auftraggeber hat dem am 23.12.2026 zugestimmt (Entscheidung 9 in 07). Ob das datenschutzrechtlich zulässig ist, ist ohne Datenschutzberatung offen | Speicherung nur für die Lebensdauer der Sitzung, gekürzte Adressen im Protokoll der Sicherheitsereignisse. Der Betreiber bewertet die Frage selbst; das steht bei den Betreiberpflichten in Dokument 07 (offene Datenschutzfragen selbst bewerten). |

Nicht geprüft oder unbelegt ist Folgendes:

- Es wurde kein Code ausgeführt und nichts gemessen. Alle Zeit- und Speicherangaben zu Argon2 sind Annahmen.
- Die Seiten `www.djangoproject.com` und `docs.allauth.org` waren bei der Recherche nicht direkt abrufbar. Die Support-Daten von Django stammen aus Suchtreffern der Download-Seite, die Angaben zu `django-allauth` aus dem Quellpaket 65.23.3 samt mitgelieferter Dokumentation.
- Für Django 6.2 ist nur „erwartet April 2027“ belegt; Termine der Vorabversionen wurden nicht gefunden. `django-allauth` 65.23.3 deklariert Django 6.2 noch nicht.
- Fertige Binärpakete für x86-64 und ARM64 wurden am 22.12.2026 für Python 3.15 geprüft, für die Basis 3.14 nicht eigens.
- Ob der Passkey-Login in `django-allauth` die zweite Stufe überspringt, wurde nicht im Quelltext verfolgt. Das Verhalten der Browser bei WebAuthn mit interner Zertifizierungsstelle ist nur aus zweiter Hand bekannt und wird vor M1 nicht geprüft, weil Vorab-Test S6 entfällt.
- Die TLS-Varianten B, C und D sind in Version 1.0 keine geprüften Wege. Dass Passkeys im Regelfall ohne Zusatzschritt funktionieren, ist eine Erwartung, die Vorab-Test S5 prüft. Dass der Hostname mit dem Zertifikat in öffentlichen Zertifikatsverzeichnissen steht, ist eigenes Wissen ohne Beleg.
- GitHub Actions und Dependabot sind vorgesehen, nicht erprobt.
- Die Zuordnung des Rechts „Inhalte einsehen“ zur Rolle Verwalter ist eine Festlegung der Planung im Sinn von Entscheidung 10 in 07; der Auftraggeber kann sie ändern.
- Die Standardgruppen von Caddy wurden im Hauptzweig gelesen, nicht in einem Stand 2.11.x; die Versionshinweise zu 2.11.x wurden nicht gelesen.
- Die OpenSSL-Version im Basis-Image (erwartet 3.5.x) ist ungeprüft. Der Wortlaut der `openssl`-Ausgabe stammt aus einer einzelnen Quelle, und einzelne Distributionen zeigen die Gruppe nicht an. Dass ausgehende Verbindungen der App die Hybridgruppe aushandeln, wenn die Gegenstelle sie anbietet, ist unbelegt.
- Ungetestet ist, ob Djangos Adminfläche unter der strengen Content Security Policy vollständig funktioniert und wie sich der Datenbank-Cache bei gleichzeitigen Zugriffen verhält. Unbelegt ist, dass `argon2-cffi` während des Hashens andere Threads desselben Prozesses weiterlaufen lässt.
- Wortlaut und Abschnittsnummern von NIST SP 800-63B-4, insbesondere die Grenze von 100 Fehlversuchen, und der OWASP-Leitfäden wurden nicht im Volltext gelesen.
- Noch nicht ausgearbeitet ist, wie das Notfallblatt von der Kommandozeile auf Papier gelangt, ohne dauerhaft auf dem Server zu liegen.
- Datenschutzrechtlich ungeklärt sind die Speicherdauer der protokollierten Sicherheitsereignisse und die Frage, ob aktive Sitzungen die volle IP-Adresse speichern dürfen. Eine Datenschutzberatung wird nach der Entscheidung vom 22.12.2026 vorerst nicht beauftragt; beides wird ohne Bestätigung gebaut. Die Speicherdauer ist deshalb ein Vorschlag mit dem Kennzeichen „nicht datenschutzrechtlich bestätigt“; in der Oberfläche lässt er sich nur verlängern, und eine Verkürzung unter den Vorschlag gibt es nur über einen protokollierten Befehl auf der Kommandozeile mit Grund (Dokument 02). Beide Punkte bleiben als Risiko und als Hinweis an den Betreiber offen.

## Quellen

1. [NIST: Post-Quanten-Standards][1]
2. [Forschung zu Quantenangriffen auf speicherharte Funktionen][2]
3. [RFC 9106: Argon2][3]
4. [RFC 10024: hybrider Schlüsselaustausch für TLS 1.3][4]
5. [Schweizer NCSC: Technologiebetrachtung Quantencomputer und symmetrische Verfahren][5]
6. [age 1.3.0: Dateiverschlüsselung][6]
7. [Django: Download-Seite mit unterstützten Versionen][7]
8. [Django 6.2: Versionshinweise (in Entwicklung)][8]
9. [Django 6.1.4: Versionshinweise][9]
10. [django-allauth 65.23.3: Quellpaket mit Dokumentation und Änderungsprotokoll][10]
11. [WeasyPrint CVE-2026-55073][11]
12. [Row-Level-Security für Mandanten: Fallen bei Kontext und Rollen][12]
13. [Django 6.1.x: Passwort-Hasher, Quelltext][13]
14. [OWASP: Password Storage Cheat Sheet][14]
15. [NIST SP 800-63B-4: Authentifikatoren und Passwortregeln][15]
16. [web.dev: RP ID bei WebAuthn][16]
17. [Django 6.1.x: Datenbank-Sitzungsablage, Quelltext][17]
18. [Caddy: Standardkurven, Quelltext][18]
19. [Prüfung auf Post-Quanten-TLS mit openssl s_client][19]
20. [Caddy: TLS-Platzhalter, Quelltext][20]
21. [Python 3.15: Neuerungen, Quelltext der Dokumentation][21]

[1]: https://csrc.nist.gov/projects/post-quantum-cryptography/publications
[2]: https://arxiv.org/pdf/2110.04191
[3]: https://www.rfc-editor.org/rfc/rfc9106
[4]: https://datatracker.ietf.org/doc/rfc10024/
[5]: https://ncsc.admin.ch/dam/ncsc/de/dokumente/dokumentation/technologiebetrachtungen/Technologiebetrachtung-QCPQC-DE.pdf.download.pdf/Technologiebetrachtung-QCPQC-DE.pdf
[6]: https://pkg.go.dev/filippo.io/age@v1.3.0
[7]: https://www.djangoproject.com/download/
[8]: https://docs.djangoproject.com/en/dev/releases/6.2/
[9]: https://docs.djangoproject.com/en/stable/releases/6.1.4
[10]: https://files.pythonhosted.org/packages/d5/4e/016e0c411f191f40d981c3018fbe2248c35541e9e81966307222cb18c60c/django_allauth-65.23.3.tar.gz
[11]: https://advisories.gitlab.com/pypi/weasyprint/CVE-2026-55073/
[12]: https://encore.dev/articles/postgres-row-level-security-multi-tenant
[13]: https://raw.githubusercontent.com/django/django/stable/6.1.x/django/contrib/auth/hashers.py
[14]: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
[15]: https://pages.nist.gov/800-63-4/sp800-63b/authenticators
[16]: https://web.dev/articles/webauthn-rp-id
[17]: https://raw.githubusercontent.com/django/django/stable/6.1.x/django/contrib/sessions/backends/db.py
[18]: https://raw.githubusercontent.com/caddyserver/caddy/master/modules/caddytls/values.go
[19]: https://apidog.com/blog/is-your-api-post-quantum-ready/
[20]: https://raw.githubusercontent.com/caddyserver/caddy/master/modules/caddyhttp/replacer.go
[21]: https://raw.githubusercontent.com/python/cpython/3.15/Doc/whatsnew/3.15.rst
