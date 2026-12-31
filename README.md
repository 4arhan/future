# Hencefield website

A one-page site for a company that builds solar farms, battery storage, data centers and robotic automation, and trains the technicians who run them.

It is plain HTML, CSS and JavaScript. There is no build step and nothing to install.

> **About the name.** "Hencefield" was picked because `hencefield.com` was unregistered when checked on 28 December 2026. Nobody has bought it for you: register it before you rely on it, and check trademarks in your country. The email address, the project figures and the Academy course lengths are still sample content. See [Make it yours](#make-it-yours).

## Preview it

Open `index.html` in a browser, or serve the folder so the address bar looks like a real site:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Put it online

Any static host works, because the site is just files.

- **Vercel or Netlify:** import this repository and accept the defaults. There is no build command and the output folder is the repository root.
- **GitHub Pages:** in the repository settings, open Pages and deploy from the branch root.

The site is live at https://hencefield.vercel.app, deployed by Vercel from this repository: every push to the production branch updates it. When you move to your own domain, change `og:url` and `og:image` in `index.html` to that domain so shared links keep showing the preview image.

## What is on the page

| Section | What it does |
| --- | --- |
| Hero | A full-width photo band with the headline and a jump link to the site plan. |
| One site, four systems | An animated site plan drawn in the browser: solar array, batteries, EV canopy, data hall, robotics cell and academy. Each label links to its section. The Day and Night switch changes the whole page theme and plays a short dusk or dawn on the drawing. |
| Why now | Three market forecasts, each linked to its source. Check them again before launch, because forecasts date quickly. |
| Energy | Solar and storage services, with a chart of 24 hours on a solar-plus-storage site. Hover or use the arrow keys to read values, or open the table. |
| Data centers | Services, an animated rack row, and typical rack power by cooling method. |
| Robotics | An interactive robot arm. It follows the pointer, grips on press, and runs its own pick-and-place cycle when left alone. |
| More technology | EV charging, microgrids, drones, digital twins and more. |
| What's next | Thirteen businesses the company is preparing for, from virtual power plants to indoor farms, on a half-circle chart that shows how soon each is expected. The chart is drawn from the lists in the HTML. |
| Solar estimator | Sliders that turn a land area into capacity, yearly energy, homes supplied, CO₂ avoided and the data center load it could carry. |
| Academy | Technician training: the four-step path, six tracks in a tab panel, and who it is for. |
| Who we work with | Six kinds of client, each with a link to the section that fits them. |
| Ways to work with us | Four arrangements compared side by side: build and hand over, power as a service, powered land, and run and staff. The ownership and payment terms are examples to replace with your real offer. |
| How we work, Principles, Questions | Process, what "future-proof" means, and an FAQ. |
| Contact | No form. One "Send us an email" button that opens the visitor's email app, with subject shortcuts and a Copy button for the address. |

## Look and photos

The visual style follows the direction of the Bentol consulting theme: deep green bands, an orange accent, lime highlights, rounded pill shapes and a photo-led hero. It was rebuilt from scratch in this site's own HTML and CSS. No code, images or other files from that theme are used, so no theme license is needed.

The photos in `assets/img/photos/` come from Unsplash and are used under the Unsplash License, which allows free commercial use without credit. They are stock images, not pictures of Hencefield sites or staff, so replace them with your own as soon as you have some.

| File | Unsplash photo ID |
| --- | --- |
| `hero-solar-farm.jpg` | `photo-1497435334941-8c899ee9e8e9` |
| `solar-panels.jpg` | `photo-1508514177221-188b1cf16e9d` |
| `data-hall.jpg` | `photo-1558494949-ef010cbdcc31` |
| `robot-line.jpg` | `photo-1567789884554-0b844b597180` |
| `panel-install.jpg` | `photo-1559302504-64aae6ca6b6d` |
| `roof-install.jpg` | `photo-1624397640148-949b1732bb0a` |
| `tech-lab.jpg` | `photo-1581091226825-a6a2a5aee158` |
| `site-planning.jpg` | `photo-1581092446327-9b52bd1570c2` |

Each file was downloaded from `https://images.unsplash.com/<photo ID>`.

## Make it yours

**Name.** Search `index.html` for `Hencefield` and replace it. The logo mark is the small `<svg class="brand__mark">` in the header and footer, and `assets/img/favicon.svg` is the browser tab icon.

**Email address.** Search `index.html` for `hello@hencefield.example` and replace every match with a real mailbox once you own the domain. It appears in the contact section (the address shown, the main button and each subject link) and on the "Email us" button in the footer.

**Words and numbers.** All copy is in `index.html`. The two spec plates ("Typical project", "Typical hall"), the cooling ranges and the Academy course lengths are examples, so check each one against what you really offer.

**Colors and type.** Every color is a variable at the top of `assets/css/styles.css`, once for day and twice for night (one block follows the device setting, one follows the switch). Keep the two night blocks identical. The typeface is Archivo, loaded from Google Fonts in `index.html`.

**The site plan.** The drawing lives in `assets/js/campus.js`. Building positions are plain numbers near the middle of the file (`HALL`, `ACAD`, `TREES`, `ZONES` and so on), and its day and night colors are the `DAY` and `NIGHT` lists near the top.

**Estimator assumptions.** They are named constants at the top of the estimator block in `assets/js/site.js`: 2 hectares per MWp, 4,000 kWh per home per year, 0.45 tonnes of CO₂ per MWh, a PUE of 1.2 and 90% battery efficiency. Change them to match your market, and update the sentence under the results in `index.html` to say the same thing.

## How contact works

There is no contact form. The contact section has one button, "Send us an email", which is a `mailto:` link. It opens the visitor's own email app with your address and a subject filled in, so nothing has to be connected to a form service and no visitor data passes through the site.

- The subject links under the button ("Solar and storage", "A data center" and so on) open the same email with that subject.
- Buttons elsewhere on the page, such as "Join the waitlist", jump to the contact section and set the subject for the visitor.
- "Ask for a real site study" under the solar estimator also puts the visitor's estimator numbers in the email text.
- If the visitor has no email app set up, the button does nothing. The Copy button next to the address covers that case.

## Files

```
index.html               All content
assets/css/styles.css    All styles, with day and night themes
assets/js/site.js        Theme switch, menu, scroll reveals, tabs, estimator, contact by email
assets/js/charts.js      The 24-hour chart and the rack row
assets/js/horizon.js     The "What's next" horizon chart
assets/js/campus.js      The animated site plan in the hero
assets/js/arm.js         The interactive robot arm
assets/img/              Favicon and social preview image
```

## Built in

- Works on phones, tablets and desktops, down to 320 px wide.
- Day and night themes that follow the visitor's device setting or the switch.
- Keyboard access throughout, visible focus states, and a table behind the chart.
- Animations stop for visitors who ask their device to reduce motion, and pause when off screen.
- The page still reads correctly with JavaScript turned off.
