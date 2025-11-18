# Ultimate HTML5 Kurs – Od početnika do profesionalca (2025–2026)

Najkompletniji besplatni HTML5 kurs na balkanu – praktičan, semantički, pristupačan i spreman za stvarne projekte.

Sve lekcije su žive na: https://tvoj-domen.com/html5-kurs  
Izvorni kod svake lekcije nalazi se u folderima ispod.

## Uvod i filozofija kursa
- Zašto učiti HTML5 2025. godine?
- HTML nije samo "tagovi" – to je jezik značenja
- Što znači "pisati čist, semantički i pristupačan kod"?

## 1. Zašto semantika mijenja sve? – Uvodna lekcija koja otvara oči
- Dva identična izgleda, dva različita svijeta
  - 01-div-soup.html ← sve je div
  - 01-semantic.html ← pravi HTML5 tagovi
- Testovi koji dokazuju razliku:
  - Google Lighthouse (Performance + Accessibility + SEO + Best Practices)
  - WAVE & axe Accessibility
  - Screen reader demo (NVDA/VoiceOver)
  - W3C Validator
  - Veličina fajla i brzina učitavanja
- Lekcija: Nikad više nećete pisati samo divove!

## 2. Osnove HTML dokumenta – ispravna struktura
- HTML5 doctype i osnovni skeleton
- `<head>` – sve što browser treba znati prije renderiranja
  - meta charset, viewport, title, meta description
  - Open Graph i Twitter Cards (zašto su važni već u HTML-u)
  - favicon i apple-touch-icon
  - link rel="preconnect", dns-prefetch, preload, prefetch
- Language atributi (`lang="hr"` ili `lang="sr-Latn"`)

## 3. Tekstualni sadržaj – značenje iza tagova
- Headings: `<h1>`–`<h6>` i ispravna hijerarhija
- Paragrafi, `<strong>`, `<em>`, `<mark>`, `<del>`, `<ins>`
- Liste: `<ul>`, `<ol>`, `<dl>` (description list – često zaboravljen dragulj)
- Citati: `<blockquote>`, `<q>`, `<cite>`
- `<pre>` i `<code>`, `<kbd>`, `<samp>`, `<var>`
- `<abbr>`, `<dfn>`, `<time>` – semantika za strojeve

## 4. Linkovi i navigacija
- `<a href>`, target, rel atributi (nofollow, noopener, noreferrer)
- Skip link za pristupačnost (`#main-content`)
- Semantička navigacija: `<nav>`, `<ul>` + ARIA
- Breadcrumb navigacija

## 5. Slike i mediji
- `<img>` + obavezni `alt`, `srcset`, `sizes`
- `<figure>` i `<figcaption>`
- `<picture>` element – art direction i formati (WebP, AVIF)
- `<audio>` i `<video>` sa fallback-ovima
- `<track>` za titlove (pristupačnost + SEO)

## 6. Semantički layout – konačno zbogom div-ovima
- Glavni semantički tagovi i kada ih koristiti:
  - `<header>`, `<main>`, `<footer>`
  - `<nav>`, `<aside>`, `<section>`, `<article>`
  - `<hgroup>`, `<address>`
- Praktični primjeri layouta (blog, landing page, portfolio)
- Kombinacija sa CSS Grid i Flexbox-om

## 7. Tablice – kada su OK i kako ih pisati ispravno
- Kada koristiti `<table>` (podaci, ne layout!)
- `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`
- Pristupačnost tablica: `scope`, `headers`, ARIA

## 8. Forme – srce interakcije
- `<form>`, metode, akcije, autocomplete
- Novi HTML5 input tipovi (email, tel, url, search, number, date…)
- `<label>`, `<fieldset>`, `<legend>`
- Valjda i pristupačnost: `aria-required`, `aria-invalid`
- Custom validation poruke
- Forme bez JavaScript-a (HTML5 validation)

## 9. Napredne HTML5 komponente
- `<details>` i `<summary>` – ugrađeni accordion
- `<dialog>` element (modal bez JS biblioteka)
- `<progress>`, `<meter>`
- `<output>` element
- `<template>` i kloniranje sadržaja

## 10. Pristupačnost (a11y) – obavezno znanje
- Zašto je a11y moralna i zakonska obaveza
- WCAG 2.2 osnove (A, AA, AAA)
- ARIA role, state i properties – kada i kako
- Fokus redoslijed i upravljanje tipkovnicom
- Boje i kontrast (4.5:1 pravilo)
- Testiranje sa screen readerima (NVDA, VoiceOver, TalkBack)
- Pristupačni primjeri: modal, dropdown, carousel

## 11. SEO i HTML5
- Semantika = bolji crawl i razumijevanje
- Structured data (JSON-LD) u HTML-u
- hreflang, canonical
- Open Graph i Twitter Cards
- Google-ovi signali: Core Web Vitals i HTML

## 12. Performanse i optimizacija
- Kako čist HTML utječe na brzinu
- Critical CSS i deferiranje
- Lazy loading slika i iframe-ova (`loading="lazy"`)
- Font loading strategije u HTML-u

## 13. HTML + Moderni alati
- Emmet – kako pisati HTML 10× brže
- Prettier i HTML formater
- VS Code ekstenzije za HTML5

## 14. HTML i JavaScript – najbolji prijatelji
- Data atributi (`data-*`)
- Semantički HTML kao kuka za JS
- Web Components osnove (`<template>`, custom elements)

## 15. HTML + AI – budućnost je već tu
- Kako koristiti Grok, ChatGPT, Claude ili Gemini za generiranje čistog HTML-a
- Promptovi koji daju semantički i pristupačan kod
- Kako provjeriti i popraviti AI-generirani HTML
- Primjer: "Napiši mi pristupačan landing page za kafić" → gotov kod za 15 sekundi

## 16. Završni projekti (Code-along)
- Projekt 1: Blog sa semantičkim HTML-om
- Projekt 2: Portfolio stranica
- Projekt 3: Web shop produktna stranica (samo HTML + CSS)
- Projekt 4: Potpuno pristupačan kontakt forma + modal

## Dodaci
- Cheat sheet – svi važni HTML5 tagovi na jednoj strani
- W3C Validator bookmarklet
- Preporučeni alati i ekstenzije
- Knjiga preporuka i resursi

## Licenca
MIT – slobodno koristi, dijeli, forkaj, unapređuj!

---
⭐ Ako ti se sviđa kurs – ostavi zvjezdicu na repo-u!  
💬 Piši u Discussions ako imaš pitanja ili prijedloge za nove lekcije.
