---
title: "Monitor Switcher: Die Tastatur als KVM-Switch"
description: "Ein kleines Menüleisten-Tool für den Mac: Wechselt die Tastatur zum anderen Rechner, schaltet der Monitor gleich mit um."
tags: [App, Mac, Werkzeug]
---

Die Ausgangslage ist simpel: ein Monitor, zwei Macs, eine Tastatur. Viele Keychron-Tastaturen können mit mehreren Rechnern gekoppelt sein und wechseln per Fn + 1 und Fn + 2 zwischen ihnen. Das ist praktisch, bis man merkt, dass der Monitor davon nichts mitbekommt. Also doch wieder hinter den Bildschirm greifen und im Menü den Eingang umstellen.

[Monitor Switcher](https://bearonahill.com/monitor-switcher/) nimmt einem genau das ab. Schickt man die Tastatur zum anderen Mac, folgt der Monitor. Holt man sie zurück, kommt der Monitor auch zurück.

## Wie es aufgebaut ist

Beide Macs bleiben am Monitor angeschlossen, der eine über USB-C, der andere über HDMI. Die App läuft nur auf einem davon, dem USB-C-Mac. Auf dem zweiten muss nichts installiert werden.

Der Trick ist eigentlich ein Umweg: Die App schaut nicht auf den anderen Mac, sondern auf die Tastatur. Wechselt die Tastatur per Tastenkombination weg, trennt sie sich vom Mac mit der App. Das ist das Signal. Die App sagt dem Monitor dann, er soll auf HDMI umschalten. Kommt die Tastatur zurück, geht es wieder auf USB-C.

## Woher sie es weiß

Zwei Quellen melden, was mit der Tastatur passiert. Die eine merkt sofort, wenn macOS die Tastatur als Eingabegerät anmeldet oder abmeldet, egal ob klassisches Bluetooth oder Bluetooth Low Energy. Die andere kennt auch gekoppelte Tastaturen, die gerade ausgeschaltet sind. So kann man seine Tastatur schon auswählen, bevor man sie einschaltet.

Das läuft komplett ereignisgesteuert, ohne dass ständig nachgefragt wird. Und weil Bluetooth manchmal kurz abreißt und sich neu verbindet, wartet die App 1,5 Sekunden, bevor sie reagiert. Sonst würde der Monitor bei jedem Wackler fünfmal hin- und herschalten.

Was mir gut gefällt: Die App braucht keine besonderen Rechte. Sie öffnet die Tastatur nie, liest also keine Tastendrücke mit, und macOS fragt deshalb auch nicht nach der Erlaubnis zur Eingabeüberwachung.

## Wie der Monitor umschaltet

Das eigentliche Umschalten erledigt [m1ddc](https://github.com/waydabber/m1ddc), ein kleines Kommandozeilen-Tool. Es spricht über DDC/CI mit dem Monitor, dem Kanal, über den man auch Helligkeit oder Eingang per Software einstellen kann. Jeder Eingang hat dort eine Nummer, USB-C ist zum Beispiel oft 27 und HDMI 1 die 17. Welche Nummer für welchen Fall gilt, stellt man in der App ein. Ist der Monitor gerade erst am Aufwachen, versucht sie es bis zu viermal.

## Einrichten

Zuerst m1ddc installieren:

```
brew install m1ddc
```

Dann entweder die fertige App laden und in den Programme-Ordner ziehen oder den Code von [GitHub](https://github.com/bearonahill/monitor-switcher) holen und selbst bauen. Danach in der Menüleiste „Watch Keyboard“ wählen und die eigene Tastatur aussuchen. Das Symbol ist ausgefüllt, solange die Tastatur verbunden ist. Beim Anmelden startet die App von selbst.

Voraussetzung sind macOS 26 und ein Mac mit Apple-Chip. Wer keine Tastatur mit mehreren Kanälen hat, kann sie übrigens auch einfach aus- und einschalten. Das reicht der App als Signal genauso.
