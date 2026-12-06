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
| [`youtube-channels/`](youtube-channels/) | YouTube channels |

## Files in each folder

Every folder has the same three files. The backlog and the reviews summary have exactly the same structure in every folder; reviews share one structure, with one extra bullet for films and YouTube channels.

| File | What's in it |
|---|---|
| `1-backlog.md` | Backlog: what I want to get to next |
| `2-reviews-summary.md` | What I've finished, with a score |
| `3-reviews.md` | Longer write-ups of some of what I've finished |

Each file starts with a heading (`# <Folder>: <File>`, e.g. `# Films: Reviews Summary`), one intro line, then its content. "Finished" means watched, read, played or listened to; for YouTube channels, it means I follow the channel.

### 1. Backlog

- Columns: **Year · Title · Creator · Recommended by**, the same in every folder (Creator is named per medium, see below).
- Sorted by year of release, newest first (for channels, the year the channel launched).
- When I finish something, it moves from here to the reviews summary.

### 2. Reviews summary

- Columns: **Date · Year · Title · Creator · Score**, the same in every folder (Creator is named per medium, see below). Date is the day I logged it (YYYY-MM-DD).
- Sorted by date logged, newest first.
- Logging started in December 2026; things finished before that aren't listed.

### 3. Reviews

Only for the titles I want to say more about, in the same order as the reviews summary (date logged, newest first). Every entry is a heading plus one bulleted list, in this order:

```
## YYYY-MM-DD · Title (Year) · score

- **Date:** YYYY-MM-DD   (day I logged it, same as in the reviews summary)
- **Title:** ...
- **Director:** ...      (named per medium, see below)
- **Score:** 4 (Great)   (number and tier; half points read e.g. 4.5 (between Great and All-time favorite))
- **Summary:** two sentences on what it's about.
- **Review:** what I thought.
```

Two folders add one extra bullet at the end, after Review:

- **Films** add **Watched** (where I watched it, and with whom).
- **YouTube channels** add **Top 3 videos** (a nested list of links), and link the channel in the heading: `## YYYY-MM-DD · [Channel name](channel link) · score`.

### Creator column per folder

| Folder | Creator column | Year means |
|---|---|---|
| `films/` | Director | Release year |
| `series/` | Creator | First aired |
| `books/` | Author | Published |
| `video-games/` | Developer | Released |
| `music/` | Artist (Title is the album) | Released |
| `youtube-channels/` | Host | Channel launched |

A dash (–) marks a value I don't know or haven't given yet.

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
