# VESTEA — Magazin Online Demo

Header ca logo, stânga sus: **VESTEA** mare, lângă el mai mic **creat de Alin J**.


**Mobil (≤900px):** meniu cu **3 linii în stânga** headerului; la apăsare se deschide **mare, din stânga** (88% din ecran, max 360px), cu Produse / Contul meu / Coș, Damă / Bărbați / Copii și toate categoriile cu număr de produse; se închide cu ×, apăsare în afara meniului, Esc sau la alegerea unei categorii. Meniul de categorii nu mai ocupă homepage-ul pe telefon, headerul rămâne pe un rând (☰ + VESTEA + Coș), fără depășiri în dreapta. **Bannerul pe telefon e lat (16:9)**, nu pătrat, poza centrată, textul sub poză.

Interfață modernă, luminoasă, inspirată din magazinele online moderne: carduri cu hover și zoom pe poză, butoane rotunjite, umbre fine, responsive mobil / tabletă / desktop.

**Categorii de sus, elegante, cu poză pe desktop:** click pe butonul „Categorii” din header → toate categoriile se deschid direct sub header, **3 pe rând, 3 rânduri** (Toate produsele + 8 categorii), fiecare cu **poză reprezentativă pe desktop** (ex. tricou la Tricouri, sacou la Sacouri & Blazere, geantă la Accesorii elegante) și numărul de produse; **pe mobil și tabletă categoriile sunt fără poză**, doar nume + număr de produse, curat și rapid. Alegerea unei categorii filtrează catalogul. Se închide la click în afară, pe Esc sau din nou pe buton.

**Damă / Bărbați / Copii:** meniu în header și în stânga grupat pe gen, filtre „Pentru cine?” în catalog, categorii și mărimi adaptate (copii: 0-6 luni … 10-11 ani), 35 produse Damă, 33 Bărbați, 12 Copii cu poze reale. Adminul are câmp „Pentru cine?” și CSV are coloana `gen`.

- **Meniu stânga fără poze/pictograme:** doar text (Damă / Bărbați / Copii + categorii și număr de produse).

**8 categorii elegante:** Rochii, Bluze & Cămăși, Tricouri, Pantaloni & Jeans, Geci & Paltoane, Ținute & Seturi, **Sacouri & Blazere** (8 produse noi) și **Accesorii elegante** (8 produse noi: genți, ceasuri, ochelari, rucsac) — total **80 produse**, toate cu descriere, preț, culoare, mărimi, stoc, 4 poze și 4 variante de culoare.

**SEO complet pentru Google:** titlu și meta description optimizate în română, meta keywords, robots/googlebot (index, follow, max-image-preview), canonical + hreflang ro, Open Graph (Facebook/WhatsApp) și Twitter Card cu imagine, favicon, preconnect pentru imagini, date structurate JSON-LD (WebSite + ClothingStore + lista celor 8 categorii), `robots.txt` și `sitemap.xml` pentru domeniul live. La client se schimbă domeniul din canonical/sitemap cu domeniul lui și se adaugă site-ul în Google Search Console.

Home:
- hero + beneficii
- carusel mare promoții (4 slide-uri, auto-rotire, săgeți, puncte, swipe)
- carusel „Produse noi” sub banner/beneficii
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

Catalog: 8 categorii elegante, **80 produse**, fiecare cu **4 poze reale**, descrieri, preț + preț vechi, culoare, mărimi, stoc. Pe card scrie „📷 4 poze”; în pagina de detaliu produsul are **galerie cu poza mare, 4 miniaturi, săgeți ‹ › și contor 1/4**. Coș, checkout demo cu număr de comandă, import/export CSV (coloana `poze` cu 4 linkuri separate prin |).

**Variante de culoare — același produs, mai multe culori:** fiecare produs are **4 culori**. Pe card sunt puncte de culoare clickabile: apeși pe o culoare și **se schimbă poza produsului** (ex: rochia roz → roșie → albă), cu numele culorii lângă. În pagina de detaliu, butoanele mari de culoare schimbă **toată galeria** cu pozele culorii alese, plus stocul culorii. Coșul și comanda rețin culoarea aleasă (aceeași mărime în culori diferite = linii separate). Filtrul de culoare din stânga găsește produsele după orice variantă și arată automat poza culorii filtrate. În demo, pozele variantelor sunt poze reale din aceeași categorie; clientul își pune din admin pozele exacte ale aceluiași produs pe fiecare culoare.

## Admin — două conturi

1. **Contul lui Alin (proprietar)** — email `juganaru.alin@gmail.com`; parola o adaugă Alin la prima autentificare (minim 6 caractere, se salvează hashuit local în browserul lui). Important: Alin să își seteze parola înainte să trimită linkul clienților.
2. **Cont demo pentru clienți** — utilizator `demo`, parolă `demo`.

În admin se văd toate cele 80 de produse, cu poză mică, nume, etichetă (inclusiv „Produsul lunii”), categorie, preț, stoc și **culorile produsului (puncte de culoare + „4 culori”)**; căutare în admin (inclusiv după culoare), adăugare / editare / ștergere produse, **adăugare poze din admin: 4 câmpuri de link (Poza 1–4, prima e principală) sau încărcare a până la 4 poze de pe telefon/calculator, cu previzualizare**, import CSV, export CSV, model CSV, lista comenzilor demo (cu culoarea comandată).

**Variante din admin:** în formularul produsului, secțiunea „🎨 Variante de culoare” — fiecare culoare are rând propriu cu nume, stoc pe culoare și pozele ei (linkuri separate prin |, prima e principală, cu previzualizare); buton „+ Adaugă variantă de culoare” și ștergere per culoare. Prima variantă e culoarea principală din catalog. CSV: coloană nouă `variante`, format `Roșu~poza1|poza2;Negru~poza3|poza4` (import + export + model).

Verificat prin teste automate: login ambele conturi, produse vizibile, editare, adăugare, ștergere, CSV, filtre, coș, **variante: 68/80 produse cu 4 culori distincte, click pe culoare schimbă poza/galeria, coș pe culori, filtru după variantă, salvare variante din admin**.

Deschide `index.html` în browser. Pentru client: domeniu propriu, plăți reale, curier API, autentificare pe server și baza de date pe conturile clientului.


## Blog, cont clienți, favorite, pagini legale, footer complet

- **Blog în subsol** (secțiunea `#blog`, înainte de footer): **6 articole** despre îmbrăcăminte și produsele din site — rochii elegante, sacou/blazer, asortarea culorilor, alegerea mărimii online, ținute de birou, accesorii elegante. Fiecare articol are **poză reală**, categorie, timp de citire, rezumat, text complet la „Citește articolul complet” și buton spre categoria de produse din articol. SEO: titluri/descrieri în română, date structurate JSON-LD `Blog` + `BlogPosting` pentru fiecare articol, ancore în `sitemap.xml`.
- **Login / înregistrare clienți** (secțiunea `#cont` + buton „Contul meu” în header): înregistrare cu nume, telefon, email, adresă și parolă (minim 6 caractere, confirmare, acceptare termeni/GDPR), login, editare date, istoric comenzi pe emailul contului, ieșire din cont. Datele clientului se completează automat la checkout. Cont demo: `client@demo.ro` / `demo123`. În demo conturile se salvează local (parolă hashuită); la client se face pe server, cu baza lui de date.
- **Favorite pentru clienți:** inimă ♡/♥ pe fiecare card (catalog + carusele + Produsele lunii), buton de favorite în pagina de detaliu, secțiunea `#favorite` cu lista produselor salvate, contor în header și ștergere toate. Favoritele se salvează **pe contul clientului** (cele de vizitator se mută în cont la login/înregistrare).
- **Interfață îmbunătățită:** header lipit sus cu blur, navigare rapidă (Categorii, Produse, Favorite, Contul meu, Blog, Admin, Coș), buton „înapoi sus”, banner de cookie-uri cu Accept/Refuz, focus vizibil pentru accesibilitate, carduri blog cu hover, responsive mobil/tabletă/desktop.
- **Pagini legale separate:** `termeni.html`, `confidentialitate-gdpr.html`, `cookie.html`, `retur.html`, `anpc.html`, `contact.html` — fiecare cu titlu/meta SEO, notă clară că datele firmei se completează la client și linkuri înapoi la magazin. ANPC/SAL/SOL cu linkuri oficiale.
- **Footer complet:** brand + beneficii, categorii, contul meu, informații legale, contact demo, copyright și linkuri ANPC/SOL. Responsive: 5 coloane desktop, 2 tabletă, 1 mobil.

## Admin complet — toate secțiunile

În admin (contul lui Alin sau demo/demo) există acum, cu navigare rapidă sus și **panou cu statistici** (produse, stoc total, stoc scăzut/epuizat, comenzi, venit demo, clienți, cupoane active, categorii — fiecare card duce la secțiunea lui):

- **➕ Adaugă / editează produs** + **lista produselor** (căutare, editare, ștergere, 4 poze, variante de culoare) și **import/export CSV**.
- **📦 Stocuri** — stoc pe fiecare produs și culoare, modificabil direct (cifră sau −/+), căutare, filtru „doar stoc scăzut / doar epuizate”, badge În stoc / Stoc scăzut / Epuizat, buton „Completează stocurile scăzute +10”. Stocul **scade automat la fiecare comandă**.
- **🧾 Comenzi** — lista comenzilor cu client, contact, adresă, plată, produse cu culoare/mărime, cupon folosit; **status comandă** selectabil (Nouă, Confirmată, În pregătire, Expediată, Livrată, Anulată), ștergere comandă, **export CSV comenzi**.
- **👥 Clienți înregistrați** — toți clienții cu cont în magazin: nume, email, telefon, adresă, data înregistrării, număr comenzi, total cumpărături, favorite; căutare, ștergere client, **export CSV clienți**.
- **🎟️ Cupoane promoții** — creare/editare/activare/dezactivare/ștergere cupoane: cod, reducere procent (%) sau sumă fixă (lei), comandă minimă, dată de expirare, limită de utilizări, contor utilizări. Clientul scrie codul în coș la checkout și reducerea se aplică automat, cu mesaje clare dacă cuponul e expirat/inactiv/sub minim. Cupoane demo: **VESTEA10** (−10%), **BUNVENIT20** (−20 lei la minim 200 lei), **PROMO15** (−15% la minim 300 lei).
- **⚙️ Setări magazin** — prag livrare gratuită, cost livrare, prag stoc scăzut (se aplică imediat în coș și în secțiunea Stocuri).

În demo datele se salvează local în browser (localStorage); la clientul real aceleași secțiuni se leagă de baza lui de date pe server.

## Pictograme moderne + pagină separată de produs

- **Pictograme premium SVG** (fără emoji) pentru livrare rapidă, retur gratuit, plată sigură și calitate premium: medalioane aurii cu gradient, umbre fine și hover elegant în secțiunea de beneficii; aceleași pictograme moderne, în variantă mică aurie, în footer (livrare, retur, card/ramburs, plată sigură) și pe pagina produsului.
- **Produsul selectat se deschide în pagină separată** (`#produs/<id>?culoare=<variantă>`, link direct + buton Înapoi al browserului funcțional), nu în fereastră suprapusă. Click pe poza produsului, pe nume sau pe „Vezi produsul” deschide pagina lui.
- Pagina produsului conține tot: breadcrumbs Acasă › Categorie › Produs, galerie mare cu 4 poze, miniaturi, săgeți și contor, preț + preț vechi + economie, cod produs, descriere scurtă și **descriere completă**, culori selectabile (schimbă galeria și stocul), mărimi selectabile, stoc pe culoare, cantitate, Adaugă în coș, Cumpără acum, favorite, beneficii livrare/retur/plată cu pictograme, detalii produs, ghid de mărimi și îngrijire, livrare/plată/retur și **produse similare**. Responsive mobil/tabletă/desktop; titlul paginii se schimbă cu numele produsului.

## Checkout complet

Checkout-ul din coș este complet, pe secțiuni, ca într-un magazin online real:

1. **Date de contact:** prenume, nume, telefon, email.
2. **Adresă de livrare:** țară, județ/sector (cu listă de județe), oraș/localitate, cod poștal, stradă, număr, bloc/scară/etaj/apartament, reper pentru curier.
3. **Facturare:** persoană fizică sau **firmă/PFA cu denumire, CUI/CIF (validat), număr Registrul Comerțului și IBAN opțional**; adresă de facturare aceeași cu livrarea sau diferită (nume/denumire, județ, oraș, stradă, număr, cod poștal).
4. **Livrare:** curier standard 24–48h (gratuit peste prag), curier express (+15 lei) sau ridicare personală (gratuit) — totalul se recalculează automat.
5. **Plată:** ramburs la livrare, card online (demo) sau transfer bancar.
6. **Observații comandă**, acceptare termeni/retur/GDPR și newsletter opțional.

Validări: telefon românesc, cod poștal 6 cifre pentru România, CUI valid pentru firmă. Datele completate nu se pierd la schimbarea cantității/cuponului/livrării; clientul logat are datele precompletate, iar după comandă profilul de checkout se salvează pe cont. Comanda din admin arată contactul, adresa completă, metoda de livrare, facturarea cu CUI/Reg. Com./IBAN, plata și observațiile; exportul CSV de comenzi conține toate aceste câmpuri separat.


## Variante de culoare (actualizat)
Fiecare variantă arată același produs în culoarea respectivă (pozele produsului recolorate puternic: roșul e roșu, negrul e negru), nu poze cu alte produse. Din admin clientul poate înlocui cu pozele exacte pe fiecare culoare.

## Reparare mobil (categorii / carusel / coș)
- Categoriile nu mai depășesc dreapta pe mobil: grilele folosesc `minmax(0,1fr)`, meniul din stânga și panoul „Categorii” sunt limitate la lățimea ecranului, textul lung se rupe în interior.
- Titlul caruselului („Produse noi”) nu mai e tăiat: antetul caruselului are `min-width:0`, titlu 28px pe mobil (26px sub 400px) și săgeți de 38px.
- În coș, butonul „Șterge” nu se mai suprapune peste „+” (nu mai e constrâns la 30×30px ca butoanele −/+), iar rândul cuponului (input + „Aplică cuponul” + „Elimină”) se așază pe grid fără suprapuneri, inclusiv sub 400px.

## Poză banner clicabilă
- Poza din fiecare slide al bannerului principal este clicabilă (buton cu `aria-label`/`title`, cursor pointer, hover cu zoom ușor, focus vizibil) și duce direct la categoria slide-ului, filtrând catalogul: rochie → **Rochii**, palton → **Geci & Paltoane**, tricou → **Tricouri**, ținută → **Ținute & Seturi** (aceeași destinație ca butonul „Vezi …” din slide).
- Funcționează pe desktop și pe mobil (banner lat 16/9, poza deasupra textului). Swipe-ul caruselului rămâne funcțional: după un swipe, click-ul accidental este suprimat, deci nu sare la categorie când utilizatorul doar schimbă slide-ul.

## Meniu mobil compact (17.12.2026)
Pe telefon meniul cu 3 linii se deschide din stânga, simplu și compact: Produse/Cont/Coș pe un rând, Toate/Damă/Bărbați/Copii pe un rând, apoi categoriile ca listă simplă cu rânduri de 44px. Antetul meniului rămâne fix sus, conținutul se derulează în jos în interiorul meniului (100dvh, fără depășiri laterale), ușor de navigat cu degetul.

## Banner mai mic + pagini separate (18.12.2026)

- Bannerul principal e mai mic: pe desktop înălțime 400px (înainte 520px), titlu și buton mai mici, meniul de categorii din stânga mai compact; pe mobil poza bannerului e mai lată (21/10) și textul mai compact.
- Categoriile se deschid în pagini separate, nu se mai derulează în jos: fiecare categorie are adresa ei (ex. `#categorie/rochii`, `#categorie/rochii?gen=dama`), cu titlul categoriei, breadcrumb Acasă › Damă › Rochii și buton „Înapoi la pagina principală”. Butonul Înapoi al browserului funcționează.
- Toate link-urile interne deschid pagini separate: Produse (`#produse`), Cont (`#cont`), Favorite (`#favorite`), Blog (`#blog`), Damă/Bărbați/Copii și categoriile din meniul stânga, panoul „Categorii” de sus, sertarul mobil, banner, promo tiles, articolele de blog, breadcrumb-ul produsului și footer. Filtrele din pagina categoriei rămân pe loc, fără derulare.
- În footer, pictogramele Livrare 24–48h / Retur 30 de zile / Card-ramburs / Plată sigură sunt acum medalioane aurii rotunde cu pictograme mari și clare; pictogramele emoji de la Damă/Bărbați/Copii din footer au fost eliminate.
- Lățimea site-ului e mai mică și centrată: conținutul are maximum 1400px pe desktop (header, pagini și footer aliniate la aceeași lățime), ca între dungile roșii din captura lui Alin; pe mobil rămâne pe tot ecranul.
- Pozele promo de pe homepage (Rochii / Copii / Sacouri) sunt pătrate (aspect 1:1), încadrate centrat, pe un rând mai îngust și centrat; pe mobil rămân pătrate, centrate.
- Culorile produselor nu se mai schimbă cu filtru peste toată poza (nu se mai colorează pielea/fundalul urât): fiecare culoare are 4 poze reale proprii, cu produs similar din aceeași categorie în culoarea respectivă (ex. la „Albastru” vezi rochie albastră adevărată, cu pielea naturală). Din admin, clientul poate pune pozele exacte ale aceluiași produs pe fiecare culoare.
- Pozele corespund titlurilor: toate cele 80 de produse au fost verificate vizual; unde poza arăta altceva (ex. „Rochie chic” cu pantaloni, geacă de piele la Rochii, geantă la Rochii, tricou negru numit „alb”), produsul a fost redenumit/recategorizat/recolorat după poză (categorie, gen și culoare corecte), ca titlul, categoria și culoarea să corespundă imaginii.
- Sub bannerul principal, în golul de lângă meniul Categorii, e un banner secundar elegant (închis cu auriu, poză în dreapta): „Eleganță pentru toată familia” cu butoane Damă / Bărbați / Copii care deschid paginile lor separate; pe mobil apare sub bannerul principal.
- Cardurile de beneficii (Livrare rapidă / Retur gratuit / Plată sigură / Calitate premium) sunt mai mici și mai subtile: padding, pictograme și text reduse, umbră fină.
- Culori pe același model: rochiile simple „Rochie elegantă de seară” și „Rochie albă elegantă scurtă” au poze generate cu același model în Roșu/Alb/Albastru/Roz (assets/culori/). Rochiile care nu sunt simple (florală, croșetată, denim) și produsele fără poze generate rămân doar cu culoarea principală, ca să nu apară alt model sau alt produs la schimbarea culorii. Galeria fiecărui produs demo arată doar poza proprie.
- „Rochie albă elegantă scurtă” e a doua în rând, imediat după „Rochie elegantă de seară”.
- Rândul de categorii promo are 4 poze pătrate aliniate cu rândurile de sus și de jos: Tricouri, Geci, Rochii, Accesorii (pe mobil, 2 pe rând).
- Butoanele din header (Categorii, Produse, Contul meu, Coș) sunt mai mici, tip pastilă cu contur fin; Coșul e închis la culoare.
- Meniul Categorii din stânga nu mai are săgeți și e mai compact (titlu, butoane și spații mai mici).
- Secțiunea „Produsele lunii” are fundal crem mai închis (nu maro), cu text închis la culoare.
- Titlul secțiunii de cont: „Comenzi mai repede, în contul tău”.
- Pe homepage, la mijlocul paginii (catalogul), nu mai apar categoriile și filtrele din stânga — produsele ocupă toată lățimea. Filtrele rămân pe paginile de categorie și Produse.
- Site-ul e puțin mai lat pe desktop (conținut ~1536px, până la liniile roșii ale lui Samson), header și footer aliniate.
- Lățimea desktop ajustată la noile linii roșii (conținut vizibil ~1470px).
- Banner Tricouri: om nou, tricoul alb se vede întreg. Banner Ținute: trening/set bej văzut întreg, din cap până în picioare. Săgeata carouselului e centrată în buton și puțin mai mare.
- Pe homepage, după rândul de categorii, e secțiunea „Articole de stil” cu toate cele 6 articole de blog; fiecare deschide pagina separată Blog.
- Categoria Geci are acum o geacă groasă de iarnă (puffer camel, în zăpadă), conform titlului „de sezon, călduroase”. Tricouri (categoria și produsul cu tricou alb) au model nou, bărbat caucazian, tricoul văzut întreg.
- „Produsele lunii” e categorie specială: butonul din secțiune deschide pagina separată #categorie/produsele-lunii, doar cu cele 4 produse ale lunii, cu titlu, breadcrumb și filtre.
- „- creat de Alin J” din logo e centrat vertical pe mijlocul textului VESTEA, puțin mai sus decât înainte.
- Casetă „Sfaturi de stil, pe blog” după Produsele lunii, cu buton spre pagina separată Blog cu toate cele 6 articole.
- Iconița Retur din footer e nouă: două săgeți circulare.
- Paginile se deschid direct sus după click, fără derulare animată de jos în sus.
- Banner Geci și paltoane: două femei, una cu geacă groasă camel, una cu palton lung burgundy. Banner Rochii: femeie nouă, rochie lungă verde smarald, încadrată întreagă în casetă.
- Site-ul se poate instala pe mobil ca aplicație (PWA): manifest, service worker, iconițe și buton „📲 Instalează aplicația”.
- Aranjare mobil + tabletă: meniu categorii derulabil orizontal, banner încadrat, beneficii 2x2, categorii 2 pe rând pe telefon / 4 pe tabletă, produse 2 pe rând pe telefon / 3 pe tabletă, blog și footer adaptate, fără derulare laterală.
- Admin: utilizator alin_samson (parola și-o alege la prima autentificare). Cont demo pentru clienți: vestea_demo / vestea_demo.
- Casetă Blog clicabilă sub meniul Categorii (umple golul), deschide pagina Blog cu toate articolele. Săgeți carousel mai mari, buton rotund modern, centrate.
- Bannerul „Eleganță pentru toată familia” deschis la culoare (cream/auriu), mai atractiv.
- Ordine categorii: Tricouri, Rochii, Bluze & Cămăși, apoi celelalte (meniu, mobil, filtre).
- Panoul din stânga la Cont client: fundal crem mai închis în loc de maro, text închis.
- Butoanele Login/Înregistrare și „Intră în cont” mai mici, centrate.
- Caseta Blog compactă (~118px), aliniată jos cu bannerul de alături.
- Banner Tricouri: băiatul centrat în poză, fără spațiu mare gol în stânga.
- Banner Ținute: 3 fete cu ținute complete diferite (roz, verde salvie, bej). Săgeată carousel SVG mai mare, centrată.
- Articolul blog despre rochia elegantă: poză nouă, altă femeie în rochie lungă șampanie-aurie.
- Articolul Accesorii: geantă nouă crem cu accesorii aurii. Articolele blog clicabile pe poză și titlu, deschid articolul complet.
- Banner Ținute: cele 3 femei sunt diferite între ele (păr negru drept, blondă, roșcată cu pistrui).
- Pictograma Retur refăcută: săgeată de returnare curată, lizibilă.
- Inversate pozițiile: Tricou alb casual premium în locul Ținutei chic cu pantaloni dungați în carusel.
- Footer: eliminat Card/ramburs; Livrare + Retur pe un rând, Plată sigură pe toată lățimea dedesubt.
- Fiecare articol blog are pagina lui separată: poză mare, descriere extinsă, poze din magazin pe tema articolului și alte articole.
- Recenzii cu stele pe carduri + recenzii scrise în pagina produsului; ghid de mărimi cu tabel; produse similare „Ți-ar mai plăcea și…”; zoom pe poza produsului; căutare în header cu sugestii (poză+preț); buton WhatsApp plutitor; newsletter -10% în footer; countdown promoție la Produsele lunii.
- Mobil/tabletă verificate cu capturi reale (390px/834px): header cu căutare pe rând separat pe mobil, produse 2 pe rând mobil / 3 tabletă, banner fără goluri, newsletter stivuit, WhatsApp ridicat peste bannerul cookie.
- Eliminată caseta „Eleganță pentru fiecare zi” de pe homepage (desktop, mobil, tabletă). Banner cookie mai îngust/subtil pe mobil.
- Header: Favorite (cu număr) în loc de Categorii. Coșul se închide la click pe partea din stânga (fundal).
- Filtre: butoane mai frumoase, crem închis în loc de maro peste tot; meniul de filtre din stânga nu mai e lipit, rămâne în urmă la derulare (headerul rămâne sus).
- Audit complet 80 produse (poze vs titluri/culori/gen): corectate 15 (ex. sacou bleumarin nu negru, rucsac negru nu gri, pantaloni negri bărbați, set sport galben, bluză oversize, geacă roz fetițe, culori turcoaz/cărămiziu/gri închis) și poza tricoului alb premium înlocuită (avea text nepotrivit).
- Admin testat complet (login, produse adăugare/editare/ștergere/căutare, comenzi+status, clienți, stocuri +/-, cupoane, setări, CSV import/export): reparat stocul după comandă (sări de la 6 la 15 la rochiile cu variante).
- Eliminată poza mare rămasă pe homepage după caseta „Eleganță pentru fiecare zi”.
- Login cont client și cu utilizator (vestea_demo/vestea_demo, utilizator la înregistrare sau partea dinainte de @ din email); cursor pointer pe logo VESTEA.
- Adăugate câte 4 produse noi în fiecare dintre cele 8 categorii (32 total, acum 112), poze generate și verificate să coincidă cu titlurile/culorile. Login cu utilizator reparat.
- Pe homepage, secțiunea Articole de stil arată doar 3 articole (toate 6 rămân pe pagina Blog).
- „Sub 200 lei”: produse rearanjate amestecat pe categorii, nu după preț crescător.
- Poze înlocuite/verificate: geacă roz fetițe (doar ea), tricou alb bărbați, rochie crem croșetată, tricou verde damă, palton camel bărbați, geantă neagră — titluri aliniate cu pozele.
- Paginile se deschid cu tranziție fină (fade + urcare ușoară), fără derulare bruscă de jos în sus.
- Filtrele de culoare arată doar culorile existente în categoria/genul curent; filtre testate (culoare, mărime).
- Adăugate: Văzute recent, badge Stoc limitat, livrare estimată pe produs, căutare cu voce, popup -10% la ieșire, mod întunecat.
- Buton coș cu pictogramă coș de cumpărături (SVG), mai mare pe mobil.
- Buton WhatsApp pe numărul real al lui Alin: 0766 375 680.
- Toate emoji-urile înlocuite cu pictograme SVG aurii, inclusiv în admin.
- Secțiunea Catalog/Produse eliminată de pe homepage (rămâne pe pagina Produse și categorii).
- Poza de previzualizare (og:image) premium: rochie verde smarald pe trepte de marmură, og.jpg.
