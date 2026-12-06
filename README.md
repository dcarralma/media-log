# media-log

My personal log of films, series, books, video games, music and YouTube channels: what I want to get to, what I've finished, how I rated it, and what I thought.

## Folders

| Folder | What's in it |
|---|---|
| [`films/`](films/) | Films and documentaries |
| [`series/`](series/) | TV series |
| [`books/`](books/) | Books |
| [`video-games/`](video-games/) | Video games |
| [`music/`](music/) | Albums and music |
| [`youtube-channels/`](youtube-channels/) | YouTube channels I follow (the exception, see below) |

## Files in each folder

Every folder except `youtube-channels/` has the same three files, numbered so they sort in the same order:

| Folder | 1. To do | 2. Summary | 3. Reviews |
|---|---|---|---|
| `films/` | [`1-to-watch.md`](films/1-to-watch.md) | [`2-watched-summary.md`](films/2-watched-summary.md) | [`3-watched-reviews.md`](films/3-watched-reviews.md) |
| `series/` | [`1-to-watch.md`](series/1-to-watch.md) | [`2-watched-summary.md`](series/2-watched-summary.md) | [`3-watched-reviews.md`](series/3-watched-reviews.md) |
| `books/` | [`1-to-read.md`](books/1-to-read.md) | [`2-read-summary.md`](books/2-read-summary.md) | [`3-read-reviews.md`](books/3-read-reviews.md) |
| `video-games/` | [`1-to-play.md`](video-games/1-to-play.md) | [`2-played-summary.md`](video-games/2-played-summary.md) | [`3-played-reviews.md`](video-games/3-played-reviews.md) |
| `music/` | [`1-to-listen.md`](music/1-to-listen.md) | [`2-listened-summary.md`](music/2-listened-summary.md) | [`3-listened-reviews.md`](music/3-listened-reviews.md) |

Each file starts with a heading (`# <Folder>: <File>`, e.g. `# Films: Watched Summary`), one intro line, then its content.

### 1. To do (`1-to-watch`, `1-to-read`, `1-to-play`, `1-to-listen`)

What I want to get to next, and who or what recommended it.

- Columns: **Year · Title · [extra] · Recommended by**
- Sorted by year of release, newest first.
- When I finish something, it moves from here to the summary.

### 2. Summary (`2-<verb>-summary`)

Everything I've finished, with just the score. `<verb>` is watched, read, played or listened.

- Columns: **Date · Year · Title · [extra] · Score**. Date is the day I finished it (YYYY-MM-DD).
- Sorted by date finished, newest first.
- Logging started in December 2026; titles finished before that aren't listed.

### 3. Reviews (`3-<verb>-reviews`)

Longer write-ups, only for the titles I want to say more about. One entry per title, in the same order as the summary (date finished, newest first):

```
## YYYY-MM-DD · Title (Year) · score

- **Date:** YYYY-MM-DD   (day I finished it, same as in the summary)
- **Title:** ...
- **Director:** ...        (books: Author · video games: Developer · music: Artist)
- **Watched:** where, and with whom   (or Read / Played / Listened)

**Summary:** two sentences on what it's about.

**Review:** what I thought.
```

### Extra column per folder

| Folder | Extra column |
|---|---|
| `films/`, `series/` | none |
| `books/` | Author |
| `video-games/` | Platform |
| `music/` | Artist (Title is the album) |

A dash (–) marks a value I don't know or haven't given yet.

## YouTube channels (the exception)

[`youtube-channels/`](youtube-channels/) works differently: following a channel isn't about finishing one item, so it has a single file, [`channels.md`](youtube-channels/channels.md), with no dates or scores. One entry per channel, sorted alphabetically:

```
## [Channel name](channel link)

**Description:** two lines on what the channel is about.

**Best videos:**
1. [Video title](link)
2. [Video title](link)
3. [Video title](link)

**Why I love it:** what I get out of it.
```

## Scoring

| Score | Tier |
|---|---|
| 5 | All-time favorite |
| 4 | Great |
| 3 | Liked |
| 2 | Fine |
| 1 | Didn't like |

Half points are allowed (for example 2.5). The score appears in the summary table and in the review heading.

## AI disclosure

This repository is written and maintained almost entirely with AI (Claude). I don't edit the files directly: I share what I've watched, read, played or listened to, along with my opinions and scores, and the AI turns them into these lists and reviews.
