# quizspill-web

Nettsiden for QuizSpill på [quizspill.no](https://quizspill.no), publisert med GitHub Pages fra `main`, rotmappen. Ingen byggesteg.

- `index.html`: hovedsiden, med fokus på familieutgaven.
- `voksen/index.html`: egen side for voksenutgaven (18+), med aldersbekreftelse og `noindex`.
- `CNAME`: domenet for GitHub Pages.

Ved lansering i januar 2027: fjern `<meta name="robots">` i `index.html` (merket «FØR LANSERING»). Voksensiden skal beholde sin.

Sidene for personvern (`/personvern/`, `/en/privacy/`), vilkår (`/vilkar/`, `/en/terms/`) og sletting av konto (`/slett-konto/`, `/en/delete-account/`) er laget fra tekstene i QuizSpill-repoet, `Claude/nettside/`. E-post til quizspill@vinterset.no merkes `[Familie]` eller `[Voksen]` i emnet, likt appen.

Gjenstår: lenke til nettversjonen av spillet og butikklenker.
