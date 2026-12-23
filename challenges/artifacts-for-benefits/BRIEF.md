# Challenge C: Build Claude Artifacts for benefits

## Problem

During open enrollment, employees have two to three weeks to select plans for themselves and their
families. Most review the information on a phone and re-select the previous year's plans. Benefits
advisors and HR teams produce the same materials for each employer every year: a benefits website, a
benefits guide, an enrollment announcement and reminder emails. The structure is largely shared; the
plan details differ by employer. Producing these materials by hand is slow, and reusing the previous
year's versions introduces outdated information.

Build an application, comparable to Claude Artifacts, for benefits materials. A user describes what
they need (for example, "an enrollment website for our employees"), and the AI generates it from the
employer's plan data and brand. The user then refines it through conversation, with each change
shown in a live preview. Claude Artifacts is a reference point, not a requirement; you may use any
model.

## Users

- **Builder:** a member of a benefits advisor's or HR team who creates the materials. They are not a
  designer or a developer.
- **Employee:** views the website, often on a phone and sometimes in Spanish, and needs to understand
  the available options and enroll before the deadline.

## Provided materials

For this challenge, Pasito is the employer. The plan data is in `data/pasito/`; start with its
README.

- **Brand:** use Pasito's logo, colors, fonts and tone of voice from our website,
  [pasito.ai](https://pasito.ai).
- **Plans:** plan documents from the insurance carriers, in `plans/documents/`. The plans, costs and
  dates are fictional.
- **Enrollment details:** the plans Pasito offers, employee cost per paycheck, open enrollment dates
  and the new-hire rule, in `enrollment.json`. Not every plan document is part of the offering.

## Requirements

1. From a short request and the provided data and brand, the application generates a complete
   benefits website for Pasito's employees.
2. The builder refines the website through conversation (for example, "shorten the dental section"
   or "add a page for new hires"), sees each change in a live preview, and can undo it.
3. The builder can also edit text and layout directly, and subsequent AI changes preserve those
   edits.
4. All prices, dates and plan details come from the provided data, and only plans in the offering
   are shown. The AI does not invent information.
5. The website is usable on a mobile device and can be shared by link.

## Beyond the requirements

Surprise us. The requirements above are the starting point. Research the problem, understand the
users, and take the product in a direction you believe would make a meaningful difference. We are
particularly interested in ideas we have not thought of ourselves.
