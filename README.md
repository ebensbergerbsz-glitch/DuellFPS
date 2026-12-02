# Duell-FPS

Ein kleiner Ego-Shooter für Windows: **1 gegen 1 online**, gegen einen **Bot** (Leicht/Schwer) oder im **Aim-Trainer**.

## ⬇️ Download (immer die neueste Version)

**[DuellFPS.zip herunterladen](https://github.com/ebensbergerbsz-glitch/DuellFPS/raw/main/DuellFPS.zip)** (ca. 38 MB)

**Aktuelle Version: 1.1** (02.12.2026). Was sich geändert hat, steht im [Änderungsprotokoll](CHANGELOG.md).

ZIP-Datei entpacken (Rechtsklick → „Alle extrahieren“) und dann `DuellFPS.exe` starten.

> Für ein Online-Spiel müssen **beide Spieler dieselbe Version** haben. Lade dir im Zweifel einfach nochmal die neueste herunter.

## Starten

1. `DuellFPS.zip` herunterladen, entpacken und `DuellFPS.exe` per Doppelklick starten. Eine Installation ist nicht nötig.
2. Beim ersten Start zeigt Windows eventuell **„Der Computer wurde durch Windows geschützt“**. Klicke dann auf **„Weitere Informationen“** und danach auf **„Trotzdem ausführen“**. Die Warnung kommt, weil das Spiel nicht signiert ist.
3. Wenn die Firewall fragt, den Zugriff für **private Netzwerke** erlauben.

## Spielmodi

| Modus | So geht's |
|---|---|
| **Online (Host)** | „Spiel hosten“ klicken. Unten links steht deine IP-Adresse für den Mitspieler. |
| **Online (Beitreten)** | IP-Adresse des Hosts eintragen und „Beitreten“ klicken. |
| **Bot – Leicht / Schwer** | Offline gegen den Computer |
| **Aim-Trainer** | 60 Sekunden lang einen fliegenden Ball treffen. Jeder Treffer gibt 1 Punkt. |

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

Jeder hat **100 Leben** pro Runde. **Kopfschuss = sofort ausgeschaltet** (Shotgun nur aus der Nähe). Gegner ausgeschaltet = 1 Punkt. Wer zuerst **5 Punkte** hat, gewinnt.
