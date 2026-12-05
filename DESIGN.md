# DESIGN.md · ceymi.de

Regeln für alle Seiten von ceymi.de. Wer hier baut (Mensch oder KI), hält sich daran.

## Haltung
- Ruhig, technisch, hochwertig. Wenig Elemente, viel Raum, feine Linien.
- Stil-Vorbild ist die Reduktion von Linear und Vercel. Nur der Stil, keine Logos, Texte oder Bilder von dort.
- Anonym. Kein Name, keine Adresse, keine Fotos von Personen. Die Figur ist eine Silhouette.
- Themen: Microsoft 365, Identity, Security, Lab. Keine Musik- oder Beats-Elemente.

## Farben
| Rolle | Wert |
|---|---|
| Hintergrund | `#06080C` |
| Hauptlicht, Links, Linien | `#2D7BFF` |
| Helles Blau (Akzent in Serif) | `#7FB0FF` |
| Gold (Knöpfe, Hervorhebung, sparsam) | `#F2A93B` |
| Text | `#ECEBF3` |
| Text gedämpft | `#8A8899` |
| Linie | `rgba(255,255,255,.08)` |

Gold nie flächig, nur für Knöpfe, Zahlen und kleine Akzente. Blau ist das Licht der Szene.

## Schrift
- Überschriften: Instrument Serif (lokal eingebettet, kein Google Fonts). Kursiv für das betonte Wort.
- Fließtext: System-Sans (-apple-system, Segoe UI).
- Labels, Navigation, Knöpfe: Monospace, GROSS, Laufweite .16 bis .3em, 10 bis 12 px.
- Headline-Muster: `Cloud,` (Serif kursiv, hellblau) · `Identity` (Serif, weiß) · `& Security.` (Sans fett, gold).

## Abstände und Raster
- Seitenrand: `max(24px, 50vw - 520px)`, Inhalt maximal ca. 1040 px.
- Abschnitte: 90 bis 120 px Abstand oben.
- Karten: Radius 14 bis 18 px, 1 px Linie, Hintergrund fast transparent.
- Knöpfe: Pille (Radius 999 px), Primär gold mit dunklem Text, Sekundär transparent mit Linie.

## Bewegung
- Scrollen über Lenis, Animationen über GSAP und ScrollTrigger, 3D über three.js. Alles lokal in `fx.js`.
- Bewegungen weich und langsam, keine Sterne, kein Glitzern, kein Wackeln.
- Texte blenden mit leichtem Hochschieben ein (ca. 15 bis 30 px).

## Bilder
- Von ChatGPT, Stil: schwarzer Hintergrund, blaues Hauptlicht, feine Goldkante, glänzende Spiegelungen, kein Text im Bild.
- Format WebP, Dateien flach im Hauptordner (kein Unterordner).

## Seiten
- `index.html` · 3D-Tunnel (Startseite)
- `build.html` · Agenten bauen die Seite live (ceymi.de/build)
