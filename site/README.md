# site

The GitHub Pages site of sych: plain HTML and CSS, no JavaScript, no external
files. `.github/workflows/pages.yml` publishes this directory as it is.

| Path | Made by |
|---|---|
| `index.html`, `uk.html`, `demo.html`, `modules.html` | `go run ./internal/tools/site`, from the templates in `internal/tools/site/pages/`; `uk.html` is the Ukrainian version of `index.html` |
| `style.css` | by hand |
| `web/` | the web UI design mockup, turned into static pages; it is not generated |
| `img/` | screenshots for the README, and `img/web/` thumbnails of the web UI mockup for the demo page; made by hand with a browser |

The Slack screens come from `notify.Samples()` through the real Slack renderer
(`modules/slack`). The CLI screens are the real output of the binary on a
demo database, which the tool fills through the real case engine. All data is
neutral: `example.com` and RFC 5737 and RFC 3849 addresses.

`CodePublic` in `internal/tools/site/main.go` is false while the public repository
holds no code: the pages then leave out links to the docs and the install command.

`go test ./internal/tools/site` fails when a generated page is out of date.
After a change to a message, a command's output or a template, run
`go run ./internal/tools/site` and commit the pages.
