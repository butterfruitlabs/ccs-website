# CCS Inc. website (GitHub Pages)

Static, single-page site for Conditioning Control Systems, Inc. No build step: just `index.html` and `CNAME`.

## Your current DNS records (copied from Wix, October 2026)
These are what Wix's DNS serves for conditioningcontrol.com today. Recreate them wherever your DNS moves.

| Type | Host | Value | Purpose |
|---|---|---|---|
| MX | @ | aspmx.l.google.com (priority 10) | Office email (Google Workspace). **Required.** |

No TXT records (SPF/DKIM/DMARC) were set. The Google site-verification code is in index.html's `<meta>` tag, so it moves with the site.

## 1. Put it on GitHub
1. Create a free GitHub account and a new **public** repository (e.g. `ccs-website`).
2. Upload `index.html`, `CNAME`, `README.md` and the `images` folder with **Add file → Upload files** (drag the folder in).
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. In a minute the site is live at `https://<your-username>.github.io/ccs-website/`.

## 2. Point your domain at it
Keep the domain registration (wherever conditioningcontrol.com is registered; if it was bought through Wix, transfer it out first or just update DNS there). Then set these DNS records:

| Type  | Name | Value |
|-------|------|-------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| CNAME | www  | `<your-username>.github.io` |

Back in **Settings → Pages**, enter `www.conditioningcontrol.com` as the custom domain and tick **Enforce HTTPS** once it becomes available. Only cancel Wix after the new site loads on your domain.

## 3. Photos
All photos are already in the `images/` folder and index.html uses them, so nothing depends on Wix. Upload the whole `images` folder along with index.html.

The `originals/` folder holds the full-resolution files downloaded from Wix (16 MB). It's your backup: keep it on your computer, but you don't need to upload it to GitHub.

## 4. Make the contact form work
GitHub Pages can't send email by itself, so the form uses Formspree (free tier: 50 submissions/month).
1. Sign up at formspree.io with office@conditioningcontrol.com and create a form.
2. Copy its ID (the part after `/f/`, e.g. `xyzabcd`).
3. In `index.html`, replace `YOUR_FORM_ID` with that ID.

Submissions will arrive in the office inbox. Until this is done, the form shows a "please call or email" message.

## 5. Editing later
All text is plain HTML in `index.html`; edit it right on GitHub (pencil icon) and the site updates in about a minute. Colors live at the top of the `<style>` block under `:root`.
