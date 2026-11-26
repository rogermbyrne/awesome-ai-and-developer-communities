# Contributing

Thanks for helping keep this list accurate. Pull requests that add, fix or remove a community are welcome.

## What gets listed

We list a community when these are all true:

- Its main members are developers, or people who build software and AI products, such as designers, data teams and founders.
- It shows public activity in the last 90 days, and you can link to the evidence. What counts depends on the platform:
  - Discord: the public invite page shows members online, and the invite does not expire.
  - Subreddit: a post dated within the last 90 days.
  - Forum: a post dated within the last 90 days, from the forum's own latest topics page.
  - Slack and other chat that has no public activity: only with a dated public source, such as a recent event, forum post or community update, noted in the CSV.
  - Community sites: a dated article, post or launch in the last 90 days.
- Anyone can find it from a public link. Invite-only communities that hide their invite page are out of scope.
- For Discord, Slack, forums, Mastodon and Lemmy, the invite or site must be linked from the project's or company's official website, docs or GitHub organization. Subreddits are fine as community spaces; do not call a subreddit official unless the project says it is.
- Members talk to each other there. A company's marketing page or an announcement-only channel is out of scope, and so are Stack Overflow and other Stack Exchange sites.

We remove a community when it has had no public activity for 90 days, when its invite or site stops working, or when it moves away from developer and AI topics.

## Where to add it

The [README](README.md) is an index of topics and size bands. Each topic has a page under [lists/](lists/), and [lists/largest-developer-communities.md](lists/largest-developer-communities.md) collects communities with a public size of 100,000 or more.

Add the community to the right topic page, and to the largest-developer-communities page if it belongs there. Sort each table by size band (100k+, 25k to 100k, 5k to 25k, under 5k, then unknown), then A to Z by name within the band.

## Entry format

Use one table row:

```
| [Name](https://example.com/) | What members talk about, in one plain sentence. | Discord | 25k to 100k | Not stated | [Invite](https://example.com/) |
```

- Description: one sentence on who is in the community and what they talk about. Skip words like "best", "top", "leading" or "must-join".
- Platform: Discord, Slack, Reddit, Forum, Site, Mastodon or Lemmy.
- Size band: 100k+, 25k to 100k, 5k to 25k, under 5k, or unknown. Use a band only when a public page shows a member count: a Discord invite page, a subreddit's subscriber count, a forum's about page, or the community's own site. Record that source in the CSV and the date you read it. If there is no public figure, use unknown. Do not estimate a number.
- Takes sponsors: write Yes with a link only if the community says publicly that it takes sponsors or advertising. Otherwise write Not stated.
- Link: the community's own page or invite. Use its BuySellAds Discover page only if the maintainers have filled that in.

## Update the data file

Add the same community to [data/communities.csv](data/communities.csv) with these columns:

| Column | What to put in it |
| --- | --- |
| name | Community name |
| topic | Topic name from the README |
| platform | Discord, Slack, Reddit, Forum, Site, Mastodon or Lemmy |
| url | Invite, subreddit, forum or site address |
| discover_url | Leave empty (maintainers fill this in) |
| sells_via_bsa | Leave empty (maintainers fill this in) |
| description | Same as the table cell |
| members | The public member count as a plain number, or leave empty |
| members_source_url | Page that shows the count |
| members_source_type | What the number counts, such as Discord members, subscribers or registered accounts |
| members_read_date | Date you read the count, as YYYY-MM-DD |
| band | 100k+, 25k to 100k, 5k to 25k, under 5k, or unknown |
| activity_evidence | What you saw, such as the date of the newest post |
| activity_date | Date of that evidence, as YYYY-MM-DD |
| activity_source_url | Page where you saw it |
| takes_sponsors | Yes or Not stated |
| sponsor_source_url | Page where the community says it takes sponsors, if it does |
| invite_source | Official page that links to the invite, if you found one |
| notes | Anything a reviewer should know |

## Changing or removing an entry

If you run a community on this list and something is wrong, or you would rather not be listed, open a pull request or an issue with the correct details and a link that shows them.

## About the maintainers

BuySellAds maintains this list and sells sponsorships on some of the community sites on it. Those with a BuySellAds Discover page link to it, and the CSV marks them. Communities do not need to work with BuySellAds to get on the list, and the order is by public size band, then A to Z, never paid.
