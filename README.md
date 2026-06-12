# Gothic UI Kit

**"From Hell meets high-end editorial — oppressive but elegant."**

A self-contained gothic architecture design system. Dark medieval aesthetic, aged-gold ornament language, monumental Cinzel typography. Open `index.html` directly in your browser — no build step, no dependencies.

---

## Colour palette

| Token | Hex | Role |
|---|---|---|
| `--black` | `#0D0D0D` | Base background |
| `--stone` | `#1A1A2E` | Surface / card background |
| `--blood` | `#6B0F1A` | Destructive / accent |
| `--gold` | `#C9A84C` | Primary ornament / interactive |
| `--bone` | `#E8E2D0` | Body text |
| `--ash` | `#7D7873` | Muted / secondary text |

---

## Typography

| Role | Font | Source |
|---|---|---|
| Display / headings / labels | **Cinzel** (400 · 600 · 700) | Google Fonts |
| Body / prose | **IM Fell English** (400 · italic) | Google Fonts |

---

## Asset list

### SVG ornaments (`assets/`)

| File | Description |
|---|---|
| `tracery-corner.svg` | Gothic filigree corner (top-left). Rotate 90 °/180 °/270 ° for the other three. |
| `fleur-de-lis.svg` | Heraldic gothic lily. |
| `rose-window.svg` | Cathedral rose-window with 12 mullions + foil circles. |
| `quatrefoil.svg` | Four-foil tracery rosette. |
| `portcullis.svg` | Portcullis gate icon (replaces hamburger on mobile nav). |
| `gargoyle.svg` | Perched grotesque silhouette — faint input focus watermark. |
| `diamond-chain.svg` | Repeating pointed-diamond separator chain (horizontal strip). |
| `crenellation.svg` | Battlement strip — merlons + base bar (horizontal, tiles with `background-repeat: repeat-x`). |
| `tex-stone.svg` | Cracked dark stone texture — tileable 512 × 512. |
| `tex-parchment.svg` | Aged parchment texture — tileable 512 × 512. |
| `tex-glass.svg` | Leaded diamond-grid glass — tileable 512 × 512, blood-tinted. |

### CSS components (`styles.css`)

| Class | Component |
|---|---|
| `.gk-nav` | Navigation bar — crenellation top, tracery logo, arch underline |
| `.gk-nav__link` | Nav link with pointed-arch hover underline |
| `.gk-nav__toggle` | Mobile toggle (use with Portcullis SVG) |
| `.crenellation` | Standalone battlement strip — colour via `currentColor` |
| `.corner-wrap` | Corner ornament container with hover glow |
| `.corner-tl/tr/bl/br` | Positional corner modifiers |
| `.gk-divider` | Horizontal divider (rose / fleur / quatrefoil variants) |
| `.gk-divider-diamond` | Diamond-chain repeating row |
| `.gk-divider-column` | Vertical ribbed-column divider |
| `.gk-btn` | Pointed-arch primary button — gold glow + stone reveal on hover |
| `.gk-btn--destructive` | Blood-red destructive button |
| `.gk-btn--icon` | Circular icon button with rose-window frame |
| `.gk-card` | Card — tracery corners + stained-glass arch header |
| `.gk-field` | Text input — bottom rule, gothic corner clips, gargoyle watermark |
| `.gk-check` | Illuminated-manuscript checkbox |
| `.gk-footer` | Footer — arcade crown, ribbed-column dividers, cross-tile base |
| `.cross-tiles` | Repeating cross-tile row |
| `.tex-stone-bg` | Cracked-stone texture CSS background |
| `.tex-parchment-bg` | Parchment texture CSS background |
| `.tex-glass-bg` | Leaded glass texture CSS background |

---

## Usage

### Pointed-arch button
```html
<a class="gk-btn" href="#">Invoke the Rite</a>
<a class="gk-btn gk-btn--destructive" href="#">Condemn</a>
```

### Tracery corner overlay on any container
```html
<div class="corner-wrap" style="position:relative;padding:2rem">
  <svg class="corner corner-tl" width="44" height="44">
    <use href="assets/tracery-corner.svg#root"/>
  </svg>
  <!-- repeat for tr / bl / br with matching transforms -->
  Your content
</div>
```

### Gothic field
```html
<div class="gk-field">
  <label>Name</label>
  <input type="text" placeholder="Enter name">
</div>
```

### Rose-window divider
```html
<div class="gk-divider">
  <span class="gk-divider__line"></span>
  <svg width="44" height="44" style="color:var(--gold)">
    <use href="assets/rose-window.svg#root"/>
  </svg>
  <span class="gk-divider__line gk-divider__line--r"></span>
</div>
```

### Textures as CSS background
```css
.my-section {
  background-image: url("assets/tex-stone.svg");
  background-size: 512px 512px;
}
```

---

## Interactive states

Every interactive element uses the gold glow as its hover/focus signal:
```
filter: drop-shadow(0 0 20px rgba(201,168,76,.45))
```
Set once as `--glow` in `:root`. Override per component via `filter` or `box-shadow`.

---

## File structure

```
gothic-ui-kit/
├── index.html          ← live showcase (open in browser)
├── styles.css          ← full design system CSS
├── README.md
└── assets/
    ├── tracery-corner.svg
    ├── fleur-de-lis.svg
    ├── rose-window.svg
    ├── quatrefoil.svg
    ├── portcullis.svg
    ├── gargoyle.svg
    ├── diamond-chain.svg
    ├── crenellation.svg
    ├── tex-stone.svg
    ├── tex-parchment.svg
    └── tex-glass.svg
```
