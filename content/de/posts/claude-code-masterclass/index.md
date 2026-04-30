---
title: "Claude Code Masterclass: was sie mir gebracht hat — und wie du startest"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "anfänger"]
description: "Ich habe die Everlast Masterclass dreimal durchgearbeitet. Hier ist, was hängengeblieben ist — plus die Installation für Mac und PC zum Mitmachen."
---

Am 10. April 2026 habe ich die Claude Code Masterclass von Everlast gekauft. Drei Durchgänge später baue ich eigene Projekte. Diesen Blog zum Beispiel.

Wenn dich interessiert, ob sich der Kurs lohnt und wie du selbst startest: weiterlesen.

---

## Wie ich überhaupt dazu kam

Ich hatte Claude eine Weile im Browser benutzt. Praktisch, aber irgendwie eng. Dann bin ich auf die kostenlosen Videos von Everlast gestoßen.

Ich habe mir mehrere davon angeschaut, bevor ich überhaupt ans Bezahlen gedacht habe. Gut erklärt, ruhig, kein Hype.

Der Knackpunkt: Claude Code läuft im Terminal — und ist dort ein anderes Werkzeug als der Browser-Chat.

> **Der Unterschied:** Im Browser stellst du Fragen. Im Terminal gibst du Aufgaben. Claude Code liest deine Dateien, schreibt Code, führt Befehle aus — direkt in deinem Projekt. Das ist kein Chat mehr. Das ist ein Werkzeug.

Für diesen Schritt wollte ich nicht raten. Also: Kurs gekauft.

---

## Was die Masterclass gebracht hat

Ich habe sie dreimal durchgearbeitet. Nicht aus Fleiß — sondern weil jeder Durchgang etwas anderes hängenließ.

- **Erster Durchgang:** Vieles mitgeschrieben, vieles nicht verstanden.
- **Zweiter Durchgang:** Es fing an zu klicken.
- **Dritter Durchgang:** Notizblock zu, eigene Projekte auf.

**Was konkret hängengeblieben ist:**

| Thema | Was es bedeutet |
|---|---|
| Kontext-Management | Je besser du dein Projekt erklärst, desto besser das Ergebnis |
| Prompting im Terminal | Aufgaben statt Fragen — Claude denkt in Schritten |
| Projektstruktur | Ordner und Dateien so anlegen, dass Claude effizient arbeitet |
| CLAUDE.md | Die Bedienungsanleitung für dein Projekt — Claude liest sie bei jedem Start |

Klingt technisch. Ist es nicht. Es ist eher wie einem fähigen Mitarbeiter erklären, wie dein Betrieb läuft.

---

## Warum das auch ohne Programmieren funktioniert

Ich kann nicht programmieren. Ich verstehe was Variablen und Schleifen sind — aber ich schreibe keinen Code.

Trotzdem läuft das, was ich baue. Weil ich beschreibe, was ich erreichen will, und Claude den Rest übernimmt.

Das Handwerk hilft dabei mehr als Coding-Wissen: erst verstehen, dann Werkzeug wählen, dann sauber ausführen.

> **Pro-Tipp:** Sag Claude was du erreichen willst — nicht wie. "Erstelle eine CSV mit allen Bildern aus diesem Ordner" funktioniert. "Schreibe eine Python-Funktion mit os.listdir und..." macht es unnötig kompliziert.

---

## Anleitung: Claude Code auf dem Mac installieren

### Schritt 1 — Homebrew installieren

Homebrew ist eine Art App-Store für das Terminal. Öffne **Programme → Dienstprogramme → Terminal** und füge ein:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Dauert ein paar Minuten. Laufen lassen.

### Schritt 2 — Node.js installieren

Claude Code braucht Node.js als Basis.

```bash
brew install node
node --version
# Ausgabe sollte etwa so aussehen: v22.x.x
```

> **Stolperfalle:** Manche Macs haben Node schon installiert — aber zu alt. Falls die Versionsnummer unter 18 liegt: `brew upgrade node`.

### Schritt 3 — Claude Code installieren

```bash
npm install -g @anthropic-ai/claude-code
```

### Schritt 4 — Starten

```bash
claude
```

Beim ersten Start fragt Claude Code nach einem **API-Key von Anthropic**. Den bekommst du auf [console.anthropic.com](https://console.anthropic.com) — Konto anlegen, Key erstellen, einfügen. Fertig.

> **Was kostet das?** Die Installation ist kostenlos. Der API-Key wird nach Nutzung abgerechnet. Bei mir liegen die Kosten zwischen 5 und 15 Euro pro Monat — je nachdem wie viel ich arbeite. Deine Zahlen können abweichen.

---

## Anleitung: Claude Code auf dem PC (Windows) installieren

### Schritt 1 — Node.js installieren

Gehe auf [nodejs.org](https://nodejs.org) und lade die **LTS-Version** (linker Button). Installer ausführen, alles auf Standard, durchklicken.

Prüfen: Windows-Taste, `cmd` eingeben, Enter. Im schwarzen Fenster:

```
node --version
```

Versionsnummer da? Weiter.

### Schritt 2 — Claude Code installieren

Im selben Fenster:

```
npm install -g @anthropic-ai/claude-code
```

> **Stolperfalle Windows:** Falls eine Fehlermeldung zu "Ausführungsrichtlinien" erscheint, öffne PowerShell als Administrator (Rechtsklick → Als Administrator ausführen) und führe einmal aus: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

### Schritt 3 — Starten

```
claude
```

API-Key eingeben — fertig. Du bist drin.

---

## Was jetzt?

Auf diesem Blog zeige ich Schritt für Schritt, was ich baue. Ohne Programmierkenntnisse. Mit Anleitungen zum Nachmachen.

Du brauchst die Masterclass nicht zwingend. Aber sie macht den Einstieg deutlich angenehmer — vor allem wenn du wie ich aus einer Welt kommst, in der ein Terminal bisher nichts zu suchen hatte.
