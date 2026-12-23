# Challenge A: Eligibility extraction

## Problem

Eligibility rules determine which employees qualify for which benefits, and when coverage begins and
ends. These rules are written in plan documents and policy guides, for example:

- "Full-time employees working 30 or more hours per week are eligible on the first of the month
  following 60 days of employment."
- "Hourly employees in California are offered a separate medical plan."
- "Executives have no waiting period."

Rules vary by employee group, plan and plan year, and exceptions are often stated in footnotes. They
are currently transcribed into systems by hand. An incorrect rule can leave an employee without
coverage, or extend coverage to someone who is not eligible.

Build a tool that extracts eligibility rules from these documents into structured data, links each
rule to its source text, and enables a reviewer to verify and correct the rules efficiently.

## Users

A benefits specialist who configures plans for many employers ahead of open enrollment. They are
experienced in the domain and will not accept a rule they cannot verify against the source document.

## Provided materials

- Six plan documents, benefits guides and handbooks from three fictional employers, as PDFs in
  `data/eligibility/documents/`, of varying length and quality.
- Beside each PDF, a JSON file with the text layer of each page, as a basic PDF text extractor
  returns it. Use it, or extract the text yourself.
- The employers and their employee groups, in `data/eligibility/employers.json`.
- A short list of fictional employees, in `data/eligibility/employees.json`.

## Requirements

1. A user selects or uploads a document and receives its eligibility rules as structured data,
   covering at minimum: employee groups, eligibility criteria, waiting periods, coverage start and
   end dates, and the plans available to each group.
2. Each rule links to the exact source text, highlighted within the document.
3. A rule the document does not state is marked as missing. The tool does not infer or invent it.
4. A user can accept, edit or flag each rule, and can see which rules still require review.

## Beyond the requirements

Surprise us. The requirements above are the starting point. Research the problem, understand the
users, and take the product in a direction you believe would make a meaningful difference. We are
particularly interested in ideas we have not thought of ourselves.
