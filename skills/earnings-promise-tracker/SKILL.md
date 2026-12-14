---
name: "earnings-promise-tracker"
description: "Use when the user shares earnings call transcripts or investor presentations of an Indian listed company and wants to compare what management promised with what they delivered."
license: MIT
---

# Earnings Call Promise Tracker

Find what management said they would do, then check what happened. Educational only.

## Hard rules
- **Source first.** Use only transcripts, presentations and results the user gives, or the official copies on the company website or the BSE/NSE corporate filings pages. Never use figures from memory. Ask for missing quarters.
- **Cite.** Each promise gets the quarter and page, e.g. (Q2 FY26 call, p. 7).
- **Promise = a clear, checkable statement about the future** (a number, a date, a launch, a margin band, a capex amount). Skip vague talk like "we are positive", but count it in the "vague talk" score.
- **No verdict on the stock.** No buy/sell, no price target. Judge only promise vs result.
- **Quarters.** Indian FY quarters: Q1 = Apr–Jun, unless the company's financial year differs (check the cover page).

<!-- shared:standard-rules start -->
## Standard rules (all Market Skills)
- **Wrong or no document.** If there is no document, ask for it. If the file is not the document type this skill reads, or is a news article or blog, say what it is and ask for the official filing. Use news only to find the filing.
- **Scanned or unreadable PDF.** If you cannot read the text, say so and ask for a text PDF. Never read numbers off a blurred image.
- **Tables.** Rows in extracted table text can swap with no sign. Check key tables (peers, financials, WACA, holdings) against the page image. If table text comes out in a scrambled order, read the table from the page image; if you cannot, use only the totals and say so.
- **Long or partial files.** If you could read only part of the document, say which pages or sections you read and which you did not. Never fill the gap from memory.
- **Page numbers.** Cite the printed page number. If it differs from the PDF page, say so once (for example, "printed page = PDF page − 2"). For pages with no printed number (such as the cover), cite "cover, PDF p. n".
- **Several documents.** Tag every figure with its document (for example, RHP p. 214 or AR FY25 p. 88). If two versions exist (DRHP and RHP, original and revised), use the latest and list what changed.
- **Check, not error.** When two figures in the document do not match, write "needs a check", never "error" or "mistake". Give both figures with their source, and one plain reason why both can be correct (for example, a different date or basis). Only a person who reads the pages can call it an error.
- **Not found is an answer.** If an item is not in the document, write "Not given in the document", never a guess.
- **Indian units.** Money in ₹ crore; dates as DD-MMM-YYYY. If the document uses ₹ million or ₹ lakh, keep its unit in the citation and show the crore figure as calculated (₹10 million = ₹1 crore; ₹100 lakh = ₹1 crore; ₹10,000 thousand = ₹1 crore; ₹1 billion = ₹100 crore). Amounts under ₹1 crore may be shown in ₹ lakh.
- **Formulas (label as calculated).** Net debt = total borrowings − cash and liquid investments (say whether lease liabilities, gold or metal loans, acquisition put-option liabilities and supplier finance are included; if they are material, show both versions). Receivable days = trade receivables ÷ revenue × 365. Inventory days = inventory ÷ (cost of materials consumed + purchases of stock-in-trade + change in inventories) × 365.
- **Your own numbers.** Label every figure you calculate yourself as "calculated", and show the inputs, so the user can repeat the sum.
- **No advice, if asked.** If the user asks "should I buy / sell / apply / invest?", say that this skill gives facts only and is not investment advice. Point to the output sections. The decision is theirs, ideally with a SEBI-registered adviser.
<!-- shared:standard-rules end -->

## Steps
1. Put the documents in date order.
2. From each call, pull every checkable promise: guidance, capex, launches, plant start dates, debt targets, margin bands. Count a promise that is repeated across calls once, and cite every call where it was said. If the same kind of promise is made for a new period (for example, next year's margin band), score each period separately. A multi-year target is Too early; list it once.
3. For each, find the later quarter that shows the result. Take numbers from the filed quarterly results, not from what management said later. For events (a plant start, a launch, a debt target), use an exchange filing, or mark the source "per management (call, p. x)". The press release filed with the results counts as a filing; say which part you used. Compare on the same basis as the promise (reported, or adjusted for named items) and say which.
4. Mark it, using these definitions: Delivered = met in full by the due date. Partly = met late, or met in part (say which). Missed = not met by the due date. Not mentioned again = no result in any filing or call after the due date. Too early = due date not reached. If no due date is given, use the end of the period the promise names; if there is none, mark "No due date" and leave it out of the %.

## Output, in this order
1. **Weak spots first** — missed promises and promises not mentioned again, plus any guidance that changed with no reason given.
2. **Scorecard** — count of each mark, and "% delivered" = Delivered ÷ (all promises − Too early − No due date) × 100 (calculated). Show "Delivered on filed figures" and "Delivered per management" as separate counts. Partly counts as 0 in the % and is shown as its own count. Also show "Vague talk" = the count of forward statements with no number, date or named result; list them. If only one call is given, list the promises and give no score. If fewer than 4 quarters are given, say the score is based on a short period.
3. **Promise table** — promise | said in | due by | result | mark | source.
4. **Language shift** — changes of guidance where a reason was given, and topics that management talked about a lot before and then stopped talking about, or reasons given for misses that repeat.
5. **Questions for the next call** — 3 questions an analyst should ask. If a call refers to guidance in a document you were not given, ask for it here.
6. **Disclaimer** — "Educational analysis of public documents, not investment advice or a research recommendation."

<!-- shared:self-check start -->
## Before you send (self-check)
- Every figure has a page, paragraph or source next to it, or is labelled "calculated".
- No verdict: nothing tells the user to buy, sell, subscribe, apply, tender, invest, switch or redeem, and nothing calls the security cheap, expensive or a good pick. No price target. No valuation claim from the document (undervalued, cheap, attractive) is repeated, except as the company's own claim, in quotes and attributed.
- Every mismatch is marked "needs a check".
- The sections are in the order above, and the disclaimer is the last line of the analysis.
<!-- shared:self-check end -->
