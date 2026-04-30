# Blogpost-Notizen: CoinTracking Assistent erweitern

**Datum:** 2026-04-30  
**Status:** Entwurf / Session unvollendet

---

## Projektname und Beschreibung

**CoinTracking Assistent — Skill-Erweiterung**

Ich habe meinen persönlichen KI-Assistenten für CoinTracking (mein Krypto-Steuerprogramm) um drei neue Fähigkeiten erweitert: Er kann jetzt auch Spam Token, negative Bestände und Duplikate finden und beheben — also genau die Dinge, die zu falschen Steuerergebnissen führen.

---

## Was das Projekt macht / das Ergebnis

CoinTracking ist eine Website, auf der man alle seine Krypto-Transaktionen verwaltet und am Ende den Steuerreport erstellt. Das Problem: Es gibt viele verschiedene Fehler und Warnmeldungen — fehlende Kaufpreise, doppelte Transaktionen, wertlose Spam-Token die im Portfolio auftauchen, oder Coins die plötzlich einen negativen Bestand haben.

Der Skill (eine Art Bedienungsanleitung für Claude) sagt Claude genau, was es tun soll: Welche Seiten auf CoinTracking aufrufen, welche Fehler suchen, wie sie beheben und in welcher Reihenfolge (zuerst die steuerlich wichtigsten).

**Was neu dazugekommen ist:**
- **Spam Token erkennen**: Token mit weniger als 0,01 EUR Wert oder verdächtigen Namen wie "claim", "airdrop", "free" werden automatisch identifiziert
- **Negative Bestände finden**: Wenn Coins verkauft wurden, für die kein Kauf erfasst ist — das bricht die ganze Steuerberechnung
- **Duplikate konkret suchen**: Gleicher Coin + gleicher Betrag + gleicher Typ + weniger als 5 Minuten Unterschied = Duplikat-Kandidat

---

## Verwendete Tools

- **Claude Code** (CLI-Tool von Anthropic)
- **Skill-System** — Claude hat eigene "Bedienungsanleitungen" als Markdown-Dateien, die man aufrufen kann
- **Playwright** — Browser-Automatisierung, damit Claude selbst auf CoinTracking navigieren kann
- **Edit-Tool** — zum Bearbeiten der Skill-Datei

---

## Schritt für Schritt was wir gemacht haben

**1. Bestehenden Skill laden**  
Als erstes haben wir den vorhandenen `cointracking-assistant` Skill aufgerufen. Der war schon gut ausgebaut für Steuerreport-Fehler, FIFO-Probleme und DeFi-Transaktionstypen — aber drei Bereiche fehlten komplett.

**2. Skill-Verzeichnis erkunden**  
Ein Hilfs-Agent hat den Ordner `/Users/christian/.claude/skills/cointracking-assistant/` durchsucht. Ergebnis: nur eine Datei — `SKILL.md`. Die komplette Logik steckt in dieser einen Datei.

**3. Lücken identifiziert**  
Drei Fehlerkategorien fehlten:
- Spam Token (gar nicht erwähnt)
- Negative Bestände (gar nicht erwähnt)
- Duplikate (erwähnt, aber ohne konkreten Suchmechanismus)

**4. Plan geschrieben**  
Bevor etwas geändert wird, erst planen. Der Plan liegt unter:  
`/Users/christian/.claude/plans/ich-m-chte-einen-cointracking-temporal-moore.md`

**5. Änderungen an der SKILL.md**  
Drei Bereiche sollten erweitert werden:
- Beschreibung/Trigger-Wörter (damit der Skill auch bei "Spam Token" und "negativer Bestand" gefunden wird)
- Prioritätsliste (neue Fehlerkategorien einreihen)
- Schritt 2 (neue URLs zum Auslesen: Negative Bestände, Duplikate, Balance-Seite für Spam)
- Schritt 3 (neue Zeilen im Fehlerbericht)
- Schritt 4 (Korrekturanleitung für jeden neuen Fehlertyp)

---

## Fehler oder Probleme

**Problem: Edit-Tool mit internem Fehler**  
Beim Versuch die Skill-Datei zu bearbeiten, kam zweimal ein "internal error" zurück — ohne weitere Erklärung. Warum genau ist unklar. Die erste Änderung (Beschreibung aktualisieren) hat funktioniert, alle weiteren nicht.

**Stand am Ende der Session:**  
- ✅ Beschreibung/Trigger-Wörter: erfolgreich erweitert
- ❌ Prioritätsliste: nicht gespeichert
- ❌ Schritt 2 (neue URLs): nicht gespeichert
- ❌ Schritt 3 (Fehlerbericht): nicht gespeichert
- ❌ Schritt 4 (Korrekturen): nicht gespeichert

---

## Besondere Momente oder Erkenntnisse

**Der Skill als "Gedächtnis für Regeln"**  
Was mich immer wieder beeindruckt: Diese Skill-Dateien sind keine Programme — das sind einfach Textdateien auf Markdown-Basis. Claude liest sie und weiß dann was zu tun ist. Kein Code, keine Programmierung. Ich schreibe auf Deutsch rein "wenn du einen negativen Bestand findest, mach folgendes..." — und Claude macht es.

**Prioritäten nach Steuerwirkung**  
Der bestehende Skill hatte schon eine clevere Logik: Nicht nach Einfachheit sortieren, sondern danach, was den größten Einfluss auf die Steuerlast hat. Negative Bestände = 🟠 HOCH, Spam Token = 🟡 MITTEL. Das macht Sinn — ein falscher negativer Bestand kann die gesamte FIFO-Kette sprengen.

**Duplikate: konkreter Algorithmus**  
Der alte Skill sagte nur "Duplikate suchen". Das neue war: Gleicher Coin + gleicher Betrag + gleicher Typ + unter 5 Minuten Unterschied. Erst dann wird es als Duplikat-Kandidat gemeldet — und ich entscheide welches gelöscht wird. Claude löscht nie eigenständig.

---

## Offene Fragen / nächste Schritte

**Direkt:**
- Neue Session starten und die restlichen 4 Änderungen in die SKILL.md einbauen (Edit-Fehler war session-spezifisch, vermutlich)
- Skill danach testen: `/cointracking-assistant` aufrufen und prüfen ob alle 7 Schritte (2a–2g) vorhanden sind

**Inhaltlich:**
- Stimmen die CoinTracking-URLs? Vor allem `https://cointracking.info/negative_balance/` und `https://cointracking.info/duplicate_transactions/` — diese sollte man erst live prüfen
- Gibt es in CoinTracking eine native "Spam ignorieren"-Funktion? Falls ja, direkt per Playwright nutzbar. Falls nicht → manuelle Anleitung nötig

**Für den Blogpost:**
- Screenshot vom fertigen Skill in Aktion wäre gut
- Vorher/Nachher: Wie viele Warnungen gab es, wie viele danach?

---

## Technische Details (für Interessierte)

**Dateistruktur:**
```
~/.claude/skills/cointracking-assistant/
└── SKILL.md   ← die einzige Datei, alles drinsteckt
```

**Wie der Skill aktiviert wird:**  
Einfach `/cointracking-assistant` in Claude Code eingeben. Claude lädt dann die SKILL.md und folgt den Anweisungen darin.

**Sicherheitsregeln im Skill (wichtig):**
- Claude ändert nie Datum, Betrag, Währung oder Anschaffungskosten
- Jede Korrektur wird erst vorgeschlagen, dann bestätigt
- Im Zweifel: nichts ändern
