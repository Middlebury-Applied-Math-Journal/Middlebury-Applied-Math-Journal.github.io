# Starting a new issue

This is the order of operations for publishing a new issue of the journal. Editors do Part 1 in this repository first, so that students have an issue topic and section names to use. Students then do Part 2 in their own article repositories. Part 3 is the editors' final check.

The examples use issue `3`. Replace it with the new issue's name everywhere.

## Part 1: Editors set up the issue in this repository

### 1. Choose the issue name and its topic

The issue name is used twice, and the two must match:

| Where | Example |
| --- | --- |
| Folder in this repository | `issues/3/` |
| Topic on each student repository | `issue-3` |

The name can be a number (`3`) or a year (`2027`). Issues are listed newest first, and numbers are compared as numbers.

### 2. Choose the sections and their topic keys

Each section needs a **key**: the topic students will put on their repositories. Keys are lowercase words joined by hyphens, such as `big-data`. Write the keys down now. Students need them in Part 2, and they must be typed exactly the same in both places.

Keep keys short so students are more likely to type them correctly. To show a longer heading with punctuation and capitals, give the section a `title` in `issue.json`. Students only type the key; the site shows the title:

```json
{ "key": "speed", "title": "The Need for Speed: A Guide to Not Waiting", "color": "#5A1F66" }
```

| Key (students type this) | Without a `title`, the heading is | With a `title`, the heading is |
| --- | --- | --- |
| `speed` | Speed | The Need for Speed: A Guide to Not Waiting |
| `big-data` | Big Data | Big Data, Smaller Residuals |

A section without a `title` gets its heading from the key. Hyphens become spaces, and each word starts with a capital letter. This happens in `humanizeSlug` and `sectionLabel` in [assets/index.js](assets/index.js), and [scripts/build-issues.mjs](scripts/build-issues.mjs) checks each `title` and copies it into `data/issues.json`.

### 3. Create the issue folder

1. Copy `issues/_template/` to `issues/3/`. On GitHub, open `issues/`, select **Add file → Create new file**, and type `3/issue.json` as the name.
2. Delete the `README.md` from the copy if you copied the whole folder.

### 4. Fill in the folder

| File | What to do |
| --- | --- |
| `issue.json` | Write the description and list the sections in display order, each with its key, a color, and an optional title. |
| `editorial.md` | Write the editorial in Markdown. LaTeX math works; see [Writing math](#writing-math). |
| `cover.jpg` | Upload the cover image (**Add file → Upload files**). `.png`, `.webp`, `.avif` and `.gif` also work. |
| `closing.jpg` | Upload the image shown after the issue's articles. |

Example `issue.json`:

```json
{
  "description": "A short paragraph about the theme of this issue.",
  "sections": [
    { "key": "speed", "title": "The Need for Speed: A Guide to Not Waiting", "color": "#5A1F66" },
    { "key": "big-data", "title": "Big Data, Smaller Residuals", "color": "#073891" }
  ]
}
```

- `key` must match the section topic on the student repositories exactly.
- `title` is optional. Without it, the heading is made from the key (`big-data` shows as "Big Data"). Add one when the heading needs punctuation or capitals.
- `color` is a six-digit hex code. Pick one dark enough to read on white.
- The file must be valid JSON: double quotes everywhere, and no comma after the last item in a list.

The images and editorial can be added later. Missing files are reported as warnings, not errors.

### 5. Commit and check the build

Commit the folder to `main`. The **Build issues** workflow runs automatically and updates the site in a minute or two.

Open the **Actions** tab and check the run:

- **Failed (red):** something would break the page, such as invalid JSON, a bad color, a section listed twice, or two cover images. The site keeps the previous version until you fix it. The run lists each problem next to its file.
- **Passed with warnings:** expected at this stage. For example, the issue has no articles yet.

To check locally before pushing, run `npm run build:issues`.

### 6. Send students the topics

Give each student two topics:

- the issue topic, such as `issue-3`
- their section's key, such as `big-data`

## Part 2: Students connect their repositories

Each article lives in its own repository in the [Middlebury-Applied-Math-Journal](https://github.com/Middlebury-Applied-Math-Journal) organization.

### 1. Check the repository

The repository must be in the organization and **public**. Private repositories are left out of the site. The Maintain role can't change visibility, so if your repository is private, ask an editor to make it public.

### 2. Add the content the site reads

| What | Where | How the site uses it |
| --- | --- | --- |
| Title | The first `# Heading` in `README.md` | The article's title. Without one, the repository name is used. |
| Abstract | The first paragraph after the title in `README.md` | The summary on the article's card. Put it before any images or tables. |
| Paper | A `.pdf` file in a top-level `article/` folder, ideally named `title.pdf` | The **Read the PDF** button. If there are several PDFs, `title.pdf` is used, otherwise the first one. |
| Author bio | A `.md` file in a top-level `bio/` folder, starting with `# Your Name` | The author bio popup. LaTeX math works; see [Writing math](#writing-math). |
| Author photo | An image (`.jpg`, `.png`, `.webp`) in the same `bio/` folder | The photo in the bio popup. |

The repository should look like this:

```
README.md        # Title, then the abstract as the first paragraph
article/
  title.pdf
bio/
  bio.md         # starts with "# Your Name"
  photo.jpg
```

### 3. Add the two topics

1. Open the repository on GitHub.
2. Select the gear icon next to **About** on the right side of the page.
3. In **Topics**, type the issue topic (`issue-3`) and press Enter. Then type your section key (`big-data`) and press Enter.
4. Select **Save changes**.

Use exactly one `issue-` topic and one section topic, spelled exactly as the editors sent them. Students have the Maintain role on their repositories, which allows editing topics. If you can't see the gear icon, ask an editor to check your access.

### 4. Wait for the build

The site picks up changes to README, PDF, bio and topics in the nightly build. Editors can run it sooner (Part 3).

## Part 3: Editors publish and check

### 1. Rebuild the article index

Open the **Actions** tab, select **Build organization repository index**, and select **Run workflow**. This reads every student repository, including its topics, and updates `data/repos.json`. Otherwise it runs nightly.

### 2. Check that sections match

After the index build finishes, select **Build issues** in the **Actions** tab and select **Run workflow**. It compares the articles' topics with `issue.json` and warns about:

- a section topic on an article that isn't listed in `issue.json`, which usually means a typo on one side
- low-contrast colors and missing images or editorial

Fix typos on the student repository (its topics) or in `issue.json` (the `key`), whichever is wrong, then rebuild.

### 3. Check the site

Open <https://middlebury-applied-math-journal.github.io/> and check that:

- each article appears under the new issue, in the right section
- **Read the PDF** and the author bio work on each card
- the cover, closing image and editorial appear

An article listed under **Other repositories** at the bottom of the page has no `issue-` topic. One listed under **Other** within the issue has the issue topic but no section topic.

## Writing math

The site renders LaTeX math with MathJax in article abstracts, author bios and the editorial. Use these delimiters:

| Write | Result |
| --- | --- |
| `$…$` or `\(…\)` | Inline math, such as `$e^{i\pi} + 1 = 0$` |
| `$$…$$` or `\[…\]` | Display math, centered on its own line |

Math commands such as `\frac`, `\int`, `\sum`, Greek letters, `aligned` and matrices work. Document commands such as `\section`, `\cite` or `\usepackage` don't.

**In bios and the editorial,** the Markdown is converted to HTML before MathJax runs, and Markdown removes the backslash from a backslash followed by a punctuation mark. Double the backslash in those cases:

| To get | Write |
| --- | --- |
| `\\` (a line break in `aligned` or a matrix) | `\\\\` |
| `\{` and `\}` | `\\{` and `\\}` |
| `\,` `\;` `\!` (spacing) | `\\,` `\\;` `\\!` |

Also avoid `*` inside math there, because Markdown can turn `$a*b*c$` into italics. Use `\ast` or `\cdot` instead.

Commands made of letters, such as `\alpha` or `\frac`, need no change. Article abstracts in the README don't go through Markdown, so write them as normal LaTeX.

The MathJax settings are in [index.html](index.html), and the Markdown conversion for bios and the editorial is `setBioMarkdown` in [assets/index.js](assets/index.js).

## Quick reference

| Step | Who | Where |
| --- | --- | --- |
| Choose issue name and section keys | Editors | — |
| Create `issues/3/` with `issue.json`, editorial and images | Editors | This repository |
| Commit; **Build issues** runs | Editors | This repository |
| Send `issue-3` and section keys to students | Editors | — |
| Make repository public; add README title and abstract, `article/`, `bio/` | Students | Their repository |
| Add topics `issue-3` and the section key | Students | Their repository |
| Run **Build organization repository index**, then **Build issues** | Editors | This repository, Actions tab |
| Check the live site | Editors | Website |
