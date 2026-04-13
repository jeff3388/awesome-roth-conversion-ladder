# Contributing to Awesome Roth Conversion Ladder

Thank you for contributing! Roth conversion strategy sits at the intersection of tax law, investment math, and retirement planning — accuracy matters enormously since errors could lead to incorrect tax optimization decisions.

## Standards

**We prioritize:**
- IRC section references for all legal claims (§408A for Roth IRAs, §72(t) for early withdrawal)
- IRS Publication citations (Pub. 590-A, 590-B for IRA rules)
- Code that is runnable and produces correct numerical output
- Clear labeling of TCJA-dependent figures as "current law" or "if TCJA sunsets"
- Acknowledgment of interactions (ACA, IRMAA, SS taxation) that affect effective marginal rates

**We do not accept:**
- Content that simplifies the pro-rata rule without disclosing its complexity
- Strategies presented without discussion of applicable limitations or edge cases
- Affiliate links to financial products
- Information about specific investment funds or brokers presented as endorsements

## How to Contribute

1. Fork this repository
2. Add your resource with format: `- [Title](URL) — one-line description of unique value`
3. For tax law claims: cite the IRC section, IRS publication, and note the applicable tax year
4. For TCJA-sensitive content: clearly label what changes if TCJA expires
5. Open a Pull Request with a brief description

## TCJA Update Protocol

When legislation definitively extends or allows TCJA to expire:
1. Open an Issue immediately: `[TCJA UPDATE] Brief description of what passed`
2. Update all brackets, rates, and references throughout the README
3. Update the TCJA status note at the top of the file
4. Update "Last reviewed" date

## Annual Update Checklist

- [ ] Roth IRA contribution limits (indexed for inflation)
- [ ] Income phase-out ranges for Roth direct contribution eligibility
- [ ] 401(k) total contribution limit (Mega Backdoor ceiling)
- [ ] IRMAA thresholds (announced each October by CMS)
- [ ] ACA benchmark premium references
- [ ] Tax bracket thresholds for bracket management examples

## Code of Conduct

Many users of this list are planning for financial independence. Be respectful of varying income levels and financial situations. Cite all sources and make mathematical assumptions explicit.
