# VESTEA — Magazin Online Demo

Header ca logo, stânga sus: **VESTEA** mare, lângă el mai mic **creat de Alin J**.

Interfață modernă, luminoasă, inspirată din magazinele online moderne: carduri cu hover și zoom pe poză, butoane rotunjite, umbre fine, responsive mobil / tabletă / desktop.

**Categorii de sus, elegante, cu poză pe desktop:** click pe butonul „Categorii” din header → toate categoriile se deschid direct sub header, **3 pe rând, 3 rânduri** (Toate produsele + 8 categorii), fiecare cu **poză reprezentativă pe desktop** (ex. tricou la Tricouri, sacou la Sacouri & Blazere, geantă la Accesorii elegante) și numărul de produse; **pe mobil și tabletă categoriile sunt fără poză**, doar nume + număr de produse, curat și rapid. Alegerea unei categorii filtrează catalogul. Se închide la click în afară, pe Esc sau din nou pe buton.

**8 categorii elegante:** Rochii, Bluze & Cămăși, Tricouri, Pantaloni & Jeans, Geci & Paltoane, Ținute & Seturi, **Sacouri & Blazere** (8 produse noi) și **Accesorii elegante** (8 produse noi: genți, ceasuri, ochelari, rucsac) — total **68 produse**, toate cu descriere, preț, culoare, mărimi, stoc, 4 poze și 4 variante de culoare.

**SEO complet pentru Google:** titlu și meta description optimizate în română, meta keywords, robots/googlebot (index, follow, max-image-preview), canonical + hreflang ro, Open Graph (Facebook/WhatsApp) și Twitter Card cu imagine, favicon, preconnect pentru imagini, date structurate JSON-LD (WebSite + ClothingStore + lista celor 8 categorii), `robots.txt` și `sitemap.xml` pentru domeniul live. La client se schimbă domeniul din canonical/sitemap cu domeniul lui și se adaugă site-ul în Google Search Console.

Home:
- hero + beneficii
- carusel mare promoții (4 slide-uri, auto-rotire, săgeți, puncte, swipe)
- carusel „Promoții”
- carusel „Noutăți”
- bandă promoție livrare gratuită peste 200 lei
- carusel „Sub 200 lei”
- **banner „Produsele lunii”** mai jos pe homepage, cu 4 produse noi cu poze reale

Filtre pe stânga, ca magazinele online normale (bară laterală sticky pe desktop, deasupra produselor pe tabletă, buton „Filtre” pe mobil), frumoase și selectabile:
- **culori** cu pastilă de culoare (swatch) + nume, stare activă vizibilă
- **mărimi** XS–XXL ca butoane selectabile
- căutare + sortare preț/nume
- categorii în bara laterală + buton „Resetează filtrele”

Catalog: 8 categorii elegante, **68 produse**, fiecare cu **4 poze reale**, descrieri, preț + preț vechi, culoare, mărimi, stoc. Pe card scrie „📷 4 poze”; în pagina de detaliu produsul are **galerie cu poza mare, 4 miniaturi, săgeți ‹ › și contor 1/4**. Coș, checkout demo cu număr de comandă, import/export CSV (coloana `poze` cu 4 linkuri separate prin |).

**Variante de culoare — același produs, mai multe culori:** fiecare produs are **4 culori**. Pe card sunt puncte de culoare clickabile: apeși pe o culoare și **se schimbă poza produsului** (ex: rochia roz → roșie → albă), cu numele culorii lângă. În pagina de detaliu, butoanele mari de culoare schimbă **toată galeria** cu pozele culorii alese, plus stocul culorii. Coșul și comanda rețin culoarea aleasă (aceeași mărime în culori diferite = linii separate). Filtrul de culoare din stânga găsește produsele după orice variantă și arată automat poza culorii filtrate. În demo, pozele variantelor sunt poze reale din aceeași categorie; clientul își pune din admin pozele exacte ale aceluiași produs pe fiecare culoare.

## Admin — două conturi

1. **Contul lui Alin (proprietar)** — email `juganaru.alin@gmail.com`; parola o adaugă Alin la prima autentificare (minim 6 caractere, se salvează hashuit local în browserul lui). Important: Alin să își seteze parola înainte să trimită linkul clienților.
2. **Cont demo pentru clienți** — utilizator `demo`, parolă `demo`.

În admin se văd toate cele 68 de produse, cu poză mică, nume, etichetă (inclusiv „Produsul lunii”), categorie, preț, stoc și **culorile produsului (puncte de culoare + „4 culori”)**; căutare în admin (inclusiv după culoare), adăugare / editare / ștergere produse, **adăugare poze din admin: 4 câmpuri de link (Poza 1–4, prima e principală) sau încărcare a până la 4 poze de pe telefon/calculator, cu previzualizare**, import CSV, export CSV, model CSV, lista comenzilor demo (cu culoarea comandată).

**Variante din admin:** în formularul produsului, secțiunea „🎨 Variante de culoare” — fiecare culoare are rând propriu cu nume, stoc pe culoare și pozele ei (linkuri separate prin |, prima e principală, cu previzualizare); buton „+ Adaugă variantă de culoare” și ștergere per culoare. Prima variantă e culoarea principală din catalog. CSV: coloană nouă `variante`, format `Roșu~poza1|poza2;Negru~poza3|poza4` (import + export + model).

Verificat prin teste automate: login ambele conturi, produse vizibile, editare, adăugare, ștergere, CSV, filtre, coș, **variante: 68/68 produse cu 4 culori distincte, click pe culoare schimbă poza/galeria, coș pe culori, filtru după variantă, salvare variante din admin**.

Deschide `index.html` în browser. Pentru client: domeniu propriu, plăți reale, curier API, autentificare pe server și baza de date pe conturile clientului.
