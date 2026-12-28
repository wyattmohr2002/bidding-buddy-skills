# Bidding Buddy Skills

Plan a SkyWest bid in plain English. Tell Bidding Buddy what you want to protect, compare actual trips, then check what the Preferential Bidding System (PBS) saved. This is one installable skill for pilots and flight attendants, with four practical guides.

## Install and start

**Copy this into a new Codex chat.** You can use the same chat for the first questions.

```text
Use $skill-installer to install https://github.com/wyattmohr2002/bidding-buddy-skills/tree/main/skills/bidding-buddy
Then read the installed SKILL.md and start Bidding Buddy setup with me now.
Ask for my bid month, role, base, aircraft or position and group seniority first.
Next, walk me through SkyWestOnline sign-in and which files to share privately.
Keep my bid read-only during setup.
```

If you already installed it, start a chat with `$bidding-buddy Help me set up this month’s bid.` If your client hasn’t picked up the skill yet, restart it and try again. Downloading files by itself won’t start a chat.

**Manual setup** — [Download just the skill](https://github.com/wyattmohr2002/bidding-buddy-skills/releases/latest/download/bidding-buddy.zip) and extract it. For a local Codex install, place the whole `bidding-buddy` folder in `~/.agents/skills/` so the file is `~/.agents/skills/bidding-buddy/SKILL.md`. Keep the references with it. See [OpenAI’s skill guide](https://developers.openai.com/codex/skills/) for other locations. You can also read the guides below without installing anything.

## What to have ready

- Your bid month, base, crew role, seat and fleet if applicable, and **your rank out of the people in that group**. If you only know your company-wide seniority or don’t know your group rank, you can look it up during setup. Leave out employee IDs.
- Your group’s **pairing PDF** for the month and **Bid Information**. If you have neither, ask for a walkthrough. Use your normal SkyWestOnline bookmark and sign in yourself in the browser.
- Any fixed duties, training, leave, prior-month trips that carry over, must-have dates and commute limits. To check an existing bid, have its monthly layers available.

**Keep work information private.** Only use material you are permitted to share. Type the relevant numbers or provide cropped, redacted pages in a private session. Keep passwords and verification codes in the airline’s browser window. Never upload work documents, screenshots, employee details or a bid to this repository or its issues.

## What you can ask

| Goal | Example to try |
| --- | --- |
| [Build a line or reserve bid](skills/bidding-buddy/references/build-a-bid.md) | “Build seven layers. Protect full weekends, then try commutable three-days and four-days. Ask before relaxing anything.” |
| [Compare tradeoffs](skills/bidding-buddy/references/build-a-bid.md#compare-a-commuter-plan) | “How many trips do I gain by reporting an hour earlier? Compare weekday stand-ups before locals. Show me any Saturday returns.” |
| [Find files and verify PBS](skills/bidding-buddy/references/pbs-browser.md) | “Walk me through each entry. Check the saved layers against our plan after I reopen the bid.” |
| [Understand an award](skills/bidding-buddy/references/review-an-award.md) | “Compare my final bid, award and Reasons Report. Why did I miss that weekend? What could I change next month?” |
| [Compare company Open Time](skills/bidding-buddy/references/open-time.md) | “Could two shorter trips replace my four-day? Compare days home, credit, rest and staffing without making a trade.” |

## Before working in PBS

Some edits **save immediately**, including changes that look like ordinary calendar clicks. Start with a read-only plan. If your assistant has browser access, it can check the current screen and enter specific changes after your approval. Otherwise it can guide you one step at a time. Any separate final submission stays with you. Open Time comparisons never send a request or trade a trip.

This is an independent guide, unaffiliated with SkyWest. Check current company instructions, deadlines and saved choices. A list of possible trips cannot guarantee a legal schedule or an award.

[Read the full skill instructions](skills/bidding-buddy/SKILL.md) · [Browse the four guides](skills/bidding-buddy/references)
