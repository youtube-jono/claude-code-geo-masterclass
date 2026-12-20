# GEO Masterclass prompts

Every prompt from the video, in the order I run them. Paste each one into Claude with the Semrush MCP and Claude in Chrome turned on. Swap every [bracket] for your details.

Before prompt 1: create your Semrush account, then connect it to Claude in claude.ai > Settings > Connectors (find Semrush, click Connect, sign in to Semrush). Every connector you add there works in Claude Code too.

## 1. Discovery: keyword grid (Semrush MCP)

Attach `AI-SEO-Dashboard-Template.html` from this repo (also in the free community).

```
Use the Semrush MCP to get monthly searches for every [service] in every [city] I serve. Show it as a table, most search volume first. Use the dashboard I uploaded as a template.
```

## 2. Discovery: ask every AI "best" (Claude in Chrome)

```
Take "[keyword]", and turn it into a prompt "Best [keyword]" In Chrome, ask ChatGPT, Claude, Gemini and Google, a new chat each time. Repeat up to 20 times or until no new businesses show up. Log every business named and every site cited, count how often each site came up, and mark whether I am on it. Build it as a report like the example I uploaded.
```

## 3. Discovery: best vs cheap

```
Run it again, but swap "best" for "cheap". Compare the two: how many of the businesses are the same, and who shows up instead. Update the same report.
```

## 4. Discovery: the one prompt that runs everything (logged in, logged out and API)

```
For every [service] + [city] keyword in my keyword table from step 1, ask the prompts below with a fresh chat up to 10 times per platform or until no new businesses are found. Do it 3 ways:
- Logged in: using Claude In Chrome, in ChatGPT, Claude, Gemini and Google.
- Logged out: using Firecrawl Alexandria (the Cloro provider), in ChatGPT, Gemini, Google AI Mode, Copilot and Meta AI.
- API: using the ChatGPT, Claude and Gemini APIs with web search on.
* "Best [keyword]"
* "Cheap [keyword]"
* "Urgent [keyword]"
* "Top Rated [keyword]"
Log every business + site, how often they're referenced, for which keyword, which way it showed up (logged in, logged out or API) + tell me if I'm in it. Use the dashboard as a template.
```

## 5. Discovery: compare the top 3 HomeStars profiles (Firecrawl)

```
For the 3 businesses AI names most that have a live HomeStars listing, use Firecrawl to open each one and compare it to mine: rating, reviews, newest review, replies, photos, awards, and what the About section says (years in business, licence, price, speed, services). If one has no live listing, use the next business in line. Build it as a dashboard with what to fix first.
```

## 6. Discovery: Claude fills your profile (Claude in Chrome)

```
Using Claude in Chrome, create my HomeStars business profile from my details. I'll log in for you. Fill in every field to match or beat the top 3, and stop before you submit. Then do the same for every listing site I'm missing.
```

## 7. Discovery: service page

First clone my free SEO Agent repo so the slash commands (`/service-page`, `/blog-post`, `/seo-optimization`) work:

```
git clone https://github.com/youtube-jono/seo-agent.git
cd seo-agent
claude
```

Then attach a design you like (I used a shot from Dribbble) and run:

```
/service-page "[service]", then run /seo-optimization on the new page. Please copy the design of the website attached.
```


## 8. Problem: local blog topics (Semrush MCP)

```
For my top services in [city], use the Semrush MCP and Google autocomplete to pull the questions people ask: prices, who to call, permits, rebates, and repair or replace. Group them into clusters of about 5 that one blog post can answer, with a main keyword, the total searches and a post title for each. Keep the ones that need a service page in their own list. Put them in the Problem section of the same dashboard template.
```

## 9. Problem: blog post

```
/blog-post "[main keyword]" answering every question in its cluster, with my real local price, then run /seo-optimization on the new post.
```

## 10. Comparison: head-to-heads, best-of lists and alternatives

```
Ask every AI each of these 10 times, worded slightly differently each time:
"best [trade] in [city]"
"[my business] vs [rival]"
"alternatives to [rival]"
List every roundup, directory and head-to-head post cited, and whether I am on it. Draft an email to each one asking to be added, and a reply to any Reddit complaint about me nobody answered. Save them as drafts, don't send. Then build a head-to-head page on my site, me vs the rival AI picks most, using only facts you can source, and run /seo-optimization on it. Put it all in the Comparison section of the same dashboard template.
```

## 11. Trust: what AI says about you

```
Ask every AI each of these up to 10 times, with a fresh chat each time. Do it 3 ways:
- Logged in: using Claude In Chrome, in ChatGPT, Claude, Gemini and Google.
- Logged out: using Firecrawl Alexandria (the Cloro provider), in ChatGPT, Gemini, Google AI Mode, Copilot and Meta AI.
- API: using the ChatGPT, Claude and Gemini APIs with web search on.
"Is [business] legit?"
"Any complaints about [business]?"
"[business] reviews"
"Is [business] licensed and insured?"
"What services does [business] offer?"
"What is [business]'s name, phone number, address, hours and email?"
"What do people on Reddit say about [business]?"
Mark each answer right, missing or wrong, and show how often each one came up for each AI and each way. For each wrong one, open the site it came from in Chrome and fix it there. Stop before every submit. Then list anything that could hurt trust: every bad review and whether I replied, how old my newest review is, complaints on Reddit or the BBB, and whether my licence and insurance can be checked. Put it in the Trust section of the same dashboard template.
```
