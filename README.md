# Bidding Buddy Skills

**Independent planning aid for pilots and flight attendants. No airline affiliation, sponsorship or endorsement.**

Learn how to build all seven layers of a fictional PBS bid, compare complete schedules, weigh reserve against a regular line and review a disappointing outcome. The full seven-layer lesson is included free. Use only personal priorities and invented examples.

**Planning only.** No airline sign-in, computer control, work documents or access to scheduling systems. This skill does not fill out, change or submit bids. You keep the actual bid private and handle every action yourself.

## Install and start in Codex

Copy the whole block into a new Codex chat.

```text
Use $skill-installer to install https://github.com/wyattmohr2002/bidding-buddy-skills/tree/main/skills/bidding-buddy
Read the installed SKILL.md and start Bidding Buddy with me now.
Ask my crew role, example period and top priority. Use personal goals
and fictional examples only. Do not access any airline system.
```

**Upgrading from an earlier release?** Ask Codex to replace only the installed `bidding-buddy` skill with the current folder linked above. Keep a backup of any edits outside the active skills directory. Version 3.1 adds the complete seven-layer walkthrough and keeps the planning-only limits. Older copies do not update automatically.

**Manual installation** — [Download the current skill ZIP](https://github.com/wyattmohr2002/bidding-buddy-skills/releases/latest/download/bidding-buddy.zip). Extract it. Place the entire `bidding-buddy` folder inside `~/.agents/skills/` in your home directory. Check that `~/.agents/skills/bidding-buddy/SKILL.md` exists alongside the supporting folders. Restart Codex if the skill does not appear. See [Codex skill locations](https://developers.openai.com/codex/skills/) for details.

## Run it

After installation, start any new chat with this line.

```text
$bidding-buddy Help me plan my next schedule using only my goals.
```

Start with a role, an example period and a priority. You can skip any question. No employer name or exact seniority is needed.

- **Pilots** can explore a fictional seat or fleet, commuting, recovery days and trip lengths.
- **Flight attendants** can explore fictional cabin positions, languages, lead duties and reserve windows.
- **Both** can compare complete lines, trip preferences, points and reserve. If you are unsure how your group bids, start with a priority list and a private checklist.

### Learn the seven layers

Copy this into a chat after installation.

```text
$bidding-buddy Walk me through all seven PBS layers with your fictional month.
I want the second weekend at home. Show which trips each layer adds, when a
schedule first works, and what I can try if my favorite disappears.
```

The [complete seven-layer guide](skills/bidding-buddy/references/seven-layers.md) works even without installing anything. A layer expresses priority. You choose the tradeoffs. Here is one possible order.

| Layer | Change in this example | New trips | Complete schedules |
| --- | --- | ---: | ---: |
| 1 | Favorite dated trips | 2 | 0 |
| 2 | More destinations | 1 | 0 |
| 3 | An earlier report | 1 | 0 |
| 4 | A later release | 1 | 0 |
| 5 | A wider preferred credit range | 0 | 2 |
| 6 | Another trip length | 1 | 5 |
| 7 | Give up the first weekend only if acceptable | 1 | 10 |

At layer 5 the same five trips suddenly offer two workable schedules because the preferred total changes. Ask what happens if you keep the credit target and allow shorter trips first. The guide also covers reserve, independent groups, repeated trips, commutes that cross midnight and keeping firm dates intact. Actual systems vary. Check local rules privately.

### Try a fictional example

```text
$bidding-buddy I’m a flight attendant ranking two fictional lines.
I want Saturday free. Line A ends Saturday at 00:20 and gives 8 hours
of credit. Line B ends Friday at 18:00 and gives 5. Which ranks first?
```

Line B protects the entire Saturday. Line A gives three more hours of credit but occupies the first 20 minutes of Saturday.

```text
$bidding-buddy I’m a pilot. Use your fictional commuter example.
Keep the full weekend off and compare a 10 AM report with 9 AM.
```

The [worked example](skills/bidding-buddy/references/build-a-bid.md#worked-example) adds one possible departure. It does not establish that a commute will work or a trip will be awarded.

## Other ways to use it

| Guide | Example question |
| --- | --- |
| [Seven layers](skills/bidding-buddy/references/seven-layers.md) | “What if I protect all three weekends and lose trip D?” |
| [Troubleshoot a plan](skills/bidding-buddy/references/bid-clinic.md) | “How could 40 search results add no useful choices? Do overnight trips really protect my weekends?” |
| [Build a plan](skills/bidding-buddy/references/build-a-bid.md) | “In a fictional system with 100 points in tens, how could I balance my top three priorities?” |
| [Private checklist](skills/bidding-buddy/references/checklist.md) | “What should I double-check myself before the deadline?” |
| [Review an outcome](skills/bidding-buddy/references/review-an-award.md) | “I wanted full weekends but got individual days off. What could I consider next time?” |
| [Compare alternatives](skills/bidding-buddy/references/open-time.md) | “Show how to compare one fictional four-day trip with two shorter ones.” |

## Privacy and limits

Keep company material, screenshots, account details, personal records and real bids out of the conversation and public issues. Use invented labels and times for exercises. Your AI service processes the conversation under its own policies. The package contains written instructions and fictional examples. It includes no scripts, tracking, data collection service or airline integration.

The skill is free. Your AI service may have separate costs. Rules and eligibility differ by airline, crew group and period. Check your official guidance, deadlines and results privately. Examples are for planning and cannot establish legality or guarantee an award.

[Read the skill instructions](skills/bidding-buddy/SKILL.md) · [Browse all four guides](skills/bidding-buddy/references)
