# Sign-wise inventory (R-Sign-wise-01)

Checked on 2026-12-08 against GitHub `main` commit `73463a1b165b36d3812611e030a652ff6c83535b`.

Remote: https://github.com/cryptonomicsed-byte/Sign-wise

The starter row text was read from Eco Control Center `main` `453ee7b8` (brief hash `3d782463d5a2`). That repo was not cloned again for this pass.

This file records what is in the repo. It does not change the app.

## What this repo is

Sign-wise is a TypeScript web app called SignWise AI. A signed-in person uploads a contract and gets a risk read: red flags, hidden terms, and a rating. The app says it is not a lawyer.

The Eco Control Center card still says only "Migrated from Bino-Elgua/Sign-wise", and its role line calls this a local-business signing and brand tool. That role line does not match the code or the README.

## Live path

```text
person
  -> sign in (email, password, or Google)
  -> upload a file (10 MB max) into Firebase Storage
  -> Cloud Function reads the file
  -> Gemini, or Ollama if that engine is chosen on the analysis page
  -> risk read saved for that person
```

Pages wired in `src/App.tsx`:

| Path | Screen |
| --- | --- |
| `/` | Home dashboard (signed in) |
| `/upload` | Upload (signed in) |
| `/analyze/:docId` | Analysis (signed in) |
| `/settings` | Settings and billing (signed in) |
| `/login` | Sign in |
| `/register` | Create account |
| `/forgot-password` | Reset password |

The header links only to Dashboard, Upload, and Settings.

Cloud Functions in `functions/src/index.ts`:

- `analyzeDocument` uses Gemini (`gemini-2.5-flash` on the image path) with a key kept in the function environment.
- `analyzeWithOllama` is the other engine. The analysis page calls it when the chosen engine is `ollama`.
- `createCheckoutSession` and `stripeWebhook` handle the paid Pro plan. The price itself is `STRIPE_PRO_PRICE_ID`, not a dollar amount in the code. The README says Pro is $9 a month. That dollar amount was not found in the code and was not checked on a live checkout.
- `getUploadToken` and `deleteUserAccount` handle upload and account deletion.

The free plan cap is 3 analyses a month. That number is in both `src/hooks/useAnalysisLimit.ts` and the Cloud Functions (`FREE_LIMIT = 3`).

Checkout return links in code default to `https://signwise.app`. This pass did not open that site.

## Repo facts

- 55 tracked files. Language is TypeScript. `package.json` name is `copy-of-signwise-ai`, version `0.0.0`.
- Scripts: `dev`, `build`, `preview`, `lint` (`tsc --noEmit`). There is no test script and no test file.
- No license file.
- No GitHub issues and no pull requests existed before this inventory.
- Latest commit on `main` is 2026-04-03: "security: remove firebase configuration from git tracking and move to src". The eco card's last-push time is 2026-07-16, with no newer commit.
- Status on the eco card: partial. Canonical: no. Not merged into another repo.
- `.firebaserc` names Firebase project `studio-2062598946-ce0c4` for both default and production. That name is already in the public repo.

## Screens present but not on a page

Nothing else imports these files:

| File | Lines | Note |
| --- | --- | --- |
| `src/components/SignaturePad.tsx` | 119 | Signing pad. Not a route. |
| `src/components/ContractCreator.tsx` | 117 | Drafts a contract. Not a route. |
| `src/components/Dashboard.tsx` | 234 | Older dashboard. The live one is `HomeDashboard.tsx`. |
| `src/components/Settings.tsx` | 221 | Older settings. The live one is `SettingsPage.tsx`. |
| `src/components/UploadArea.tsx` | 315 | Older upload. The live one is `DocumentUpload.tsx`. |
| `src/components/PlanGate.tsx` | 21 | Not imported. |

`src/components/RedFlagCard.tsx` (124 lines) is imported only by `Dashboard.tsx`, which itself is not imported. `src/services/geminiService.ts` (248 lines) is imported only by `ContractCreator.tsx`, `Dashboard.tsx`, and `UploadArea.tsx`. The live analysis page does not use that client file. It calls the Cloud Functions.

Do not delete these until someone decides they are unwanted. This inventory only proves they are not reachable from `App.tsx`.

## Gaps

1. README clone line still says `https://github.com/Bino-Elgua/Sign-wise.git`. The public repo is `cryptonomicsed-byte/Sign-wise`.
2. The eco card purpose and role line do not describe the contract checker. Changing that card is an Eco Control Center edit, not a change in this repo.
3. README says there are no client-side API keys. `geminiService.ts` still builds a Gemini client with `process.env.API_KEY`. That file is only reached from the unused screens above. The live path keeps the Gemini key in the Cloud Function environment.
4. `src/services/firebase.ts` imports `src/firebase-applet-config.json`. That file is listed in `.gitignore` and is not in git. A fresh clone cannot start the client until the file exists on the machine. `.env.example` lists empty `VITE_FIREBASE_*` keys and `GEMINI_API_KEY`, but the client code that was read does not load those `VITE_` names.
5. `migrated_prompt_history/prompt_2026-02-09T07:10:52.754Z.json` is tracked (about 2.4 MB, 185 records). A pattern search found 38 places that look like a key, secret, password, or token set to a value. This inventory does not copy them and does not claim each one is a live password. A later pass should check them by hand, off the page. If any are real, rotate them and remove the file from history.
6. No tests. The app was not started, built, or deployed in this pass.

## What was not done

No application code was changed. No screen was deleted. No secret was copied into this file. The checklist row was not ticked. Nothing was merged.
