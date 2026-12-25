# Deterministic-First AI Products: Notes from Two Small Systems

**Author:** Muhammad Chaidir Hasibuan, M.Cs.  
**Background:** M.Cs. (Internetworking Technology), Universiti Teknikal Malaysia Melaka — thesis: a network Intrusion Detection System built on Snort (rule-based) · 12+ years at Bank Rakyat Indonesia (Aug 2013 – Mar 2026) across EDC/e-channel, retail payments (MyQR, then marketing and adoption of the BRImo mobile banking app), change management, culture transformation and branch leadership.  
**Current:** Founder, [Serendipity AI Ventures](https://serendipity.orderhero.id) (Indonesia)  
**Interests:** payment fraud detection (latency and leakage-free evaluation) · rule-first, explainable AI in high-stakes decisions · mobile banking adoption and sustained use · organisational culture and decision rights in digital transformation

> **Honest scope:** I am a domain expert and product designer, not a software engineer. I design the rules, states and edge cases; the code was written with AI coding tools (Claude, Replit) and tested by me. I am currently learning Python and strengthening my research foundations.

## 1. Why this repository exists

I spent more than 12 years inside a bank, where a wrong number is never "close enough". When I started building small AI products, I ran into a familiar problem: language models write fluently, but they are not reliable with numbers, rules and time.

Two problems kept showing up:
1. **Made-up numbers.** Asked to price a service or estimate workload, a language model will confidently produce figures that break basic financial or capacity rules.
2. **Noise in daily habit apps.** An app that sends free-form generated text every day quickly becomes noise, and people stop opening it.

My working answer is simple: *let fixed rules in code own every number, rule and state change; let the language model (if used at all) only explain inside those boundaries.*

This repository documents that approach in two real products. Private data, credentials and the full frontend code are left out; what remains is the design and two small reference functions.

## 2. Two systems, one principle

| | **Racik Jasa** | **Subuh Kamu** |
| ----- | ----- | ----- |
| **What it does** | Turns a recently resigned employee's experience into priced freelance service packages | 30-day companion app that helps Muslims stop missing the dawn (Subuh) prayer |
| **Type of interaction** | One-time result | 30-day daily habit loop |
| **Problem addressed** | Made-up prices and workloads | Habit drop-off, overload, missed reminders |
| **Rule layer (code)** | Price floor, regional minimum-wage anchor and weekly hour-capacity formulas (JavaScript) | Prayer times (Fajr at −20° sun angle + 2 min *ihtiyath*, following the Indonesian Ministry of Religious Affairs convention), time-window locks, honesty prompts, 30-lantern progress with reset rules |
| **Language-model layer** | A model (via OpenRouter) writes package names and descriptions only | **None.** Reminders through a Telegram bot (@SubuhKamuBot) are pre-written and triggered by rules |
| **Backend** | Supabase (PostgreSQL), passwordless login, Edge Function proxy with usage limits | Local-first state + Supabase sync, Telegram login, scheduled reminder function |
| **Status** | Pilot in Nov 2026, then **discontinued** (see §5) | **Live** since 25 Nov 2026 with paying users |

## 3. Pattern A — Rules first, words second (Racik Jasa)

The model is never asked to calculate. Every number is computed before the prompt is built and passed in as a fixed fact:

1. **Collect inputs:** previous monthly income, regional minimum wage for the user's city, and available hours per week.
2. **Compute the limits in code** ([src/deterministic_guardrails.js](src/deterministic_guardrails.js)):
   - monthly floor = max(previous income, regional minimum wage)
   - billable hours = weekly hours × 4 × 75% utilisation cap
   - hourly floor = monthly floor ÷ billable hours
   - package rate = hourly floor × 4 × complexity multiplier
   - maximum deliverables per month from billable hours
3. **Let the model write inside the box:** it receives these numbers as fixed facts and only writes package names, descriptions and positioning.

Result: the model never decides a number; it can only describe one.

## 4. Pattern B — A rule-based state machine for a daily habit (Subuh Kamu)

The habit loop is a finite state machine (a fixed set of states and rules for moving between them). No AI model decides progress.

- **Progress unit:** one "lantern" per day the user marks Subuh as prayed. 30 lanterns = journey complete.
- **Four stages:** difficulty steps up every 7 lanterns (stage 1 → 4).
- **Time windows and honesty checks:**
  - Three dzikir windows run back-to-back with no gap: **morning** (1 hour before Fajr until Ashar), **evening** (Ashar until Maghrib) and **before sleep** (Maghrib until 1 hour before Fajr). Each only counts inside its own window.
  - **Night preparation** closes 1 hour before Fajr, and the **lantern** cannot be lit before Fajr begins.
  - Marking Subuh after **07:00** triggers a short clarification (prayed but forgot to mark, or woke up late), so recorded progress stays honest.
- **Forgiving reset:** 3 misses in a row (or more than 8 in total) restarts the journey — strict enough to matter, forgiving enough to survive a bad day.
- **Pause for religious exemption:** a declared menstruation/postpartum rest period freezes progress and does not count as a miss.
- **Reminders only when needed:** a night reminder, and a morning message only if the lantern is not lit yet. If it is lit, the app stays quiet.
- **Partner accountability:** a two-person package lets partners see and "wake" each other.

*Notes from production*
- Keeping progress in sync across Android Chrome, Samsung Internet, iPhone home-screen apps and the Telegram in-app browser meant replacing link-based login with a one-time email code and Telegram login, because each one keeps separate storage.
- The full 30-lantern journey was tested with time-shifted simulations (7 scenarios) before launch.

## 5. What I learned (including what failed)

- **Racik Jasa worked technically but not commercially.** The rules held; the market did not (paid ads cost far more than the pilot earned). I stopped it instead of spending more.
- **Rules first is cheaper and calmer.** Fewer and smaller model calls, and every number a user sees can be traced back to a formula.
- **Most bugs were not AI bugs.** They were time, state and platform bugs — exactly the parts that must stay rule-based.
- **Fast iteration still needs human judgement.** Subuh Kamu went through 15 versions in 10 days. AI tools helped write the code, but deciding what users actually need stayed my job.

## 6. Questions I want to study next

These come from my master's thesis on intrusion detection, my years working on mobile banking adoption and culture programmes at BRI, and the two small systems above.

1. **From activation to habit.** Banks often reward the first login or first transaction. Why do many incentive-activated mobile banking users stay dormant, and how should a bank reward sustained use instead of one-time activation?
2. **Who decides when a system says no.** Even when a fraud model is fast, a bank may still act after the money has moved. Which organisational factors (fear of holding honest customers, cost, unclear accountability) decide where detection sits, and how can design make that trade-off explicit?
3. **Fast enough, and fairly tested.** Which techniques reduce latency in payment fraud detection, and does detection performance hold up when the evaluation is free of data leakage?
4. **Trusting self-reports.** How can a habit system check or nudge what users report about themselves without punishing honest users? (Subuh Kamu is my test case.)

I hope to explore these in doctoral research, starting with public data, a design-science artefact and interviews with practitioners.

**Research in progress:** a joint systematic literature review on techniques to reduce latency in payment fraud detection, with Dr. Mohd Faizal Abdollah, Universiti Teknikal Malaysia Melaka (UTeM). Currently at the screening stage.

## Repository contents

- `src/deterministic_guardrails.js` — two small reference functions: pricing limits (Pattern A) and the habit state machine (Pattern B)
- `README.md` — this document

## Contact

- LinkedIn: [linkedin.com/in/chaidir-hasibuan](https://www.linkedin.com/in/chaidir-hasibuan)
- Email: [kirimkechaidir@gmail.com](mailto:kirimkechaidir@gmail.com)
- Products: [serendipity.orderhero.id](https://serendipity.orderhero.id)
