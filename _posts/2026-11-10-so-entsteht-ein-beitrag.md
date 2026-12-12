---
title: So entsteht ein Beitrag
description: Eine kurze Anleitung für dieses Blog – und gleichzeitig eine Vorschau aller Formatierungen, die hier möglich sind.
tags: [Anleitung, Markdown]
---

Neue Beiträge sind einfache Markdown-Dateien im Ordner `_posts`. Der Dateiname beginnt mit dem Datum, danach folgt der Titel als URL-Teil:

```text
_posts/2026-11-10-so-entsteht-ein-beitrag.md
```

## Der Kopf eines Beitrags

Oben in jeder Datei steht ein kleiner Block mit Metadaten, das sogenannte *Front Matter*:

```yaml
---
title: So entsteht ein Beitrag
description: Ein Satz, der auf der Übersicht als Teaser erscheint.
tags: [Anleitung, Markdown]
---
```

Danach folgt der eigentliche Text. Nach einem `git push` baut GitHub die Seite automatisch neu – meist in unter einer Minute.

## Was alles geht

Text kann **fett**, *kursiv* oder als `Code` gesetzt werden. [Links](https://jekyllrb.com) sind unterstrichen und in der Akzentfarbe.

### Listen

- Ungeordnete Listen für lose Gedanken
- Nummerierte Listen für Schritte
- Verschachtelt geht auch:
  - wie hier

### Zitate

> Einfachheit ist die höchste Stufe der Vollendung.

### Code

```js
function greet(name) {
  // Begrüßt freundlich
  return `Hallo, ${name}!`;
}
```

### Tabellen

| Was          | Wo               |
| ------------ | ---------------- |
| Beiträge     | `_posts/`        |
| Bilder       | `assets/img/`    |
| Einstellungen| `_config.yml`    |

### Trennlinie

Drei Bindestriche ergeben einen ruhigen Abschnittswechsel:

---

Das war's. Mehr braucht ein Blog nicht.
