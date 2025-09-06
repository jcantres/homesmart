# Joshua Cantres — Real Estate (GitHub Pages Site)

This is a **no‑build** (pure HTML) one‑page site you can host on GitHub Pages in minutes.

## Quick Deploy (New Repo)

1. Create a new repository on GitHub, e.g. `joshua-cantres-site`.
2. Upload these files (`index.html`, `.nojekyll`, `README.md`) to the **main** branch.
3. In the repository: **Settings → Pages →** set **Source** to **Deploy from a branch**, Branch **main** and Folder **/** (root). Save.
4. Wait ~1 minute. Your site will be live at:  
   `https://<your-username>.github.io/joshua-cantres-site/`

### Updating
Just edit `index.html` in GitHub and commit. The site updates automatically.

## Mailchimp Newsletter Hookup

1. In Mailchimp, go to **Audience → Signup forms → Embedded forms**.
2. Copy the `action` URL (looks like `https://<dc>.list-manage.com/subscribe/post?u=<U>&id=<ID>&f_id=<F>`).
3. In `index.html`, search for `list-manage.com/subscribe/post` and replace `<dc>`, `<U>`, `<ID>`, `<F>` with your values.
4. Update the hidden input `name="b_<U>_<ID>"` to use your `u` and `id` too.
5. Commit the change—done.

## Contact Form (Optional Hosted Backend)

The default contact form uses `mailto:` which opens the user’s email app. If you prefer a hosted form:

- **Formspree:** Create a form at https://formspree.io, then replace the `form` tag’s `action` with your Formspree endpoint and set `method="POST"`.
- **Netlify Forms:** If you later move to Netlify, add `data-netlify="true"` and a hidden input `name="form-name"`.
- **Airtable / Zapier:** Embed or POST to a webhook.

## Custom Domain (Optional)

- Buy a domain and add DNS A/ALIAS records to GitHub Pages per their docs.
- Add a `CNAME` file at repo root with your domain, e.g. `www.yourdomain.com`.

## Editing Your Details

Open `index.html` and update:
- Phone number, email, brokerage compliance text
- Social links
- Headshot `<img src=...>`
- FAQ copy if you want to customize more

---

© 2025 Joshua Cantres — Equal Housing Opportunity
