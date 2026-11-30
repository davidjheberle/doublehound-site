# CLAUDE.md

Read [README.md](README.md) first: it covers adding and editing a policy, the status page, the files and checking the site. Rules shared by all the Double Hound and Go Chess repos (commit messages, writing, PRs) are in [go-chess-server's CLAUDE.md](https://github.com/davidjheberle/go-chess-server/blob/main/CLAUDE.md).

- Every push to `main` publishes to doublehound.com within minutes, so work on a branch and open a pull request.
- A privacy policy has to match what the game actually collects and keeps. For Go Chess, check it against the Privacy and data section of [game-design.md](https://github.com/davidjheberle/go-chess-server/blob/main/docs/game-design.md) and the server code before changing it. App Store Connect and Google Play link to these URLs, so don't move or rename a policy's `permalink` or its headings' anchors.
- Jekyll publishes any file it isn't told to skip. A new file that isn't part of the site, like this one, goes in `exclude` in `_config.yml`.
