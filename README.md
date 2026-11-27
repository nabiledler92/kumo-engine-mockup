# Auto Ontology × local Kumo Engine (prototype mockup)

A static three-screen mockup of Auto Ontology's chat answering predictive CRM questions with a Kumo Engine model
trained on the local machine. It is a portfolio companion to the
[Auto Ontology article](https://nabil-takiyuddin.dev/articles/auto-ontology-marketing-crm) and is meant to live at
`kumo.nabil-takiyuddin.dev`.

| Path | Screen |
| --- | --- |
| `/` | The answer: question, plain-language answer, PQL, "data stayed on this machine" tags, a trust note, top 8 of 198 people |
| `/training` | First time a question is asked: steps and progress while the model trains locally |
| `/settings` | Admin picks hosted KumoRFM (data leaves the machine) or local Kumo Engine (data stays) |

## Rules for this repo

- **Synthetic data only.** Every number comes from the seeded synthetic CRM run. No client data, client or employer
  names, and no NVIDIA branding. The "AO" mark is a plain placeholder.
- **Static only.** Plain HTML and CSS, no build step, no API routes. Kumo Engine can't run on Vercel functions (the
  PyTorch install is too large and training takes 60 to 100 s), and the results are precomputed anyway.

## Run locally

```powershell
npx serve .
```

## Deploy

A Vercel project with no framework preset and no build command; the output directory is the repo root.
`vercel.json` turns on clean URLs and a few security headers. Add `kumo.nabil-takiyuddin.dev` under the project's
Settings → Domains. The domain's DNS is on Vercel, so it connects without a manual record.

## Search engines

`sitemap.xml` lists the three pages and `robots.txt` points to it. When a page's content changes, bump its `<lastmod>`.
The IndexNow key file is the `.txt` at the repo root; after a deploy, resubmit changed pages to
`https://api.indexnow.org/indexnow` with host `kumo.nabil-takiyuddin.dev` and that key.

## Analytics

Every page loads Vercel Web Analytics (`/_vercel/insights/script.js`, enabled on the Vercel project) and Google Tag
Manager container `GTM-MKG27HR8`, the same container as nabil-takiyuddin.dev, so GA4 page views for this host land in
the portfolio's GA4 property. Filter by hostname `kumo.nabil-takiyuddin.dev` to see this site on its own.

Vercel Speed Insights (free tier, `/_vercel/speed-insights/script.js`) also runs on every page and reports Core Web
Vitals from real visits in the project's Speed Insights tab.
