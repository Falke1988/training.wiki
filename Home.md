# Trainingsplan-App

Kleine Web-App für unsere Trainingspläne im Studio. Jeder meldet sich mit Namen und PIN an und sieht nur seinen eigenen Plan.

**Link:** https://falke1988.github.io/training/

---

## Funktionen

- 6 Wochen pro Plan, die aktuelle Woche öffnet automatisch
- Jede Übung mit Gewicht, Sätzen und Wiederholungen
- Sätze einzeln abhaken, eine Übung wird grün, wenn alle Sätze erledigt sind
- Fortschritt pro Woche auf den Wochen-Tasten (z. B. `12/32` oder `✓`)
- Tabelle „Steigerung über 6 Wochen“ mit allen Gewichten
- „Diese Woche zurücksetzen“ und „Alles zurücksetzen“ (zweimal tippen zum Bestätigen)
- Alle Sätze einer Woche erledigt → **Gut gemacht, MASCHINDL!**
- Funktioniert offline, nachdem die App einmal mit Internet geöffnet wurde

---

## Am iPhone installieren

1. Link oben in **Safari** öffnen (nicht in Chrome oder einer anderen App).
2. Unten auf **Teilen** (Quadrat mit Pfeil) tippen.
3. **„Zum Home-Bildschirm“** wählen und auf **Hinzufügen** tippen.
4. Die App ab jetzt immer über das Hantel-Symbol „Training“ öffnen.

Bei Android in Chrome geht es über **⋮ → „Zum Startbildschirm hinzufügen“**.

---

## Anmelden

- Namen antippen und die 4-stellige PIN eingeben.
- Man bleibt auf dem Handy angemeldet, bis man oben auf **Abmelden** tippt.
- Die PIN bekommst du von Hannes. **PINs werden hier nicht eingetragen**, weil dieses Wiki öffentlich ist.

---

## Gut zu wissen

- Die Häkchen werden **nur auf dem eigenen Handy** gespeichert. Auf einem anderen Gerät beginnt man leer.
- Öffnet man die App wochenlang nicht, kann iOS den Offline-Speicher löschen. Dann einmal mit Internet öffnen.
- Die PIN hält nur Neugierige fern. Die Pläne stehen im Quelltext und sind kein Geheimnis.

---

## Für Admins

### Änderungen online stellen
1. Im Repository **Add file → Upload files** wählen.
2. Geänderte Dateien hineinziehen (meist `index.html` und `sw.js`).
3. **Commit changes** klicken.
4. Unter **Actions** warten, bis der grüne Haken da ist (1–2 Minuten).
5. Am Handy die App mit Internet öffnen, ganz schließen und wieder öffnen.

### Neue Version erzwingen
In `sw.js` die Versionsnummer erhöhen, z. B. `training-v4` → `training-v5`. Dann laden alle Handys die neue Fassung.

### Neue Person oder neuer Plan
In `index.html` im Block `PLANS` einen Eintrag ergänzen:

```js
neuername:{name:"Anzeigename",pin:"<SHA-256-Hash>",ex:[
  {n:"Übungsname",g:"Muskelgruppe",s:3,r:12,w:[10,10,12.5,12.5,15,15]},
  {n:"Radergometer",g:"Kardio",s:1,r:"10 min",k:1},
  {n:"Bauchpressen",g:"Bauch",s:3,r:12,bw:1}
]},
```

| Feld | Bedeutung |
|---|---|
| `n` | Name der Übung |
| `g` | Muskelgruppe (Zusatz wie „· pro Hantel“ möglich) |
| `s` | Sätze |
| `r` | Wiederholungen, bei Kardio Text wie `"10 min"` |
| `w` | Gewicht in kg für Woche 1–6 |
| `k:1` | Kardio-Übung (nur ein Häkchen „Erledigt“) |
| `bw:1` | Körpergewicht, kein Gewicht |

Das Symbol der Übung wird über den Namen automatisch gewählt.

### PIN ändern
Der PIN-Eintrag ist der **SHA-256-Hash** von `name:pin`, klein geschrieben, z. B. `hannes:1234`.

PowerShell:
```powershell
$t="hannes:1234"
[BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes($t))).Replace("-","").ToLower()
```
Das Ergebnis in `index.html` beim jeweiligen `pin:"…"` einsetzen.

### Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App inkl. Pläne |
| `sw.js` | Offline-Speicher und Updates |
| `manifest.webmanifest` | Name und Symbol am Home-Bildschirm |
| `icon-180/192/512.png` | App-Symbol |
