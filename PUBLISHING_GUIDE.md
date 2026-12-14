# Publication instructions / Veröffentlichungsanleitung

## 1. GitHub

The [personal repository](https://github.com/humanobmann/leadflow-bridge) already exists and is public under **humanobmann**. Do not initialize a new repository, overwrite its history, or push directly to `main`.

1. Review the current contents and rights to the included assets.
2. Review the documentation changes in a PR, then require green CI on the exact release commit. The [existing reference run](https://github.com/humanobmann/leadflow-bridge/actions/runs/44104808670) is for `736447025ea4`, not for an unpublished change.
3. After separate approval, if a versioned GitHub release is wanted, use the unused `v2.0.0` tag only on the confirmed release commit. Describe the software as a **local demo**. Do not include real records or publish an unverified binary.

## 2. Upwork Portfolio

Open your Upwork freelancer profile and use the **Portfolio** section to add a new project. Paste the English title and text from [PORTFOLIO_UPWORK.md](PORTFOLIO_UPWORK.md). Mark the item as an **independent demonstration**, not a customer assignment.

Upload the three images **in this order**, from the `assets/upwork/` folder:

1. `01_portfolio_cover.png`
2. `02_demo_dashboard.png`
3. `03_architecture.png`

Each is **1000 × 750 pixels (4:3)**, in PNG format. Upwork's official recommendation is 1000 × 750 for portfolio images: https://support.upwork.com/hc/en-us/articles/360016144974-How-to-enhance-your-freelancer-profile

Use the [already public source repository](https://github.com/humanobmann/leadflow-bridge) as supporting evidence. Publishing or editing the Upwork portfolio is a separate action.

## 3. Final public claims review

Allowed after re-running tests: "Independently built local Python integration demo; 21 automated tests, CSV validation, bounded retries, idempotent REST API, read-only dashboard, and end-to-end localhost smoke test."

Do **not** claim: a HubSpot/Salesforce integration, real customer project, client testimonials, commercial performance gains, production security certification or passing cloud CI runs that have not actually executed.

## Deutsch kurz

Das [bestehende öffentliche Repo](https://github.com/humanobmann/leadflow-bridge) verwenden, kein zweites anlegen. Vor einem versionierten Release die Rechte prüfen und CI für den genauen Commit abwarten. Bei Upwork kann die Demo nach gesonderter Freigabe mit den drei Bildern aus `assets/upwork/` gezeigt werden. Das Projekt nicht als Kundenauftrag darstellen.
