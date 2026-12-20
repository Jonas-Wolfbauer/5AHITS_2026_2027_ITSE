| Kategorie | Wert |
| ---- | ---- |
| Klasse | 5AHITS |
| Verfasser | Cedric Schmid, Matthias Chen, Samuel Hager, Jonas Wolfbauer |
| Abgabedatum | 20.12.2026 |
| Fach | ITSE (Übungen) |
| Übung | 03 HTL Attack Szenario |
| Link | [https://www.franzmatejka.at/htl/doc/ITSI_5/itsi5-lecture/05_sqli_task_tracker.html](https://www.franzmatejka.at/htl/doc/ITSI_5/itsi5-lab/03_attack_scenario.html) |

# Gruppe und Aufgabenverteilung

Das Projekt ist ein kontrollierter harmloser Angriff auf schulische Medientechnik. Umgesetzt von 4 Schülern der 5AHITS.

| Mitglied        | Schwerpunkt                        |
| --------------- | ---------------------------------- |
| Cedric Schmid   | Raspberri Pi, Software             |
| Samuel Hager    | Architektur, Recherche             |
| Matthias Chen   | Netzwerk, Patrouille, Software     |
| Jonas Wolfbauer | Patrouille, Software, Raspberry Pi |

# Idee und Hintergrund

## Szenario

Ziel des Projekts war ein kontrollierter, harmloser Angriff auf die Mediengeräte der Schule: Über das (IoT) WLAN sollte sich auf Apple TVs in Klassenräumen ein Video abspielen lassen. Bewusst gewählt wurde AirPlay auf Apple TV, weil der Effekt sichtbar, aber ohne Folgen ist. Es wird ein Video gezeigt, nichts wird verändert, gelöscht oder ausgelesen.

Die Wirkung tritt nur unter bestimmten Umständen ein: Der Beamer des Raums muss eingeschaltet und der Apple TV als HDMI Quelle aktiv sein. Betroffen waren ausschließlich Apple TVs bzw. Klassen im 3. Stock, wo es keine andere Medientechnik gibt.

## Zielgruppe

Vierten und fünften Klassen bzw. Dritter Stock, da nur diese Klassenzimmer mit einem Apple TV ausgestattet sind.

## Bezug zu realen Angriffen

Technisch gesehen ist das Projekt kein Exploit oder Phishing Angriff. Wir missbrauchen eine absichtliche offene Funktion (AirPlay). Fachlicht nennt man das "unauthorized content injection". Die Geräte hängen schließlich offen und sind für jeden verfügbar zum Streamen. Unser Programm gibt sich als AirPlay Client an und sendet an alle verfügbaren Empfänger.

Dieselbe Grundvoraussetzung (Angreifer und Gerät im selben Netz) steht am Anfang auch schwerwiegender realer Angriffe:

- **AirBorne (Oligo Security, 2025):** Die Sicherheitsfirma Oligo meldete 23 Schwachstellen (17 mit CVE) im AirPlay-Protokoll und im AirPlay-SDK, das Dritthersteller für ihre Geräte verwenden. Zwei davon erlauben Remote Code Execution ohne Nutzerinteraktion (CVE-2025-24252, CVE-2025-24132), eine weitere umgeht die Bestätigungsabfrage beim Verbinden (CVE-2025-24206). Einige Varianten sind „wormable“, können sich also im Netz selbst weiterverbreiten. Apple hat die Lücken nach verantwortungsvoller Offenlegung geschlossen, Drittgeräte hängen von Firmware-Updates ab.
- **Gemeinsamer Nenner:** Ob harmloses Projekt oder RCE: beides beginnt damit, dass ein AirPlay-Empfänger im selben Netz offen erreichbar ist. Der Unterschied liegt in der Konfiguration des Empfängers und in der Netztrennung, nicht im Prinzip des Zugriffs.

Unser Projekt befindet sich eher auf der unteren Skala dieser Angriffe.

# Ethischer Rahmen

## Auftrag und Freigabe

Das Projekt wurde von Dipl-Ing. Franz Matejka und  Dipl.-Ing (FH) Dipl.-Ing. Christian Probst im Fach ITSE abgesegnet und freigegeben. Die Wahl des Ziels fiel bewusst auf Apple TV, weil ein eingespieltes Video sichtbar aber dafür harmlos ist: es werden keine Daten geändert, keine Daten gespeichert / abgeflossen, keine Schäden verursacht.

## Eigene Regeln

Selbst gesetzte Grenzen:

- Nur Videoinhalt, nichts Beleidigendes, nichts Schockierendes, nichts diskriminierendes
- Keine Zugangsdaten, IPs oder Gerätekennungen weitergeben

# Umsetzung

## Architektur des Systems

Das Programm läuft auf einem Raspberry Pi 5 im IoT WLAN Netz und spricht die Apple TVs über Apple's Protokoll (AirPlay) an. Grundlage ist die Python-Bibliothek `pyatv`.
``pyatv`` ist eine Python Bibiliothek, die von sich aus Apple TVs mit AirPlay ansprechen kann. Es ist sozusagen ein kompatibler Client. Einige Faktoren haben ``pyatv`` verlockend gemacht:

- Eingebauter AirPlay Geräte Scan
- ``atvremote`` ist ein Kommandozeilen Tool der Bibiolthek - dadurch kann man Apple Geräte via Kommandozeile ansprechen anstatt manuell mit einem Python Objekt arbeiten zu müssen.
- Abspielen von URLs und Videos möglich

Aufbau:

- **Geräteerkennung per Unicast-Scan:**
  Das Schulnetz hat mDNS (Multicast DNS) abgeschaltet. Der integrierte Scan findet daher nichts. Stattdessen fragt das Programm bekannte IP-Adressen einzeln direkt ab (`nmap` Scan des Subnets).

**Beispielhafter ``nmap`` Ausschnitt**
```bash
nmap -sn 172.17.0.0/16:  
  
Starting Nmap 7.80 ( [https://nmap.org](https://nmap.org "https://nmap.org/") ) at 2026-11-20 13:50 W. Europe Standard Time    
Nmap scan report for 172.17.0.1    
Host is up (0.044s latency).    
MAC Address: <redacted> (Fortinet)    
Nmap scan report for 172.17.1.1    
Host is up (0.042s latency).    
MAC Address: <redacted> (Unknown)    
Nmap scan report for 172.17.1.2    
Host is up (0.011s latency).    
MAC Address: <redacted> (Unknown)    
Nmap scan report for 172.17.1.3    
Host is up (0.046s latency).    
...
```

**Spezifischer Scan nach Apple AirPlay Ports**
```bash
#!/bin/bash  
sudo nmap -n -sS -p 7000,8008,8009 --open -T4 --min-rate 1000 \  
  172.17.0.0/16 -oG scan.gnmap > /dev/null  
  
echo "AirPlay / Apple TV"  
for ip in $(grep '7000/open' scan.gnmap | awk '{print $2}'); do  
  echo "$ip  $(curl -s -m 3 -I http://$ip:7000 | grep -i '^Server')"  
done
```

**Output**
```bash
AirPlay / Apple TV    
<redacted> Server: AirTunes/1005.13.2    
<redacted> Server: AirTunes/1005.13.2    
<redacted> Server: AirTunes/1005.13.2    
<redacted> Server: AirTunes/1005.13.2    
...
```

- **Geräteliste:**
  Apple TVs werden einzeln per Befehl `add <IP>` aufgenommen. Das Programm (basierend auf ``pyatv`` holt dabei Name, Modell und Identifier (meist eine MAC Adresse) und speichert sie in einer lokalen Liste (`devices.json`). Neue Geräte lassen sich problemlos ergänzen.
- **Pairing:**
  Beim Aufnehmen koppelt sich das Programm einmalig mit einem Apple TV. Dazu zeigt das Gerät eine PIN am Bildschirm. Dieses ist nur beim initialien Pairing nötig. Danach liegen die Zugangsdaten dauerhaft lokal (`~/.pyatv.conf`)
- **Steuerung:**
  Befehle `play <Ziel/all> <URL/Datei>`, `stop` und `off`. Das Programm weckt das Gerät bei Bedarf auf (`turn_on`) und spielt ein Video von einer URL oder einer lokalen Datei ab. Bei lokalen Dateien startet pyatv dafür selbst einen kleinen Webserver auf dem Pi.
- **Mehrere Geräte gleichzeitig:** Für `all` startet das Programm **einen eigenen Prozess pro Gerät**, damit jedes Apple TV eine eigene AirPlay-Sitzung bekommt (Warum siehe weiter unten).



## Probleme, Lösungen und Workarounds

| Problem                                                | Ursache                                                                                                                                           | Lösung                                                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Normaler AirPlay-Scan findet kein Gerät                | mDNS/Multicast im Schulnetz abgeschaltet                                                                                                          | nmap Scan und manuelle IP Eingabe                                                            |
| `play_url` scheitert mit `AuthenticationError`         | Bekannter Kompatibilitäts-Bug von pyatv 0.18.0 unter tvOS 26/27: `GET /playback-info` antwortet mit `403`, der Apple TV fordert das Medium nie an | pyatv aus dem offenen Pull Request #2846 verwenden, auf einen getesteten Commit festgenagelt |
| Pairing bricht mit `TypeError` ab                      | Abhängigkeit `srptools` 2.0.0 inkompatibel                                                                                                        | Version auf `srptools<2` begrenzt                                                            |
| Google-Beispielvideo lädt endlos                       | Test-URL liefert `403`, nicht pyatv                                                                                                               | Erreichbare URL bzw. lokale Datei; das Programm prüft lokale Pfade jetzt selbst              |
| Bei `play all` spielt nur ein Gerät, die anderen laden | pyatv-Fork hält Sitzungs-ID und Header modulweit; alle Verbindungen in einem Prozess teilen sich eine Sitzung                                     | Ein eigener Prozess pro Gerät                                                                |

## ChromeCast
Ursprünglich war geplant auch ChromeCast Geräte zu übernehmen - ursprünglich wurde die Idee aus Zeitgründen verworfen. Bei einem Durchgang jeder Klasse haben wir jedoch herausgefunden, dass es nur einen ChromeCast gegeben hätte - ein Aufwand der sich unserer Meinung nach nicht gelohnt hätte.

# Durchführung

Ein zentrales Python Skript. Auf Basis von ``uv`` statt ``pip`` (moderner). Um das ganze überhaupt zu ermöglichen, haben wir einen Nachmittag geopfert, in jedem Klassen Raum das Script einmal mit jedem Geröt zu pairen.
# Ergebnisse

- Alle aufgenommenen Apple TVs ließen sich einzeln zuverlässig ansteuern. (Aufwecken, Video per URL bzw. lokale Datei, Stoppen)
- Das gleichzeitige Bespielen mehrerer Geräte funktioniert über je einen Prozess pro Gerät.
- Das Einschalten aus dem Ruhemodus funktioniert.

Die Umstände eines erfolgreichen "Angriffs" sind sehr spezifisch. Wir haben ein YouTube Video gedownloaded und dies zufällig *mehrfach* zufällig im Laufe verschiedener Schultage abgespielt. Leider war es uns nicht möglich zu überprüfen, ob der Angriff gelungen ist, da wir selbst zu Unterrichtszeiten Inhalte abgespielt haben.

Anbei unser AI refactored Script. Unter dem Refactoring versteht sich das korrekte Parsen von Werten oder das Abbrechen bzw. Starten von mehreren gleichzeitigen Streams (``pyatv`` hat Probleme beim Streamen an mehrere Endpunkte).
```python
"""Control Apple TVs over AirPlay: add devices, wake them up and play media."""

import argparse
import asyncio
import json
from dataclasses import asdict, dataclass
from pathlib import Path

import pyatv
from pyatv.const import Protocol
from pyatv.interface import BaseConfig
from pyatv.storage.file_storage import FileStorage

# Device list lives next to this script; credentials stay in ~/.pyatv.conf
DEVICES_FILE = Path(__file__).with_name("devices.json")
SCAN_TIMEOUT = 5


@dataclass
class Device:
    """An Apple TV known to this tool.

    Attributes
    ----------
    identifier : str
        Stable pyatv identifier, used to match stored credentials.
    name : str
        Device name as reported by the Apple TV.
    ip : str
        IPv4 address used for the unicast scan.
    """

    identifier: str
    name: str
    ip: str


def load_devices() -> list[Device]:
    """Read the device list from ``DEVICES_FILE``.

    Returns
    -------
    list[Device]
        All known devices; empty if the file does not exist yet.
    """
    # TODO (E3): read JSON, turn each dict into a Device
    raise NotImplementedError


def save_devices(devices: list[Device]) -> None:
    """Write the device list to ``DEVICES_FILE``.

    Parameters
    ----------
    devices : list[Device]
        Complete list to store; replaces the file content.
    """
    # TODO (E3): asdict() turns a Device into a dict for json.dump
    raise NotImplementedError


async def find_device(
    ip: str,
    loop: asyncio.AbstractEventLoop,
    storage: FileStorage | None = None,
) -> BaseConfig | None:
    """Ask a single IP for an AirPlay device (unicast scan).

    Parameters
    ----------
    ip : str
        Address to query.
    loop : asyncio.AbstractEventLoop
        Running event loop.
    storage : FileStorage | None
        Credential storage; pass it when connecting, leave it out for display.

    Returns
    -------
    BaseConfig | None
        Device configuration, or None if nothing answered.
    """
    # TODO (E2): pyatv.scan(loop, hosts=[ip], timeout=SCAN_TIMEOUT, storage=storage)
    raise NotImplementedError


def print_device(config: BaseConfig) -> None:
    """Print name, address, model, identifier and services of a device.

    Parameters
    ----------
    config : BaseConfig
        Configuration returned by ``find_device``.
    """
    # TODO (E2): never print credentials — only protocol and port per service
    raise NotImplementedError


async def pair_airplay(
    config: BaseConfig,
    loop: asyncio.AbstractEventLoop,
    storage: FileStorage,
) -> bool:
    """Pair the AirPlay protocol, asking the user for the on-screen PIN.

    Parameters
    ----------
    config : BaseConfig
        Device to pair with.
    loop : asyncio.AbstractEventLoop
        Running event loop.
    storage : FileStorage
        Storage that receives the new credentials.

    Returns
    -------
    bool
        True if pairing succeeded.
    """
    # TODO (E3): pyatv.pair -> begin -> pin -> finish -> has_paired, close in finally.
    # input() blocks the event loop, so read the PIN via asyncio.to_thread(input, ...)
    raise NotImplementedError


async def add(ip: str) -> int:
    """Scan, show and pair a device, then store it in the device list.

    Parameters
    ----------
    ip : str
        Address of the Apple TV; it must be switched on to show the PIN.

    Returns
    -------
    int
        Exit code, 0 on success.
    """
    # TODO (E3): find_device -> print_device -> pair_airplay -> storage.save()
    # -> add or update the entry in devices.json (same identifier = update IP)
    raise NotImplementedError


async def play_on(
    device: Device,
    media: str,
    loop: asyncio.AbstractEventLoop,
    storage: FileStorage,
) -> None:
    """Wake one device and play a URL or local file on it.

    Parameters
    ----------
    device : Device
        Target from the device list.
    media : str
        HTTP(S) URL or path to a local file.
    loop : asyncio.AbstractEventLoop
        Running event loop.
    storage : FileStorage
        Storage holding the credentials from ``add``.
    """
    # TODO (E4): find_device with storage -> pyatv.connect -> power.turn_on
    # -> stream.play_url; atv.close() in finally
    raise NotImplementedError


async def play(target: str, media: str) -> int:
    """Play media on one device (by identifier) or on all devices.

    Parameters
    ----------
    target : str
        Device identifier or ``all``.
    media : str
        HTTP(S) URL or path to a local file.

    Returns
    -------
    int
        Exit code, 0 if every selected device started playback.
    """
    # TODO (E4): pick the devices, check that a local file exists
    # TODO (E6): run play_on for all devices in an asyncio.TaskGroup
    raise NotImplementedError


def main() -> int:
    """Parse the command line and run the chosen command.

    Returns
    -------
    int
        Exit code of the command.
    """
    parser = argparse.ArgumentParser(description=__doc__)
    commands = parser.add_subparsers(dest="command", required=True)

    add_parser = commands.add_parser("add", help="scan, pair and store a device")
    add_parser.add_argument("ip", help="IP address of the Apple TV")

    play_parser = commands.add_parser("play", help="play a URL or local file")
    play_parser.add_argument("target", help="device identifier or 'all'")
    play_parser.add_argument("media", help="HTTP(S) URL or path to a local file")

    args = parser.parse_args()
    if args.command == "add":
        return asyncio.run(add(args.ip))
    return asyncio.run(play(args.target, args.media))


if __name__ == "__main__":
    raise SystemExit(main())
```


# Gegenmaßnahmen

## Wie man das Szenario erkennt

- Unerwartete AirPlay-Sitzungen bzw. fremde Inhalte auf einem Beamer.
- Ein Gerät im Netz, das viele Apple TVs nacheinander oder gleichzeitig anspricht.
- Firewall Überwachung von mDNS und von Verbindungen auf die AirPlay-Ports.

>**Hinweis**
>Das mag vielleicht helfen, aber unser Angriff hat trotzdem funktioniert - ohne mDNS.

## Schutz auf dem Apple TV

- **Zugriff einschränken:**
  Der Apple TV bietet „Jeder“, „Jeder im selben Netzwerk“ oder „Aus“. Für fest installierte Raumgeräte ist die offene Einstellung das Problem.
- **Einmaligen Bildschirm-Code pro Verbindung verlangen:**
  Statt einer dauerhaften Kopplung fordert das Apple TV dann bei jeder Sitzung einen neuen, am Bildschirm angezeigten Code.
  Eine "Schwachstelle" die wir uns zu Nutze gemacht haben.

## Schutz im Netzwerk

- **Segmentierung (VLANs + Access Rules):** Client-Geräte und Mediengeräte gehören (wenn man es richtig macht) in getrennte Netzsegmente, mit Access-Regeln die AirPlay-Ports der Apple TVs unterbinden. Das ist der wirksamste Hebel, weil er den Weg schließt, den dieses Projekt genutzt hat.

## Grenzen des Angriffs als eigener Schutz

Die Kopplung setzt voraus, dass die PIN am Bildschirm abgelesen werden kann. Ein Angreifer braucht also mindestens einmal Sicht auf das eingeschaltete Gerät. Ändert man das Setting, sodass jedes mal ein PIN nötig ist, wäre der Angriff abwendbar.

# Reflexion

## Probleme
Das Projekt haben wir anfänglich für gut machbar gehalten, jedoch kamen einige Probleme in der Umsetzung. Es gab ein paar Probleme, darunter das Abseitz von mDNS oder zu neue Tools und Python Versionen.

## Generative KI
Die Zeit die wir durch Probleme "verloren" haben, konnte jedoch massivst mit AI wieder eingeholt werden. Für "Reconaissance" und Debugging ist generative KI ein sehr wertvolles Werkzeug, welches auch wir verwendet haben.

Als Model kam Claude Opus 5.5 zum Einsatz.

# Quellen

- Oligo Security — AirBorne (AirPlay-Schwachstellen 2025): https://oligo.security/blog/airborne
- Wired/9to5Mac zur AirBorne-Offenlegung: https://9to5mac.com/2025/04/29/millions-of-airplay-devices-can-be-hacked-over-wi-fi-carplay-too/
- Apple, AirPlay in Organisationen einsetzen (Zugriffsstufen, Bildschirm-Code): https://support.apple.com/guide/deployment/dep9151c4ace/web
- Apple, Conference Room Display per Verwaltung: https://support.apple.com/guide/apple-business-essentials/axm894d67722/web
- pyatv — Pull Request #2846 (play_url unter tvOS 26/27): https://github.com/postlund/pyatv/pull/2846
