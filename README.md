# pawankushwaha.com

**Bottom line:** I had a lot of learnings and resources scattered across Notion, Google Docs and Google Keep, so I built my own blog and portfolio to share them in one place, and it is live today. It is a fast static site made with Claude Design (the look), Claude Code (the build), Astro (the framework), GitHub (version control) and Netlify (free hosting). This page shows the stack, the exact workflow, and how Git and GitHub fit in.

## Links

| What | Where |
|---|---|
| Live site (Home) | https://pawankushwaha.com |
| Portfolio | https://pawankushwaha.com/portfolio/ |
| Free Resources | https://pawankushwaha.com/resources/ |
| Articles | https://pawankushwaha.com/articles/ |
| Videos | https://pawankushwaha.com/videos/ |
| Book Summaries | https://pawankushwaha.com/book-summaries/ |
| An article I wrote about my own system | [How I turned Claude into my personal assistant](https://pawankushwaha.com/how-i-turned-claude-into-my-personal-assistant/) |
| My first product (Chrome extension) | [Popular Recently for YouTube on the Chrome Web Store](https://chromewebstore.google.com/detail/popular-recently-for-yout/nphahjnjpaijlboednofolnnmfkplomh) |
| Other projects on my GitHub | [Popular Recently for YouTube](https://github.com/Pawankkushwaha/Popular-Recently-for-YouTube), [YouTube Goal Tracker](https://github.com/Pawankkushwaha/yt-goal-trackerr), [Social Media Analytics Tracker](https://github.com/Pawankkushwaha/social-media-analytics-tracker), [Marketing Funnel Analysis](https://github.com/Pawankkushwaha/marketing-funnel-analysis-google-sheet), [Premiere Pro extension](https://github.com/Pawankkushwaha/premiere-pro-extension) |
| YouTube | https://www.youtube.com/@pawan.kkushwaha |

## What it looks like

**Home (dark and light mode)**

![Home page in dark mode](assets/home-dark.png)
![Home page in light mode](assets/home-light.png)

**Portfolio**

![Portfolio page](assets/portfolio.png)

**Free Resources**

![Free Resources page](assets/resources.png)

**Articles (my own articles and my LinkedIn posts in one list)**

![Articles page](assets/articles.png)

**An article page**

![An article page](assets/article.png)

**Videos (with topic filters and a Videos / Shorts toggle)**

![Videos page](assets/videos.png)

**Book Summaries (the list is live, each summary shows "Coming soon" for now)**

![Book Summaries page](assets/book-summaries.png)

## The problem

Coming from a humble background, I faced many challenges in my journey. I tried a lot of things, failed many times, and learned a lot along the way. For some reason, I was not very comfortable sharing all of that publicly.

My learnings, notes, templates, and the resources I use were scattered across Notion, Google Docs, and Google Keep. I always wanted a personal blog where I could share them all freely.

I didn’t start because a blog meant hosting a WordPress site, so I kept procrastinating. Thankfully, AI made it possible. With a bit of technical setup, and using Claude Design, Claude Code, GitHub, and Netlify, I finally built it.

## What it does

- Serves a Home page, a standalone Portfolio, a Free Resources hub, an Articles list, a Videos page and a Book Summaries list. All of them are live.
- Lists 37 of my YouTube videos and Shorts, which can be filtered by topic and by format. Each card opens the video on YouTube.
- Mixes two full articles with my LinkedIn posts on one Articles page.
- Has a shared header and footer. Pages that are not ready show as grayed-out links, so visitors can see what is coming.
- Has built-in search (Ctrl+K) powered by Pagefind, which runs fully in the browser with no server.
- Switches between dark and light mode.
- Works on phone, tablet and desktop.
- Adds SEO data to every page: title, description, canonical link, social preview tags and structured data.
- Keeps preview links out of Google automatically.
- Gets checked before every release: no underlined links, no leftover design-file links, no squashed images and no sideways scrolling on a phone.

## Built with

| Layer | Tool | What it does for me |
|---|---|---|
| Design | **Claude Design** | I designed every page and the design system here first |
| Build assistant | **Claude Code** (in VS Code) | Writes the code from my design files and my rules |
| Framework | **Astro 7** (fully static) | Turns templates into plain, fast HTML pages |
| Content | Plain data files, Markdown + **MDX** | Lists (videos, books, articles) are plain text files, not database rows |
| Search | **Pagefind** | Fast search with no server |
| Images | **Sharp** + Astro images | Resizes images and serves modern formats |
| SEO | Astro **sitemap** integration, a shared SEO component | Same SEO tags on every page |
| Fonts | Space Grotesk and Inter | Loaded through Astro's font support |
| Version control | **Git** 2.55 | Saves every change as a snapshot on my laptop |
| Code hosting | **GitHub** (private repo) + **GitHub CLI** | Stores the code and handles pull requests |
| Hosting | **Netlify** free plan, Node 24 | Builds and publishes the site from GitHub |
| Domain | Namecheap (DNS) | Points pawankushwaha.com to Netlify |
| Editor and terminal | VS Code with the Astro extension, PowerShell | Where I read and run everything |
| Project notes | Notion build guide, plus `CLAUDE.md`, `DESIGN.md` and a `LESSONS.md` mistakes log in the repo | My written rules, so every session starts with the same context |
| Quality checks | A page audit script I run in the browser before each release | Catches underlined links, old links, squashed images and sideways scrolling |

## How I built it: the complete workflow

```mermaid
flowchart LR
  A["Plan the URLs"] --> B["Design in Claude Design"]
  B --> C["Export the design files"]
  C --> D["Write CLAUDE.md and DESIGN.md"]
  D --> E["Claude Code builds one piece on a branch"]
  E --> F["Netlify deploy preview"]
  F --> G["Pull request, then Make it live"]
  G --> H["Netlify publishes pawankushwaha.com"]
```

**Step 1: Plan the site and the URLs**
- I modelled the structure on a site I admire, aliabdaal.com.
- I locked the URL map before building, because changing URLs after launch hurts search ranking.
- The map has three clear jobs: content to read and watch, free things to download, and things I built.
- Topics are fixed at four: Productivity, Content Creation, AI and Business.

**Step 2: Design in Claude Design**
- I locked the design system first: colors, fonts, sizes, spacing, buttons and cards.
- Then I designed each page for desktop and mobile with real text, because layout problems only show up with real content.
- Claude Design can publish straight to Netlify, but that makes a separate site that is not linked to my code. I did not use it for the real site.

**Step 3: Export the design**
- I export each page from Claude Design as a handoff.
- The export holds the page layout, the copy and the design tokens.
- The export is one large bundled HTML file. I unpack it and compare it with the live page before changing anything, because older copies in my project folder can be out of date.
- The design files are the source of truth. If a plan and the design disagree, the design wins and I update the plan.

**Step 4: Install the tools (one time)**
- Details are in the next section.

**Step 5: Create the Astro project**
- I created the project with `npm create astro@latest`.
- The project lives in one folder, and I run it locally at `localhost:4321` before anything goes online.

**Step 6: Give Claude Code its memory**
- I gave Claude Code the design bundle and my rules, and it drafted two files. I reviewed both before anything else was built.
- `CLAUDE.md` holds the purpose, the stack, the folder structure, the URL rules and the working rules.
- `DESIGN.md` holds every color, font, size and spacing value.
- Claude Code reads both files at the start of every session, so it never has to guess.

**Step 7: Build one piece at a time**
- One prompt builds one piece: tokens and base layout, then SEO, then sitemap and robots, then each page.
- Each piece gets its own branch.
- After each piece I check it on desktop, in dark mode and at 375px phone width, and I run a page audit on every page.
- `npm run build` must finish with no errors and no warnings.

**Step 8: Preview, approve, publish**
- I push the branch, and Netlify builds a free deploy preview.
- I check the preview and open a pull request.
- Nothing goes to `main` until I say "make it live" in chat.
- After the merge, I confirm production with `curl`: status 200, no redirect, no `noindex`, and the page is in the sitemap.

**Step 9: Repeat, one page at a time**
- A page goes live only when it is fully finished.
- Home, Portfolio, Resources, Articles, Videos and Book Summaries are live. The rest waits on its own branch.

**Step 10: Learn from every mistake**
- When I spot a problem on the live site (for example links that were underlined, or a photo that looked squashed), I do not just fix it.
- The cause and a way to check for it go into a lessons file. Claude Code reads that file before every new page.
- Fixes that are not urgent wait and ship together with the next page, so they cost no extra deploy.

## Setting up Git and GitHub

**What I installed**

1. **Node.js** (LTS version). Astro 7 needs 22.12 or higher. I run Node 24.
2. **Git for Windows**, from git-scm.com, with the default options.
3. **GitHub CLI**, so my terminal can create repos and pull requests.
4. **VS Code**, with the Astro extension.
5. **Claude Code**, inside VS Code.

**One-time setup commands**

```powershell
git config --global user.name "Pawan Kushwaha"
git config --global user.email "my-github-email"
winget install GitHub.cli
gh auth login
```

**How I check that everything works**

```powershell
node -v
git --version
gh --version
claude --version
```

Each command must print a version number. If one does not, I close and reopen PowerShell and try again.

**How the pieces fit together**

```mermaid
flowchart LR
  L["My laptop<br>Git saves snapshots"] -- "git push" --> G["GitHub<br>stores the code"]
  G -- "watches main and branches" --> N["Netlify<br>builds and hosts"]
  N --> W["pawankushwaha.com"]
```

I never upload files to Netlify by hand. I save changes with Git and push them to GitHub. Netlify sees the change, rebuilds the site and publishes it in about a minute.


## Status

| Page | Status |
|---|---|
| Home `/` | Live |
| Portfolio `/portfolio/` | Live |
| Free Resources `/resources/` | Live |
| Articles `/articles/` | Live: 2 articles, plus links to my LinkedIn posts |
| Videos `/videos/` | Live: 37 videos and Shorts |
| Book Summaries `/book-summaries/` | Live as a list; each summary shows "Coming soon" until I add my own text |
| About, Products, Work With Me | Planned (About links to the Portfolio for now) |

## What's next

1. Publish About, then the first Book Summary (Atomic Habits).
2. Add Products and Work With Me.
3. Run the launch checklist: Lighthouse, Bing Webmaster Tools and an uptime monitor.

## What building this involved

- **Setting up a real engineering workflow, not just a page.** Branches, previews, pull requests and an approval gate before every release.
- **Designing first, then building.** I made the design system in Claude Design, then turned it into tokens and reusable components.
- **Directing an AI coding tool with written rules.** `CLAUDE.md` and `DESIGN.md` keep every session consistent, and I check each result in the browser.
- **Debugging real setup problems.** GitHub email privacy, PowerShell policy and path wildcards each blocked me once, and I fixed each one.
- **Shipping to a real domain.** I connected DNS, HTTPS and redirects, then verified production with `curl`.
- **Working inside a free-tier limit.** I batch deploys to stay under 300 Netlify credits a month.
- **Keeping a lessons log.** Every mistake I find is written down with its cause and a check, so the same mistake does not come back.
- **Auditing before every release.** A short script checks each page at desktop and phone width before it goes live.

## About me

I am Pawan Kushwaha, a final-year B.Tech student at NIT Allahabad and a content creator with 54K+ YouTube subscribers. I build tools and systems with AI, and I share what I learn in public.

## About this repo

This repository is a project showcase, not the source code. The site's code lives in a private repository, because it holds unpublished pages and design files.
