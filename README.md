# FP&A models for a B2B SaaS company in cybersecurity

*Résumé en français en bas de page.*

This repository holds four linked Excel workbooks for the financial planning of Company X, a fictitious B2B SaaS company that sells cybersecurity awareness training for employees. The models start from the position at 31 December 2026 (ARR of €18,000k, 1,200 customers, €30,000k of cash) and run monthly over 36 months, from January 2027 to December 2029.

They are built for a finance team (CFO, FP&A) and for management: forecast ARR, size the sales and Customer Success teams, plan headcount, track burn and cash, and prepare the board pack.

> **Fictitious data.** Company X, its customers and all assumptions are made up. The workbooks contain no real company data.

## The models

| Workbook | Content | File |
|---|---|---|
| **3-year ARR model** | ARR bridge month by month (new logo, expansion, contraction, churn), annual view, ARR by customer cohort, NRR and GRR | [xlsx](<models/Company X - 3-year ARR model.xlsx>) |
| **Sales and CS capacity model** | Account executive hiring, ramp, productivity and quota attainment, and the new logo ARR they produce. Customer Success headcount and coverage | [xlsx](<models/Company X - Sales and CS capacity model.xlsx>) |
| **Headcount and opex plan** | Headcount by team, staff costs (FTE × loaded cost), hosting and fixed costs, EBITDA, net burn, cash and runway | [xlsx](<models/Company X - Headcount and opex plan.xlsx>) |
| **KPI pack** | Board metrics by quarter and by fiscal year: ARR, NRR, GRR, burn multiple, CAC payback, magic number, Rule of 40. A "What moved and why" commentary is written by formulas from the figures | [xlsx](<models/Company X - KPI pack.xlsx>) |

The workbooks feed each other. The capacity model sends new logo ARR to the ARR model, which sends closing ARR and customers back for Customer Success coverage. Capacity and ARR feed the headcount plan, and ARR and headcount feed the KPI pack. Figures move through Export and Imports tabs (values pasted, one row per scenario), with no external links, so each workbook opens on its own.

Each workbook holds three scenarios, Low, Mid and High, chosen in one input cell. The files show the Mid scenario: ARR grows from €18,000k to €56,917k at the end of FY2029 (+40.6%, +49.2% and +50.7% a year), with an NRR of 108.3% and a GRR of 89.6%. EBITDA turns positive in FY2029 (€643k), cash ends FY2029 at €18,776k, and the Rule of 40 reaches 52.1%.

![3-year ARR model: dashboard](<screenshots/01 - 3-year ARR model - Dashboard.png>)

![KPI pack: dashboard](<screenshots/04 - KPI pack - Dashboard.png>)

The dashboards of the four workbooks are in [`screenshots/`](screenshots).

## How they are built

- Assumptions sit in separate input cells, in the Inputs tab. Every other cell is a formula, so every output can be traced back to its inputs.
- Each workbook has a "How to use" tab that explains how to fill it in, and a "Definitions" tab (ARR, NRR, GRR, burn multiple, CAC payback, magic number, Rule of 40…).
- The workbooks are built with my financial modeling agent (Claude Code), following my method and house style, and checked by me.

## How they are checked

- **In each workbook**, a Controls tab runs 7 to 9 tests: the ARR bridge closes every month, cohorts add up to closing ARR, customers and headcount roll forward, cash moves with net burn, annual views match the monthly rows. The overall status is shown at the top of each dashboard: OK in all four files.
- **A test bench** rebuilds the 12 versions (4 workbooks × 3 scenarios) and checks them: no formula error, every control OK, imports equal to the exports of the source workbook, key figures recomputed independently, and the house style (no merged cells, no green error triangles, charts without gridlines and with data labels, every term defined). Latest run: 134 checks out of 134.

## About me

Théo Cavalière: 5 years as an M&A analyst at Oaklins, 50+ business plans, Certified Salesforce Administrator. My other models and agents: [agents-ia-finance](https://github.com/theocavaliere-cpu/agents-ia-finance).

## License

All rights reserved: see [LICENSE](LICENSE). This repository is public for viewing only. Any reuse requires my written consent.

---

## Résumé en français

**Modèles FP&A pour un éditeur SaaS B2B en cybersécurité.** Quatre classeurs Excel reliés, pour Company X, une société fictive qui vend des formations de sensibilisation des salariés à la cybersécurité. Ils partent de la situation au 31 décembre 2026 (ARR de 18 000 k€, 1 200 clients, trésorerie de 30 000 k€) et couvrent 36 mois, mois par mois, de janvier 2027 à décembre 2029.

- **Modèle d'ARR à 3 ans** : passage de l'ARR d'un mois au suivant (nouveaux clients, expansion, contraction, churn), vue annuelle, ARR par cohorte de clients, NRR et GRR.
- **Capacité Sales et Customer Success** : recrutement des commerciaux, montée en charge, productivité et atteinte des quotas, ARR nouveau qui en sort ; effectifs et couverture du Customer Success.
- **Plan d'effectifs et d'opex** : effectifs par équipe, coûts de personnel, coûts d'hébergement et frais fixes, EBITDA, burn, trésorerie et runway.
- **Pack KPI du board** : ARR, NRR, GRR, burn multiple, délai de remboursement du CAC, magic number, Rule of 40, avec un commentaire « What moved and why » écrit par formules.

Chaque classeur contient les scénarios bas, mid et haut (Low, Mid, High). Les hypothèses sont dans des cellules d'entrée distinctes, et chaque classeur a un onglet « How to use », un onglet de définitions et un onglet de contrôles, tous OK. Un banc d'essai refait les 12 versions (4 classeurs × 3 scénarios) : 134 contrôles sur 134. Les classeurs sont en anglais. Ils sont construits avec mon agent de modélisation financière (Claude Code) et vérifiés par moi.

**Données fictives :** la société, ses clients et toutes les hypothèses sont inventés ; aucune donnée réelle d'entreprise. Tous droits réservés : voir [LICENSE](LICENSE).
