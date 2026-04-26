# SVG Pattern Generator

**Live Demo:** https://garconai93.github.io/svg-pattern-generator

Generator interactiv de pattern-uri SVG pentru fundaluri web. Alege din 23 de tipuri de pattern-uri, setează culori, scală, rotație și opacitate, apoi copiază codul SVG, CSS sau Data URI — gata de folosit în orice proiect.

---

## 🎯 Ce face aplicația

- **23 tipuri de pattern-uri:** dots, stripes, chevron, grid, zigzag, crosses, triangles, hexagons, diamonds, waves, zigzag2, circles, squares, hearts, stars, plus, X marks, arrows, diagonal lines, dots2, dots3, concentric circles
- **Color picker** pentru foreground și background cu palete predefinite
- **Controls interactive:** scale (5-80px), rotation (0-360°), opacity (0-100%)
- **Live tile preview** — vedeți pattern-ul repetat exact cum va arăta ca fundal
- **4 moduri de export:** SVG complet, CSS `background-image`, Data URI, download SVG
- **Dark mode** toggle
- **Fully responsive** — funcționează pe desktop și mobil

---

## 🚀 Cum o folosești

1. **Deschide:** https://garconai93.github.io/svg-pattern-generator
2. **Alege pattern-ul** din dropdown (panoul din stânga)
3. **Setează culorile** — folosește color picker-ul sau paletele predefinite
4. **Ajustază** scale, rotation, opacity cu sliderele
5. **Copiază** ce ai nevoie:
   - 📋 **Copy SVG Code** — cod SVG complet
   - 🎨 **Copy CSS** — string gata de lipit în CSS
   - 🔗 **Copy Data URI** — data URI pentru inline styling
   - 💾 **Download SVG** — salvează fișierul SVG

---

## 🎨 Output-uri disponibile

| Output | Ce primești |
|--------|-------------|
| **SVG Code** | `<svg>` complet cu defs + pattern, gata de salvat ca `.svg` |
| **CSS** | `background-image: url("data:image/svg+xml...")` + size + repeat |
| **Data URI** | `data:image/svg+xml;charset=utf-8,...` pentru inline styles |
| **Download** | Fișier `.svg` salvat direct pe disc |

---

## 💰 Monetizare

### Gumroad
[**SVG Pattern Pack — 100 patterns pentru backgrounds, UI, branding**](https://garcon.gumroad.com/l/svg-pattern-pack)
> Colecție de 100 pattern-uri SVG de înaltă calitate, organizate pe categorii: geometric, organic, floral, abstract. Perfecte pentru backgrounds, UI design, branding și marketing materials.

### Ko-fi
[**Custom Pattern Request**](https://ko-fi.com/garconai)
> Comandă un pattern SVG personalizat pe baza descrierii tale. Explică ce ai nevoie — formă, stil, culori, utilizare — și primești pattern-ul în 24-48h.

---

## 📸 Demo Description

Aplicația are un layout în două coloane:
- **Panoul stâng (control panel):** selector pattern, color pickers, palete de culori, sliders pentru scale/rotation/opacity, butoane de export, output box cu codul generat
- **Zona dreaptă (preview):** box mare care arată pattern-ul tile-uit ca fundal, exact cum va arăta în producție. Preview-ul este responsive și actualizează live la fiecare modificare

Interfața suportă **dark mode** (toggle în colțul din dreapta sus) și include o varietate de palete de culori predefinite pentru selecție rapidă.

---

## 🛠️ Tech Stack

- **Plain HTML5 / CSS3 / Vanilla JS** — fără dependențe
- **Single file** — sub 150 linii de cod
- **Hosting:** GitHub Pages
- **SVG generation** — programatic, în browser

---

## 📁 Repository Structure

```
svg-pattern-generator/
├── index.html    # Aplicația completă (HTML + CSS + JS)
└── README.md     # Documentația
```

---

Made with ❤️ by [Garcon AI](https://garconai93.github.io)