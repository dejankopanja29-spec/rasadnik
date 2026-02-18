# Arboretum — statički veb-sajt (starter)

Ovo je početna verzija statičkog sajta za rasadnik "Arboretum". Sajt je napisan u čistom HTML/CSS/JS-u i sadrži sledeće stranice:
- index.html — Početna
- about.html — O nama
- plants.html — Biljni asortiman
- gallery.html — Galerija
- contact.html — Kontakt (forma šalje na Formspree)

Struktura fajlova:
- index.html, about.html, plants.html, gallery.html, contact.html
- css/styles.css
- js/main.js
- assets/logo.svg

Kako da testiraš lokalno:
1. Preuzmi sve fajlove u jedan folder.
2. Otvori `index.html` u pretraživaču (dvoklik ili `File > Open`).
3. Za dinamičnije testiranje (npr. fetch forme) preporučujem da pokreneš jednostavan lokalni server:
   - Ako imaš Python 3: `python -m http.server 8000` u folderu projekta, pa otvori `http://localhost:8000`.

Kontakt forma (Formspree):
- Forma u `contact.html` koristi action `https://formspree.io/f/{your-id}`. Registruj se na https://formspree.io/ i zamenite `{your-id}` vašim ID-jem.
- Alternativno, možeš postaviti svoj backend (PHP/Node) i promeniti `action` na svoj endpoint.

Zamena sadržaja i slika:
- Tekst možete menjati direktno u HTML fajlovima.
- Slike menjaš tako što ćeš ih ubaciti u `assets/img/` i zameniti URL-ove (trenutno koriste Picsum/Unsplash kao placeholder).
- Logo se nalazi u `assets/logo.svg` — možeš ga zameniti svojim SVG-om ili PNG-om.

Deploy opcije:
1. GitHub Pages:
   - Napravi repozitorijum, dodaj fajlove, push na `main` granu.
   - U Settings > Pages izaberi `main` branch i `/ (root)`.
   - Sačekaj nekoliko minuta — sajt će biti dostupan na `https://<user>.github.io/<repo>/`.

2. Netlify:
   - Napravi novi sajt preko Git (GitHub repo) ili povuci folder direktno.
   - Netlify automatski deploy-uje statičke fajlove.

3. Vercel:
   - Poveži repo i deploy-uj kao statički sajt. Vercel će prepoznati i napraviti deploy brzo.

Sledeći koraci (mogu da uradim za tebe):
- Ubacim tvoje fotografije i logo.
- Zamenim placeholder tekst stvarnim sadržajem i napravim više stavki asortimana sa cenama.
- Podesim Formspree ili napravim server-side mejl koji šalje poruke.
- Kreiram repo i push-ujem fajlove (ako želiš — reci owner/repo ili da napravim ZIP).

Ako želiš da odmah ubacim svoje slike/tekstove, pošalji ih ovde i ja ću izmeniti fajlove. Ili reci da li da podesim Formspree i da li želiš da napravim GitHub repozitorijum i deploy. 