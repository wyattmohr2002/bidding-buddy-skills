# Bidding Buddy Skills

**Free schedule planning for airline pilots and flight attendants.** Tell your AI assistant what matters most. It can help you rank complete schedules, build trip preferences, compare reserve choices, allocate points and understand an award. Start with your own priorities or fictional examples. No work files, account access or sign-in required.

Bidding Buddy is an independent set of written instructions. It adapts to the bidding method you describe. It has no connection to an airline system of its own. Your AI service may have separate costs and data policies.

## Install and start in Codex

Copy the whole block into a new Codex chat.

```text
Use $skill-installer to install https://github.com/wyattmohr2002/bidding-buddy-skills/tree/main/skills/bidding-buddy
Read the installed SKILL.md and start Bidding Buddy with me now.
Ask my crew role, bid period and top priority, then how my group bids.
Keep it text-only. Use no files or computer access for setup.
```

**Already have an earlier version?** Ask Codex to update only the `bidding-buddy` skill from the folder linked above. Have it keep a backup of any personal edits outside the active skills folder. Use one installed copy. If the skill does not appear, restart Codex and open a fresh chat.

**Manual install** — [Download the skill ZIP](https://github.com/wyattmohr2002/bidding-buddy-skills/releases/latest/download/bidding-buddy.zip). Extract it and place the entire `bidding-buddy` folder inside `~/.agents/skills/` in your home directory. The file should be at `~/.agents/skills/bidding-buddy/SKILL.md` with the supporting folders next to it. See [Codex skill locations](https://developers.openai.com/codex/skills/) for details.

## Run it

In a new chat, paste this line. The skill asks a few questions at a time.

```text
$bidding-buddy Help me plan my next schedule. Start with my goals.
```

Choose your role, bid period and what you most want to protect. Your airline name is optional. If you know how your group bids, say whether you rank schedules, request trips, assign points, bid reserve or combine methods. If you are unsure, describe the choices in general terms.

- **Pilots** can account for seat, fleet, route qualifications, report times and commute buffers when relevant.
- **Flight attendants** can account for cabin positions, lead duties, languages, equipment eligibility and reserve windows when relevant.
- **Both** can compare days free, credit, nights away and recovery. Use approximate seniority only if useful and permitted. You can skip any question.

### Try it without work information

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

The [worked example](skills/bidding-buddy/references/build-a-bid.md#worked-example) adds one possible departure. An actual commute and eligibility still need checking.

## Other ways to use it

| Guide | Ask your assistant |
| --- | --- |
| [Build a bid](skills/bidding-buddy/references/build-a-bid.md) | “I have 100 points in increments of ten. Show two ways to balance my top three priorities.” |
| [Check a bid](skills/bidding-buddy/references/browser.md) | “Give me a checklist to verify my choices myself before the deadline.” |
| [Review an award](skills/bidding-buddy/references/review-an-award.md) | “I wanted full weekends but got individual days off. What can I check privately?” |
| [Compare open time](skills/bidding-buddy/references/open-time.md) | “Show me how to compare one four-day trip against two shorter ones without making a trade.” |

## Your information and your choices

**Keep internal airline material out of chat.** No company documents, passwords, crew lists or employee identifiers are needed. Never put work records in this repository or its issues. If unsure what you may share, stick with personal goals or fictional examples. Removing names alone does not establish permission.

This skill contains instructions and fictional examples. It has no collection endpoint or tracking code. It does not direct your information to the author. What you share with your AI provider is subject to that provider’s policies and your employer’s rules.

**Computer use is off by default.** You can do every planning exercise yourself. For optional assistance, the airline must permit the specific use, your AI client must support it, and you choose the scope. Viewing a page and making a live change need separate approvals. Changes can save immediately. You handle sign-in and final submission. You can stop at any time.

Check the current rules, deadline, saved choices and official result yourself. No outcome is guaranteed. Support for planning across airlines does not imply verified access or automated bidding at every airline.

[Read the skill instructions](skills/bidding-buddy/SKILL.md) · [Browse all four guides](skills/bidding-buddy/references)
