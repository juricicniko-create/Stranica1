# 🌐 Niko Juričić — Osobni Portfolio

Statički web projekt izrađen isključivo u HTML5 i CSS3, bez JavaScripta i vanjskih frameworka. Projekt je izrađen za kolegij "Uvod u web tehnologije" na fakultetu IT-a Sveučilišta u Zadru.

---

## 📁 Struktura projekta

```
portfolio/
├── index.html        ← Početna stranica (hero, uvod, CTA)
├── o-meni.html       ← Biografija, vještine, obrazovanje
├── projekti.html     ← Grid kartice s projektima
├── kontakt.html      ← Kontakt forma s HTML validacijom
├── css/
│   └── style.css     ← Svi stilovi (varijable, layout, responsive)
├── img/
│   ├── niko-juricic.jpg          ← Fotografija za hero sekciju (3:4)
│   ├── niko-juricic-about.jpg    ← Fotografija za O meni (1:1)
│   ├── project-weatherapp.png  ← Screenshot projekta (16:9)
│   ├── project-todo.png        ← Screenshot projekta (16:9)
│   ├── project-blog.png        ← Screenshot projekta (16:9)
│   ├── project-kalkulator.png  ← Screenshot projekta (16:9)
│   ├── og-image.jpg            ← Open Graph slika (1200×630)
│   └── cv-niko-juricic.pdf       ← PDF životopis za preuzimanje
└── README.md
```

---

## ✅ Implementirane zahtjeve

### HTML
- [x] Semantički tagovi: `<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`, `<article>`, `<aside>`, `<dl>`, `<ol>`
- [x] Jedan `<h1>` po stranici, ispravna hijerarhija naslova (h1 → h2 → h3)
- [x] Navigacija na svim stranicama s `class="active"` i `aria-current="page"`
- [x] Forma: `<label>` za svako polje, `required`, `type="email"`, `type="text"`, `<select>`, `<textarea>`, `<input type="checkbox">`, `minlength`, `maxlength`
- [x] Unikatan `<title>`, `meta description` i Open Graph tagovi na svakoj stranici
- [x] `alt` tekst za sve slike i role/aria oznake za placeholder-e
- [x] Relativne putanje za sve resurse

### CSS
- [x] CSS varijable za boje, razmake, tipografiju, efekte
- [x] Flexbox i CSS Grid za layout
- [x] `clamp()` za fluidnu tipografiju i responzivne dimenzije
- [x] Media queryji: tablet (max-width: 900px) i mobilni (max-width: 640px)
- [x] Print stilovi

### Pristupačnost (a11y)
- [x] Skip link ("Preskoči na sadržaj") kao prva stvar u `<header>`
- [x] Vidljiv fokus (`:focus-visible`) za sve interaktivne elemente
- [x] ARIA atributi: `aria-label`, `aria-current`, `aria-required`, `role`, `aria-valuenow`
- [x] Dobar kontrast (≥ 4.5:1 za tekst)

### Hamburger izbornik (CSS-only)
- [x] Implementiran "checkbox hack" tehnikom — bez ijednog retka JavaScripta
- [x] Animacija ikone (→ X) putem CSS `transform`
- [x] Dostupno: `aria-label` na labelu, input skriven od čitača zaslona (`aria-hidden="true"`)

---

## 🎨 Dizajn sustav

| Token | Vrijednost |
|---|---|
| Pozadina | `#F7F5F0` (topla krema) |
| Površina | `#FFFFFF` |
| Tekst | `#1A1714` (toplo crna) |
| Akcent | `#C85200` (burned orange) |
| Muted tekst | `#6B6560` |
| Display font | Fraunces (Google Fonts) |
| Body font | Plus Jakarta Sans (Google Fonts) |

---

## 🚀 Pokretanje lokalno

```bash
# Kloniraj repozitorij
git clone https://github.com/nikojuricic/portfolio.git
cd portfolio

# Otvori u pregledniku (bez servera)
open index.html

# Ili pokreni lokalni server (preporučeno)
npx serve .
# ili
python3 -m http.server 3000
```

Zatim otvori `http://localhost:3000` u pregledniku.

---

## 📦 Deploy na Netlify

### Opcija 1 — Drag & Drop
1. Idi na [app.netlify.com](https://app.netlify.com)
2. Prevuci mapu `portfolio/` u sučelje
3. Gotovo — Netlify automatski servira statičke datoteke

### Opcija 2 — GitHub integracija
1. Gurni projekt na GitHub
2. U Netlify: New Site → Import from Git → Odaberi repo
3. Build command: *(ostavi prazno)*
4. Publish directory: `.`
5. Deploy!

### Netlify Forms (opcionalno)
Da bi forma radila bez Formspree-a, dodaj `netlify` atribut u `<form>`:
```html
<form action="/hvala" method="POST" netlify>
```

---

## 📝 Napomene za obranu

**Zašto checkbox hack za hamburger?**
`<input type="checkbox">` može imati stanje `:checked`, a CSS `~` (sibling combinator) selektira elemente koji dolaze poslije njega. Time dobivamo reaktivnost bez JavaScripta — čista CSS logika.

**Zašto `clamp()` za tipografiju?**
`clamp(min, preferred, max)` omogućuje fluidne veličine koje se prirodno prilagođavaju između mobilnog i desktop prikaza, bez potrebe za `font-size` u svakom media queryju.

**Zašto `role="progressbar"` na skill barovima?**
Bez njega, vizualni progress bar je nevidljiv za korisnike čitača zaslona. S `aria-valuenow`, `aria-valuemin` i `aria-valuemax`, korisnik čitača zaslona dobiva smislenu informaciju: "HTML5, 90%".

**Zašto `aria-current="page"`?**
WCAG 2.1 AA zahtjeva da navigacijski linkovi jasno indiciraju aktivnu stranicu. `aria-current="page"` je semantički ispravan atribut koji čitači zaslona razumiju.

---

## 📄 Licenca

Projekt je javno dostupan za edukativne svrhe.  
&copy; 2025 Ana Horvat
