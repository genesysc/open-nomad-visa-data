# 🌍 Open Nomad Visa Database

An open, structured, machine-readable dataset of **digital nomad and remote-work visas** — income thresholds, processing times, dependant rules, tax notes, and requirements — in one clean JSON file.

Built for developers, indie hackers, and remote workers who want to *build with* visa data instead of scraping it out of blog posts. Free to use, MIT-friendly, and pull-requests welcome.

```
11 countries · income thresholds · processing times · dependant rules · tax notes · residency paths
```

> **⚠️ Read this first.** This is **general information, not legal or immigration advice.** Visa rules, income thresholds, and fees change constantly and vary by consulate and nationality. **Always verify against the official government source before relying on any figure.** Final eligibility is decided by the relevant government authority. See [Disclaimer](#disclaimer).

Maintained by **[Meridian Visa Advisory](https://meridian.genesysconsultancy.co.uk)** — an independent nomad-visa advisory. If you want a human (or our AI assistant, grounded in official law + real cases) to check *your* situation, that's what we do.

---

## 📊 What's inside

| Country | Visa | Income test | Path to residency |
|---|---|---|---|
| 🇵🇹 Portugal | D8 Digital Nomad Visa | €3,280/mo | ✅ |
| 🇪🇸 Spain | DNV (Ley de Startups) | €2,849/mo | ✅ |
| 🇪🇪 Estonia | Digital Nomad Visa | €4,500/mo | ❌ |
| 🇭🇷 Croatia | Digital Nomad Residence Permit | €2,300/mo | ❌ |
| 🇬🇷 Greece | Digital Nomad Visa | €3,500/mo | ✅ |
| 🇲🇽 Mexico | Temporary Resident (remote income) | $2,595/mo | ✅ |
| 🇧🇷 Brazil | VITEM XIV | $1,500/mo | ❌ |
| 🇦🇪 UAE | Virtual Working Programme | $3,500/mo | ❌ |
| 🇹🇭 Thailand | Destination Thailand Visa (DTV) | $14,500 savings | ❌ |
| 🇲🇾 Malaysia | DE Rantau Nomad Pass | $2,000/mo | ❌ |
| 🇮🇹 Italy | Digital Nomad Visa | €2,333/mo | ✅ |

*Figures are the headline thresholds published by each government, in the currency they publish them in. They are illustrative and must be verified before use.*

---

## 🚀 Usage

Everything lives in a single file: [`visa-data.json`](./visa-data.json).

### JavaScript / TypeScript
```js
import data from "./visa-data.json" assert { type: "json" };

// Countries you could qualify for on €3,000/mo remote income
const affordable = data.countries.filter(
  c => c.incomeTest.type === "monthly_income" && c.incomeTest.monthlyMinimum <= 3000
);
console.log(affordable.map(c => `${c.country} — ${c.visa}`));
```

### Python
```python
import json, urllib.request

url = "https://raw.githubusercontent.com/genesysc/open-nomad-visa-data/main/visa-data.json"
data = json.load(urllib.request.urlopen(url))

fast = [c for c in data["countries"] if c["processingWeeks"]["max"] <= 8]
print([c["country"] for c in fast])  # visas that can be decided in 8 weeks or less
```

### Shape of each record
```jsonc
{
  "id": "spain",
  "country": "Spain",
  "region": "Europe",
  "schengen": true,
  "visa": "Digital Nomad Visa (Ley de Startups)",
  "incomeTest": { "type": "monthly_income", "monthlyMinimum": 2849, "currency": "EUR" },
  "dependents": { "allowed": true, "incomeUpliftPerDependent": 0.75 },
  "processingWeeks": { "min": 20, "max": 40 },
  "pathToResidency": true,
  "taxNote": "…",
  "summary": "…",
  "requirements": ["…"]
}
```

- `incomeTest.type` is `"monthly_income"` **or** `"savings_threshold"` — don't assume every visa tests monthly income (Thailand's DTV tests savings).
- `dependents.incomeUpliftPerDependent` is a *fraction of the base income* added per dependant (e.g. `0.5` = +50%). Some visas use `savingsPerDependent` instead.
- All money is in the currency each government publishes (`EUR` or `USD`) — **not** converted.

---

## 🤝 Contributing

Corrections and new countries are very welcome — this is exactly the kind of data that rots without community eyes on it.

1. Fork and edit `visa-data.json`.
2. **Cite an official source** for any figure you add or change (government immigration page, consulate PDF, official gazette). Put the link in your PR description.
3. Keep the disclaimer honest — if a figure is contested or you're unsure, add a `note` field rather than stating it as fact.
4. Open a PR. That's it.

Good first contributions: adding a country we don't cover, updating a threshold that changed, or adding an official `sourceUrl` to an existing record.

---

## 📅 Freshness

Immigration rules move fast. This dataset carries a `meta.lastUpdated` date — treat anything older than a few months as "verify before trusting." We refresh it periodically, but a PR is the fastest way to fix a stale figure.

---

## ⚖️ License

- **Data** (`visa-data.json`): [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) — use it anywhere, just credit *Open Nomad Visa Database by Meridian Visa Advisory* with a link back.
- **Code / examples**: MIT.

A link back to [meridian.genesysconsultancy.co.uk](https://meridian.genesysconsultancy.co.uk) is appreciated and keeps this maintained.

---

## Disclaimer

This repository provides **general information only** and is **not** a substitute for licensed legal or immigration advice. Income thresholds, fees, processing times, and eligibility rules change frequently, differ by consulate and by the applicant's nationality, and can be interpreted differently case-by-case. Nothing here is a promise of eligibility or outcome. **Always confirm the current rules with the official government authority (or a qualified adviser) before making any decision or application.** The maintainers accept no liability for reliance on this data.

---

<p align="center">
  <em>Maintained with ☕ and a lot of consulate PDFs by <a href="https://meridian.genesysconsultancy.co.uk">Meridian Visa Advisory</a>.</em><br>
  <em>Not a law firm. Not affiliated with any government.</em>
</p>
