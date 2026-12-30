# pkgwap
**PKG**BUILD **W**atch **A**nd **P**ush

Scan directory for PKGBUILDs, look for upstream updates, update the description and push to the AUR.

## Goal
The objective of _pkgwap_ is to ease and automate as much as possible the update of user packages in the AUR in a controlled manner. It scans local directories for PKGBUILD files and compare them with the current AUR version and the upstream version.

* The latest upstream version can be figured out for **GitHub** projects and **Python** packages.

* The PKGBUILD can be enriched with an array named `_watch`, made of groups of five values:
  1. the _URL_ to look at,
  2. `header` or `body`: search the HTTP headers of the first response, or the page itself,
  3. `regex`, the only action supported,
  4. the _regular expression_ whose first group captures the value,
  5. the field to set: `pkgver` gives the latest upstream version, any other field is written directly to the PKGBUILD during the scan.
```bash
_watch=('https://www.upstreamsite.org/download' 'body' 'regex' '<title>[a-zA-Z_-]*(\d[\d.]*\d+)</title>' 'pkgver')
```

## Dependencies
`python-packaging`, `git` and `pacman-contrib` (for `updpkgsums`). `namcap` is optional: it checks the PKGBUILD before a push.

## Usage
Run `pkgwap -h` to see the full list of options. The basic usage consists in:
```bash
$ pkgwap directory_name
```
where _pkgwap_ checks into `directory_name` and analyses the `PKGBUILD` files found, the sub-directories are also recursively scanned.

A GitHub OAuth token raises the request limit for the GitHub API. It is read from the environment variable `GITHUB_TOKEN`, or else from the file `~/.config/pkgwap/github-token` (make it readable by you only: `chmod 600`).
