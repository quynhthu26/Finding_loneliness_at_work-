# Finding loneliness at work

This project looks for signs of workplace loneliness in posts from the
[r/jobs](https://www.reddit.com/r/jobs/) subreddit, 2016–2025. It builds a
balanced sample of posts and searches it with a lexicon of loneliness-related
words and phrases.

## Files

| File | What it is |
| --- | --- |
| `implement.ipynb` | The Jupyter notebook that cleans the data, draws the sample and runs the lexicon search. |
| `rjob_5000sample` | The sample: 5,000 r/jobs posts (500 per year, 2016–2025), saved as a CSV file. |

The full datasets (`subreddits/` and `subreddits25/`) are **not in this
repository** because their files are 136–413 MB, over GitHub's 100 MB limit.
The notebook reads `subreddits25/r_jobs_posts_2016_2025.csv`, which holds
774,944 r/jobs posts from 2016 to 2025.

## `implement.ipynb`

The notebook has three parts.

### I. Data cleaning
1. Loads all r/jobs posts from `r_jobs_posts_2016_2025.csv`. 92,168 of the
   posts have no body text.
2. Replaces post bodies that are `[removed]` or `[deleted]` with an empty
   string.
3. Builds an `input` column, which joins the title and the body text:
   `title + ". " + text`. All matching later runs on this column.
4. Drops posts whose `input` is shorter than 5 words.

The notebook also defines a `clean()` function. It would decode HTML
entities, strip links and Markdown, and replace usernames with `@user`. **It is
not applied yet**, so `input` still contains raw text such as `&amp;`.

### II. Small sample
Draws 500 random posts from each year 2016–2025 (`random_state=42`, so the
draw can be repeated). It saves the 5,000 posts to `rjob_5000sample`.

### III. Lexicon matching
Searches the sample with a lexicon of 66 terms in 6 groups:

| Group | Example terms |
| --- | --- |
| Core loneliness words | lonely, alone, isolated, by myself |
| Left out at work | left out, excluded, ignored, cliques |
| No one to talk to | no one to talk to, no friends, no support |
| Remote work isolation | miss the office, wfh isolation, no human contact |
| Isolation after job loss or job search | unemployed and alone, avoiding people, feel forgotten |
| Feelings often associated with loneliness | abandoned, unwanted, alienated, homesick |

How the matching works:
- **Case is ignored.** Curly apostrophes (’) are treated the same as straight ones (').
- **Only whole words match.** `alone` does not match `standalone`.
- **Spacing between words doesn't matter.** In a multi-word phrase, any amount of whitespace can separate the words.

The notebook creates two tables:
- **`counts`** shows, for each term, how many sample posts it appears in. It
  also puts each term in a band: `0–2`, `3–19` or `20+` posts.
- **`matched_posts`** has one row for each pair of term and matching post. It
  includes the post's `id`, `year` and full `input` text so you can read the
  posts.

The notebook then lists every post for the terms in the `20+` band, so you
can read them by hand.

**Current result:** 151 of the 5,000 sample posts contain at least one term.
Most of the matches come from three terms: *alone* (54 posts), *on my own* (32)
and *by myself* (20). 37 of the 66 terms match no posts at all.

## `rjob_5000sample`

This is a comma-separated (CSV) file, although its name has no `.csv`
extension. To load it:

```python
import pandas as pd
sample = pd.read_csv("rjob_5000sample")
```

| Column | Meaning |
| --- | --- |
| `date` | Date the post was made (YYYY-MM-DD) |
| `title` | Post title |
| `text` | Post body. Empty if the post had no body or it was removed or deleted. |
| `score` | Reddit score (upvotes minus downvotes) |
| `num_comments` | Number of comments on the post |
| `id` | Reddit post ID. The post is at `https://www.reddit.com/comments/<id>`. |
| `has_text` | `yes` or `no`: whether the post has body text |
| `input` | Title and body joined as `title + ". " + text`. This is the text the lexicon is matched against. |
| `year` | Year the post was made (2016–2025), taken from `date` |

## Running the notebook

You need Python with `pandas` and Jupyter.

- **With the full data:** put `r_jobs_posts_2016_2025.csv` in a
  `subreddits25/` folder. Then change the file path in the second cell, which
  points to a folder on the author's computer.
- **Without the full data:** skip parts I and II. Load `rjob_5000sample` as the
  `sample` table, as shown above, and run part III. Part III also uses Python's
  `re` module, which part I imports, so run `import re` first.
