# Ocean Crest Pier — Client Context

<!--
  ONBOARDING: fill in the sections below with this client's real details
  before the first scheduled run. This file is read by generate_report.py
  on every run (--client-context, defaults to client-context.md next to the
  script) both for these brand facts and for the auto-generated Goal Log.
-->

## Brand

- Client/business name: Ocean Crest Pier
  (this must match the CLIENT_NAME secret set on this client's Routine
  exactly, since it's used as the cover-slide title)
- Brand/handle notes: [primary brand name, any alternate names used across
  channels]
- Current focus: [current campaign, collection, product line, or seasonal
  push worth tying goals/content to]
- Recurring content themes: [what this client typically posts about]
- Social channels (scheduled/tracked via Buffer):
  - Instagram: [@handle]
  - TikTok: [@handle]
  - Facebook: [Page name]

## Active Initiatives

- (Add active initiatives here -- site launches, product drops, campaigns,
  partnerships -- so automatic goal generation can tie content
  recommendations to them. See context_tie_in_goal() in generate_report.py
  for how a static initiative-linked goal gets woven into the auto-generated
  goal list.)

## Goal Log

<!--
  Auto-generated and auto-checked by generate_report.py -- do not hand-edit
  the structure below without care. Each month's run appends one entry here:
    - What changed that period (a short data summary)
    - The goals set for the FOLLOWING period
  The following month's run re-evaluates each goal's <!-- check: ... -->
  condition against that period's real data and flips "- [ ]" to "- [x]"
  automatically if met.
  Format: "- [ ] <goal text> <!-- check: <platform>.<metric> <op> <baseline> -->"
  A goal with no check comment isn't data-checkable and stays unchecked
  until marked by hand.

  Leave this section EMPTY (no "### <Month>" entries) for a brand-new
  client -- generate_report.py falls back to manual placeholder bullets on
  the "Last Month" slide for the very first run, since there's no prior
  automated goal to check off yet. The first run's own goals become the
  first real entry here.
-->

### September

**What changed:** Instagram: 17 vs. 27 posts, engagement up (4.37% → 6.85%). TikTok: 4 vs. 6 posts, engagement up (5.76% → 7.40%). Facebook: 22 vs. 32 posts, engagement up (1.28% → 1.37%).

**Goals set:**
- [ ] Restore Instagram posting cadence — down 37% this period (17 vs. 27 posts). Aim for 27+ posts next period. <!-- check: instagram.postCount > 27 -->
- [ ] Restore TikTok posting cadence — down 33% this period (4 vs. 6 posts). Aim for 6+ posts next period. <!-- check: tiktok.postCount > 6 -->
- [ ] Restore Facebook posting cadence — down 31% this period (22 vs. 32 posts). Aim for 32+ posts next period. <!-- check: facebook.postCount > 32 -->
- [ ] Close the engagement gap on Facebook — trailing TikTok by 6.0 points (1.37% vs. 7.40%). Borrow whatever content approach is working on TikTok. <!-- check: facebook.engagementRate > 1.37 -->

### September

**What changed:** Instagram: 17 vs. 27 posts, engagement up (4.49% → 6.93%). TikTok: 4 vs. 6 posts, engagement up (5.57% → 6.57%). Facebook: 22 vs. 32 posts, engagement down (1.28% → 1.28%).

**Goals set:**
- [ ] Restore Instagram posting cadence — down 37% this period (17 vs. 27 posts). Aim for 27+ posts next period. <!-- check: instagram.postCount > 27 -->
- [ ] Restore TikTok posting cadence — down 33% this period (4 vs. 6 posts). Aim for 6+ posts next period. <!-- check: tiktok.postCount > 6 -->
- [ ] Restore Facebook posting cadence — down 31% this period (22 vs. 32 posts). Aim for 32+ posts next period. <!-- check: facebook.postCount > 32 -->
- [ ] Close the engagement gap on Facebook — trailing Instagram by 5.7 points (1.28% vs. 6.93%). Borrow whatever content approach is working on Instagram. <!-- check: facebook.engagementRate > 1.28 -->

### October

**What changed:** Instagram: 24 vs. 17 posts, engagement down (6.93% → 4.08%). TikTok: 4 vs. 4 posts, engagement down (6.57% → 4.92%). Facebook: 26 vs. 22 posts, engagement down (1.28% → 1.04%).

**Goals set:**
- [ ] Improve Instagram engagement quality — rate fell from 6.93% to 4.08% this period. <!-- check: instagram.engagementRate > 6.93 -->
- [x] Diversify TikTok content — one post drove 44% of this period's total; publish more posts capable of carrying reach on their own rather than relying on a single standout. <!-- check: tiktok.topPostShare < 44.2 -->
- [ ] Improve Facebook engagement quality — rate fell from 1.28% to 1.04% this period. <!-- check: facebook.engagementRate > 1.28 -->
- [ ] Close the engagement gap on Facebook — trailing TikTok by 3.9 points (1.04% vs. 4.92%). Borrow whatever content approach is working on TikTok. <!-- check: facebook.engagementRate > 1.04 -->

### October

**What changed:** Instagram: 28 vs. 17 posts, engagement down (6.90% → 3.65%). TikTok: 5 vs. 4 posts, engagement down (6.56% → 4.74%). Facebook: 33 vs. 22 posts, engagement down (1.28% → 0.92%).

**Goals set:**
- [ ] Improve Instagram engagement quality — rate fell from 6.90% to 3.65% this period. <!-- check: instagram.engagementRate > 6.9 -->
- [x] Improve TikTok engagement quality — rate fell from 6.56% to 4.74% this period. <!-- check: tiktok.engagementRate > 6.56 -->
- [x] Improve Facebook engagement quality — rate fell from 1.28% to 0.92% this period. <!-- check: facebook.engagementRate > 1.28 -->
- [x] Close the engagement gap on Facebook — trailing TikTok by 3.8 points (0.92% vs. 4.74%). Borrow whatever content approach is working on TikTok. <!-- check: facebook.engagementRate > 0.92 -->

### November

**What changed:** Instagram: 24 vs. 28 posts, engagement up (3.70% → 4.11%). TikTok: 5 vs. 5 posts, engagement up (4.12% → 7.61%). Facebook: 31 vs. 33 posts, engagement down (2.72% → 2.33%).

**Goals set:**
- [x] Maintain Instagram's current posting cadence and engagement level — no concerning trend this period; keep up the consistency next period. <!-- check: instagram.postCount >= 24 -->
- [x] Diversify TikTok content — one post drove 46% of this period's total; publish more posts capable of carrying reach on their own rather than relying on a single standout. <!-- check: tiktok.topPostShare < 46.3 -->
- [ ] Improve Facebook engagement quality — rate fell from 2.72% to 2.33% this period. <!-- check: facebook.engagementRate > 2.72 -->
- [ ] Close the engagement gap on Facebook — trailing TikTok by 5.3 points (2.33% vs. 7.61%). Borrow whatever content approach is working on TikTok. <!-- check: facebook.engagementRate > 2.33 -->

### December

**What changed:** Instagram: 30 vs. 24 posts, engagement up (4.16% → 5.13%). TikTok: 7 vs. 5 posts, engagement down (6.83% → 6.59%). Facebook: 56 vs. 31 posts, engagement up (2.29% → 2.30%).

**Goals set:**
- [ ] Maintain Instagram's current posting cadence and engagement level — no concerning trend this period; keep up the consistency next period. <!-- check: instagram.postCount >= 30 -->
- [ ] Improve TikTok engagement quality — rate fell from 6.83% to 6.59% this period. <!-- check: tiktok.engagementRate > 6.83 -->
- [ ] Maintain Facebook's current posting cadence and engagement level — no concerning trend this period; keep up the consistency next period. <!-- check: facebook.postCount >= 56 -->
- [ ] Close the engagement gap on Facebook — trailing TikTok by 4.3 points (2.30% vs. 6.59%). Borrow whatever content approach is working on TikTok. <!-- check: facebook.engagementRate > 2.3 -->
