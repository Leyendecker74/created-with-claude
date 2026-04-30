# Blogpost-Notizen: WLAN-Überwachung mit Fritz!Box & Claude Code

**Blog:** Created with Claude (leyendecker74.github.io/created-with-claude)  
**Ton:** Locker, Ich-Form, Nicht-Techniker, "Das kann jeder"  
**Entwurf erstellt:** 2026-04-30  

---

## Projektname & Beschreibung

**Projekt:** WLAN-Monitor

Ich wollte wissen, wann mein Internet ausfällt — und ob das wirklich das Internet ist oder etwas anderes. Herausgekommen ist ein System das meine Fritz!Box alle 15 Sekunden fragt wie es ihr geht, alles aufschreibt, und mir einen Live-Graph im Browser zeigt.

---

## Was das Projekt macht / das Ergebnis

- Überwacht mein Internet rund um die Uhr — auch wenn der Mac schläft
- Protokolliert jeden Ausfall mit genauer Uhrzeit
- Zeigt welche Geräte wann ins WLAN gehen oder es verlassen
- Speichert alles in einer CSV-Datei die ich in Excel oder Numbers öffnen kann
- Zeigt einen Graph der sich alle 15 Sekunden selbst aktualisiert
- Läuft komplett automatisch im Hintergrund — ich muss nichts tun

**Konkreter Nutzen nach 5 Tagen:** Mein Internet-TV hat Probleme gemacht. Ich hab kurz nachgeschaut — Internet war die ganze Zeit stabil. Das Problem lag also beim TV oder beim Streaming-Dienst, nicht bei mir. Das hätte ich früher nie so schnell sagen können.

---

## Verwendete Tools, Befehle & Software

| Tool | Wofür |
|------|-------|
| Claude Code | Hat alles gebaut, ich hab nur beschrieben was ich will |
| `fritzconnection` (Python-Bibliothek) | Fragt die Fritz!Box direkt ab |
| `speedtest-cli` | Anfangs für Speedtests — später durch Fritz!Box ersetzt |
| `matplotlib` | Zeichnet den Graph |
| macOS LaunchAgent | Hintergrunddienst der automatisch startet |
| Python 3.13 | Läuft im Hintergrund |

**Dateien die entstanden sind:**
```
~/.claude/projects/wlan-monitor/
├── fritz_monitor.py   # Das Herzstück — fragt Fritz!Box ab
├── fritz_loop.sh      # Lässt das Script alle 15 Sek. wiederholen
├── graph.py           # Zeichnet den Graphen
├── dashboard.html     # Live-Ansicht im Browser
├── wlan-daten.csv     # Alle Messwerte für Excel
├── wlan-log.md        # Lesbares Protokoll
└── geraete-log.csv    # Wer war wann im WLAN
```

[SICHERHEIT: fritz_monitor.py enthält Fritz!Box-Passwort im Klartext — vor Veröffentlichung in separate .env-Datei auslagern]

---

## Schritt für Schritt — was wir gemacht haben

**Schritt 1 — Erstmal einfach anfangen**  
Mit dem `/loop`-Befehl in Claude Code gestartet: alle 60 Sekunden per `ping` prüfen ob das Internet läuft. Simpel, aber es funktionierte.

**Schritt 2 — Speedtest dazu**  
Ich wollte auch wissen wie schnell das Internet ist. Also `speedtest-cli` eingebaut. Problem: ein Speedtest dauert 30 Sekunden — also Intervall auf 2 Minuten erhöht.

**Schritt 3 — Daten speichern**  
Eine CSV-Datei angelegt damit ich später Statistiken machen kann. Direkt in Excel oder Numbers importierbar, mit Spalten für Zeit, Geschwindigkeit, Status.

**Schritt 4 — Unabhängig vom Mac-Bildschirm machen**  
Wenn Claude Code zu ist, läuft nichts mehr. Also einen macOS LaunchAgent eingerichtet — das ist ein Hintergrunddienst der automatisch startet, auch nach einem Neustart.

**Schritt 5 — Fritz!Box statt Speedtest**  
Die Fritz!Box weiß sofort wenn das Internet weg ist — kein 30-Sekunden-Test nötig. Mit der Python-Bibliothek `fritzconnection` frage ich die Box direkt ab. Schneller, präziser, kein externer Server.

**Schritt 6 — Alle 10 Sekunden messen**  
Intervall auf 10 Sekunden reduziert. Trick: macOS drosselt kurze Intervalle still — deshalb eine Endlosschleife statt dem normalen Timer.

**Schritt 7 — Geräte-Tracking**  
Jetzt sehe ich auch welche Geräte wann im WLAN sind. Wenn sich ein Handy verbindet oder der Fernseher aufwacht — alles landet im Log.

**Schritt 8 — Live-Dashboard**  
Eine HTML-Seite die ich im Browser öffne und die sich alle 15 Sekunden selbst aktualisiert. Kein Neuladen nötig.

**Schritt 9 — Graph lesbar machen**  
Nach 12 Stunden Daten war der Graph eine unleserliche Textwüste. Umgebaut auf 1-Minuten-Durchschnitte, stündliche Zeitachse, drei Bereiche: Geschwindigkeit oben, Verbindungsstatus Mitte, Geräte unten.

---

## Fehler & Probleme — und wie wir sie gelöst haben

**Problem: WLAN-Name ließ sich nicht auslesen**  
`networksetup` lieferte "not associated" obwohl alles verbunden war — neueres macOS-Verhalten.  
→ Einfach ignoriert. Stattdessen prüfen ob en0 eine IP hat.

**Problem: 10-Sekunden-Intervall funktionierte nicht**  
macOS drosselt sehr kurze LaunchAgent-Intervalle ohne Fehlermeldung — einfach still ignoriert.  
→ Endlosschleife mit `sleep 10` statt Intervall-Timer. Mit `KeepAlive: true` startet macOS das Script sogar automatisch neu wenn es abstürzt.

**Problem: Speedtest und LaunchAgent störten sich**  
Wenn beide gleichzeitig liefen, blockierten sich die Speedtests gegenseitig.  
→ Claude Code Loop beendet, nur LaunchAgent läuft.

**Problem: CSV hatte zwei verschiedene Formate**  
Anfangs 7 Spalten (Speedtest), später 9 Spalten (Fritz!Box) — in derselben Datei.  
→ Graph filtert einfach nach Spaltenzahl.

**Problem: Graph bei 12 Stunden Daten unlesbar**  
Hunderte Zeitstempel auf der X-Achse, alles überlappt.  
→ Auf 1-Minuten-Durchschnitte reduziert, Zeitachse nur stündlich beschriftet.

---

## Besondere Momente & Erkenntnisse

**"Fritz!Box weiß es sofort"**  
Das war der Aha-Moment: Die Fritz!Box registriert einen Ausfall in Sekunden. Ein Speedtest-Server außerhalb braucht 30 Sekunden um das festzustellen. Die Lösung war buchstäblich in meinem eigenen Haus.

**Das Geräte-Log zeigt den Alltag**  
Man sieht wann jemand nach Hause kommt (Handy verbindet sich), wann der Fernseher eingeschaltet wird, wann nachts alle Geräte schlafen. Das war nicht geplant — aber total interessant.

**Der TV-Test nach 5 Tagen**  
Der eigentliche Beweis dass das System funktioniert: Internet-TV hatte Probleme, ich hab kurz ins Log geschaut, und konnte sofort sagen "Das war nicht das Internet." Früher hätte ich stundenlang gerätselt.

**Ich hab nichts programmiert**  
Ich hab beschrieben was ich will, Claude hat es gebaut, ich hab getestet und gesagt was besser sein soll. Das ist der Kern des ganzen Projekts.

---

## Offene Fragen / Nächste Schritte

- [ ] **Benachrichtigung bei Ausfall** — Push-Nachricht aufs Handy wenn Internet weg ist
- [ ] **Gerätenamen verschönern** — "PC-60-74-F4" → "Christian MacBook"
- [ ] **Wochengraph** — Verlauf über 7 Tage als Übersicht
- [ ] **Was bedeuten die kurzen Pixel-Disconnects?** — Pixel 9 Pro trennt sich häufig kurz — Handyproblem oder WLAN-Problem?
- [ ] **Was wenn der Mac schläft?** — Dann laufen keine Messungen. Langfristig: Raspberry Pi oder NAS als permanenter Host

---

## Mögliche Blog-Titel

1. "Ich weiß jetzt immer wenn mein Internet ausfällt — und ich hab dafür keine Zeile Code getippt"
2. "War es das Internet? Nein. Und ich kann das jetzt beweisen."
3. "Meine Fritz!Box redet jetzt mit mir — dank Claude Code"
4. "WLAN-Überwachung ohne Programmierkenntnisse: So hab ich's gemacht"
