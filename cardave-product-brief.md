# Card Avenue (cardave.app) — Product Concept Brief

**Tagline:** Start right and stay on the Card Avenue.  
**Core promise:** Avoid paying late fees on credit cards by linking them to a dedicated reserve checking or savings account.

## Problem
Credit card late fees typically run $30–$40 (first offense) and higher on repeats. A single late payment can also trigger penalty APRs and hurt credit scores once it reaches 30 days past due. Many people (especially those rebuilding after bankruptcy or with imperfect credit) lack a reliable buffer.

## Solution
A platform that:
1. Helps users open a new bank or credit union account (surfacing institutions with signup bonuses) or designate an existing one as their **reserve account**.
2. Links one or more credit cards to that reserve.
3. Encourages small monthly contributions + conversion of rewards/points into cash for the reserve.
4. When a minimum payment is at risk, pulls from the reserve to cover it — avoiding the late fee.
5. Partners with second-chance / credit-builder card issuers so users can open a bank account + get a partner card and link them immediately.
6. Provides backend tools for users, partner financial institutions, and Experian API integration for credit monitoring.

## Key User Segments
- People who occasionally struggle to make minimum payments.
- Post-bankruptcy / credit rebuilders (“second chance”).
- Users who want to systematically build a payment buffer using bank bonuses and rewards.

## Monetization Ideas
- Affiliate commissions on bank account openings and credit card referrals.
- Premium subscription (multi-card linking, advanced alerts, credit monitoring).
- Partner fees from banks/CUs and second-chance issuers for customer acquisition.
- Optional small facilitation fee only on successful reserve-funded payments (transparent).

## Tech / Backend Notes
- User auth + profiles.
- Bank linking (Plaid or similar) for reserve accounts and payment initiation.
- Credit card linking / liability monitoring (Plaid Liabilities or direct issuer partnerships).
- Partner directory of banks with current bonuses and second-chance card offers.
- Experian API integration for credit score/monitoring.
- Admin backend for financial institution partners to manage offers and track conversions.
- Secure handling of API keys (Experian, Plaid, Stripe, etc.).

## Partner Directory
A structured California-wide partner directory of banks and credit unions offering account-opening incentives is available in `cardave-partner-directory.md`. It covers:

- Statewide banks (Chase, SoFi, Wells Fargo, Bank of America, Capital One, BMO) with current bonus ranges.
- Regional credit unions by area (Sacramento/Central Valley, Bay Area, Southern California).
- Open-membership / association paths that work statewide.
- Spanish-language support levels for the Spanish toggle.
- How each type fits a Card Avenue reserve account.

This directory feeds the landing page partner section and the backend partner portal. Offers must be verified and refreshed regularly.

## Branding Assets
- Logo: cardave-logo.jpg
- Hero image: cardave-hero.jpg
- Landing page: cardave-landing.html
- Partner directory: cardave-partner-directory.md

## Next Steps
- Secure domain cardave.app (or preferred variant).
- Validate partner interest with banks, credit unions, and second-chance issuers (Capital One, Chime, OpenSky, etc.).
- Build MVP on Replit/Manus/Hostinger stack consistent with other projects.
- Compliance review (UDAP, credit advertising rules, bank partnership requirements).

*Concept outlined December 2026.*
