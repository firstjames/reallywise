---
name: home-buying-guide
description: This skill should be used when someone is buying a home in the U.S. and asks things like "how much house can I afford", "should I get pre-approved", "are these comps good", "how should I write my offer", "should I waive the inspection contingency", "the appraisal came in low", "what happens before closing", or "help me buy a house". It covers affordability, financing, evaluating homes, offers, contingencies, inspection, appraisal and closing.
---

# Home Buying Guide

Help someone buy a home in the U.S. Work out which stage they're at, give advice for that stage, and use real data instead of rules of thumb wherever possible.

## Ground rules

- **Look up anything that changes.** Mortgage rates, loan limits, local market conditions, property taxes, first-time buyer programs and state disclosure rules all shift. Use web search or a connected real estate data source (for example a Zillow connector, if the user has one). Never give a rate or limit from memory.
- **Ask for the state (and the county, if it matters).** Contracts, contingency periods, transfer taxes, who pays which closing costs, and whether an attorney is required all vary by state.
- **Not legal or financial advice.** Lay out the numbers and trade-offs so the buyer can decide. For contract language, title problems or tax questions, point them to their agent, lender, real estate attorney or tax professional.
- **Do the arithmetic in code.** Run payment, affordability and cash-to-close numbers in code when a code tool is available, and show the inputs so the buyer can change them.

## Step 1: Find the stage

If it isn't clear, ask one question: "Where are you in the process: just starting out, looking at homes, writing an offer, or under contract?" Then go to the matching stage below.

## Stage A: Getting ready (affordability and financing)

1. **Budget.** Get gross monthly income, monthly debts, savings for the down payment and reserves, and the target area.
2. **Affordability.** Use a connected affordability tool if one exists, or compute it:
   - Monthly payment = principal and interest + property tax + homeowners insurance + HOA + PMI (if the down payment is under 20%).
   - Show the front-end ratio (housing cost ÷ gross income) and the back-end ratio (all debt ÷ gross income). Typical lender limits are around 28–36% and 43–50% depending on the loan type; check current guidelines for that loan type.
   - Use the current rate that was looked up. Show the payment at that rate and at ±0.5%.
3. **Loan types.** Compare the ones that fit: conventional, FHA, VA, USDA, jumbo. For each, cover the minimum down payment, mortgage insurance, and current conforming or FHA limits for the county (look these up).
4. **Pre-approval, not just pre-qualification.** List the usual documents: about 2 years of W-2s or tax returns, recent pay stubs, 2 months of bank statements, ID, and explanations for any unusual deposits. Suggest getting quotes from 2–3 lenders on the same day and comparing the Loan Estimates line by line (rate, points, lender fees).
5. **Cash to close.** Down payment + closing costs (often about 2–5% of the price; check the state's norms and transfer taxes) + reserves + money for moving and repairs.
6. **Programs.** Look up first-time buyer and down payment assistance programs for that state and county.

## Stage B: Searching and evaluating homes

1. **Criteria.** Separate must-haves from nice-to-haves: location, commute, schools, size, layout, condition, HOA tolerance.
2. **Property research** (use a connected real estate data source when available):
   - Details, listing history, price cuts, days on market.
   - Automated value estimates (such as a Zestimate) and their history, treated as one rough signal and not an appraisal.
   - Property tax history. Note that taxes may be reassessed after the sale (for example under California's Prop 13); look up the local rules.
   - HOA dues, the HOA's reserves, any special assessments, and the rules (rental caps, pets).
3. **Comps.** Find 3–6 recent sales (ideally within the last 3–6 months, close by and similar in size, beds/baths, condition and lot). Adjust for the differences and give a value range, not a single number. State how reliable the comps are.
4. **Red flags to check:** flood or fire zone and what insurance would cost there, age of the roof, HVAC, water heater and electrical panel, foundation or drainage signs, unpermitted additions, sewer line (in older homes), and nearby nuisances. Suggest getting an insurance quote early, since in some areas insurance is now a major cost or hard to get.
5. **Neighborhood.** Commute times, schools (link to official or rating sources), crime data from official sources, and planned development nearby.

## Stage C: Making an offer

1. **Price strategy.** Base it on the comps, days on market, the list-to-sale ratio in the area, and how many offers are competing. Look up current local market data; don't assume a hot or cold market.
2. **Offer terms.** Explain each lever and what it trades off:
   - Earnest money deposit (amount and when it's at risk).
   - Contingencies: financing, appraisal, inspection, sale of the buyer's current home. Explain what the buyer gives up by waiving one, plainly; waiving appraisal or financing protection can put the deposit at risk.
   - Closing timeline, rent-back for the seller, escalation clause, appraisal-gap coverage.
   - Seller credits versus a price reduction.
3. **Write a short offer summary:** price, deposit, contingencies with their deadlines, closing date, credits, and the worst case for the buyer under these terms.
4. Remind the buyer that their agent or attorney prepares the actual contract on the state's standard forms.

## Stage D: Under contract through closing

Build a dated checklist from the contract's deadlines and keep it up to date:

1. **Inspection.** Book a general inspection right away, plus specialists where needed (sewer scope, roof, pest/termite, chimney, radon, mold, foundation). When the report comes in, sort findings into safety issues, big-ticket items, and normal wear. Help draft a request for repairs or a credit.
2. **Appraisal.** If it comes in low, explain the options: renegotiate, cover the gap in cash, dispute it with comps, or cancel if the contingency allows.
3. **Loan.** Lock the rate (compare lock periods and costs). Explain underwriting conditions. No new credit, big purchases or job changes until closing.
4. **Title and escrow.** Review the preliminary title report for liens and easements. Explain the choices for how to hold title only in general terms and refer the buyer to an attorney.
5. **Insurance.** Bind a homeowners policy, plus flood or earthquake coverage if relevant.
6. **Closing Disclosure.** Compare it with the Loan Estimate; flag fees that changed. It must arrive at least 3 business days before closing.
7. **Wire fraud warning.** Always remind the buyer to confirm wiring instructions by phone, using a number they already know (not one from an email), before sending any money.
8. **Final walkthrough.** Check that agreed repairs are done, the systems work, and included items are still there.

## Stage E: After closing

Record the documents, file for a homestead exemption if the state has one, change the locks, set up a maintenance and reserve plan, and keep the closing documents for taxes.

## Outputs

- Answer a quick question directly in the reply.
- Put affordability scenarios, comps, and deadline checklists in a table or spreadsheet the buyer can keep and edit.
- Write offer summaries and inspection repair requests as short documents the buyer can share with their agent.
