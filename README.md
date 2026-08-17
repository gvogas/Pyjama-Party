# Party Pyjama Pour Petit Chiens — static site

Static rebuild of ndgdoggiecare.com (currently on Wix). No build step, no
dependencies — plain HTML and one CSS file.

```
ndg-doggie-care/
├── index.html          Accueil / home
├── overnights.html     Overnights
├── pictures.html       Gallery
├── download-images.sh  Pulls originals off the Wix CDN
└── assets/
    ├── styles.css
    └── images/         (icons included; photos land here after the script runs)
```

---

## 1. Get the images

**Do this while the Wix site is still live.**

```bash
cd ndg-doggie-care
bash download-images.sh
```

The pages reference `assets/images/*` — until you run this, they'll show broken
images. The script also prints an ImageMagick one-liner to compress them, which
you should run: several originals are 5312px wide and would make the site
crawl on mobile.

The social icons (`icon-*.svg`) are already in the repo — I drew simple ones
rather than copying Wix's platform icons.

**One image I deliberately skipped:** the site uses a Wix stock photo
(`11062b_…`). That license is tied to Alexandra's Wix subscription and doesn't
transfer to a self-hosted site. It was decorative, so I left it out. If she
wants something there, use one of her own photos.

## 2. Wire up the contact form

Static hosts can't process form submissions. The Wix form won't work once you
move off Wix. In `index.html`, find `YOUR_FORM_ID` and pick one:

- **Formspree** (free tier is fine for this volume) — sign up, create a form,
  paste the endpoint. Zero code.
- **Netlify Forms** — if hosting on Netlify, add `netlify` to the `<form>` tag
  and delete the `action`.
- **No form at all** — replace it with a `mailto:` link and the phone number.
  Honestly reasonable here; most of her bookings probably come by phone anyway.

Test it end-to-end and confirm Alexandra actually receives the email.

## 3. Deploy

Any static host. Drag the folder into **Netlify Drop**, or push to GitHub and
connect **Cloudflare Pages** / **GitHub Pages**. All free at this traffic level.

**Don't cancel Wix until the domain is moved.** Order of operations:

1. Deploy to a temporary URL, check it on a real phone.
2. Point `ndgdoggiecare.com` DNS at the new host.
3. Confirm HTTPS is issued and the site loads on the real domain.
4. *Then* cancel Wix.

Also worth doing: keep `/overnights` and `/pictures-1` working as URLs, since
they're indexed. Either name the files to match, or add redirects
(`_redirects` on Netlify, `_headers`/rules on Cloudflare) from the old paths.

---

## Things I found on the live site — check these with Alexandra

These are real problems on the current site, not things I introduced. I've made
a judgment call on each; confirm before launch.

1. **Email address looks like a typo.** The site's contact section reads
   `Partypyjamapourpetiechiens@gmail.com` — *petie*, not *petit*. Her Facebook
   page lists `partypyjamapourpetitchiens@gmail.com`. I used the Facebook
   spelling. **Confirm which one actually receives mail** — if the site version
   is wrong, she's been silently losing enquiries.

2. **A stranger's email is published on the site.** The contact section has
   `bonniemacinnis@gmail.com` and a duplicate phone number sitting in it —
   almost certainly leftover test data in the Wix form. I left it out rather
   than republish someone's personal address. Flag it to her.

3. **The address is cut off.** The live page says `Pierrefonds, montreal,Qu`.
   I wrote it as "Pierrefonds, Montréal, Québec." Get the real street address if
   she wants one shown — and if she doesn't (reasonable, it's her home), the
   city is enough.

4. **Location contradicts itself.** The banner says "Now located in
   Pierrefonds," the About text says "West Island area," the domain says NDG,
   and Facebook says NDG. Pierrefonds *is* West Island, so those two agree — but
   NDG doesn't, and the domain name reinforces it. She should pick one story.

5. **Duplicate photo in the gallery.** The same image appears twice (positions 6
   and 15). I included it once — 14 unique photos.

6. **No alt text on any gallery image.** I put generic placeholders in.
   Real descriptions would help both accessibility and local search.

7. **Copyright year said 2018.** Now auto-updates via a one-line script.

8. **"More..." menu.** I couldn't see what's behind it — the Wix nav collapses
   overflow items. I replaced it with a Contact link. If there are other pages,
   send me the URLs and I'll add them.

9. **Prices differ between pages.** Home says walks are "$25–$30 for one hour or
   $40 for two hours"; Overnights says "$25–$30 an hour." Not contradictory, but
   the two-hour rate only appears in one place. Worth making consistent.

---

## A thought on direction

You already built her the full redesign — bilingual EN/FR toggle, day-to-night
scroll theming, structured data. This clone is a faithful copy of the *old* Wix
site, which is a fine migration target if the goal is "same site, off Wix, no
monthly fee."

But if she hasn't seen the redesign yet, show her both before you spend more
time here. It'd be a shame to host the 2018 version if the better one is sitting
finished on your drive.
