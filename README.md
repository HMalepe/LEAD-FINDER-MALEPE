# /solupair-lead-finder: find South African customers on social media

A Claude skill for [Solupair](https://solupair.co.za) (WhatsApp chatbots, websites and small-business systems). It scrolls **Facebook (groups first), X, TikTok, YouTube and Instagram** in your own browser for South Africans who publicly asked for what Solupair builds ("any recs for a web developer in Durban?", "I double book all the time") or who describe the problem it solves. For each person you get their problem, wish and objection **in their own words, with a link to the post**, and a short reply written from what they actually said.

**It never sends anything.** You get a list page (with "Open their post" and "Copy message" buttons) and a spreadsheet, and you send each reply yourself.

Adapted from [maverickmaltin/lead-finder](https://github.com/maverickmaltin/lead-finder) (MIT). See [What changed](#what-changed-from-the-original).

## Install

In Claude Code, paste:

```
Install the skill from https://github.com/HMalepe/LEAD-FINDER-MALEPE as ~/.claude/skills/solupair-lead-finder
```

Or by hand:

```bash
git clone https://github.com/HMalepe/LEAD-FINDER-MALEPE ~/.claude/skills/solupair-lead-finder
```

The folder must end up as `~/.claude/skills/solupair-lead-finder/SKILL.md`. Type `/reload-skills` (or open a new chat) so Claude sees it.

## Use it

```
/solupair-lead-finder
/solupair-lead-finder Pretoria salons
/solupair-lead-finder dentists, WhatsApp bookings only
```

With nothing after it, it searches all of South Africa across all offers. It takes a few minutes.

## What you need

- **Claude Code** with a browser Claude can drive: the [Claude in Chrome](https://support.claude.com/en/articles/12012173) extension (recommended, you're probably already logged in to Facebook, X and Instagram there) or the Claude desktop app's built-in browser. Facebook, X and Instagram search need you logged in; TikTok and YouTube work either way.
- **Python 3** to build the list page (without it, Claude writes a simple table).

## Good to know

- **Read only, public posts only.** No likes, follows, comments or messages, no private groups, no passwords.
- **Real quotes only.** Every quote is checked word for word against the person's post before the list is built.
- **Public reply first.** South African law (POPIA section 69) restricts unsolicited electronic marketing, and cold DMs to strangers also get accounts banned. The messages default to a short public reply under the person's own request. This is guidance, not legal advice.
- **Personal data.** The lead folder holds names and posts of real people. Delete it once you've worked the leads.
- **No prices in messages.** Claude is told never to state prices, timelines or results for Solupair.
- **Reddit isn't included:** it blocks Claude's tools.

## Files

- `SKILL.md`: what Claude follows.
- `references/solupair.md`: the offer, the buyer, South African search phrases and platforms. **Edit this to keep Solupair's facts current** (add confirmed offers at the bottom).
- `references/browsing.md`: how Claude searches and reads each platform.
- `references/messages.md`: how the messages are written.
- `scripts/build_list.py`: checks quotes and builds `lead-list.html` and `lead-list.csv`.

## What changed from the original

- Business profile is built in (`references/solupair.md`) instead of reading a website each run.
- South African phrase bank (English recommendation-style, Afrikaans, a little isiZulu/Sesotho code-switching), SA cities, Facebook groups first, X added.
- Two lead types (`asking`, `pain`) and a `service` tag (website, whatsapp, bookings, store, system).
- Competitor filter (web developers and "DM me" sellers), POPIA-aware message rules, no pricing claims.
- List output gains Type and Service columns; footer carries a POPIA reminder.

## License

MIT, see [LICENSE](LICENSE). Original work copyright Maverick Maltin; modifications copyright Solupair (Pty) Ltd. Not affiliated with Meta, X, TikTok or YouTube, or with Maverick Maltin.
