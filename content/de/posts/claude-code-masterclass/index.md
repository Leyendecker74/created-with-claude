---
title: "Claude Code Masterclass — wie alles begann"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "anfänger"]
description: "Ich habe die Claude Code Masterclass von Everlast gekauft, mehrfach durchgearbeitet — und hier ist was ich gelernt habe. Plus: So installierst du Claude Code auf Mac und PC."
cover:
  image: ""
  alt: ""
---

Am 10. April 2026 habe ich die **Claude Code Masterclass von Everlast** gekauft. Das war der Startschuss für diesen Blog.

## Warum ich mir die Masterclass geholt habe

Ich bin Fotograf — kein Entwickler. Ich hatte Claude schon eine Weile im Browser genutzt, aber das Gefühl nicht losgelassen, dass da noch mehr drin steckt. Ein Freund hat mir erzählt, dass Claude Code direkt im Terminal läuft und dort viel mächtiger ist. Das hat mich neugierig gemacht.

Die Masterclass von Everlast war genau das Richtige: Kein Fachchinesisch, klarer Aufbau, echte Beispiele.

## Was ich aus der Masterclass mitgenommen habe

Ich habe sie nicht einmal, sondern **mehrmals** durchgearbeitet. Beim ersten Mal habe ich vieles nur halb verstanden. Beim zweiten Mal hat es klick gemacht. Beim dritten Mal habe ich angefangen, eigene Projekte umzusetzen.

Die wichtigsten Erkenntnisse:

- Claude Code ist kein Chat — es ist ein **Werkzeug im Terminal**
- Man muss nicht programmieren können — man muss nur klar beschreiben können
- Der Kontext ist entscheidend: Je mehr ich Claude über mein Projekt erkläre, desto besser das Ergebnis
- Kleine Schritte schlagen große Sprünge: lieber einen klaren Schritt nach dem anderen

## Und dann?

Dieser Blog ist das Ergebnis. Ich dokumentiere hier alles, was ich mit Claude Code baue — mit vollständiger Anleitung, damit du es nachmachen kannst.

Du brauchst dafür keine Programmierkenntnisse. Versprochen.

---

## Anleitung: Claude Code auf dem Mac installieren

### Schritt 1: Homebrew installieren

Homebrew ist ein Hilfsprogramm, das die Installation von anderen Programmen vereinfacht. Öffne das Terminal (zu finden unter Programme → Dienstprogramme → Terminal) und füge diesen Befehl ein:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Bestätige mit Enter und folge den Anweisungen. Das dauert ein paar Minuten.

### Schritt 2: Node.js installieren

Claude Code läuft auf Basis von Node.js. Mit Homebrew ist die Installation einfach:

```bash
brew install node
```

Prüfen ob es geklappt hat:

```bash
node --version
```

Du solltest eine Versionsnummer sehen, z.B. `v22.0.0`.

### Schritt 3: Claude Code installieren

```bash
npm install -g @anthropic-ai/claude-code
```

### Schritt 4: Claude Code starten

```bash
claude
```

Beim ersten Start wirst du nach deinem **Anthropic API-Key** gefragt. Den bekommst du auf [console.anthropic.com](https://console.anthropic.com) — dort musst du ein Konto anlegen und einen Key erstellen.

Fertig. Du bist drin.

---

## Anleitung: Claude Code auf dem PC (Windows) installieren

### Schritt 1: Node.js installieren

Gehe auf [nodejs.org](https://nodejs.org) und lade die **LTS-Version** herunter (der linke grüne Button). Führe den Installer aus und klicke dich durch — alles auf Standard lassen.

Prüfen ob es geklappt hat: Öffne die **Eingabeaufforderung** (Windows-Taste → „cmd" eingeben → Enter) und tippe:

```
node --version
```

Du solltest eine Versionsnummer sehen.

### Schritt 2: Claude Code installieren

In der Eingabeaufforderung:

```
npm install -g @anthropic-ai/claude-code
```

### Schritt 3: Claude Code starten

```
claude
```

Beim ersten Start wirst du nach deinem **Anthropic API-Key** gefragt. Den bekommst du auf [console.anthropic.com](https://console.anthropic.com).

---

## Häufige Fragen

**Kostet Claude Code etwas?**
Die Installation ist kostenlos. Du brauchst aber einen Anthropic API-Key — der wird nach Nutzung abgerechnet. Für den Einstieg reichen wenige Euro pro Monat.

**Muss ich programmieren können?**
Nein. Du beschreibst auf Deutsch (oder Englisch) was du möchtest — Claude Code erledigt den Rest.

**Was kann ich damit bauen?**
Genau das zeige ich auf diesem Blog. Schau einfach in die anderen Posts.
