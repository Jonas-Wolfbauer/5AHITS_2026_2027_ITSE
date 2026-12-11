---
title: "Incident Report: *sshole (CVE-2026-123158)"
lang: de
---

<style>
  /* Pink accent of the PDF; only for this page, the repo keeps its theme */
  .markdown-body h1, .markdown-body h2, .markdown-body h3, h1, h2, h3 { color: #c2185b; }
  .markdown-body a, a { color: #c2185b; }
  .markdown-body a:hover, a:hover { color: #880e4f; }
  .markdown-body table th, table th { background: #fce4ec; }
  .markdown-body h1, .markdown-body h2 { border-bottom-color: #f8bbd0; }
</style>

# Incident Report: \*sshole (CVE-2026-123158)

- **Team:** Wolfbauer Jonas, Schmid Cedric
- **Klasse:** 5AHITS
- **Fach:** ITSE (Theorie), Incident Briefing
- **Stand:** 11.12.2026

[Report als PDF herunterladen](sshole-incident-report.pdf)

## 1. Zusammenfassung

\*sshole (CVE-2026-123158) ist eine Lücke in OpenSSH, über die sich Angreifer ohne Kenntnis eines Passworts per SSH an Konten anmelden können, die eigentlich gar kein Passwort haben. Betroffen sind Linux-Systeme mit der C-Bibliothek musl, auf denen sshd ohne PAM läuft, also vor allem Alpine Linux in der Standardkonfiguration. Ein Passwort mit 257 bis 1024 Byte bringt die Hash-Funktion von musl zum Abbruch; ihr Fehlerwert `*` ist zufällig genau der Wert, der bei solchen Konten in `/etc/shadow` steht, und sshd wertet die Gleichheit als erfolgreiche Anmeldung. Die Lücke steckte seit OpenSSH 7.3 (2016) im Code und wurde am 5. November 2026 mit OpenSSH 10.6p2 geschlossen. Schon in den Tagen danach wurde sie aktiv ausgenutzt; die US-Behörde CISA nahm sie am 9. November 2026 in ihren Katalog ausgenutzter Schwachstellen auf.

## 2. Timeline

| Datum | Ereignis |
|---|---|
| ca. 1980 | In der Passwortdatei von BSD Unix steht beim Account `daemon` ein `*`. Daraus entsteht die Konvention: `*` = Passwort-Login unmöglich. |
| 2012 | musl begrenzt Passwörter für SHA-crypt auf 256 Byte und gibt bei Fehlern den String `*` zurück. |
| August 2016 | OpenSSH 7.3 behebt CVE-2016-6210 (Erraten von Benutzernamen über die Antwortzeit), indem sshd für Konten ohne brauchbares Salt das Salt eines echten Kontos leiht. Ab hier ist die Lücke im Code. |
| 2022 | Alpine Linux 3.16 setzt das Passwortfeld von `root` auf `*`, damit der Key-Login ohne PAM funktioniert. |
| Ende Okt./Anfang Nov. 2026 | Özgün Kültekin (Wakefield) findet die Lücke mithilfe von KI-Agenten und meldet sie. |
| 05.11.2026 | OpenSSH 10.6p2 und gepatchte Alpine-Pakete für alle Branches ab 3.16 erscheinen; die CVE wird veröffentlicht. Rund vier Stunden später ist Exploit-Code öffentlich, erste Angriffsversuche folgen am selben Tag. |
| 06.11.2026 | Previdian meldet Angriffsversuche weniger als neun Stunden nach Veröffentlichung der CVE und Root-Zugriff auf einem Honeypot. |
| 07.11.2026, 00:46 UTC | GreyNoise verzeichnet die erste erfolgreiche Ausnutzung, etwa 40 Stunden nach dem Fix. |
| 09.11.2026 | CISA nimmt CVE-2026-123158 in den Known-Exploited-Vulnerabilities-Katalog auf, Frist für US-Bundesbehörden: 12.11.2026. |
| 09.11.2026 | musl-Maintainer Rich Felker kündigt an, dass musl 1.2.7 wahrscheinlich auf die Fehlerwerte `*0`/`*1` umstellt. |

## 3. Betroffene Organisation und Systeme

Es gibt keine einzelne betroffene Organisation. Betroffen ist eine Kombination aus Software und Konfiguration, die vor allem in Containern, Cloud-Images und Embedded-Geräten vorkommt.

**Betroffen, wenn alle Bedingungen gleichzeitig erfüllt sind:**

- Linux mit musl statt glibc: Alpine Linux, OpenWrt, Buildroot, Yocto
- OpenSSH 7.3 bis 10.6p1 als SSH-Server (nicht Dropbear, den z. B. OpenWrt standardmäßig nutzt)
- sshd prüft Passwörter selbst, ohne PAM (bei Alpine Standard)
- Passwort-Login ist aktiviert (`PasswordAuthentication yes`, Standard)
- das Zielkonto hat genau `*` im Passwortfeld von `/etc/shadow`
- mindestens ein anderes Konto hat ein echtes SHA-crypt-Passwort (`$5$`/`$6$`), dessen Salt sshd leiht

**Nicht betroffen:** Debian, Ubuntu, Fedora, RHEL und andere glibc-Systeme, sshd mit PAM, Systeme mit `PasswordAuthentication no` (bei SSHD).

**Kritisch:** Die offiziellen Alpine-Cloud-Images (tiny-cloud, 3.18.11 bis 3.24.3) haben einen Standardbenutzer `alpine` mit `*` im Passwortfeld und `doas`-Rechten (wie `sudo`, aber auf Alpine) ohne Passwortabfrage. Beim ersten Start sind sie noch nicht angreifbar, weil kein Konto mit echtem Passwort existiert. Sobald ein Administrator für irgendein Konto ein Passwort setzt, führt ein Login als `alpine` mit einem Befehl zu Root-Rechten.

## 4. Angriffsvektor und ausgenutzte Schwachstelle

**CVE:** CVE-2026-123158, CVSS 3.1: 8.1 (hoch). Ausnutzbar über das Netz, ohne Vorab-Rechte und ohne Mitwirkung eines Benutzers.

Die Lücke entsteht aus drei Entscheidungen, die jede für sich vernünftig waren:

1. **Der Stern in `/etc/shadow`.** Ein echter Passwort-Hash beginnt mit `$` und ist lang und kann nie `*` sein. Deshalb kennzeichnet `*` Konten, bei denen ein Passwort-Login unmöglich sein soll, etwa reine SSH-Key-Konten oder System-Konten.
2. **Das geliehene Salt in sshd (2016).** Damit die Antwortzeit nicht verrät, ob es einen Benutzer gibt, rechnet sshd auch bei Konten ohne brauchbares Salt einen Hash und leiht sich dafür das Salt eines echten Kontos. Ein einzelner Stern ist kein brauchbares Salt, also läuft auch für `*`-Konten eine Hash-Berechnung.
3. **Der Fehlerwert von musl (2012).** Zum Schutz vor Überlastung verarbeitet musl bei SHA-crypt höchstens 256 Byte. Bei längeren Eingaben bricht `crypt()` ab und gibt als Fehlerwert den String `*` zurück.

**Ablauf des Angriffs:**

```text
Zielkonto hat * in /etc/shadow
  → sshd leiht das $6$-Salt eines anderen Kontos
  → Angreifer sendet ein Passwort mit 257–1024 Byte
  → musl bricht ab und liefert "*"
  → sshd vergleicht "*" mit "*" → gleich → Anmeldung erfolgreich
```

Es wird keine Verschlüsselung gebrochen und kein Passwort erraten. Der Angriff braucht eine einzige Verbindung und gelingt jedes Mal. Der Angreifer muss nur einen Benutzernamen kennen, was bei Standardnamen wie `alpine` kein Hindernis ist.

## 5. Täter und Motiv

Die Lücke selbst wurde nicht durch einen Angriff bekannt, sondern von einem Sicherheitsforscher gefunden und gemeldet: Özgün Kültekin von Wakefield, der sie „\*sshole“ nannte und auf sshhole.com beschreibt.

Nach der Veröffentlichung nutzten unbekannte Angreifer die Lücke aus. Die beobachteten Aktivitäten deuten auf opportunistische, automatisierte Angriffe hin, nicht auf gezielte Angriffe auf bestimmte Organisationen:

- watchTowr brachte die beobachteten Angriffe mit Botnetzen und Cryptomining in Verbindung.
- GreyNoise zählte 16 erfolgreiche Angriffsketten von sechs IP-Adressen, Previdian 20 Versuche von 13 IP-Adressen aus neun Ländern.

Eine Zuordnung zu einer bestimmten Gruppe gibt es in den Quellen nicht.

## 6. Auswirkungen

Konkrete Schäden bei namentlich genannten Organisationen oder finanzielle Zahlen sind in den Quellen nicht dokumentiert. Belegt ist, was Angreifer nach erfolgreichem Login taten:

- **Erkundung:** Befehle wie `id`, `uname` und `hostname`, Untersuchung von Containern und Abfragen der Cloud-Metadaten-Dienste
- **Zugangsdaten:** Versuche, Passwort-Hashes und die SSH-Keys von root auszulesen
- **Persistenz:** Einträge in `authorized_keys`, damit der Zugang auch nach einem Patch bestehen bleibt
- **Schadsoftware:** In einem Fall erlangte ein Angreifer Root-Rechte und installierte „TAC Agent“, ein Python-Programm zur Fernsteuerung, abgesichert durch einen Autostart-Dienst

Wer betroffen war, muss das System auch nach dem Update als kompromittiert betrachten: Ein in `authorized_keys` eingetragener Schlüssel funktioniert unabhängig von der Lücke weiter.

## 7. Reaktion und Behebung

- **OpenSSH 10.6p2 (05.11.2026):** sshd vergleicht nur noch, wenn der gespeicherte Hash mindestens vier Zeichen lang ist (`MIN_PASSWORD_HASH_LEN`). `*`, `!` oder `x` können damit nie mehr passen. OpenSSH sieht die Ursache außerhalb von sshd, fängt sie aber dort ab, weil sie über sshd ausnutzbar ist.
- **Alpine Linux:** gepatchte Pakete am selben Tag für alle Branches ab 3.16, auch für nicht mehr unterstützte.
- **Sofortmaßnahme:** OpenSSH-Entwickler Damien Miller und das Alpine-Team rieten, den Passwort-Login sofort abzuschalten (`PasswordAuthentication no`) oder SSH vorübergehend zu deaktivieren.
- **musl:** Maintainer Rich Felker sieht keinen Fehler in musl, sondern eine falsche Verwendung durch den Aufrufer. Trotzdem soll musl 1.2.7 wahrscheinlich die Fehlerwerte `*0`/`*1` von libxcrypt übernehmen, die nie mit einem einzelnen Stern verwechselt werden können.
- **CISA:** Aufnahme in den KEV-Katalog am 09.11.2026 mit Frist bis 12.11.2026.

**Prüfung des eigenen Systems:**

```bash
# Konten mit genau "*"
awk -F: '$2=="*" {print $1}' /etc/shadow

# Konten mit echter Login-Shell
awk -F: '$7 !~ /nologin|false/ {print $1}' /etc/passwd

# Ist der Passwort-Login aktiv?
sshd -T | grep -i passwordauthentication
```

Kritisch sind Konten, die in den ersten beiden Listen vorkommen. In den Logs sollte nach `Accepted password` bei solchen Konten gesucht werden.

## 8. Lessons Learned und Gegenmaßnahmen

- **Fehlerwerte dürfen nie wie gültige Daten aussehen.** musl wählte `*`, weil es nie ein Hash sein kann, und übersah, dass `*` in `/etc/shadow` eine Bedeutung hat.
- **Rückgabewerte prüfen statt blind vergleichen.** sshd hat nicht unterschieden, ob `crypt()` einen Hash oder einen Fehler geliefert hat.
- **Ein Fix kann eine neue Lücke öffnen.** Der Schutz gegen das Erraten von Benutzernamen von 2016 hat die Lücke von 2026 erst möglich gemacht.
- **Absichtliche Eingaben testen.** Kein Benutzer tippt aus Versehen 300 Zeichen, ein Angreifer schon.
- **Defense in Depth:** keine Login-Shell für Dienst-Konten, `PermitRootLogin` nicht lockern, keine `doas`/`sudo`-Rechte ohne Passwort, wo möglich nur Key-Login.
- **Container regelmäßig neu bauen:** Ein Paket-Update im laufenden Container ersetzt kein neues Image, und sshd muss nach dem Update neu gestartet werden.
- **Geschwindigkeit:** Zwischen Fix und erstem erfolgreichen Angriff lagen keine zwei Tage. Patches für erreichbare Dienste müssen deshalb innerhalb von Stunden eingespielt werden, nicht Wochen.

## Testfragen

**Frage 1: Warum funktioniert bei SSHole ein Login auf ein Konto mit `*` im Passwortfeld?**

Bei einem Passwort über 256 Byte bricht `crypt()` von musl ab und gibt `*` als Fehlerwert zurück. sshd vergleicht dieses Ergebnis mit dem gespeicherten Wert `*`, beide sind gleich, und die Anmeldung gilt als erfolgreich.

**Frage 2: Welche Systeme sind nicht betroffen, und warum?**

Systeme mit glibc (z. B. Debian, Ubuntu), weil deren `crypt()` im Fehlerfall `*0` bzw. früher `NULL` liefert, sowie Systeme, auf denen sshd Passwörter über PAM prüft, weil dann der betroffene Codepfad in sshd gar nicht läuft.

**Frage 3: Was ist die schnellste Gegenmaßnahme, wenn ein Update nicht sofort möglich ist?**

Den Passwort-Login abschalten (`PasswordAuthentication no`) und sshd neu starten. Ohne Passwort-Login gibt es keinen Angriffsweg.

## Quellen

- Özgün Kültekin (Wakefield): [\*sshole](https://sshhole.com/)
- [OpenSSH Release Notes 10.6p2](https://www.openssh.org/releasenotes.html#10.6p2)
- [oss-security, Solar Designer zu musl (16.11.2026)](https://seclists.org/oss-sec/2026/q4/717)
- [musl-Mailingliste, Rich Felker zu den Fehlerwerten](https://www.openwall.com/lists/musl/2026/11/09/5)
- [Red Hat, CVE-2026-123158](https://access.redhat.com/security/cve/CVE-2026-123158)
- [NVD, CVE-2016-6210](https://nvd.nist.gov/vuln/detail/CVE-2016-6210)
- [TuxCare, technische Analyse](https://tuxcare.com/blog/the-ssh-authentication-bypass-that-lived-between-openssh-and-musl-cve-2026-123158/)
- [CSO Online](https://www.csoonline.com/article/4245407/open-ssh-flaw-lets-attackers-access-password-disabled-accounts-on-some-linux-systems.html)
- [BleepingComputer, Ausnutzung (09.11.2026)](https://www.bleepingcomputer.com/news/security/hackers-exploit-sshole-openssh-flaw-to-breach-linux-systems/)
- [Help Net Security, Ausnutzung (06.11.2026)](https://www.helpnetsecurity.com/2026/11/06/openssh-sshole-cve-2026-123158-exploitation/)
- [StepSecurity, Alpine-Cloud-Images](https://www.stepsecurity.io/blog/cve-2026-123158-sshhole-openssh-musl-password-bypass)
- [SmartScope, CISA-KEV-Aufnahme](https://smartscope.blog/en/blog/openssh-cisa-adds-password-authentication-bypass-cve-2026-2026/)
- [The Register](https://www.theregister.com/a/5307910)

## KI-Unterstützung

Anteil der KI-Unterstützung: 40 % (inhaltliche Korrektur, Redesign)

Verwendetes Modell: Claude Opus 5.5 (Anthropic)
