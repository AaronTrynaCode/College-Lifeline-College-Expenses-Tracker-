# ₹50K — College Lifeline

A no-backend, local-first personal finance web app. All data stays in the browser's local storage.

## Run it on your laptop

Open `index.html` in Chrome (double-click it, then select Chrome if prompted). It works offline after the font request falls back to your system font.

For a local URL instead, open PowerShell in this folder and run either:

```powershell
py -m http.server 8080
```

or, if Python is not installed:

```powershell
npx serve .
```

Then open `http://localhost:8080` in Chrome.

## Included in v0.1

- Starting-balance and end-date setup
- Local persistence, with no accounts or network services
- Fast category-based expense logging
- Edit or delete any recent expense from its `…` menu
- Remaining balance, safe weekly spend, and weekly remaining amount
- Lifeline forecast and projected zero date
- Pre-purchase “Can I afford this?” runway impact check
- Weekly category insight and what-if spend simulator
- Export/import JSON backups from Settings
