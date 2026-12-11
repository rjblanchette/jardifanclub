# Jardi Fan Club website

Source of [jardifanclub.ch](https://jardifanclub.ch), the website of the Jardi Fan Club, an amateur gardeners' club founded in 1993 in Etoy (Vaud, Switzerland). The site is in French.

It is a plain static site: HTML, one stylesheet and a few lines of JavaScript. There is no build step, no database and no PHP. Every link is relative, so the site works when `index.html` is opened directly from disk, in a sub-folder, or at the domain root.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | Home page (Accueil) |
| `club.html` | About the club: history, membership, flyer download (Le club) |
| `actualites.html` | Yearly programme and the 2027 trip (menu label: Activités) |
| `contact.html` | Contact person, email and postal address |
| `css/style.css` | All styles. Brand colours are CSS variables at the top: brown `#6d5430`, green `#b9cf2d`, background `#f4f4f4` |
| `js/main.js` | Mobile menu toggle and the automatic year in the footer |
| `images/` | `logo.webp` and `favicon.png` |
| `docs/` | PDFs for visitors to download (see below) |
| `LISEZ-MOI-UPLOAD.txt` | Older notes for uploading the site by hand via Plesk File Manager or FTP |

### Downloadable PDFs (`docs/`)

| File | Linked from |
| --- | --- |
| `jardi-fan-club-flyer.pdf` | Club flyer with membership form. `index.html`, `club.html` |
| `voyage-2027-programme.pdf` | 2027 trip programme. `actualites.html` (section `#voyage-2027`) |
| `voyage-2027-bulletin-inscription.pdf` | 2027 trip registration form. `actualites.html` (section `#voyage-2027`) |

To replace a PDF, keep the same file name and the links keep working. If you add a new one, link it with a `<div class="downloads">` button like the existing ones.

## Editing content

Edit the HTML files directly in any text editor (VS Code, Notepad++, or GitHub's web editor) and save as UTF-8. The four pages share the same header, menu and footer, so a change to the menu or footer has to be made in all four files.

Common tasks:

- **Add or change an activity:** in `actualites.html`, copy one `<li>…</li>` block inside `<ul class="programme">`, then change the month, date, title and place.
- **Placeholders:** text still to be written is wrapped in `<span class="todo">[À compléter] …</span>`, which shows as a yellow highlight. Search for `À compléter` to find what is left. At the moment the membership fee and committee members on `club.html` are still open.
- **Contact details:** on `contact.html`.

Content for the site comes from the club. The contact person is Sylviane Demont.

To preview a change, open the edited `.html` file in a browser.

## Deployment

The site is hosted on kreativmedia.ch (Plesk). Plesk's Git integration pulls this repository from the `main` branch and publishes it to the jardifanclub.ch web root.

1. Commit the change, either on `main` directly or on a branch merged through a pull request.
2. Once it is on `main`, Plesk pulls it. If the site has not updated after a minute or two, open the jardifanclub.ch subscription in Plesk, go to **Git**, and click **Pull now** (and **Deploy now** if manual deployment is configured).
3. Check https://jardifanclub.ch/ (Ctrl+F5 to bypass the browser cache).

Everything in the repository is deployed and publicly reachable, including this README, so do not commit passwords, private notes or member lists. Email for the domain is not affected by deployments.
