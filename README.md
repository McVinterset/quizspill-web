# quizspill-web

Nettsiden for QuizSpill på [quizspill.no](https://quizspill.no), publisert med GitHub Pages fra `main`, rotmappen. Ingen byggesteg.

- `index.html`: hovedsiden, med fokus på familieutgaven.
- `voksen/index.html`: egen side for voksenutgaven (18+), med aldersbekreftelse og `noindex`.
- `spill/`: nettversjonen av QuizSpill Familie (quizspill.no/spill), bygget fra McVinterset/quizspill-familie.
- `voksen/spill/`: nettversjonen av QuizSpill Voksen (quizspill.no/voksen/spill), bygget fra McTrygve/QuizSpill. Begge spillene er merket `noindex`.
- `404.html`: sender en oppdatering av en side inne i spillet (for eksempel `/spill/forside`) tilbake til starten av spillet.
- `CNAME`: domenet for GitHub Pages.

Ved lansering i januar 2027: fjern `<meta name="robots">` i `index.html` (merket «FØR LANSERING»). Voksensiden skal beholde sin.

Sidene for personvern (`/personvern/`, `/en/privacy/`), vilkår (`/vilkar/`, `/en/terms/`) og sletting av konto (`/slett-konto/`, `/en/delete-account/`) er laget fra tekstene i QuizSpill-repoet, `Claude/nettside/`. E-post til quizspill@vinterset.no merkes `[Familie]` eller `[Voksen]` i emnet, likt appen.


## Oppdatere nettversjonen av spillet

Spillmappene er ferdigbygde filer. Bygg på nytt når appen er endret, fra rotmappen i apprepoet (der `.env.<utgave>.test` ligger):

```
# Familie, i quizspill-familie:
npm run familie:web:bygg -- /spill <sti til quizspill-web>/spill
# Voksen, i QuizSpill/Claude:
npm run voksen:web:bygg -- /voksen/spill <sti til quizspill-web>/voksen/spill
```

Slett `metadata.json` i begge mappene, og legg `<meta name="robots" content="noindex">` inn i `<head>` i begge spillenes `index.html`. Før lansering må spillet bygges mot produksjonsdatabasene (`--miljo prod`). I dag går begge mot testprosjektene.

Gjenstår: butikklenker.
