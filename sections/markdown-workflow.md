# Markdown and GitHub Pages

## Markdown is the starting point

I use **Markdown (`.md`)** as the basic format for articles and notes.

Markdown is plain text. It is easy to edit, compare with previous versions, store in Git, convert into a web page and publish using GitHub.

For example:

```markdown
# My Article

This is the introduction.

## First topic

Some explanation.

## Example

    git status
    git add .
    git commit -m "Update article"
```

The Markdown file is the **source**. The generated HTML page is the **published representation** of that source.

The source remains readable even without a web browser.

> Conversation is temporary; the repository is the durable record.

When something is worth keeping, I put the result into the repository as a file.

---

## Markdown on GitHub

GitHub displays Markdown files directly in the browser.

A repository can therefore contain:

```text
README.md
articles/
    markdown-workflow.md
    git-and-github.md
    astronomy.md
    physics.md
images/
_config.yml
Gemfile
index.md
```

Git provides version history, while GitHub provides the remote repository and publishing infrastructure.

Markdown is therefore useful both for **documentation** and as the source format for a personal website.

---

# Creating my GitHub Pages website

For my GitHub account: `jakubsamek81`

The special repository for my personal website is:

```text
jakubsamek81.github.io
```

GitHub recognizes this repository as a **user site** and publishes it at:

```text
https://jakubsamek81.github.io
```

The repository name must follow the `<username>.github.io` convention for a personal GitHub Pages site.

## Basic workflow

### 1. Create the repository

On GitHub, create:

```text
jakubsamek81.github.io
```

Then configure **Settings → Pages** and select the appropriate publishing source.

GitHub Pages can build and publish the site automatically after changes are pushed to GitHub.

### 2. Create the basic website structure

A simple Jekyll website can start with:

```text
jakubsamek81.github.io/
│
├── index.md
├── README.md
├── _config.yml
├── Gemfile
│
├── articles/
│   ├── markdown.md
│   ├── git.md
│   ├── github.md
│   └── ...
│
├── images/
│
└── _posts/
```

`index.md` is the main page.

Additional Markdown files can be used for individual pages and articles. Jekyll converts the Markdown source into HTML when the site is built.

---

# Working locally

One advantage of this approach is that I do **not** have to edit directly on GitHub.

I can keep the whole website repository on my computer:

```text
C:\...\jakubsamek81.github.io\
```

I can edit the `.md` files using:

- VS Code
- Obsidian
- another text/Markdown editor

The files remain ordinary Markdown files, so they can be edited by different applications.

## Obsidian

Obsidian can be used to manage the Markdown documents locally.

A useful approach is to open the website repository, or a suitable directory within it, as an Obsidian vault.

This makes it convenient to write and organize notes while keeping the actual `.md` files in the Git repository. Obsidian works directly with Markdown files and can also create and open individual notes.

More information:

[Obsidian Help](https://help.obsidian.md/?utm_source=chatgpt.com)

---

# Ruby and Jekyll

Jekyll is the static-site generator used by GitHub Pages.

For local development, Ruby programming language is required because Jekyll and its dependencies are Ruby packages called **gems**.

GitHub recommends using **Bundler** to install and run Jekyll because Bundler manages the required Ruby gem versions and dependencies.

## Check the installed Ruby version

Open a terminal and run:

```bash
ruby -v
```

For example:

```text
ruby 3.x.x
```

This tells me which Ruby version is currently installed.

The correct Ruby version is important because Jekyll/GitHub Pages dependencies have compatibility requirements.

The current compatibility information should be checked in the official GitHub Pages/Jekyll documentation rather than simply installing the newest Ruby version.

Ruby installation information:

[Ruby installation documentation](https://www.ruby-lang.org/en/documentation/installation/?utm_source=chatgpt.com)

---

# Bundler

Bundler manages the Ruby gems required by the project.

The important project files are:

```text
Gemfile
Gemfile.lock
```

After obtaining or changing the website project, install the dependencies with:

```bash
bundle install
```

Bundler reads the `Gemfile` and installs the required gems.

If Bundler itself needs to be installed:

```bash
gem install bundler
```

More information:

[Bundler documentation](https://bundler.io/guides/getting_started.html?utm_source=chatgpt.com)

---

# Run Jekyll locally

After `bundle install` has completed, start the local Jekyll server from the website directory:

```bash
bundle exec jekyll serve
```

For automatic rebuilding while editing, I can use:

```bash
bundle exec jekyll serve --livereload
```

Jekyll normally starts a local server at:

```text
http://localhost:4000
```

I open this address in a browser and can see the website before publishing it to GitHub. GitHub documents this local-preview workflow specifically for GitHub Pages.

The basic development cycle is therefore:

```text
Edit Markdown
      ↓
Save .md file
      ↓
Jekyll rebuilds the site
      ↓
Check http://localhost:4000
      ↓
Make corrections
      ↓
Git commit
      ↓
Git push
      ↓
GitHub Pages publishes the site
```

---

# Publishing changes to GitHub

When the local version looks correct:

```bash
git status
git add .
git commit -m "Update website"
git push
```

The files are then stored in:

```text
github.com/jakubsamek81/jakubsamek81.github.io
```

GitHub Pages builds and publishes the updated website.

There can be a short delay before changes become visible on the public site. GitHub notes that publishing can take several minutes.

The final result is:

```text
Markdown files
      ↓
Git repository
      ↓
Jekyll
      ↓
HTML
      ↓
GitHub Pages
      ↓
https://jakubsamek81.github.io
```

---

## The complete workflow

My preferred workflow can therefore be summarized as:

1. **Write** an article as Markdown.
2. **Store** the `.md` file in the website repository.
3. **Edit locally** using VS Code or Obsidian.
4. **Run Jekyll locally** with Bundler.
5. **Preview** the result at `localhost:4000`.
6. **Correct and improve** the Markdown.
7. **Commit** the changes with Git.
8. **Push** the repository to GitHub.
9. **GitHub Pages** builds and publishes the website.
10. **Open** `https://jakubsamek81.github.io`.

This gives me a simple separation between the **source material**, the **version-controlled repository**, the **local preview**, and the **published website**.

---

## Useful references

- [GitHub Pages documentation](https://docs.github.com/en/pages?utm_source=chatgpt.com)
- [GitHub Pages Quickstart](https://docs.github.com/en/pages/quickstart?utm_source=chatgpt.com)
- [Creating a GitHub Pages site with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll?utm_source=chatgpt.com)
- [Testing GitHub Pages locally with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll?utm_source=chatgpt.com)
- [Ruby installation documentation](https://www.ruby-lang.org/en/documentation/installation/?utm_source=chatgpt.com)
- [Bundler documentation](https://bundler.io/guides/getting_started.html?utm_source=chatgpt.com)
- [Obsidian Help](https://help.obsidian.md/?utm_source=chatgpt.com)