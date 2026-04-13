# Awesome Roth Conversion Ladder [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of formulas, bracket management strategies, tax optimization tools, and research for Roth IRA conversions — including the Roth Conversion Ladder for early retirees and the 2026 TCJA tax window.

**Financial Disclaimer**: Roth conversion decisions interact with your entire tax picture — IRMAA surcharges, ACA premium subsidies, state taxes, and Social Security taxation. This repository is for educational purposes only. Consult a fee-only financial planner or CPA for your specific situation. Nothing here constitutes tax or financial advice.

_Last reviewed: April 2026 | TCJA expiration status: **unresolved as of publication** | Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md)_

---

## Why Roth Conversions Matter in 2026

Two forces are converging to make 2026 a particularly important year for Roth conversion planning:

**1. TCJA Sunset (December 31, 2025)**
The Tax Cuts and Jobs Act's individual provisions — lower marginal rates, higher standard deduction, higher estate tax exemption — are scheduled to expire December 31, 2025. If Congress does not act:
- The 22% bracket becomes ~25%
- The 24% bracket becomes ~28%
- The 32% bracket becomes ~33%
- The 37% bracket becomes ~39.6%

**Status April 2026**: Congress has not definitively acted. Some provisions may be extended retroactively. Monitor [Congress.gov](https://www.congress.gov) for current status.

**2. Required Minimum Distributions (RMDs)**
SECURE 2.0 raised the RMD starting age to **73** (75 for those born after 1960). Early conversion reduces future RMDs and the associated forced ordinary income in your 70s+.

---

## Contents

- [The Roth Conversion Ladder: Mechanics](#the-roth-conversion-ladder-mechanics)
- [Tax Bracket Management Formula](#tax-bracket-management-formula)
- [The 5-Year Rules (There Are Two)](#the-5-year-rules-there-are-two)
- [ACA Subsidy Cliff Interaction](#aca-subsidy-cliff-interaction)
- [IRMAA Medicare Surcharge Interaction](#irmaa-medicare-surcharge-interaction)
- [Social Security Taxation Interaction](#social-security-taxation-interaction)
- [Backdoor Roth IRA](#backdoor-roth-ira)
- [Mega Backdoor Roth](#mega-backdoor-roth)
- [TCJA 2026: Conversion Window Math](#tcja-2026-conversion-window-math)
- [Open-Source Tools & Calculators](#open-source-tools--calculators)
- [Academic Research & Further Reading](#academic-research--further-reading)

---

## The Roth Conversion Ladder: Mechanics

The "Roth Conversion Ladder" is a strategy popularized in the FIRE (Financial Independence / Retire Early) community for accessing retirement funds before age 59½ without the 10% early withdrawal penalty.

### Core Mechanism

```
Year 0: Early retiree with large Traditional IRA balance, age ~45
Year 1: Convert $X from Traditional IRA to Roth IRA (pay income tax this year)
Year 2: Convert $X again
Year 3: Convert $X again
Year 4: Convert $X again
Year 5: Convert $X again
Year 6: Withdraw Year 1's conversion TAX-FREE AND PENALTY-FREE
         (5-year seasoning period has elapsed)
Year 7: Withdraw Year 2's conversion, etc.
```

The critical rule: Roth IRA **conversion principal** (not earnings) can be withdrawn after **5 years** from the conversion date, penalty-free, regardless of age.

```python
def roth_ladder_schedule(
    annual_living_expenses: float,
    traditional_ira_balance: float,
    annual_conversion_amount: float,
    start_age: int,
    current_marginal_rate: float,
    future_ordinary_rate: float = None,  # Post-TCJA rate if different
    years_to_model: int = 10,
) -> list:
    """
    Model a Roth conversion ladder: when conversions are taxed,
    when ladder rungs become accessible, and the net tax cost.
    """
    if future_ordinary_rate is None:
        future_ordinary_rate = current_marginal_rate

    schedule = []
    ira_balance = traditional_ira_balance
    ladder_rungs = []  # (year_converted, amount, accessible_from_year)

    for year in range(1, years_to_model + 1):
        age = start_age + year - 1
        conversion = min(annual_conversion_amount, ira_balance)
        ira_balance -= conversion

        # Tax paid on conversion in this year
        tax_on_conversion = conversion * current_marginal_rate

        # This rung becomes accessible in (year + 5)
        accessible_year = year + 5
        ladder_rungs.append({
            "converted_year": year,
            "age_at_conversion": age,
            "amount": round(conversion, 0),
            "tax_paid": round(tax_on_conversion, 0),
            "accessible_from_year": accessible_year,
            "accessible_at_age": start_age + accessible_year - 1,
        })

    return ladder_rungs

# Early retiree, age 45, $500k Traditional IRA, converting $40k/year
schedule = roth_ladder_schedule(
    annual_living_expenses=40000,
    traditional_ira_balance=500000,
    annual_conversion_amount=40000,
    start_age=45,
    current_marginal_rate=0.22,
)
for rung in schedule[:7]:
    print(rung)
```

### Bridging the 5-Year Gap

During years 1-5 of the ladder, you need other income sources:
1. **Taxable brokerage account** (LTCG rates, potentially 0%)
2. **Roth IRA contributions** (accessible anytime — contributions, not earnings)
3. **72(t) SEPP payments** (Substantially Equal Periodic Payments — alternative route)
4. **Cash savings** from pre-retirement

---

## Tax Bracket Management Formula

The core optimization question: **how much to convert each year to fill up a bracket without crossing into the next one?**

```python
def optimal_conversion_amount(
    ordinary_income_non_conversion: float,  # W-2, SS, pension, dividends etc.
    standard_deduction: float,              # 2026: ~$15,000 single / ~$30,000 MFJ (verify for 2026)
    target_bracket_top: float,             # The top of the bracket you want to fill
    filing_status: str = "single",
) -> dict:
    """
    Calculate maximum Roth conversion to fill up to the top of a target bracket.

    2026 Tax Brackets (TCJA extended — verify current status):
    Single: 10%(0-11,925), 12%(11,925-48,475), 22%(48,475-103,350),
            24%(103,350-197,300), 32%(197,300-250,525), 35%(250,525-626,350), 37%(626,350+)

    2026 Tax Brackets (if TCJA sunsets — projected):
    Single: 10%(0-~11,925), 15%(~11,925-~48,000), 25%(~48,000-~100,000),
            28%(~100,000-~190,000), 33%(~190,000-~415,000), 35%(~415,000-~466,000), 39.6%(466,000+)
    """
    # Taxable income from non-conversion sources
    taxable_income_base = max(0, ordinary_income_non_conversion - standard_deduction)

    # Room remaining to fill the target bracket
    room_in_bracket = max(0, target_bracket_top - taxable_income_base)

    # Optimal conversion = fill to top of bracket without going over
    optimal_conversion = room_in_bracket

    return {
        "ordinary_taxable_income_pre_conversion": round(taxable_income_base, 0),
        "target_bracket_ceiling": target_bracket_top,
        "room_available_in_bracket": round(room_in_bracket, 0),
        "recommended_conversion_amount": round(optimal_conversion, 0),
        "note": "Verify ACA subsidy cliff and IRMAA lookback before converting near bracket top",
    }

# Single early retiree, $20k ordinary income, $14,600 standard deduction
# Target: fill 22% bracket (top at $103,350 for 2026 if TCJA extended)
result = optimal_conversion_amount(20000, 15000, 103350, "single")
for k, v in result.items():
    print(f"{k}: {v}")
# Room in 22% bracket: $103,350 - ($20,000 - $15,000) = $98,350
# → Convert up to $98,350 at 22% rate
```

### Multi-Year Bracket Stacking Strategy

```python
def multi_year_conversion_plan(
    traditional_ira_balance: float,
    roth_ira_balance: float,
    annual_ordinary_income: float,
    standard_deduction: float,
    target_bracket_top: float,
    years_to_rmd: int,            # Years until RMDs begin
    annual_return: float = 0.07,
) -> dict:
    """
    Model total Traditional IRA balance and estimated RMD at target age,
    with and without systematic conversions.
    """
    # Without conversions: balance grows, RMDs begin
    balance_no_conversion = traditional_ira_balance * ((1 + annual_return) ** years_to_rmd)
    # Rough RMD at start (using IRS Uniform Lifetime Table factor ~27 for age 73)
    rmd_age_73_no_conversion = balance_no_conversion / 27.0

    # With conversions: annual conversion reduces Traditional IRA
    balance_with_conversion = traditional_ira_balance
    roth_balance = roth_ira_balance
    total_tax_paid = 0
    room = max(0, target_bracket_top - max(0, annual_ordinary_income - standard_deduction))

    for year in range(years_to_rmd):
        conversion = min(room, balance_with_conversion)
        marginal_rate = 0.22  # Simplified — use optimal_conversion_amount for real planning
        total_tax_paid += conversion * marginal_rate
        balance_with_conversion = (balance_with_conversion - conversion) * (1 + annual_return)
        roth_balance = (roth_balance + conversion) * (1 + annual_return)

    rmd_age_73_with_conversion = balance_with_conversion / 27.0

    return {
        "traditional_balance_no_conversion_at_rmd_age": round(balance_no_conversion, 0),
        "estimated_rmd_no_conversion": round(rmd_age_73_no_conversion, 0),
        "traditional_balance_with_conversion_at_rmd_age": round(balance_with_conversion, 0),
        "estimated_rmd_with_conversion": round(rmd_age_73_with_conversion, 0),
        "roth_balance_accumulated": round(roth_balance, 0),
        "total_tax_paid_on_conversions": round(total_tax_paid, 0),
        "rmd_reduction": round(rmd_age_73_no_conversion - rmd_age_73_with_conversion, 0),
    }
```

---

## The 5-Year Rules (There Are Two)

**Rule 1: Roth IRA Earnings Withdrawal**
- Roth IRA **earnings** (not contributions) are tax-and-penalty-free only after:
  - Account is at least 5 years old (from first contribution), AND
  - You are age 59½ or older (or disabled, first home purchase, death)
- The 5-year clock starts January 1 of the year of your **first ever** Roth IRA contribution

**Rule 2: Roth Conversion Principal Withdrawal**
- Each **conversion** has its own 5-year clock
- Conversion principal (not earnings) can be withdrawn after 5 years from conversion date without penalty
- **Tax treatment**: conversion principal already taxed — no income tax on withdrawal
- **Penalty**: 10% early withdrawal penalty applies if withdrawn before 5 years AND before age 59½

```python
def roth_withdrawal_analysis(
    age: int,
    withdrawal_source: str,  # "contribution", "conversion", "earnings"
    conversion_year: int = None,  # Year of conversion (if withdrawal_source == "conversion")
    first_roth_year: int = None,  # Year of first-ever Roth contribution
    current_year: int = 2026,
) -> dict:
    """
    Determine tax and penalty status of a Roth IRA withdrawal.
    """
    results = {"withdrawal_source": withdrawal_source, "age": age}

    if withdrawal_source == "contribution":
        results["income_tax"] = False
        results["10pct_penalty"] = False
        results["note"] = "Roth contributions always withdrawn tax-and-penalty-free"

    elif withdrawal_source == "conversion":
        if conversion_year is None:
            raise ValueError("Must provide conversion_year for conversion withdrawals")
        years_since_conversion = current_year - conversion_year
        five_year_met = years_since_conversion >= 5
        results["income_tax"] = False  # Already paid on conversion
        results["10pct_penalty"] = not (five_year_met or age >= 59.5)
        results["years_since_conversion"] = years_since_conversion
        results["five_year_rule_met"] = five_year_met

    elif withdrawal_source == "earnings":
        if first_roth_year is None:
            raise ValueError("Must provide first_roth_year for earnings withdrawal analysis")
        account_age = current_year - first_roth_year
        five_year_met = account_age >= 5
        qualified = five_year_met and age >= 59.5
        results["income_tax"] = not qualified
        results["10pct_penalty"] = not qualified
        results["account_age_years"] = account_age
        results["qualified_distribution"] = qualified

    return results

# Conversion made in 2021, withdrawing in 2026 at age 52
print(roth_withdrawal_analysis(52, "conversion", conversion_year=2021))
# years_since_conversion: 5 → five_year_rule_met: True → No penalty
```

---

## ACA Subsidy Cliff Interaction

For early retirees using ACA marketplace insurance, Roth conversions **increase MAGI** and can reduce or eliminate premium tax credits.

### 2026 ACA Subsidy Cliff

The "cliff" (where subsidies abruptly end) was temporarily eliminated through 2025 and made permanent by the Inflation Reduction Act — subsidies now phase out gradually rather than cutting off at 400% FPL.

```python
def aca_subsidy_impact(
    household_size: int,
    magi_pre_conversion: float,
    conversion_amount: float,
    silver_plan_benchmark_premium: float,  # Local second-lowest-cost silver plan
    fpl_2026: dict = None,
) -> dict:
    """
    Estimate ACA premium tax credit reduction from a Roth conversion.
    Based on post-IRA rules: cap at 8.5% of income for all income levels.

    2026 FPL (approximate, continental US):
    $15,650 for 1 person + $5,590 per additional
    """
    if fpl_2026 is None:
        base_fpl = 15650
        per_additional = 5590
        fpl = base_fpl + max(0, household_size - 1) * per_additional
    else:
        fpl = fpl_2026[household_size]

    magi_post_conversion = magi_pre_conversion + conversion_amount

    # Max contribution (cap): 8.5% of MAGI (post-IRA permanent rule)
    max_contribution_pre = min(silver_plan_benchmark_premium, magi_pre_conversion * 0.085)
    max_contribution_post = min(silver_plan_benchmark_premium, magi_post_conversion * 0.085)

    subsidy_pre = max(0, silver_plan_benchmark_premium - max_contribution_pre)
    subsidy_post = max(0, silver_plan_benchmark_premium - max_contribution_post)

    subsidy_loss = subsidy_pre - subsidy_post
    effective_marginal_rate_on_conversion = subsidy_loss / conversion_amount if conversion_amount > 0 else 0

    return {
        "magi_pre_conversion": round(magi_pre_conversion, 0),
        "magi_post_conversion": round(magi_post_conversion, 0),
        "annual_subsidy_pre_conversion": round(subsidy_pre * 12, 0),
        "annual_subsidy_post_conversion": round(subsidy_post * 12, 0),
        "annual_subsidy_lost": round(subsidy_loss * 12, 0),
        "effective_marginal_rate_on_conversion": f"{effective_marginal_rate_on_conversion:.1%}",
        "note": "Verify current benchmark premium at healthcare.gov. Subsidy rules may change.",
    }
```

---

## IRMAA Medicare Surcharge Interaction

If you (or your spouse) will be on Medicare, Roth conversions today affect **IRMAA surcharges 2 years later** — because Medicare uses a 2-year lookback for income-related premium adjustments.

### 2026 IRMAA Thresholds (Single / MFJ)

| MAGI (Single) | MAGI (MFJ) | Part B Monthly Premium | Part D Surcharge |
|--------------|------------|----------------------|-----------------|
| ≤ $106,000 | ≤ $212,000 | $185.00 (base) | $0 |
| $106,001–$133,000 | $212,001–$266,000 | $259.00 | $13.70 |
| $133,001–$167,000 | $266,001–$334,000 | $370.00 | $35.30 |
| $167,001–$200,000 | $334,001–$400,000 | $480.90 | $57.00 |
| $200,001–$500,000 | $400,001–$750,000 | $591.90 | $78.60 |
| > $500,000 | > $750,000 | $628.90 | $85.80 |

_Source: CMS.gov 2026 Medicare Part B premium announcement. Verify current year._

```python
def irmaa_surcharge(magi: float, filing_status: str = "single") -> dict:
    """
    Calculate annual IRMAA surcharge based on MAGI.
    Remember: 2026 conversion affects 2028 Medicare premiums.
    """
    thresholds = {
        "single": [
            (106000, 0, 0),
            (133000, 74.0, 13.70),
            (167000, 185.0, 35.30),
            (200000, 295.90, 57.00),
            (500000, 406.90, 78.60),
            (float('inf'), 443.90, 85.80),
        ],
        "mfj": [
            (212000, 0, 0),
            (266000, 74.0, 13.70),
            (334000, 185.0, 35.30),
            (400000, 295.90, 57.00),
            (750000, 406.90, 78.60),
            (float('inf'), 443.90, 85.80),
        ],
    }

    for (threshold, partb_surcharge, partd_surcharge) in thresholds[filing_status]:
        if magi <= threshold:
            annual_surcharge = (partb_surcharge + partd_surcharge) * 12
            return {
                "magi": magi,
                "annual_partb_surcharge": round(partb_surcharge * 12, 2),
                "annual_partd_surcharge": round(partd_surcharge * 12, 2),
                "total_annual_irmaa_surcharge": round(annual_surcharge, 2),
                "note": "2026 conversion affects 2028 Medicare premiums (2-year lookback)",
            }
```

---

## Social Security Taxation Interaction

Roth conversions increase your "combined income" (AGI + ½ SS benefits), potentially making more of your Social Security benefits taxable. See the [awesome-social-security-claiming](https://github.com/search?q=awesome-social-security-claiming) companion repository for the full SS taxation formula.

**Key thresholds** (not inflation-adjusted):
- Combined income > $25,000 (single) or $32,000 (MFJ) → up to 50% of SS taxable
- Combined income > $34,000 (single) or $44,000 (MFJ) → up to 85% of SS taxable

**Implication**: For retirees already receiving SS, each dollar of Roth conversion that pushes combined income above these thresholds creates an **effective marginal rate higher than the stated bracket**.

---

## Backdoor Roth IRA

For high earners above the Roth IRA contribution income limit ($165,000 single / $246,000 MFJ in 2026), the Backdoor Roth is the standard workaround:

1. Make a non-deductible contribution to a Traditional IRA ($7,000 / $8,000 age 50+)
2. Convert the Traditional IRA to Roth (no income limit on conversions)
3. File Form 8606 to document the non-deductible basis

**Pro-Rata Rule Warning**: If you have other Traditional, SEP, or SIMPLE IRA balances, the conversion is partially taxable based on the ratio of pre-tax to after-tax funds across **all** traditional IRAs.

```python
def backdoor_roth_pro_rata(
    nondeductible_contribution: float,  # New after-tax contribution
    existing_pretax_ira_balance: float, # ALL traditional/SEP/SIMPLE IRA pre-tax funds
    conversion_amount: float,
) -> dict:
    """
    Calculate taxable portion of Backdoor Roth conversion under pro-rata rule.
    """
    total_ira_value = existing_pretax_ira_balance + nondeductible_contribution
    basis_ratio = nondeductible_contribution / total_ira_value
    tax_free_portion = conversion_amount * basis_ratio
    taxable_portion = conversion_amount * (1 - basis_ratio)

    return {
        "conversion_amount": conversion_amount,
        "tax_free_portion": round(tax_free_portion, 2),
        "taxable_portion": round(taxable_portion, 2),
        "basis_ratio": f"{basis_ratio:.2%}",
        "recommendation": "Consider rolling pre-tax IRA into 401k (if plan accepts) to eliminate pro-rata issue",
    }

# $7,000 non-deductible contribution, $200,000 existing pre-tax IRA
result = backdoor_roth_pro_rata(7000, 200000, 7000)
for k, v in result.items():
    print(f"{k}: {v}")
# 96.6% taxable — Backdoor mostly defeats its purpose with large pre-tax balance
```

---

## Mega Backdoor Roth

Available in some 401(k) plans that allow **after-tax contributions** + **in-service withdrawals** or **in-plan Roth conversions**:

- 2026 401(k) total contribution limit: $70,000 (employee + employer + after-tax)
- Employee elective deferral: $23,500 ($31,000 age 50+)
- Remaining room: $70,000 − $23,500 − employer match = potential after-tax contributions

After-tax contributions can be converted to Roth via:
- **In-plan Roth rollover** (plan must allow)
- **In-service distribution** → rollover to Roth IRA (plan must allow in-service distributions)

Check your plan's Summary Plan Description (SPD) for availability.

---

## TCJA 2026: Conversion Window Math

If TCJA sunsets and rates rise in 2026, the question is: **what's the net present value of converting at 22% today vs. paying RMDs at 25%+ later?**

```python
def tcja_conversion_window_npv(
    conversion_amount: float,
    current_rate: float,          # Rate you'd pay converting now (e.g., 0.22)
    future_rmd_rate: float,       # Rate you'd pay on future RMDs (e.g., 0.25)
    years_to_rmd: int,
    investment_return: float = 0.07,
) -> dict:
    """
    Calculate NPV advantage of converting now vs. deferring to RMDs.
    Assumes tax saved invested in Roth grows tax-free.
    """
    # Tax cost of converting now
    tax_now = conversion_amount * current_rate

    # After-tax conversion amount grows tax-free in Roth
    roth_value_at_rmd = (conversion_amount - tax_now) * ((1 + investment_return) ** years_to_rmd)

    # Without conversion: Traditional IRA grows, then taxed at future rate on RMDs
    # (simplified: entire balance taken as RMDs over one year — real analysis would model distribution)
    traditional_value_at_rmd = conversion_amount * ((1 + investment_return) ** years_to_rmd)
    after_tax_traditional = traditional_value_at_rmd * (1 - future_rmd_rate)

    rate_arbitrage_benefit = after_tax_traditional - roth_value_at_rmd  # Usually negative (Roth better)

    return {
        "conversion_amount": conversion_amount,
        "tax_paid_now": round(tax_now, 0),
        "roth_value_at_rmd_age": round(roth_value_at_rmd, 0),
        "traditional_aftertax_value_at_rmd_age": round(after_tax_traditional, 0),
        "roth_advantage": round(roth_value_at_rmd - after_tax_traditional, 0),
        "note": "Positive Roth advantage means converting now is beneficial. Does not include state taxes.",
    }

# $50,000 conversion, 22% now vs. 25% later, 15 years to RMD
result = tcja_conversion_window_npv(50000, 0.22, 0.25, 15, 0.07)
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## Open-Source Tools & Calculators

- [Open Social Security — SS + Roth Integration](https://opensocialsecurity.com/) — Coordinates SS claiming with Roth conversion strategy
- [i-ORP (Optimal Retirement Planner)](http://www.i-orp.com/) — Simultaneous optimization of Roth conversions, SS, and spending
- [Pralana Gold](https://www.pralanaretirementcalculator.com/) — Comprehensive retirement planner with detailed Roth conversion module
- [New Retirement Planner](https://www.newretirement.com/) — Visual bracket-by-bracket Roth conversion modeling
- [Portfolio Visualizer — Tax-Efficient Withdrawal](https://www.portfoliovisualizer.com/) — Monte Carlo analysis incorporating Roth conversion sequencing
- [Mad Fientist Financial Independence Lab](https://www.madfientist.com/financial-independence-spreadsheet/) — Open spreadsheet for Roth ladder planning

---

## Academic Research & Further Reading

- **Kitces, Michael** — ["The Mathematics of Roth Conversions"](https://www.kitces.com/) — Detailed analysis of when conversions add value under different rate scenarios (Nerd's Eye View blog)
- **Pfau, Wade** — ["Roth Conversion Strategies for Retirees"](https://retirementresearcher.com/) — Integrates Roth conversions with retirement income floor planning
- **Spiegelman, Rande (Schwab)** — ["Roth IRA Conversions"](https://www.schwab.com/) — Practical overview of when conversions make mathematical sense
- **Piper, Mike** — ["Can I Retire?" and "Taxes Made Simple"](https://obliviousinvestor.com/) — Clear mathematical treatment of Roth vs Traditional tradeoffs
- **Journal of Financial Planning** — Various papers on sequence-of-returns risk and Roth conversion timing

---

## Related Resources

For after-tax income calculations to model your effective marginal rate (including state taxes), [TaxLogic.cc](https://taxlogic.cc) provides free salary and income calculators for all 50 US states — useful for calibrating your Roth conversion bracket target.

For the FIRE community's original Roth Conversion Ladder context, see the companion [awesome-fire-retirement-tools](https://github.com/search?q=awesome-fire-retirement-tools) repository.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Given the TCJA uncertainty, PRs with updated rate tables and conversion analysis reflecting current law are especially valuable.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
