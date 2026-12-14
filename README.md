# Risk Assessment: Comps & Robbers Inc.

*Comps & Robbers is fictional. The risks are not.*

A complete information security risk assessment for a fictional 40-person property valuation fintech. It includes a scoring method I defined, 11 scored threat scenarios in a risk register, including one AI risk, one risk formally accepted with sign-off, and a one-page executive summary.

## The job this is built for

**GRC Security Analyst, Clear Capital.** The role asks for someone who can run risk assessments, evaluate whether controls work, and apply regulations such as GLBA, CCPA and GDPR.

This project is Project 5 of Get Hired Month from the GRC Engineering Club.

## What it proves

| The job asks for | Where it is |
|---|---|
| Running risk assessments | The methodology and the risk register |
| Evaluating whether controls work | Inherent and residual scores for every risk, with the current controls listed |
| Applying GLBA, CCPA and GDPR | The regulatory applicability section of the methodology, a regulatory link on every risk, and the framework mapping |
| Communicating risk to leadership | The executive summary |
| Making and documenting risk decisions | The formal risk acceptance for R-08 |

## What is in this repository

| File | What it is |
|---|---|
| [00-company-profile.md](00-company-profile.md) | The fictional company: what it does, its people, technology, vendors and data |
| [01-methodology.md](01-methodology.md) | How risks are scored and treated: likelihood and impact scales, risk appetite, acceptance rules, regulatory applicability |
| [02-assets-and-data.md](02-assets-and-data.md) | Systems in scope ranked by criticality, and data types by sensitivity |
| [risk-register.csv](risk-register.csv) | 11 risks with owners, controls, inherent and residual scores, treatments and due dates |
| [03-risk-acceptance.md](03-risk-acceptance.md) | The formal acceptance of R-08, with rationale, compensating controls, sign-off and review date |
| [04-executive-summary.md](04-executive-summary.md) | One page for leadership |
| [05-framework-mapping.md](05-framework-mapping.md) | Every risk mapped to NIST CSF 2.0, NIST SP 800-53, ISO 27001 and 27002, SOC 2, GLBA, CCPA and CPRA, GDPR, plus the AI risk under the NIST AI RMF and ISO 42001 |

GitHub displays the CSV as a searchable table. Open `risk-register.csv` in the file list to see it.

## How to read it

Start with the executive summary for the big picture. Then read the methodology to see how the scores were set, and the register to see every risk in detail. There is nothing to install or run.

## What I would do differently in production

- **Score with the people who own the risks.** Here I scored every risk myself. In a real company each score would come out of a conversation with the risk owner, because they know their systems better than I do.
- **Use real data for likelihood.** Incident history, phishing test results and vulnerability scan trends would replace my judgment for many of these scores.
- **Keep the register in a GRC tool or a tracked system,** with reminders for due dates and review dates, instead of a CSV file.
- **Confirm the regulatory calls with legal counsel.** The applicability decisions here are my reasoned judgment, not legal advice.
- **Link each treatment to evidence,** so anyone can see whether a fix was actually completed.

## What I learned

*Draft for Juanita to rewrite in her own words.*

- Deciding when a regulation does not apply takes more thought than listing the ones that do. CCPA looked like it should apply until I worked through the GLBA exemption and the thresholds.
- A risk register is only useful if every risk has an owner and a date. A score with no owner is just a number.
- Accepting a risk is a real decision with conditions, not a way to make it disappear. Writing down what would end the acceptance early made it feel like a control instead of an excuse.
- Inherent versus residual scores show the value of the controls already in place. They also show where a single control is carrying a lot of weight.
- The fraud risk with fake appraisers reminded me that the biggest risks in a business are not always technical.
- Building R-11, the AI risk, taught me the difference between control types. Detective and corrective controls like appraisals and disputes lower impact, but only a preventive control lowers likelihood.
- There are three scores, not two. Residual is today with current controls, and target is after the fix. I first scored R-11's residual as if the fix were already done.
- Mapping to frameworks is not just paperwork. Mapping to ISO 42001 is what showed me the register was missing an AI risk at all.
