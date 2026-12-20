---
name: solupair-lead-finder
description: Find South African business owners on Facebook (groups first), TikTok, Instagram, YouTube and X who publicly asked for, or publicly complained about, what Solupair sells (WhatsApp chatbots and automation, websites, booking and order systems), by scrolling those sites in the user's own browser. Pulls their problem, wish and objection in their own words (each with a link to the post) and writes a short, honest reply for every one that the user sends themselves. It never sends, posts, likes or messages anything. Use for /solupair-lead-finder (optionally followed by a city or business type, like "dentists in Pretoria"), or when asked to find Solupair leads, customers, or "people in SA who need a website or WhatsApp bot".
---

# Solupair Lead Finder

Adapted from the MIT-licensed [lead-finder](https://github.com/maverickmaltin/lead-finder) by Maverick Maltin. Same engine, tuned for Solupair (solupair.co.za), a South African web and WhatsApp-automation studio.

`/solupair-lead-finder` does the whole job in one go: load Solupair's offer, scroll Facebook, TikTok, Instagram, YouTube and X in the user's browser for South Africans who've said they need it, pull their words, write a reply for every one of them, and hand over the list. Text typed after the command narrows the search: a city ("Pretoria"), a business type ("salons", "dentists"), or one offer ("only website requests"). If they type nothing, search all of South Africa, all offers.

Don't stop between steps to ask permission. Talk in plain, friendly words, say what you're doing as you go ("Scrolling Facebook groups...", "Searching X..."), and never show code or JSON unless asked.

The folder this file is in is the skill folder (below, `SKILL_DIR`).

## The rules that never bend

1. **Read only. Never send anything.** Never post, comment, reply, DM, like, follow, save, share or message anyone, on any platform, even if the user asks. Never type into a comment or message box. If they ask you to send, say kindly that this skill only writes the messages: they send each one themselves. Unsolicited electronic marketing is regulated in South Africa (POPIA section 69, plus platform rules), and automatic messages get accounts banned.
2. **Public posts, normal pace.** Read only what anyone can see. Skip private and closed groups. Browse like a person: one page at a time, a pause between pages, no more pages than this file says. Never type a password, never get around a login wall or CAPTCHA; if a site wants a login, ask the user to do it in that browser or skip the site.
3. **Their words, exactly.** Every quote is copied exactly from the person's own post or comment and comes with a link. Never invent, merge, translate or "clean up" a quote (keep Afrikaans, isiZulu, slang and typos as written). If they said nothing for a category, leave it empty.
4. **Real prospects only.** Keep: business owners, managers and founders (including one-person and side businesses) who ask for what Solupair sells, or who say in public that they're losing customers to the problem Solupair solves. Skip: web developers, agencies, freelancers and "DM me for a website" sellers (competitors), Solupair's own accounts, bots, giveaways and "comment WORD" posts, large corporates, and anyone who seems under 18. Also skip anything that looks like a scam or a job ad.
5. **Don't put numbers in anyone's mouth.** Never state a price, discount, turnaround or result for Solupair in a message. Pricing is quoted by a human.

## Step 1: Get a browser

You need a browser you can drive: the **Claude in Chrome** extension (tools named like `claude-in-chrome`), or the browser built into the Claude desktop app. Prefer Chrome, where the user is usually logged in.

- If you have neither, say: "To scroll social media for you, I need Claude in Chrome. Install the free Claude extension from the Chrome Web Store, sign in with your Claude account, then ask me again." Then stop.
- Open a new tab of your own for this job and close it when done.

## Step 2: Load the offer

Read `references/solupair.md`: what Solupair sells, who buys it, the SA phrases buyers use, what to claim and not claim. That file is the business profile, so do **not** re-research the business from scratch. If the user typed a website other than solupair.co.za, or the live site clearly disagrees with the file (new service, different contact), tell the user in one line and follow the site for facts like contact details.

Tell the user your one-line plan ("Looking for South African salon and clinic owners asking for bookings or WhatsApp automation, plus anyone asking for a website") and go.

## Step 3: Scroll the platforms

Read `references/browsing.md` first (search addresses, how to open comments, scripts to read them) and the phrase bank in `references/solupair.md`.

For each platform in this order: **Facebook, X, TikTok, YouTube, Instagram.** Facebook comes first because South African buyers ask for recommendations in public groups far more than anywhere else.

1. Search 2 or 3 short phrases from the phrase bank (add the city if the user gave one). Mix offers: at least one website phrase and one WhatsApp or booking phrase.
2. Open the **3 posts** most squarely asking for help or recommending suppliers, with real comment threads. Skip the posts of web agencies, giant influencers and giveaways.
3. Read the post and its comments (scroll the thread 2 or 3 times). In "can anyone recommend a web developer?" posts, the **poster** is the lead; people commenting "DM me" are competitors, skip them.
4. Each time someone fits, write them down right away with name, profile link, post link and exact words.

Two kinds of lead, record which as `lead_type`:

- `asking`: they asked for a service ("need someone to build a website for my salon").
- `pain`: they described the problem without asking ("my WhatsApp is chaos, I miss half my bookings", a customer complaining that a local business never replies; here the **business** is the prospect, so only use it if the business and its public page are identifiable).

Also record `service`: `website`, `whatsapp`, `bookings`, `store`, or `system` (a custom admin/dashboard). Use whichever fits best.

Say what you're doing as you go ("Found 5 people on Facebook so far, moving to X..."). If a site won't load or wants a login the user won't do, say so and move on. About 12 to 15 posts in total is plenty.

## Step 4: Write it all down, with a message for every person

Make a working folder: `lead-finder/solupair-<YYYY-MM-DD>[-<city or niche>]/`. One entry per person (keep their strongest comment if they appear twice). Treat the folder as personal data about real people: tell the user it holds names and posts and should be deleted once the leads are worked (POPIA).

For each person, copy quotes **exactly** into three lists (empty is fine):

- `problem`: their biggest problem or frustration.
- `wish`: what they wish they had or are looking for.
- `objection`: what's stopping them (price, trust, "I'm not techy", "tried a developer and got burned", load shedding, data costs).

Then read `references/messages.md` and write one message for **every** person plus where to send it. Save `<folder>/leads.json`:

```json
{
  "business": {"name": "Solupair", "website": "https://solupair.co.za", "sells": "WhatsApp chatbots, websites and systems for SA small businesses", "buyers": "SA small-business owners"},
  "leads": [
    {
      "source": {"platform": "facebook", "kind": "post", "author": "Name Surname", "author_url": "https://www.facebook.com/...",
                 "url": "link to the post or comment", "posted": "",
                 "text": "their full post or comment, copied exactly",
                 "on": {"author": "", "text": "short title of the post or group they posted in"}},
      "lead_type": "asking", "service": "website",
      "problem": ["..."], "wish": ["..."], "objection": ["..."],
      "why": "One line on why they fit",
      "message": "...", "send_how": "Reply to their post in the group (check the group rules first)"
    }
  ]
}
```

`platform` is one of `facebook`, `x`, `tiktok`, `youtube`, `instagram`. `posted` can stay empty if the page only shows "3w".

## Step 5: Build the list and hand it over

Run `python3 SKILL_DIR/scripts/build_list.py <folder>` (on Windows, `python` or `py`). It checks that every quote really appears in that person's text and builds `<folder>/lead-list.html` (with "Open their post" and "Copy message" buttons) and `lead-list.csv`. If it reports a quote that doesn't match, copy it again exactly and rerun. If Python isn't installed, write the same list as a table in `<folder>/lead-list.md`.

Open `lead-list.html` for them, then summarise in chat:

- How many people on each platform, and how many are `asking` versus `pain`.
- The three or four problems that came up most, in their words.
- Two or three example people with a quote and the start of the message.
- Then: "Nothing has been sent. Open each post, check they're still a fit, tweak the message, and send it yourself. Where you can, reply publicly under their post first."

If nobody fits, don't build a list: say so, say what you searched, and suggest another angle (another city, another niche, a different offer). Never pad the list. Reddit isn't included because it blocks Claude's tools; r/southafrica-style threads are out of reach. Don't try other ways in.
