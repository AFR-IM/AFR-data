# Corrections

Corrections are community pull requests that tell us something is wrong
about a site **already listed** in the directory — a dead site, a moved
domain, a wrong description, and so on.

## How to submit a correction

1. **Check that the site is listed.** Search for the domain at
   [afr.im/search](https://afr.im/search). Corrections only work for sites
   we have already scanned — if the site is missing, request a scan from
   the search page instead (the *Scan it now* button), or use the
   [submit page](https://afr.im/submit).

2. **Add one Markdown file per domain**, named after the domain itself:

   ```text
   corrections/example.com.md
   ```

   - **File name:** the domain in lower case, plus `.md`
     (`example.com.md`).
   - **File body:** free-form Markdown — describe what should be corrected
     and, if you can, link to a source.

3. **Open a pull request.** A maintainer reviews it; once it is merged
   into `main`, an automated pipeline re-scans the domain and updates its
   score page.

## What is accepted

- Only sites that are **already in the directory** can be corrected here.
  The pipeline picks up a file only when its name is a valid domain **and**
  we already have a scan for that domain — everything else is ignored.
- One domain per file; a pull request may contain several files.
- Please keep pull requests focused — a handful of domains per PR is
  easiest to review.

## After your merge

The pipeline collects the domains of the files changed in your push,
re-scans each one, and publishes the fresh snapshots — the affected pages
update automatically.
