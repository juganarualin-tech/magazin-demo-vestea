# VESTEA — Magazin Online Demo

Header ca logo, stânga sus: **VESTEA** mare, lângă el mai mic **creat de Alin J**.

Interfață modernă, luminoasă, inspirată din magazinele online moderne: carduri cu hover și zoom pe poză, butoane rotunjite, umbre fine, responsive mobil / tabletă / desktop.

Home:
- hero + beneficii
- carusel mare promoții (4 slide-uri, auto-rotire, săgeți, puncte, swipe)
- carusel „Promoții”
- carusel „Noutăți”
- bandă promoție livrare gratuită peste 200 lei
- carusel „Sub 200 lei”
- **banner „Produsele lunii”** mai jos pe homepage, cu 4 produse noi cu poze reale

Filtre frumoase, selectabile, în catalog:
- **culori** cu pastilă de culoare (swatch) + nume, stare activă vizibilă
- **mărimi** XS–XXL ca butoane selectabile
- căutare + sortare preț/nume

Catalog: 6 categorii, **52 produse** cu poze reale, descrieri, preț + preț vechi, culoare, mărimi, stoc. Coș, checkout demo cu număr de comandă, import/export CSV.

## Admin — două conturi

1. **Contul lui Alin (proprietar)** — email `juganaru.alin@gmail.com`; parola o adaugă Alin la prima autentificare (minim 6 caractere, se salvează hashuit local în browserul lui). Important: Alin să își seteze parola înainte să trimită linkul clienților.
2. **Cont demo pentru clienți** — utilizator `demo`, parolă `demo`.

În admin se văd toate cele 52 de produse, cu poză mică, nume, etichetă (inclusiv „Produsul lunii”), categorie, preț și stoc; căutare în admin, adăugare / editare / ștergere produse, import CSV, export CSV, model CSV, lista comenzilor demo. Verificat prin teste automate: login ambele conturi, produse vizibile, editare, adăugare, ștergere, CSV, filtre, coș.

Deschide `index.html` în browser. Pentru client: domeniu propriu, plăți reale, curier API, autentificare pe server și baza de date pe conturile clientului.
