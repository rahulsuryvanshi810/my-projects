# Projects Done

Every finished project, with where it lives and what was completed.
Last updated: 2026-11-30

## Completed projects

| # | Project | Type | Status | GitHub | On my PC |
|---|---------|------|--------|--------|----------|
| 1 | raktsetu | BI / Healthcare supply chain analytics | ✅ Done, public, 18 tests passing, live dashboard (.pbix to save) | https://github.com/rahulsuryvanshi810/raktsetu | `C:\Users\Rahul\projects\GitHub-Projects\raktsetu` |
| 2 | bullscope | BI / Finance analytics | ✅ Done, tests passing, live dashboard (.pbix/.twbx to add) | https://github.com/rahulsuryvanshi810/bullscope | `C:\Users\Rahul\projects\GitHub-Projects\bullscope` |
| 3 | darkstore-pulse-bi | BI / Power BI + Tableau | ✅ Done, public, tests passing, live dashboard (.pbix/.twbx to add) | https://github.com/rahulsuryvanshi810/darkstore-pulse-bi | `C:\Users\Rahul\projects\GitHub-Projects\darkstore-pulse-bi` |
| 4 | customer-churn-prediction | Machine Learning / Classification | ✅ Done, public, tests passing | https://github.com/rahulsuryvanshi810/customer-churn-prediction | `C:\Users\Rahul\projects\GitHub-Projects\customer-churn-prediction` |
| 5 | music-store-sql-analysis | Data Analysis / SQL | ✅ Done, public, tests passing | https://github.com/rahulsuryvanshi810/music-store-sql-analysis | `C:\Users\Rahul\projects\GitHub-Projects\music-store-sql-analysis` |
| 6 | uplift-targeting | Data Science / Causal ML | ✅ Done, public, tests passing | https://github.com/rahulsuryvanshi810/uplift-targeting | `C:\Users\Rahul\projects\GitHub-Projects\uplift-targeting` |
| 7 | codesync | Full-stack / Real-time | ✅ Done, public | https://github.com/rahulsuryvanshi810/codesync | `C:\Users\Rahul\projects\GitHub-Projects\codesync` |
| 8 | sentinel-gateway | Backend / Distributed systems | ✅ Done, public | https://github.com/rahulsuryvanshi810/sentinel-gateway | `C:\Users\Rahul\projects\GitHub-Projects\sentinel-gateway` |
| 9 | llm-gateway | Backend / AI infrastructure | ✅ Done, public | https://github.com/rahulsuryvanshi810/llm-gateway | `C:\Users\Rahul\projects\GitHub-Projects\llm-gateway` |
| 10 | llm-redteam | AI safety / Evaluation | ✅ Done, public | https://github.com/rahulsuryvanshi810/llm-redteam | `C:\Users\Rahul\projects\GitHub-Projects\llm-redteam` |
| 11 | store-rating-platform | Full-stack web | ✅ Done, public | https://github.com/rahulsuryvanshi810/store-rating-platform | `C:\Users\Rahul\projects\GitHub-Projects\store-rating-platform` |
| 12 | my-projects (this tracker) | Project list | ✅ Done, public | https://github.com/rahulsuryvanshi810/my-projects | `C:\Users\Rahul\projects\GitHub-Projects\my-projects` |
| 13 | Profile README | GitHub profile | ✅ Done, public | https://github.com/rahulsuryvanshi810 | `C:\Users\Rahul\projects\GitHub-Projects\rahulsuryvanshi810` |
| 14 | rahulsuryvanshi810.github.io | Portfolio website | ✅ Done, public, live | https://rahulsuryvanshi810.github.io/ | `C:\Users\Rahul\projects\GitHub-Projects\rahulsuryvanshi810.github.io` |

All GitHub repos are downloaded in `C:\Users\Rahul\projects\GitHub-Projects` (Desktop shortcut: **My Projects**).

Not uploaded (local only): `assignment6`, `assign6wad`, `golu-chiku-1hr`, `neon-galaxy-defender`, `neuro-racer` in `C:\Users\Rahul\projects\Local-Only-Projects`.

## Work log

### 2026-11-30
- [x] Built **raktsetu**: blood bank supply chain analytics for 10 blood centres and 40 hospitals in western Maharashtra. Rule-based data generator + day-by-day inventory engine (FEFO, ABO/Rh substitution, transfers, expiry), 15 SQL questions, Power BI PBIP (92 DAX measures, RLS, what-if, 6 pages; opens cleanly in Power BI Desktop), Tableau workbook, demand forecast with back-test, donor-return model + recall list, network-policy what-if (-26% short, -11% expired), 7-page live dashboard, 18 tests + CI.
- [x] Power BI report redesigned (branded header, styled cards, conditional formatting), refreshed in Power BI Desktop, 6 page screenshots added; LinkedIn post text + 8-slide carousel PDF made.
- [ ] Save `RaktSetu.pbix`; publish Tableau workbook to Tableau Public; post on LinkedIn.

### 2026-11-10
- [x] Built **portfolio website** (rahulsuryvanshi810.github.io): 5 data projects with screenshots, 2 software projects, skills, education, certifications, both resumes as downloads. Plain HTML/CSS, light and dark mode, works on phones.

### 2026-10-24
- [x] Built **bullscope**: Indian stock market, F&O and mutual fund analytics. Real NSE/BSE prices (51 stocks, 11 indices, since Jan 2023) and 80 fund NAVs plus live search of any AMFI fund; 8-page web dashboard (buy/sell flow, option chain + strategy builder, fund screener, holdings and stakes, advisor); Power BI PBIP with 77 DAX measures; Tableau workbook; 8 tests; daily GitHub Actions refresh.
- [ ] Open the PBIP in Power BI Desktop, refresh, save `BullScope.pbix` and screenshots; publish the Tableau workbook to Tableau Public.

### 2026-10-20
- [x] Built **darkstore-pulse-bi**: quick-commerce operations BI on 97k orders from 8 Pune dark stores. Python generator + analysis + 8 tests, Power BI kit (Power Query, 50+ DAX, theme, guide), Tableau kit (calcs, LODs, story), live web dashboard on GitHub Pages.
- [ ] Build `DarkStore_Pulse.pbix` (Power BI Desktop) and `DarkStore_Pulse.twbx` (Tableau Public) from the guides; add screenshots.

### 2026-10-19
- [x] Built **customer-churn-prediction**: IBM Telco data, 3 models with CV, ROC-AUC 0.85, top-30% risk reaches 65% of churners, CSV risk scores, 5 tests. Replaced SafeCity AI on resume.
- [x] Built **music-store-sql-analysis**: 12 SQL business questions on the Chinook database (joins, CTEs, window functions), CSV exports for Power BI, charts, 6 reconciliation tests. Added to resume (replaced Sentinel) and GitHub profile.

### 2026-10-11
- [x] Built **uplift-targeting** data science project:
  - Models: S/T/X-learners and class transformation, written from scratch.
  - Evaluation: Qini curves with bootstrap confidence intervals, IPW policy evaluation.
  - Quality: 12 unit tests and 4 charts.
- [x] Uploaded uplift-targeting to GitHub (public); automatic tests passed.
- [x] Created project list (`README.md` in this repo) and uploaded it.
- [x] Updated GitHub profile README: data science focus, featured projects table, link to project list.
- [x] Made every repo public (8 of 8).
- [ ] Pin top 6 repos on profile (manual: profile → **Customize your pins**).

## Key result to remember (uplift-targeting)
- Women's e-mail: model targets the top 50% of customers and captures **75% of the lift**. Random targeting gets 50% and a "likely buyer" model gets 59%.
- Men's e-mail: no model beats random, so the right call is to send it to everyone.
