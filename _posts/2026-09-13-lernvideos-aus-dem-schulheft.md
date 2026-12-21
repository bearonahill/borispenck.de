---
title: "Lernvideos aus dem Schulheft"
description: "Arbeitsblätter abfotografieren, Claude macht Folien und Sprechertext, ElevenLabs spricht. Ein kleiner Workflow für Lernvideos."
tags: [KI, Schule, Claude, ElevenLabs]
---

Lernen aus Arbeitsblättern ist zäh. Ein kurzes Video, das einem den Stoff erklärt, geht oft besser rein. Nur macht so ein Video normalerweise niemand, weil es Stunden dauert. Mit Claude und ElevenLabs geht das inzwischen erstaunlich schnell. So sieht der Ablauf aus.

## 1. Alles abfotografieren

Arbeitsblätter, Heftseiten, Tafelbilder, die Seite im Buch. Einfach mit dem Handy fotografieren, gerade von oben und mit gutem Licht. Dann alle Fotos in einen Chat mit Claude laden. Claude kann Handschrift und Tabellen meist erstaunlich gut lesen.

Als Erstes lasse ich mir den Stoff zusammenfassen und frage, was davon wirklich wichtig ist:

```text
Das sind die Unterlagen für die Bio-Arbeit am Freitag, 7. Klasse.
Fasse den Stoff zusammen und sag mir, was davon die Kernpunkte sind.
```

Lohnt sich, das kurz gegenzulesen. Wenn Claude etwas falsch verstanden hat, merkt man es hier noch, bevor es im Video landet.

## 2. Folien oder Animation als Artefakt

Dann soll Claude daraus Folien bauen, als Artefakt direkt im Chat:

```text
Mach daraus 6–8 Folien für ein Lernvideo. Große Schrift, wenig Text,
eine klare Grafik pro Folie. Mit Pfeiltasten durchklickbar.
```

Wer es lebendiger mag, fragt nach Animation: ein Diagramm, das sich Schritt für Schritt aufbaut, oder eine Zeitleiste, die mitläuft. Das klappt besonders gut bei Abläufen wie der Fotosynthese oder dem Wasserkreislauf. Gefällt etwas nicht, sagt man es einfach: „Folie 3 ist zu voll“, „Farben ruhiger“, „mehr wie eine Tafelzeichnung“.

## 3. Der Sprechertext

Im selben Chat schreibt Claude dann den Text dazu, Folie für Folie:

```text
Schreib einen Sprechertext für die Folien. Locker, für eine 12-Jährige,
pro Folie 20–30 Sekunden. Markiere, wo die nächste Folie kommt.
```

Ich lese den Text einmal laut. Was sich komisch anfühlt, klingt auch gesprochen komisch.

## 4. Die Stimme mit ElevenLabs

Den Text kopiert man zu [ElevenLabs](https://elevenlabs.io), sucht sich eine Stimme aus und lässt ihn vorlesen. Am besten Folie für Folie als einzelne Abschnitte, dann kann man einzelne Stellen neu erzeugen, ohne alles nochmal zu machen. Deutsch klingt da inzwischen wirklich natürlich, inklusive Betonung und Pausen. Am Ende hat man ein paar MP3-Dateien.

## 5. Zusammenbauen

Bleibt nur noch, Bild und Ton zusammenzubringen. Dafür das Artefakt als Video exportieren, das Video und die MP3s zurück in den Chat legen und Claude bitten, beides zusammenzubauen:

```text
Hier ist das Video der Folien und die Sprachaufnahmen, eine pro Folie.
Bau daraus ein Video, bei dem jede Folie so lange steht wie ihr Ton.
```

Kein Schnittprogramm, kein Herumschieben von Tonspuren.

Fertig ist ein Video von drei, vier Minuten.
