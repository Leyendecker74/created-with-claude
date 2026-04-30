---
title: "Vom Tischler zum Terminal-Nutzer — wie ich mit Claude Code angefangen habe"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "anfänger"]
description: "Ich habe mir die Claude Code Masterclass von Everlast gekauft, mehrfach durchgearbeitet — und hier ist was ich mitgenommen habe. Plus die Installationsanleitung für Mac und PC."
---

{{< rawhtml >}}
<!-- [LAYOUT: Hero Section] -->
{{< /rawhtml >}}

Ich bin 52 Jahre alt, gelernter Tischler, und sitze seit einigen Monaten regelmäßig im Terminal meines Macs. Wie kam es dazu?

Kurze Version: Claude Code. Längere Version: lies weiter.

---

## Der Moment vor dem Kauf

Ich hatte Claude schon eine Weile im Browser benutzt. Chat hier, Frage dort. Nützlich — aber irgendwie begrenzt. Dann habe ich angefangen, Videos von Everlast zu schauen. Gut erklärt, klarer Aufbau. Ich habe mehrere davon durchgeschaut und gemerkt: Hier steckt mehr drin.

Der Knackpunkt kam, als ich verstanden habe, dass Claude Code direkt im Terminal läuft — und dort ein komplett anderes Werkzeug ist als der Browser-Chat.

{{< rawhtml >}}
<!-- [LAYOUT: Callout-Box "Wichtig"] -->
{{< /rawhtml >}}

> **Der Unterschied:** Im Browser stellst du Fragen. Im Terminal gibst du Aufgaben. Claude Code liest deine Dateien, schreibt Code, führt Befehle aus — direkt in deinem Projekt. Das ist kein Chat mehr. Das ist ein Werkzeug.

Für diesen Schritt wollte ich kein Trial-and-Error. Ich wollte ein solides Fundament. Also habe ich die **Claude Code Masterclass von Everlast** gekauft.

---

## Was die Masterclass gebracht hat

Ich habe sie nicht einmal durchgearbeitet. Ich habe sie **dreimal** durchgearbeitet.

Beim ersten Durchgang habe ich vieles mitgeschrieben und vieles nicht verstanden. Beim zweiten Mal hat es angefangen zu klicken. Beim dritten Mal habe ich aufgehört, Notizen zu machen — und angefangen, eigene Projekte umzusetzen.

{{< rawhtml >}}
<!-- [LAYOUT: Tech-Stack-Grid / Sidebar Card] -->
{{< /rawhtml >}}

**Was ich konkret gelernt habe:**

| Thema | Was es bedeutet |
|---|---|
| Kontext-Management | Je mehr du Claude über dein Projekt erklärst, desto besser das Ergebnis |
| Prompting im Terminal | Aufgaben statt Fragen — Claude Code denkt in Schritten, nicht in Antworten |
| Projektstruktur | Wie man Ordner und Dateien so anlegt, dass Claude Code effizient arbeiten kann |
| CLAUDE.md | Die "Bedienungsanleitung" für dein Projekt — Claude liest sie bei jedem Start |

Das klingt technisch. Ist es aber nicht. Es ist eher wie einem sehr fähigen Mitarbeiter zu erklären, wie dein Betrieb funktioniert.

---

## Warum das auch für Nicht-Entwickler funktioniert

Ich kann nicht programmieren. Ich habe nie programmiert. Ich verstehe was Variablen und Schleifen sind — aber ich schreibe keinen Code.

Trotzdem baue ich mit Claude Code funktionierende Tools. Dieser Blog zum Beispiel. Automatisierungen. Skripte die mir Arbeit abnehmen.

Das Handwerk hat mir dabei geholfen — nicht das Programmieren. Als Tischler lernst du: erst verstehen was gebaut werden soll, dann das richtige Werkzeug wählen, dann sauber ausführen. Genauso funktioniert Claude Code.

{{< rawhtml >}}
<!-- [LAYOUT: Callout-Box "Pro-Tipp"] -->
{{< /rawhtml >}}

> **Pro-Tipp:** Beschreibe Claude Code was du erreichen willst — nicht wie. "Erstelle mir eine CSV-Datei mit allen Bildern aus diesem Ordner" funktioniert. "Schreibe eine Python-Funktion die os.listdir verwendet und..." macht das unnötig kompliziert.

---

## Anleitung: Claude Code auf dem Mac installieren

{{< rawhtml >}}
<!-- [LAYOUT: Nummerierte Schritt-für-Schritt Sektion] -->
{{< /rawhtml >}}

### Schritt 1 — Homebrew installieren

Homebrew ist ein Paketverwaltungsprogramm für den Mac. Einfach gesagt: es macht die Installation anderer Programme mit einem Befehl möglich. Öffne das Terminal (Programme → Dienstprogramme → Terminal) und füge ein:

```bash
# Homebrew installieren — einmal ausführen, dann nie wieder anfassen
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Das dauert ein paar Minuten. Einfach laufen lassen.

### Schritt 2 — Node.js installieren

Claude Code braucht Node.js als Basis. Mit Homebrew geht das in einer Zeile:

```bash
brew install node

# Prüfen ob es geklappt hat
node --version
# Ausgabe sollte so aussehen: v22.x.x
```

{{< rawhtml >}}
<!-- [LAYOUT: Callout-Box "Stolperfalle"] -->
{{< /rawhtml >}}

> **Stolperfalle:** Manche Macs haben Node.js schon installiert — aber in einer alten Version. Falls `node --version` eine Zahl unter 18 zeigt, einfach `brew upgrade node` ausführen.

### Schritt 3 — Claude Code installieren

```bash
npm install -g @anthropic-ai/claude-code
```

### Schritt 4 — Starten

```bash
claude
```

Beim ersten Start fragt Claude Code nach einem **API-Key von Anthropic**. Den bekommst du auf [console.anthropic.com](https://console.anthropic.com) — Konto anlegen, Key erstellen, einfügen. Fertig.

{{< rawhtml >}}
<!-- [LAYOUT: Callout-Box "Kosten"] -->
{{< /rawhtml >}}

> **Was kostet das?** Die Installation ist kostenlos. Der API-Key wird nach Nutzung abgerechnet. Für den Einstieg und normale Nutzung rechne mit 5–15 € pro Monat — je nachdem wie intensiv du arbeitest.

---

## Anleitung: Claude Code auf dem PC (Windows) installieren

{{< rawhtml >}}
<!-- [LAYOUT: Nummerierte Schritt-für-Schritt Sektion] -->
{{< /rawhtml >}}

### Schritt 1 — Node.js installieren

Gehe auf [nodejs.org](https://nodejs.org) und lade die **LTS-Version** herunter (der linke Button). Den Installer ausführen, alles auf Standard lassen, durchklicken.

Prüfen ob es funktioniert hat: Windows-Taste drücken, `cmd` eingeben, Enter. Im schwarzen Fenster:

```
node --version
```

Du siehst eine Versionsnummer? Gut. Weiter.

### Schritt 2 — Claude Code installieren

Im selben schwarzen Fenster (Eingabeaufforderung):

```
npm install -g @anthropic-ai/claude-code
```

{{< rawhtml >}}
<!-- [LAYOUT: Callout-Box "Stolperfalle Windows"] -->
{{< /rawhtml >}}

> **Stolperfalle Windows:** Falls eine Fehlermeldung über "Ausführungsrichtlinien" erscheint, öffne die Eingabeaufforderung als Administrator (Rechtsklick → Als Administrator ausführen) und führe zuerst aus: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

### Schritt 3 — Starten

```
claude
```

API-Key eingeben — fertig. Du bist drin.

---

## Was jetzt?

Dieser Blog zeigt Schritt für Schritt was ich mit Claude Code baue. Ohne Programmierkenntnisse. Mit Anleitungen zum Nachmachen.

Du brauchst keinen Kurs dafür — aber ich empfehle ihn trotzdem. Nicht weil er Pflicht ist, sondern weil er den Einstieg ins Terminal deutlich angenehmer macht.
