# media-log

> **AI disclosure:** this repository is written and maintained almost entirely with AI. See [AI-DISCLOSURE.md](AI-DISCLOSURE.md).

My personal log of films, documentaries, series, books, video games, music, YouTube channels and podcasts: what I want to get to, what I've finished, how I rated it, and what I thought.

## Folders and files

There's one folder per medium, and every folder has the same three files:

| Folder                                   | Backlog                                         | Reviews summary                                                 | Reviews                                         |
| ---------------------------------------- | ----------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------- |
| [`films/`](films/)                       | [`1-backlog.md`](films/1-backlog.md)            | [`2-reviews-summary.md`](films/2-reviews-summary.md)            | [`3-reviews.md`](films/3-reviews.md)            |
| [`documentaries/`](documentaries/)       | [`1-backlog.md`](documentaries/1-backlog.md)    | [`2-reviews-summary.md`](documentaries/2-reviews-summary.md)    | [`3-reviews.md`](documentaries/3-reviews.md)    |
| [`series/`](series/)                     | [`1-backlog.md`](series/1-backlog.md)           | [`2-reviews-summary.md`](series/2-reviews-summary.md)           | [`3-reviews.md`](series/3-reviews.md)           |
| [`books/`](books/)                       | [`1-backlog.md`](books/1-backlog.md)            | [`2-reviews-summary.md`](books/2-reviews-summary.md)            | [`3-reviews.md`](books/3-reviews.md)            |
| [`video-games/`](video-games/)           | [`1-backlog.md`](video-games/1-backlog.md)      | [`2-reviews-summary.md`](video-games/2-reviews-summary.md)      | [`3-reviews.md`](video-games/3-reviews.md)      |
| [`music/`](music/)                       | [`1-backlog.md`](music/1-backlog.md)            | [`2-reviews-summary.md`](music/2-reviews-summary.md)            | [`3-reviews.md`](music/3-reviews.md)            |
| [`youtube-channels/`](youtube-channels/) | [`1-backlog.md`](youtube-channels/1-backlog.md) | [`2-reviews-summary.md`](youtube-channels/2-reviews-summary.md) | [`3-reviews.md`](youtube-channels/3-reviews.md) |
| [`podcasts/`](podcasts/)                 | [`1-backlog.md`](podcasts/1-backlog.md)         | [`2-reviews-summary.md`](podcasts/2-reviews-summary.md)         | [`3-reviews.md`](podcasts/3-reviews.md)         |

- **`1-backlog.md`**: what I want to get to next, and who or what recommended it.
- **`2-reviews-summary.md`**: a one-line summary of each review in `3-reviews.md` (date, title, creator, year and score).
- **`3-reviews.md`**: the full reviews.

Files 2 and 3 always correspond: every row in the reviews summary has a matching entry in the reviews file, in the same order.

Each file starts with a heading (`# <Folder>: <File>`, e.g. `# Films: Reviews Summary`) and one intro line. The backlog and the reviews summary have exactly the same structure in every folder; reviews share one structure, with one extra bullet for films, documentaries, series and YouTube channels.

"Finished" means watched, read, played or listened to; for YouTube channels and podcasts, it means I follow it. When I finish something, it moves from the backlog into both files: a row in the reviews summary and a full entry in the reviews.

## 1. Backlog

| Date | Title | Creator | Year | Recommended by |
| ---- | ----- | ------- | ---- | -------------- |

- Date is the day I added it (YY/MM/DD).
- Sorted by date added, newest first.
- "Recommended by" says who suggested it, or why I want to get to it.
- Each backlog has a maximum size. When one is full, something has to be removed before anything new is added.

| Folder              | Maximum entries |
| ------------------- | --------------- |
| `films/`            | 25              |
| `documentaries/`    | 15              |
| `series/`           | 15              |
| `books/`            | 10              |
| `video-games/`      | 10              |
| `music/`            | 10              |
| `youtube-channels/` | 10              |
| `podcasts/`         | 10              |

## 2. Reviews summary

| Date | Title | Creator | Year | Score |
| ---- | ----- | ------- | ---- | ----- |

- Date is the date of the review (YY/MM/DD), the same as in the review's heading.
- Sorted by review date, newest first.
- Logging started in late 2026; older things are only listed when I add them on purpose.

## 3. Reviews

One entry per row of the reviews summary, in the same order (review date, newest first). Each entry is a heading plus one bulleted list:

```
## YY/MM/DD · Title · score/5

- **Director:** ...      (named per medium, see below)
- **Year:** ...          (meaning per medium, see below)
- **Summary:** two sentences on what it's about.
- **Review:** what I thought.
```

Four folders add one bullet at the end, after Review:

- **Films, documentaries and series:** **Watched:** where I watched it, and with whom (e.g. `- **Watched:** at home, with Michelle`).
- **YouTube channels:** **Top 3 videos:** a nested list of links. The channel name in the heading links to the channel: `## YY/MM/DD · [Channel name](channel link) · score/5`.

## Creator and Year per folder

The "Creator" column (and the matching review bullet) is named per medium:

| Folder              | Creator column              | Year means       |
| ------------------- | --------------------------- | ---------------- |
| `films/`            | Director                    | Release year     |
| `documentaries/`    | Director                    | Release year     |
| `series/`           | Creator                     | First aired      |
| `books/`            | Author                      | Published        |
| `video-games/`      | Developer                   | Released         |
| `music/`            | Artist (Title is the album) | Released         |
| `youtube-channels/` | Host                        | Channel launched |
| `podcasts/`         | Host                        | Podcast launched |

## Formats

- **Dates:** written YY/MM/DD (e.g. 26/12/05). In the backlog, the day I added it; in the reviews summary and reviews, the date of the review.
- **Scores:** out of 5, written as e.g. 4/5 or 4.5/5, in the reviews summary and in the review heading.

## Scoring

| Score | Tier              |
| ----- | ----------------- |
| 5     | All-time favorite |
| 4     | Great             |
| 3     | Liked             |
| 2     | Fine              |
| 1     | Didn't like       |

Half points are allowed (for example 2.5).
