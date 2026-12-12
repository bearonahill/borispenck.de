# borispenck.de

Ein schlichtes Jekyll-Blog: eine Übersichtsseite, Detailseiten pro Beitrag, Impressum und Datenschutz. Gehostet auf GitHub Pages.

## Neuen Beitrag schreiben

Eine Datei in `_posts/` anlegen, Name: `JJJJ-MM-TT-titel-als-url.md`

```markdown
---
title: Mein Titel
description: Ein Satz als Teaser für die Übersicht.
tags: [Optional, Schlagworte]
---

Hier beginnt der Text in Markdown.
```

Bilder nach `assets/img/` legen und mit `![Beschreibung](/assets/img/datei.jpg)` einbinden.

## Lokal ansehen

Am einfachsten mit Docker (gleiche Umgebung wie GitHub Pages):

```bash
docker run --rm -it -p 4000:4000 -v "$PWD":/srv/jekyll jekyll/jekyll:3.8 jekyll serve --livereload
```

Oder mit einer aktuellen Ruby-Version (z. B. `brew install ruby`):

```bash
bundle install
bundle exec jekyll serve
```

Danach unter http://localhost:4000 öffnen.

## Veröffentlichen auf GitHub Pages

1. Repository auf GitHub anlegen und diesen Ordner auf den Branch `main` pushen.
2. Auf GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions** wählen.
3. Jeder Push auf `main` baut und veröffentlicht die Seite automatisch (`.github/workflows/pages.yml`).

### Eigene Domain borispenck.de

1. **Settings → Pages → Custom domain**: `borispenck.de` eintragen, danach „Enforce HTTPS“ aktivieren.
2. Beim Domain-Anbieter DNS-Einträge setzen:
   - `A`-Records für `borispenck.de` auf `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - optional `AAAA`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` für `www` auf `<github-benutzername>.github.io`

Ohne eigene Domain in `_config.yml` `url` auf `https://<benutzer>.github.io` setzen und – falls das Repo nicht `<benutzer>.github.io` heißt – `baseurl` auf `/<repo-name>`.

## Anpassen

| Was | Wo |
| --- | --- |
| Titel, Untertitel, Überschriften | `_config.yml` |
| Angaben für Impressum & Datenschutz | `_config.yml` → `legal` |
| Farben (hell & dunkel) | `assets/css/main.css`, ganz oben |
| Hügel-Silhouette | `_includes/sky.html` |

> Impressum und Datenschutzerklärung sind sorgfältig formulierte Vorlagen, aber keine Rechtsberatung. Bitte vor dem Livegang prüfen.
