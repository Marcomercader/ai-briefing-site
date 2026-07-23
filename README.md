# AI Now — signup site

The terminal-style signup page for the **AI Now** daily AI briefing.
Static HTML, hosted free on GitHub Pages. Signups are **fully automated** — new
subscribers are added to the newsletter with no manual step.

Live: https://marcomercader.github.io/ai-now/

## How the automation works

```
friend types name + email on the site
        │
        ▼
Formspree  ──emails──▶  your Gmail  ("New AI Now subscriber")
        │
        ▼
GitHub Action (hourly) reads that email over IMAP
        │
        ▼
appends the address to subscribers.txt in the private ai-briefing repo
        │
        ▼
next morning's briefing goes out to them automatically
```

No pasting, no manual approval. See the ingest script + workflow in the
`ai-briefing` repo (`scripts/ingest_signups.py`, `.github/workflows/ingest-signups.yml`).

## One-time setup (≈3 minutes)

1. **Create a free Formspree form** at https://formspree.io.
   - New form → name it "AI Now" → set the notification email to your Gmail
     (`marcoopertti@gmail.com`).
   - It gives you an endpoint like `https://formspree.io/f/abcdwxyz`.
2. **Paste it into `index.html`** — replace `YOUR_FORM_ID` in the form `action`
   with the whole URL. Commit + push.
3. **Confirm your email** — Formspree sends a one-time verification to your Gmail
   the first time the form is submitted; click it once.
4. **Check Gmail IMAP is on** — Gmail → Settings → Forwarding and POP/IMAP →
   "Enable IMAP" (on by default for most accounts).

That's it. The hourly GitHub Action and the existing Gmail app-password secret
handle everything else.

## Test it

Submit your own email on the live site, then either wait for the hourly run or
trigger it manually: in the `ai-briefing` repo → Actions → "Ingest signups" →
Run workflow. You should see yourself added to `subscribers.txt`.
