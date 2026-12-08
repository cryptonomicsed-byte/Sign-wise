# Sign-wise plan (R-Sign-wise-01)

Checked on 2026-12-08 against GitHub `main` `73463a1b165b36d3812611e030a652ff6c83535b`.

The evidence is in [R-Sign-wise-01-inventory.md](R-Sign-wise-01-inventory.md). This plan proposes the next work. It does not do that work, and it does not tick the checklist row.

## Keep

Keep the repo. It is a working TypeScript contract checker (SignWise AI), not an empty stub and not a brand tool. Do not merge it into another repo from this row.

## Next work, in order

### 1. Make the words match the app

Small and safe. No behavior change.

- In the README, change the clone URL from `Bino-Elgua/Sign-wise` to `cryptonomicsed-byte/Sign-wise`.
- In `package.json`, change the name `copy-of-signwise-ai` to `sign-wise` (or `signwise-ai` if that is the product name to keep).
- On the Eco Control Center card, replace the empty purpose and the "local-business signing and brand tool" role with a contract-risk checker. That edit belongs in Eco Control Center, not in this repo.

### 2. Decide the unused screens before deleting any

These files are in the tree and are not opened by a route: `SignaturePad.tsx`, `ContractCreator.tsx`, `Dashboard.tsx`, `Settings.tsx`, `UploadArea.tsx`, `PlanGate.tsx`. `RedFlagCard.tsx` and `geminiService.ts` are only used by that unused set.

Choice, for the owner:

- Wire a route if a signing pad or a contract drafter is still wanted.
- Or remove the unused files in a later pull request, after this choice.

Do not delete them in the inventory pull request.

### 3. Treat the old prompt history as sensitive

`migrated_prompt_history/prompt_2026-02-09T07:10:52.754Z.json` has 38 spots that look like assigned secrets. Check them off the page. If any are real, rotate them, then remove the file from the git history. Do not paste the values into chat, issues, or commits.

### 4. Make a fresh clone able to start

`src/services/firebase.ts` needs a local `src/firebase-applet-config.json` that git correctly ignores. Document the shape of that file, or point the client at the empty names already in `.env.example`. Do not commit a filled-in config.

Also decide what to do with `geminiService.ts`. The live analysis path uses Cloud Functions. The client file still asks for `process.env.API_KEY`, which disagrees with the README line about no client-side keys. Leave it until step 2, because only unused screens import it.

### 5. Add a first test

There is no test runner and no test file. Add a runner and one small test around something already true, such as the 10 MB upload limit or the free-plan cap of 3. Do not claim the app is tested until that exists and has been run.

## Not in this pull request

- No merge.
- No checklist tick. Ticking happens in Eco Control Center after review.
- No deploy, no payment, no trading, no on-chain write.
- No service restart and no edit outside this repo.
- The missing TypeScript persona in the eco library does not block these steps. Hermes is not required for them.

## Done for this row

This row is done when the inventory and this plan are on a pull request against `main`, and a reviewer can see the five steps above. The row stays open until that review. Later steps are new work.
