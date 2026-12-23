# Challenge D: Proposal comparison

## Problem

When an employer's benefits are up for renewal, a benefits advisor sends insurance carriers a
**request for proposal** (RFP): the employer's census, the plan designs requested, the terms, and a
list of questions. Each carrier replies in its own format. One sends a formatted proposal, another a
spreadsheet, another an email.

The advisor then builds a comparison by hand, usually in a spreadsheet, and recommends a carrier to
the employer. Proposals are rarely comparable as received: rates use different units, plan designs
differ from what was requested, and conditions that change the price appear in notes. An error at
this stage can lead an employer to choose a plan that costs more, or covers less, than it appears
to.

Build a tool that turns an RFP and the carriers' proposals into an accurate comparison, and helps
the advisor prepare a recommendation that they can defend.

## Users

A benefits advisor who manages many renewals at once. They present the comparison to the employer's
HR and finance leaders, and must be able to explain every number in it.

## Provided materials

- The RFP from a fictional employer, Tidewell Logistics, for dental, life and disability coverage,
  in `data/proposals/rfp.pdf`.
- The census sent with the RFP, one row per employee, in `data/proposals/census.csv`.
- Five carrier proposals, in `data/proposals/responses/`: three PDFs, one spreadsheet and one email.
  All carriers and individuals are fictional.

## Requirements

1. A user loads the RFP, the census and the proposals, and sees the proposals side by side for each
   line of coverage: rates, plan design, rate guarantee, conditions and answers to the RFP's
   questions.
2. Each value links to its source in the proposal. A value the proposal does not state is marked as
   missing. The tool does not infer or invent it.
3. The tool shows where each proposal differs from what the RFP requested.
4. The tool calculates the annual cost of each proposal from its rates and the census, on a
   comparable basis, and shows the calculation.
5. The user can correct any value, and the costs and comparison update accordingly.
6. The tool drafts a recommendation for the employer, based on the comparison, that the user can
   edit.

## Known difficulties

The proposals intentionally include difficult cases, among them: rates expressed in different units,
different dental coverage tiers, and conditions stated only in notes. The list is not exhaustive.
Identifying the remaining cases and deciding how to handle them is part of the challenge.

## Beyond the requirements

Surprise us. The requirements above are the starting point. Research the problem, understand the
users, and take the product in a direction you believe would make a meaningful difference. We are
particularly interested in ideas we have not thought of ourselves.
