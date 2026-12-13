<p align="center"><img src="logo.png" alt="Sitz Light" width="320"></p>

# Sitz Light

**Lichtsoftware für mobile DJs.** Sitz Light hört die Musik und fährt dazu von selbst eine
Lichtshow im Takt. Du wählst Genre und Intensität und greifst ein, wenn du willst.
Bedienung am Rechner, im Browser und am iPad oder iPhone.

## Download (Version 0.14.1)

| Windows | Mac mit Apple Silicon | Mac mit Intel |
|:---:|:---:|:---:|
| **[⬇ Installer (.msi)](https://github.com/Sitz9/sitz-light-releases/releases/download/v0.14.1/Sitz-Light-0.14.1-windows-x64.msi)** | **[⬇ Image (.dmg)](https://github.com/Sitz9/sitz-light-releases/releases/download/v0.14.1/Sitz-Light-0.14.1-macos-apple-silicon.dmg)** | **[⬇ Image (.dmg)](https://github.com/Sitz9/sitz-light-releases/releases/download/v0.14.1/Sitz-Light-0.14.1-macos-intel.dmg)** |

Alle Versionen: **[Releases](../../releases)**.

<p align="center"><img src="bilder/live.png" alt="Live: Bühne in 3D, Automatik, Szenen, Genre und Intensität auf einen Blick" width="860"><br><sub>Live: Bühne in 3D, Automatik, Szenen, Genre und Intensität auf einen Blick</sub></p>

<p align="center"><img src="bilder/launchpad.png" alt="Launchpad: eigene Knöpfe und Fader für alles, was du oft brauchst" width="860"><br><sub>Launchpad: eigene Knöpfe und Fader für alles, was du oft brauchst</sub></p>

<p align="center"><img src="bilder/buehne.png" alt="Bühne: Lampen und Flächen dorthin ziehen, wo sie stehen" width="860"><br><sub>Bühne: Lampen und Flächen dorthin ziehen, wo sie stehen</sub></p>

<p align="center"><img src="bilder/szenen.png" alt="Szenen-Baukasten: eigene Szenen mit Vorschau, ohne dass eine Lampe leuchtet" width="860"><br><sub>Szenen-Baukasten: eigene Szenen mit Vorschau, ohne dass eine Lampe leuchtet</sub></p>

## Was Sitz Light kann

- **Automatik:** erkennt Takt und Liedteile (Intro, Groove, Build-up, Drop, Breakdown) und
  wählt passende Szenen. Bricht die Musik weg, wird das Licht ruhig; am Drop steigt es wieder ein.
- **Genre und Intensität:** ein Antippen gibt dem Licht den Charakter der Musik, von House
  über die 70er bis heute, von ruhig bis Eskalation.
- **Eigene Szenen:** im Baukasten festlegen, was welche Lampengruppe macht, mit Vorschau auf
  dem Bühnenplan.
- **Live eingreifen:** Szenen als große Knöpfe, Launchpad mit eigenen Knöpfen, Blinder, Strobe,
  Blackout, frei belegbare Tasten.
- **Jede DMX-Lampe:** über 2.000 Lampen in der Datenbank, eigene in wenigen Minuten angelegt.
  Ausgabe über Art-Net oder USB-DMX.
- **Sicherheit zuerst:** Moving Heads nur im sicheren Bereich, Strobe nur per Hand und nur
  nach Freigabe, Laser gesperrt bis zur Freigabe, Blackout geht immer.
- **Läuft ohne Internet,** ohne Konto und ohne Datensammlung. Fernbedienung per iPad oder
  Handy im selben Netz, gekoppelt per PIN oder QR-Code.

## Neu

### Version 0.14.1 (13.12.2026)

- **Sicherheit bei Lasern:** Reine Laser-Geräte werden jetzt immer als Laser erkannt und bleiben gesperrt, bis du sie für genau dieses Gerät freigibst. Solange ein Laser gesperrt ist, bleibt das ganze Gerät dunkel. **Hast du einen Laser in deiner Lampenliste, spiel dieses Update bitte ein.**
- **Nach dem Einmessen bewegen sich die Moving Heads wirklich:** Die eingemessene Tanzfläche ist jetzt selbst die Grenze für alle Bewegungen. Einen „sicheren Bereich“ musst du dafür nicht mehr von Hand eintragen; er gilt nur noch, wenn du ohne Einmessung fährst, und steht bei der Lampe unter „Erweitert“. Deine bisherigen Werte bleiben erhalten.
- **Einmessen klappt auch bei günstigen Moving Heads:** Trag im Einmess-Assistenten die Höhe der Lampe ein. Damit findet Sitz Light heraus, wie sie hängt, auch wenn die Gradangaben im Lampentyp fehlen oder nicht stimmen. Der Assistent sagt dir, was fehlt.
- **3D zeigt nur, was stimmt:** Weiß Sitz Light noch nicht, wie ein Moving Head hängt, zeigt es keinen falschen Lichtkegel mehr, sondern bittet ums Einmessen.
- **Warum steht ein Moving Head?** Live zeigt über der Bühne den Grund, mit dem passenden Knopf: zum Beispiel „Bewegen nicht freigegeben“, „Verfolgen aktiv“ oder „Einmessung unvollständig“.
- **Traversen und Stative:** Im Bühnenplan gibt es jetzt Traversen, Türme, Torbögen und Stative mit T-Bar. Ziehst du eine Lampe nah an eine Traverse, rastet sie ein, übernimmt die Höhe und bewegt sich mit, wenn du die Traverse verschiebst.
- **Die Bühne sieht aus wie eine Bühne:** Das DJ-Pult hat zwei Decks und einen Mixer, und jede Lampenart hat ihr eigenes Aussehen in 2D und 3D. Der Kopf eines Moving Heads dreht sich mit.
- **Deine Einstellungen bleiben:** Lampen, Bühnenplan, Einmessungen und Szenen werden übernommen. Lampen ohne Traverse stehen, wo sie standen.

### Version 0.14.0 (12.12.2026)

- **Neues Aussehen:** ruhiger, dichter, besser lesbar. Oben in jeder Ansicht stehen jetzt Automatik, Tempo, Taktpunkte und Tap; darunter zeigt ein Streifen, welcher Liedteil gerade läuft und was davor war.
- **Die Bühne in 3D:** Live zeigt deine Lampen im Raum, mit Lichtkegeln und Dunst. Mit einem Knopf wechselst du zurück zur 2D-Ansicht. Hat ein Gerät zu wenig Leistung, schaltet Sitz Light von selbst auf 2D.
- **Moving Heads einmessen:** Fahr mit jedem Moving Head einmal die vier Ecken der Tanzfläche an. Danach weiß Sitz Light, wo er hängt, und alle Bewegungen bleiben auf der Tanzfläche. Die Einmessung speicherst du je Ort und wählst sie beim nächsten Mal wieder aus.
- **Verfolgen:** Ein Knopf (Taste V), und die Moving Heads folgen deinem Finger oder der Maus auf der Bühne, zum Beispiel beim Eröffnungstanz. „Zentrieren“ holt sie in die Mitte, „Zurück“ gibt sie der Automatik wieder.
- **Probe-Modus:** Probiere Szenen und Genres zu Hause aus, mit Musik aus einer Datei, ohne dass eine Lampe angesteuert wird. Der Probe-Modus ist deutlich markiert; zurück zu „Live“ geht es nur mit Rückfrage.
- **Bühnenplan zum Anfassen:** Lampen, Tanzfläche und DJ-Pult ziehst du an ihren Platz, Flächen lassen sich an den Griffen größer ziehen und drehen. Die Lampe bleibt jetzt genau unter dem Finger.
- **Der Takt sitzt besser:** Sitz Light merkt, wenn es einen halben Schlag neben dem Beat liegt, und rückt sich selbst zurecht. Tippst du den Takt selbst, hält Sitz Light daran fest und führt nur noch fein am Bass nach, bis du „Tap lösen“ drückst.
- **Erkennung je Genre:** Ein Genre kann jetzt eigene Feinwerte dafür mitbringen, wie Sitz Light Build-up, Drop und ruhige Stellen erkennt. Zum Start haben das 70er, 80er, 2000er, 2010er und Dinner; die anderen Genres nutzen die bisherigen Werte. Eigene Genres übernehmen die Werte ihres Vorbilds.
- **Der Einstieg nach einer Pause** wird häufiger getroffen, auch wenn die Musik danach etwas leiser weiterläuft als vorher.
- **Favoriten in Live:** Du bestimmst, welche Genres und Farben in Live direkt als Knopf stehen; alle anderen findest du unter „Mehr …“.
- **Fader im Launchpad:** je ein Helligkeits-Regler für Hintergrund-Licht (Ambient), Show-Licht und Akzente, zusätzlich zum Master. Blackout, Blinder und alle Sicherheitsgrenzen bleiben davon unberührt.
- **Sicher bei Abstürzen:** Stürzt das Programmfenster mitten in der Show ab, läuft das Licht einfach weiter, und das Fenster startet neu. Kommt es nicht wieder, bedienst du über den Browser weiter. Blackout bleibt jederzeit erreichbar.
- **Neue Tasten:** J und K für langsameres und schnelleres Effekt-Tempo, V für Verfolgen, Komma und Punkt schieben den Takt etwas früher oder später. Deine eigene Tastenbelegung bleibt.
- **Deine Einstellungen bleiben:** Lampen, Szenen, Genres, Farben und deine eigenen Anordnungen werden übernommen. Wer Live oder das Launchpad nie umgestellt hat, bekommt die neue Standard-Anordnung.

### Version 0.13.0 (10.12.2026)

- **Neue Bedienung: Spielen und Einrichten.** Es gibt nur noch drei Reiter: **Live**, **Launchpad** und **Einrichten**. Alles, was du vor der Show einstellst (Lampen, Bühne, Genres, Szenen, Musik, Sicherheit, Tasten, Programm), steht jetzt aufgeräumt in Einrichten. Alte Lesezeichen führen an die neue Stelle.
- **Erste Schritte:** eine kurze Anleitung in sieben Schritten, von der ersten Lampe bis zur ersten Show. Jeder Schritt führt an die richtige Stelle und hakt sich von selbst ab.
- **Live neu:** links die Bühne mit dem, was gerade leuchtet, in der Mitte die **Szenen als große Knöpfe**. Antippen hält eine Szene fest, nochmal antippen gibt sie an die Automatik zurück. Darunter Genre, Intensität, Farben und Momente. Hast du Live schon selbst angeordnet, fragt Sitz Light einmal, ob du die neue Anordnung übernehmen willst.
- **Das Licht merkt, wenn die Musik wegbricht.** Fällt der Beat weg, hält sich das Licht nach etwa einem Takt zurück und wird ruhig. Vor einem Drop bleibt es gespannt und steigt mit dem Beat sofort wieder voll ein. Wie schnell es ganz ruhig wird, stellst du selbst ein.
- **Eigene Szenen im Baukasten:** Lege fest, was jede Lampengruppe macht, zum Beispiel Bars als Lauflicht und Moving Heads langsam schwebend. Die Vorschau zeigt die Szene auf dem Bühnenplan, ohne dass eine Lampe leuchtet.
- **Bühnenplan:** Zieh deine Lampen an ihren Platz und fasse sie zu Gruppen zusammen.
- **Jedes Genre mit eigener Szenen-Sammlung und Rollen:** Du bestimmst, welche Szenen bei Intro, Groove, Build-up, Drop und Breakdown laufen, und welche Lampen die Show machen, ruhig im Hintergrund leuchten oder nur beim Drop einen Akzent setzen. Neu dabei: House, 70er, 80er, 90er, 2000er, 2010er, 2020er und Dance-Club-Edits.
- **Klarere Wörter:** „Automatik“ statt „Director“, „Intensität“ (Ruhig, Normal, Wild, Eskalation) statt „Stimmung“, „Liedteil“ statt „Phrase“, „Farben“ statt „Farbstimmung“, „Anlass“ statt „Show“, „Lampe“ statt „Gerät“.
- **Am Handy besser lesbar:** Blinder, Strobe und Laser in der Fußzeile sind ganz zu lesen, lange Genre-Namen werden nicht mehr abgeschnitten.
- **iPad und Handy:** Gekoppelte Geräte bleiben gekoppelt. Zeigt ein Gerät nach dem Update trotzdem „nicht gekoppelt“ oder die alte Oberfläche, die Seite einmal neu laden und, falls nötig, unter Einrichten → Tasten & Fernbedienung neu koppeln.
- **Deine Einstellungen bleiben:** Lampen, Anordnungen, eigene Szenen, eigene Shows (jetzt „Anlass“), Farben und Genres werden übernommen. Vor der Übernahme eigener Szenen legt Sitz Light eine Sicherungskopie an.
- **Neue Empfehlung für den Licht-Rechner:** Mac mit Apple Silicon oder Intel-Mac ab etwa 2018 mit macOS ab 13, oder Windows 11 (Windows 10 läuft ohne Gewähr). Ältere Rechner bleiben als Fernbedienung im Browser nutzbar.

## Systemvoraussetzungen

| System | Voraussetzung |
|---|---|
| Windows | Windows 11, 64 Bit, 8 GB Arbeitsspeicher (Windows 10 läuft ohne Gewähr) |
| macOS (Apple Silicon) | M1 oder neuer, macOS 13 Ventura oder neuer |
| macOS (Intel) | Intel-Mac ab etwa 2018 (4 Kerne, 8 GB), macOS 13 Ventura oder neuer |
| iPad / iPhone / Browser | Fernbedienung im selben Netz, Safari ab 15 oder aktueller Browser |

## Installation

- **Windows:** `.msi` herunterladen und doppelklicken. Erscheint „Der Computer wurde durch
  Windows geschützt“, auf „Weitere Informationen“ → „Trotzdem ausführen“ klicken. Beim ersten
  Start den Netzwerkzugriff erlauben.
- **macOS:** `.dmg` öffnen und „Sitz Light“ in „Programme“ ziehen. Beim ersten Start unter
  Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“ klicken.
- **iPad, iPhone, Browser:** keine Installation nötig. Adresse und QR-Code zeigt Sitz Light
  am Rechner unter „Einrichten → Tasten & Fernbedienung“.

**Updates:** Sitz Light bietet neue Versionen selbst an, nie während einer laufenden Show
und nie im Gig-Modus. Jedes Update ist signiert und wird vor der Installation geprüft.

**Ohne Lizenz** läuft Sitz Light als Demo: alles ausprobieren, echte Ausgabe an die Lampen
für kurze Zeit je Sitzung. Mehr auf [djsitz.com](https://djsitz.com).

## Empfohlenes Setup

Für das beste Zusammenspiel von Musik und Licht empfehlen wir drei Bausteine:

- **Ein eigener Router (oder Reise-Router) im Rack:** ein stabiles, eigenes Netz für den Licht-Rechner, den Art-Net-Node und das iPad. So bist du unabhängig vom WLAN der Location, das bei vollem Saal oft aussetzt. Den Licht-Rechner und den Node **per Kabel (LAN)** anschließen, das iPad per WLAN. Ein Mac ohne Netzwerkbuchse braucht dafür einen **USB-C-auf-LAN-Adapter**. Feste IP-Adressen für den Node vergeben (z. B. 192.168.2.50) und **nie die Broadcast-Adresse** des Netzes (meist die Endung .255) oder die Netzadresse (.0) verwenden.
- **Ein Audio-Interface für die Musikerkennung:** z. B. ein kleines USB-Interface am Booth- oder Rec-Ausgang des Mixers. Sitz Light erkennt daran Takt, Energie, Build-ups, Drops und Phrasen, auch ohne rekordbox. Den Pegel so einstellen, dass die Pegel-Ampel in Sitz Light grün zeigt. Bei Brummen ein Gerät mit Masse-Trennung (Ground-Lift oder DI-Box) dazwischen.
- **Ein Art-Net-Node** (Ethernet auf DMX) **oder ein galvanisch getrennter USB-DMX-Adapter** mit eigenem Prozessor (Enttec-DMX-USB-Pro-kompatibel). Der Node ist die robustere Wahl: Rechner und Lichtanlage sind elektrisch getrennt, das verhindert Brummen im Ton und schützt die Geräte. Am Node das Universe so einstellen, wie Sitz Light es unter DMX-Ausgabe anzeigt („am Node: Net · Subnet · Universe“).

**Empfohlene Taktquelle ist das Audio-Interface.** Die Anbindung an rekordbox über das Programm **rkbx_link** (eigenes Projekt, nicht Teil von Sitz Light) ist vorerst experimentell und wird später richtig eingebaut: <https://github.com/grufkork/rkbx_link>.

## Als Nächstes geplant

- **Mehr Ausfallsicherheit**: Sicherung der Show vor dem Gig, noch längere Dauertests.
- **Liedteile noch genauer**: lange Pausen vor dem Drop sicherer von Breakdowns unterscheiden, weniger Drops an falscher Stelle, die „1“ im Takt sicherer treffen.
- **Takt bei langsamen Liedern**: langsamere Lieder sicherer erkennen; Art-Net-Nodes im Netz auf Knopfdruck finden.
- **Verfolgen ausbauen**: Zielhöhe über dem Boden (zum Beispiel Brusthöhe), am iPad mehrere Finger für mehrere Moving Heads.
- **Bühne ausbauen**: gesperrte Bereiche (zum Beispiel das DJ-Pult) direkt im Plan einzeichnen.
- **Mehr für Moving Heads**: Gobos und Prismen in Szenen.
- **rekordbox-Anbindung** über rkbx_link richtig einbauen und testen (bisher experimentell).
- **Live eingreifen**: eigener MIDI-Controller.
- **App für iPhone und iPad**: Bedienung als Fernbedienung im lokalen Netz.
- **Englisch**: Oberfläche und Hilfe auch auf Englisch.

---

**Proprietäre Software. © Markus Sitzmann, alle Rechte vorbehalten.**
Dieses Repository enthält ausschließlich fertige Installer, Signaturen und
Versionsinformationen für die automatische Update-Funktion. Es enthält keinen
Quellcode. Die Nutzung, Weitergabe, Veränderung oder Zerlegung der Software ist
ohne ausdrückliche schriftliche Erlaubnis nicht gestattet.
