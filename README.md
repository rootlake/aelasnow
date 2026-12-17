# Aela Snow — The Rose of Averre

Promo site for *The Rose of Averre* (Book One of *The Lystian Knights*).

Static HTML. Planned host is Cloudflare Pages. Paths are relative, so a custom domain works without a rebuild.

## Local preview

```bash
npx --yes serve .
```

Open the URL it prints (usually `http://localhost:3000`).

## Cloudflare Pages

Connect the GitHub repo. Build command empty, output directory `/`. A private repo keeps the gallery file off GitHub’s public file browser. The page is still reachable by anyone who has its URL.

## Readers' list

Addresses go to [EmailOctopus](https://emailoctopus.com). The homepage section is ready; paste their inline-form embed over the placeholder in `index.html`.

Bonus / list thank-you page: `bonus/` (live: `https://rootlake.github.io/aelasnow/bonus/`).
Not linked from the public site; `noindex`. Put this URL in the EmailOctopus welcome email.

Placeholder artwork gallery (for later): `extras/gallery.html`.

1. Form style: inline. Email field only. Form **Settings → Redirect URL**: `/list/thanks.html` on the live domain, once that domain exists. Until then, use a success message that says to check email.
2. On the list, turn on double opt-in (**Consent & customisation → Double opt-in email**).
3. **Automations → Create**, trigger **Contact added**, send one email that contains the gallery URL. Start the automation.

## Later: own hosting

Upload / sync the whole project root (`index.html`, `css/`, `js/`, `assets/`). No build step.

## Assets

See [`assets/README.md`](assets/README.md). Put new graphics in the matching folder; keep print masters in `assets/source/`.
