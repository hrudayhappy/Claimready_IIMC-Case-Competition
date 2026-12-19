# ClaimReady: concept prototype

Team ProdMAN, IIM Lucknow. Submission for Product Alchemy (ProdExpo 6.0, PMTech Club, IIM Calcutta), case "One Window, Many Services", theme "Responsible Use of AI".

ClaimReady is a readiness check built into the EPFO member portal. Before a member files a PF claim, the assistant Nidhi reads the records EPFO will look at, checks the rule in force against its official source, and says what would get the claim returned and how to fix it. EPFO still decides every claim.

## What the prototype shows

- A recreation of the member portal home with ClaimReady added as one new quick link, plus a floating Nidhi button.
- Four fictional members, each about to file a claim that would be returned:
  - **Ramesh**: name on the EPFO profile differs from Aadhaar (old UAN, closed employer, so a Joint Declaration at an EPFO office).
  - **Priya**: date of exit never marked (fixed online, date taken from the relieving letter).
  - **Arjun**: the rule changed but websites have not (Gazette in force vs. a board announcement vs. an outdated FAQ).
  - **Sunita**: bank IFSC stopped working after the Corporation Bank merger (fixed online).
- A live check animation, verdicts with linked sources, a fix plan, the nearest Lucknow office with a document checklist (location is picked up automatically; outside Lucknow it falls back to Hazratganj).
- A replay of Nidhi giving wrong advice and how the member recovers (report, live re-check, grievance draft, named reviewer, notice to everyone affected).
- A live rulebook showing every watched source, when it was last checked and what changed.
- A guide panel and pointing arrows on every screen, and a Hindi toggle.

## Run locally

It is one static file. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy

The repository deploys to Vercel as a static site with no build step. Import the repository at vercel.com/new (framework preset: Other, no build command, output directory: root). Every push to `main` redeploys.

## Notes

- Not an EPFO website. No official emblem, no sign-in, no data leaves the page.
- All members, UANs and records are fictional. Rule sources are real and linked; their check times and the rulebook counters are simulated.
- AI assistance: built with Claude (Anthropic) under the team's direction; facts were checked against the linked primary sources.
