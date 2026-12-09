# RaphaelRaabe.github.io

Offizielle Webseite des Künstlers Raphael Raabe.

## Neue Bilder hinzufügen

Bilder (JPG) einfach in den passenden Ordner hochladen, z. B. über die GitHub-Weboberfläche
(*Add file → Upload files*):

| Galerie (DE / EN)        | Ordner                     |
| ------------------------ | -------------------------- |
| Menschen / People        | `assets/paintings/menschen/` |
| Tiere / Animals          | `assets/paintings/tiere/`    |
| Andere / Miscellaneous   | `assets/paintings/andere/`   |

Die Bilder erscheinen nach Dateinamen sortiert. Hugo erzeugt beim Build automatisch:

- Vorschaubilder (WebP, 360 px und 720 px breit)
- eine auf max. 1600 px verkleinerte Version für die Großansicht (falls das Bild größer ist)
- die richtige Ausrichtung anhand der EXIF-Daten (z. B. bei Handyfotos)

### Titelbild einer Galerie ändern

Die Karten auf der Startseite zeigen je ein Titelbild. Welches, steht in der Galerie-Datei unter
`content/galerie/` im Feld `cover` (in der `.de.md`- **und** der `.en.md`-Datei), z. B.:

```yaml
cover: eichhoernchen.jpg
```

Fehlt das Feld oder gibt es die Datei nicht, wird das erste Bild der Galerie verwendet.

Nach jedem Push auf `master` baut und veröffentlicht GitHub Actions die Seite automatisch.

## Lokale Entwicklung

Voraussetzung: [Hugo](https://gohugo.io/) (extended) in der Version, die in
`.github/workflows/hugo.yml` (`HUGO_VERSION`) steht.

```sh
hugo server        # Entwicklungsserver auf http://localhost:1313/
hugo build --gc    # fertige Seite nach ./public/ bauen
```

## Aufbau

```
assets/
  css/                   Stylesheets je Bereich (werden zu einer Datei gebündelt)
  images/                Profilbild
  paintings/<galerie>/   Bilder der Galerien
  vendor/photoswipe/     PhotoSwipe (Lightbox)
content/
  _index.{de,en}.md      Startseite (Text vor <!--more--> = Einleitung oben)
  galerie/*.{de,en}.md   Galerieseiten (Titel, URL, Menü, Bildordner)
  impressum.de.md        Impressum (nur Deutsch)
i18n/                    Übersetzte Textbausteine
layouts/                 Hugo-Templates
static/                  Unverändert ausgelieferte Dateien (CNAME, Favicon, Schriften)
hugo.toml                Konfiguration (Sprachen, URLs, Bildgrößen)
```

## Veröffentlichung

Der Workflow `.github/workflows/hugo.yml` baut die Seite und veröffentlicht sie über GitHub Pages.
Einmalig nötig: unter *Settings → Pages → Build and deployment* als *Source* „GitHub Actions“ wählen.

## Referenzen

### Benutzte Webtechnologien

- [Hugo Static Site Generator](https://gohugo.io/)
- [PhotoSwipe](https://photoswipe.com/)
- [Cormorant Garamond](https://github.com/CatharsisFonts/Cormorant) (SIL Open Font License)

### Benutzte Sprachen

- Markdown
- Hypertext Markup Language 5 (HTML5)
- Cascading Style Sheets (CSS)
- JavaScript
- Go Templates
