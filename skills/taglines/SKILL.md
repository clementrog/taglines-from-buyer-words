---
name: taglines
description: Start with a company URL and research what it sells, who buys it, and what buyers say in public. Turn buyer words from public sources, supplied quotes, or Claap calls into whole-product tagline ideas with concrete subheads and a competitor check. Use when someone asks for tagline ideas, a homepage headline based on buyer words, or says "taglines". Reads only.
license: MIT
---

# Taglines from buyer words

One page: who buys, what the product is, the 2 to 4 things buyers keep saying, then up to 5 tagline ideas. Each tagline carries the promise of the whole product to its buyer, with one narrow, concrete subhead underneath. Every pair rests on exact buyer words, passes a swap test against named competitors, and names what proof it needs.

The words come from buyers, not from formulas. Plain words, short sentences.

## 1. Who buys, and what they buy

A public URL is enough to start. Open the given page and follow relevant product, pricing or customer pages. If the site is unavailable, try public search for the company and its product pages. Ask for the URL only if the company and site are unclear from the request.

From the site and buyer words, write two short lines:
- **Who buys:** the person who signs, what they own, and what they are judged on, such as a small agency owner responsible for client renewals and team time
- **Product:** the category the whole product belongs to, such as "company expense software"

Get the buyer right before anything else. A line that speaks to the wrong person fails, however good it sounds. If the buyer runs work for their own clients (books, campaigns, payroll), "your books" speaks to the client, not the buyer. Every tagline and subhead must speak to the buyer about their own job.

Use the offer, pricing and buyer roles to infer who signs. Mark an inference as likely and cite what points to that role. Ask one focused question only if the available evidence leaves multiple plausible buyers or products and the choice would change the tagline.

## 2. Buyer words

Use any buyer evidence provided, such as quotes, notes, reviews, support tickets or survey answers. Use Claap when the person asks to use their calls. With a URL alone, research public sources first.

Keep only what buyers said, never what the seller's team said or wrote about them. Keep exact phrases: never fix grammar, cut only with an ellipsis (…). If a phrase is in another language than the reader's, keep it and add a translation in brackets after it.

### From public sources

- Search for customer stories, independent reviews and public discussions about why buyers chose the product, what they replaced and what changed after using it
- Open the original page and use short excerpts clearly spoken or written by a buyer. On the company's site, use attributed customer quotes. Use the site's own copy to understand the offer
- Link each public quote to its source. Favor recent evidence from distinct buyers and count a quote repeated in several places once
- If the public evidence is sparse or web access is unavailable, share what you could establish. Ask for the smallest missing input, such as a few buyer quotes, only if you need it to continue. Skip tagline claims you cannot ground in buyer words

### From Claap

- Use only `list_workspaces`, `get_recordings`, `get_recording`, `search_recording_transcripts` and `get_recording_transcript`. Never call a Claap tool that creates, updates, generates, grants, invites or cancels anything
- `list_workspaces`: if there are several, ask which one, by name. Never pick one yourself
- Last 180 days, calls with someone from outside: `filters.hasExternalSpeaker: true`, `filters.createdAt.gte` today minus 180 days. Use a different window if the person running the skill asks for one
- `search_recording_transcripts`, `search.type: "semantic"`, `limit: 25`, 4 to 6 queries aimed at a buyer saying what they want: why now, what we do today instead, what is wrong with it, how I would explain it to my boss, what changed since we started. Write them in the calls' language
- If results cluster in one half of the window, repeat the most relevant searches in the other half. Check recent buyer experience before using an older quote to support a claim about the product today
- If every search comes back empty, call `get_recordings` with the same filters. If calls come back, search does not work in this workspace (Claap's free plan returns nothing, with no error). Say so in one line, then use `get_recording_transcript` to read up to 10 calls sampled across both halves of the window
- Call `get_recording` on each call you quote: keep only speakers marked `isExternal`. A speaker with no `isExternal` is left out. Never guess the buyer from what they say
- Transcripts mishear names: keep the text and put the right name in square brackets after it, "Akmi [Acme]"

### Themes

Group buyer words into up to 4 recurring themes. A theme earns its place when it comes back across buyers. Quote recurring phrases with who said them (first name, company) if known. If a useful observation comes from just one buyer, label it that way.

In your notes, separate two levels:
- **Whole-job stakes:** what buyers want for all their work, or refuse to live with across the product. These feed the taglines
- **Concrete details:** one feature, screen, number, day, or support moment they cite. Save these for the subheads in step 5

Note every competitor, tool, or workaround buyers name ("a spreadsheet", "our accountant", another product). You need them in step 5.

## 3. Draft taglines first, quietly

Work top-down. Per theme, write 5 to 8 candidate taglines in the site's language, under about 8 words each. Do not show them.

Start from the whole product and the buyer's job, never from a single feature or moment:
- A tagline names a quality of all the buyer's output, or the control and freedom they get across their job ("Every month's spend, complete and ready to show")
- One feature, one screen, one support rule, or one rare moment is not a tagline ("Ready for your auditor in ten minutes", "Every receipt matches automatically"). Save it for a subhead
- Shapes that work: the buyer's job or output with the quality rivals fail on; the whole job without the pain or lock-in buyers named; what the buyer gets back across their job, in their words

## 4. Cut hard, and demote what is too narrow

Check every candidate tagline. First, **the altitude check**: if a stranger read only this line, would they see what the whole product promises for the buyer's job, or mistake it for one feature, a support rule, or another kind of tool? If it is too narrow, move it to your subhead pile and write the whole-product promise above it. If no whole-product promise stands above it, cut it.

Then cut every tagline that does any of these:
- **Wrong person.** Speaks to someone other than the buyer from step 1, or about something that belongs to their clients, not to them
- **Raw buyer quote.** An unshaped spoken line that assumes context a cold reader does not have
- **An instruction to adopt or switch.** "Switch to…", "Move over one team at a time", a call to action. An imperative naming what the buyer gets is fine: "Get your Fridays back"
- **A list of features or speeds.** "Set up fast, run fast", "Cards, approvals, reports"
- **Runner-up or backup framing.** Casts the product as the second tool, the backup, or an alternative to another. Escaping dependence on one vendor is fine
- **Superlatives.** The best, the only, #1, leading
- **Landing-page words.** Unlock, empower, seamless, next-gen, effortless, supercharge, all-in-one, revolutionize
- **Generic.** Would pass for any tool in the category: "Finally simple", "Work smarter", "<category>, made easy"
- **No buyer words.** Its key idea or words are yours, not theirs
- **Buyer experience contradicts the promise.** Narrow it to what the evidence supports, then run the checks again. Cut it if it no longer works as a whole-product tagline

## 5. The swap test, then the subhead

Take 2 or 3 alternatives buyers would choose for the same job. Start with the incumbent and the other tools buyers are considering. Include a workaround when buyers use it to do that job in place of the product. If they named no alternatives, choose the most likely ones and say how you picked them.

Put each name in each surviving tagline, in place of the product. If the tagline still holds for that rival, cut it. Check the exact promise against buyer experience and public product documentation that directly answers the comparison. Praise for your product, a rival's silence, or criticism on a different point leaves the comparison open. Cut the tagline if any comparison is still open.

Keep at most 5 taglines. If fewer than 3 survive, say why after the cuts. If none survive, name the strongest buyer theme and the evidence missing for a tagline.

Under each surviving tagline, write **one subhead** in the site's language. Use a short sentence that shows how the product delivers the promise, built from the narrow buyer details you saved. Use a feature, number or timeframe only for the action and conditions the buyer actually described. A deadline the buyer needs to meet is evidence of their stakes. A result they saw the product deliver can back a scoped claim. If the evidence supports no concrete subhead, omit `Subhead:` and name the missing proof in `Needs:`.

## 6. The page

Write fixed text in the language of the person running the skill. Keep taglines and subheads in the site's language, and buyer words exact as said. Link the public sources for the product, buyer quotes and competitor comparisons beside the lines they support. Use this shape:

```
<site domain or company>

Who buys: <one line from step 1>
Product: <plain category from step 1>

What buyers keep saying
- <theme>: "<words>", "<words>", "<words>"
- <theme>: "<words>", "<words>"

Swap test against: <competitor>, <competitor>, <alternative>

Tagline ideas

"<tagline>"
  Subhead: "<narrow, concrete line that backs it up>"
  From: "<buyer words>" (<first name>, <company>), "<buyer words>" (…)
  Swap test: <passed against whom, and why in a few words>
  Needs: <what would verify delivery, or the buyer evidence that already verifies it>

"<tagline>"
  …

Cut at the swap test: "<line>" (<holds for whom>), "<line>" (…)

These are ideas to test, not the answer. Picking one is your job.

Taglines from buyer words, by Clément Rog (clementrog.com)
```

Do not number, rank or star the lines, and do not call one the best. Order them by theme, as listed above. Show at most 2 tempting lines under "Cut at the swap test", so the reader sees the test working.

If the buyer words are thin (one buyer, a handful of phrases), say so under the page.

## 7. Privacy

- If you used private buyer material, mark the page for internal use and offer a version with names replaced by role and company size for sharing
- Show the page in your reply. Save it to a file only if the person asks, where they ask
- Never post, send or upload it anywhere. Never write to any connected tool

See `example.md` next to this file for a finished page.
