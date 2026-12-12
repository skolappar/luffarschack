# Luffarschack med Kotten

Luffarschack med Kotten is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://luffarschack.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/luffarschack

> Tre i rad mot Kotten i den pixliga skogen. Tryck på en ruta, få tre i rad och samla stjärnor – Kotten hjälper hellre än vinner.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## Lgr22

- Matematik årskurs 1–3, Problemlösning: ”Strategier för att lösa matematiska problem i elevnära situationer.” (MA.1-3.6.1)

## About this app

Tre i rad mot Kotten, i en pixlig skog. Barnet trycker på en ruta; Kotten svarar. Hon hjälper
hellre än vinner: hon blockerar ofta men tar bara hem spelet när barnet redan har tre stjärnor.

- Ingen förlust. Blir det fullt säger båda "lika" och spelet börjar om med ett skratt.
- Stjärnorna sparas i `localStorage` (`kotten-luffarschack-stjarnor`).
- Röst via inspelade mp3-filer (Shipholm TTS), ljud via WebAudio som startar vid första beröring.
- Kotten ritas med `kotten.js` ur `verktyg/kotten/` — fjällklippningen måste följa med.
- Fungerar i porträtt och landskap; brädet, Kotten och IGEN-knappen läggs om vid rotation.

Testkrokar i konsolen: `__luff.state()`, `__luff.tap(i)`, `__luff.ny()`, `__luff.layout()`.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
