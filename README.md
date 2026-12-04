# MYFutureJobs – Recruitment & PAPD (single HTML)

The `mfj-recruitment-roles` React demo packaged as one HTML file, for showcasing.
It has the same screens, roles, permissions and mock data, because it is built from the same source code.

## Version 2

Version 2 adds content from PERKESO Report Card V2.5, translated into English and placed by the recruitment feedback:

- **Dashboard:** category, SLA and outcome each have their own row. Past SLA numbers are red and good results green. An alert shows when cases are past SLA. Charts (Apache ECharts, Apache-2.0, built into the page) include two donuts, SLA risk stacked bars with a priority list, a candidate funnel, posts filled, monthly activity, and charts from Jobseeker Management, Special Referrals, ES Inspection and PAPD.
- **PAPD dashboards:** the Admin Officer sees donuts, review target risk bars by officer with a priority list, a PAPD funnel, posts by employer, progress over two weeks, letters by result and working days per stage. Recommending and Certifying Officers see donuts, their waiting cases against the review target, a funnel and posts by outcome.
- **Work basket:** salary, posts filled and candidates sent columns, category and group filters, quick filters with counts, and CSV export. The employer contact card shows the contact person, phone, e-mail, address, call outcome, number of attempts and the next follow-up.
- **Special referrals (Rujukan Khas):** for RS officers and supervisors (RE officers see the menu with a notice that their access is not configured yet). HQ registers and assigns a referral; the RS officer records profiling, CVs sent and follow-ups, and return to work, then proposes closure; a supervisor approves or returns it.
- **ES inspection (Naziran ES):** officers raise a report with evidence files and links. The HQ supervisor acts as the Naziran ES officer and updates the action status.
- **Reports:** one menu item with a sub-menu (Overview, State Achievement, Officer Achievement, MySTEP), replacing the case-count report. Overview has a summary, status and source, and occupation and salary; Officer Achievement has RE / RS and the annual work targets SKT 1.1 to 2.2 with a total KPI; MySTEP has summary, employer, vacancy, jobseeker and placement, with a Year (Month) filter where months can be picked per year. Figures follow the sample Recruitment dashboard deck. CSV export on each table.
- **Jobseeker management** replaces Talent bank, following Pencari Kerja in the Report Card: new candidates, jobseeker records and OB – LOE, with a profile summary, an add and edit form, and sending a person to a case.
- **Look:** stat cards have Material icons (Apache-2.0).
- **Mock data:** extra records fill the screens for presentations. Their dates are counted from the day the demo data is created, so use **Reset demo data** before presenting.
- **Case page:** Send Resume with eligibility checks and placement proof, interview action, extra job details (ASSIST code and source are sample values), a closing evidence panel and a previous notes list.
- **Case Allocation:** salary-band rules, a routing simulation that saves nothing, and officer workload. The bell lists cases past SLA.
- **Supervisors** can do what RE and RS officers can (add, edit, send, endorse and record), plus their own actions. A state supervisor can also propose and approve the same referral closure.
- **Reassignments** is no longer a menu item. Supervisors still reassign from the work basket, and each case keeps its reassignment record.

## How to run

Live version: <https://nuzulasrar.github.io/mfj-recruitment-roles-html/>

1. Get the code:

```bash
git clone https://github.com/nuzulasrar/mfj-recruitment-roles-html.git
```

2. Open the `mfj-recruitment-roles-html` folder and double-click `index.html`. It opens in your web browser.

No Node.js, installation, server or internet connection is needed. You can send the file on its own.

- Use an up-to-date browser. It was tested in Chromium, the engine behind Chrome and Edge.
- Page addresses use `#`, for example `index.html#/app/dashboard`.
- Demo data is saved in the browser. To start over, turn on **CRUD & permission guide** in the user menu, then choose **Reset demo data**.

## Updating the demo

`index.html` is generated, so do not edit it by hand.

The React source is not among this repository's current files. To rebuild, you need it in a separate folder, with `npm install` run in it. Then run this from this folder, replacing the path with the source folder:

```bash
node build.mjs ../mfj-recruitment-roles
```

The version 2 build comes from the `version_2` branch of the React source.
