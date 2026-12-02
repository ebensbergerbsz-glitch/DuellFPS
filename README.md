# Duell-FPS

Ein kleiner Ego-Shooter für Windows: **1 gegen 1 online**, **Deathmatch mit bis zu 5 Spielern**, gegen einen **Bot** (Leicht/Schwer) oder im **Aim-Trainer**.

## ⬇️ Download (immer die neueste Version)

**[DuellFPS.zip herunterladen](https://github.com/ebensbergerbsz-glitch/DuellFPS/raw/main/DuellFPS.zip)** (ca. 38 MB)

**Aktuelle Version: 1.7** (02.12.2026). Was sich geändert hat, steht im [Änderungsprotokoll](CHANGELOG.md).

ZIP-Datei entpacken (Rechtsklick → „Alle extrahieren“) und dann `DuellFPS.exe` starten.

> Für ein Online-Spiel müssen **beide Spieler dieselbe Version** haben. Lade dir im Zweifel einfach nochmal die neueste herunter.

## Starten

1. `DuellFPS.zip` herunterladen, entpacken und `DuellFPS.exe` per Doppelklick starten. Eine Installation ist nicht nötig.
2. Beim ersten Start zeigt Windows eventuell **„Der Computer wurde durch Windows geschützt“**. Klicke dann auf **„Weitere Informationen“** und danach auf **„Trotzdem ausführen“**. Die Warnung kommt, weil das Spiel nicht signiert ist.
3. Wenn die Firewall fragt, den Zugriff für **private Netzwerke** erlauben.

## Spielmodi

| Modus | So geht's |
|---|---|
| **Online (Host)** | Oben **Duell** oder **Deathmatch** wählen, dann auf „Duell hosten“ bzw. „Deathmatch hosten“ klicken. Beim ersten Mal fragt Windows nach Administratorrechten: mit **„Ja“** bestätigen. Das Spiel richtet damit die Firewall selbst ein. |
| **Online (Beitreten)** | Unter **„Spiele im Netzwerk“** erscheint das Spiel des Hosts automatisch, einfach draufklicken. Eine IP muss man nicht eintippen. |
| **Deathmatch** | Jeder gegen jeden, 2 bis 5 Spieler, immer auf der großen Karte (Industriegebiet). Der Host öffnet eine **Lobby**, alle treten bei, und der Host startet mit **Enter** (oder im Esc-Menü mit „Deathmatch jetzt starten“). Dann spawnen alle und ein Countdown **3 – 2 – 1** läuft. Nach dem Ausscheiden spawnst du nach 1,5 Sekunden an einem neuen Ort. Wer zuerst **10 Kills** hat, gewinnt, danach geht es zurück in die Lobby. Beitreten geht jederzeit, auch mitten im Spiel. **Tab** zeigt die Rangliste. |
| **Bot – Leicht / Schwer** | Offline gegen den Computer |
| **Aim-Trainer** | 60 Sekunden lang einen fliegenden Ball treffen. Jeder Treffer gibt 1 Punkt. |

![Deathmatch-Lobby](bilder/deathmatch-lobby.png)
![Deathmatch](bilder/deathmatch.png)

Die automatische Suche funktioniert im selben Netzwerk. Über das Internet braucht ihr **Tailscale** auf beiden PCs (dann die Tailscale-IP des Hosts unter „manuell mit IP“ eingeben) oder eine Portweiterleitung für **UDP 7777** beim Host.

## Skins & Kisten

Im Hauptmenü unter **„Skins & Kisten“** gibt es für jede Waffe **5 Skins** (insgesamt 25) in vier Seltenheiten:

| Seltenheit | Chance pro Kiste |
|---|---|
| Gewöhnlich | 55 % |
| Selten | 28 % |
| Episch | 13 % |
| Legendär | 4 % |

Eine Kiste kostet **100 Münzen**. Münzen gibt es fürs Spielen: **10 pro Kill** (gegen Bot Leicht 5), **50 pro Sieg**, im Aim-Trainer 1 Münze je 2 Treffer. Zum Start bekommst du 300 Münzen geschenkt. Ziehst du einen Skin doppelt, bekommst du Münzen zurück.

Ausgerüstete Skins sehen auch deine Mitspieler.

![Skins](bilder/skins.png)
![Kiste](bilder/kiste.png)

## Karten

| Karte | Größe | Stimmung |
|---|---|---|
| Klein – Hinterhof | 26 × 26 m | Sonnenuntergang, Lichterketten, enge Duelle |
| Mittel – Neon-Arena | 40 × 40 m | Nacht, Neon und Skyline, ausgewogen |
| Groß – Industriegebiet | 70 × 70 m | Hafen mit Kränen und Containern, gut für Sniper |

Die Karte wählst du im Menü. Online gilt die Karte des Hosts, der Mitspieler sieht sie schon in der Spielliste.

![Hinterhof](bilder/hinterhof.png)
![Neon-Arena](bilder/neon-arena.png)
![Industriegebiet](bilder/industriegebiet.png)

## Waffen

Die Hauptwaffe wählst du vor dem Spiel im Menü. **Pistole und Messer hast du immer dabei.**

| Waffe | Schaden | Magazin | Besonderheit |
|---|---|---|---|
| Sturmgewehr | 22 | 30 | Dauerfeuer |
| Sniper | 90 | 5 | Zielfernrohr (rechte Maustaste) |
| Shotgun | 9 × 13 | 6 | auf kurze Distanz tödlich |
| Pistole | 30 | 12 | immer dabei |
| Messer | 55 | – | immer dabei, nur aus der Nähe |

Über das Internet (nicht im selben WLAN) braucht ihr zusätzlich **Tailscale** auf beiden PCs oder eine Portweiterleitung für **UDP 7777** beim Host.

## Steuerung

| Taste | Funktion |
|---|---|
| WASD | laufen |
| Leertaste | springen |
| Maus | umsehen |
| Linksklick | schießen |
| Rechtsklick | zielen / Zielfernrohr |
| 1 / 2 / 3 | Hauptwaffe / Pistole / Messer |
| Mausrad, Q | Waffe wechseln |
| R | nachladen |
| Esc | Menü / Pause |
| F11 | Vollbild |

## Regeln

Jeder hat **100 Leben**. **Kopfschuss = sofort ausgeschaltet** (Shotgun nur aus der Nähe).

- **Duell:** Gegner ausgeschaltet = 1 Punkt. Wer zuerst **5 Punkte** hat, gewinnt.
- **Deathmatch:** Wer zuerst **10 Kills** hat, gewinnt. Nach jedem Respawn bist du 1 Sekunde lang geschützt.
