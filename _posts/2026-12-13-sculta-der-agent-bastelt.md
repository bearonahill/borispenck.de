---
title: "Sculta, oder: Der Agent fängt an zu basteln"
description: "Ein winziges Rust-Programm, mit dem KI-Agenten 3D-Modelle bauen. Ein paar Gedanken dazu, was das für 3D-Druck und Spiele heißen könnte."
tags: [3D, KI-Agenten, 3D-Druck, Spiele]
---

Bin gestern über [Sculta](https://github.com/wrong-nebula/sculta) gestolpert. Das Ding ist erst Anfang Dezember aufgetaucht und hat schon über 22.000 Sterne auf GitHub. Da wollte ich wissen, was dahintersteckt.

Kurz gesagt: eine 3D-Modellier-Engine, gebaut für KI-Agenten. Kein Fenster, keine Oberfläche, nur ein 1,7 MB kleines Rust-Programm. Die Idee ist, Blender zu ersetzen, wenn ein Agent im Hintergrund etwas modellieren soll. Bisher hieß das nämlich: knapp ein Gigabyte Blender starten und Python-Skripte schreiben, die mit durchnummerierten Eckpunkten jonglieren. Für ein Sprachmodell ist das ziemlich fehleranfällig.

Bei Sculta beschreibt man stattdessen, was man haben will:

```text
units("mm")
halter = box(60, 30, 4)
  | bevel(vertical, 3)
  | cut(cyl(1.7, 10), at=[(-24, -9, 0), (-24, 9, 0), (24, -9, 0), (24, 9, 0)])
```

Eine Platte mit abgerundeten Ecken und vier Löchern. Kanten heißen `vertical` oder `top` statt „Eckpunkt 17 bis 23“. Das versteht ein Sprachmodell einfach besser. Dazu kommt, dass Sculta streng ist: Ergibt eine Operation keinen sauberen, geschlossenen Körper, wird sie zurückgerollt. Und der Agent kann sich sein Ergebnis als Bild anschauen und nachbessern.

Laut den Benchmarks des Projekts brauchen Modelle damit deutlich weniger Tokens und liefern öfter korrekte Teile als mit Blender. Die Zahlen hat das Projekt allerdings selbst gemessen, und zwar an technischen Teilen wie Flanschen und Muttern. Ich würde sie also nicht auf die Goldwaage legen.

## Was mich daran reizt: 3D-Druck

Hier wird's für mich spannend. Es gibt eine Erweiterung, die Drucker von Bambu, Prusa, Voron und Co. kennt und vor dem Export prüft, ob ein Teil überhaupt druckbar ist: Wände zu dünn, Überhänge zu steil, schwebende Inseln, passt nicht aufs Bett. Am Ende kommt eine 3MF-Datei raus, in der bei Mehrfarbdruckern sogar die Farben schon den Spulen zugeordnet sind.

Ich stelle mir das so vor: „Mach mir einen Halter für dieses Kabel, 8 mm, zum Anschrauben.“ Der Agent baut das, prüft es, korrigiert es und ich lege die Datei in den Slicer. Und wenn's nicht passt, ändere ich eine Zahl statt alles neu zu zeichnen. Für die ganzen kleinen Haushaltsteile, für die ich nie Lust hatte, CAD aufzumachen, klingt das ziemlich verlockend.

## Und Spiele?

Da bin ich zurückhaltender. Sculta kann Modelle als glTF exportieren, mit Materialien und UVs. Für Kisten, Rohre, Wandstücke oder einen schnellen Graybox-Level reicht das sicher. Und weil das Ganze auch als kleines WebAssembly-Modul im Browser läuft, könnte man sich Spiele vorstellen, die Objekte zur Laufzeit aus einer Beschreibung erzeugen. Eine Anbindung an Unreal ist geplant, aber noch nicht da.

Charaktere, Gesichter, alles Organische ist dagegen nicht sein Ding. Und ein technisch sauberes Modell ist noch lange kein schönes. Ich sehe das eher als Werkzeug für die langweiligen Teile, nicht als Ersatz für jemanden, der ein Auge für sowas hat.
