# Anleitung: Neuen Post veröffentlichen

Willkommen! Diese Anleitung zeigt dir, wie du einfach und schnell neue Posts auf deinem Blog veröffentlichst. Keine technischen Kenntnisse nötig — du brauchst nur Claude Code.

---

## 1. Neuen Post erstellen

Öffne Claude Code und schreib diesen Satz:

```
Erstelle einen neuen Post mit dem Titel "Mein Post Titel" für die Sprache DE
```

Claude erstellt dir dann automatisch eine neue Markdown-Datei (eine Textdatei für Blogs) mit all den Feldern, die du brauchst.

**Für einen englischen Post:** Schreib statt `DE` einfach `EN`.

---

## 2. Text schreiben — Das Markdown-Format

Claude hat dir eine Datei erstellt, die so aussieht:

```
---
title: "Mein Post Titel"
date: 2026-04-26
draft: false
tags: ["tag1", "tag2"]
description: "Eine kurze Beschreibung deines Posts"
---

Hier schreibst du deinen Inhalt...
```

Das sieht kompliziert aus, ist aber sehr einfach:

### Die Felder oben (zwischen den `---`)

| Feld | Bedeutung | Beispiel |
|------|-----------|----------|
| **title** | Der Titel deines Posts | `"Meine erste Fotoserie"` |
| **date** | Wann der Post veröffentlicht wird | `2026-04-26` |
| **draft** | `true` = nicht sichtbar ✗ / `false` = sichtbar ✓ | `draft: false` zum Veröffentlichen |
| **tags** | Schlagwörter zum Organisieren | `["fotografie", "natur"]` |
| **description** | Kurze Beschreibung (wird in der Übersicht angezeigt) | `"Fotos vom Spaziergang"` |

### Wichtig: draft-Status

- **`draft: true`** → Der Post ist unsichtbar. Nur du siehst ihn. Gut zum Speichern von Entwürfen.
- **`draft: false`** → Der Post ist öffentlich sichtbar. Das ist der Status zum Veröffentlichen.

### Text schreiben

Unter dem zweiten `---` schreibst du deinen Inhalt ganz normal. Hier ein paar einfache Formatierungen:

```
**fettes Wort**          → wird fett angezeigt
*kursives Wort*          → wird kursiv angezeigt
## Überschrift           → eine große Überschrift
### Kleinere Überschrift → eine kleinere Überschrift
- Punkt 1               → Aufzählungsliste
- Punkt 2
```

**Beispiel:**

```markdown
## Was ich gelernt habe

Das war mein erster Projekt mit Claude Code.

**Wichtiger Punkt:** Es war einfacher als erwartet!

Folgende Schritte haben funktioniert:
- Zuerst die Datei vorbereiten
- Dann Claude Code öffnen
- Schließlich speichern
```

---

## 3. Bilder hinzufügen

### Schritt 1: Bild in den Post-Ordner kopieren

Jeder Post hat seinen eigenen Ordner mit einer `images/`-Mappe. Kopiere deine Fotos dort rein.

**Beispiel-Pfad:**
```
/Users/christian/created-with-claude/content/de/posts/mein-post-titel/images/
```

Dort kopierst du z.B.: `foto-1.jpg`, `foto-2.jpg`, etc.

### Schritt 2: Bild im Text einfügen

Schreib diese Zeile an der Stelle, wo das Bild erscheinen soll:

```markdown
![Beschreibung des Fotos](images/foto-1.jpg)
```

**Was bedeutet das?**
- `![Beschreibung]` → Das ist die Bildbeschreibung. Wichtig für Menschen, die Bilder nicht sehen können.
- `(images/foto-1.jpg)` → Das ist der Dateipfad zum Bild.

**Beispiel:**

```markdown
## Meine Natur-Fotos

Hier sind meine schönsten Aufnahmen:

![Sonnenaufgang über den Bergen](images/sonnenaufgang.jpg)

Dieses Foto entstand early morning bei meinem Spaziergang.

![Detailaufnahme einer Blume](images/blume-nahaufnahme.jpg)
```

---

## 4. Post online stellen — Die 3 Terminal-Befehle

Wenn du mit Schreiben fertig bist, musst du deinen Post ins Internet hochladen. Das funktioniert mit 3 einfachen Befehlen.

### Was ist das Terminal?

Das Terminal ist eine Art Kommando-Zentrale für deinen Computer. Öffne es durch:
- **Mac:** Spotlight (Cmd+Space) → "Terminal" tippen → Enter

### Die 3 Befehle

Öffne das Terminal und tippe diese Befehle nacheinander ein (jeder mit Enter bestätigen):

```bash
cd /Users/christian/created-with-claude
git add .
git commit -m "Neuer Post: Mein Post Titel"
git push
```

**Was passiert da?**

1. **`cd /Users/christian/created-with-claude`**  
   Öffne das Blog-Verzeichnis. (cd = "change directory" = Ordner wechseln)

2. **`git add .`**  
   Packe alle Änderungen (neuer Post, Bilder) ein. (Der Punkt `.` bedeutet: alles)

3. **`git commit -m "..."`**  
   Erstelle einen Speicherpunkt mit einer Nachricht. Die Nachricht sollte beschreiben, was du getan hast.  
   Beispiel: `git commit -m "Neuer Post: Meine Reise nach Island"`

4. **`git push`**  
   Laden Sie den Post ins Internet hoch.

### Dann passiert die Magie

Nach etwa **60 Sekunden** ist dein Post live auf https://leyendecker74.github.io/created-with-claude/

---

## 5. Englische Version — Wie du einen englischen Post erstellst

Wenn du auch ein englisches Abenteuer möchtest (z.B. um Freunde weltweit zu erreichen):

**In Claude Code:**
```
Erstelle einen neuen Post mit dem Titel "My Post Title" für die Sprache EN
```

Das ist es! Claude erstellt dir dann eine englische Datei im richtigen Ordner:
```
/Users/christian/created-with-claude/content/en/posts/my-post-title/
```

Der Aufbau ist genau gleich — nur die Sprache ändert sich.

**Tipp:** Die deutsche und englische Version sind unabhängig. Du kannst auch nur eine Sprache schreiben, wenn du möchtest.

---

## 6. Häufige Fragen

### Kann ich einen Post später bearbeiten?

Ja! Öffne die Datei einfach nochmal, ändere den Text, und fahre mit den 3 Terminal-Befehlen fort.

### Was passiert, wenn ich `draft: true` setze?

Der Post wird nicht öffentlich angezeigt. Du kannst daran arbeiten und ihn später mit `draft: false` veröffentlichen.

### Welche Bildformate funktionieren?

Alle gängigen: `.jpg`, `.png`, `.gif`, `.webp`

### Wie lange dauert es, bis der Post online ist?

Normalerweise etwa **60 Sekunden** nach dem `git push`.

### Was ist dieses "git"-Ding?

Git ist ein Versionskontrollsystem. Es speichert alle Versionen deines Blogs, damit du jederzeit zurückkehren kannst. Für dich als Blogger brauchst du das nicht zu verstehen — du nutzt nur die 3 Befehle.

---

## 7. Schnell-Checkliste

Bevor du `git push` machst, überprüfe nochmal:

- [ ] Titel ist sinnvoll und aussagekräftig
- [ ] Datum stimmt
- [ ] `draft: false` ist gesetzt (wenn es public sein soll)
- [ ] Mindestens 1–2 Tags sind eingetragen
- [ ] Description ist kurz und prägnant
- [ ] Text ist Korrektur gelesen
- [ ] Bilder sind im `images/`-Ordner
- [ ] Bilder sind korrekt im Text verlinkt

---

## Fertig!

Du bist bereit, deinen Blog mit Leben zu füllen! 🚀

Wenn du Fragen hast, öffne Claude Code und frag:  
**"Ich brauche Hilfe bei meinem Blog-Post"**

Claude wird dir Schritt für Schritt helfen.

**Viel Erfolg beim Veröffentlichen!**
