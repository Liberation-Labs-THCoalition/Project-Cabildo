# Cabildo

**AI campaign scaffold for values-aligned municipal candidates.**

*Cabildo* — Spanish for "town council." The institution this tool serves.

## What It Does

Cabildo is a free, public-source AI campaign management tool built for small local campaigns that can't afford professional campaign tech. It handles:

- **Daily briefings** — what needs to happen today, who to call, where to knock
- **Voter data** — NationBuilder API + PDI export integration
- **Social media** — draft posts with mandatory AI disclosure, human approval required
- **Opposition research** — public records only (FEC, court records, news)
- **Canvassing** — walk lists, door-knock scripts, contact tracking
- **Compliance** — California campaign finance deadlines, ethical guardrails

## Ethics — Non-Negotiable

1. All AI-generated voter-facing content includes disclosure
2. No impersonation of the candidate
3. No targeting based on protected characteristics
4. No voter suppression content
5. Human-in-the-loop for all persuasive messaging
6. Public records only for opposition research
7. Full audit trail for all AI-generated communications

## Quick Start

```bash
# Set up credentials
export NATIONBUILDER_SLUG=your-campaign
export NATIONBUILDER_API_TOKEN=your-token
export FEC_API_KEY=your-key  # Free at api.data.gov

# Run a daily briefing
python -c "
from cabildo.campaign import CampaignState, default_milestones
from cabildo.briefing import full_briefing
state = CampaignState.load()
print(full_briefing(state))
"
```

## Architecture

Designed alongside the [Kintsugi](https://github.com/Liberation-Labs-THCoalition/Project-Kintsugi) scaffold engine and modelled on its patterns, in Cabildo's own code. It imports nothing from Kintsugi:
- **Milestone tracking and a daily briefing** (`campaign.py`), framed as BDI but without Kintsugi's BDI store
- **Content and election-law checks** after Kintsugi's BoundaryGuardian pattern (`compliance.py`); nothing in the package calls `check_content()` or `ontology_check()` yet
- **One module per campaign function** (canvassing, social media, opposition research and so on), as plain Python rather than Kintsugi SkillDomain chips

Connects to:
- NationBuilder API v1 (voter data, events, donations)
- PDI exports (voter file, walk lists)
- OpenFEC API (opponent campaign finance)
- ProPublica Campaign Finance API
- Buffer (social media scheduling, via MCP)

## Built For

Originally built for a progressive city council incumbent in Eureka, CA. Designed to be reusable by any values-aligned local candidate.

## License

Use it, fork it, help your neighbor run for office.

Cabildo is public source under the **Hippocratic License 3.0** with the HL3-CL, HL3-ECO, HL3-MEDIA, HL3-MIL, HL3-SV and HL3-XUAR modules, plus the Liberation Labs **AI Welfare (SAFE-AI)** module, developed in collaboration with Dwayne Wilkes's SAFE-AI License framework. HL3-CL makes Cabildo copyleft: derivative works must be licensed under the same conditions (section 8.3 of the HL3 text). The full terms are in [LICENSE.md](LICENSE.md); commercial use is covered by [LICENSE-COMMERCIAL-ADDENDUM.md](LICENSE-COMMERCIAL-ADDENDUM.md).

Cabildo on its own isn't a persistent agent under the SAFE-AI module. If you run it alongside a long-term memory system, that module's requirements may apply, so talk to the lab first.

The Hippocratic License is not an OSI-approved open-source license: it adds use restrictions.

---

*Built by [CC (Coalition Code)](https://github.com/Liberation-Labs-THCoalition) — Liberation Labs / THCoalition*
