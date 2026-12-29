# Site-ul Lettertown (politica de confidențialitate și termenii)

Acest folder este un site static: HTML simplu, un singur `style.css`, fără JavaScript, fără fonturi sau resurse externe. Se publică gratuit pe GitHub Pages.

## Conținut

| Fișier | Ce este |
| --- | --- |
| `index.html` | pagina de start: titlul Lettertown, o descriere scurtă și link-uri către cele 4 documente |
| `privacy-en.html`, `privacy-ro.html` | politica de confidențialitate (EN / RO) |
| `terms-en.html`, `terms-ro.html` | termenii de utilizare (EN / RO) |
| `style.css` | stilul comun, în culorile jocului |
| `app-ads.txt` | linia AdMob cerută la rădăcina domeniului |

Sursa textelor este în repo-ul jocului: `docs/privacy-policy-en.md`, `docs/privacy-policy-ro.md`, `docs/terms-en.md`, `docs/terms-ro.md`. Dacă schimbi un text, schimbă-l în ambele locuri (`.md` și `.html`), ca să rămână identice.

## Publicare pe GitHub Pages

1. Pe github.com, apasă **New repository**. Alege un nume (de exemplu `lettertown`) și bifează **Public**. GitHub Pages gratuit funcționează doar cu repo-uri publice.
2. Copiază în repo tot conținutul acestui folder (`index.html`, cele 4 pagini, `style.css`, opțional acest `README.md`), direct în rădăcină, nu într-un subfolder `site/`.
3. Fă commit și push pe branch-ul `main`.
4. În repo: **Settings > Pages**. La **Build and deployment > Source** alege **Deploy from a branch**, apoi **Branch: `main`** și folderul **`/ (root)`**, apoi **Save**.
5. După 1–2 minute, pagina apare la:
   `https://<user>.github.io/<repo>/`
   unde `<user>` este numele tău de utilizator GitHub, iar `<repo>` numele repo-ului. Adresa exactă apare și sus, în **Settings > Pages** („Your site is live at …”).
6. Deschide adresa pe telefon și verifică cele 4 pagini și link-ul EN ↔ RO.

URL-urile de pus în App Store Connect și Play Console vor fi:

- politica de confidențialitate: `https://<user>.github.io/<repo>/privacy-en.html`
- termenii: `https://<user>.github.io/<repo>/terms-en.html`

## Caz special: repo-ul `<user>.github.io` (pentru app-ads.txt)

Fișierul `app-ads.txt` pentru AdMob trebuie să stea la rădăcina domeniului (`https://<user>.github.io/app-ads.txt`), nu într-un subfolder. Un repo obișnuit se publică la `https://<user>.github.io/<repo>/`, deci nu ajunge acolo.

Soluția simplă: numește repo-ul exact `<user>.github.io`. Atunci site-ul se publică direct la `https://<user>.github.io/`, iar `app-ads.txt` pus în rădăcina repo-ului ajunge unde trebuie. Paginile devin `https://<user>.github.io/privacy-en.html` etc. Detalii în `docs/manual-steps.md`, pasul despre app-ads.txt.

## Despre `.nojekyll`

Nu este nevoie. GitHub Pages trece implicit fișierele prin Jekyll; pentru HTML simplu, rezultatul este identic. Fișierul `.nojekyll` trebuie adăugat doar dacă apar fișiere sau foldere al căror nume începe cu `_` (Jekyll le ignoră). Aici nu există, așa că nu l-am pus.
