# Sajt Aleksa Vuković

Običan HTML, CSS i JavaScript. Nema instalacije ni build koraka.

## Pokretanje

Otvori `index.html` u pregledaču, ili u VS Code-u desni klik pa "Open with Live Server".

## Šta je gde

| Fajl | Namena |
| --- | --- |
| `index.html` | ceo sajt: sadržaj, stilovi i skripta |
| `*.webp` | slike projekata i tvoja slika (`aleksa.webp`) |
| `og.jpg` | slika koja se vidi kad se link deli |
| `lenis.min.js` | smooth scroll (Lenis 1.1.20, MIT licenca) |
| `logo/` | logo za profile, štampu i vizitkarte, sajt ga ne koristi |

Slike koje počinju sa `m-` su snimci sa telefona.

## Česte izmene u index.html

- **Telefon:** zameni `+381638720659` (pozivi), `381638720659` (WhatsApp linkovi) i `063 872 0659` (tekst koji se vidi).
- **Boje:** na vrhu, u `:root`. `--b` je plava, `--y` žuta, `--bg` pozadina.
- **Paketi:** traži `id="paketi"`.
- **Novi projekat:** traži `class="duo"`, kopiraj jedan `<a>...</a>` blok i promeni link, sliku i tekst. Slika je 1264 x 784.
- **Broj korisnika PricuvajMe:** promeni `600+` u tekstu i `600` u skripti (`Math.round(600*`).

## Objava na Vercelu

1. Napravi nov repozitorijum na GitHub-u i ubaci sadržaj ovog foldera.
2. Na Vercelu izaberi Add New, pa Project, i poveži repozitorijum.
3. Framework Preset: Other. Build Command i Output Directory ostavi prazno.
4. Deploy. Domen dodaješ u Settings, pa Domains.

Kad dobiješ pravu adresu, u `<head>` delu fajla `index.html` nađi `TVOJ-DOMEN`, zameni ga na sva tri mesta i obriši redove komentara oko tih oznaka (`<!-- ...` i `KRAJ -->`). Tek tada se slika `og.jpg` (1200 x 630) vidi kad se link deli.
