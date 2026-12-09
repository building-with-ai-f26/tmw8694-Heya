# Sponsor Memo: Heya

**Building with AI, Fall 2026 · December 9, 2026**
Live app: https://heya-wrapped.onrender.com · Product page: https://building-with-ai-f26.github.io/tmw8694-Heya/

## Recommendation: maintain, then decide

Keep Heya running at its current $0 a month, and hold off on investing more for now. The software works: Heya Wrapped is live, and the iPhone app finds friends nearby on two phones. But Heya is a bracelet, and nobody has worn one yet. Next I'll build one pair and test it with a group of adults and a group of kids, because only that test can show whether people tap when they meet. Usage points the same way: only 2 of 11 people who started a Wrapped finished it, but in replays people liked watching the app glow before a tap. The glow is the part worth building.

## Usage

- **PostHog:** 48 unique sessions since the live launch on November 22.
- **Workflow:** 11 Wrapped starts and 2 completions, where all five cards were viewed.
- **Replays:** the Wrapped didn't hold attention; people liked seeing the app glow before tapping.
- **Outside check:** a tester outside class ran the full workflow without help. Their feedback is on the product page.

## Costs

- **Build:** Claude Code (Opus 5.5) on a $20/month subscription, with no per-token billing.
- **Runtime (API):** $0.05 on OpenRouter in total. Each AI run costs about $0.0003. Most of the total went to testing, so per completed Wrapped by a real user it's about **$0.025**. A $2 monthly cap, with auto top-up off, limits the spending.
- **Hosting:** $0 a month on Render's free plan, GitHub Pages and PostHog's free tier. Removing Render's cold start would cost $7 a month.
- **Hardware:** $160 for parts for 2 bracelets, about $80 each.
- **Hours:** about 16. Roughly 10 were in Claude Code sessions (Nov 5–23, Dec 6–8), and about 6 were on my own: the design prototype, two-phone testing, setup, the rollback drill and the video. Hardware time isn't counted.

## Failures

- **Time management (the biggest one).** A group project in another class also needed me to build and code, so Heya had no build sessions from Nov 24 to Dec 5. I recovered by cutting each build to its simplest version and finishing Builds 4 and 5 in two days.
- **Late hardware.** One part took 4 weeks to arrive, too late to build a bracelet for Demo Day. I demoed with the iPhone app standing in for the bracelet on two phones.
- **Crashes on messy data.** The Build 4 eval scored 10 test inputs against a rubric and found that three ordinary cases crashed the server: no taps yet, a mood typo and an impossible date. Now the server cleans the data and checks every AI recap. If a recap fails the check, the server retries once and then falls back to a plain recap. The score went from 19/40 to 40/40.
- **Deploy and device issues.** Render couldn't reach the server until it listened on more than localhost, and the free iPhone signing profile expired and needed a reinstall. A rollback drill took 11.1 seconds.

## Next steps

**Risks**
- **Operational:** I'm the only maintainer. The free server sleeps, so the first load takes about a minute. The iPhone app expires every 7 days on a free developer account.
- **Security:** a faked `X-Forwarded-For` header resets the per-visitor rate limit. Real bracelets would collect kids' locations, so they'd need parental consent, a locked-down database and a privacy review first.
- **Cost:** the AI costs almost nothing. The real costs are parts and, if parents can track location, monthly GPS and cellular data.

**30-day plan**
1. **Weeks 1–2:** assemble the pair, then get the two bracelets to glow for each other and record a tap.
2. **Week 3:** a group of adults wears them for a week. Do they tap when they meet, and do they keep wearing them?
3. **Week 4:** a group of kids tests them, with their parents present and consenting. Do they understand the glow without help?
4. **Day 30:** **invest** if both groups tap without being asked and want to keep wearing the bracelets. **Sunset** if the bracelets end up in a drawer.

**What I learned:** test the riskiest part first. For Heya, that's whether people will wear a bracelet and tap it. The AI recap was the easy part.
