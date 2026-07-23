# AI Briefing — signup site

A single-page signup site for the [AI Briefing](https://github.com/Marcomercader/ai-briefing)
daily newsletter. Static HTML, hosted free on GitHub Pages.

## One-time setup

1. **Create a free Formspree form** at https://formspree.io (needs a free account).
   It gives you an endpoint like `https://formspree.io/f/abcdwxyz`.
2. In `index.html`, replace `YOUR_FORM_ID` in the form's `action` with your id
   (the `abcdwxyz` part), commit, and push.
3. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / root**.
   Your site goes live at `https://marcomercader.github.io/ai-briefing-site/`.

## How signups reach the newsletter

When a friend submits their email, Formspree emails **you** the new address.
Add it to `subscribers.txt` in the main `ai-briefing` repo (one email per line)
and commit — the next morning's briefing goes out to them automatically.

> Want signups to add themselves with zero manual step? That's the "fully
> automated / serverless" upgrade — a small function that writes to
> `subscribers.txt` for you. Ask when you're ready.
