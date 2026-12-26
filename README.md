# quizspill-web

Nettsiden for QuizSpill på [quizspill.no](https://quizspill.no), publisert med GitHub Pages fra `main`, rotmappen. Ingen byggesteg.

- `index.html`: hovedsiden, med fokus på familieutgaven.
- `voksen/index.html`: egen side for voksenutgaven (18+), med aldersbekreftelse og `noindex`.
- `404.html`: side for adresser som ikke finnes.
- `CNAME`: domenet for GitHub Pages.
- `feil.js`: feilrapporter fra sidene til Sentry-prosjektet `vinterset-as/nettsider`.

Ved lansering i januar 2027: fjern `<meta name="robots">` i `index.html` (merket «FØR LANSERING»). Voksensiden skal beholde sin.

Sidene for personvern (`/personvern/`, `/en/privacy/`), vilkår (`/vilkar/`, `/en/terms/`) og sletting av konto (`/slett-konto/`, `/en/delete-account/`) er laget fra tekstene i QuizSpill-repoet, `Claude/nettside/`. E-post til quizspill@vinterset.no merkes `[Familie]` eller `[Voksen]` i emnet, likt appen.


## Nettversjonen av spillet (avpublisert)

19.12.2026 lå nettversjonen ute på `/spill` (Familie) og `/voksen/spill` (Voksen) og ble testet av produkteier. Den ble tatt ned samme dag etter ønske, inntil videre. For å slå den på igjen: tilbakestill commiten «Avpubliser nettversjonen av spillet» (den legger tilbake byggene, knappelenkene og omdirigeringen i `404.html`), eller bygg på nytt som under og pek knappene til `/spill/` og `/voksen/spill/`.

Spillmappene er ferdigbygde filer. Bygg på nytt når appen er endret, fra rotmappen i apprepoet (der `.env.<utgave>.test` ligger):

```
# Familie, i quizspill-familie:
npm run familie:web:bygg -- /spill <sti til quizspill-web>/spill
# Voksen, i QuizSpill/Claude:
npm run voksen:web:bygg -- /voksen/spill <sti til quizspill-web>/voksen/spill
```

Slett `metadata.json` i begge mappene, og legg `<meta name="robots" content="noindex">` inn i `<head>` i begge spillenes `index.html`. Før lansering må spillet bygges mot produksjonsdatabasene (`--miljo prod`). I dag går begge mot testprosjektene.

Gjenstår: butikklenker.
