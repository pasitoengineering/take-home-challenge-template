# Pasito engineering take-home assignment

Thank you for your interest in Pasito. Pasito is building the AI-native workspace for employee
benefits. We bring together the systems and processes behind benefits, from plan setup and
enrollment to employee communications, so that benefits advisors, HR teams and insurance carriers
spend less time on manual work. Our mission is to simplify employee benefits so that more families
can live healthier lives and retire with dignity.

This assignment contains four challenges. Each addresses a real problem in the employee benefits
industry and reflects functionality we consider important. Select at least one challenge to
complete. You may take on more than one, but a single exceptional solution can earn the highest
evaluation: we assess the depth and quality of the work, not the number of challenges.

There is no single correct solution. We are interested in what you build, the scope you choose to
pursue, and how you reason about the needs of the people who will use it.

## Industry overview

Prior knowledge of the benefits industry is not required. Researching the domain is part of the
assignment, and the depth of that understanding will be evident in your work.

- **Employers** purchase group benefits for their employees annually, at **renewal**.
- **Benefits advisors** (also called brokers) help employers select plans and manage the annual
  process.
- **Insurance carriers** underwrite the plans and publish detailed plan documents covering cost,
  eligibility and coverage start dates.
- **Employees** select their plans during a fixed window called **open enrollment**, which
  typically lasts two to three weeks and is frequently completed on a mobile device.
- Much of this process remains manual: data is transcribed from documents into systems, and the same
  guides and communications are rewritten for each employer every year.

## Challenges

| Challenge | Summary |
|---|---|
| [A. Eligibility extraction](challenges/eligibility-extraction/BRIEF.md) | Extract the eligibility rules contained in plan documents into structured, reviewable data. |
| [B. Census import](challenges/census-import/BRIEF.md) | Parse inconsistent employee census spreadsheets, map each column to a standard schema, and surface data quality issues before quoting. |
| [C. Build Claude Artifacts for benefits](challenges/artifacts-for-benefits/BRIEF.md) | Generate a benefits website from Pasito's plan data and brand, and refine it through conversation with a live preview. |
| [D. Proposal comparison](challenges/proposal-comparison/BRIEF.md) | Turn insurance carriers' proposals into an accurate, comparable view of cost and coverage, and prepare a recommendation for the employer. |

A single challenge pursued in depth constitutes a complete submission. Each brief defines a minimum
bar; what you build beyond it, and in which direction, is up to you. The most valuable additions
are often those we did not anticipate.

## Guidelines

- **Tooling.** You may use any tools, including AI coding agents. You are responsible for all
  submitted code and should be prepared to explain it in detail.
- **Technology stack.** No starter application is provided; you will begin from an empty
  repository. You may use any languages, frameworks and services. Please document your choices and
  the reasoning behind them.
- **Sample data.** Use the data provided in `data/`. Challenges A, B and D use fictional companies
  and individuals. Challenge C uses Pasito's brand, with fictional plans, costs and dates. Do not
  modify the provided data, so that submissions can be compared consistently. You may add your own
  data alongside it.
- **AI models and API keys.** Use your own API key and any model, both for development and within
  your application. Pasito does not provide API keys. If we are unable to run the application, we
  will evaluate it from the demo video.
- **Confidentiality.** Create a private copy of this repository. Do not fork it, and do not publish
  your solution while the hiring process is ongoing.

## Timeline

You have one week from the date you receive this assignment. The time you invest and the scope you
pursue are at your discretion. If you need an extension, let us know as early as possible. Questions
are welcome at any point and do not affect your evaluation.

## Submission requirements

The following items are required:

- A private repository containing your work.
- A README that replaces this one, as described below.
- A demo video of no more than two minutes showing the running application and what you built,
  shared as an unlisted YouTube, Loom or Google Drive link that is accessible to anyone with the
  link.
- Repository access for the GitHub user `pasito-hiring`.

Optional: a hosted deployment, and the complete transcript of your sessions with your coding agent,
as a link or a file in the repository. Remove any API keys before sharing.

### README contents

Replace this README with your own. It is the first document we read. Keep it concise and specific,
and include the following sections:

1. **Setup.** How to run the application from a clean clone, including how to configure your API
   key and which models you used.
2. **Overview.** The challenge or challenges you completed, and what a reviewer can do in the
   application. Where to start, and one difficult case to try.
3. **Beyond the brief.** What you added, changed or introduced beyond the brief, and how it benefits
   the user.
4. **Key decisions.** Your main design and technical decisions, the alternatives you considered, and
   the trade-offs you made.
5. **Validation.** Tests, evaluations with results, and manual checks. If AI is part of the feature,
   explain how you verified that results are consistent across repeated runs.
6. **Use of AI.** Your planning steps (how you broke the problem down before and during
   development) and your main prompts (the prompts that most shaped the work, as written).

## How to submit

1. **Create a private copy.** Select **Use this template**, then **Create a new repository**. Create
   it under your own account and set its visibility to **Private**. Do not fork this repository:
   forks of public repositories are public.
2. **Build your solution.** Commit incrementally; we review the commit history.
3. **Write your README.** Replace this README with your own, as described above.
4. **Grant access.** Under **Settings**, then **Collaborators**, add the GitHub user
   `pasito-hiring`.
5. **Send both links**, to your repository and your demo video, by replying to your invitation or,
   if you found this assignment independently, through the application link.

## Evaluation criteria

There is no single correct answer. We consider the following together:

1. **Functionality.** The application works as demonstrated. We review the video, then run and use
   the application.
2. **Product judgment.** The solution fits the needs of its users, including needs they did not
   state explicitly.
3. **Ambition.** What you added beyond the brief, in a direction of your own choosing, and how far
   you took it. One exceptional solution can earn full credit; additional challenges do not add
   credit on their own.
4. **Use of AI in the product.** AI is applied where it adds value, users retain control where it
   matters, and no information is fabricated.
5. **Use of AI in development.** Your planning steps and main prompts, and how you directed the
   tools.
6. **Engineering quality.** Complete copy, empty and error states, and automated tests and checks.
7. **Reasoning.** Your README clearly explains your decisions and trade-offs.
8. **Domain understanding.** Your work reflects an understanding of how the benefits industry
   operates.
