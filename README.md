* The source for my main public blog at [https://DavidCraddock.net](https://DavidCraddock.net) 
* Deployed to wordswords.github.io via github actions
* Uses [Hugo](https://en.wikipedia.org/wiki/Hugo_(software)) and my customised Hugo theme [PaperMod-dpc](https://github.com/wordswords/PaperMod-dpc.git) based off PaperMod.

## Git hashes in the footer

The site, theme, and buildscripts commit hashes shown in the footer are
calculated at deploy time by `.github/workflows/hugo.yml`, which writes
`hugo-site/static/git_hashes.json` before running the Hugo build. The generated
file is not committed.

Each entry also records the branch the commit belongs to (`main`), because a
commit hash does not encode one. The branch is resolved by
`hugo-site/buildscripts/generate-git-hashes.sh`: on a normal checkout it is the
checked-out branch; for the submodules, which `actions/checkout` leaves in
detached HEAD, it is the branch containing the commit, preferring the
repository's default branch and then `main`/`master`. The field is empty when no
branch contains the commit, and the footer then shows just the hash and tag.

The footer links each hash to its commit (`/commit/<sha>`) and each branch name
to that branch (`/tree/<branch>`).

## Generate favicon assets

Install ImageMagick and Potrace (`sudo apt install imagemagick potrace` on
Debian/Ubuntu, or `brew install imagemagick potrace` on macOS), then run from
the repository root:

```bash
./hugo-site/generate-favicons.sh hugo-site/static/favicon.ico
```

This generates the 16×16 and 32×32 PNG favicons, a 180×180 Apple touch icon,
and a monochrome Safari pinned-tab SVG in `hugo-site/static/`. The largest
image in the ICO is used; the original ICO is unchanged. Existing generated
icons are overwritten. Supply a second argument to choose another output
directory.

The Safari SVG traces dark regions after flattening transparency onto white;
check its appearance for your artwork. Enlarging a small ICO for the Apple
icon cannot recover detail from the original logo.


