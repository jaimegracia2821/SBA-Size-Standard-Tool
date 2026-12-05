# NAICS Size Standard Impact Tool

Find the federal contractors whose small-business status would change when an SBA size standard moves, and see how each of them competes today.

**[Open the tool →](https://jaimegracia2821.github.io/SBA-Size-Standard-Tool/)**

Runs in your browser. No account, no sign-in, no installation. Type your NAICS codes and the analysis runs against a prepared dataset, or supply your own USAspending extract, which is never uploaded anywhere.

> **The comment period closed November 20, 2026.** The rule is still a proposal; current size standards apply until SBA publishes a final rule. See [Rulemaking status](#rulemaking-status).

## What it does

When SBA changes a size standard, some firms that are too large to count as small today become small, and a smaller number move the other way. This tool identifies the firms whose status would change, using public federal contract data, and shows how each of them competes today.

Give it your NAICS codes, or a spending extract from USAspending.gov, and two dollar thresholds. It returns:

- **The cohort** — every parent company whose federal obligations fall between the current and proposed standards, on a five-year average matching the averaging period at 13 CFR 121.104
- **How they win work** — the split between full and open competition and each category of set-aside, per company per fiscal year
- **A confidence rating** per company, flagging where the estimate is least reliable
- **A verification checklist** (Word) for signing off on figures before you publish them

It works on any NAICS code and any pair of thresholds. It ships pre-loaded for the August 2026 proposed rule affecting management consulting (Docket SBA-2026-0199), but nothing about the analysis is specific to that rule.

## Read this before you use the output

**The tool measures federal prime contract dollars. Size standards measure total company receipts.**

Under 13 CFR 121.104, size is based on average annual receipts over five fiscal years, from every revenue source, with affiliates included. Commercial revenue, subcontract revenue, and affiliate revenue do not appear in federal award data at all.

A company can therefore look small in this output and be well over the threshold in fact. What you get is a ranked list of candidates worth investigating — not a determination of who is small, and it should never be presented as one. Size determinations rest with SBA and the contracting officer.

The tool flags this in its own output, and rates each company by how reliable its estimate is. The largest firms in any cohort are usually the least reliable, because they carry the most revenue this data cannot see.

## Getting started

There are two ways to load data. Most people should use the first.

### Option 1 — Prepared dataset (recommended)

1. **Open the tool and type your NAICS codes**, separated by commas (for example `541611, 541612`). Leave the box empty to load the full management consulting group, 541611 through 541690.
2. **Confirm the thresholds, then run it.** The current and proposed standards are filled in from the dataset; check them against 13 CFR 121.201 and the proposed rule before you rely on them.

The prepared dataset is built by [MakeGov](https://makegov.com) from the Federal Procurement Data System and SAM.gov entity registrations, already rolled up to parent companies. On this path:

- Company size is measured on each firm's **whole federal book across all NAICS codes**, not just the codes you selected, which is closer to how 13 CFR 121.104 counts receipts. The competition analysis still uses the codes you selected.
- The NAICS scope, fiscal-year window, and defense reporting-delay cutoff are **fixed when the dataset is built**. The tool shows them and locks those controls.
- Companies below a minimum obligation floor in the window are not included. The tool states the floor when the data loads.

### Option 2 — Your own USAspending extract

Use this when you need a scope, date range, or reporting-delay cutoff the prepared dataset does not cover.

1. **Download the data.** On [USAspending.gov](https://www.usaspending.gov/), go to Award Search → Advanced Search → Download → Custom Award Data. Choose **Contracts** and **Prime Award Transactions** — not the award summaries. Filter to your NAICS codes and set the date range to five full federal fiscal years (October 1 to September 30).
2. **Open the tool**, expand *Prefer to use your own USAspending extract?*, and drop in the ZIP or CSV. Don't unpack the ZIP; the tool finds the right file.
3. **Confirm the scope and thresholds, then run it.**

On this path, size is measured on obligations in the selected codes only, because the extract contains nothing else. The workbook records which basis was used for every company.

### On thresholds

The tool will not guess a size standard it doesn't have. Codes that look closely related often carry different standards — within the management consulting group alone the current figures range from $19.0M to $29.0M — and a wrong threshold produces a plausible-looking list of the wrong companies. Every standard you enter by hand must carry a stated source.

Full instructions are in the [User Guide](https://github.com/jaimegracia2821/SBA-Size-Standard-Tool/blob/main/TWG_Size_Standard_Tool_User_Guide.pdf) (PDF).

## Rulemaking status

**The comment periods closed November 20, 2026.** SBA extended both from the original September 21 date ([91 FR 60524](https://www.federalregister.gov/d/2026-19546), September 24, 2026). The rule is still a proposal. Current size standards remain in effect until SBA publishes a final rule with an effective date. Filed comments are public on [Docket SBA-2026-0199](https://www.regulations.gov/docket/SBA-2026-0199) (size standards) and [Docket SBA-2026-0265](https://www.regulations.gov/docket/SBA-2026-0265) (methodology).

The analysis still applies while SBA finalizes the rule: it shows which firms would enter your codes' set-aside pool, how they win work today, and, because it accepts any pair of thresholds, how that changes if the final number differs from the proposal.

**Three impact estimates are now in the record, and they measure different things.**

| Source | Estimate |
|---|---|
| Proposed rule ([91 FR 53741](https://www.federalregister.gov/documents/2026/08/20/2026-17042/small-business-size-standards), August 20, 2026) | A net 114,541 firms newly classified as small, including 37,002 holding FY2025 contracts |
| SBA Office of Advocacy (September 17, 2026) | 4,000 to 6,000 small entities could gain small status — a count that includes nonprofits and local governments, not only contractors |
| SBA [Proposed Size Standard Impact Assessment](https://legacy.sba.gov/sites/default/files/2026-10/Proposed%20Size%20Standard%20Impact%20Assessment%20Report.pdf) (October 1, 2026) | 1,523 active federal contractors not currently small in any industry could gain small status; 1,401 already small in some industries could become small in more; 2,924 in total. SBA derived these by limiting Advocacy's estimate to for-profit businesses |

SBA's October figures revise the 37,002 in the proposed rule. If you cite any of these, name its source, and don't present the 37,002 as SBA's current estimate.

## Privacy

If you upload your own USAspending file, it is read inside your browser and nothing is transmitted anywhere. If you type NAICS codes instead, only those codes are sent, to fetch the prepared dataset. Nothing about you is included in the request. There is no analytics and no logging in the tool. That means it can be used with sensitive pipeline data, and nobody but you holds a copy of what you analyzed. Closing the tab discards everything.

You can also download `index.html` and open it from your own disk. With your own extract it works offline apart from two libraries it loads from a CDN; the prepared dataset needs a network connection.

## Known limitations

- Employee-based size standards cannot be analyzed; spending data contains no headcount. Codes the proposed rule moves to an employee-based standard are flagged and cannot be estimated.
- Subcontract revenue is absent, understating firms that work largely as subcontractors
- Obligations are recorded at award while revenue is earned over the performance period, so annual figures are lumpier than actual revenue
- Company identification depends on the parent identifier in the source data, which is incomplete, and on name matching, which is imperfect — every merge is logged for review
- The prepared dataset has a fixed scope, window, and cutoff, and omits companies below its obligation floor; use your own extract if you need something else
- Downloads may be blocked when the tool is viewed inside a frame; the tool detects this and offers a way out
- Very large extract files are limited by your computer's memory; use a desktop browser

## Built with

[SheetJS Community Edition](https://sheetjs.com/) (Apache-2.0) and [JSZip](https://stuk.github.io/jszip/). Word documents are generated directly as Office Open XML with no additional dependency. Prepared award data by [MakeGov](https://makegov.com) (Tango), from FPDS and SAM.gov.

## Copyright and terms

Copyright © 2026 The Wolverine Group, Inc. All rights reserved.

Provided free of charge for use in analyzing the effect of size standard changes.

## Disclaimer

This tool is provided by The Wolverine Group, Inc. for general informational and educational purposes only. It reflects business and practitioner guidance, not legal, financial, or tax advice, and does not create an attorney-client, advisory, or fiduciary relationship of any kind.

The tool produces estimates derived from public federal spending data. It does not and cannot determine any firm's size status under the Small Business Act or 13 CFR Part 121, and its output is not a size determination, a size certification, or a substitute for either. Size standards, size determinations, affiliation, and eligibility rest with the U.S. Small Business Administration and the contracting officer, and turn on facts not present in this data.

Proposed rules are subject to change or withdrawal and confer no rights. Nothing here should be read as a recommendation to alter a size representation, certification, teaming arrangement, or bid strategy. Verify every threshold and citation against primary sources, and have any business decision reviewed by qualified legal counsel, and where appropriate a financial or tax professional, before acting.

The Wolverine Group, Inc. makes no representations or warranties as to the accuracy, completeness, or suitability of this material for your situation, and disclaims, to the fullest extent permitted by law, any liability for decisions made or actions taken in reliance on it. You remain solely responsible for your own business decisions.
