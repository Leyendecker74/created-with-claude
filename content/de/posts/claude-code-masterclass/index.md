---
title: "Claude Code Masterclass: wie ich eingestiegen bin — und wie du startest"
date: 2026-04-10
draft: false
tags: ["claude-code", "masterclass", "installation", "anfänger"]
description: "Kostenlose Videos gesehen, Vollgas-Entscheidung getroffen, zwei Stunden ausprobiert — und dann war klar: das ist kein Chatbot."
---

Meine Kollegen dachten, ich lerne kochen. Nein, ich kaufe einen Online-Kurs über ein Terminal-Tool. Gleiche Verwirrung.

Das war im April 2026. Ich hatte ein paar kostenlose Videos von Leo Everlast gesehen — ruhig erklärt, kein Hype, kein "KI verändert alles". Einfach gezeigt wie das Ding funktioniert. Irgendwann dachte ich: Vollgas oder gar nicht. Also Kurs gekauft.

Was danach kam, hat mich mehr überrascht als der Kurs selbst.

---

## Zwei Stunden die alles verändert haben

Ich habe einfach angefangen. Kein Plan, kein Ziel — Claude Code geöffnet und zwei Stunden lang ausprobiert.

Irgendwann in dieser Zeit ist mir klar geworden: Das ist kein Chatbot. Das ist ein Werkzeug.

Im Browser fragst du Claude etwas. Im Terminal gibst du Claude eine Aufgabe — und es erledigt sie. Es liest deine Dateien, schreibt Code, führt Befehle aus. Das ist der Unterschied zwischen "Kannst du mir erklären wie man einen Nagel einschlägt?" und jemandem der einfach den Hammer nimmt.

---

## Mein erstes eigenes Projekt

Nach diesen zwei Stunden habe ich gemerkt: Meine Eingaben sind schlecht. Claude kann nur so gut sein wie das was ich ihm sage.

Also habe ich mir einen Prompt-Coach eingerichtet — ein kleines Setup das nach jeder meiner Eingaben automatisch Feedback gibt.

Kein Tutorial. Kein Kurs-Video. Einfach ein Problem erkannt und gelöst. Das war mein erstes selbst gelöstes Problem. Nicht das letzte.

---

## Was mein Umfeld dazu sagt

Die meisten meiner Kollegen und Bekannten verstehen noch nicht was hier gerade passiert. Das ist nicht böse gemeint — die Tragweite ist von außen schwer zu sehen.

Macht nichts. Ich baue weiter.

---

## Welche Version brauchst du?

Claude Pro kostet 20 Euro im Monat — und das war's. Kein Taschenrechner, keine Überraschung am Monatsende. Du bekommst Claude im Browser plus Claude Code mit einem großzügigen Nutzungslimit.

Für wen das Sinn macht: Wer ausprobieren will ohne sich zu ruinieren. Wer einfach loslegen will ohne sich vorher durch Abrechnungsmodelle zu kämpfen. Und wer — wie ich — lieber einen festen Betrag im Kopf hat als offene Rechnungen.

Meine Empfehlung: Fang mit Pro an. Wenn du irgendwann merkst dass dir das nicht mehr reicht, weißt du schon genug um den nächsten Schritt zu machen.

---

## Wie du startest — Installation auf dem Mac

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

Beim ersten Start wirst du nach deinen Anmeldedaten gefragt. Claude Pro Konto anlegen auf [claude.ai](https://claude.ai) — fertig. Du bist drin.

---

## Was jetzt?

Auf diesem Blog zeige ich Schritt für Schritt, was ich baue. Ohne Programmierkenntnisse. Mit Anleitungen zum Nachmachen.
